---
layout: post
title: "모바일 지도 화면의 떠 있는 버튼이 하단 요약바와 겹치는 문제 — bottom 값을 한 시간에 다섯 번 바꾸다"
date: 2026-09-18 18:00:00 +0900
categories: [개발 일지]
tags: [css, mobile, position-fixed, dark-mode, pinder]
mermaid: true
---

## 들어가며 (Situation)

MODULE 1 팀 프로젝트 p:nder 개발 나흘째였다. 전날에는 여행지 탐색 화면에서 미리 만들어 둔 AI 동선으로 바로 일정을 시작하게 했다([여행지 카드를 누를 때마다 AI를 부르지 않도록, 동선을 미리 만들어 DB에 담다]({{ site.baseurl }}{% post_url 2026-09-17-explore-pregenerated-ai-routes %})).

이날은 기능보다 **모바일 화면 다듬기**가 중심이었다. 내 커밋은 10개(09:24~11:42)이고, 그중 7개가 플래너의 `planner.module.css` 한 파일을 고쳤다. 커밋 메시지 여러 곳에 "피드백을 받아"가 적혀 있듯, 실제 폰으로 써 본 반응을 받아 고친 것들이다.

모바일 플래너는 화면이 둘이다.

| 화면 | 하단에 붙은 것 | 떠 있는 버튼 |
|------|---------------|-------------|
| 방문지 목록 | 주소 추가 바(`.addBar`) | AI 도우미 |
| 지도 (« 버튼으로 펼침) | 요약바(`.summaryBar`, 높이 121px) | AI 도우미, 현재 위치 |

떠 있는 버튼 둘은 `position: fixed`라서 어느 화면이든 뷰포트 오른쪽 아래 같은 자리에 붙는다([MDN — position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)). PC 값은 AI 도우미 `bottom: 72px`, 현재 위치 `bottom: 128px`이다. 두 버튼 사이는 56px이다.

전날 저녁(09/17 18:22) 팀원이 커밋 [dd6322a](https://github.com/team-hello-pj/pinder/commit/dd6322a)에서, 모바일에서 아예 숨겨져 있던 AI 도우미 버튼을 `bottom: 180px`로 올려 다시 보이게 했다. 이날 아침은 그 상태에서 시작했다.

## 문제 상황 (Task)

| 증상 | 어디서 |
|------|--------|
| AI 도우미 버튼이 하단 주소 입력바와 겹쳐 보임 | 방문지 목록 화면 |
| AI 도우미(180px)가 현재 위치(128px)보다 위로 올라가 PC와 순서가 뒤집힘 | 지도 화면 |
| 버튼이 요약바에 겹치거나, 반대로 너무 떠 보임 | 지도 화면 |

목표는 단순했다. **지도 화면에서 두 버튼이 요약바 바로 위에, PC와 같은 순서·간격으로 붙어 있게** 하는 것. 그런데 이 한 가지를 맞추는 데 다섯 번의 커밋이 들었다.

## 해결 과정 (Action)

### 1. 09:24 — 목록 화면에서는 AI 도우미를 숨긴다

목록 화면은 하단 입력바 때문에 자리가 좁다. AI 도우미는 지도 화면에서만 보이게 했다. 지도를 펼친 상태는 부모에 `.shellPanelCollapsed` 클래스가 붙는 것으로 알 수 있었다. ([ddcc42c](https://github.com/team-hello-pj/pinder/commit/ddcc42c))

```css
.aiFab {
  display: none;
  bottom: 180px;
}

.shellPanelCollapsed .aiFab {
  display: flex;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` 의 모바일 미디어 쿼리 안 ([ddcc42c](https://github.com/team-hello-pj/pinder/commit/ddcc42c))

JS로 상태를 읽어 조건부 렌더링하는 대신 CSS 선택자 하나로 끝냈다. 버튼의 클릭 동작이나 PC 스타일은 건드리지 않는다.

### 2. 09:40 — 순서가 뒤집힌 것을 간격째 옮겨서 맞춘다

AI 도우미를 180px로 올리면서 현재 위치 버튼(128px)보다 위로 가 버렸다. PC에서는 현재 위치가 위, AI 도우미가 아래다. AI 도우미를 기준으로 **같은 간격 56px**을 더해 현재 위치를 236px로 올렸다. ([b3ad206](https://github.com/team-hello-pj/pinder/commit/b3ad206))

```css
/* PC에서는 현재 위치 버튼(bottom:128px)이 AI 도우미(bottom:72px)보다 위에 쌓이는데,
   모바일에서는 AI 도우미를 180px 로 올리면서 순서가 뒤집혀 있었다 — 같은 간격(56px)을
   유지해 다시 현재 위치 버튼이 AI 도우미 위로 오도록 올린다. */
.currentLocationBtn {
  bottom: 236px;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([b3ad206](https://github.com/team-hello-pj/pinder/commit/b3ad206))

같은 커밋에서 다른 문제도 하나 잡았다. 활동 로그 드로어가 흰 배경이어야 하는데 회색으로 보였다. CSS 파일 안에 `.activityDrawer` 규칙이 **두 번** 있었고, 뒤쪽 규칙이 `z-index`를 42에서 40으로 낮추고 있었다. 화면을 어둡게 덮는 오버레이는 `z-index: 41`이다. 드로어(40)가 오버레이(41) 아래로 내려가니, 흰 드로어 위에 반투명 오버레이가 덮여 회색으로 보인 것이다.

```diff
-.activityDrawer {
-  width: 320px;
-  z-index: 40;
-}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([b3ad206](https://github.com/team-hello-pj/pinder/commit/b3ad206))

중복 규칙을 지우고 너비(320px)만 원래 규칙으로 옮겼다. `z-index`는 원래 값 42로 돌아갔다.

| 요소 | z-index | 중복 규칙 있을 때 | 지운 뒤 |
|------|---------|------------------|---------|
| 활동 로그 드로어 | 42 → 40 | 오버레이 아래 | 42, 오버레이 위 |
| 어둡게 덮는 오버레이 | 41 | 드로어 위 | 드로어 아래 |

### 3. 09:47 → 10:05 → 10:25 — 같은 두 값 사이를 오갔다

여기부터가 이날의 핵심이다. 지도 화면 요약바와 버튼 사이가 40~60px 떠 보였다. 두 버튼을 같이 내려 요약바 바로 위에 붙였다. ([7155e37](https://github.com/team-hello-pj/pinder/commit/7155e37))

```css
.aiFab {
  display: none;
  bottom: 140px;
}
.currentLocationBtn {
  bottom: 196px;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([7155e37](https://github.com/team-hello-pj/pinder/commit/7155e37))

18분 뒤 커밋에는 "너무 내려왔다"는 피드백이 적혀 있다. 모바일 오버라이드를 지우고 PC 값(72px / 128px)으로 되돌렸다. ([1abc565](https://github.com/team-hello-pj/pinder/commit/1abc565))

```css
/* bottom 값은 PC와 동일한 72px 을 그대로 쓴다(모바일에서 하단
   요약바 위쪽으로 더 내렸다가 너무 내려온다는 피드백을 받고 되돌림). */
.aiFab {
  display: none;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([1abc565](https://github.com/team-hello-pj/pinder/commit/1abc565))

다시 20분 뒤 커밋에는 실기기 스크린샷으로 확인한 겹침이 적혀 있다. 버튼이 요약바 **안으로** 파고들어 겹쳐 있었다. 숫자로 보면 당연하다. 요약바 높이가 121px인데 AI 도우미의 아래쪽 끝이 화면 바닥에서 72px이면, 버튼의 아래쪽 절반 가까이가 요약바 영역 안에 놓인다. 다시 140px / 196px로 올렸다. ([0368328](https://github.com/team-hello-pj/pinder/commit/0368328))

```css
/* PC와 같은 bottom:72px 을 모바일에 그대로 쓰면, 모바일 지도
   화면 하단에 항상 떠 있는 요약바(.summaryBar, 높이 121px)의 절반 가까이를 파고들어
   버튼이 요약바 위에 겹쳐 보인다 — 실기기 스크린샷으로 확인된 실제 겹침 버그라 요약바
   높이(121px)보다 확실히 위(140px)로 올려서 요약바 바로 위에 붙게 한다. */
.aiFab {
  display: none;
  bottom: 140px;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([0368328](https://github.com/team-hello-pj/pinder/commit/0368328))

값의 변화를 한 줄로 놓으면 이렇다.

| 시각 | 커밋 | AI 도우미 bottom | 현재 위치 bottom | 이유 |
|------|------|-----------------|-----------------|------|
| 09/17 18:22 | dd6322a (팀원) | 180px | 128px | 모바일에서 숨기지 말고 올려서 보이게 |
| 09:24 | ddcc42c | 180px | 128px | 목록 화면에서는 숨김 |
| 09:40 | b3ad206 | 180px | 236px | 순서 뒤집힘 → 간격 56px 유지 |
| 09:47 | 7155e37 | 140px | 196px | 요약바 바로 위로 |
| 10:05 | 1abc565 | 72px (PC) | 128px (PC) | "너무 내려왔다" |
| 10:25 | 0368328 | 140px | 196px | 실기기 스크린샷: 요약바와 겹침 |

```mermaid
flowchart LR
    A["180 / 128<br/>순서 뒤집힘"] --> B["180 / 236<br/>떠 보임"]
    B --> C["140 / 196<br/>요약바 바로 위"]
    C -->|"피드백: 너무 내려옴"| D["72 / 128<br/>PC 값"]
    D -->|"실기기: 요약바와 겹침"| E["140 / 196<br/>최종"]
```

09:47의 값과 10:25의 값은 똑같다. 10:05의 되돌림은 결과적으로 20분짜리 우회였다. 돌아보면 "너무 내려왔다"는 느낌과 "요약바 높이 121px"이라는 숫자가 부딪혔을 때 숫자를 먼저 봤어야 했다. 버튼의 바닥이 121px보다 아래면 반드시 겹친다. 140px이면 요약바 위로 약 19px 떠 있는 자리다.

09:40 이후 네 번의 변경에서 두 버튼 간격 56px은 그대로 지켰다. 값을 바꿀 때마다 AI 도우미와 현재 위치를 **같은 양만큼** 함께 옮겼기 때문에 순서가 다시 뒤집히는 일은 없었다.

### 4. 09:51, 10:05 — 긴 토스트가 화면 밖으로 잘림

AI 상황 반영(날씨 같은 변수를 넣으면 AI가 동선을 다시 짜는 기능) 결과를 알려 주는 토스트가 모바일에서 양쪽이 잘렸다. 원인은 `white-space: nowrap`에 너비 제한이 없던 것이다. 문구가 길면 한 줄로 화면 너비를 넘어간다. ([7568e2b](https://github.com/team-hello-pj/pinder/commit/7568e2b))

```diff
-  white-space: nowrap;
+  max-width: min(420px, 88vw);
+  white-space: normal;
+  text-align: center;
```

> 실제 코드 — `src/app/planner/planner.module.css` 의 `.toast` ([7568e2b](https://github.com/team-hello-pj/pinder/commit/7568e2b))

`min(420px, 88vw)`는 둘 중 작은 값을 쓴다([MDN — min()](https://developer.mozilla.org/en-US/docs/Web/CSS/min)). PC에서는 420px, 좁은 폰에서는 화면의 88%다. 짧은 토스트는 이 너비보다 좁아서 그대로 한 줄로 보인다. 그런데 실제 기기에서는 420px도 좁아 여러 줄로 잘게 쪼개져 보인다는 피드백이 왔고, `min(560px, 96vw)`로 넓혔다. ([1abc565](https://github.com/team-hello-pj/pinder/commit/1abc565))

### 5. 10:14 — 지도 검색창에 "현재 위치 추가" 버튼

주소 검색 후 지도로 넘어가면 검색창 돋보기 옆에 위치 핀 버튼을 두었다. 누르면 브라우저 현재 위치를 가져와 주소로 바꾼 뒤, 검색 결과를 고를 때와 **같은 확인 팝업**을 띄운다. ([ccf96c0](https://github.com/team-hello-pj/pinder/commit/ccf96c0))

```tsx
const position = await new Promise<GeolocationPosition>((resolve, reject) => {
  navigator.geolocation.getCurrentPosition(resolve, reject, {
    enableHighAccuracy: true,
    timeout: 10000,
  });
});
const x = position.coords.longitude;
const y = position.coords.latitude;

let address = '현재 위치';
try {
  const data = await reverseGeocode(x, y);
  const doc = data.documents?.[0];
  const addressName = doc?.road_address?.address_name || doc?.address?.address_name;
  if (addressName) address = addressName;
} catch (err) {
  // 주소를 못 가져와도 좌표는 이미 있으니 "현재 위치"라는 이름으로 계속 진행한다.
  console.error('reverseGeocode failed:', err);
}

openAddConfirmForDoc({
  id: CURRENT_LOCATION_DOC_ID,
  place_name: '현재 위치',
  address_name: address,
  // ...
  x: String(x),
  y: String(y),
});
```

> 실제 코드 — `src/app/planner/PlannerClient.tsx` ([ccf96c0](https://github.com/team-hello-pj/pinder/commit/ccf96c0), 일부 생략)

설계에서 고른 것은 두 가지다.

| 결정 | 이유 |
|------|------|
| 현재 위치를 Kakao 검색 결과(`doc`) 모양으로 감싸서 기존 `openAddConfirmForDoc`에 넘김 | 추가·취소 흐름을 새로 만들지 않는다. 팝업 제목만 `id === 'current-location'`일 때 "현재 위치를 추가할까요?"로 바꾼다 |
| 역지오코딩이 실패해도 진행 | 좌표는 이미 있다. 주소만 "현재 위치"로 둔다 |

Kakao 좌표계는 `x`가 경도, `y`가 위도다([Kakao Developers — 로컬 API](https://developers.kakao.com/docs/latest/ko/local/dev-guide)). Geolocation API는 `latitude` / `longitude`로 주므로 순서를 바꿔 넣었다([MDN — getCurrentPosition](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition)). 위치 권한이 없거나 10초 안에 못 가져오면 "위치 권한을 확인해주세요" 토스트를 띄운다.

### 6. 10:35 ~ 11:42 — 나머지 세 가지

| 시각 | 커밋 | 문제 | 고친 방법 |
|------|------|------|-----------|
| 10:35 | [f27b62e](https://github.com/team-hello-pj/pinder/commit/f27b62e) | 지도를 펼치는 « 버튼이 잘 안 보임. 테두리와 배경의 명도 차이가 거의 없음 | 모바일에서만 브랜드 색 테두리·배경. PC·다크모드 스타일은 그대로 |
| 10:41 | [fa12094](https://github.com/team-hello-pj/pinder/commit/fa12094) | 내 일정 카드의 날짜 글자를 누르면 바로 달력이 떠서 실수로 날짜가 바뀜 | 그 기능을 지움. 날짜 수정은 연필 아이콘의 "일정 수정" 팝업으로만 |
| 11:42 | [f2afae9](https://github.com/team-hello-pj/pinder/commit/f2afae9) | 다크모드에서 AI 도우미 입력창 글자가 안 보임 | 다크모드에서만 글자색을 흰색으로 |

마지막 것은 원인이 조금 재미있었다. `.aiInput`은 배경색을 따로 지정하지 않았다. 다크모드(`color-scheme: dark`)에서는 브라우저가 `<input>`의 기본 배경을 어둡게 그린다([MDN — color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme)). 그런데 글자색은 `#171719`로 고정돼 있어서 어두운 배경 위에 어두운 글자가 올라갔다.

```css
:global([data-theme='dark']) .aiInput {
  color: #fff;
}
```

> 실제 코드 — `src/app/planner/planner.module.css` ([f2afae9](https://github.com/team-hello-pj/pinder/commit/f2afae9))

CSS Modules는 클래스 이름을 파일마다 바꿔 붙인다. 상위 요소에 붙는 `data-theme` 속성은 모듈 밖의 것이라 `:global()`로 감싸야 선택자가 그대로 남는다([Next.js — CSS](https://nextjs.org/docs/app/getting-started/css)).

날짜 바로 수정 기능을 지운 커밋은 +8 / −143줄이다. 이날 지운 줄의 대부분이 여기서 나왔다.

## 결과 (Result)

| 항목 | 값 (git 기준) |
|------|---------------|
| 이날 커밋 | 10개 (09:24 ~ 11:42) |
| 바뀐 파일 | 4개 |
| 줄 수 | +190 / −187 |
| `planner.module.css`만 고친 커밋 | 7개 |
| 버튼 `bottom` 값을 바꾼 커밋 | 4개 (09:40, 09:47, 10:05, 10:25) |
| 최종 값 (모바일) | AI 도우미 140px, 현재 위치 196px, 간격 56px 유지 |

| 문제 | Before | After |
|------|--------|-------|
| 목록 화면 AI 도우미 | 하단 입력바와 겹침 | 숨김 (지도 화면에서만 보임) |
| 지도 화면 버튼 | 요약바와 겹치거나 순서 뒤집힘 | 요약바 위 약 19px, PC와 같은 순서 |
| 활동 로그 드로어 | 회색 | 흰색 |
| 긴 토스트 | 양쪽 잘림 | 여러 줄로 감쌈 |
| 다크모드 AI 입력창 | 글자 안 보임 | 흰 글자 |

배운 점은 하나로 모인다. **위치를 "느낌"으로 맞추면 같은 값을 왕복한다.** 이날 140px은 두 번 들어갔다. 고정 요소끼리 겹치지 않게 하는 값은 상대 요소의 높이(121px)에서 계산할 수 있었다. 숫자로 정해 두면 "너무 내려왔다"는 피드백이 와도 "요약바보다 아래로는 갈 수 없다"고 바로 답할 수 있다.

예를 들어 요약바 높이를 변수로 두면, 요약바가 바뀌어도 버튼이 따라온다.

```css
/* 예시 코드 — 이날 커밋에는 없다 */
:root {
  --summary-bar-h: 121px;
  --fab-gap: 19px;
}
.aiFab {
  bottom: calc(var(--summary-bar-h) + var(--fab-gap));
}
.currentLocationBtn {
  bottom: calc(var(--summary-bar-h) + var(--fab-gap) + 56px);
}
```

## 더 학습하면 좋은 개념

- **CSS 사용자 정의 속성과 `calc()`** — 위 예시처럼 높이와 간격을 이름으로 두면, 고정 요소들의 위치가 서로에게서 계산된다. 값을 왕복하는 일이 줄어든다.
- **`env(safe-area-inset-bottom)`** — 아이폰 홈 인디케이터 영역만큼 하단을 띄우는 값이다. 하단 고정 바와 떠 있는 버튼을 다루면 다음에 반드시 만난다.
- **쌓임 맥락(Stacking context)** — `z-index`는 같은 쌓임 맥락 안에서만 비교된다. 드로어와 오버레이처럼 숫자 하나 차이로 순서가 바뀌는 구조를 이해하는 바탕이다.
- **`color-scheme`과 폼 컨트롤 기본 스타일** — 다크모드에서 `<input>`, `<select>`의 기본 색은 브라우저가 정한다. 배경과 글자색은 같이 지정해야 한다.
- **Geolocation 권한과 실패 처리** — 권한 거부, 시간 초과, 위치 없음은 각각 다른 오류 코드로 온다. 메시지를 나누면 사용자가 무엇을 해야 할지 알 수 있다.

## 참고 자료

- [MDN — position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [MDN — z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index)
- [MDN — Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Understanding_z-index/Stacking_context)
- [MDN — white-space](https://developer.mozilla.org/en-US/docs/Web/CSS/white-space)
- [MDN — min()](https://developer.mozilla.org/en-US/docs/Web/CSS/min)
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc)
- [MDN — Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [MDN — env()](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
- [MDN — color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme)
- [MDN — Geolocation.getCurrentPosition()](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition)
- [Next.js — CSS](https://nextjs.org/docs/app/getting-started/css)
- [Kakao Developers — 로컬 API](https://developers.kakao.com/docs/latest/ko/local/dev-guide)
