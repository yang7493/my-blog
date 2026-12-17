---
layout: post
title: "돌아올개 개발 일지 12/8: 없는 주소와 화면 오류에서 영어 기본 화면 · 흰 화면 대신 안내 보이기"
date: 2026-12-08 18:00:00 +0900
categories: [개발 일지]
tags: [nextjs, app-router, error-handling, frontend]
mermaid: true
---

## 들어가며 (Situation)

동물병원 재방문 관리 CRM **돌아올개** 작업 기록이다. 이날 내 커밋은 PR 하나(#708, 이슈 #693)였다. 작업 브랜치 커밋 1개와 main에 들어간 squash 커밋 1개로, 바뀐 파일은 5개 · 123줄 추가 · 9줄 삭제다.

프론트엔드는 Next.js 15(App Router, `next` 15.5.29)다. 화면 대부분은 이미 만들어져 있었지만, **잘못된 상황에서 보이는 화면**은 비어 있었다.

## 문제 상황 (Task)

| 상황 | 그때까지 보이던 것 | 문제 |
|------|------|------|
| 없는 주소로 들어옴 | Next.js 기본 404 화면 (영어) | 한국어 화면 사이에 영어 화면이 끼고, 돌아갈 버튼이 없다 |
| 화면을 그리다 예외 | 오류 화면이 따로 없음 | 커밋 주석 표현으로 "흰 화면" |
| 권한 없는 화면 | `ForbiddenNotice` 카드 + 역할의 첫 화면 버튼 | 이미 있음 |

제약은 두 가지였다. 문구는 정책 문서(4-2장)에 있는 것을 써야 하고, 모양은 이미 있는 권한 없음 카드와 맞춰야 했다. 다만 "없는 주소" 문구는 정책 4장에 아직 없어서, 정책 담당이 정할 때까지 쓰는 제안 문구로 두고 이슈(#706)를 따로 열었다.

## 해결 과정 (Action)

### 파일 규칙으로 두 경우를 나눴다

App Router는 특별한 파일 이름으로 이런 화면을 정한다. `not-found.tsx`는 일치하는 경로가 없거나 `notFound()`가 불렸을 때, `error.tsx`는 그 아래 구간에서 렌더 중 예외가 났을 때 보인다([Next.js - not-found](https://nextjs.org/docs/app/api-reference/file-conventions/not-found), [Next.js - error](https://nextjs.org/docs/app/api-reference/file-conventions/error)). 둘 다 `app/` 바로 아래에 두었다.

```mermaid
flowchart TD
    R["요청"] --> M{"일치하는 경로?"}
    M -->|"없음"| NF["app/not-found.tsx: NotFoundNotice"]
    M -->|"있음"| A{"권한?"}
    A -->|"없음"| FB["ForbiddenNotice (기존)"]
    A -->|"있음"| P["화면 렌더"]
    P -->|"예외"| ER["app/error.tsx: 조회 실패 문구 + 다시 시도"]
    NF --> H["역할의 첫 화면 버튼"]
    FB --> H
```

### 없는 주소: 권한 없음 카드를 공용으로 바꿨다

권한 없음 카드와 없는 주소 카드는 문구와 아이콘만 다르다. 직원 정보를 읽어 역할의 첫 화면(관리자 · 데스크는 대시보드, 미용사는 미용)으로 보내는 버튼은 같다. 그래서 새 컴포넌트를 만들지 않고 기존 `ForbiddenNotice` 본문을 `HomeNotice`로 바꾸고, 문구와 아이콘만 받게 했다.

실제 코드 — `frontend/src/features/auth/ForbiddenNotice.tsx` ([c09be37](https://github.com/DaDaYikSun/CRM/commit/c09be371d82131941f62ff43cbec7d046efd7a48))

```tsx
// 없는 주소(#693)도 같은 카드 · 같은 버튼을 쓰고 문구 · 아이콘만 다르다.
async function HomeNotice({ message, icon }: { message: string; icon: ReactNode }) {
  const staff = await getStaff();
  const groomer = staff?.role === "GROOMER";
  return (
    <div className={styles.wrap}>
      <div className={styles.card}>
        <span className={styles.icon}>{icon}</span>
        <div role="alert">
          <h1 className={styles.title}>{message}</h1>
        </div>
        {staff && (
          <Link href={HOME_PATH[staff.role]} className={buttonClassName("primary")}>
            ...
```

`ForbiddenNotice`와 `NotFoundNotice`는 이제 각자 문구와 아이콘(자물쇠 · 돋보기 SVG)을 넘기기만 한다. `app/not-found.tsx`는 `NotFoundNotice`를 돌려주는 6줄짜리 파일이다. 직원 정보가 없으면 버튼 없이 안내만 보인다.

### 화면 오류: 다시 시도는 refresh 뒤 reset

`error.tsx`는 클라이언트 컴포넌트여야 하고, `reset` 함수를 받는다. 문구는 이미 다른 화면에서 쓰던 정책 4-2의 '조회 실패' 문구(`LOAD_FAILED_MESSAGE`)를 그대로 썼다.

실제 코드 — `frontend/src/app/error.tsx` (c09be37)

```tsx
"use client";

// 화면을 그리다 예외가 나면 흰 화면 대신 정책 4-2 '조회 실패' 문구와 [다시 시도] (#693, POL-ERR-001).
// 서버 컴포넌트에서 난 오류도 다시 받도록 refresh 뒤 reset 한다
export default function ErrorPage({ reset }: { error: Error & { digest?: string }; reset: () => void }) {
  const router = useRouter();
  return (
    <div className={styles.wrap}>
      <div className={styles.card}>
        <div role="alert">
          <h1 className={styles.title}>{LOAD_FAILED_MESSAGE}</h1>
        </div>
        <Button
          onClick={() =>
            startTransition(() => {
              router.refresh();
              reset();
            })
          }
        >
          다시 시도
        </Button>
      </div>
    </div>
  );
}
```

`reset()`만 부르면 클라이언트에서 그 구간을 다시 그리려고 할 뿐이다. 오류가 서버 컴포넌트에서 났다면 서버에서 새로 받아 와야 하므로 `router.refresh()`를 함께 부르고, 두 갱신을 `startTransition`으로 묶었다. 주석에 이 이유를 남겼다.

### 테스트

vitest + Testing Library로 세 경우를 고정했다. `NotFoundNotice`는 `async` 서버 컴포넌트라 바로 `render`할 수 없어서, 함수를 한 번 `await`해 나온 요소를 그리는 작은 도우미(`renderServer`)를 썼다.

| 테스트 | 확인 |
|------|------|
| 미용사로 없는 주소 | h1 "없는 화면입니다. 주소를 확인해 주세요.", "미용으로 가기" 링크가 `/grooming` |
| 직원 정보 없음 | h1만 있고 링크 없음 |
| 화면 오류 | h1이 조회 실패 문구, [다시 시도]를 누르면 `refresh` · `reset` 둘 다 불림 |

## 결과 (Result)

| 항목 | 전 | 후 |
|------|------|------|
| 없는 주소 | Next 기본 404 (영어, 돌아갈 버튼 없음) | 권한 없음과 같은 카드, 역할의 첫 화면 버튼 |
| 화면 렌더 예외 | 오류 화면 없음 | 정책 '조회 실패' 문구 + [다시 시도] |
| 안내 카드 컴포넌트 | 권한 없음 전용 | `HomeNotice` 하나를 권한 없음 · 없는 주소가 공유 |
| 테스트 | — | 3개 추가 |

### 배운 점

- 이미 있는 카드를 공용으로 바꾸니, 없는 주소 화면은 문구 · 아이콘 정의와 6줄짜리 파일로 끝났다.
- 정책 문서에 없는 문구는 코드에서 정하지 않고, 제안 문구임을 상수 주석에 적고 이슈로 넘겼다.

## 더 학습하면 좋은 개념

- **React Error Boundary** — `error.tsx`는 결국 React 오류 경계를 파일 규칙으로 감싼 것이다. 이벤트 핸들러나 비동기 코드의 오류는 잡지 않는다는 한계도 여기서 나온다.
- **`global-error.tsx`** — `app/error.tsx`는 같은 구간의 루트 레이아웃에서 난 오류는 잡지 못한다. 그 경우를 위한 파일이 따로 있다.
- **`startTransition`** — 갱신을 급하지 않은 것으로 표시해 묶는 방법이다. 왜 refresh와 reset을 함께 묶었는지 이해하는 데 필요하다.
- **서버 컴포넌트 테스트** — async 서버 컴포넌트는 지금 테스트 도구에서 바로 그릴 수 없어 우회가 필요했다. 공식 문서가 권하는 방법(E2E 등)과 비교해 보면 좋다.

## 참고 자료

- [Next.js 공식 문서 - error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- [Next.js 공식 문서 - not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [Next.js 공식 문서 - Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)
- [React 공식 문서 - Error Boundary](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [React 공식 문서 - startTransition](https://react.dev/reference/react/startTransition)
- [없는 주소 · 화면 오류 안내 PR #708 (c09be37)](https://github.com/DaDaYikSun/CRM/commit/c09be371d82131941f62ff43cbec7d046efd7a48)
