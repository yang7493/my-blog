---
layout: post
title: "없는 예매를 조회했더니 500이 온다면: ResponseEntity로 상태 코드를 고르고 Swagger로 API 약속 보여 주기"
date: 2026-12-15 09:00:00 +0900
categories: [Spring]
tags: [spring, rest-api, response-entity, http-status, springdoc]
mermaid: true
---

## 들어가며 (Situation)

오늘(12/15)은 **REST API**를 배웠다. 수업 저장소는 `14_RestAPI`이고, 프로젝트는 `module01-rest-api` 하나다. 무대는 **공연 티켓 예매**다. 20시 정각에 티켓이 열리고 앞줄 좌석은 몇 초 만에 팔린다.

[10/28 Spring MVC 수업]({{ site.baseurl }}{% post_url 2026-10-28-spring-mvc-request-mapping-handler-method %})에서 컨트롤러는 **뷰 이름**을 돌려줬다. `return "뷰 이름"`을 쓰면 Thymeleaf가 HTML을 만들어 브라우저에 보냈다. [11/04 JPA 미니 프로젝트]({{ site.baseurl }}{% post_url 2026-11-04-jpa-mini-project-menu %})에서는 카테고리 목록처럼 `@ResponseBody`를 붙인 일부 메서드만 JSON을 돌려줬다. 오늘은 컨트롤러 전체가 **데이터(JSON)만** 돌려준다. 화면은 프론트엔드가 만든다.

수업은 두 번에 나눠 커밋됐다. 오전에는 응답 모양을 잡았고, 오후에는 CRUD를 채우고 Swagger 명세서를 붙였다.

| 파일 | 오전 (10:49 커밋) | 오후 (12:45 커밋) |
|------|-------------------|-------------------|
| `response/ResponseController.java` | `@Controller`, 목록 조회 1개 | `@RestController`, CRUD 5개 + Swagger 어노테이션 |
| `response/ResponseMessage.java` | 공통 응답 템플릿 | `@Schema` 설명 추가 |
| `response/ReservationDTO.java` | 예매 정보 DTO | `@Schema` 설명·예시 추가 |
| `config/SwaggerConfig.java` | 없음 | `OpenAPI` 빈, Swagger UI CSS 경로 |
| `resources/application.yaml` | 앱 이름만 | `springdoc.swagger-ui` 설정 |

`build.gradle`의 주요 버전은 이렇다.

| 항목 | 값 |
|------|-----|
| Spring Boot | `4.2.0` |
| Java | 21 (toolchain) |
| springdoc | `springdoc-openapi-starter-webmvc-ui:3.2.1` |
| 그 외 의존성 | `spring-boot-starter-webmvc`, `thymeleaf`, `hateoas`, Lombok |

`thymeleaf`와 `hateoas`는 의존성에만 있고 오늘 코드에서는 쓰지 않았다. springdoc 공식 문서의 호환표를 보면 Spring Boot `4.2.x`에는 springdoc `3.2.1`~`3.3.x`를 쓰라고 되어 있다. 수업 버전은 그 범위의 시작점이다.

## 문제 상황 (Task)

오후 코드의 주석에 이런 "버그 제보"가 적혀 있다. (수업 코드, `ResponseController.java`)

```java
/* comment.
 *   [웹 개발자의 버그 제보] "없는 예매 번호(999)로 조회했더니 500 이 와요. 서버가 고장 난 건가요?"
 *   - 예전 코드처럼 .toList().get(0) 으로 꺼내면, 찾는 예매가 없을 때 IndexOutOfBoundsException 이 터진다.
 *   - 예외가 터지면 Spring 은 500 Internal Server Error 를 보낸다.
 *   - 프론트는 500 을 받으면 "서버 점검 중입니다. 잠시 후 다시 시도해 주세요" 를 띄운다.
 *   - 하지만 진짜 상황은 "그런 예매 내역은 없어요" 이다. → 404 Not Found 를 보내야 한다.
 *   - 상태 코드는 프론트가 '어떤 화면을 보여줄지' 결정하는 신호다.
 *  */
```

핵심은 마지막 줄이다. **상태 코드는 프론트가 어떤 화면을 띄울지 고르는 신호**다. 서버가 멀쩡한데 500을 보내면 프론트는 "서버 점검 중"이라고 거짓말을 하게 된다.

좌석 예매도 같다. 20시 정각에 A-1 좌석을 수만 명이 동시에 누르면 성공하는 사람은 한 명뿐이다. 나머지에게 무엇을 보내야 할까? 수업 주석의 정리는 이렇다.

| 보내는 상태 코드 | 프론트가 띄우는 안내 | 맞나? |
|------------------|----------------------|-------|
| 500 Internal Server Error | "서버 점검 중입니다" | 서버는 멀쩡하다. 거짓말이다 |
| 404 Not Found | "없는 좌석입니다" | 좌석은 분명히 있다 |
| **409 Conflict** | "이미 선택된 좌석입니다" + 좌석 배치도 새로고침 | 맞다 |

그래서 오늘의 과제는 세 가지였다.

1. 메서드마다 **상태 코드, 헤더, 바디**를 직접 골라서 응답한다.
2. 성공이든 실패든 프론트가 같은 방식으로 읽을 수 있게 **응답 모양을 하나로** 맞춘다.
3. 기획자, QA, 프론트가 코드를 열지 않고도 API를 볼 수 있게 **명세서**를 만든다.

## 해결 과정 (Action)

### 0. 큰 그림: URI는 명사, 메서드는 동사

수업은 코드를 쓰기 전에 API 설계표부터 주석으로 적었다. 규칙은 한 줄이다.

> URI 는 '무엇을(자원, 명사)', HTTP 메서드는 '어떻게(행위, 동사)' — `/getReservation`, `/doReserve`, `/cancelReservation` 처럼 URI 에 동사를 넣지 않는다. (수업 주석)

주석의 설계표를 옮기면 이렇다.

| 하고 싶은 일 | 메서드 | URI | 성공 시 | 실패 시 |
|--------------|--------|-----|---------|---------|
| 예매 목록 | GET | `/entity/reservations` | 200 OK | — |
| 예매 상세 | GET | `/entity/reservations/{no}` | 200 OK | 404 Not Found |
| 예매하기 | POST | `/entity/reservations` | 201 Created + Location | 409 Conflict (이미 팔린 좌석) |
| 좌석 변경 | PUT | `/entity/reservations/{no}` | 200 OK | 404, 409 |
| 예매 취소 | DELETE | `/entity/reservations/{no}` | 204 No Content | 404 Not Found |

같은 주소 `/entity/reservations/{no}`가 GET, PUT, DELETE에 세 번 나온다. 주소는 **자원 하나**를 가리키고, 무엇을 할지는 메서드가 정한다.

DB는 아직 없다. 컨트롤러 필드의 `List<ReservationDTO>`가 DB 역할을 한다. 생성자에서 샘플 예매 4건(A-1, A-2, A-5, B-4)을 넣어 둔다. 주석 그대로 "아직 DB 가 없어도 API 는 먼저 만들 수 있다."

요청 하나가 JSON 응답이 되는 흐름은 이렇다.

```mermaid
sequenceDiagram
    actor F as 프론트 (브라우저)
    participant D as DispatcherServlet
    participant C as ResponseController
    participant M as HttpMessageConverter (Jackson)
    F->>D: "GET /entity/reservations/999"
    D->>C: "findReservationByNo(999)"
    C->>C: "findReservation() → Optional.empty()"
    C-->>D: "ResponseEntity (404, ResponseMessage)"
    D->>M: 바디 객체를 JSON으로
    M-->>F: "404 + {httpStatusCode, message, data: null}"
    Note over F: 상태 코드 404를 보고<br/>"예매 내역 없음" 화면
```

10/28의 흐름과 다른 곳은 `ResponseEntity` 다음이다. 뷰 리졸버가 HTML을 찾지 않고, **메시지 컨버터**가 반환 객체를 JSON으로 바꿔 바로 응답 바디에 쓴다.

### 1. `@Controller`에서 `@RestController`로 (오전 → 오후)

오전 커밋의 컨트롤러는 `@Controller`였다. 오후 커밋에서 `@RestController`로 바뀌었다.

```java
// 수업 코드: ResponseController.java (오후 커밋)
@RestController
@RequestMapping("/entity")
@Tag(name = "예매 도메인 API" , description = "예매 관련 CRUD API 모음")
public class ResponseController {
```

그런데 오전 코드도 `@Controller`인 채로 `ResponseEntity`를 돌려줬다. 뷰를 찾지 않았을까? 공식 문서를 보니 `ResponseEntity`는 특별 취급된다.

> `ResponseEntity` is like `@ResponseBody` but with status and headers. (Spring Framework 공식 문서)

즉 반환 타입이 `ResponseEntity`면 `@Controller`에서도 바디가 바로 응답에 쓰인다. 차이는 `ResponseEntity`가 **아닌** 값을 돌려줄 때 생긴다.

| 항목 | `@Controller` | `@RestController` |
|------|---------------|-------------------|
| 정체 | 컨트롤러 | `@Controller` + `@ResponseBody`를 합친 어노테이션 |
| `String` 반환 | **뷰 이름**으로 해석 → HTML | 문자열 그대로 응답 바디 |
| DTO 반환 | `@ResponseBody`가 없으면 뷰 처리로 감 | JSON으로 변환 |
| `ResponseEntity` 반환 | 바디를 응답에 씀 | 바디를 응답에 씀 |
| 주 용도 | 서버가 HTML을 만드는 MVC | 데이터만 주는 REST API |

공식 문서는 `@RestController`를 이렇게 설명한다. 모든 메서드가 클래스 레벨 `@ResponseBody`를 물려받아 **뷰 리졸빙 대신 응답 바디에 직접 쓴다.** 오후에 메서드가 5개로 늘었으니 클래스에 한 번 붙여 두는 쪽이 맞다.

### 2. 공통 응답 템플릿 `ResponseMessage`

프론트 입장에서 API마다 응답 모양이 다르면 매번 파싱 코드를 따로 짜야 한다. 수업은 **표준 응답 클래스** 하나를 만들었다.

```java
// 수업 코드: ResponseMessage.java
// 해당 클래스는 공통 응답 템플릿이다.
// 여러 명의 개발자가 API 를 개발할 때
// 하나의 표준 응답 클래스를 통해서 응답할 수 있게 한다.
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
@ToString
@Schema(description = "공통 응답 템플릿")
public class ResponseMessage {

    @Schema(description = "HTTP 상태 코드 (응답 상태 코드와 동일)")
    private int httpStatusCode;
    @Schema(description = "응답 메시지 (성공/실패 사유)")
    private String message;
    @Schema(description = "응답 데이터 (실패 시 null)")
    private Map<String , Object> data;

}
```

목록 조회의 응답 바디는 대략 이런 모양이 된다. `findAll()` 코드를 보고 그려 본 **예시**이고(예매 1건만 남기고 생략), 실제 실행 결과를 붙인 것은 아니다.

```json
{
  "httpStatusCode": 200,
  "message": "예매 목록 조회 성공!",
  "data": {
    "reservations": [
      { "no": 1, "seat": "A-1", "name": "김다온", "pwd": "1111", "reservedAt": "2026-12-14T20:00:00" }
    ]
  }
}
```

반환 방식을 세 가지로 비교해 보면 왜 `ResponseEntity<ResponseMessage>`를 골랐는지 보인다.

| 반환 방식 | 상태 코드 | 헤더 | 실패 응답 모양 |
|-----------|-----------|------|----------------|
| DTO 그대로 (`ReservationDTO`) | 항상 200 (예외 나면 500) | 못 바꾼다 | 정할 수 없다 |
| `ResponseEntity<ReservationDTO>` | 고를 수 있다 | 고를 수 있다 | 성공과 실패의 바디 타입이 다르다 |
| **`ResponseEntity<ResponseMessage>`** (수업) | 고를 수 있다 | 고를 수 있다 | 성공·실패 모두 `{httpStatusCode, message, data}` |

`data`를 `Map<String, Object>`로 둔 덕분에 목록이면 `"reservations"`, 한 건이면 `"reservation"` 키로 아무 데이터나 담을 수 있다. 실패할 때는 `data`가 `null`이고 `message`에 이유가 들어간다.

### 3. `ResponseEntity`를 만드는 세 가지 방법

수업 주석은 `ResponseEntity`를 이렇게 정의한다.

> Spring 에서 Http 응답을 보낼 때 보다 정밀하게 응답을 제어하기 위해 사용되는 클래스이다. 응답 헤더, 상태코드, 응답 바디를 커스텀할 수 있다. (수업 주석)

**방법 1. 생성자** — 목록 조회 `findAll()`에서 썼다.

```java
// 수업 코드: ResponseController.findAll()
HttpHeaders headers = new HttpHeaders();
// 아래 한 줄의 의미는 json 으로 응답할 것이며 , UTF-8 방식으로 인코딩 하겠다.
headers.setContentType(new MediaType("application" , "json" , Charset.forName("UTF-8")));

Map<String , Object> response = new HashMap<>();
response.put("reservations" , reservations);

ResponseMessage responseMessage =
        new ResponseMessage(200 , "예매 목록 조회 성공!" , response);

// 3가지 인자 : 1. 응답 바디  2. 헤더  3. 상태코드
return new ResponseEntity<>(responseMessage , headers , HttpStatus.OK);
```

**방법 2. 메서드 체이닝** — 상세 조회 성공 시. 주석에 "가장 많이 쓰이는 방법"이라고 적혀 있다.

```java
// 수업 코드: ResponseController.findReservationByNo()
return ResponseEntity
        .ok()
        .headers(headers)
        .body(new ResponseMessage(200, "조회 성공~~", responseMap));
```

**방법 3. `status()`로 상태 코드 직접 지정** — 실패할 때 썼다.

```java
// 수업 코드: ResponseController.findReservationByNo()
return ResponseEntity
        .status(HttpStatus.NOT_FOUND)
        .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
```

| 방법 | 코드 모양 | 쓰는 곳 |
|------|-----------|---------|
| 1. 생성자 | `new ResponseEntity<>(body, headers, status)` | 셋을 미리 다 만들어 둔 경우 |
| 2. 체이닝 | `ResponseEntity.ok().headers(..).body(..)` | 자주 쓰는 상태 코드 (`ok`, `created`, `noContent`) |
| 3. `status()` | `ResponseEntity.status(HttpStatus.X).body(..)` | 전용 메서드가 없거나 바디가 필요한 실패 응답 |

헤더를 직접 만든 부분에 대해서는 주석이 덧붙여 있다. **헤더를 직접 조정하는 경우는 별로 없다.** JSON은 기본으로 맞춰 주고, 이미지처럼 JSON이 아닌 데이터를 응답할 때 직접 정한다. 실제로 오후에 추가된 PUT 메서드는 헤더 없이 `ResponseEntity.ok().body(...)`만 썼다.

### 4. 실패를 상태 코드로 알리기: 404와 409

#### 404: 없는 예매 번호

예전 코드의 `.toList().get(0)`을 `Optional`로 바꿨다. 없으면 예외 대신 빈 `Optional`이 나온다.

```java
// 수업 코드: ResponseController (private 헬퍼)
// 예매 번호로 1건 찾기 (없으면 빈 Optional)
private Optional<ReservationDTO> findReservation(int reservationNo) {
    return reservations.stream()
            .filter(reservation -> reservation.getNo() == reservationNo)
            .findFirst();
}
```

```java
// 수업 코드: ResponseController.findReservationByNo()
Optional<ReservationDTO> foundReservation = findReservation(reservationNo);

if (foundReservation.isEmpty()) {
    // 방법 3. status() 로 상태 코드를 직접 지정 : 실패도 '약속한 모양(ResponseMessage)'으로 보낸다.
    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
}
```

예외가 터져서 500이 **나는** 것과, 404를 **골라서 보내는** 것은 다르다. 예외를 미리 막고 상태 코드를 직접 정했다.

#### 409: 이미 팔린 좌석

좌석이 이미 있는지 확인하는 헬퍼가 있다.

```java
// 수업 코드: ResponseController (private 헬퍼)
// 그 좌석을 '다른 예매'가 이미 가지고 있는지 확인한다. (exceptNo : 좌석 변경 시 자기 자신은 제외)
private boolean isSeatTaken(String seat, int exceptNo) {
    return seat != null && reservations.stream()
            .anyMatch(reservation -> reservation.getNo() != exceptNo && seat.equals(reservation.getSeat()));
}
```

예매하기에서는 `isSeatTaken(seat, 0)`을 부른다. 예매 번호는 1부터 시작하니 0은 "아무도 제외하지 않는다"는 뜻이다. 좌석 변경에서는 `isSeatTaken(seat, reservationNo)`로 **자기 자신은 빼고** 검사한다. 내 좌석을 그대로 두고 이름만 바꿔도 409가 나지 않게 하려는 것이다.

409의 뜻은 수업 주석과 MDN이 같다. 수업 주석은 "요청 자체는 올바르지만, 지금 서버의 상태와 충돌해서 처리할 수 없다"고 적었다. MDN도 409를 "요청이 서버의 현재 상태와 충돌할 때" 보내는 응답으로 설명한다.

PUT은 두 가지 실패를 순서대로 검사한다.

```mermaid
flowchart TD
    A["PUT /entity/reservations/{no}"] --> B{"findReservation(no)<br/>예매가 있나?"}
    B -->|없다| C["404 Not Found<br/>ResponseMessage(404, ..., null)"]
    B -->|있다| D{"isSeatTaken(seat, no)<br/>다른 예매가 그 좌석을 가졌나?"}
    D -->|그렇다| E["409 Conflict<br/>ResponseMessage(409, ..., null)"]
    D -->|아니다| F["좌석·이름·비밀번호 교체"]
    F --> G["200 OK<br/>data.reservation = 바뀐 예매"]
```

### 5. 만들었으면 201 + Location, 지웠으면 204

#### 예매하기: 201 Created

```java
// 수업 코드: ResponseController.reserve()
@PostMapping("/reservations")
public ResponseEntity<?> reserve(@RequestBody ReservationDTO newReservation) {

    if (isSeatTaken(newReservation.getSeat(), 0)) {
        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(new ResponseMessage(409, newReservation.getSeat() + " 좌석은 이미 예매되었습니다.", null));
    }

    // 현재 reservations 에서 마지막 예매의 no 값 + 1 (예매가 하나도 없으면 1번)
    int newReservationNo = reservations.isEmpty() ? 1 : reservations.get(reservations.size() - 1).getNo() + 1;

    newReservation.setNo(newReservationNo);
    newReservation.setReservedAt(LocalDateTime.now().withNano(0));

    reservations.add(newReservation);

    // 2번
    return ResponseEntity
            .created(URI.create("/entity/reservations/" + newReservationNo))
            .build();
}
```

`ResponseEntity.created(URI)`는 Javadoc에 "CREATED 상태와 **location 헤더**를 설정한 빌더를 만든다"고 되어 있다. MDN도 자원을 만든 경우 `Location`은 **새로 만든 자원의 URL**을 가리키며, 클라이언트가 바로 그 주소로 요청할 수 있다고 설명한다. 수업 주석의 표현으로는 "프론트는 이 주소로 바로 예매 내역을 조회하거나, '예매 완료' 화면으로 이동할 수 있다."

반환 타입이 `ResponseEntity<?>`인 이유도 주석에 있다. POST, PUT, DELETE는 바디를 넣을 수도, 안 넣을 수도 있다. 이 메서드만 봐도 409일 때는 `ResponseMessage` 바디가 있고, 201일 때는 바디가 없다. 그래서 와일드카드로 둔다. 수업 코드에는 바디까지 넣는 1번 방식이 주석 처리되어 남아 있다.

```java
// 수업 코드: 주석 처리된 1번 방식 (리소스를 반환하는 경우)
//        return ResponseEntity
//                .created(URI.create("/entity/reservations/" + newReservationNo))
//                .body(newReservation);
```

#### 좌석 변경: 200 OK

```java
// 수업 코드: ResponseController.modifyReservation()
// PUT 은 자원 '전체'를 보낸 값으로 바꾼다. (일부 필드만 바꿀 때는 PATCH 를 쓴다)
ReservationDTO reservation = foundReservation.get();
reservation.setSeat(modifyData.getSeat());
reservation.setName(modifyData.getName());
reservation.setPwd(modifyData.getPwd());
```

수정 성공은 201이 아니다. 주석대로 201은 "새로운 자원이 생겼다"는 뜻이라 수정에는 쓰지 않는다. 바뀐 예매를 바디에 담아 200으로 돌려주면 프론트는 다시 조회하지 않고 화면을 갱신할 수 있다.

PUT과 PATCH의 차이는 MDN에서 확인했다.

| 메서드 | 의미 | 멱등성 |
|--------|------|--------|
| PUT | 자원을 **통째로 교체** | 항상 멱등 |
| PATCH | 자원을 **부분 수정**하는 지시 | 멱등이 아닐 수도 있다 |

#### 예매 취소: 204 No Content

```java
// 수업 코드: ResponseController.removeReservation()
boolean removed = reservations.removeIf(reservation -> reservation.getNo() == reservationNo);

if (!removed) {
    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
}

// 204 No Content : "성공했고, 더 돌려줄 내용은 없다"
return ResponseEntity
        .noContent()
        .build();
```

`removeIf`가 지운 게 있으면 `true`를 돌려주니, 찾기와 지우기를 한 번에 처리했다. Javadoc을 보면 `noContent()`는 `BodyBuilder`가 아니라 `HeadersBuilder`를 돌려준다. 그래서 `.body(...)`를 부를 수 없고 `.build()`로 끝난다. 204에 바디를 실수로 넣을 길을 타입이 막아 준다.

#### `@RequestBody`: JSON의 키 이름이 약속이다

POST와 PUT은 `@RequestBody`로 JSON을 받는다. 공식 문서 설명대로 요청 바디를 읽어 `HttpMessageConverter`로 객체로 바꾼다. 수업 주석이 강조한 점은 이것이다.

> 넘어오는 데이터의 key 와 담을 DTO 의 변수명을 맞춰주는 것이 중요하다. (key 가 다르면 에러 없이 null 로 들어온다. → 프론트와 'key 이름'을 약속해야 하는 이유) (수업 주석)

에러가 안 나고 `null`이 들어온다는 게 무섭다. PUT은 세 필드를 통째로 덮어쓰니, 프론트가 키 하나를 틀리면 그 값이 조용히 `null`로 바뀐다. 이 "키 이름 약속"을 문서로 남기는 게 다음 단계인 Swagger다.

### 6. Swagger로 API 명세서 만들기 (오후)

#### `OpenAPI` 빈과 문서 정보

```java
// 수업 코드: config/SwaggerConfig.java
@Bean
public OpenAPI openAPI() {
    return new OpenAPI()
            .components(new Components())
            .info(apiInfo());
}

private Info apiInfo() {
    return new Info()
            .title("예매 API 명세서")
            .description("기획자 , QA , 프론트 , 백엔드 개발자들이 확인하는 명세서")
            .version("v.1.0.0");
}
```

설명 문구가 이 문서의 독자를 그대로 말해 준다. 기획자, QA, 프론트, 백엔드다. 코드를 열지 않는 사람도 읽을 수 있어야 한다.

#### 컨트롤러와 DTO에 설명 붙이기

어노테이션은 모두 `io.swagger.v3.oas.annotations` 패키지(swagger-core)에 있다. springdoc이 이것을 읽어 OpenAPI 문서를 만든다.

| 어노테이션 | 붙인 곳 | 수업에서 쓴 예 |
|------------|---------|----------------|
| `@Tag` | 컨트롤러 클래스 | `"예매 도메인 API"` 그룹 |
| `@Operation` | 메서드 | `summary = "예매하기"`, 설명에 Location 헤더 안내 |
| `@ApiResponses` / `@ApiResponse` | 메서드 | 응답 코드별 설명과 바디 스키마 |
| `@Parameter` | `@PathVariable` | `description = "예매 번호", example = "1"` |
| `@Schema` | DTO 클래스·필드 | 필드 설명, 예시 값, `accessMode` |

`@ApiResponses`는 0번 단계의 설계표를 문서로 옮긴 것이다.

```java
// 수업 코드: ResponseController.reserve() 위
@Operation(summary = "예매하기", description = "좌석을 예매한다. 성공 시 Location 헤더에 생성된 예매의 주소를 담아 응답한다.")
@ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "예매 성공 (Location 헤더 참고)", content = @Content(schema = @Schema(hidden = true)))
        ,@ApiResponse(responseCode = "409", description = "이미 예매된 좌석", content = @Content(schema = @Schema(implementation = ResponseMessage.class)))
        ,@ApiResponse(responseCode = "500", description = "서버 내부 오류", content = @Content(schema = @Schema(hidden = true)))
})
```

바디가 없는 201은 `@Schema(hidden = true)`로 스키마를 숨기고, 바디가 있는 409는 `implementation = ResponseMessage.class`로 모양을 알려 준다. `ResponseEntity<?>`라서 springdoc이 반환 타입만 보고는 바디 모양을 알 수 없으니, 이렇게 직접 적어 주는 의미가 크다.

DTO에서는 서버가 정하는 값에 `READ_ONLY`를 붙였다.

```java
// 수업 코드: ReservationDTO.java
@Schema(description = "예매 번호 (서버에서 자동 부여)", example = "1", accessMode = Schema.AccessMode.READ_ONLY)
private int no;
@Schema(description = "좌석 번호", example = "A-1")
private String seat;
// ... name, pwd
@Schema(description = "예매 시각 (서버에서 자동 기록)", example = "2026-12-14T20:00:00", accessMode = Schema.AccessMode.READ_ONLY)
private LocalDateTime reservedAt;   // 예매 시각
```

OpenAPI 명세에서 `readOnly` 속성은 "응답에는 포함되지만 요청에는 포함되지 않는다." `no`와 `reservedAt`은 `reserve()`에서 서버가 직접 `setNo`, `setReservedAt`으로 채우니 요청에서 받을 이유가 없다. 문서에서 그 약속을 드러낸 것이다.

#### Swagger UI 화면 설정

```yaml
# 수업 코드: application.yaml
springdoc:
  swagger-ui:
    doc-expansion: list               # 처음엔 API 목록만 펼쳐서 보여준다
    filter: true                      # 상단 검색창 (API 이름으로 필터)
    display-request-duration: true    # Try it out 실행 시 응답 시간 표시
    default-models-expand-depth: 1    # 하단 Schemas 는 접어둔다
    default-model-expand-depth: 2     # 응답 예시의 모델은 2단계까지 펼친다
```

다섯 개 모두 springdoc 공식 문서의 swagger-ui 속성 표에 있다. 예를 들어 `displayRequestDuration`은 "Try it out" 요청의 소요 시간(ms)을 보여 주고, `defaultModelsExpandDepth`는 `-1`로 두면 모델 영역을 완전히 숨긴다.

#### Swagger UI CSS 바꿔 끼우기

```java
// 수업 코드: SwaggerConfig.addResourceHandlers()
/*
*   Swagger 화면(index.html)은 기본 스타일 파일인 index.css 를 불러온다.
*   springdoc 이 등록한 /swagger-ui/** 보다 더 구체적인 경로를 등록하면 이쪽이 우선 적용되므로
*   원본 대신 resources/static/swagger-ui/index.css 를 응답하게 된다.
* */
@Override
public void addResourceHandlers(ResourceHandlerRegistry registry) {
    registry.addResourceHandler("/swagger-ui/index.css")
            .addResourceLocations("classpath:/static/");
}
```

정적 리소스 핸들러도 요청 매핑처럼 **더 구체적인 패턴이 이긴다**는 점을 이용했다. Swagger 라이브러리 파일을 건드리지 않고 CSS 한 장만 바꿔 끼우는 방법이다.

### 시행착오: 다시 볼 부분

#### ① `OpenAPI` 빈이 없으면 Swagger가 안 뜰까?

`SwaggerConfig` 주석은 "해당 객체를 Bean 으로 등록하면 Swagger 라는 웹 UI API 테스트기가 동작하게 된다"고 적었다. 그런데 springdoc 공식 문서는 **의존성을 추가하는 것만으로** Swagger UI가 뜬다고 설명한다. `OpenAPI` 빈은 문서의 제목, 설명, 버전 같은 **정보를 바꾸는** 용도로 이해하는 게 맞아 보인다. 빈을 빼고 실행해 보지는 않았으니 다음에 직접 확인해 볼 부분이다.

#### ② Swagger 주소가 두 개 보인다

수업 주석은 `localhost:8080/swagger-ui/index.html`로 접속하라고 했다. springdoc 문서에는 기본 경로가 `/swagger-ui.html`로 적혀 있고, OpenAPI JSON 원본은 `/v3/api-docs`에 있다. 화면이 이상할 때 `/v3/api-docs`를 열어 보면 springdoc이 코드를 어떻게 읽었는지 바로 보인다.

#### ③ 커스텀 `index.css` 파일이 저장소에 없다

`addResourceHandlers`는 `classpath:/static/swagger-ui/index.css`를 응답하도록 등록했다. 그런데 저장소의 `src/main/resources`에는 `application.yaml`만 있다. CSS를 바꿔 보려면 이 경로에 파일을 직접 만들어야 한다.

#### ④ 비밀번호가 목록 응답에 그대로 나간다

`findAll()`은 `ReservationDTO` 목록을 그대로 `data`에 담는다. 그래서 비회원 확인용 `pwd`도 응답 JSON에 함께 나간다. `READ_ONLY`의 반대인 `WRITE_ONLY`(요청에만 쓰고 응답에는 안 나감)를 문서에 표시하거나, **응답용 DTO를 따로 두는** 방법을 고민해야 한다. 다만 `@Schema`의 `accessMode`는 문서에 표시하는 것이고, 실제 JSON 변환에서 필드를 빼 주는 것은 아니라는 점도 기억해 두자.

#### ⑤ 상태 코드를 두 번 적는다

`ResponseEntity.status(HttpStatus.NOT_FOUND)`와 `new ResponseMessage(404, ...)`에 같은 숫자를 두 번 쓴다. `@Schema` 설명도 "응답 상태 코드와 동일"이라고 적었지만, 이건 **사람이 맞춰야 하는 약속**이다. 한쪽만 고치면 헤더는 404인데 바디는 200인 응답이 나올 수 있다.

#### ⑥ 문서의 500과 실제 500

`@ApiResponses`에 500을 적었지만, 코드에서 500을 직접 보내는 곳은 없다. 예상 못 한 예외가 나면 Spring이 기본 에러 응답을 보낸다. 그 응답은 `ResponseMessage` 모양이 아니다. 그래서 문서에서도 500의 스키마는 `hidden = true`로 숨겼다. 예외까지 같은 모양으로 맞추려면 전역 예외 처리가 필요하다.

#### ⑦ 컨트롤러 필드의 `ArrayList`

컨트롤러는 싱글톤 빈이라 모든 요청이 같은 `reservations` 리스트를 쓴다. `ArrayList`는 동기화되지 않는다. 수업 주석도 "진짜 티켓팅 서비스는 '동시에' 들어온 요청 중 한 명만 성공시키기 위해 DB 잠금(Lock) 등을 쓴다"며 DB를 배운 뒤로 미뤘다. 오늘 코드의 409는 **요청이 하나씩 들어온다고 가정**했을 때만 정확하다.

#### ⑧ 쓰지 않는 import

오후 코드에는 `org.apache.commons.lang3.CharSet`과 `org.springframework.stereotype.Controller` import가 남아 있다. 실제로는 `java.nio.charset.Charset`과 `@RestController`를 쓴다. 이름이 비슷한 `CharSet`/`Charset`은 IDE 자동 import에서 헷갈리기 쉽다.

## 결과 (Result)

오전 커밋과 오후 커밋을 비교하면 이렇다. (`git diff --stat` 기준 5개 파일, 285줄 추가 / 8줄 삭제)

| 항목 | 오전 (10:49) | 오후 (12:45) |
|------|--------------|--------------|
| 컨트롤러 어노테이션 | `@Controller` | `@RestController` |
| 엔드포인트 | 1개 (목록 조회) | **5개** (목록, 상세, 예매, 변경, 취소) |
| 코드에서 보내는 상태 코드 | 200 | **200, 201, 204, 404, 409** |
| 실패 응답 모양 | 없음 | 모두 `ResponseMessage(code, message, null)` |
| API 문서 | 없음 | Swagger UI + `@ApiResponses`로 응답 코드별 설명 |

시나리오별로 정리하면 이렇다. "예전 코드" 열은 수업 주석이 설명한 `.toList().get(0)` 방식의 동작이다.

| 시나리오 | 예전 코드 | 오늘 코드 | 프론트가 띄울 안내 |
|----------|-----------|-----------|-------------------|
| 없는 예매 999 조회 | 500 (`IndexOutOfBoundsException`) | **404** + 이유 메시지 | 예매 내역 없음 |
| 이미 팔린 A-1 예매 | — | **409** + 이유 메시지 | 이미 선택된 좌석, 배치도 새로고침 |
| 새 좌석 예매 성공 | — | **201** + `Location: /entity/reservations/5` | 예매 완료 화면으로 이동 |
| 예매 취소 성공 | — | **204**, 바디 없음 | 취소 완료 |

(새 예매 번호 5는 샘플 4건 뒤에 처음 예매했을 때의 값이다.)

### 배운 점

- **상태 코드는 프론트가 화면을 고르는 신호다.** 같은 실패라도 이유마다 코드가 달라야 사용자에게 맞는 안내를 띄울 수 있다.
- 예외가 터져서 500이 "나는" 것과, 상황을 판단해 404·409를 "보내는" 것은 다르다. `Optional`과 `ResponseEntity.status()`가 그 판단을 코드로 옮기는 도구였다.
- `ResponseEntity`는 `@ResponseBody`에 **상태 코드와 헤더**를 더한 것이다. 그래서 `@Controller`에서도 바디를 바로 쓴다.
- 201에는 `Location`, 204에는 바디 없음. 상태 코드마다 함께 오는 약속이 있다.
- 공통 응답 템플릿과 Swagger는 결국 같은 목적이다. 프론트와 **응답 모양과 키 이름을 약속**하고, 그 약속을 코드 밖에서도 보이게 한다.

## 더 학습하면 좋은 개념

- **`@RestControllerAdvice`와 `ProblemDetail` (RFC 9457)** — 오늘은 404·409를 메서드마다 직접 만들었고, 예상 못 한 예외의 500은 `ResponseMessage` 모양이 아니었다. 전역 예외 처리로 모든 오류를 한 모양으로 맞추는 다음 단계다. 스프링은 표준 오류 형식인 RFC 9457을 지원한다.
- **Bean Validation (`@Valid`)과 400 Bad Request** — 지금은 좌석 키를 틀려도 `null`이 조용히 들어온다. 요청 값을 검증해 400으로 돌려주면 "키 이름 약속"을 서버가 지킬 수 있다.
- **요청 DTO와 응답 DTO 분리** — `pwd`가 응답에 나가는 문제, `no`·`reservedAt`을 요청에서 받지 않는 문제를 `@Schema` 표시가 아니라 타입으로 해결하는 방법이다.
- **동시성 제어 (DB 락, 낙관적·비관적 락)** — 20시 정각 A-1을 수만 명이 누르는 상황의 진짜 해법이다. 오늘의 409가 동시 요청에서도 정확하려면 필요하다.
- **HTTP 멱등성과 HATEOAS** — PUT·DELETE가 멱등이어야 하는 이유를 알면 메서드 선택이 명확해진다. `build.gradle`에 이미 들어 있는 `spring-boot-starter-hateoas`는 응답에 "다음에 갈 수 있는 링크"를 담는 REST의 다음 단계다.

## 참고 자료

- [Spring Framework 공식 문서 - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html)
- [Spring Framework 공식 문서 - @ResponseBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html)
- [Spring Framework 공식 문서 - @RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html)
- [Spring Framework 공식 문서 - Declaration (@Controller, @RestController)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann.html)
- [Spring Framework 공식 문서 - Error Responses (ProblemDetail)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [Javadoc - ResponseEntity](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
- [springdoc-openapi 공식 문서](https://springdoc.org/)
- [swagger-core Wiki - Swagger 2.X Annotations](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations)
- [Swagger 문서 - Data Types (readOnly, writeOnly)](https://swagger.io/docs/specification/v3_0/data-models/data-types/)
- [MDN - HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN - Location 헤더](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Location)
- [MDN - PATCH 메서드](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PATCH)
