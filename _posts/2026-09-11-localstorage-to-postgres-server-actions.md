---
layout: post
title: "localStorage로 만든 일정 화면 3개를 화면 코드는 거의 그대로 두고 PostgreSQL로 옮기기"
date: 2026-09-11 18:00:00 +0900
categories: [개발 일지]
tags: [nextjs, server-actions, postgresql, localstorage, typescript]
mermaid: true
---

## 들어가며 (Situation)

MODULE 1 팀 프로젝트와 별개로, 이날은 개인 저장소 `testcoding`에서 **기획 문서 → 화면 → 저장**을 한 바퀴 돌려 봤다. 재료는 강사 예시로 받은 "팀 일정 관리" 기획 문서 8종(문제 정의부터 PRD까지)이었다. 동아리 총무가 일정을 올리고, 구성원은 공유 주소로 들어와 참석·불참을 남기는 앱이다.

| 문서 | 이 글에서 쓰는 내용 |
|------|---------------------|
| `docs/04-features.md` | 기능 F1~F5 (일정 추가, 목록, 참석 응답, 명단, 수정) |
| `docs/05-policy.md` | 정책 P1~P5 (총무만 추가, 시작 뒤 변경 불가, 제목 30자 등) |
| `docs/06-data.md` | 저장 항목 4개 (일정, 참석 응답, 구성원 명단, 공유 주소) |
| `docs/PRD.md` | 제작 순서: 저장 구조 → 화면 틀 → 목록 → 입력 → 상세 |

이날 커밋은 6개, 모두 오전에 몰려 있다. 처음 커밋을 빼면 `feat/shared-foundation` 브랜치에 쌓였다.

| 시각 | 커밋 | 내용 | 바뀐 파일 |
|------|------|------|-----------|
| 09:37 | [500ad5b](https://github.com/yang7493/testcoding/commit/500ad5b) | 기획 문서 + 에이전트 정의 + Next.js 뼈대 | 30 |
| 10:21 | [362e9a7](https://github.com/yang7493/testcoding/commit/362e9a7) | 공용 기반: 토큰, 부품 11개, localStorage 저장 도우미 | 20 |
| 10:36 | [3536025](https://github.com/yang7493/testcoding/commit/3536025) | 일정 목록 화면 | 1 |
| 10:44 | [77ecd80](https://github.com/yang7493/testcoding/commit/77ecd80) | 일정 입력 화면 | 1 |
| 11:05 | [6a0cb01](https://github.com/yang7493/testcoding/commit/6a0cb01) | 일정 상세 화면 + 입력 화면 연결 | 2 |
| 12:43 | [5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7) | 저장소를 localStorage → PostgreSQL로 교체 | 8 |

## 문제 상황 (Task)

PRD의 제작 순서 1번은 "저장 구조(06 저장 항목대로 서버 데이터베이스 스크립트)"였다. 그런데 10:21 공용 기반 커밋 메시지에는 이렇게 적었다.

> PRD 5절 1번의 "서버 데이터베이스 스크립트" 대신 이번에는 localStorage 로 간다.

그래서 화면 3개는 모두 `localStorage`를 읽고 쓰는 `src/lib/storage.ts`에 기대어 만들어졌다. 그 상태로는 저장이 브라우저 하나에 갇힌다. 총무가 만든 일정을 구성원이 **다른 폰에서 공유 주소로 열면 아무것도 보이지 않는다.** `06-data.md`에도 "이 표가 금요일에 서버 데이터베이스가 된다"고 적혀 있었고, 이날이 그 금요일이었다.

제약은 이랬다.

- 화면 3개는 이미 동작한다. 저장소를 바꾸면서 화면을 다시 만들고 싶지 않았다.
- 정책 P1~P5 검증(제목 30자, 지난 날짜 금지, 같은 이름 덮어쓰기 등)은 저장소와 상관없이 그대로여야 한다.
- 저장 항목과 칸은 `06-data.md` 표에 있는 것만 쓴다. 표에 없는 칸은 만들지 않는다.

## 해결 과정 (Action)

### 1. 처음부터 "검증"과 "저장"이 한 파일에 섞여 있었다

10:21에 만든 `storage.ts`(476줄)는 두 종류의 함수를 함께 갖고 있었다.

| 종류 | 예 | 저장소에 따라 바뀌나 |
|------|----|---------------------|
| 순수 계산·검증 | `validateScheduleInput`, `computeStatus`, `normalizeName`, `withFreshFlags` | 아니다 |
| 저장소 읽기·쓰기 | `readList`, `writeList`, `createSchedule`, `saveResponse`, `getRoster` | 그렇다 |

저장소 접근은 `readList` / `writeList` 두 함수로 모여 있었다.

```ts
function readList<T>(key: string): T[] {
  if (!isStorageAvailable()) return [];
  try {
    const raw = window.localStorage.getItem(key);
    if (!raw) return [];
    const parsed: unknown = JSON.parse(raw);
    return Array.isArray(parsed) ? (parsed as T[]) : [];
  } catch {
    // 저장된 값이 깨졌으면 없는 것으로 본다 (화면은 빈 상태를 보여 준다)
    return [];
  }
}
```

> 실제 코드 — `src/lib/storage.ts` ([362e9a7](https://github.com/yang7493/testcoding/commit/362e9a7))

모든 함수가 `Result<T>`라는 같은 모양으로 성공·실패를 돌려준다는 점도 이미 정해져 있었다.

```ts
export type Result<T> = { ok: true; value: T } | ({ ok: false } & StorageError);
```

> 실제 코드 — `src/lib/types.ts` ([362e9a7](https://github.com/yang7493/testcoding/commit/362e9a7))

화면은 `result.ok`만 보고 분기한다. 그러니 **같은 이름, 같은 `Result<T>` 모양**으로 저장 함수를 다시 만들면 화면은 바꿀 것이 거의 없다. 바꿀 것은 "동기 함수가 비동기가 된다" 하나였다.

### 2. 어디서 DB를 부를지 — 세 가지 후보

| 방법 | 화면 쪽 변경 | 새로 만들 것 | 판단 |
|------|-------------|-------------|------|
| API 라우트(`app/api/.../route.ts`) + `fetch` | 함수마다 `fetch` 호출로 바꿔야 함 | 엔드포인트 여러 개 + 요청/응답 직렬화 | 함수 수만큼 라우트가 생긴다 |
| 페이지를 서버 컴포넌트로 바꾸고 직접 조회 | 화면 3개를 사실상 다시 작성 | — | 이미 동작하는 화면을 다시 짠다 |
| **서버 액션(`'use server'`)** | `import` 경로와 `await`만 | `actions.ts`, `db.ts` | 함수 이름·모양 그대로 |

서버 액션은 `'use server'` 파일에서 내보낸 async 함수를 클라이언트 컴포넌트가 **보통 함수처럼 import해서 호출**할 수 있다([Next.js — use server](https://nextjs.org/docs/app/api-reference/directives/use-server)). 기존 `storage.ts`의 함수 이름을 그대로 `actions.ts`로 옮기면, 화면은 import 경로만 바꾸면 된다. 그래서 세 번째를 골랐다.

### 3. 파일을 셋으로 나눴다

```mermaid
flowchart LR
    subgraph Before["10:21 ~ 11:05"]
        P1["화면 3개<br/>(클라이언트 컴포넌트)"] --> S1["storage.ts<br/>검증 + localStorage"]
        S1 --> L["브라우저 localStorage"]
    end
    subgraph After["12:43 이후"]
        P2["화면 3개"] -->|"검증만"| S2["storage.ts<br/>순수 계산·검증"]
        P2 -->|"await 서버 액션"| A["actions.ts<br/>'use server'"]
        A --> S2
        A --> D["db.ts<br/>Pool · 표 준비 · 트랜잭션"]
        D --> PG[("PostgreSQL")]
    end
```

| 파일 | 줄 수 (5b18dc7) | 맡은 일 |
|------|----------------|---------|
| `src/lib/storage.ts` | 476 → 139 | P1~P5 검증, 상태값 계산, 이름 정규화. 브라우저에서도 그대로 쓴다 |
| `src/lib/actions.ts` | 새로 415 | 06 저장 항목 4개의 읽기·쓰기. 함수 이름은 기존 그대로 |
| `src/lib/db.ts` | 새로 107 | 연결 풀, 표 만들기, 트랜잭션 |

`storage.ts` 머리 주석도 역할에 맞게 바꿨다.

```ts
/**
 * 저장 도우미 — 검증 · 정책 계산 (P1~P5 · 상태값 · 이름 정규화).
 * ...
 * 실제 저장(읽기 · 쓰기)은 src/lib/actions.ts(서버 액션, PostgreSQL)가 한다.
 * 이 파일은 브라우저에서도 그대로 쓰는 순수 계산 · 검증 함수만 남긴다 —
 * DB 접근이 없어 'use server' 없이도 화면(클라이언트 컴포넌트)에서 바로 부를 수 있다.
 */
```

> 실제 코드 — `src/lib/storage.ts` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

여기서 하나 걸리는 규칙이 있었다. `'use server'` 파일은 **async 함수만 내보낼 수 있다**("can only export async functions", [Next.js — use server](https://nextjs.org/docs/app/api-reference/directives/use-server)). `fail()`, `done()`, `withFreshFlags()` 같은 동기 도우미는 `actions.ts`에 둘 수 없다. 그래서 이 도우미들은 `storage.ts`에 남기고 `export`만 붙여서, `actions.ts`가 가져다 쓰게 했다. 원래 `storage.ts` 안에서만 쓰던 `function fail`이 `export function fail`이 된 이유다.

### 4. `db.ts` — 표는 처음 한 번만, 실패하면 다시

`06-data.md`의 저장 항목 4개를 표 4개로 옮겼다. 칸 이름은 `types.ts`의 필드를 snake_case로 바꾼 것뿐이고 새 칸은 없다. 06 표에 일정 "아이디" 칸이 없어서, 이미 있던 "만든 시각"(`created_at`)을 그대로 기본 키로 썼다.

```ts
let schemaReady: Promise<void> | null = null;

/** 표가 있는지 확인 — DB 에 연결할 수 없으면 다음 호출에서 다시 시도한다 */
export function ensureSchema(): Promise<void> {
  if (!schemaReady) {
    schemaReady = createTables().catch((error) => {
      schemaReady = null; // 실패하면 다시 시도할 수 있게 캐시를 비운다
      throw error;
    });
  }
  return schemaReady;
}
```

> 실제 코드 — `src/lib/db.ts` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

`CREATE TABLE IF NOT EXISTS`를 쿼리마다 보내지 않으려고 Promise 하나를 모듈 변수에 들고 있는다. 동시에 여러 요청이 와도 같은 Promise를 기다리게 된다. 다만 실패한 Promise를 계속 들고 있으면 DB가 살아난 뒤에도 영원히 실패하므로, `catch`에서 `null`로 비워 다음 호출 때 다시 시도하게 했다.

연결 문자열은 코드에 적지 않고 `process.env.DATABASE_URL`로만 읽는다. `.env.local`은 커밋하지 않았다.

### 5. localStorage에서 여러 번 쓰던 것을 SQL 한 번으로

localStorage 시절 "같은 이름으로 다시 누르면 덮어쓴다"(P5)는 배열을 읽고, 찾아서, 바꾸고, 통째로 다시 쓰는 방식이었다.

```ts
const list = readResponsesRaw();
const index = list.findIndex(
  (item) => item.scheduleRef === params.scheduleRef && item.name === name,
);
const next = [...list];
if (index === -1) next.push(response);
else next[index] = response; // P5 — 같은 이름으로 다시 누르면 칸만 옮겨 간다
```

> 실제 코드 — `src/lib/storage.ts` 의 `saveResponse` ([362e9a7](https://github.com/yang7493/testcoding/commit/362e9a7))

DB에서는 `(schedule_ref, name)`을 기본 키로 잡고 `ON CONFLICT ... DO UPDATE`로 같은 규칙을 한 문장에 담았다.

```ts
await query(
  `INSERT INTO attendance_responses (name, schedule_ref, answer, responded_at)
   VALUES ($1, $2, $3, $4)
   ON CONFLICT (schedule_ref, name)
   DO UPDATE SET answer = EXCLUDED.answer, responded_at = EXCLUDED.responded_at`,
  [response.name, response.scheduleRef, response.answer, response.respondedAt],
);
```

> 실제 코드 — `src/lib/actions.ts` 의 `saveResponse` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

"한 사람은 한 일정에 답 하나"라는 정책이 이제 코드가 아니라 **표의 기본 키**로도 지켜진다. `EXCLUDED`는 넣으려다 충돌한 행을 가리킨다([PostgreSQL — INSERT](https://www.postgresql.org/docs/current/sql-insert.html)).

일정 삭제(SP2: 삭제하면 참석 기록도 사라진다)는 localStorage에서 `writeList`를 세 번 연달아 호출했다. 중간에 하나가 실패하면 일정은 지워졌는데 참석 기록은 남는 상태가 될 수 있었다. DB에서는 세 `DELETE`를 한 트랜잭션으로 묶었다.

```ts
const deleted = await withTransaction(async (run) => {
  const found = await run<{ created_at: string }>(
    'SELECT created_at FROM schedules WHERE created_at = $1',
    [ref],
  );
  if (found.length === 0) return false;
  await run('DELETE FROM schedules WHERE created_at = $1', [ref]);
  await run('DELETE FROM attendance_responses WHERE schedule_ref = $1', [ref]);
  await run('DELETE FROM share_addresses WHERE schedule_ref = $1', [ref]);
  return true;
});
```

> 실제 코드 — `src/lib/actions.ts` 의 `deleteSchedule` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

`withTransaction`은 풀에서 클라이언트 하나를 꺼내 `BEGIN` → 작업 → `COMMIT`, 실패하면 `ROLLBACK`, 마지막에 `release()`를 한다. node-postgres 문서도 트랜잭션은 `pool.query`가 아니라 **같은 클라이언트**로 보내야 한다고 적고 있다([node-postgres — Transactions](https://node-postgres.com/features/transactions)). `pool.query`는 부를 때마다 다른 연결을 쓸 수 있어서 `BEGIN`과 `COMMIT`이 다른 연결로 갈 수 있기 때문이다.

### 6. 브라우저에만 있던 값 — 공유 주소

공유 주소는 localStorage 시절 `window.location.origin`으로 만들었다. 서버 액션에는 `window`가 없다. 그래서 요청 헤더에서 호스트를 읽었다.

```ts
const requestHeaders = await headers();
const host = requestHeaders.get('host') ?? 'localhost:3000';
const proto = requestHeaders.get('x-forwarded-proto') ?? (host.startsWith('localhost') ? 'http' : 'https');
const url = `${proto}://${host}${SHARE_PATH_PREFIX}/${encodeURIComponent(ref)}`;
```

> 실제 코드 — `src/lib/actions.ts` 의 `ensureShareAddress` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

### 7. 화면 쪽 변경 — import와 await

화면은 계획대로 import 경로와 `await`만 바뀌었다. 다만 목록 화면은 렌더링 중에 `countAttending()`을 카드마다 바로 부르고 있었는데, 이제 이 함수가 Promise를 돌려주므로 렌더링 중에 부를 수 없다. 그래서 `useEffect`에서 미리 다 받아 상태에 넣었다.

```tsx
useEffect(() => {
  let cancelled = false;
  (async () => {
    const loaded = await listSchedules();
    const counts = await Promise.all(loaded.map((schedule) => countAttending(schedule.createdAt)));
    if (cancelled) return;
    setSchedules(loaded);
    setAttendanceCounts(Object.fromEntries(loaded.map((schedule, i) => [schedule.createdAt, counts[i]])));
    setIsHydrated(true);
  })();
  return () => {
    cancelled = true;
  };
}, []);
```

> 실제 코드 — `src/app/page.tsx` ([5b18dc7](https://github.com/yang7493/testcoding/commit/5b18dc7))

`cancelled` 플래그는 응답이 오기 전에 화면을 떠났을 때 이미 사라진 컴포넌트의 상태를 바꾸지 않기 위한 것이다. React 문서가 `useEffect` 안에서 데이터를 가져올 때 쓰는 정리(cleanup) 패턴과 같다([React — useEffect](https://react.dev/reference/react/useEffect)). 상세 화면의 명단(`getRoster`)도 같은 이유로 렌더링 중 호출에서 상태로 옮겼다.

```mermaid
sequenceDiagram
    participant U as 구성원 폰
    participant P as 일정 상세 화면
    participant A as actions.ts (서버)
    participant DB as PostgreSQL
    U->>P: 공유 주소 열기
    P->>A: getSchedule(ref)
    A->>DB: SELECT ... FROM schedules
    DB-->>A: 일정 행
    A-->>P: Schedule
    P->>A: getRoster(ref)
    A->>DB: 참석 응답 + 구성원 명단
    A-->>P: 참석 / 불참 / 미응답
    U->>P: 이름 입력 후 "참석"
    P->>A: saveResponse(...)
    A->>DB: INSERT ... ON CONFLICT DO UPDATE
    A-->>P: Result ok
```

## 결과 (Result)

| 항목 | 값 (git 기준) |
|------|---------------|
| 이날 커밋 | 6개 (09:37 ~ 12:43) |
| 화면 | 3개 (목록, 입력, 상세) |
| 저장소 교체 커밋(5b18dc7) | 8개 파일, +735 / −375 |
| 그중 화면 파일 변경 | `page.tsx` 20줄, `schedule/[id]/page.tsx` 37줄, `schedule/new/page.tsx` 12줄 |
| `storage.ts` | 476줄 → 139줄 (검증·계산만 남김) |
| 추가된 의존성 | `pg`, `@types/pg` |

저장소를 통째로 바꿨는데 화면 파일 변경은 세 파일을 합쳐 70줄 안쪽이었다. 처음부터 화면이 `Result<T>` 하나만 보고 분기하도록 만들어 둔 덕이다.

남은 것도 기록해 둔다.

- 마지막 커밋 메시지가 `m` 한 글자다. 이날 가장 큰 변경인데 메시지로는 아무것도 알 수 없다.
- 목록 화면은 공용 부품을 하나도 import하지 않고 색 값을 직접 적었다(`#faf7f3` 같은 16진수 21곳). 입력·상세 화면은 부품을 4~5개씩 가져다 쓴다. 토큰을 만들어 놓고 한 화면은 쓰지 않은 셈이다.
- 서버 액션으로 **읽기**까지 하고 있다. Next.js 문서는 서버 함수가 서버 쪽 변경(mutation)용으로 설계됐고, 클라이언트가 한 번에 하나씩 보내고 기다린다고 적고 있다([Next.js — Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)). 목록 화면의 `Promise.all(countAttending...)`은 일정 수만큼 서버 액션을 부르므로, 일정이 늘면 한 쿼리로 묶거나 서버 컴포넌트에서 읽는 쪽으로 바꿔야 한다.

## 더 학습하면 좋은 개념

- **서버 컴포넌트에서 데이터 읽기** — 읽기는 서버 컴포넌트에서, 쓰기는 서버 액션으로 나누는 것이 Next.js App Router의 기본 구도다. 위의 "남은 것" 세 번째를 풀 방법이다.
- **커넥션 풀(Connection Pool)** — 서버리스 환경에서는 함수 인스턴스마다 풀이 생겨 연결 수가 금방 찬다. `pg.Pool`을 모듈 변수 하나로 둔 이유와 한계를 함께 이해할 수 있다.
- **UPSERT와 유니크 제약** — `ON CONFLICT`는 충돌을 판단할 유니크 제약이나 기본 키가 있어야 동작한다. 정책을 코드가 아니라 스키마로 지키는 방법이다.
- **트랜잭션 격리 수준** — 이번에는 "모두 되거나 모두 안 되거나"만 썼다. 동시에 두 사람이 같은 일정을 지우거나 고칠 때 무엇이 보이는지는 격리 수준이 정한다.
- **Hydration** — 화면들이 `isHydrated` 상태로 첫 렌더를 비워 둔 이유다. 서버가 그린 HTML과 클라이언트 첫 렌더가 같아야 하는 규칙에서 나온다.

## 참고 자료

- [Next.js — use server 지시어](https://nextjs.org/docs/app/api-reference/directives/use-server)
- [Next.js — Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Next.js — Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [node-postgres — Pooling](https://node-postgres.com/features/pooling)
- [node-postgres — Transactions](https://node-postgres.com/features/transactions)
- [PostgreSQL — INSERT (ON CONFLICT)](https://www.postgresql.org/docs/current/sql-insert.html)
- [MDN — Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [React — useEffect](https://react.dev/reference/react/useEffect)
- [React — hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot)
