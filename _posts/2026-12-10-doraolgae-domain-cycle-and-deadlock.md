---
layout: post
title: "동물병원 CRM 돌아올개: 도메인 순환 의존성을 끊고 동시 저장 교착을 199회에서 0회로 (팀 프로젝트 결과물)"
date: 2026-12-10 09:00:00 +0900
categories: [Project]
tech_blog: true
tags: [spring, mysql, deadlock, architecture, domain-design]
mermaid: true
---

## 들어가며 (Situation)

MODULE 3에서 팀 **다다익선**은 동물병원 재방문 관리 CRM **돌아올개**를 만들었다. 동물병원은 아이(반려동물)마다 다른 재방문 시기를 직원 기억에 맡기고 있었다. 차트에는 접종만, 미용 장부에는 미용만 있어서 한 아이의 다음 일정이 한 곳에 모여 있지 않았고, 보호자에게 연락해도 실제로 다시 왔는지 숫자로 확인할 방법이 없었다. 돌아올개는 와야 할 날이 지난 아이를 찾아 연락하고, 돌아왔는지까지 확인하는 도구다.

이 글은 MODULE 3 팀 프로젝트 결과물 중 내가 맡은 부분의 기록이다. 나는 이 프로젝트에서 **도메인**을 맡았다. 코드는 [DaDaYikSun/CRM](https://github.com/DaDaYikSun/CRM) 저장소에 있다(Spring Boot 백엔드 + 프론트엔드).

| 맡은 일 | 내용 |
|------|------|
| 접종 규칙 확정 | 국내 6차 접종표 기준으로 재방문 주기 규칙을 정함 |
| 설계 문서 | 설계 문서 3종 작성 |
| 구현 | contact(연락) 도메인 구현 |
| 구조 | 도메인 경계와 책임 분리 |

이 글은 그중 2차 개인 발표에서 다룬 두 가지 문제, **contact ↔ reservation 순환 의존성**과 **동시 저장 교착(deadlock)**을 해결한 과정을 정리한 것이다.

## 문제 상황 (Task)

두 문제는 겉으로는 달라 보이지만, 둘 다 "규칙이 한곳에 있지 않다"는 데서 시작했다.

| 문제 | 증상 | 왜 문제인가 |
|------|------|-------------|
| ① 순환 의존성 | 예약 문자 규칙이 reservation과 contact에 흩어져 있음 | 문구를 바꾸면 예약 쪽도 깨지고, 두 도메인을 따로 테스트할 수 없음 |
| ② 동시 저장 교착 | 같은 아이에 두 사람이 동시에 저장하면 한쪽이 실패 | 재현 200회 중 199회 교착, 데스크가 연락 결과를 다시 입력해야 함 |

제약도 분명했다. 사용자가 보는 화면과 보호자가 받는 **문자 내용은 그대로** 두고 내부 구조만 바꿔야 했다.

## 해결 과정 (Action)

### ① contact ↔ reservation 순환 의존성 끊기

#### 1. 데이터 흐름을 따라가 보니 양쪽이 서로를 부르고 있었다

문제가 된 기능은 **예약 전날 안내 문자**다. 매일 18시에 reservation의 `ReminderJob`이 돌면서 다음 날 예약이 있는 보호자에게 문자를 보낸다.

그런데 이 흐름을 따라가 보니 의존 방향이 양쪽으로 나 있었다.

- reservation → contact: `ReminderJob`이 contact의 `SmsSender`(문자 보내기)를, `ReminderMessage`가 contact의 `MessageFormat`(문구 틀)을 직접 참조했다.
- contact → reservation: contact의 `ContactSaveService`(연락 결과 저장)는 연락 결과로 예약을 잡기 위해 reservation의 `ReservationCommands`를 참조했다.

```mermaid
flowchart LR
    subgraph R["reservation · 예약"]
        RJ["ReminderJob<br/>매일 18시"]
        RC["ReservationCommands<br/>예약 잡기"]
    end
    subgraph C["contact · 연락"]
        MF["MessageFormat<br/>문구 틀"]
        SS["SmsSender<br/>문자 보내기"]
        CS["ContactSaveService<br/>연락 결과 저장"]
    end
    RJ -.->|"① 직접 참조 (제거 대상)"| MF
    RJ -.->|"② 직접 참조 (제거 대상)"| SS
    CS --> RC
```

이 상태에서는 contact의 문구 틀을 고치면 reservation의 코드와 테스트가 같이 깨진다. 더 근본적으로는 **"예약 문자의 규칙은 누구 것인가"**가 정해져 있지 않았다. 문구는 contact에, 보낼지 말지는 reservation에, 둘을 잇는 코드는 양쪽에 걸쳐 있었다.

#### 2. 규칙의 주인부터 정했다

구조를 바꾸기 전에 기준을 먼저 세웠다. 기준은 **"그 규칙이 바뀌면 누가 고쳐야 하는가"**다.

| 도메인 | 주인인 규칙 |
|------|------|
| contact | 무엇을 보낼지: 발송 내용, 문구, 날짜 형식, 전화번호 형식 |
| reservation | 언제 보낼지: 발송 시점, 야간 제외, 발송 여부 |
| common | 업무 규칙 없이 기술 공통 기능만 |

이렇게 나누니 지금 구조의 잘못이 보였다. reservation이 문구 틀(`MessageFormat`)을 직접 쓰고 있다는 건, contact의 규칙이 reservation 코드 안으로 새어 들어왔다는 뜻이었다.

#### 3. 문자 창구를 어디에 둘지: 두 안을 비교했다

| 항목 | 안 A: reservation에 인터페이스, contact가 구현 (채택) | 안 B: 문자 기능을 common으로 이동 (기각) |
|------|------|------|
| 방법 | reservation에 `ReminderSms` 창구(인터페이스)를 새로 두고 contact가 구현 | `SmsSender`, `MessageFormat`을 common 패키지로 옮김 |
| 장점 | 문구 규칙이 contact 한곳에 모임, 의존이 한 방향 | 파일만 옮기면 끝 |
| 비용·단점 | 인터페이스 1개, 구현체 1개 추가 | 업무 규칙(문구)이 common에 섞임, 팀 규칙 K16 ③ 위반 |

안 B가 훨씬 빨랐다. 하지만 문구는 기술 공통 기능이 아니라 contact의 **업무 규칙**이다. common으로 옮기면 순환은 사라져도 규칙의 주인이 다시 흐려진다. 팀이 정한 규칙(K16 ③)도 업무 규칙이 common에 들어오는 것을 막고 있었다. 그래서 비용이 조금 더 들어도 안 A를 골랐다.

안 A는 의존성 역전(DIP)을 적용한 것이다. reservation은 "문자를 보내 달라"는 **창구만** 알고, 실제로 어떤 문구로 어떻게 보내는지는 창구를 구현한 contact가 책임진다.

```mermaid
flowchart LR
    subgraph R["reservation · 언제 보낼지"]
        RJ["ReminderJob<br/>18시 · 야간 제외"]
        RS["ReminderSms<br/>문자 창구 (인터페이스)"]
    end
    subgraph C["contact · 무엇을 보낼지"]
        RRS["ReservationReminderSms<br/>창구 구현"]
        MF["MessageFormat<br/>문구 틀"]
        SS["SmsSender<br/>문자 보내기"]
    end
    RJ -->|"① 창구 호출"| RS
    RRS -.->|"② 구현"| RS
    RRS -->|"③ 문구 처리"| MF
    RRS -->|"④ 발송 처리"| SS
```

실제 코드는 이렇다([#620 · PR #626](https://github.com/DaDaYikSun/CRM/commit/d94decb3616205664dcf48bb130f0e6a726d92c8)). reservation 쪽에는 창구와, 창구에 넘길 값만 담은 `Reminder` 레코드를 둔다. contact의 타입은 하나도 등장하지 않는다.

```java
// reservation/service/ReminderSms.java
/**
 * 예약 전날 안내 문자 보내기 창구 (FR-RSV-009, POL-RSV-017). 문구와 발송은 contact가 구현한다.
 * reservation이 contact를 import하지 않게 창구를 이쪽에 둔다 (#620, 안 A).
 */
public interface ReminderSms {

    /** 실패하면 예외를 던진다. 트랜잭션 밖에서 부른다 (K16, K21) */
    void send(Reminder reminder);

    record Reminder(String phone, String hospitalName, String hospitalPhone, String petName, ServiceType serviceType,
            String vaccineName, LocalDate reservedOn, LocalDate today, LocalTime start) {
    }
}
```

contact는 이 창구를 구현하면서 문구 틀(`ReservationReminderMessage.build`)과 문자 보내기(`SmsSender`)를 맡는다.

```java
// contact/sms/ReservationReminderSms.java
@Component
public class ReservationReminderSms implements ReminderSms {

    private final SmsSender sms;

    public ReservationReminderSms(SmsSender sms) {
        this.sms = sms;
    }

    @Override
    public void send(Reminder r) {
        sms.send(r.phone(), ReservationReminderMessage.build(r.hospitalName(), r.petName(), r.serviceType(),
                r.vaccineName(), r.reservedOn(), r.today(), r.start(), r.hospitalPhone()));
    }
}
```

`ReservationReminderJob`은 이제 `ReminderSms` 창구만 주입받는다. 야간에는 보내지 않는다는 규칙도 "언제 보낼지"에 속하므로 reservation으로 옮겼다(21시부터 다음 날 8시 전까지는 보내지 않는다).

```java
// reservation/service/ReservationReminderJob.java (발췌)
/** 야간 경고 시간(POL-CNT-007): 21시 이상 또는 8시 전에는 보내지 않는다 */
static boolean isNight(LocalTime now) {
    return now.getHour() >= 21 || now.getHour() < 8;
}

@Scheduled(cron = "0 0 18 * * *", zone = "Asia/Seoul")
public int run() {
    // ... 내일 예약 대상을 찾고, 예약마다 발송 표시를 잡은 뒤
    sms.send(new ReminderSms.Reminder(t.phone(), hospitalName, hospitalPhone, t.petName(), t.serviceType(),
            t.vaccineName(), t.reservedOn(), today, t.start()));
    // ...
}
```

#### 4. 다시 생기지 않도록 테스트로 막았다

구조는 한 번 고쳐도 누군가 편의상 import 한 줄을 다시 넣으면 그대로 돌아온다. 그래서 **import 가드 테스트**를 만들었다. reservation 패키지의 소스 파일을 모두 읽어, contact를 import하는 파일이 하나라도 있으면 실패한다.

```java
// ReservationReminderJobTest.java
/** contact → reservation만 남기고 reservation → contact import 순환은 두지 않는다 (#620) */
@Test
void reservation은_contact를_import하지_않는다() throws IOException {
    try (Stream<Path> files = Files.walk(Path.of("src/main/java/com/dadayiksun/crm/reservation"))) {
        List<Path> offenders = files.filter(p -> p.toString().endsWith(".java"))
                .filter(p -> read(p).contains("import com.dadayiksun.crm.contact."))
                .toList();
        assertThat(offenders).isEmpty();
    }
}
```

라이브러리 없이 파일 문자열만 검사하는 단순한 방식이지만, 코드 리뷰에서 사람이 매번 확인하던 규칙을 테스트가 대신 지키게 됐다.

### ② 동시 저장 교착 199회 → 0회

#### 1. 실제로 일어나는 순간

재방문 예정일 당일에는 같은 아이에 대해 두 사람이 거의 동시에 저장하는 일이 생긴다. 데스크는 보호자에게 연락한 **연락 결과**를, 미용사는 **방문 기록**을 저장한다. 둘 다 그 아이의 재방문 주기 행을 건드린다.

이 상황을 측정 테스트로 200번 재현했더니 **199번 교착**이 났다. InnoDB 교착 로그를 확인해 보니, 다른 저장은 모두 같은 순서로 잠금을 잡는데 **연락 저장만 잠금 순서가 달랐다.**

#### 2. 원인: S 잠금을 쥔 채 서로의 X 잠금을 기다렸다

연락 저장은 먼저 INSERT를 하고, 그다음에 주기 행을 수정했다. INSERT 단계에서 주기 행에 **S(공유) 잠금**이 걸리고, 수정하려면 같은 행에 **X(배타) 잠금**이 필요하다. 두 트랜잭션이 동시에 들어오면 이렇게 된다.

```mermaid
sequenceDiagram
    participant A as 데스크 A
    participant DB as 주기 행 (DB)
    participant B as 데스크 B
    A->>DB: ① INSERT · S 잠금 획득
    B->>DB: ② INSERT · S 잠금 획득
    A-->>DB: ③ X 잠금 요청 → B의 S 때문에 대기
    B-->>DB: ④ X 잠금 요청 → A의 S 때문에 대기
    DB->>B: ⑤ 오류 1213 (교착) · B 되돌림
    Note over A,B: 서로의 S가 풀리길 기다리는 원 → B의 연락 저장 실패
```

S 잠금끼리는 함께 잡을 수 있어서 ①, ②가 둘 다 성공한다. 하지만 X 잠금은 다른 트랜잭션의 S 잠금과 함께 잡을 수 없다. A는 B의 S가, B는 A의 S가 풀리기를 기다리는 원이 생긴다. InnoDB는 이 원을 찾아내 한쪽(B)을 오류 1213으로 되돌린다. 데스크 B 입장에서는 방금 입력한 연락 결과가 사라지는 것이다.

INSERT가 주기 행에 S 잠금을 거는 이유는 **외래 키** 때문이다. 연락 기록(`contact_log`)은 주기(`schedule`)를 외래 키로 가리키고, 행을 넣을 때 InnoDB는 가리키는 주기 행이 있는지 확인하면서 그 행에 공유 잠금을 건다.

> If a FOREIGN KEY constraint is defined on a table, any insert, update, or delete that requires the constraint condition to be checked sets shared record-level locks on the records that it looks at to check the constraint.
> — [MySQL 8.0 Reference Manual: Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)

그 뒤 후속 처리에서 같은 주기 행을 `FOR UPDATE`로 다시 읽으면 S를 X로 올리려 한다. 두 저장이 각자 S를 쥔 채로 X를 기다리면 위의 원이 생긴다. 방문 기록 저장은 원래부터 아이 → 주기 순서로 먼저 잠그고 있어서 문제가 없었고, 연락 저장만 이 순서를 따르지 않았다.

#### 3. 대안 비교

| 방법 | 장점 | 한계 | 판단 |
|------|------|------|------|
| **잠금 순서 통일** | 교착의 원인(원) 자체를 없앰 | 뒤에 온 요청이 앞 요청 커밋까지 대기 (+2.6ms) | **채택** |
| 교착 시 재시도 | 코드 변경이 가장 적음 | 교착 원인은 그대로 남음 | 보조 대안 |
| 낙관적 잠금 | 잠금 대기 없음 | 충돌하면 사용자가 다시 입력해야 함 | 기각 |
| SERIALIZABLE 격리 수준 | 설정만 바꾸면 됨 | 잠금 범위가 넓어져 교착 위험이 오히려 커짐 | 기각 |

재시도는 빠르게 붙일 수 있지만 교착이 계속 일어난다는 사실은 바뀌지 않는다. 낙관적 잠금은 이 상황에서 "연락 결과를 다시 입력하세요"가 되는데, 그게 바로 없애려던 사용자 불편이었다. 그래서 **원이 생기지 않게 순서를 하나로** 맞추는 쪽을 골랐다.

#### 4. 해결: 아이 → 주기 순서로, X 잠금을 먼저 잡는다

연락 저장도 다른 저장과 같은 순서를 따르게 바꿨다. INSERT 전에 **아이 → 주기 행 순서로 X 잠금을 먼저** 잡는다. 여러 행을 잠글 때는 **ID 오름차순**으로 잡는다.

```mermaid
sequenceDiagram
    participant A as 데스크 A
    participant DB as 아이 → 주기 행
    participant B as 데스크 B
    A->>DB: ① X 잠금 먼저 획득
    B-->>DB: ② X 잠금 요청 → A 커밋까지 대기
    A->>DB: ③ INSERT · 커밋 (잠금 해제)
    DB->>B: ④ 잠금 획득
    B->>DB: ⑤ INSERT · 커밋
    Note over A,B: 줄을 설 뿐 원이 생기지 않음 → 둘 다 성공
```

실제 코드는 JPA가 아니라 `NamedParameterJdbcTemplate`으로 SQL을 직접 쓴다([#638 · PR #648](https://github.com/DaDaYikSun/CRM/commit/f79f6ac1eaed099cd68c4ba8a062c7710445ae10)). 잠금 쿼리는 `ORDER BY ... FOR UPDATE`로 ID 오름차순을 보장한다.

```java
// contact/repository/JdbcContactQuery.java
public void lockPets(Collection<Long> petIds) {
    if (petIds.isEmpty()) {
        return;
    }
    jdbc.queryForList("SELECT pet_id FROM pet WHERE pet_id IN (:ids) ORDER BY pet_id FOR UPDATE",
            Map.of("ids", petIds), Long.class);
}

public List<Long> lockOpenScheduleIds(Collection<Long> scheduleIds) {
    if (scheduleIds.isEmpty()) {
        return List.of();
    }
    return jdbc.queryForList("SELECT schedule_id FROM schedule WHERE schedule_id IN (:ids) AND status = 'OPEN'"
            + " ORDER BY schedule_id FOR UPDATE", Map.of("ids", scheduleIds), Long.class);
}
```

`ContactSaveService.save()`는 연락 기록을 INSERT하기 **전에** 이 순서로 잠근다. 아이 ID는 `TreeSet`에 모아 정렬된 순서로 넘긴다.

```java
// contact/service/ContactSaveService.java (발췌)
Set<Long> petIdSet = open.values().stream().map(ContactQuery.OpenSchedule::petId)
        .collect(Collectors.toCollection(TreeSet::new));
if (applyToHousehold) {
    petIdSet.addAll(query.householdPetIds(req.guardianId(), weekEnd));  // 같은 집 형제 아이도 먼저 잠근다
}
List<Long> petIds = List.copyOf(petIdSet);
if (drafts.isEmpty()) {
    query.lockPets(petIds);                    // 1) 아이 (연락만 저장할 때)
} else {
    reservations.lockBeforeContact(petIds);    // 1) 아이 (예약을 함께 잡을 때)
}
// ...
// 평범한 저장도 INSERT 전에 주기를 잠근다: 뒤 후속 처리의 FOR UPDATE가 INSERT의 공유 잠금을 올리다
// 두 저장이 서로 기다리지 않게 (#638)
if (query.lockOpenScheduleIds(seen).size() != seen.size()) {   // 2) 주기
    throwIfAny(List.of(invalid("items")));
}
// 3) 그다음에 연락 기록 INSERT
```

리뷰에서 한 번 더 고친 부분이 있다. 처음에는 같은 집 일괄 적용일 때 형제 아이의 **주기만** 잠갔는데, 그러면 형제를 평범하게 저장하는 쪽(아이 → 주기)과 순서가 거꾸로 되어 다시 교착할 수 있었다. 그래서 형제 **아이 행까지** 먼저 잠그도록 바꿨다. 또 연락만 저장할 때는 예약 설정 행까지 잠그지 않고 아이 행만 잠가, 예약 쓰기와 불필요하게 줄 서지 않게 했다.

두 번째 요청은 기다리게 되지만, 처음부터 X 잠금을 기다리는 것이라 서로를 붙잡는 원은 생기지 않는다.

#### 5. 이것도 테스트로 고정했다

잠금 순서는 코드에서 눈에 잘 띄지 않는다. 누군가 저장 순서를 바꾸면 교착이 조용히 돌아온다. 그래서 잠금 순서 테스트 2종을 만들었다.

| 테스트 | 확인하는 상황 |
|------|------|
| `예약_없는_저장도_연락_행을_넣기_전에_아이를_잠근다()` | 단독 저장: 연락 행 INSERT 전에 아이 → 주기 순서로 잠금 |
| `같은_집_일괄_적용이면_형제_아이까지_먼저_잠근다()` | 같은 집 일괄 저장: 형제 아이 행까지 먼저 잠가 거꾸로 잡히지 않음 |

## 결과 (Result)

측정 환경은 로컬 MySQL 8.0, JUnit 측정 테스트, 항목별 200회 반복이다.

| 지표 | Before | After |
|------|------|------|
| 교착 발생 (200회 중) | 199회 | **0회** |
| 저장 성공률 | 50.3% | **100%** |
| 응답 p95 | 4.4ms | 7.0ms (+2.6ms) |
| reservation의 contact import | 2건 | **0건** |

동시 저장 한 번에 두 건을 저장하니 200회면 400건이고, 199건이 실패해 성공률이 약 50%였다. 잠금 순서를 통일한 뒤에는 400건 모두 성공했다. p95가 2.6ms 늘어난 것은 뒤에 온 요청이 앞 요청의 커밋을 기다리는 시간이다. 연락 결과를 다시 입력하는 일과 비교하면 충분히 받아들일 수 있는 비용이라고 판단했다.

사용자가 보는 화면과 문자 내용은 그대로이고 내부 구조만 바뀌었다.

```mermaid
flowchart LR
    A["규칙의 주인 명확화"] --> B["의존 방향 통일"]
    B --> C["잠금 순서 통일"]
    C --> D["테스트로 구조 보장"]
```

### 배운 점

- **규칙은 주인에게.** 순환 의존성은 코드 문제처럼 보였지만, 실제로는 "이 규칙이 누구 것인가"가 정해지지 않은 설계 문제였다. 주인을 정하자 인터페이스를 어디에 둘지는 자연스럽게 따라왔다.
- **순서는 하나로.** 교착은 잠금을 쓰는 곳 한 군데만 순서가 달라도 생긴다. 재시도나 격리 수준으로 증상을 덮기보다 순서를 통일해 원인을 없애는 것이 사용자 경험에도 맞았다.
- **구조는 테스트로 지킨다.** import 가드 테스트와 잠금 순서 테스트가 없으면 두 문제 모두 언젠가 조용히 돌아온다.

## 더 학습하면 좋은 개념

- **InnoDB 잠금 종류 (공유·배타·갭·넥스트키 잠금)**: 이번 교착은 S와 X 잠금이 서로 막는 구조였다. 갭 잠금과 넥스트키 잠금까지 알면 범위 조회나 INSERT에서 생기는 교착도 읽을 수 있다.
- **교착 로그 읽기 (`SHOW ENGINE INNODB STATUS`, `innodb_print_all_deadlocks`)**: 이번 원인도 교착 로그에서 찾았다. 로그의 HOLDS / WAITING FOR 부분을 읽는 법을 익히면 재현이 어려운 교착도 추적할 수 있다.
- **의존성 역전 원칙 (DIP)과 포트·어댑터 구조**: `ReminderSms`처럼 쓰는 쪽이 인터페이스를 갖고 제공하는 쪽이 구현하는 방식은 헥사고날 아키텍처의 포트·어댑터와 같은 생각이다. 도메인이 늘어날 때 경계를 지키는 일반 원칙으로 써볼 수 있다.
- **ArchUnit 같은 아키텍처 테스트**: import 가드 테스트를 패키지 의존 규칙 전체로 넓히는 도구다. "reservation은 contact를 모른다" 같은 규칙을 여러 개 선언해 둘 수 있다.
- **트랜잭션 격리 수준과 잠금의 관계**: SERIALIZABLE을 기각한 이유(잠금 범위 확대)를 정확히 설명하려면 격리 수준마다 InnoDB가 어떤 잠금을 거는지 알아야 한다.

## 참고 자료

- [DaDaYikSun/CRM 저장소](https://github.com/DaDaYikSun/CRM)
- [순환 의존성 제거 커밋 (#620, PR #626)](https://github.com/DaDaYikSun/CRM/commit/d94decb3616205664dcf48bb130f0e6a726d92c8)
- [연락 저장 잠금 순서 커밋 (#638, PR #648)](https://github.com/DaDaYikSun/CRM/commit/f79f6ac1eaed099cd68c4ba8a062c7710445ae10)

- [MySQL 8.0 Reference Manual - InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 Reference Manual - Locks Set by Different SQL Statements in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html)
- [MySQL 8.0 Reference Manual - Deadlocks in InnoDB](https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlocks.html)
- [MySQL 8.0 Reference Manual - How to Minimize and Handle Deadlocks](https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlocks-handling.html)
- [MySQL 8.0 Reference Manual - Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [Spring Framework - Using JdbcTemplate / NamedParameterJdbcTemplate](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)
- [ArchUnit User Guide](https://www.archunit.org/userguide/html/000_Index.html)
