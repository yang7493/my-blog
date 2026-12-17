---
layout: post
title: "여행지 카드를 누를 때마다 AI를 부르지 않도록, 동선을 미리 만들어 DB에 담다"
date: 2026-09-17 18:00:00 +0900
categories: [개발 일지]
tags: [nextjs, gemini, jsonb, geocoding, pinder]
mermaid: true
---

## 들어가며 (Situation)

MODULE 1 팀 프로젝트 p:nder(주소만 넣으면 동선을 짜 주는 AI 플래너) 개발 사흘째였다. 전날에는 AI 도우미와 "AI 생성하기" 마법사를 붙였다. 그 과정은 [AI 도우미를 붙이고, 초대 링크의 권한 상승 취약점을 막기까지]({{ site.baseurl }}{% post_url 2026-09-16-gemini-ai-assistant-and-invite-token %})에 정리했다.

이날 내 커밋은 26개다. 오전·점심의 12개는 전날 만든 기능의 후속 정리였고, 오후의 14개는 모두 **여행지 탐색(explore) 화면**이었다.

| 시간대 | 커밋 수 | 범위 | 주요 내용 |
|--------|--------|------|-----------|
| 10:22 ~ 14:35 | 12 | routes, chat, planner, invite | AI 생성 결과를 일차별로 나누기, AI 도우미 "동선을 수정해줘" 흐름 정리, 초대 링크는 저장을 눌러야 참여, 내 일정 카드에 참여자 표시 |
| 15:21 ~ 17:38 | 14 | explore | "이 여행지로 일정 짜기"를 실제 동선으로 연결, 사진, 지오코딩 실패 복구 |

오전 첫 커밋 [0380247](https://github.com/team-hello-pj/pinder/commit/0380247)은 AI 생성 결과의 방문지마다 `day`(몇 일차)를 받도록 스키마를 넓힌 것이다. 이게 오후 작업의 바탕이 됐다. 이 글은 오후의 explore 작업을 다룬다.

여행지 탐색 화면 자체는 팀원이 9/15에 옮겨 오고 9/16에 실제 백엔드(`destinations` 테이블)로 바꿔 둔 상태였다. 카드마다 "이 여행지로 일정 짜기 →" 버튼이 있었다.

## 문제 상황 (Task)

그 버튼이 아무 일도 하지 않았다.

```tsx
href={`/planner?new=1&destination=${encodeURIComponent(dest.name)}`}
```

> 실제 코드 — `src/app/(main)/explore/ExploreClient.tsx` (053a0e3 직전)

플래너는 `destination` 파라미터를 **아무 곳에서도 읽지 않았다.** 제주도 카드를 눌러도 빈 새 일정이 열렸다.

제약은 하나가 컸다. 커밋 메시지에 적어 둔 대로 Gemini 하루 호출 한도가 **20개, 팀 공용**이었다. AI 도우미와 AI 생성이 모두 이 20개를 나눠 쓴다.

## 해결 과정 (Action)

### 1. 15:21 — 첫 시도: 기존 AI 마법사에 여행지를 미리 채워서 열기

새 팝업을 만들지 않고 전날 만든 "AI 생성하기" 마법사(`AiGenerateWizard`)를 재사용했다. 카드를 누르면 날짜 선택 → 마법사가 열리는데, 지역 선택 단계는 건너뛰고 고른 여행지로 바로 시작한다. ([053a0e3](https://github.com/team-hello-pj/pinder/commit/053a0e3))

여기서 함정이 하나 있었다. 처음에는 `initialRegion`을 `useState`의 초기값으로만 넣었다.

```tsx
const firstStep = initialRegion ? 1 : 0;
const [step, setStep] = useState(firstStep);
const [region, setRegion] = useState<string | null>(initialRegion ?? null);
```

그런데 이 마법사는 **계속 마운트된 채로 `open` prop만 바뀌는** 구조였다. `useState`의 초기값은 처음 마운트될 때 한 번만 쓰인다([React — useState](https://react.dev/reference/react/useState)). 그래서 나중에 어떤 여행지를 골라 열든, 처음 마운트됐을 때의 `initialRegion` 값에 갇혀 버린다. 열릴 때마다 이펙트에서 상태를 다시 초기화하도록 고쳤다.

```tsx
// 이 컴포넌트는 항상 마운트돼 있고 open prop만 바뀌므로(useState 초기값은 처음 마운트될 때
// 한 번만 쓰인다), 열릴 때마다 그 시점의 initialRegion 을 반영해 처음부터 다시 시작한다.
useEffect(() => {
  if (!open) return;
  setStep(initialRegion ? 1 : 0);
  setRegion(initialRegion ?? null);
  setCustomRegion('');
  // ... 나머지 폼 상태 11개도 초기값으로
  setResultSegments([]);
}, [open, initialRegion]);
```

> 실제 코드 — `src/app/(main)/routes/AiGenerateWizard.tsx` ([053a0e3](https://github.com/team-hello-pj/pinder/commit/053a0e3), 중간 생략)

Playwright로 카드 클릭 → 날짜 선택 → 마법사(지역 단계 건너뜀) → AI 생성 → 플래너에 함덕해수욕장, 서우봉 같은 방문지가 채워지는 것까지 확인했다. 동작은 했다.

### 2. 15:44 — 23분 만에 방향을 바꿨다: 미리 만들어 두기

동작은 했지만 카드를 한 번 누를 때마다 Gemini를 한 번 부른다. 하루 20번을 팀이 나눠 쓰는데, 탐색 화면은 사람들이 가볍게 눌러 보는 곳이다. 같은 "제주도"를 열 명이 누르면 열 번 생성한다.

| 방법 | 카드 클릭당 Gemini 호출 | 결과 | 사용자가 바꿀 수 있는 것 |
|------|------------------------|------|------------------------|
| 클릭할 때 실시간 생성 (15:21) | 1회 | 매번 다름 | 스타일, 관심사, 동행, 이동수단 |
| **미리 생성해 DB에 저장 (15:44)** | **0회** | 여행지마다 고정 | 플래너에 들어간 뒤 직접 수정 |

탐색 화면의 카드는 이미 정해진 여행지 11곳이었다. 입력이 정해져 있으니 결과도 미리 만들어 둘 수 있다. 그래서 **우리 AI 동선 생성 기능으로 여행지마다 동선을 한 번 만들어 DB에 저장**하고, 버튼은 저장된 동선만 읽게 바꿨다. ([cd38541](https://github.com/team-hello-pj/pinder/commit/cd38541))

```mermaid
flowchart LR
    subgraph Offline["미리 한 번 (개발자 PC)"]
        S["scripts/generate-destination-routes.js"] -->|"POST /api/route-generate"| G["로컬 dev 서버<br/>Gemini"]
        S -->|"POST /api/kakao"| K["배포 서버의<br/>Kakao 프록시"]
        S -->|"UPDATE destinations"| DB[("destinations.routes<br/>jsonb")]
    end
    subgraph Online["사용자가 카드를 누를 때"]
        C["ExploreClient"] -->|"GET /api/explore/destinations/:id"| API["Route Handler"]
        API --> DB
        C -->|"sessionStorage 핸드오프"| PL["/planner"]
    end
```

생성 스크립트는 웹 앱이 쓰는 API를 그대로 부른다. AI 생성은 로컬 dev 서버의 `/api/route-generate`를, 좌표는 배포된 서버의 Kakao 프록시를 쓴다. 스크립트 주석에 그 이유를 남겼다. 로컬 `.env.local`에는 Kakao 키가 없을 수 있어서다. 키 값은 코드 어디에도 없고 `--env-file=.env.local`로만 읽는다.

플래너로 넘기는 방법은 전날 AI 마법사가 쓰던 `saveAiRouteHandoff`(sessionStorage에 한 번 쓰고, 플래너가 한 번 읽고 지움)를 그대로 썼다. 덕분에 15:21에 마법사에 넣었던 `initialRegion` 코드는 필요가 없어져 되돌렸다.

### 3. 16:01 — 기간 세 가지를 Gemini 한 번으로

다음 요구는 달력 대신 "며칠 동안 다녀오시나요?"에서 **당일치기 / 1박2일 / 2박3일**을 고르게 하는 것이었다. 기간마다 따로 생성하면 여행지 11곳 × 3 = 33번이다. 하루 한도 20을 넘는다.

여기서 오전에 넣은 `day` 필드가 쓰였다. AI 생성 결과의 방문지마다 몇 일차인지 붙어 있으니, **2박3일을 한 번 만들고 앞에서부터 잘라** 세 가지를 만들 수 있다. ([e84d81e](https://github.com/team-hello-pj/pinder/commit/e84d81e))

```js
/** 잘라낸 조각(days개 일차)으로 places/segments 를 다시 번호 매겨 만든다. */
function buildVariant(fullPlaces, days) {
  const places = fullPlaces.filter((p) => p.day < days).map((p, i) => ({ ...p, id: i + 1 }));
  const segments = new Array(Math.max(0, places.length - 1)).fill(TRANSPORT);
  return { places, segments };
}
```

```js
const routes = {};
for (let len = 1; len <= TRIP_DAYS; len++) routes[len] = buildVariant(fullPlaces, len);
return routes;
```

> 실제 코드 — `scripts/generate-destination-routes.js` ([194dc1f](https://github.com/team-hello-pj/pinder/commit/194dc1f) 시점)

스크립트 안에서 `day`는 0부터 센다. `day < 1`이면 1일차만, `day < 2`면 1~2일차다. 잘라낸 뒤에는 `id`를 1부터 다시 매기고, 구간(segments)은 방문지 수보다 하나 적게 만든다.

저장 모양도 바꿨다. `places` / `segments` 두 컬럼을 지우고 `routes` jsonb 컬럼 하나에 기간별로 담았다.

```ts
/**
 * ... 동선 — 당일치기/1박2일/2박3일 세 가지를 `{ "1": {places,segments}, "2": {...}, "3": {...} }`
 * 형태로 담는다. 아직 안 만든 여행지는 null — 그럴 땐 "이 여행지로 일정 짜기"를 쓸 수 없다.
 */
routes: jsonb('routes'),
```

> 실제 코드 — `src/db/schema.ts` ([e84d81e](https://github.com/team-hello-pj/pinder/commit/e84d81e))

조회 API는 `?days=1|2|3`을 받는다. 이상한 값이 오면 당일치기로 본다.

```ts
const daysParam = new URL(request.url).searchParams.get('days');
const days = daysParam === '2' || daysParam === '3' ? Number(daysParam) : 1;
```

> 실제 코드 — `src/app/api/explore/destinations/[id]/route.ts` ([e84d81e](https://github.com/team-hello-pj/pinder/commit/e84d81e))

경주 카드 → "1박2일"을 골라 1~2일차 방문지만 들어가고, 3일차 전용인 양동마을은 빠지는 것까지 확인했다.

| 항목 | 기간마다 생성 | 한 번 생성 후 자르기 |
|------|--------------|-------------------|
| 여행지 11곳 생성 호출 | 33회 | 11회 |
| 기간끼리 장소 일관성 | 기간마다 다른 장소가 나올 수 있음 | 1박2일은 2박3일의 앞부분과 같음 |

### 4. 16:14 — 섹션 이름이 아니라 데이터로 팝업을 건너뛰기

"당장 차키 챙기자"(드라이브하기 좋은 곳) 섹션의 6곳은 당일치기만 의미가 있었다. 이 6곳은 관심사를 "자연/드라이브/전망좋은곳", 이동수단을 자동차로 바꿔 **당일치기 하나만** 다시 생성했다. 이를 위해 스크립트에 `--days`, `--style`, `--interests`, `--transport` 옵션을 붙였다. ([3f55050](https://github.com/team-hello-pj/pinder/commit/3f55050))

그러면 화면은 이 카드에서 "며칠 동안?"을 묻지 않아야 한다. 섹션 이름으로 분기하면 섹션 이름이 바뀔 때마다 코드가 깨진다. 그래서 서버가 **저장된 기간 목록**을 같이 내려 주게 했다.

```ts
const routes = row.routes as StoredRoutes | null;
const availableTripLengths = ([1, 2, 3] as DestinationTripLength[]).filter((len) => {
  const variant = routes?.[String(len) as '1' | '2' | '3'];
  return Boolean(variant?.places?.length);
```

> 실제 코드 — `src/lib/server/destinations.ts` ([3f55050](https://github.com/team-hello-pj/pinder/commit/3f55050), 일부)

```tsx
// 미리 만들어 둔 기간이 하나뿐이면(예: 드라이브 코스는 당일치기만) 굳이 묻지 않고 바로 시작한다.
if (dest.availableTripLengths.length === 1) {
  void startWithDestinationRoute(dest.id, dest.availableTripLengths[0]);
  return;
}
setDurationModalDest(dest);
```

> 실제 코드 — `src/app/(main)/explore/ExploreClient.tsx` ([3f55050](https://github.com/team-hello-pj/pinder/commit/3f55050))

모달 안의 선택지도 `availableTripLengths`로 걸렀다. 만들어 두지 않은 기간은 버튼 자체가 나오지 않는다.

```mermaid
flowchart TD
    A["카드의 '이 여행지로 일정 짜기'"] --> B{"로그인?"}
    B -->|"아니오"| L["/login"]
    B -->|"예"| C{"availableTripLengths 개수"}
    C -->|"1개"| D["그 기간 동선 바로 조회"]
    C -->|"2개 이상"| E["'며칠 동안 다녀오시나요?'<br/>저장된 기간만 버튼으로"]
    E --> D
    D --> F{"동선 있음?"}
    F -->|"없음"| G["'아직 준비된 동선이 없어요.'"]
    F -->|"있음"| H["sessionStorage 핸드오프<br/>→ /planner?new=1&mode=ai"]
```

### 5. 16:32 — seed 스크립트를 다시 돌리면 안 되는 이유

"가을 타나봐" 섹션에 남이섬·내장산·담양 3곳을 추가했다. 여행지 데이터는 원래 `scripts/seed-destinations.mjs`로 넣는데, 이 스크립트는 `destinations` 행을 **통째로 지우고 다시 넣는다.** 다시 돌리면 방금 만든 드라이브 코스 동선(`routes`)까지 날아간다. ([2d17866](https://github.com/team-hello-pj/pinder/commit/2d17866))

| 선택지 | 결과 |
|--------|------|
| seed 스크립트 재실행 | 3곳 추가됨, 대신 기존 14개 행의 `routes`가 전부 사라짐 → 다시 생성해야 함 (Gemini 호출) |
| **부제 UPDATE + 새 여행지 INSERT만 직접 적용** | 기존 동선 보존 |

두 번째로 했고, seed 스크립트 소스도 같은 내용으로 고쳐 두었다. 다음에 누가 실행해도 데이터 모양은 맞게 하려는 것이다. 15:44 커밋에서 생성 스크립트 머리에 "seed를 다시 돌렸다면 이 스크립트도 다시 돌려야 한다"는 주의를 남겨 둔 것도 같은 이유다.

이 섹션 5곳은 여행지마다 미리 적어 둔 소개 문구(`desc`)도 관심사에 넣어 다시 생성했다(`--use-desc`). 소개와 동선이 서로 맞게 하려는 것이다.

### 6. 16:50 ~ 17:38 — 카드 사진

카드에 실제 사진을 넣었다. `destinations`에 `imageUrl` 컬럼을 두고, 값이 없으면 원래 자리표시자를 그대로 쓴다. 사진은 6개 커밋에 나눠 14곳 모두 넣었다. ([45fb0a0](https://github.com/team-hello-pj/pinder/commit/45fb0a0) 외)

세로로 긴 사진은 4:3 카드에서 가운데 기준으로 위아래가 잘린다. 남이섬 사진은 하늘만 보였다. 여행지별 `imagePosition` 컬럼을 두고 CSS `object-position` 값을 그대로 넣었다. ([2187944](https://github.com/team-hello-pj/pinder/commit/2187944))

```tsx
style={
  dest.imagePosition ? { objectPosition: dest.imagePosition } : undefined
}
```

> 실제 코드 — `src/app/(main)/explore/ExploreClient.tsx` ([2187944](https://github.com/team-hello-pj/pinder/commit/2187944))

남이섬은 `center bottom`으로 두어 "NAMI ISLAND" 조형물이 있는 아래쪽이 보이게 했다([MDN — object-position](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position)).

### 7. 17:38 — 지도에 핀이 거의 안 뜨는 여행지

"가을 타나봐" 여행지 동선을 플래너에서 열면 지도에 핀과 경로가 거의 안 떴다. 저장된 데이터를 보니 좌표(`x`, `y`)가 `null`인 장소가 있었다. 공통점은 이름이었다.

| AI가 준 장소명 | 문제 |
|----------------|------|
| 아바이마을 및 갯배체험 | 두 장소를 "및"으로 묶음 |
| 경주 풍력 발전단지 (바람의 언덕) | 정식 이름 + 괄호 안 별칭 |

이런 합성 이름은 Kakao 키워드 검색에 걸리지 않았다([Kakao Developers — 로컬 API](https://developers.kakao.com/docs/latest/ko/local/dev-guide)). 게다가 `--use-desc`로 스크립트를 넓히면서 로그에서 `(좌표없음)` 표시가 빠져 있어서, 실패가 생겨도 눈에 띄지 않았다.

지오코딩이 실패하면 이름을 조각내 한 번 더 찾도록 했다. ([194dc1f](https://github.com/team-hello-pj/pinder/commit/194dc1f))

```js
/** "A 및 B", "A & B", "A (B)" 같은 합성 이름은 Kakao 검색에서 잘 안 잡혀서, 조각으로 나눠 다시 시도한다. */
function simplifiedCandidates(name) {
  const candidates = new Set();
  const parenMatch = name.match(/^(.*?)\s*\(([^)]+)\)\s*$/);
  if (parenMatch) {
    candidates.add(parenMatch[1].trim());
    candidates.add(parenMatch[2].trim());
  }
  for (const sep of [' 및 ', ' & ', ' 및', '&']) {
    if (name.includes(sep)) name.split(sep).forEach((p) => p.trim() && candidates.add(p.trim()));
  }
  candidates.delete(name);
  return Array.from(candidates);
}
```

```js
const queries = [
  ...(addressHint
    ? [`${region} ${addressHint} ${name}`, `${region} ${name}`, name]
    : [`${region} ${name}`, name]),
  ...simplifiedCandidates(name).flatMap((c) => [`${region} ${c}`, c]),
];
```

> 실제 코드 — `scripts/generate-destination-routes.js` ([194dc1f](https://github.com/team-hello-pj/pinder/commit/194dc1f))

쿼리는 구체적인 것부터 느슨한 것 순서다. "지역 + 주소 힌트 + 이름" → "지역 + 이름" → "이름" → "지역 + 조각" → "조각". 첫 번째로 결과가 나온 쿼리의 좌표를 쓴다. `Set`을 쓴 이유는 괄호와 "및"이 함께 있을 때 같은 조각이 두 번 들어가지 않게 하려는 것이다.

로그에는 다시 `(좌표없음)`을 찍게 했다. 이미 저장된 14개 여행지의 좌표 없는 장소 약 15곳은 **Gemini를 다시 부르지 않고** 이름만으로 재지오코딩해서 DB를 직접 고쳤다. 동선을 다시 생성하면 한도도 쓰고 장소도 바뀌기 때문이다.

## 결과 (Result)

| 항목 | Before (15:21 이전) | After (17:38) |
|------|--------------------|---------------|
| "이 여행지로 일정 짜기" | 빈 새 일정이 열림 | 저장된 동선으로 플래너가 채워짐 |
| 카드 클릭당 Gemini 호출 | — (15:21 방식은 1회) | 0회 |
| 동선이 준비된 여행지 | 0곳 | 14곳 (11곳 + 가을 3곳) |
| 기간 선택 | 달력 | 당일치기 / 1박2일 / 2박3일 (드라이브 6곳은 당일치기 바로 시작) |
| 여행지당 생성 호출 | — | 1회 (세 기간을 잘라서 만듦) |
| 카드 사진 | 자리표시자 | 14곳 실제 사진 |

| 이날 전체 (git 기준) | 값 |
|---------------------|----|
| 내 커밋 | 26개 (explore 14개) |
| 바뀐 파일 | 37개 |
| 줄 수 | +1,403 / −497 (사진 바이너리 제외) |

배운 점은 이렇다.

- **입력이 정해져 있으면 AI 호출은 미리 해 둘 수 있다.** 실시간 생성은 15:21에 동작까지 확인했지만, 한도를 보면 23분 만에 버리는 게 맞았다.
- **원본 데이터를 지우고 다시 넣는 seed는 그 위에 쌓은 데이터까지 지운다.** 파생 데이터가 생기면 seed를 다시 돌릴 때의 결과를 주석으로 남겨야 한다.
- **실패 로그가 사라지면 실패도 사라진 것처럼 보인다.** `(좌표없음)` 한 단어가 빠진 사이에 약 15곳이 좌표 없이 저장됐다.

## 더 학습하면 좋은 개념

- **사전 계산(precomputation)과 캐시 무효화** — 미리 만든 동선은 여행지 정보가 바뀌면 낡는다. 언제 다시 만들지 정하는 것이 캐시 무효화 문제다.
- **API 쿼터와 rate limit** — Gemini는 분당·일당 요청 수 한도가 모델과 등급마다 다르다. 한도를 알고 설계하면 이날 같은 방향 전환을 더 일찍 할 수 있다.
- **PostgreSQL jsonb** — 기간별 동선을 한 컬럼에 담았다. jsonb는 키 순서와 중복 키를 보존하지 않고, 인덱스와 연산자가 따로 있다는 점을 알아 두면 좋다.
- **React에서 상태를 초기화하는 방법** — 이펙트로 상태를 하나씩 되돌리는 대신, 컴포넌트에 `key`를 바꿔 주면 상태가 통째로 새로 만들어진다. 15:21의 함정을 푸는 다른 방법이다.
- **지오코딩 정확도와 장소명 정규화** — AI가 만든 이름은 검색용 이름과 다르다. 생성 단계에서 "검색 가능한 정식 이름"을 따로 받게 하는 방법도 있다.

## 참고 자료

- [React — useState](https://react.dev/reference/react/useState)
- [React — Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [Next.js — Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [PostgreSQL — JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [Drizzle ORM — PostgreSQL column types](https://orm.drizzle.team/docs/column-types/pg)
- [Gemini API — Rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- [Kakao Developers — 로컬 API](https://developers.kakao.com/docs/latest/ko/local/dev-guide)
- [MDN — object-position](https://developer.mozilla.org/en-US/docs/Web/CSS/object-position)
