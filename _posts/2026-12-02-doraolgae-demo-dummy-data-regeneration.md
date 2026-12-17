---
layout: post
title: "시연 더미 데이터의 누락 아이 368마리를 95마리로: 예방약 주기와 '적재하는 날 오전 연락'을 고친 하루"
date: 2026-12-02 18:00:00 +0900
categories: [개발 일지]
tags: [dummy-data, nodejs, seed, demo, data-generation]
mermaid: true
---

## 들어가며 (Situation)

MODULE 3 팀 프로젝트 **돌아올개**(동물병원 재방문 관리 CRM)는 시연 날 실제 병원처럼 보이는 데이터가 필요했다. 실제 병원 데이터는 쓸 수 없으니, 저장소에는 Node.js로 만든 **더미 데이터 생성기**가 있다. 생성기가 보호자 · 반려견 · 접종 · 미용 · 연락 CSV를 만들고, 앱이 local · demo 프로필로 켜질 때 적재기가 그 CSV를 DB에 넣는다.

12월 2일 오전에 내가 올린 커밋은 두 묶음이었다.

| 시각 | PR | 내용 |
|------|------|------|
| 10:08 ~ 10:46 | #402, #403, #408, #409 | 대시보드 두 칸 격자 · 카드 글자 대비 · 번호 오류 'N명' 배지, '오늘 이미 연락함' 문구를 정책 4-2에 맞춘 문서 3건 |
| 11:38 ~ 11:46 | #411 | 더미 생성기 수정, CSV 다시 만들기, README · 작성 매뉴얼 갱신 |

이 글은 두 번째 묶음, **시연 더미 데이터를 다시 만든 과정**을 정리한 것이다. 연락 · 전환 규칙 자체는 [11월 27일 일지]({{ site.baseurl }}{% post_url 2026-11-27-doraolgae-contact-followup-conversion %})에, 프로젝트의 핵심 기술 문제는 [순환 의존성과 교착 글]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-domain-cycle-and-deadlock %})에 있다.

## 문제 상황 (Task)

이전 CSV를 적재하고 대시보드를 열면 숫자가 시연에 쓸 수 없는 모양이었다. README에 남긴 숫자(같은 날 적재 기준)는 이렇다.

| 화면 숫자 | 이전 CSV |
|------|------|
| 누락 아이 (열린 주기, 판정 있음) | 368마리 (심장사상충 267 · 구충제 266 · 코로나 64 …) |
| 대시보드 누락 카드 | 353마리 |
| 오늘 할 일 카드 | 37마리 중 0마리 처리 |
| 이번 주 카드 | 86마리 중 0마리 처리 |

문제는 두 가지였다.

1. **누락이 너무 많다.** 병원 아이가 약 400마리 규모인데 누락 아이가 368마리면, "와야 할 날이 지난 아이를 찾는다"는 화면이 의미가 없다. 그것도 대부분이 심장사상충 · 구충제(예방약)였다.
2. **'처리한 수'가 늘 0이다.** 데이터가 끝 날짜(어제)까지만 있으니 적재한 날 아침에는 아무도 연락하지 않은 상태다. 대시보드의 "N마리 중 M마리 처리"가 시연 내내 0으로 보인다.

제약도 분명했다.

- CSV는 손으로 고치지 않는다. 생성 스크립트를 고치고 다시 만든다.
- **미래 기록은 없어야 한다**(#320). 적재하는 날의 지금보다 늦은 연락이 들어가면 안 된다.
- 매뉴얼 목표(누락률 도입 전 30% 안팎 → 도입 뒤 15~20%, 결과별 전환율, 연락 700~1,300건)를 계속 지켜야 한다.

## 해결 과정 (Action)

### 1. 누락 368마리의 원인: 예방약을 "안 쓰는 아이"가 전부 누락이 됐다

생성기를 따라가 보니 원인은 예방약 비율 설정에 있었다. 접종 규칙상 심장사상충 · 구충제는 **모든 아이에게 예정이 열린다.** 그런데 생성기는 병원에서 예방약을 받는 아이를 각각 55%, 35%로만 두고, 나머지는 "첫 예정부터 오지 않는다"로 처리했다.

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (수정 전)
for (const [code, share] of [['HEARTWORM', 0.55], ['DEWORM', 0.35]]) {
  const uses = chance(share);
  simulate(p, 'VACCINE', code, [], uses ? { missBase: 1.0, floor: START } : { stop: () => true });
}
```

예정은 열렸는데 방문이 없으니, 0시 누락 판정이 돌면 그 아이들이 모두 누락이 된다. 주요 접종이 아니라서 **누락률** 계산에는 들어가지 않았지만, 누락 **탭과 카드**에는 그대로 나왔다. 심장사상충 267, 구충제 266이 이렇게 생긴 숫자였다.

선택 접종(코로나 장염 · 켄넬코프 · 인플루엔자)에도 비슷한 구멍이 있었다. 어른 아이는 1회만 맞히고 멈췄는데(`if (!p._puppy) break;`), 규칙은 1회 뒤 14일에 2회차 예정을 연다. 그 예정이 열린 채 누락으로 쌓였다.

### 2. 예방약은 "대부분 꾸준히 받는다"로 다시 모델링했다

예방약은 대부분의 아이가 한 달 · 석 달 주기로 꾸준히 받는다는 가정으로 바꾸고, 비율과 주기마다의 확률을 따로 두었다([#410 생성기 수정](https://github.com/DaDaYikSun/CRM/commit/19889ba7c34c20e06ac374d57e1f0e3448d2295b)).

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (발췌)
// 심장사상충 · 구충제를 병원에서 꾸준히 받는 아이 비율과, 그 아이들의 주기마다 누락 배수 (한 달 주기라 낮게 두어야 누락이 쌓이지 않는다)
const PREVENTIVE_SHARE = 0.98;
const PREVENTIVE_MISS_BASE = 0.03;
const PREVENTIVE_LATE_BASE = 0.3; // 늦게 오는 일도 드물게: 한 달 주기라 늦은 주기가 오늘 탭을 채우지 않게
const PREVENTIVE_CONTACT_BASE = 0.7; // 예방약 주기는 많아서 늦은 아이 연락을 일부만 남긴다

const usesPreventive = chance(PREVENTIVE_SHARE);
for (const code of ['HEARTWORM', 'DEWORM']) {
  simulate(p, 'VACCINE', code, [], usesPreventive
    ? { missBase: PREVENTIVE_MISS_BASE, lateBase: PREVENTIVE_LATE_BASE, contactBase: PREVENTIVE_CONTACT_BASE, comesBack: true, floor: START }
    : { stop: () => true });
}
```

여기서 고민한 것은 **주기 길이**였다. 종합백신은 1년에 한 번이지만 심장사상충은 한 달에 한 번이다. 같은 누락 확률을 주면 한 달 주기는 1년에 12번 기회가 있어 누락이 훨씬 빨리 쌓인다. 그래서 누락 · 늦음 · 연락 확률에 각각 배수를 곱할 수 있게 `outcome()`의 인자를 옵션 객체로 바꿨다.

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (발췌)
function outcome(p, service, code, due, { missBase = 1, lateBase = 1, contactBase = 1, comesBack = false } = {}) {
  // ...
  else if (r < missRate + LATE_WITHIN_RATE * lateBase) visit = addDays(due, randInt(1, MISS_THRESHOLD_DAYS)); // 늦었지만 기준 안
```

`comesBack`은 "연락에서 거절해도 다음 주기엔 온다"는 뜻이다. 종합백신을 거절한 보호자는 그 해에 안 올 수 있지만, 예방약은 이번 달만 늦고 다음 달엔 오는 편이 자연스럽다.

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (발췌)
// comesBack: 예방약처럼 다음 달에도 오는 아이는 이번 주기만 늦게(기준 밖) 온다
const notComing = (due, comesBack = false) =>
  (comesBack || chance(0.5) ? addDays(due, randInt(MISS_THRESHOLD_DAYS + 1, 60)) : null);
```

선택 접종은 기초 2회를 어른 아이에게도 맞히고, 그 뒤 추가접종 주기를 주요 접종처럼 돌게 했다.

| 항목 | 수정 전 | 수정 후 |
|------|------|------|
| 예방약 받는 아이 | 심장사상충 55% · 구충제 35% | 98% (두 약 함께) |
| 예방약 주기마다 누락 배수 | 1.0 | 0.03 |
| 거절 뒤 다음 주기 | 안 올 수 있음 | 다음 주기엔 옴 |
| 선택 접종 (어른 아이) | 1회 뒤 멈춤 → 2회차 예정 누락 | 기초 2회 뒤 추가접종 주기 |

### 3. 예방약이 고쳐지자 전환율이 목표를 넘었다

예방약을 꾸준히 받게 하자 다른 숫자가 움직였다. 예방약 주기는 늦더라도 기준(14일) 안에 오는 경우가 많은데, 전환 판정은 "연락 뒤 기준 안 방문"을 전환으로 센다. 연락과 무관하게 원래 올 아이들이 전환으로 잡히면서 '예약함'의 전환율이 매뉴얼 목표(80~90%)를 넘었다.

그래서 '예약함' 뒤 방문 확률을 0.76에서 0.55로 낮췄다. 코드 주석에도 이유를 남겼다.

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (발췌)
// 예약함 뒤 기준 안 방문 확률. 예정일 뒤 14일 안에 원래 올 아이(예방약 늦은 주기 등)는 이와 상관없이 전환이 되므로
// 결과 전환율이 매뉴얼 3-3(80~90%)이 되게 낮게 둔다 (#410에서 0.76 → 0.55)
const CONVERT_RATE = {
  BOOKED: 0.55, REFUSED: 0.06, OTHER_HOSPITAL: 0.03, WRONG_NUMBER: 0,
  NO_ANSWER_PHONE: 0.25, NO_ANSWER_SMS: 0.45,
};
```

생성기는 `mulberry32`로 만든 시드 고정 난수를 쓴다. 같은 씨앗과 끝 날짜면 늘 같은 CSV가 나온다. 확률을 바꾸면 결과도 바뀌므로, 목표를 모두 만족하는 씨앗을 다시 골랐다. 이번에는 목표에 **누락 아이 60~100마리**를 더했고, 기본 씨앗이 76에서 25로 바뀌었다.

### 4. '처리한 수 0'은 적재하는 날 오전 연락으로 채웠다

두 번째 문제는 시간의 문제였다. 데이터는 끝 날짜(어제)에서 끝나는데, 시연은 오늘 한다. 오늘 오전에 데스크가 이미 몇 명에게 연락한 상태를 만들어야 했다.

단, **미래 기록이 생기면 안 된다.** CSV를 오전 10시에 만들었는데 10시 30분 연락이 들어 있으면, 적재 직후 화면에는 "아직 오지 않은 시각의 연락"이 보인다. 그래서 규칙을 이렇게 정했다.

```mermaid
flowchart TD
    A["끝 날짜 다음 날 = CSV 만드는 날?"] -->|"아니오"| X["오전 연락 넣지 않음"]
    A -->|"예"| B["그날 오늘 · 이번 주 탭에 나올 열린 주기 모으기"]
    B --> C["보호자별로 묶기<br/>(누락 판정 · 다음 주 예정 · 무지개다리 · 보류 제외)"]
    C --> D{"보호자마다 35% 확률"}
    D -->|"뽑힘"| E["09:00~10:55 중 시각 하나"]
    E --> F{"생성한 시각보다 이른가?"}
    F -->|"예"| G["그 보호자의 대상 항목을 한 묶음으로 연락 기록"]
    F -->|"아니오"| H["빼고 개수만 출력"]
```

보호자마다 **한 묶음**으로만 넣은 것은 정책(POL-CNT-006, 같은 보호자 같은 날 거듭 연락 없음) 때문이다. '전화 안 받음'이면 다음 연락 예정일을 다음 날로 두고, 2일차는 다음 날 일이라 넣지 않는다.

```js
// 실제 코드: backend/scripts/dummy/generate-dummy.mjs (발췌)
const LOAD_DAY = addDays(END, 1);
const NOW_KST = new Date(Date.now() + 9 * 3600000).toISOString().slice(0, 19).replace('T', ' ');
// ...
if (LOAD_DAY === NOW_KST.slice(0, 10)) {
  // ... 그날 탭에 나올 주기를 보호자별로 모은 뒤
  for (const [o, items] of byOwner) {
    if (!chance(TODAY_DONE_SHARE)) continue;
    // ...
    const at = time(LOAD_DAY, randInt(9, 10), pick([0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55]));
    if (at >= NOW_KST) { todayStat.dropped++; continue; } // 생성한 시각 뒤 연락은 미래 기록이다
    // ... 보호자의 대상 항목마다 같은 contact_group_id로 한 행씩
  }
}
```

난수는 `at >= NOW_KST` 검사 **전에** 뽑는다. 그래서 11시 뒤에 만들면 모든 보호자가 들어가고 결과가 매번 같다. 11시 전에 만들면 뺀 보호자 수를 출력해서, 시연 전 다시 넣는 사람이 "11시 뒤에 다시 만들라"는 것을 알 수 있게 했다.

#### 점검 스크립트도 같은 규칙으로 바꿨다

생성기와 별도로 `check-dummy.mjs`가 매뉴얼 점검표를 확인한다. 이전에는 "끝 날짜 뒤 기록은 하나도 없다"였는데, 이제는 "끝 날짜 다음 날 오전의, 지금보다 이른 연락"만 허용하도록 바꿨다.

```js
// 실제 코드: backend/scripts/dummy/check-dummy.mjs (발췌)
// 끝 날짜 뒤 기록은 적재하는 날(끝 날짜 다음 날) 오전 연락만, 그것도 지금(한국 시간)보다 이른 것만 된다 (#320, #410)
const future = (r) => r.visit_date ? r.visit_date > END
  : r.contacted_at.slice(0, 10) > LOAD_DAY || (r.contacted_at.slice(0, 10) === LOAD_DAY && r.contacted_at >= NOW_KST);
```

적재하는 날 오전 연락은 아직 방문할 시간이 없었으므로 **기대 전환율 계산에서는 뺐다.** 넣으면 '예약함'인데 아직 안 온 행이 늘어 전환율이 낮게 나온다. README에는 대시보드 기간을 적재하는 날까지 넓히면 '예약함'이 82.0%(209 / 255)로 내려간다는 점도 적어 두었다.

### 5. 다시 만들고, 문서로 순서를 남겼다

생성 → 점검 → 적재 → 대시보드 대조의 순서를 README '시연 전 다시 넣기'에 갱신했다([README 갱신](https://github.com/DaDaYikSun/CRM/commit/4470dffce3cb39edcc5921e2add22baf3fac66da)).

```mermaid
flowchart LR
    A["앱 끄기 · DB 백업"] --> B["적재하는 날 11시 뒤<br/>generate-dummy.mjs"]
    B --> C["check-dummy.mjs<br/>점검표 통과"]
    C --> D{"출력 숫자가 목표 안?"}
    D -->|"아니오"| E["DUMMY_SEED 바꿈"]
    E --> B
    D -->|"예"| F["같은 날 테이블 비우고<br/>local · demo 프로필로 적재"]
    F --> G["대시보드 숫자 대조"]
```

생성기는 이번에 출력에 **기대 누락 아이 수(종류별)**와 **적재하는 날 연락 수**를 더했다. 적재 뒤 대시보드에 나올 숫자를 생성 단계에서 미리 보고, 적재 뒤 같은지 확인할 수 있다.

## 결과 (Result)

README에 기록한 같은 날(2026-12-02) 적재 기준 숫자다.

| 숫자 | 이전 CSV | 새 CSV (씨앗 25, 끝 날짜 2026-12-01) |
|------|------|------|
| 누락 아이 | 368마리 | **95마리** (미용 39 · 종합백신 25 · 광견병 21 · 심장사상충 17 · 구충제 12 · 코로나 3 · 인플루엔자 1 · 켄넬코프 1) |
| 대시보드 누락 카드 | 353마리 | **72마리** |
| 오늘 할 일 카드 | 37마리 중 0마리 처리 | **32마리 중 13마리 처리** |
| 이번 주 카드 | 86마리 중 0마리 처리 | **123마리 중 36마리 처리** |

매뉴얼 목표도 계속 지켰다.

| 지표 | 새 CSV | 목표 |
|------|------|------|
| 접종 누락률 (도입 전 → 도입 뒤) | 27.9% → 17.6% | 30% 안팎 → 15~20% |
| 미용 누락률 (도입 전 → 도입 뒤) | 28.9% → 17.4% | 30% 안팎 → 15~20% |
| 예약함 전환 (전화 · 문자) | 84.5% · 88.2% | 80~90% |
| 거절 전환 | 6.7% | 5~10% |
| 다른 병원 다님 전환 | 4.5% | 0~5% |
| 번호 오류 전환 | 0% | 0% |

이번 주 카드의 대상이 86마리에서 123마리로 늘어난 것은 README에 적은 대로 예방약을 꾸준히 받는 아이가 많아져서다. 한 달 주기라 이번 주에 예정이 있는 예방약 주기가 늘 있다. 대신 적재 시간이 README 기준 2분쯤에서 4분쯤으로 늘었다.

### 배운 점

- **집계에서 빠지는 데이터가 화면을 망칠 수 있다.** 예방약은 누락률 계산에서 빠져 있어서 목표 숫자만 볼 때는 문제가 안 보였다. 목표에 "누락 아이 수"를 더하고 나서야 화면 기준으로 확인할 수 있었다.
- **확률 하나를 바꾸면 다른 지표가 따라 움직인다.** 예방약 누락을 낮추자 전환율이 올라갔다. 생성기가 누락률과 기대 전환율을 함께 출력하므로, 한 값을 바꿀 때마다 다른 지표가 목표 안인지 같이 봐야 한다.
- **시연 데이터에도 "지금"이 있다.** 데이터가 어제에서 끝나면 오늘 화면은 늘 비어 있다. 미래 기록을 만들지 않으면서 오늘을 채우려면 생성 시각을 기준으로 잘라야 했다.

## 더 학습하면 좋은 개념

- **시드 고정 의사 난수 생성기(PRNG)**: 같은 씨앗이면 같은 CSV가 나오기 때문에 리뷰와 재현이 가능했다. `Math.random()`이 왜 이런 용도에 맞지 않는지 비교해 보면 좋다.
- **합성 데이터(Synthetic Data) 검증**: 생성 단계의 기대값과 적재 뒤 실제 집계를 행 단위로 대조하는 방식은 데이터 파이프라인 테스트에서도 쓰인다.
- **시간대와 날짜 경계 처리(`Intl.DateTimeFormat`)**: 이번 스크립트는 UTC에 9시간을 더해 한국 시간을 만들었다. 시간대 API를 쓰는 방식과 차이를 알아 두면 서머타임이 있는 지역에서도 안전하게 쓸 수 있다.
- **Spring 프로필(Profiles)**: 더미 적재기는 local · demo 프로필에서만 돈다. 운영 DB에 시연 데이터가 들어가지 않게 막는 기본 장치다.
- **mysqldump와 백업 · 복구 절차**: 시연 전 다시 넣기는 테이블을 비우는 작업이라, 백업을 먼저 뜨고 완료를 확인하는 순서가 중요하다.

## 참고 자료

- [DaDaYikSun/CRM 저장소](https://github.com/DaDaYikSun/CRM)
- [시연 더미 데이터 수정 PR #411 커밋](https://github.com/DaDaYikSun/CRM/commit/7919670e76d95c2a25f43c58601772e26f5dbc22)
- [더미 생성기 수정 커밋 (#410)](https://github.com/DaDaYikSun/CRM/commit/19889ba7c34c20e06ac374d57e1f0e3448d2295b)
- [MDN - Math.random()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)
- [MDN - Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
- [MDN - Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)
- [Node.js - File system (fs)](https://nodejs.org/api/fs.html)
- [Spring Boot - Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
- [MySQL 8.0 Reference Manual - mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
