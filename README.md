# order-service

## 검수 기반 중고거래 플랫폼 Trusta Market 의 주문 서비스
## 주문 생성부터 결제, 배송 연동, 구매 확정까지 주문 한 건의 전 과정을 맡는다

6인 팀이 MSA 로 만든 프로젝트에서 주문 서비스의 설계와 구현을 담당했다. 주문은 상품, 지갑, 배송 서비스 사이에 끼어 있어서 동기 호출과 비동기 이벤트를 모두 다룬다. 이 문서는 그 구조와, 만들면서 부딪힌 문제를 어떻게 풀었는지를 그림 위주로 정리한다.

Java 21 / Spring Boot 3.5 / Spring Cloud (OpenFeign, Eureka, Config) / Spring Data JPA / PostgreSQL / Liquibase / Kafka

---

## 1. 시스템 안에서의 위치

```mermaid
flowchart LR
    client([구매자 / 판매자]) --> gw[API Gateway]
    gw --> order[order-service]

    order -- "Feign: 상품 조회" --> product[product-service]
    order -- "Feign: 포인트 차감, 차감 결과 조회" --> wallet[wallet-service]
    order -- "Feign: 운영 알림" --> noti[notification-service]

    order -- "order.paid" --> kafka{{Kafka}}
    order -- "order.cancellation.requested" --> kafka
    order -- "order.wallet-settlement.requested" --> kafka
    order -- "order.product.sold-out" --> kafka

    kafka -- "delivery.started / delivery.completed" --> order
    kafka -- "wallet.cancellation.completed" --> order

    kafka --> delivery[delivery-service]
    kafka --> wallet
    kafka --> product

    order --- db[(PostgreSQL<br/>schema p_order)]
```

바로 결과가 필요한 일(상품 확인, 결제)은 Feign 으로 부르고, 기다릴 필요가 없는 후속 처리(배송 시작, 정산, 판매 완료 표시)는 Kafka 이벤트로 넘긴다.

## 2. 내부 구조

```mermaid
flowchart TB
    subgraph in["adapter / in"]
        web["web<br/>명령 컨트롤러, 조회 컨트롤러"]
        listener["messaging<br/>Kafka 리스너 3개"]
    end

    subgraph app["application"]
        usecase["port / in<br/>UseCase 16개"]
        service["service<br/>command, query, reconciliation"]
        outport["port / out 8개"]
    end

    subgraph domain["domain"]
        model["Order, OrderStatus, OrderAction<br/>OrderTransition (전이 표)"]
    end

    subgraph out["adapter / out"]
        jpa["persistence<br/>JPA 엔티티, Mapper"]
        outbox["messaging / outbox<br/>Claimer, Poller, Finalizer"]
        feign["wallet, product, notification<br/>Feign 클라이언트"]
    end

    web --> usecase
    listener --> usecase
    usecase --> service
    service --> model
    service --> outport
    outport --> jpa
    outport --> outbox
    outport --> feign
```

```
com.trustamarket.orderservice
├── config
└── order
    ├── domain/{model, exception, event}
    ├── application
    │   ├── port/in        UseCase 16
    │   ├── port/out       8
    │   └── service/{command, query, reconciliation, support}
    └── adapter
        ├── in/{web, messaging}
        └── out/{persistence, messaging/outbox, wallet, product, notification}
```

외부 연동이 많은 서비스라 포트와 어댑터로 경계를 나눴다. 지갑 API 가 바뀌거나 캐시를 넣었다 빼는 일이 있어도 주문 규칙(상태 전이, 금액 검증)은 건드리지 않게 하려는 것이다.

치른 비용도 있다. 도메인 모델과 JPA 엔티티를 따로 두고 Mapper 로 옮겨야 하고, `save()` 가 merge 로 동작해 SELECT 가 한 번 더 나가는 문제를 `saveNew()` 포트를 따로 만들어 풀었다. 경계를 강제하는 아키텍처 테스트(ArchUnit 등)는 아직 없고 리뷰에 기대고 있다.

## 3. 주문 상태 머신

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: 주문 생성
    REQUESTED --> PAYMENT_PENDING: REQUEST_PAYMENT
    PAYMENT_PENDING --> REQUESTED: ROLLBACK_PAYMENT
    PAYMENT_PENDING --> PAID: MARK_PAID
    PAID --> SHIPPING: START_SHIPPING
    SHIPPING --> DELIVERED: MARK_DELIVERED
    DELIVERED --> CONFIRMED: CONFIRM
    CONFIRMED --> [*]

    REQUESTED --> CANCELLED: CANCEL
    PAYMENT_PENDING --> CANCELLED: CANCEL
    CANCELLED --> [*]

    PAID --> CANCELLATION_PROCESSING: CANCEL
    CANCELLATION_PROCESSING --> CANCELLATION_COMPLETED: MARK_CANCELLED
    CANCELLATION_COMPLETED --> [*]

    SHIPPING --> RETURN_REQUESTED: REQUEST_RETURN
    DELIVERED --> RETURN_REQUESTED: REQUEST_RETURN
    RETURN_REQUESTED --> RETURN_APPROVED: APPROVE_RETURN
    RETURN_REQUESTED --> RETURN_REJECTED: REJECT_RETURN
    RETURN_APPROVED --> [*]
    RETURN_REJECTED --> [*]
```

상태 12개, 액션 11개, 전이 14개다. 전이 규칙은 `OrderTransition` 한 곳에 `(현재 상태, 액션) → 다음 상태` 표로 모았다. `Order` 의 행위 메서드는 이 표를 조회할 뿐이고, 표에 없는 조합은 `InvalidStatusTransitionException`(409)으로 막는다.

이렇게 한 이유는 이벤트 도착 순서가 보장되지 않기 때문이다. 배송 완료 이벤트가 늦게 오거나 두 번 와도 표에 없는 전이는 저장되지 않는다. 취소는 배송 시작 전에만, 반송은 배송 시작 후에만 된다는 정책도 표에서 그대로 읽힌다. 전이가 일어날 때마다 `p_order_status_history` 에 이전 상태와 다음 상태를 남긴다.

## 4. 주문 한 건의 데이터 흐름

### 주문 생성부터 결제까지

```mermaid
sequenceDiagram
    autonumber
    actor B as 구매자
    participant O as order-service
    participant P as product-service
    participant W as wallet-service
    participant DB as p_order (DB)

    B->>O: POST /api/v1/orders
    O->>P: 상품 조회 (Feign, 트랜잭션 밖)
    P-->>O: 상품 정보 (판매 중인지 확인)
    O->>DB: p_order INSERT (REQUESTED)
    O-->>B: 201

    B->>O: POST /api/v1/orders/{id}/payments<br/>Idempotency-Key 헤더
    O->>DB: p_order_inbox INSERT (같은 키면 여기서 끝)
    O->>DB: tx1: PAYMENT_PENDING + 이력
    O->>W: 포인트 차감 (Feign, 트랜잭션 밖, 타임아웃 5초)
    W-->>O: 차감 완료
    O->>DB: tx2: PAID + 이력 + p_order_outbox INSERT
    O-->>B: 204
```

### 결제 이후

```mermaid
sequenceDiagram
    autonumber
    participant O as order-service
    participant K as Kafka
    participant D as delivery-service
    participant W as wallet-service
    participant P as product-service
    actor B as 구매자

    O->>K: order.paid (아웃박스 폴러가 발행)
    K->>D: 배송 준비
    D->>K: delivery.started
    K->>O: SHIPPING 으로 전이
    D->>K: delivery.completed
    K->>O: DELIVERED 로 전이

    B->>O: POST /api/v1/orders/{id}/confirmations
    O->>K: order.wallet-settlement.requested
    O->>K: order.product.sold-out
    K->>W: 판매자 정산
    K->>P: 판매 완료 처리
```

---

## 5. 문제 해결 1: 1000 명이 동시에 결제하자 전부 실패했다

### 문제

1000 VU 가 동시에 로그인 → 주문 생성 → 결제 → 결제 확인을 한 번씩 도는 부하테스트에서 시나리오 성공이 0건이었다. 결제 API p95 는 34초였고 주문과 상품 pod 가 부하 중에 5~6회 재시작했다. 응답은 204 로 나갔는데 조회하면 PAID 가 아닌 건도 있었다.

### 원인

```mermaid
sequenceDiagram
    participant O as order-service
    participant Pool as HikariCP (10개)
    participant W as wallet-service

    Note over O,Pool: @Transactional 시작
    O->>Pool: 커넥션 획득
    O->>W: 포인트 차감 요청 (Feign)
    Note over O,W: 응답을 기다리는 동안<br/>커넥션을 계속 잡고 있다
    W-->>O: 응답
    O->>Pool: 커밋 후 반납
    Note over Pool: 동시 요청이 10개를 넘으면<br/>나머지는 커넥션 대기 30초에 걸린다
```

트랜잭션 안에서 다른 서비스를 호출하고 있었다. 지갑이 응답할 때까지 DB 커넥션을 쥐고 있으니 풀 10개가 곧바로 바닥났다. 풀 크기가 아니라 커넥션을 잡고 있는 시간이 문제였다. 게다가 트랜잭션 범위는 다른 서비스의 DB 를 지켜 주지 못하므로, 호출을 트랜잭션 안에 둬서 얻는 정합성 이득도 없었다.

### 해결

```mermaid
sequenceDiagram
    participant O as order-service
    participant Pool as HikariCP (10개)
    participant W as wallet-service

    rect rgb(235, 245, 255)
    Note over O,Pool: tx1 (짧다)
    O->>Pool: 획득
    Note over O: REQUESTED → PAYMENT_PENDING, 이력
    O->>Pool: 커밋 후 반납
    end

    O->>W: 포인트 차감 요청 (커넥션 없음, 타임아웃 5초)
    W-->>O: 응답

    rect rgb(235, 245, 255)
    Note over O,Pool: tx2 (짧다)
    O->>Pool: 획득
    Note over O: 성공이면 PAID + 이력 + 아웃박스<br/>잔액 부족이면 REQUESTED 로 복귀
    O->>Pool: 커밋 후 반납
    end
```

결제를 세 구간으로 나눴다. 상태를 먼저 바꿔 커밋하고(tx1), 커넥션 없이 지갑을 부르고, 결과에 따라 다시 짧게 커밋한다(tx2). 같은 클래스 안의 `@Transactional` 메서드는 프록시가 걸리지 않아서 `TransactionTemplate` 으로 구간을 직접 감쌌다. 주문 생성의 상품 조회도 같은 원칙으로 트랜잭션 밖으로 뺐다.

실패했을 때 FAILED 같은 상태를 따로 두지 않고 REQUESTED 로 되돌린다. 구매자가 잔액을 채워 같은 주문을 다시 결제할 수 있다.

### 결과

같은 조건(1000 VU, 서비스당 pod 1개, 커넥션 풀 10)에서 반복 측정했다.

```mermaid
xychart-beta
    title "결제 API p95 (초)"
    x-axis ["분리 전", "분리 후 첫 실행", "분리 후 4차", "분리 후 5차"]
    y-axis "초" 0 --> 36
    bar [34.38, 9.62, 2.72, 2.09]
```

| 측정 | 시나리오 성공 (1000건 중) | 주문 생성 p95 | 결제 p95 |
|---|---|---|---|
| 분리 전 | 0 | 34.17s | 34.38s |
| 분리 후 첫 실행 (cold) | 857 | 9.34s | 9.62s |
| 분리 후 4차 | 1000 | 2.67s | 2.72s |
| 분리 후 5차 | 990 | 2.10s | 2.09s |

성공 건수만 보지 않고 DB 로 정합성을 확인했다. 측정마다 새로 PAID 가 된 주문 수와 지갑의 결제 거래 수, 에스크로 입금 거래 수를 대조했고 모두 일치했다. 중간에 멈춘 주문은 0건, pod 재시작도 0회였다.

### 남은 한계

지갑이 차감을 끝냈는데 응답이 5초를 넘기면 주문만 REQUESTED 로 돌아가는 구멍이 남았다. 다음 절이 그 구멍을 메운 작업이다.

## 6. 문제 해결 2: 응답이 사라진 결제를 어떻게 복구할까

### 문제

타임아웃이나 5xx 가 오면 지갑이 실제로 차감했는지 주문 서비스는 알 수 없다. 그대로 실패 처리하면 돈은 빠졌는데 주문은 미결제인 상태가 생긴다. 그렇다고 자동으로 다시 결제를 보내면 이중 차감 위험이 있다.

### 해결

```mermaid
flowchart TD
    call["지갑 차감 호출"] --> ok{응답}
    ok -- "성공" --> paid["PAID"]
    ok -- "잔액 부족" --> back["REQUESTED 로 복귀"]
    ok -- "타임아웃 / 5xx" --> check["차감 결과 즉시 조회<br/>GET /internal/v1/wallets/usages?orderId="]

    check -- "DEDUCTED" --> paid
    check -- "INSUFFICIENT" --> back
    check -- "NOT_FOUND" --> back
    check -- "조회도 실패" --> queue["재처리 큐에 등록<br/>p_payment_reconciliation<br/>응답은 202 (결제 처리 중)"]

    queue --> sched["스케줄러<br/>10초마다 최대 50건"]
    sched --> retry{결과 조회}
    retry -- "DEDUCTED" --> paid
    retry -- "INSUFFICIENT / NOT_FOUND" --> back
    retry -- "실패" --> count{시도 횟수}
    count -- "3회 미만<br/>30초, 60초, 120초 뒤" --> sched
    count -- "3회" --> giveup["GIVEN_UP<br/>운영 알림 발송"]
```

다시 결제하지 않고 **결과를 다시 물어본다.** 지갑은 자기 DB 에 거래 기록을 남기므로 응답이 사라져도 나중에 조회할 수 있다. 지갑 서비스에 주문 ID 로 차감 결과를 조회하는 API 를 요청해 받았고, 결과는 차감됨, 잔액 부족, 기록 없음 세 가지다.

- 먼저 그 자리에서 한 번 조회한다. 대부분은 여기서 끝난다.
- 조회까지 실패하면 주문을 PAYMENT_PENDING 으로 둔 채 재처리 큐에 넣고 202 로 응답한다.
- 스케줄러가 30초, 60초, 120초 간격으로 세 번까지 다시 확인한다.
- 세 번 모두 실패하면 GIVEN_UP 으로 두고 운영 알림을 보낸다. 이 건은 사람이 본다.

보상 트랜잭션은 두지 않았다. 이 흐름에서 외부에 일으키는 변경은 지갑 차감 하나뿐이라 되돌릴 대상이 없고, 필요한 것은 "차감이 됐는지 아는 것"이었다. Kafka 로 지연 재시도를 만들지 않은 이유는, 컨슈머가 기다리는 동안 같은 파티션의 정상 메시지까지 막히기 때문이다. 주문 서비스 안에서 끝나고 상태를 SQL 로 바로 볼 수 있는 DB 큐를 택했다.

재처리 큐는 주문 한 건당 행 하나(`order_id` UNIQUE)이고, 같은 행을 두 번 갱신하지 않도록 `@Version` 낙관적 락을 걸었다. 스케줄러가 처리하려는 주문이 이미 PAID 나 REQUESTED, CANCELLED 면 건너뛴다.

### 남은 한계

- pod 가 여러 개면 같은 행을 둘이 읽을 수 있다. 지금은 pod 1개라 `SKIP LOCKED` 방식의 선점은 후속 과제로 남겼다 (#58).
- 재시도해도 소용없는 예외를 바로 포기 처리하는 분리 (#59), 실제 커밋과 롤백 경계를 검증하는 통합 테스트 (#60), 지갑이 차감한 뒤 주문이 취소된 경우의 환불 (#61).

## 7. 문제 해결 3: 이벤트가 사라지거나 두 번 오는 문제

### 문제

주문 상태를 DB 에 저장하고 Kafka 에 이벤트를 보내는 일은 한 번에 묶이지 않는다. 커밋 뒤 발행이 실패하면 이벤트가 사라지고, 발행 뒤 롤백되면 없는 주문의 이벤트가 나간다. 받는 쪽에서는 같은 메시지가 두 번 올 수 있다.

### 해결

```mermaid
sequenceDiagram
    participant S as 주문 서비스 로직
    participant DB as p_order (DB)
    participant Po as 아웃박스 폴러
    participant K as Kafka
    participant C as 소비 서비스

    rect rgb(235, 245, 255)
    Note over S,DB: 하나의 트랜잭션
    S->>DB: 주문 상태 변경
    S->>DB: p_order_outbox INSERT (PENDING)
    end

    loop 1초마다, 최대 100건
        Po->>DB: PENDING 을 집어 IN_PROGRESS 로 (FOR UPDATE SKIP LOCKED, 바로 커밋)
        Po->>K: 발행 (트랜잭션 밖)
        alt 성공
            Po->>DB: PUBLISHED
        else 실패
            Po->>DB: 재시도 횟수 +1, PENDING 으로 (5회째 FAILED)
        end
    end

    K->>C: 이벤트 (eventId 포함)
    C->>C: 인박스에 eventId 기록, 이미 있으면 건너뜀
```

**보내는 쪽(아웃박스).** 이벤트를 Kafka 로 바로 보내지 않고 주문 변경과 같은 트랜잭션에서 `p_order_outbox` 테이블에 적는다. 둘은 함께 커밋되거나 함께 롤백된다. 별도 폴러가 이 테이블을 읽어 발행한다. 폴러는 행을 집는 일, 발행, 결과 기록을 세 단계로 나눴다. 락을 잡은 채 Kafka 응답을 기다리지 않으려는 것이고, 앞의 결제 흐름에서 "외부 호출은 트랜잭션 밖"으로 뺀 것과 같은 생각이다.

**받는 쪽(인박스).** 모든 이벤트에 `eventId` 를 넣는다. 주문 서비스가 배송, 지갑 이벤트를 받을 때는 `p_order_inbox` 에 `(event_id, consumer_group)` 을 먼저 기록하고, UNIQUE 위반이면 이미 처리한 메시지로 보고 건너뛴다. 결제 요청의 `Idempotency-Key` 도 같은 테이블에서 `(idempotency_key, purpose)` 로 막는다.

메시지 키는 주문 ID 라서 한 주문의 이벤트는 같은 파티션으로 간다. 소비 쪽 ack 는 DB 커밋이 끝난 뒤에 한다. 커밋이 실패하면 ack 가 나가지 않아 다시 배달된다.

### 남은 한계

- Kafka DLQ(DLT)는 구성하지 않았다. 리스너에서 처리할 수 없는 메시지는 로그를 남기고 건너뛴다.
- 5회 실패해 FAILED 가 된 아웃박스 행에 대한 알림이 없다.
- IN_PROGRESS 로 집은 뒤 pod 가 죽으면 되돌리는 복구 로직이 없다.

## 8. 그 밖의 판단

**상품 조회 캐시를 넣었다가 같은 날 뺐다.** 주문 생성의 상품 조회를 줄이려고 Caffeine 캐시를 포트 뒤에 넣었는데, 중고 상품은 한 상품에 구매자 한 명이라 같은 상품을 반복 조회하는 일이 거의 없어 효과가 없었다. 오히려 판매 상태가 바뀐 상품을 캐시로 읽어 중복 판매로 이어질 위험이 있어 되돌렸다. 대신 불필요한 SELECT 를 없애는 쪽(`saveNew()`)으로 갔다.

**재결제와 멱등 키.** 지갑은 `(주문 ID, 요청 종류)` 로 중복 차감을 막고 있었고, 주문은 잔액 부족 뒤 같은 주문을 다시 결제할 수 있어야 했다. 두 정책이 부딪혀서, 주문이 받은 멱등 키를 지갑 차감 요청에도 그대로 넘기기로 지갑 담당자와 합의했다. 같은 키의 재전송은 한 번만 처리되고, 새 키로 온 재결제는 새 요청으로 받는다.

---

## 9. API

| 메서드 | 경로 | 설명 |
|---|---|---|
| POST | `/api/v1/orders` | 주문 생성 |
| POST | `/api/v1/orders/{orderId}/payments` | 결제 요청 (`Idempotency-Key` 필수) |
| POST | `/api/v1/orders/{orderId}/cancellations` | 주문 취소 |
| POST | `/api/v1/orders/{orderId}/confirmations` | 구매 확정 |
| POST | `/api/v1/orders/{orderId}/returns` | 반송 요청 |
| GET | `/api/v1/orders/me` | 내 주문 목록 |
| GET | `/api/v1/orders/me/purchases` | 내 구매 목록 |
| GET | `/api/v1/orders/me/sales` | 내 판매 목록 |
| GET | `/api/v1/orders/{orderId}` | 주문 단건 조회 |
| GET | `/api/v1/admin/orders` | 전체 주문 목록 (관리자) |
| GET | `/api/v1/admin/orders/search` | 주문 검색 (관리자) |
| GET | `/api/v1/admin/orders/{orderId}/status-histories` | 상태 변경 이력 (관리자) |
| POST | `/api/v1/admin/orders/{orderId}/returns/decisions` | 반송 승인 / 거절 (관리자) |

상태를 바꾸는 요청은 `PATCH /orders/{id}` 로 상태 값을 받는 대신 `POST /orders/{id}/payments` 처럼 하위 리소스로 받는다. 클라이언트가 상태 값을 직접 정하지 못하게 하고, 요청 하나가 액션 하나에 대응하게 하려는 것이다.

## 10. Kafka 토픽

| 방향 | 토픽 | 시점 | 받는 쪽 / 보내는 쪽 |
|---|---|---|---|
| 발행 | `order.paid` | 결제 완료 | delivery-service |
| 발행 | `order.cancellation.requested` | 결제 후 취소 | wallet-service |
| 발행 | `order.wallet-settlement.requested` | 구매 확정 | wallet-service |
| 발행 | `order.product.sold-out` | 구매 확정 | product-service |
| 소비 | `delivery.started` | 배송 시작 → SHIPPING | delivery-service |
| 소비 | `delivery.completed` | 배송 완료 → DELIVERED | delivery-service |
| 소비 | `wallet.cancellation.completed` | 환불 완료 → CANCELLATION_COMPLETED | wallet-service |

## 11. DB

스키마 `p_order` 를 Liquibase 로 관리한다.

| 테이블 | 용도 |
|---|---|
| `p_order` | 주문 |
| `p_order_status_history` | 상태 변경 이력 (append-only) |
| `p_order_outbox` | 발행 대기 이벤트 |
| `p_order_inbox` | HTTP 멱등 키와 Kafka 소비 기록 |
| `p_payment_reconciliation` | 결제 재처리 큐 |

## 12. 실행과 테스트

```bash
./gradlew test        # 단위 테스트
./gradlew bootRun     # 실행
```

실행하려면 Config Server, Eureka, PostgreSQL, Kafka 가 떠 있어야 한다. 공통 모듈(`com.trustamarket:common`)을 GitHub Packages 에서 받으므로 패키지 읽기 권한이 있는 토큰이 필요하다.

## 13. 남은 과제

- Kafka DLQ 구성과 FAILED 아웃박스 알림
- 다중 pod 환경의 재처리 스케줄러 (#58), 비재시도 예외 분리 (#59), Saga 통합 테스트 (#60), 차감 후 취소된 주문의 환불 (#61)
- 반송 승인 이후의 환불 흐름
- 포트와 어댑터 경계를 검사하는 아키텍처 테스트
