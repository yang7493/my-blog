---
layout: post
title: "서버는 멀쩡한데 결제는 실패하고 있다면: Actuator와 커스텀 메트릭으로 비즈니스 지표 만들기"
date: 2026-12-22 09:00:00 +0900
categories: [Spring]
tags: [actuator, micrometer, custom-metrics, observability, aop]
mermaid: true
---

## 들어가며 (Situation)

지난 수업까지는 수강 신청 LMS에 이벤트, [비동기 결제]({{ site.baseurl }}{% post_url 2026-12-18-spring-async-retryable-scheduled-payment %}), [캐시]({{ site.baseurl }}{% post_url 2026-12-21-spring-cache-caffeine-ttl-cacheput-evict %})를 붙였다. 모두 **기능을 만드는** 일이었다. 오늘(12/22)은 같은 LMS로 방향을 바꿨다.

> **구현 위주의 개발자가 아니라, 운영 위주의 개발자.**

기능이 돌아가게 만드는 데서 끝나지 않고, 돌아가는 서비스가 지금 어떤 상태인지 **숫자로 보고 판단하는** 개발자가 되자는 이야기다. 오늘의 핵심 키워드는 네 가지였다.

| 키워드 | 이 글에서 다루는 곳 |
|--------|--------------------|
| Actuator로 시스템 지표가 노출된다 | 1단계 |
| 데이터로 의사결정하기 위한 핵심 비즈니스 지표 설계 | 2단계 |
| 커스텀 메트릭으로 비즈니스 지표 구현 | 3 ~ 5단계 |
| Interceptor · AOP로 모듈화해 유지보수하기 쉬운 구조 | 3 ~ 5단계 |

## 문제 상황 (Task)

결제하기 API는 결제 시스템의 응답(3초)을 기다리지 않고 바로 `202 Accepted`를 돌려준다. 결제 결과는 나중에 다른 스레드에서 정해진다. 그래서 이런 일이 생긴다.

- 결제 시스템이 **모든 결제를 거절**해도 API 응답은 전부 `202`다.
- CPU도 메모리도 정상이다. 에러 로그도 없다.
- 그런데 수강생은 아무도 결제에 성공하지 못한다.

서버만 보면 건강하고, 서비스만 보면 장애다. 풀어야 할 조건을 정리하면 이렇다.

| 조건 | 설명 |
|------|------|
| 시스템 상태 | 서버와 외부 시스템이 살아 있는지 밖에서 볼 수 있어야 한다 |
| 비즈니스 상태 | "결제가 잘 되고 있나?"에 숫자로 답할 수 있어야 한다 |
| 유지보수 | API가 늘어날 때마다 측정 코드를 복사해 붙이고 싶지 않다 |
| 보안 | 운영 정보가 수강생(인터넷)에게 보이면 안 된다 |

## 해결 과정 (Action)

### 1단계: 시스템 지표는 Actuator가 이미 내보내고 있다

`spring-boot-starter-actuator` 의존성을 더하면 서버 안의 상태를 HTTP로 볼 수 있다. 웹으로는 기본으로 `health`만 열려 있어서, 볼 것만 골라 연다. (수업 코드)

```yaml
management:
  server:
    port: 8081            # Actuator는 관리 포트에만 연다
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers
  endpoint:
    health:
      show-details: always   # 사내망에만 여는 포트라서 세부 정보를 보여 준다
```

포트를 나눈 이유는 보는 사람이 달라서다. API 포트(8080)는 수강생에게, 관리 포트(8081)는 운영자와 모니터링 도구에만 연다. 실제로 API 포트로 `/actuator/health`를 부르면 `404`가 나온다.

| 엔드포인트 | 답해 주는 질문 | 확인한 것 |
|------------|----------------|-----------|
| `/health` | 서버와 외부 시스템이 살아 있나? | DB, 디스크, 결제 시스템 상태 |
| `/metrics` | 메모리, CPU, 요청 수는? | 코드를 한 줄도 안 썼는데 이름이 60개쯤 나온다 |
| `/loggers` | 지금 로그를 더 자세히 볼 수 있나? | 재시작 없이 `INFO` → `DEBUG`로 바뀐다 |

#### health에 결제 시스템 더하기

`health`는 우리 서버와 DB는 알아도 **외부 결제 시스템**은 모른다. `HealthIndicator`를 구현하면 항목을 더할 수 있다. (수업 코드)

```java
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGateway paymentGateway;

    @Override
    public Health health() {
        return paymentGateway.isFailMode()
                ? Health.down().withDetail("message", "결제 시스템이 결제를 거절하고 있다.").build()
                : Health.up().build();
    }
}
```

빈 이름에서 `HealthIndicator`를 뺀 `paymentGateway`가 항목 이름이 된다. 결제 시스템을 거절 모드로 바꾸고 다시 부르면, DB와 디스크가 모두 `UP`이어도 전체 상태가 `DOWN`이 되고 응답 코드는 `503`이 된다. 모니터링 도구는 이 503을 보고 알림을 보낼 수 있다.

주의할 점도 있다. Spring Boot 문서는 쿠버네티스의 **liveness**(살아 있는지) 검사에 외부 시스템 상태를 넣지 말라고 한다. 결제 시스템이 멈췄다고 멀쩡한 우리 서버까지 재시작되면 장애가 더 커지기 때문이다.

### 2단계: 코드보다 먼저, 무엇을 셀지 정하기

기본 지표 60개 중에 "결제가 잘 되고 있나?"에 답하는 것은 없다. `http.server.requests`에는 요청 수와 시간이 있지만, **결제 도메인**이라는 말도 **결제 실패**라는 말도 없다. 비즈니스의 의미는 우리가 붙여야 한다.

그래서 메트릭 이름이 아니라 **질문**에서 시작했다. 숫자를 보고 나서 할 행동이 없다면, 그 지표는 만들 이유가 없다.

| 질문 | 지표 | 숫자를 보고 내릴 결정 |
|------|------|----------------------|
| 어느 도메인의 API가 느린가? | `lms.api{domain, api, status}` | 어디부터 튜닝할지 |
| 어떤 비즈니스 동작이 느리거나 실패하나? | `lms.command{domain, command, exception}` | 어느 서비스 메서드를 고칠지 |
| 우리가 느린가, 외부가 느린가? | `lms.external{system, exception}` | 우리 코드를 볼지, 결제사에 연락할지 |
| 진짜 서버 오류가 얼마나 되나? | `lms.api.errors{domain, status, exception}` | 장애로 대응할지 |
| **결제가 성공하고 있나?** | `lms.payment.results{result}` | 결제를 잠시 막을지, 안내를 띄울지 |

마지막 줄이 이 서비스의 **핵심 비즈니스 지표**다. 결제 성공률은 이렇게 계산한다.

> 결제 성공률 = `completed` ÷ (`completed` + `failed`)

### 3단계: 어디서 셀지 정하기

가장 먼저 떠오르는 방법은 컨트롤러 안에서 재는 것이다. 수업 코드에도 이 시도가 주석으로 남아 있다.

```java
@GetMapping("/courses")
public List<Course> courses() {
//        Timer.Sample timer = Timer.start(meterRegistry);
    return courseRepository.findAll();
}
```

이렇게 하면 API가 20개일 때 측정 코드도 20벌이 된다. 태그 이름 하나를 바꾸려면 20곳을 고쳐야 한다. 그래서 **측정하려는 범위**에 맞춰 위치를 나눴다.

| 위치 | 볼 수 있는 것 | 못 보는 것 | 맡긴 지표 |
|------|---------------|------------|-----------|
| Interceptor | 모든 웹 요청, 최종 상태 코드 | 다른 스레드의 작업 | `lms.api` |
| AOP | 스프링 빈의 메서드(스레드와 상관없이) | 결과값의 비즈니스 의미 | `lms.command`, `lms.external` |
| `@RestControllerAdvice` | 컨트롤러에서 올라온 예외 | 예외 없이 끝난 실패 | `lms.api.errors` |
| 도메인 코드 | 결과의 의미(완료 / 실패) | - | `lms.payment.results` |

결제 한 건이 지나가는 길에 놓고 보면 역할이 분명해진다.

```mermaid
sequenceDiagram
    participant C as 수강생
    participant I as Interceptor
    participant S as PaymentService
    participant G as 결제 시스템 (비동기)
    C->>I: POST /payments
    I->>S: start() 결제 시작됨 저장
    Note over S: AOP가 lms.command 기록 (start)
    S-->>I: 결제 번호
    I-->>C: 202 (기다리지 않음)
    Note over I: lms.api 기록 (202)
    Note over G: 다른 스레드에서 3초
    Note over G: AOP가 lms.external 기록 (약 3초)
    G->>S: finish(approved)
    Note over S: AOP가 lms.command 기록 (finish)<br/>도메인 코드가 lms.payment.results 기록
```

`202`가 나간 뒤의 일은 Interceptor가 볼 수 없다. 그 뒤를 AOP와 도메인 코드가 이어받는다.

### 4단계: 공통 관심사는 Interceptor와 AOP로

#### 모든 API: Interceptor

```java
@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    request.setAttribute(SAMPLE, Timer.start(meterRegistry));
    return true;
}

@Override
public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
    if (!(handler instanceof HandlerMethod method)) {
        return;
    }
    Timer timer = Timer.builder("lms.api")
            .tag("domain", StringUtils.unqualify(method.getBeanType().getPackageName()))
            .tag("api", request.getMethod() + " " + request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE))
            .tag("status", String.valueOf(response.getStatus()))
            .register(meterRegistry);
    ((Timer.Sample) request.getAttribute(SAMPLE)).stop(timer);
}
```

짧지만 고른 이유가 있는 코드다.

- **`afterCompletion`에서 끝낸다.** 요청 처리가 모두 끝난 뒤라 `@RestControllerAdvice`가 정한 `409`, `500`까지 태그에 담긴다.
- **도메인은 패키지 이름에서 꺼낸다.** `com.wanted.lms.payment`에서 `payment`를 얻는다. 새 도메인 패키지를 만들어도 측정 코드는 그대로다.
- **`/payments/1`이 아니라 `/payments/{paymentId}`를 넣는다.** 태그 값이 다르면 메트릭도 따로 만들어진다. 결제 번호를 넣으면 결제 수만큼 메트릭이 늘어난다. Micrometer 문서도 태그 값의 종류가 끝없이 늘지 않게 제한하라고 안내한다.

#### 서비스 메서드와 외부 시스템: AOP

```java
@Around("within(com.wanted.lms..*Service)")
public Object command(ProceedingJoinPoint joinPoint) throws Throwable {
    String domain = StringUtils.unqualify(joinPoint.getSignature().getDeclaringType().getPackageName());
    return record(joinPoint, "lms.command", "domain", domain, "command", joinPoint.getSignature().getName());
}

@Around("@annotation(externalSystem)")
public Object external(ProceedingJoinPoint joinPoint, ExternalSystem externalSystem) throws Throwable {
    return record(joinPoint, "lms.external", "system", externalSystem.value());
}

private Object record(ProceedingJoinPoint joinPoint, String name, String... tags) throws Throwable {
    Timer.Sample sample = Timer.start(meterRegistry);
    String exception = "none";
    try {
        return joinPoint.proceed();
    } catch (Throwable e) {
        exception = e.getClass().getSimpleName();
        throw e;   // 측정 때문에 예외를 삼키면 안 된다
    } finally {
        sample.stop(Timer.builder(name).tags(tags).tags("exception", exception).register(meterRegistry));
    }
}
```

대상을 고르는 방법이 두 가지다. `within`은 **이름 규칙**(`*Service`)으로 한꺼번에 고르고, `@annotation`은 **표시한 메서드만** 고른다. 외부 시스템 호출은 이름만으로 알 수 없어서 어노테이션을 직접 만들었다.

```java
@Async
@ExternalSystem("payment-gateway")
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

나중에 문자 발송 시스템이 추가돼도 `@ExternalSystem("sms")` 한 줄이면 같은 이름의 지표에 쌓인다. 측정 방법이 바뀌면 `record` 한 곳만 고치면 된다. 오늘 이야기한 **모듈화를 통한 유지보수 가능한 구조**가 이런 뜻이었다.

### 5단계: 비즈니스의 의미는 도메인 코드가 센다

그렇다면 결제 성공률도 AOP로 셀 수 있을까? 안 된다. `finish(paymentId, false)`는 **예외 없이 정상 종료**된다. AOP 눈에는 성공한 메서드다. 이것이 "결제 실패"라는 사실은 도메인만 안다. 그래서 여기만 직접 센다.

```java
meterRegistry.counter("lms.payment.results", "result", approved ? "completed" : "failed")
        .increment();
```

거절 모드를 켜고 결제해 보면 차이가 그대로 보인다. API는 `202`로 성공했고 `lms.api.errors`는 늘지 않았다. `lms.payment.results{result=failed}`만 1 늘었다. 처음에 말한 "서버는 멀쩡한데 결제는 실패하는" 상황을 잡는 유일한 지표다.

### 시행착오: 숫자를 믿기 전에 확인한 것들

지표는 틀려도 에러가 나지 않는다. 그냥 틀린 숫자를 보여 준다. 그래서 수업 코드를 복사해 메모리 DB(H2)로 돌려 보며, 숫자가 사실과 맞는지 확인했다.

#### 시행착오 1: 정상적인 거절이 서버 오류로 세어진다

처음에는 정원이 찬 강좌를 신청하면 `500`이 나왔다. 정원 초과는 규칙대로 거절한 것인데 서버 오류율에 섞인다. 이러면 진짜 장애가 묻힌다. 수업에서는 `@RestControllerAdvice`에서 예외를 알맞은 상태 코드로 바꿨다.

```java
HttpStatus status = switch (e) {
    case IllegalStateException rejected -> HttpStatus.CONFLICT;     // 정원 초과
    case NoSuchElementException notFound -> HttpStatus.NOT_FOUND;   // 없는 강좌, 수강, 결제
    default -> HttpStatus.INTERNAL_SERVER_ERROR;                    // 진짜 서버 오류
};
```

#### 시행착오 2: 그래도 남아 있던 가짜 500

`GET /courses/abc`처럼 숫자 자리에 글자를 넣어 보니 **`500`**이 나왔다. 사용자가 잘못 입력한 것인데 서버 오류로 세어진다. 타입 변환 예외(`MethodArgumentTypeMismatchException`)도 `RuntimeException`이라서 `default`로 떨어진 것이다. 한 줄을 더하니 `400`으로 바뀌었다. (수업 코드에 없는, 직접 더한 예시 코드)

```java
case MethodArgumentTypeMismatchException badInput -> HttpStatus.BAD_REQUEST;
```

누군가 주소를 아무렇게나 입력하기만 해도 장애 알림이 울릴 수 있었던 셈이다.

#### 시행착오 3: 성공률 100%인데 12건이 사라졌다

가장 위험해 보인 부분이다. 비동기 스레드는 최대 8개, 대기열은 20칸이다. 결제 **40건을 한꺼번에** 보내 봤다.

- 28건은 `202`, 12건은 `500`(`TaskRejectedException`)이 나왔다. 8 + 20 = 28이니 예상한 숫자다.
- `lms.payment.results`는 `completed` 28, `failed` 0이다. **결제 성공률 100%.**
- 그런데 DB에는 결제 12건이 `REQUESTED`(시작됨)로 **계속 남아 있었다.**

```mermaid
flowchart TD
    A[결제 40건] --> B["start() 실행<br/>결제 시작됨 저장<br/>40건 모두 커밋"]
    B --> C{비동기 스레드 · 대기열에<br/>자리가 있나?}
    C -->|있음 28건| D["finish() → COMPLETED<br/>지표에 기록됨"]
    C -->|없음 12건| E["TaskRejectedException<br/>500 응답<br/>finish() 실행 안 됨"]
    E --> F["DB에는 REQUESTED로 남음<br/>결제 결과 지표에는 없음"]
```

`start()`가 먼저 커밋된 뒤에 비동기 작업이 거절되니, `finish()`가 불릴 기회가 없다. 성공률의 분모가 "시작한 결제"가 아니라 "**끝난** 결제"라서 끝나지 못한 결제는 계산에서 빠진다.

거절됐을 때 결제를 실패로 끝내도록 고치고 같은 실험을 다시 했다. (직접 더한 예시 코드)

```java
try {
    paymentGateway.approve(payment.getPaymentId(), payment.getAmount())
            .thenAccept(approved -> paymentService.finish(payment.getPaymentId(), approved));
} catch (TaskRejectedException e) {
    paymentService.finish(payment.getPaymentId(), false);   // 시작만 하고 남지 않게 실패로 끝낸다
    throw e;
}
```

| 결제 40건 동시 요청 | 고치기 전 | 고친 뒤 |
|---------------------|-----------|---------|
| `completed` / `failed` | 28 / 0 | 28 / 12 |
| DB에 `REQUESTED`로 남은 결제 | 12건 | 0건 |
| 지표가 말하는 결제 성공률 | **100%** | **70%** |

수강생이 겪은 일은 두 경우가 똑같다. 달라진 것은 **지표가 사실을 말하느냐**뿐이다. 다만 처리 중에 서버가 꺼지는 경우는 이 코드로도 막지 못한다. 시작된 결제 수와 끝난 결제 수의 차이를 함께 보거나, 오래된 `REQUESTED`를 찾아 정리하는 작업이 더 필요하다.

## 결과 (Result)

아래 값은 수업 코드를 H2 메모리 DB로 바꿔 실행해 얻은 것이다.

| 상황 | Before (기본 지표만) | After (커스텀 메트릭) |
|------|---------------------|----------------------|
| 정원 초과 신청 | `500`, 서버 오류로 집계 | `409`, 서버 오류에서 제외 |
| 결제 도메인만 골라 보기 | `domain` 태그 없음 | `lms.api{domain=payment}` |
| 비동기 결제 승인 시간 | 웹 요청 지표에 안 보임 | `lms.external` 약 3.01초 |
| 결제 거절 | API는 `202`, 알 수 없음 | `lms.payment.results{result=failed}` 1 증가 |
| 측정 코드가 있는 곳 | API마다 반복될 뻔 | 공통 측정은 `metrics` 패키지, 도메인 코드에는 결제 결과 한 곳 |

### 배운 점

- **기본 지표는 서버의 건강을, 커스텀 지표는 서비스의 건강을 말한다.** 둘 중 하나만 보면 "멀쩡한 장애"를 놓친다.
- **지표 설계는 질문에서 시작한다.** "이 숫자가 나빠지면 무엇을 할까?"에 답이 없으면 만들지 않는다.
- **측정 위치는 그 위치에서 알 수 있는 것으로 정한다.** 모든 요청은 Interceptor, 메서드 실행은 AOP, 비즈니스의 의미는 도메인 코드다.
- **지표도 검증해야 하는 코드다.** 성공률 100%가 사실은 70%였다. 분모에 무엇이 빠졌는지 의심해 봐야 한다.

## 더 학습하면 좋은 개념

- **Prometheus와 Grafana** — `/actuator/metrics`는 지금 이 순간의 값만 보여 준다. 값을 시간순으로 모아야 "어제보다 느려졌나?"에 답할 수 있다.
- **백분위(p95, p99)와 히스토그램** — 평균은 느린 소수를 숨긴다. 수업 설정의 `percentiles-histogram`이 이 계산을 위한 준비다.
- **SLI / SLO와 알림 기준** — 결제 성공률이 몇 %일 때 사람을 깨울지 정하는 방법이다. 지표를 행동으로 잇는 다음 단계다.
- **로그 · 메트릭 · 트레이스** — 메트릭은 "문제가 있다"를, 로그와 트레이스는 "왜, 어디서"를 알려 준다. 셋을 이어야 원인까지 찾는다.
- **Transactional Outbox 패턴** — 시행착오 3처럼 저장은 됐는데 다음 작업이 시작되지 못하는 문제를 근본적으로 다루는 방법이다.

## 참고 자료

- [Spring Boot 공식 문서 - Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot 공식 문서 - Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Boot 공식 문서 - Monitoring and Management over HTTP](https://docs.spring.io/spring-boot/reference/actuator/monitoring.html)
- [Spring Boot 공식 문서 - Loggers](https://docs.spring.io/spring-boot/reference/actuator/loggers.html)
- [Micrometer 공식 문서 - Naming Meters](https://docs.micrometer.io/micrometer/reference/concepts/naming.html)
- [Micrometer 공식 문서 - Timers](https://docs.micrometer.io/micrometer/reference/concepts/timers.html)
- [Micrometer 공식 문서 - Counters](https://docs.micrometer.io/micrometer/reference/concepts/counters.html)
- [Spring Framework 공식 문서 - Interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html)
