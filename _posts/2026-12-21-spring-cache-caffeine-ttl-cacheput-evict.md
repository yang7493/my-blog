---
layout: post
title: "1초 걸리던 강좌 목록을 1ms로: 스프링 캐시와 Caffeine, 그리고 언제 캐시를 버릴지 정하기"
date: 2026-12-21 09:00:00 +0900
categories: [Spring]
tags: [spring-cache, caffeine, cacheable, ttl, cache-invalidation]
mermaid: true
---

## 들어가며 (Situation)

지난주에는 스프링 이벤트(12/17)로 결합을 끊고, `@Async`(12/18)로 느린 작업을 다른 스레드로 넘겼다. 오늘(12/21)은 같은 수강 신청 LMS 보드로 `module03-cache` 프로젝트를 진행했다. 이번 주제는 **캐시**다.

이벤트 스토밍 보드에는 **Read Model** "수강 가능 강좌 목록"이 붙어 있다. 수강생이 신청할 강좌를 고를 때 보는 화면이다. 이 화면의 데이터는 성격이 뚜렷하다.

> **자주 읽히고, 가끔 바뀐다.**

수업은 이 Read Model에 캐시를 붙이고, 강좌가 수정될 때 캐시를 어떻게 처리할지까지 다뤘다.

## 문제 상황 (Task)

강좌 목록 조회는 공개(OPEN)되어 있고 정원이 남은 강좌만 고른다. (수업 코드)

```java
@Query("select c from Course c where c.status = 'OPEN' and c.enrolledCount < c.capacity")
List<Course> findAvailableCourses();
```

실습 DB는 강좌가 5개뿐이라 조회가 몇 ms 만에 끝난다. 그래서 수업 코드는 `slowQuery()`로 **1초**를 기다리게 해서, 여러 테이블을 조인하거나 집계하는 실무의 무거운 쿼리를 흉내 냈다.

풀어야 할 조건은 이렇다.

| 조건 | 설명 |
|------|------|
| 응답 시간 | 강좌 목록을 볼 때마다 1초씩 기다리게 하고 싶지 않다 |
| DB 부하 | 같은 목록을 수강생 수만큼 매번 DB에서 다시 읽고 싶지 않다 |
| 정확성 | 강사가 가격을 바꾸면 수강생에게도 새 가격이 보여야 한다 |
| 메모리 | 캐시가 끝없이 커지면 안 된다 |

앞의 두 조건은 캐시로 해결된다. 하지만 캐시를 붙이는 순간 세 번째 조건, **DB와 캐시 값이 달라지는 문제**가 생긴다. 오늘 수업의 무게도 여기에 있었다.

## 해결 과정 (Action)

### 1단계: 무엇을 캐시할지 고르기

수업에서 먼저 강조한 것은 "캐시는 아무 데나 붙이는 게 아니다"였다. 요구사항을 보고 후보를 고른다.

| 후보 | 읽기 빈도 | 변경 빈도 | 캐시 |
|------|-----------|-----------|------|
| 수강 가능 강좌 목록 | 매우 높음 (모든 수강생) | 낮음 (강사가 가끔 수정) | O |
| 강좌 상세 | 높음 (목록에서 바로 이어짐) | 낮음 | O |
| 결제 상태 | 결제한 사람만 | 결제마다 바뀜 | X |

강좌 상세를 함께 캐시한 이유가 재미있었다. 수강생은 목록을 보고 나서 **상세로 들어간다.** "인기 게시글 Top 10을 캐시하면 그 게시글 상세도 곧 읽힌다"처럼, 사용자 흐름을 예측해서 이어질 데이터까지 캐시해 두는 설계다.

### 2단계: 캐시 저장소 정하기 (Caffeine)

스프링 캐시는 **추상화**다. `@Cacheable` 같은 어노테이션은 같고, 실제 저장소(CacheManager)만 바꿔 끼운다.

| 저장소 | Spring Boot가 고르는 조건 | 만료(TTL) | 크기 제한 |
|--------|--------------------------|-----------|-----------|
| `ConcurrentMapCacheManager` | 다른 캐시 라이브러리가 없을 때 | 없음 | 없음 |
| `CaffeineCacheManager` | Caffeine이 클래스패스에 있을 때 | 있음 | 있음 |

`ConcurrentMap`은 HashMap처럼 넣은 값이 지워지지 않는다. 조건의 "메모리"와 "정확성"을 둘 다 못 지킨다. 그래서 의존성 두 줄로 Caffeine을 썼다.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-cache'
implementation 'com.github.ben-manes.caffeine:caffeine'
```

설정은 `Caffeine` 빈으로 했다. (수업 코드)

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public Caffeine<Object, Object> caffeine() {
        return Caffeine.newBuilder()
                .maximumSize(100)                          // 100개를 넘으면 오래 안 쓴 것부터 지운다
                .expireAfterWrite(Duration.ofSeconds(30))  // TTL : 저장하고 30초 뒤 만료
                .scheduler(Scheduler.systemScheduler())    // 만료 시각에 바로 지운다
                .removalListener((key, value, cause) ->
                        log.info("[캐시 삭제] key={}, cause={}", key, cause));
    }
}
```

`application.yaml`의 `spring.cache.caffeine.spec`으로도 같은 설정을 할 수 있다. 그런데 이 값이 있으면 위 빈이 쓰이지 않는다. Spring Boot 문서도 `spec` 속성, `CaffeineSpec` 빈, `Caffeine` 빈 순서로 설정을 찾는다고 적고 있다. 캐시가 지워지는 순간을 로그로 보려면 `removalListener`가 필요해서 자바 코드로 설정했다.

`scheduler`를 넣은 이유도 있다. Caffeine은 만료된 값을 **다음에 캐시를 쓸 때** 정리한다. 스케줄러가 없으면 만료 시각이 지나도 아무 요청이 없으면 로그가 찍히지 않는다.

### 3단계: 조회에 캐시 붙이기 (`@Cacheable`)

```java
@Transactional(readOnly = true)
@Cacheable("availableCourses")
public List<CourseDTO> findAvailableCourses() {
    log.info("[DB 조회] 수강 가능 강좌 목록");
    slowQuery();
    return courseRepository.findAvailableCourses().stream().map(CourseDTO::from).toList();
}

@Transactional(readOnly = true)
@Cacheable(value = "course", key = "#courseId")
public CourseDTO findCourse(Long courseId) { ... }
```

- 캐시에 값이 있으면 **메서드를 아예 실행하지 않고** 캐시 값을 돌려준다. 그래서 `[DB 조회]` 로그와 SQL이 찍히지 않으면 캐시 적중이다.
- 목록 메서드는 파라미터가 없어서 키가 `SimpleKey.EMPTY` 하나뿐이다. 상세는 `#courseId`를 키로 써서 강좌마다 따로 저장된다.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as 캐시 프록시
    participant S as CourseService
    participant DB as DB
    C->>P: GET /courses (1회차)
    P->>P: availableCourses 캐시 확인 → 없음 (miss)
    P->>S: findAvailableCourses()
    S->>DB: SELECT ... (1초)
    DB-->>S: 강좌 목록
    S-->>P: 강좌 DTO 목록
    P->>P: 캐시에 저장
    P-->>C: 약 1,000ms
    C->>P: GET /courses (2회차)
    P->>P: 캐시 확인 → 있음 (hit)
    P-->>C: 1ms 미만 (서비스 메서드 실행 안 함)
```

#### 시행착오 1: 서비스 안에서 시간을 재면 적중일 때 아무것도 안 찍힌다

처음 생각은 서비스 메서드 안에서 시간을 재는 것이었다. 그런데 캐시 적중이면 **프록시가 서비스 메서드를 실행하지 않는다.** 메서드 안의 측정 코드도 돌지 않는다. 그래서 수업 코드는 프록시 바깥인 컨트롤러에서 "서비스 호출 전체"의 시간을 잰다.

```java
private <T> T measure(String name, Supplier<T> call) {
    long start = System.nanoTime();
    T result = call.get();
    log.info("[응답 시간] {} : {} ms", name,
            String.format("%.3f", (System.nanoTime() - start) / 1_000_000.0));
    return result;
}
```

`/courses/compare`는 목록 캐시를 비우고 같은 조회를 두 번 실행해서, 스프링의 `StopWatch`로 두 회차를 표로 비교한다.

#### 시행착오 2: 캐시에 엔티티를 넣으면 안 되는 이유

반환 타입이 엔티티 `Course`가 아니라 **record `CourseDTO`**인 데는 이유가 있다. 로컬 캐시는 객체를 **복사하지 않고 참조를 그대로** 들고 있다. 엔티티를 캐시에 넣고 누군가 꺼내서 값을 바꾸면 캐시 안의 값까지 바뀐다. record는 불변 객체라 여러 요청이 함께 꺼내 써도 안전하다.

### 4단계: 언제 캐시를 갱신하고 버릴까

수업에서 가장 오래 이야기한 부분이다. 캐시를 붙이는 것보다 **언제 갱신하고 버릴지**를 정하는 게 더 중요하다. 이 프로젝트에서는 강사가 강좌를 수정(PATCH, PUT)할 때를 그 시점으로 잡았다. (수업 코드)

```java
@Transactional
@Caching(
        put = @CachePut(value = "course", key = "#courseId"),
        evict = @CacheEvict(value = "availableCourses", allEntries = true)
)
public CourseDTO changePrice(Long courseId, int price) {
    Course course = courseRepository.findById(courseId).orElseThrow();
    course.changePrice(price);
    return CourseDTO.from(course);
}
```

| 어노테이션 | 동작 | 여기서 쓴 이유 |
|------------|------|----------------|
| `@Cacheable` | 있으면 캐시 값 반환, 없으면 실행 후 저장 | 조회 |
| `@CachePut` | 항상 실행하고 결과로 캐시를 덮어씀 | 수정한 강좌 상세는 새 값을 바로 넣어 둔다 |
| `@CacheEvict(allEntries = true)` | 그 캐시의 모든 키를 지움 | 목록은 어떤 강좌가 빠지고 들어올지 몰라 통째로 버린다 |
| `@Caching` | 여러 캐시 어노테이션을 한 메서드에 묶음 | Put과 Evict를 함께 |

상세는 **덮어쓰고(Put)**, 목록은 **버린다(Evict).** 상세는 바뀐 강좌 하나만 새 값으로 바꾸면 끝이다. 목록은 가격·정원·상태가 바뀌면 들어갈 강좌 자체가 달라질 수 있어서, 다음 조회 때 DB에서 다시 채우는 편이 안전하다.

`removalListener` 로그의 `cause`로 어떤 경로로 지워졌는지 구분할 수 있다.

| cause | 의미 | 언제 |
|-------|------|------|
| `EXPIRED` | TTL 만료 | 저장하고 TTL이 지났을 때 |
| `EXPLICIT` | 직접 지움 | `@CacheEvict` |
| `REPLACED` | 새 값으로 덮어씀 | `@CachePut` |
| `SIZE` | 크기 초과 | 100개를 넘었을 때 |

```mermaid
flowchart TD
    A[강좌 가격 수정 PATCH] --> B[DB UPDATE]
    B --> C["@CachePut course::1<br/>→ 새 값으로 덮어씀 (REPLACED)"]
    B --> D["@CacheEvict availableCourses<br/>→ 전부 삭제 (EXPLICIT)"]
    C --> E[GET /courses/1 → DB 조회 없이 새 가격]
    D --> F[GET /courses → DB 조회 후 다시 캐시]
```

#### 시행착오 3: 캐시가 모르는 변경

마지막 실습은 MySQL에서 직접 가격을 바꾸는 것이었다.

```sql
UPDATE tbl_course SET price = 99000 WHERE course_id = 2;
```

애플리케이션을 거치지 않았으니 `@CacheEvict`도 돌지 않는다. 목록을 바로 조회하면 **옛날 가격(150,000원)**이 그대로 나온다. TTL로 만료된 뒤에야 새 가격이 보인다.

여기서 TTL의 역할이 분명해졌다. TTL은 "캐시가 모르는 변경이 있어도 **최대 이 시간까지만** 옛날 값을 보여 준다"는 안전장치다.

| TTL | 장점 | 단점 |
|-----|------|------|
| 짧게 | 옛날 값이 금방 사라진다 | DB 조회가 늘어난다 |
| 길게 | DB 조회가 줄어든다 | DB와 다른 값이 오래 보인다 |

만료 방식도 두 가지다. `expireAfterWrite`는 저장 시각부터 세고, `expireAfterAccess`는 마지막으로 읽은 시각부터 센다. 계속 읽히는 목록에 `expireAfterAccess`를 쓰면 **영원히 만료되지 않아** 옛날 값이 오래 남을 수 있다. 그래서 수업은 `expireAfterWrite`를 썼다.

한 가지 헷갈린 점도 있었다. 수업 코드의 TTL은 `Duration.ofSeconds(30)`인데, 주석과 `cache.http`의 안내는 "10초"로 되어 있다. 실습에서 만료 로그를 기다릴 때는 **코드의 30초**를 기준으로 봐야 한다.

## 결과 (Result)

수업 자료(`http/cache.http`)의 기대 결과를 정리하면 이렇다.

| 시나리오 | Before (캐시 없음) | After (Caffeine) |
|----------|-------------------|------------------|
| 강좌 목록 1회차 | 약 1,000ms | 약 1,000ms (캐시 미스, DB 조회) |
| 강좌 목록 2회차 | 약 1,000ms | 1ms 미만 (캐시 적중, SQL 없음) |
| 강좌 상세 1번 → 다시 1번 | 매번 DB 조회 | 두 번째는 캐시 적중 |
| 가격 수정 직후 상세 조회 | DB 조회 | DB 조회 없이 새 가격 (`@CachePut`) |
| 가격 수정 직후 목록 조회 | DB 조회 | DB 조회 1번 후 다시 캐시 (`@CacheEvict`) |
| DB를 직접 수정 | 바로 새 값 | TTL(30초) 동안 옛날 값 → 만료 뒤 새 값 |

`/courses/compare`는 "캐시 미스 X ms → 캐시 적중 Y ms : Z% 감소" 형식으로 감소율을 보여 준다. 1초짜리 조회가 1ms 미만이 되니 99% 이상 줄어드는 셈이다. 내 환경에서 찍힌 정확한 수치는 다시 돌려서 이 표에 채워 넣을 예정이다.

### 배운 점

- **캐시는 "자주 읽고 가끔 바뀌는" 데이터에 붙인다.** Read Model은 처음부터 그런 성격을 띠고 있어서 좋은 후보였다.
- **캐시도 프록시다.** 적중하면 메서드 자체가 실행되지 않는다. 로그나 시간 측정이 메서드 안에 있으면 보이지 않는다. `@Transactional`, `@Async`에 이어 세 번째로 만난 프록시 규칙이다.
- **캐시를 붙이는 순간 "언제 버릴까"를 함께 정해야 한다.** 애플리케이션 안의 변경은 `@CachePut`/`@CacheEvict`로, 애플리케이션 밖의 변경은 TTL로 막는다.
- **캐시에는 불변 객체(DTO, record)를 넣는다.** 로컬 캐시는 참조를 그대로 들고 있기 때문이다.

## 더 학습하면 좋은 개념

- **Redis 같은 분산 캐시** — Caffeine은 서버 메모리 안의 캐시라, 서버가 여러 대면 서버마다 캐시 내용이 다르다. 한 서버에서 `@CacheEvict`를 해도 다른 서버의 캐시는 남는다. 공유 캐시가 필요한 이유다.
- **캐시 스탬피드(Cache Stampede)와 `@Cacheable(sync = true)`** — 인기 캐시가 만료되는 순간 많은 요청이 동시에 DB로 몰리는 현상이다. 한 요청만 DB를 읽게 하는 방법을 알아 두면 TTL 설계가 안전해진다.
- **캐시와 트랜잭션 커밋 시점** — `@CachePut`이 트랜잭션 커밋 전에 캐시를 덮으면, 롤백돼도 캐시에는 새 값이 남을 수 있다. `TransactionAwareCacheManagerProxy`가 이 문제를 다룬다.
- **Cache-Aside, Write-Through, Write-Behind 패턴** — 오늘 쓴 방식은 Cache-Aside(조회 시 캐시를 확인하고, 없으면 DB에서 읽어 채움)에 가깝다. 다른 패턴과 비교하면 갱신 시점을 고르는 기준이 생긴다.
- **CQRS의 Read Model** — 보드의 "수강 가능 강좌 목록"이 Read Model로 따로 붙어 있던 이유다. 읽기 전용 모델을 아예 분리하면 캐시 대상과 갱신 시점이 더 분명해진다.

## 참고 자료

- [Spring Framework 공식 문서 - Declarative Annotation-based Caching](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [Spring Boot 공식 문서 - Caching (Caffeine)](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Caffeine 공식 위키 - Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine 공식 위키 - Removal](https://github.com/ben-manes/caffeine/wiki/Removal)
- [Javadoc - StopWatch](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/StopWatch.html)
