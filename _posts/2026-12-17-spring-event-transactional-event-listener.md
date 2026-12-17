---
layout: post
title: "알림 하나 실패했다고 결제까지 취소된다면: 스프링 이벤트와 @TransactionalEventListener로 결합 끊기"
date: 2026-12-17 09:00:00 +0900
categories: [Spring]
tags: [spring-event, event-listener, transactional-event-listener, transaction, propagation]
mermaid: true
---

## 들어가며 (Situation)

오늘(12/17)은 `module01-spring-event` 프로젝트로 **스프링 이벤트**를 배웠다. 무대는 온라인 강의 수강 시스템이고, 화이트보드에 그려 둔 흐름은 이렇다.

> 결제하기 → **결제 완료됨** → (시스템) 수강 승인하기 → **수강 승인됨** → 알림

결제, 수강, 알림은 각각 다른 **바운디드 컨텍스트**다. 컨텍스트 맵에서 "결제 → 수강 관리"는 **Event로 연결한다**고 정해 두었다. 수업은 같은 기능을 세 번 다르게 만들면서, 왜 이벤트가 필요한지와 이벤트만으로는 부족한 점이 무엇인지를 보여 주었다.

| 섹션 | 방식 | 핵심 |
|------|------|------|
| section01 | 결제가 수강·알림을 **직접 호출** | 강한 결합 + 한 트랜잭션 |
| section02 | `ApplicationEventPublisher` + `@EventListener` | 코드 결합은 끊김, 트랜잭션은 그대로 |
| section03 | `@TransactionalEventListener` + `REQUIRES_NEW` | 커밋 **뒤에** 실행, 트랜잭션도 분리 |

한눈에 보면 이렇게 한 단계씩 풀어 나간다.

```mermaid
flowchart LR
    S1["section01<br/>직접 호출<br/>❌ 코드 결합<br/>❌ 트랜잭션 결합"] -->|이벤트 도입| S2["section02<br/>@EventListener<br/>✅ 코드 결합 해소<br/>❌ 트랜잭션 결합"]
    S2 -->|커밋 후 실행| S3["section03<br/>@Transactional<br/>EventListener<br/>✅ 코드 결합 해소<br/>✅ 트랜잭션 분리"]
```

모든 섹션이 같이 쓰는 결제·수강·알림 코드는 `common` 패키지에 있고, 섹션마다 `@Import(CommonConfig.class)`로 가져다 쓴다. 그래서 섹션끼리 서로의 리스너를 모른 채 따로 실습할 수 있다.

## 문제 상황 (Task)

section01의 결제 서비스는 다음과 같다. (수업 코드)

```java
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final PaymentRepository paymentRepository;
    // 다른 컨텍스트에 대한 의존성
    private final EnrollmentService enrollmentService;
    private final NotificationSender notificationSender;

    @Transactional
    public Payment pay(Long enrollmentId, int amount) {
        Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
        enrollmentService.approve(enrollmentId);                     // 수강 컨텍스트 직접 호출
        notificationSender.send(amount + "원 결제가 완료되었습니다.");   // 알림 컨텍스트 직접 호출
        return payment;
    }
}
```

겉보기엔 깔끔하지만 문제가 두 가지 있다.

| 문제 | 무슨 일이 생기나 |
|------|------------------|
| **결합** | 결제가 수강과 알림을 필드로 직접 안다. 결제 후 할 일(포인트 적립, 강사 알림…)이 늘 때마다 **결제 코드를 고쳐야** 한다. |
| **트랜잭션** | 결제 저장, 수강 승인, 알림이 **하나의 트랜잭션**이다. 알림이 실패하면 결제와 수강 승인까지 **모두 롤백**된다. |

의존 관계를 그려 보면 결제가 모든 것을 붙잡고 있다.

```mermaid
flowchart LR
    subgraph TX["하나의 트랜잭션 (@Transactional pay)"]
        P[PaymentService<br/>결제] -->|직접 호출| E[EnrollmentService<br/>수강 승인]
        P -->|직접 호출| N[NotificationSender<br/>알림]
    end
    X["포인트 적립? 강사 알림?"] -.->|추가될 때마다<br/>결제 코드 수정| P
```

두 번째 문제는 실습으로 확인했다. 알림 시스템은 가짜이고, `PUT /notification/fail-mode?enabled=true`로 장애를 흉내 낼 수 있다.

```http
### 알림 장애 모드 켜기
PUT http://localhost:8080/notification/fail-mode?enabled=true

### 2번 수강 결제 -> 500
POST http://localhost:8080/payments?enrollmentId=2&amount=100000
```

결과는 **500**이었다. `GET /payments`에 2번 결제가 없고, `GET /enrollments`에서 2번 수강도 `APPLIED` 그대로였다. 알림 하나 못 보냈다고 **돈을 낸 기록 자체가 사라진 것**이다.

```mermaid
sequenceDiagram
    actor U as 수강생
    participant P as PaymentService
    participant E as EnrollmentService
    participant N as NotificationSender
    U->>P: POST /payments
    P->>P: 결제 INSERT
    P->>E: approve()
    E-->>P: 수강 승인 UPDATE
    P->>N: send()
    N--xP: 💥 알림 장애
    P->>P: 결제 + 수강 승인 전부 롤백
    P-->>U: 500
```

과제는 두 가지다.

1. 결제는 "결제가 완료됐다"는 사실만 알리고, 누가 받는지는 몰라야 한다.
2. 알림이 실패해도 이미 끝난 결제는 남아 있어야 한다.

## 해결 과정 (Action)

### 1단계: 이벤트 객체 설계하기

먼저 "결제 완료됨"을 다른 컨텍스트에 전할 **이벤트 객체**를 만들었다.

```java
public record PaymentCompletedEvent(Long paymentId, Long enrollmentId, int amount) {
}
```

여기서 고민한 점은 **"무엇을 담을까"**였다.

| 선택지 | 장점 | 단점 |
|--------|------|------|
| `Payment` 엔티티를 그대로 넘김 | 편하다 | 받는 쪽이 결제의 **내부 구조에 묶인다** |
| **받는 쪽에 필요한 값만** 담은 `record` | 결제 내부가 바뀌어도 영향이 없다 | 필드를 직접 골라야 한다 |

수강은 `enrollmentId`, 알림은 `amount`, 관리자 알림은 `paymentId`가 필요하다. 그래서 그 셋만 담았다. 불변 객체가 필요하니 `record`가 잘 맞는다.

### 2단계: 이벤트 발행으로 바꾸기 (section02)

결제 서비스에서 `EnrollmentService`, `NotificationSender` 의존을 지우고 **이벤트 발행기** 하나만 받게 했다.

```java
private final ApplicationEventPublisher eventPublisher;

@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));

    eventPublisher.publishEvent(
            new PaymentCompletedEvent(payment.getPaymentId(), enrollmentId, amount)
    );

    log.info("[결제] 결제하기 메서드 끝 (아직 커밋 전)");
    return payment;
}
```

`publishEvent(객체)`를 부르면 스프링 컨테이너가 **그 타입을 파라미터로 받는 리스너**를 찾아서 호출한다. 결제는 이제 수강과 알림의 존재를 모른다.

```mermaid
flowchart LR
    P[PaymentService] -->|publishEvent| C(("스프링 컨테이너"))
    C -->|"PaymentCompletedEvent<br/>@Order(1)"| E[EnrollmentEventListener<br/>수강 승인]
    C -->|"@Order(2)"| N1[NotificationEventListener<br/>학생 알림]
    C -->|"@Order(3)<br/>amount ≥ 150000일 때만"| N2[NotificationEventListener<br/>관리자 알림]
```

화살표가 결제에서 **컨테이너 한 곳**으로만 나간다. 결제는 누가 듣는지 모르고, 구독자는 각자 알아서 붙는다.

받는 쪽은 `@EventListener`를 붙인 메서드다.

```java
@Component
@RequiredArgsConstructor
public class EnrollmentEventListener {

    private final EnrollmentService enrollmentService;

    @EventListener
    @Order(1) // 숫자가 작을수록 먼저 실행
    public void approve(PaymentCompletedEvent event) {
        enrollmentService.approve(event.enrollmentId());
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class NotificationEventListener {

    private final NotificationSender notificationSender;

    @EventListener
    @Order(2)
    public void notifyStudent(PaymentCompletedEvent event) {
        notificationSender.send(event.amount() + "원 결제가 정산 완료 되었습니다.");
    }

    // SpEL 조건이 참일 때만 실행: 15만원 이상이면 관리자에게도 알린다
    @EventListener(condition = "#event.amount >= 150000")
    @Order(3)
    public void notifyAdmin(PaymentCompletedEvent event) {
        notificationSender.send("[관리자] 고액 결제 - 결제 ID: " + event.paymentId() + " 특별 관리");
    }
}
```

이 단계에서 배운 속성들은 다음과 같다.

| 속성 | 역할 | 예시 |
|------|------|------|
| 메서드 파라미터 타입 | **어떤 이벤트를 받을지** 정한다 | `PaymentCompletedEvent event` |
| `@Order(n)` | 리스너가 여러 개일 때 **실행 순서** (작을수록 먼저) | 수강 1 → 학생 알림 2 → 관리자 알림 3 |
| `condition` | **SpEL 조건**이 참일 때만 실행 | `#event.amount >= 150000` |

"관리자 알림" 같은 새 구독자를 추가할 때 **결제 코드는 한 줄도 바뀌지 않았다.** 첫 번째 문제(결합)는 이렇게 해결됐다.

### 시행착오: 이벤트로 바꿨는데 여전히 롤백된다

같은 장애 실험을 section02에서 다시 했다. 결과는 **또 500**이었고, 2번 결제와 수강 승인이 모두 롤백됐다.

콘솔 로그를 보니 이유가 보였다. 리스너가 **같은 스레드(`nio-8080-exec-N`)**, **같은 트랜잭션(`PaymentService.pay`)** 이름으로 찍혀 있었다. 또 리스너 로그가 `"결제하기 메서드 끝 (아직 커밋 전)"`보다 **먼저** 나왔다.

`@EventListener`는 기본적으로 **동기**다. `publishEvent()` 자리에서 리스너 메서드를 바로 호출하는 것과 같다. 코드상으로는 결제와 알림이 떨어졌지만, 실행할 때는 여전히 한 트랜잭션 안에 있다.

```mermaid
sequenceDiagram
    participant P as PaymentService (TX 시작)
    participant E as EnrollmentEventListener
    participant N as NotificationEventListener
    P->>P: 결제 INSERT
    P->>E: publishEvent → 같은 스레드·같은 TX
    E-->>P: 수강 승인 UPDATE
    P->>N: 같은 스레드·같은 TX
    N--xP: 알림 실패 (예외)
    P->>P: 전체 롤백 (결제 + 수강 승인)
```

즉 **이벤트는 코드의 결합을 끊어 줄 뿐, 트랜잭션의 결합까지 끊어 주지는 않는다.** 두 번째 문제는 그대로 남았다.

### 3단계: 커밋된 뒤에 실행하기 (section03)

결제 서비스는 section02와 똑같이 두고, **리스너의 어노테이션만** `@TransactionalEventListener`로 바꿨다.

```java
@Component
@RequiredArgsConstructor
public class NotificationEventListener {

    private final NotificationSender notificationSender;

    @TransactionalEventListener // 기본값 phase = AFTER_COMMIT
    public void notifyStudent(PaymentCompletedEvent event) {
        notificationSender.send(event.amount() + "원 결제 완료!");
    }
}
```

`@TransactionalEventListener`는 이벤트를 발행한 **트랜잭션의 결과에 맞춰** 리스너를 실행한다. 언제 실행할지는 `phase`로 고른다.

| phase | 실행 시점 | 쓰임새 |
|-------|-----------|--------|
| `AFTER_COMMIT` (기본값) | 커밋에 **성공한 뒤** | 결제가 확정된 뒤에 수강 승인, 알림 |
| `AFTER_ROLLBACK` | 롤백된 뒤 | 실패 기록, 보상 처리 |
| `AFTER_COMPLETION` | 커밋이든 롤백이든 끝난 뒤 | 정리 작업 |
| `BEFORE_COMMIT` | 커밋 직전, **같은 트랜잭션 안** | 커밋 전에 꼭 함께 반영해야 하는 작업 |

추가로, 트랜잭션이 **없는** 곳에서 발행된 이벤트는 기본적으로 무시된다. 이때도 실행하려면 `fallbackExecution = true`를 준다.

```mermaid
flowchart LR
    A[결제 INSERT] --> B[publishEvent]
    B --> C{트랜잭션 결과}
    C -->|커밋 성공| D[AFTER_COMMIT 리스너 실행]
    C -->|롤백| E[AFTER_ROLLBACK 리스너 실행]
    D --> F[수강 승인 / 알림]
```

이제 로그 순서가 바뀌었다. `"결제하기 메서드 끝"`이 **먼저** 찍히고, 그 **다음에** 리스너가 실행된다.

### 시행착오: "수강 승인됨" 로그는 찍혔는데 DB는 그대로

수업 실습은 수강 승인 리스너에 먼저 `@TransactionalEventListener`**만** 붙여 보게 했다. 그러면 콘솔에는 `[수강] 수강 승인됨` 로그가 정상으로 찍힌다. 그런데 `GET /enrollments`를 보면 1번 수강이 **`APPLIED` 그대로**다. 예외도 없이 변경이 **조용히 사라진다**.

원인은 `AFTER_COMMIT` 시점의 상태에 있었다. 커밋은 끝났지만 원래 트랜잭션의 자원(커넥션, 영속성 컨텍스트)은 **아직 정리되지 않고 묶여 있다**. 이때 `@Transactional`(기본 전파 `REQUIRED`) 메서드인 `EnrollmentService.approve()`를 부르면, 새 트랜잭션을 시작하지 않고 **이미 커밋이 끝난 트랜잭션에 참여**해 버린다. 다시 커밋될 일이 없으니 변경도 DB에 반영되지 않는다.

스프링 공식 문서(`TransactionSynchronization#afterCommit`)도 같은 내용을 말한다.

> 이 시점에 실행되는 데이터 접근 코드는 별도 트랜잭션을 명시하지 않는 한 원래 트랜잭션에 계속 "참여"하며, 그 변경은 커밋되지 않는다. 그러니 `PROPAGATION_REQUIRES_NEW`를 쓰라. (공식 문서 내용을 요약해 옮김)

그래서 리스너에 `REQUIRES_NEW`를 붙여 **완전히 새 트랜잭션**에서 수강을 승인하게 했다.

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW) // 기존 TX에서 벗어나 새 TX로
public void approve(PaymentCompletedEvent event) {
    enrollmentService.approve(event.enrollmentId());
}
```

`EnrollmentService`는 로그에 `TransactionSynchronizationManager.getCurrentTransactionName()`을 찍는다. 이 값이 `PaymentService.pay`에서 **`EnrollmentEventListener.approve`**로 바뀐 것을 보고 새 트랜잭션이 열렸음을 확인했다.

참고로 스프링 6.1부터는 `@TransactionalEventListener`에 `@Transactional`을 함께 붙일 때 `REQUIRES_NEW`나 `NOT_SUPPORTED`만 허용한다. `REQUIRED`를 붙이면 실행할 때 오류가 난다. 위의 함정을 프레임워크가 막아 주는 셈이다.

```mermaid
sequenceDiagram
    participant P as PaymentService (TX1)
    participant DB as Database
    participant E as EnrollmentEventListener (TX2, REQUIRES_NEW)
    participant N as NotificationEventListener
    P->>DB: 결제 INSERT
    P->>P: publishEvent (리스너 실행은 보류)
    P->>DB: TX1 커밋 ✅
    P->>E: AFTER_COMMIT
    E->>DB: 수강 승인 UPDATE + TX2 커밋 ✅
    P->>N: AFTER_COMMIT
    N--xN: 알림 실패 → 로그만 남음
```

## 결과 (Result)

세 섹션에서 같은 시나리오(알림 장애 모드에서 2번 수강 결제)를 돌린 결과다.

| 항목 | section01 직접 호출 | section02 `@EventListener` | section03 `@TransactionalEventListener` |
|------|---------------------|----------------------------|------------------------------------------|
| 결제가 아는 컨텍스트 | 수강, 알림 (2개) | **0개** | **0개** |
| 새 구독자 추가 시 결제 코드 수정 | 필요 | 불필요 | 불필요 |
| 리스너 실행 시점 | — | 발행 즉시, 같은 TX | **커밋 후** |
| 알림 장애 시 응답 | 500 | 500 | **200** |
| 2번 결제 저장 | 롤백 | 롤백 | **저장됨** |
| 2번 수강 상태 | `APPLIED` | `APPLIED` | **`APPROVED`** |

`AFTER_COMMIT` 리스너에서 난 예외는 호출한 쪽에 전달되지 않고 **로그로만 남는다**. 그래서 알림이 실패해도 응답은 200이었다.

정리하면, 리스너를 고를 때는 이렇게 판단하면 된다.

```mermaid
flowchart TD
    A[이벤트를 받아 할 일이 있다] --> B{발행한 쪽과<br/>함께 롤백돼야 하나?}
    B -->|예: 같이 성공·실패| C["@EventListener<br/>(같은 트랜잭션, 동기)"]
    B -->|아니오: 확정된 뒤에만| D["@TransactionalEventListener<br/>(AFTER_COMMIT)"]
    D --> F{리스너에서<br/>DB를 바꾸나?}
    F -->|예| G["+ @Transactional(REQUIRES_NEW)"]
    F -->|아니오: 알림 등| H[그대로 사용]
```

### 배운 점

- **이벤트는 코드의 결합을 끊고, `@TransactionalEventListener`는 실행 시점을 끊는다.** 둘 중 하나만으로는 부족했다.
- `@EventListener`는 기본적으로 **동기·같은 트랜잭션**이다. "이벤트니까 따로 돌겠지"라고 생각하면 안 된다.
- `AFTER_COMMIT`에서 DB를 바꾸려면 **`REQUIRES_NEW`**가 필요하다. 없으면 예외도 없이 변경이 사라진다. 로그만 믿지 말고 **DB를 직접 확인**해야 한다는 것도 배웠다.
- 반대로 생각할 점도 있다. 커밋 뒤에 실행된 알림이 실패하면 그 사실이 로그로만 남는다. **알림을 놓쳐도 다시 보낼 방법**은 아직 없다. 이 문제는 아래의 Outbox 패턴과 이어진다.

## 더 학습하면 좋은 개념

- **`@Async`와 `@EnableAsync`** — 지금 리스너는 커밋 뒤에 실행될 뿐, 여전히 요청 스레드에서 돈다. 알림이 느리면 응답도 느려진다. 리스너를 별도 스레드에서 돌리는 다음 단계다.
- **트랜잭셔널 아웃박스(Transactional Outbox) 패턴** — 이벤트를 결제와 같은 트랜잭션으로 DB에 저장해 두고 나중에 발행한다. `AFTER_COMMIT` 리스너가 실패하거나 서버가 죽어도 이벤트를 잃지 않는 방법이다.
- **트랜잭션 전파(Propagation) 전체** — `REQUIRED`, `REQUIRES_NEW`, `NESTED`, `NOT_SUPPORTED`의 차이를 알면 오늘 같은 "조용히 사라지는 변경"을 미리 막을 수 있다.
- **DDD의 도메인 이벤트와 바운디드 컨텍스트** — 오늘 화이트보드의 "결제 완료됨", 컨텍스트 맵이 나온 배경이다. 어떤 변경을 이벤트로 알려야 하는지 판단하는 기준이 된다.
- **메시지 브로커(Kafka, RabbitMQ)** — 스프링 이벤트는 한 애플리케이션 안에서만 전달된다. 서비스가 나뉘면 브로커로 이벤트를 주고받는다.

## 참고 자료

- [Spring Framework 공식 문서 - Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring Framework 공식 문서 - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Framework 공식 문서 - Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Javadoc - TransactionalEventListener](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)
- [Javadoc - TransactionSynchronization#afterCommit](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html#afterCommit())
