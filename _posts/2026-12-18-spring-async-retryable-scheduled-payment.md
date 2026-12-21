---
layout: post
title: "결제 시스템이 3초씩 걸리면 수강생도 3초를 기다려야 할까: @Async, @Retryable, @Scheduled로 결제 흐름 나누기"
date: 2026-12-18 09:00:00 +0900
categories: [Spring]
tags: [spring-async, completablefuture, retryable, scheduled, idempotency]
mermaid: true
---

## 들어가며 (Situation)

어제(12/17)는 스프링 이벤트로 결제와 수강·알림의 **결합**을 끊었다. 그런데 글 마지막에 남긴 숙제가 있었다. 리스너가 커밋 뒤에 실행되긴 하지만 **여전히 요청 스레드에서 돈다**는 점이다. 알림이 느리면 응답도 그만큼 느려진다.

오늘(12/18)은 `module02-async` 프로젝트로 이 숙제를 다뤘다. 이벤트 스토밍 보드에 붙어 있던 Hot Spot 하나가 출발점이다.

> "결제 시스템 응답이 늦거나 실패하면 수강은 어떻게 되나요?"

수업은 세 섹션으로 나뉜다.

| 섹션 | 주제 | 핵심 도구 |
|------|------|-----------|
| section01 | 알림을 다른 스레드에서 보내기 | `@EnableAsync`, `@Async`, `CompletableFuture`, 스레드 풀 |
| section02 | 결제 시스템(3초)을 기다리지 않고 응답하기 | `@Async` + `thenAccept`, 202 Accepted, polling |
| section03 | 결제 시스템이 응답하지 않을 때 | `@Retryable`(바로 재시도), `@Scheduled`(나중에 재확인), 멱등성 |

## 문제 상황 (Task)

### 1. 느린 작업이 응답을 붙잡는다

section01의 동기 알림은 2초가 걸린다. 요청 스레드가 알림을 직접 보내니 사용자도 2초를 기다린다. (수업 코드)

```java
public void sendSync(String to) {
    sleep(2000);
    log.info("[알림] {} 에게 발송 완료", to);
}
```

결제는 더 심각하다. 가짜 결제 시스템은 응답에 **3초**가 걸린다. 결제 버튼을 누른 수강생이 3초 동안 아무 반응 없는 화면을 보게 된다.

### 2. 외부 시스템은 언제든 늦거나 실패한다

해결해야 할 조건을 정리하면 이렇다.

| 조건 | 설명 |
|------|------|
| 응답 시간 | 수강생은 결제 시스템의 3초를 기다리지 않아야 한다 |
| 결과 반영 | 결제 결과(승인·거절)는 나중에라도 DB에 정확히 남아야 한다 |
| 일시적 장애 | 응답 시간 초과는 잠시 뒤에 다시 하면 성공할 수 있다 |
| 업무상 거절 | 카드 한도 초과는 몇 번을 다시 해도 결과가 같다 |
| 서버 종료 | 결과를 기다리던 중 서버가 꺼져도 결제가 어정쩡한 상태로 남으면 안 된다 |

## 해결 과정 (Action)

### 1단계: `@Async`로 다른 스레드에 맡기기 (section01)

먼저 실행 클래스에 `@EnableAsync`를 붙여 기능을 켜고, 오래 걸리는 메서드에 `@Async`를 붙였다. (수업 코드)

```java
@SpringBootApplication
@EnableAsync
public class Section01Application { ... }

@Async
public void sendAsync(String to) {
    sleep(2000);
    log.info("[알림] {} 에게 발송 완료", to);
}
```

`@Async`는 **프록시**가 메서드 호출을 가로채 스레드 풀에 넘기는 방식이다. 호출한 쪽은 결과를 기다리지 않고 바로 다음 줄로 넘어간다. 그래서 응답이 2초에서 몇 ms로 줄고, 알림 로그의 스레드 이름이 `nio-8080-exec-N`(요청 스레드)에서 `async-N`(풀 스레드)으로 바뀐다.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as 요청 스레드
    participant P as 프록시
    participant A as async-1 스레드
    C->>R: POST /notifications/async
    R->>P: sendAsync("홍길동")
    P->>A: 작업을 스레드 풀에 넘김
    P-->>R: 바로 반환
    R-->>C: "응답까지 N ms"
    Note over A: 2초 뒤 알림 발송 완료 로그
```

#### 결과가 필요하면 `CompletableFuture`

이메일과 문자를 동시에 보내고 둘 다 끝난 뒤 응답하고 싶을 때는 반환 타입을 `CompletableFuture`로 바꾼다. (수업 코드)

```java
@Async
public CompletableFuture<String> send(String channel, String to) {
    sleep(2000);
    return CompletableFuture.completedFuture(channel + " 발송 완료");
}

// 컨트롤러
CompletableFuture<String> email = notificationService.send("이메일", to);
CompletableFuture<String> sms = notificationService.send("문자", to);
String result = email.join() + ", " + sms.join();   // 둘 다 끝날 때까지 기다린다
```

두 작업이 서로 다른 스레드에서 **동시에** 돌기 때문에 2초 + 2초가 아니라 2초 만에 끝난다. `join()`은 결과가 올 때까지 기다리는 메서드라서, 기다려야 할 때만 부른다.

#### 시행착오 1: void 메서드의 예외는 어디로 갔나

`sendWithError()`는 0.5초 뒤 예외를 던지는데, 요청은 **성공**으로 끝난다. 예외는 콘솔에만 남는다.

공식 문서도 같은 내용을 설명한다. void 반환 `@Async` 메서드의 예외는 호출한 쪽으로 전달할 방법이 없어서, 기본으로는 **로그만 남긴다**. 처리하려면 `AsyncUncaughtExceptionHandler`를 등록해야 한다. 반대로 `CompletableFuture`를 반환하면 예외가 그 Future에 담겨 호출한 쪽이 처리할 수 있다.

#### 시행착오 2: 같은 클래스에서 부르면 `@Async`가 안 걸린다

```java
public void sendTwice(String to) {
    sendAsync(to);   // this.sendAsync() -> 프록시를 거치지 않는다
    sendAsync(to);
}
```

이 요청은 **4초**가 걸리고 로그도 요청 스레드에서 찍힌다. `this`로 부르면 프록시를 거치지 않기 때문이다. `@Transactional`이 같은 클래스 안에서 안 먹히는 것과 같은 이유다. 공식 문서도 프록시 모드에서는 같은 클래스 안의 호출을 가로챌 수 없다고 적고 있다.

#### 스레드 풀은 무한하지 않다

`application.yaml`에서 스레드 풀 크기를 일부러 작게 잡았다. (수업 코드)

```yaml
spring:
  task:
    execution:
      thread-name-prefix: async-
      pool:
        core-size: 2
        queue-capacity: 10
        max-size: 4
```

작업이 들어오면 아래 순서로 처리된다.

```mermaid
flowchart LR
    A[작업 도착] --> B{core 2개 중<br/>빈 스레드?}
    B -->|예| R[바로 실행]
    B -->|아니오| C{큐 10칸<br/>남았나?}
    C -->|예| Q[큐에서 대기]
    C -->|아니오| D{스레드 4개<br/>미만?}
    D -->|예| T[스레드 추가 후 실행]
    D -->|아니오| X[TaskRejectedException]
```

그래서 한 번에 20건을 넣으면 **14건 접수, 6건 거절**이 된다. (스레드 4개가 실행 + 큐 10칸) 스레드는 큐가 꽉 찬 **뒤에야** 늘어난다는 점이 의외였다. 수업 주석으로는 이 설정을 하지 않으면 core 8개에 큐 크기 제한이 없다. 그러면 스레드는 늘지 않고 큐에 끝없이 쌓인다. Spring Boot 공식 문서에도 기본 풀이 core 스레드 8개를 쓴다고 나와 있다.

### 2단계: 결제를 기다리지 않고 응답하기 (section02)

결제 흐름은 "결제 시작됨까지만 저장하고 바로 응답"으로 바꿨다. (수업 코드)

```java
@PostMapping
@ResponseStatus(HttpStatus.ACCEPTED)
public Payment pay(@RequestParam Long enrollmentId, @RequestParam int amount) {
    Payment payment = paymentService.start(enrollmentId, amount);   // 1. REQUESTED 저장, 커밋까지 끝남

    paymentGateway.approve(payment.getPaymentId(), payment.getAmount())  // 2. 다른 스레드에서 3초
            .thenAccept(approved ->                                      // 3. 결과가 오면 반영
                    paymentService.finish(payment.getPaymentId(), approved));

    return payment;                                                      // 4. 기다리지 않고 202 응답
}
```

결과는 `GET /payments/{paymentId}`로 다시 조회해서 확인한다(polling). 3초 뒤에 조회하면 `COMPLETED`, 거절 모드에서는 `FAILED`가 나온다.

```mermaid
sequenceDiagram
    participant C as 수강생
    participant S as PaymentController
    participant DB as DB
    participant G as 결제 시스템 (async)
    C->>S: POST /payments
    S->>DB: INSERT (REQUESTED) + 커밋
    S->>G: approve() 비동기 호출
    S-->>C: 202 Accepted (REQUESTED)
    Note over G: 3초
    G-->>S: thenAccept(true)
    S->>DB: UPDATE (COMPLETED)
    C->>S: GET /payments/1
    S-->>C: COMPLETED
```

여기서 두 가지를 짚었다.

- **`start()`의 커밋이 끝난 뒤에 결제 시스템을 부른다.** 커밋 전에 다른 스레드가 결제를 찾으면 아직 저장되지 않아 찾을 수 없다. 어제 배운 `AFTER_COMMIT`과 같은 고민이다.
- **결제 시작 → 결제 시스템 호출은 이벤트로 나누지 않았다.** 둘 다 결제 컨텍스트 안의 일이라서다. 이벤트는 컨텍스트 사이를 이을 때 쓰고, 같은 컨텍스트 안에서 느린 작업만 떼어 낼 때는 `@Async`로 충분하다.

| 항목 | 스프링 이벤트 (12/17) | `@Async` (12/18) |
|------|----------------------|------------------|
| 푸는 문제 | 코드·트랜잭션 결합 | 느린 작업이 응답을 붙잡는 것 |
| 실행 스레드 | 기본은 같은 스레드 | 스레드 풀의 다른 스레드 |
| 쓰는 곳 | 결제 → 수강처럼 컨텍스트 사이 | 결제 → 결제 시스템처럼 컨텍스트 안 |

### 3단계: 응답이 없을 때 (section03)

남은 질문은 "결제 시스템이 아예 응답하지 않으면?"이다. 수업은 **바로 재시도**와 **나중에 재확인** 두 단계로 나눴다.

#### 바로 재시도: `@Retryable`

Spring Framework 7부터는 별도 라이브러리 없이 `@Retryable`을 쓸 수 있다. `@EnableResilientMethods`로 기능을 켠다. (수업 코드)

```java
@EnableAsync
@EnableScheduling       // @Scheduled
@EnableResilientMethods // @Retryable
@SpringBootApplication
public class Section03Application { ... }

@Async
@Retryable(includes = GatewayTimeoutException.class, maxRetries = 3, delay = 500, multiplier = 2)
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

| 속성 | 값 | 의미 |
|------|----|------|
| `includes` | `GatewayTimeoutException` | 응답 시간 초과일 때만 재시도. 다른 예외는 바로 실패 |
| `maxRetries` | 3 | 첫 호출을 빼고 최대 3번 더 → 총 4번 호출 |
| `delay` | 500 | 첫 재시도는 0.5초 뒤 |
| `multiplier` | 2 | 0.5초 → 1초 → 2초로 간격을 늘림 (지수 백오프) |

간격을 늘리는 이유는 이미 힘든 결제 시스템에 요청을 쏟아붓지 않기 위해서다. `@Async`와 함께 쓰면 재시도도 비동기 스레드 안에서 일어난다. 사용자는 이미 202를 받았으니 기다리지 않는다. 대신 재시도하는 동안 `async` 스레드 하나를 계속 붙잡는다.

**재시도할 실패와 하지 않을 실패를 나누는 것**이 이 단계의 핵심이었다.

| 실패 | 예시 | 다시 하면? | 재시도 |
|------|------|------------|--------|
| 일시적 장애 | 응답 시간 초과, 연결 끊김 | 성공할 수 있다 | O |
| 업무상 거절 | 카드 한도 초과 | 결과가 같다 | X |

#### 재시도하면 두 번 결제되지 않을까: 멱등성

응답 시간 초과는 "실패"가 아니라 **"결과를 모름"**이다. 결제 시스템은 이미 승인했는데 응답만 늦었을 수도 있다. 그 상태로 다시 요청하면 **이중 결제** 위험이 있다.

그래서 `paymentId`를 멱등 키로 보낸다. 가짜 결제 시스템은 `computeIfAbsent`로 같은 `paymentId`를 한 번만 처리한다. (수업 코드)

```java
boolean approved = results.computeIfAbsent(paymentId, id -> {
    log.info("[결제 시스템] 결제 처리 (paymentId 당 한 번만 실행된다.)");
    return !rejectMode;
});
```

엔티티 쪽도 같은 생각으로 막아 두었다. `REQUESTED`일 때만 상태를 바꾸므로 재시도와 스케줄러가 같은 결제를 두 번 반영해도 결과가 바뀌지 않는다.

```java
public void finish(boolean approved) {
    if (status != Status.REQUESTED) {
        return;
    }
    this.status = approved ? Status.COMPLETED : Status.FAILED;
}
```

재시도를 다 써도 응답이 없으면 `exceptionally`에서 **실패로 단정하지 않고** `REQUESTED`로 남긴다.

#### 나중에 재확인: `@Scheduled`

`REQUESTED`로 남은 결제는 스케줄러가 주기적으로 찾아서 결제 시스템에 결과를 **조회**한다. (수업 코드)

```java
@Scheduled(fixedDelay = 5000)
@Transactional
public void recheckRequestedPayments() {
    List<Payment> payments = paymentRepository.findByStatusAndRequestedAtBefore(
            Payment.Status.REQUESTED, LocalDateTime.now().minusSeconds(15));

    for (Payment payment : payments) {
        Boolean approved = paymentGateway.findResult(payment.getPaymentId());
        payment.finish(approved);
    }
}
```

- **15초**는 재시도에 걸리는 최대 시간보다 넉넉하게 잡은 값이다. 아직 재시도 중인 결제를 건드리지 않기 위해서다.
- `fixedDelay`는 이전 실행이 **끝나고** 5초 뒤에, `fixedRate`는 이전 실행이 **시작하고** 5초마다 실행한다. 작업이 길어져도 겹치지 않게 `fixedDelay`를 골랐다.
- 스케줄러 스레드는 기본 **1개**다. 작업 하나가 오래 걸리면 다른 `@Scheduled` 작업도 밀린다.
- 서버를 여러 대 띄우면 모든 서버에서 동시에 돈다. 실무에서는 ShedLock 같은 도구로 한 서버만 실행하게 한다.

```mermaid
flowchart TD
    A[결제하기] --> B[REQUESTED 저장 · 202 응답]
    B --> C[결제 시스템 호출 async]
    C -->|승인/거절 응답| D[COMPLETED / FAILED]
    C -->|응답 시간 초과| E{"@Retryable<br/>남은 재시도?"}
    E -->|예: 0.5s→1s→2s| C
    E -->|아니오| F[REQUESTED 로 둠]
    F --> G["@Scheduled 5초마다<br/>15초 넘은 REQUESTED 찾기"]
    G --> H{결제 시스템 기록?}
    H -->|true/false| D
    H -->|없음| I[요청이 도착하지 않음 → FAILED]
```

#### 시행착오 3: "기록이 없으면 실패"인데 코드는 그렇게 동작할까

코드를 다시 읽다가 한 군데가 마음에 걸렸다. 주석은 "기록이 없으면(null) 실패로 처리한다"고 하는데, 코드는 `Boolean`을 그대로 넘긴다.

```java
Boolean approved = paymentGateway.findResult(payment.getPaymentId()); // 기록이 없으면 null
payment.finish(approved);   // finish(boolean approved) -> null 언박싱
```

`finish`의 파라미터는 기본형 `boolean`이다. `null`인 `Boolean`이 기본형으로 바뀌는 순간 `NullPointerException`이 난다. 이 메서드는 `@Transactional`이라 예외가 나면 그 회차에 처리한 결제가 **모두 롤백**된다. 5초 뒤에도 같은 결제에서 다시 터지니, 서버가 꺼졌다 켜진 경우(가짜 결제 시스템의 메모리 기록이 사라진 경우) 결제가 계속 `REQUESTED`로 남을 수 있다.

주석 의도대로라면 `null`을 명시적으로 실패로 바꿔야 한다. (예시 코드)

```java
Boolean approved = paymentGateway.findResult(payment.getPaymentId());
// 기록이 없다 = 요청이 도착하지 않았다 = 돈이 빠져나가지 않았다 -> 실패
payment.finish(Boolean.TRUE.equals(approved));
```

이 부분은 실습 마지막 "서버가 꺼지면?" 시나리오를 돌려서 직접 확인해 볼 예정이다.

## 결과 (Result)

수업 자료(`http/*.http`)에 적힌 기대 결과를 정리하면 이렇다.

| 시나리오 | Before | After |
|----------|--------|-------|
| 알림 1건 | 응답까지 약 2,000ms (요청 스레드) | 몇 ms (`async-N` 스레드) |
| 이메일 + 문자 | 2초 + 2초 = 4초 | 동시에 실행, 약 2초 |
| 결제하기 | 결제 시스템 3초를 기다림 | 바로 202 응답, 3초 뒤 조회하면 COMPLETED |
| 응답 시간 초과 2번 | 실패 | 재시도 끝에 COMPLETED, "결제 처리"는 한 번만 |
| 응답 시간 초과 10번 | 결과를 모르는 채 방치 | REQUESTED → 약 20초 뒤 스케줄러가 COMPLETED로 마무리 |
| 결제 거절 | - | 승인 요청 1번, 바로 FAILED (재시도 안 함) |
| 20건 한꺼번에 | - | 14건 접수, 6건 거절 (core 2 · queue 10 · max 4) |

### 배운 점

- **`@Async`는 기다림을 없애지 않고 옮긴다.** 사용자는 기다리지 않지만 스레드 풀의 스레드가 대신 기다린다. 그래서 풀 크기와 거절 정책을 정해 두지 않으면 문제가 다른 곳에서 터진다.
- **`@Async`도 프록시다.** 같은 클래스 안 호출, void 메서드의 예외 처리는 `@Transactional`을 배울 때와 같은 함정이다.
- **응답 시간 초과는 실패가 아니라 "모름"이다.** 이 한 문장이 재시도 범위, 멱등 키, `REQUESTED`로 남기는 결정, 스케줄러 재확인까지 전부 설명한다.
- **재시도는 "지금"과 "나중"으로 나눈다.** 몇 초 안의 일시적 장애는 `@Retryable`이, 그보다 긴 장애나 서버 종료는 `@Scheduled`가 맡는다.

## 더 학습하면 좋은 개념

- **`AsyncConfigurer`와 `AsyncUncaughtExceptionHandler`** — void `@Async` 메서드의 예외를 로그 대신 알림이나 재처리로 연결하는 방법이다. 오늘 콘솔에만 남던 예외를 다룰 수 있게 된다.
- **`ThreadPoolTaskExecutor`의 거절 정책(RejectedExecutionHandler)** — 20건 중 6건이 그냥 버려졌다. `CallerRunsPolicy`처럼 호출한 스레드가 대신 실행하는 정책과 비교해 보면 풀 설계 감각이 생긴다.
- **서킷 브레이커(Circuit Breaker)** — 재시도는 장애가 짧을 때 효과적이다. 결제 시스템이 오래 죽어 있으면 호출 자체를 잠시 막는 서킷 브레이커가 다음 단계다. Spring Framework 7의 `@ConcurrencyLimit`도 함께 보면 좋다.
- **결제 대행사(PG)의 멱등 키와 웹훅** — 실제 PG는 멱등 키 헤더와 결과 통보(웹훅)를 제공한다. 오늘의 polling과 스케줄러 재확인을 실무에서는 어떻게 대신하는지 알 수 있다.
- **ShedLock 같은 분산 락** — 서버가 여러 대일 때 `@Scheduled` 작업이 한 서버에서만 돌게 하는 방법이다.

## 참고 자료

- [Spring Framework 공식 문서 - Task Execution and Scheduling (`@Async`, `@Scheduled`)](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Framework 공식 문서 - Resilience Features (`@Retryable`)](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Spring Boot 공식 문서 - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Java 공식 문서 - CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
