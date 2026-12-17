---
layout: post
title: "연락 결과에서 재방문 전환까지: 후속 처리 규칙, 이벤트 순서, 자정 경계를 바로잡은 하루"
date: 2026-11-27 18:00:00 +0900
categories: [개발 일지]
tags: [spring, event-listener, transaction, react, date-boundary]
mermaid: true
---

## 들어가며 (Situation)

MODULE 3 팀 프로젝트 **돌아올개**는 동물병원 재방문 관리 CRM이다. 데스크가 와야 할 날이 지난 아이의 보호자에게 연락하고, 그 연락이 실제 재방문으로 이어졌는지(전환)까지 확인한다. 나는 이 프로젝트에서 contact(연락) 도메인을 맡았다.

11월 27일은 그 연락 도메인의 뼈대가 한꺼번에 들어간 날이다. 09:21에 첫 커밋, 23:20에 마지막 커밋을 올렸고, 그날 머지된 내 PR은 10개였다.

| PR | 내용 |
|------|------|
| #205 | 연락 패널(S-04) · 연락 결과 기록 API |
| #220 | 접종 · 미용 방문 기록 모달(S-09) · '방문 기록됨' 이벤트 |
| #225 | 연락 결과별 후속 처리 · 2일차 모의 발송 · 전환 판정 규칙 |
| #232 | '방문 기록됨'을 듣고 재방문 전환 표시 |
| #242 | 결과가 있는 모의 발송 문자 연락도 후속 처리에 반영 |
| #245 | 문자 모의 발송 (S-04 [문자 보내기]) |
| #203, #224, #195, #249 | 대시보드 오늘 할 일 카드, 지난 연락 열, 접종 규칙 표 · 화면 설계 문서 |

이 글은 그중 **연락 결과 → 후속 처리 → 방문 기록 → 전환 판정**으로 이어지는 흐름과, 리뷰에서 나온 수정들을 정리한 것이다. 같은 프로젝트에서 나중에 다룬 순환 의존성과 교착 문제는 [돌아올개 도메인 순환과 교착 글]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-domain-cycle-and-deadlock %})에, 발표 장표는 [발표 자료 글]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-presentation-slides %})에 있다.

## 문제 상황 (Task)

연락 결과를 저장하는 것 자체는 단순하다. 어려운 것은 **저장 뒤에 따라오는 일**이었다.

| 연락 결과 | 저장 뒤 해야 하는 일 |
|------|------|
| 전화 안 받음 | 다음 날 다시 연락(2일차), 2일차에도 안 받으면 이번 주기 연락을 끝내고 안내 문자 |
| 예약함 · 거절 · 다른 병원 다님 | 그 상태로 두고 연속 '안 받음' 횟수를 0으로 |
| 번호 오류 | 보호자 번호 상태를 '오류'로 바꿔 대시보드 번호 오류 모음에 올림 |
| (나중에) 방문 기록 | 그 주기의 연락 중 1건을 '전환'으로 표시 |

제약도 있었다.

- 주기(schedule)와 보호자(guardian) 테이블은 다른 도메인 것이라 contact가 직접 쓰지 않는다(팀 결정 K17). 다른 도메인이 열어 준 인터페이스로만 고친다.
- 문자 발송이 실패해도 이미 남긴 연락 결과는 되돌리지 않는다(팀 결정 K21).
- 전환 판정은 **방문이 주기를 닫은 다음**에만 할 수 있다. 순서가 바뀌면 판정할 대상이 없다.

## 해결 과정 (Action)

### 1. 후속 처리 규칙을 순수 함수로 뺐다

결과별 분기를 서비스 안에 if 문으로 흩어 두면 테스트하기가 어렵다. 그래서 "저장 전 주기 상태 + 이번 결과 → 저장 뒤 주기 상태"를 계산하는 **순수 함수** `FollowUpRule.after`를 먼저 만들고, DB를 건드리는 서비스는 그 결과를 쓰기만 하게 나눴다([#154 · PR #225](https://github.com/DaDaYikSun/CRM/commit/6ce2480d500546ca850224f8d177d39e19a2e6bd)).

```mermaid
flowchart TD
    A["연락 결과 저장"] --> B{"결과가 '전화 안 받음'?"}
    B -->|"아니오"| C["그 결과 상태로 · 횟수 0"]
    B -->|"예"| D{"이미 끝난(CLOSED) 주기?"}
    D -->|"예"| E["그대로 둠 (문자 다시 안 보냄)"]
    D -->|"아니오"| F{"다음 연락 예정일 전?"}
    F -->|"예 (같은 날 또 걸었음)"| G["횟수 그대로 · 예정일만 새로"]
    F -->|"아니오"| H{"횟수 + 1 >= 2?"}
    H -->|"예"| I["CLOSED · 2일차 문자 대상"]
    H -->|"아니오"| J["NO_ANSWER · 내일 다시"]
```

처음 버전에는 가운데 두 분기(이미 끝난 주기, 예정일 전 재통화)가 없었다. 단순히 "안 받으면 횟수 + 1, 2가 되면 끝"이었다.

리뷰에서 이 규칙의 구멍이 나왔다. 데스크가 오전에 전화해서 안 받고, 오후에 한 번 더 걸어서 또 안 받으면 횟수가 2가 되어 **1일차에 주기가 끝나 버린다**. 정책(POL-TGT-006)은 "2일차까지 매일"이었으니, 횟수는 통화 수가 아니라 **날 수**여야 했다. 또 이미 끝난 주기에 누가 '안 받음'을 한 번 더 남기면 2일차 문자가 두 번 기록될 수 있었다.

그래서 저장 전 상태를 `Prev` 레코드로 받아, 다음 연락 예정일 전이면 횟수를 올리지 않도록 고쳤다([#154 리뷰 반영](https://github.com/DaDaYikSun/CRM/commit/5dbf492ebaae45a002d96f8cc6086d4d0cdb0b3d)).

```java
// 실제 코드: backend/src/main/java/com/dadayiksun/crm/contact/domain/FollowUpRule.java (발췌)
public static ScheduleContact after(ContactResult result, Prev prev, LocalDate rowNextContactDate,
                                    LocalDate contactDate) {
    if (result != ContactResult.NO_ANSWER) {
        return new ScheduleContact(result.name(), 0, null, false);
    }
    if ("CLOSED".equals(prev.contactState())) {
        return new ScheduleContact("CLOSED", prev.noAnswerCount(), null, false);
    }
    boolean beforeRetryDay = "NO_ANSWER".equals(prev.contactState()) && prev.nextContactDate() != null
            && contactDate.isBefore(prev.nextContactDate());
    if (beforeRetryDay) {
        return new ScheduleContact("NO_ANSWER", prev.noAnswerCount(), rowNextContactDate, false);
    }
    int count = prev.noAnswerCount() + 1;
    if (count >= NO_ANSWER_MAX_DAYS) {
        return new ScheduleContact("CLOSED", count, null, true);
    }
    return new ScheduleContact("NO_ANSWER", count, rowNextContactDate, false);
}
```

순수 함수라 테스트는 날짜와 이전 상태만 바꿔 가며 쓸 수 있었다. 리뷰에서 나온 "오전 · 오후 통화" 상황이 그대로 테스트 이름이 됐다.

```java
// 실제 코드: backend/src/test/java/com/dadayiksun/crm/contact/domain/FollowUpRuleTest.java (발췌)
@Test
void 다음_연락_예정일_전에_다시_안_받으면_횟수는_그대로_예정일만_새로() {
    // 오전에 안 받아 예정일이 내일인데 오후에 다시 걸어도 안 받음 → 아직 1일차 (하루에 한 번만 센다)
    FollowUpRule.Prev morning = new FollowUpRule.Prev("NO_ANSWER", 1, TOMORROW);
    assertThat(FollowUpRule.after(ContactResult.NO_ANSWER, morning, TOMORROW, TODAY))
            .isEqualTo(new FollowUpRule.ScheduleContact("NO_ANSWER", 1, TOMORROW, false));
}
```

같은 커밋에서 두 데스크가 같은 주기에 동시에 저장해 횟수를 덮어쓰는 경우도 막았다. 후속 처리가 그 주기 행을 읽을 때 `FOR UPDATE OF s`로 잠근다. 나중에 측정해 보니 이 지점(연락 행 INSERT 뒤 후속 처리에서 주기 행을 다시 잠그는 곳)이 교착의 한쪽이 되었고, 그 해결은 [교착 글]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-domain-cycle-and-deadlock %})에 따로 정리했다.

### 2. 문자는 커밋 뒤에 보낸다

2일차에도 안 받아 주기를 끝내면, 수신 동의가 있는 보호자에게 안내 문자를 보낸다. 여기서 정할 것은 "문자 발송을 트랜잭션 안에서 할까, 밖에서 할까"였다.

| 위치 | 문자가 실패하면 | 저장이 롤백되면 |
|------|------|------|
| 트랜잭션 안에서 발송 | 예외가 나면 연락 결과까지 함께 되돌아감 | 이미 나간 문자는 되돌릴 수 없음 |
| 기록만 트랜잭션 안, 발송은 커밋 뒤 (K21, 채택) | 연락 결과는 남고 응답에 `sent = false`로 알림 | 문자를 아직 안 보냈으니 보낼 것도 없음 |

팀 결정 K21대로 **모의 발송 기록은 같은 트랜잭션에 남기고, `SmsSender` 호출은 커밋 뒤**에 했다. 후속 처리 서비스는 보낼 문자를 `PendingSms`로 돌려주기만 하고, 트랜잭션이 없는 `ContactSmsDispatcher`가 저장이 끝난 뒤 보낸다.

```mermaid
sequenceDiagram
    participant C as ContactController
    participant S as ContactSaveService
    participant F as ContactFollowUpService
    participant D as ContactSmsDispatcher
    participant M as SmsSender
    C->>S: save() · @Transactional 시작
    S->>F: apply() · MANDATORY
    F-->>S: Outcome(닫힌 주기, PendingSms)
    S-->>C: Saved (이 시점에 커밋 완료)
    C->>D: sendAfterCommit(saved)
    D->>M: send(phone, body)
    M-->>D: 성공 또는 예외
    D-->>C: 응답 mockSms.sent = true/false
```

후속 처리 서비스에는 `@Transactional(propagation = Propagation.MANDATORY)`를 붙였다. 연락 저장 트랜잭션 밖에서 단독으로 불리면 예외가 나므로, "연락 행과 주기 상태가 따로 커밋되는" 실수를 구조로 막는다.

```java
// 실제 코드: backend/src/main/java/com/dadayiksun/crm/contact/service/ContactSmsDispatcher.java (발췌)
public SaveContactResponse sendAfterCommit(ContactSaveService.Saved saved) {
    ContactFollowUpService.Outcome outcome = saved.followUp();
    ContactFollowUpService.PendingSms pending = outcome.pendingSms();
    SaveContactResponse.MockSms mockSms = null;
    if (pending != null) {
        boolean sent;
        try {
            sms.send(pending.phone(), pending.body());
            sent = true;
        } catch (RuntimeException e) {
            log.warn("2일차 안내 문자를 보내지 못했다 (연락 결과는 저장됨): {}", e.toString());
            sent = false;
        }
        mockSms = new SaveContactResponse.MockSms(sent, pending.template());
    }
    return new SaveContactResponse(saved.contactGroupId(),
            new SaveContactResponse.FollowUp(outcome.closedScheduleIds(), mockSms));
}
```

같은 날 저녁 [문자 모의 발송 PR #245](https://github.com/DaDaYikSun/CRM/commit/63c6f64544c65d785f451a9bc8360f78dd254282)에서 데스크가 직접 누르는 [문자 보내기]도 같은 방식으로 만들었다. 문구 채우기와 기록을 `MockSmsWriter`로 빼서 2일차 문자와 함께 쓴다.

### 3. 전환 판정은 "주기가 닫힌 뒤"에 들어야 한다

방문을 저장하면 visit 도메인은 `VisitRecordedEvent`만 낸다. 이 이벤트를 두 도메인이 듣는다.

- cycle: 그 방문으로 주기를 닫고 다음 주기를 연다.
- contact: 방금 닫힌 주기의 연락 중 1건을 전환으로 표시한다.

contact는 "이 방문이 완료시킨 주기"를 조회하므로, cycle이 먼저 주기를 닫아 두지 않으면 찾을 것이 없다. Spring의 `@EventListener`는 기본적으로 동기 실행이고, 순서가 필요하면 `@Order`를 붙이면 된다고 [공식 문서](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html)에 나와 있다. 그래서 cycle 리스너는 `@Order(0)`, contact 리스너는 `@Order(1)`로 두었다([#154 · PR #232](https://github.com/DaDaYikSun/CRM/commit/8b091e788b3968aaa35e5b7a093eda40212fdabe)).

```mermaid
flowchart LR
    V["방문 저장 (visit)"] -->|"VisitRecordedEvent"| P{"같은 트랜잭션 안에서 순서대로"}
    P -->|"Order 0"| CY["CycleEventListener<br/>주기 닫기 · 다음 주기 열기"]
    CY --> CO["ContactConversionListener (Order 1)<br/>닫힌 주기의 연락 중 1건 전환"]
    CO --> T["커밋 (하나라도 실패하면 방문 저장도 롤백)"]
```

전환으로 셀 연락을 고르는 규칙은 `ConversionRule`이라는 순수 함수로 따로 뒀다. 리스너와 더미 데이터 적재기가 같은 규칙을 쓰기 때문이다.

```java
// 실제 코드: backend/src/main/java/com/dadayiksun/crm/contact/domain/ConversionRule.java (발췌)
public static Optional<Long> convertedContact(List<Contact> contactsOfSchedule, LocalDate dueDate,
                                             int missThresholdDays, LocalDate visitDate) {
    if (visitDate.isAfter(dueDate.plusDays(missThresholdDays))) {
        return Optional.empty();   // 예정일 + 누락 기준을 넘긴 방문은 전환이 아니다
    }
    return contactsOfSchedule.stream()
            .filter(c -> !c.contactedAt().toLocalDate().isAfter(visitDate))   // 방문 뒤 연락은 세지 않는다
            .max(Comparator.comparing(Contact::contactedAt).thenComparing(Contact::contactLogId))
            .map(Contact::contactLogId);
}
```

#### 순서 테스트를 어노테이션 비교에서 실제 이벤트로 바꿨다

처음 순서 테스트는 두 메서드의 `@Order` 값을 리플렉션으로 꺼내 "contact가 cycle보다 크다"를 확인했다. 이 테스트는 **숫자를 비교할 뿐 Spring이 실제로 그 순서로 부르는지는 확인하지 못한다.** 리뷰를 반영하면서 작은 `ApplicationContext`를 띄워 실제로 이벤트를 발행하고 호출 순서를 기록하게 바꿨다([전환 판정 리뷰 반영](https://github.com/DaDaYikSun/CRM/commit/859a21a934d006be669cfa3f7f90f7e4733497ee)).

```java
// 실제 코드: backend/src/test/java/com/dadayiksun/crm/contact/service/ContactConversionListenerTest.java (발췌)
try (AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext()) {
    // 일부러 contact를 먼저 등록한다: 순서는 등록 순서가 아니라 @Order가 정해야 한다
    ctx.registerBean(ContactConversionListener.class,
            () -> new ContactConversionListener(recording, new ContactFakes.Logs()));
    ctx.registerBean(CycleEventListener.class, () -> new CycleEventListener(cycle));
    ctx.refresh();
    ctx.publishEvent(new VisitRecordedEvent(501));
}

assertThat(calls).containsExactly("cycle", "contact");
```

contact 빈을 일부러 먼저 등록한 것이 핵심이다. 등록 순서대로 불렸다면 이 테스트는 실패한다.

같은 리뷰에서 "같은 시각에 전화 행과 2일차 문자 행이 있으면 어느 쪽이 전환인가"도 정했다. 나중에 저장한 문자 행(ID가 큰 쪽)이 전환이고, 이것도 테스트로 고정했다. 또 "접종으로 연락했는데 미용만 받고 간 경우는 전환이 아니다"라는 테스트를 더했다. 연락이 주기 단위로 붙어 있어서, 미용 주기를 닫은 방문은 접종 주기의 연락을 보지 않는다.

### 4. 자정을 넘기면 틀리는 날짜 세 군데

그날 리뷰에서 나온 수정 중 세 개가 같은 종류의 버그였다. **"오늘"을 언제 계산했느냐**의 문제다.

| 위치 | 증상 | 고친 방법 |
|------|------|------|
| 연락 저장 (백엔드) | 기록 시각 `now`와 "내일" 계산이 각각 시계를 따로 읽어, 자정 직전 저장이면 둘의 날짜가 어긋날 수 있음 | `now.toLocalDate().plusDays(1)`로 같은 시각에서 계산 |
| 2일차 확인 창 (S-04) | 패널을 연 채 자정을 넘기면 렌더링 때의 날짜로 비교해 확인 창을 놓침 | [저장] 누른 때 `todayKst()`로 비교 |
| 나가기 경고 (S-09) | 모달을 연 채 자정을 넘기면 손대지 않은 방문 날짜가 '입력 있음'으로 잡힘 | 모달을 연 날을 `openedDate`로 고정해 비교 |

백엔드 쪽은 한 줄이었다([연락 패널 리뷰 반영](https://github.com/DaDaYikSun/CRM/commit/3415d17f16ef6b1648cf1d6671be171e35a4bab4)).

```java
// 실제 코드: backend/src/main/java/com/dadayiksun/crm/contact/service/ContactSaveService.java (diff)
 LocalDateTime now = clock.now();
-LocalDate tomorrow = clock.today().plusDays(1);
+LocalDate tomorrow = now.toLocalDate().plusDays(1); // now와 같은 시각 기준 (자정 경계)
```

프론트의 2일차 확인 창은 두 번 고쳤다. 먼저 날짜를 저장 시점으로 옮겼고([eced7ed](https://github.com/DaDaYikSun/CRM/commit/eced7ed8df02ca1938d877844960c8801d6be003)), 이어서 리뷰에서 "패널을 열어 둔 사이 다른 직원이 1일차 '안 받음'을 남기면 화면의 `noAnswerCount`가 낡아서 확인 없이 주기가 끝난다"는 지적이 나왔다. 그래서 [저장]을 누르면 패널을 한 번 더 불러와 최신 상태로 판단하게 바꿨다([b3dfb49](https://github.com/DaDaYikSun/CRM/commit/b3dfb49d0f53a41446a85feb38410734444c1b2f)).

```tsx
// 실제 코드: frontend/src/features/contact/ContactPanel.tsx (발췌)
// 2일차 확인 창은 저장을 누른 때의 최신 주기 상태와 한국 날짜로 판단한다 (PR #225 리뷰)
async function requestSave() {
  if (!panel) return;
  setSaving(true);
  let latest = items;
  try {
    const fresh = (await getContactPanel(guardianId)).pets.flatMap((p) => p.items);
    latest = items.map((i) => fresh.find((f) => f.scheduleId === i.scheduleId) ?? i);
  } catch {
    // 못 불러오면 지금 화면 값으로 판단한다. 저장 자체는 서버가 최신 상태로 처리한다
  }
  if (isSecondDayNoAnswer(latest, results, todayKst())) {
    setSaving(false);
    dialog.current?.showModal();
    return;
  }
  // ...
}
```

다시 불러오기에 실패해도 저장을 막지 않은 이유는 주석 그대로다. 확인 창은 사용자에게 묻는 장치일 뿐이고, 실제 횟수 판단은 서버의 `FollowUpRule`이 잠근 최신 행으로 한다.

S-09 나가기 경고는 반대 방향의 버그였다. "처음 상태와 다르면 입력이 있다"를 판단할 때 처음 날짜를 매 렌더링의 `today`로 비교하고 있었다. 자정을 넘기면 `today`는 바뀌는데 입력 칸의 날짜는 그대로라, 아무것도 안 건드렸는데 경고가 뜬다. 연 날을 상태로 한 번만 잡아 두는 것으로 고쳤다([54c08f7](https://github.com/DaDaYikSun/CRM/commit/54c08f79f6a79495a7f07895967f4fcbae607d37)).

```tsx
// 실제 코드: frontend/src/features/visit/VisitRecordModal.tsx (발췌)
const [visitDate, setVisitDate] = useState(today);
// 모달을 연 날짜. '입력 있음' 비교에만 쓴다: 연 채로 자정을 넘겨도 손대지 않은 날짜를 입력으로 보지 않게 (PR #254 리뷰)
const [openedDate] = useState(today);
// ...
const { leaveDialog, confirmLeave } = useLeaveConfirm(
  isVisitDirty({ service, vaccineTypeId, visitDate, memo }, openedService, openedDate),
);
```

세 수정을 놓고 보면 규칙은 하나다. **비교하는 두 날짜는 같은 순간에 같은 기준(한국 시간)으로 잡아야 한다.** 저장 판단이면 저장을 누른 순간, "처음과 달라졌나" 판단이면 처음 연 순간이다.

### 5. 그 밖에 같은 날 들어간 것

- 방문 저장 때 아이 행을 `FOR UPDATE`로 잠가, 같은 날 같은 종류 방문이 동시에 두 건 들어오지 않게 했다. 커밋 메시지에는 실제 MySQL에서 동시 3건을 보내 1건만 저장되는 것을 확인했다고 남겼다([b431d26](https://github.com/DaDaYikSun/CRM/commit/b431d26b067fce42026267415bb3c2296884cc99)).
- 수신 동의가 없는 보호자는 화면에서만 [문자]를 막던 것을 서버에서도 409로 막았다.
- 무지개다리(사망)로 바뀐 아이에게는 방문 기록 버튼을 숨기고, 화면 설계에서 '연락 보류'를 그 아이 카드에 보이지 않게 정리했다. 이미 연락 대상에서 빠졌으니 보류가 하는 일이 없기 때문이다.

## 결과 (Result)

| 항목 | 결과 |
|------|------|
| 그날 머지된 PR | 10개 (커밋 시각 09:21 ~ 23:20) |
| 연결된 흐름 | 연락 결과 저장 → 후속 처리 → 커밋 뒤 문자 → 방문 기록 → 주기 닫기 → 전환 표시 |
| 리뷰로 고친 규칙 | '안 받음'은 하루 한 번만 셈, 끝난 주기는 다시 끝내지 않음, 같은 시각이면 나중 문자 행이 전환 |
| 자정 경계 수정 | 3곳 (백엔드 1, 프론트 2) |
| 순서 보장 | `@Order` 숫자 비교 테스트 → 실제 이벤트 발행 테스트 |

### 배운 점

- **규칙은 순수 함수로 빼 두면 리뷰가 테스트가 된다.** "오전 · 오후 통화" 같은 리뷰 지적을 그대로 테스트 한 개로 옮길 수 있었다.
- **순서에 의존하는 코드는 순서를 직접 확인해야 한다.** 어노테이션 값이 맞아도 실제 호출 순서를 보는 테스트가 아니면 의미가 약하다.
- **"오늘"은 값이 아니라 시점이다.** 화면을 오래 열어 두는 업무 도구에서는 렌더링 시점과 행동 시점이 하루씩 어긋날 수 있다.

## 더 학습하면 좋은 개념

- **`@TransactionalEventListener`와 트랜잭션 단계(AFTER_COMMIT 등)**: 이번에는 트랜잭션 없는 빈에서 커밋 뒤 문자를 보냈다. Spring은 이벤트를 커밋 뒤에 받는 방법도 제공하므로, 두 방식의 차이를 알면 같은 문제에 다른 선택지를 가질 수 있다.
- **트랜잭션 전파(Propagation)**: `MANDATORY`로 "혼자 불리면 안 되는 서비스"를 표현했다. `REQUIRED`, `REQUIRES_NEW`와 비교하면 각 전파가 어떤 실수를 막는지 보인다.
- **InnoDB 잠금 읽기(`SELECT ... FOR UPDATE`)**: 횟수 덮어쓰기를 막으려고 쓴 잠금이 나중에 교착의 한쪽이 됐다. 잠금 읽기가 어떤 행에 어떤 잠금을 거는지 알아야 이런 상호작용을 미리 볼 수 있다.
- **시간 주입(`java.time.Clock`)과 시간대**: 백엔드는 시계를 주입받아 한국 시간으로 계산한다. 테스트에서 자정 직전 · 직후를 재현하려면 시계를 바꿀 수 있어야 한다.
- **도메인 이벤트**: visit가 이벤트만 내고 cycle · contact가 듣는 구조는 도메인 사이 직접 호출을 줄이는 방법이다. 같은 트랜잭션에서 듣는 것과 비동기로 듣는 것의 장단점을 비교해 볼 만하다.

## 참고 자료

- [DaDaYikSun/CRM 저장소](https://github.com/DaDaYikSun/CRM)
- [후속 처리 · 전환 판정 규칙 PR #225 커밋](https://github.com/DaDaYikSun/CRM/commit/6ce2480d500546ca850224f8d177d39e19a2e6bd)
- [재방문 전환 표시 PR #232 커밋](https://github.com/DaDaYikSun/CRM/commit/8b091e788b3968aaa35e5b7a093eda40212fdabe)
- [Spring Framework - Standard and Custom Events (ApplicationContext)](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html)
- [Spring Framework - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Framework - Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring Framework Javadoc - @Order](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/annotation/Order.html)
- [MySQL 8.0 Reference Manual - Locking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html)
- [Java SE 17 API - Clock](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/Clock.html)
- [React - useState](https://react.dev/reference/react/useState)
- [MDN - HTMLDialogElement.showModal()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal)
