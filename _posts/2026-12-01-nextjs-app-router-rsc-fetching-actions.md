---
layout: post
title: "useEffect 없이 서버에서 데이터를 받아 화면을 만들려면: Next.js App Router, 서버 컴포넌트, 렌더링 전략, Server Actions"
date: 2026-12-01 09:00:00 +0900
categories: [Next.js]
tags: [nextjs, app-router, server-components, server-actions, isr]
mermaid: true
---

## 들어가며 (Situation)

11/26에 React 파트를 `useEffect` + `fetch` + 포켓몬 도감으로 마무리했다. ([렌더링 다음에 무엇이 실행되는가: useEffect, 정리 함수, fetch, 그리고 포켓몬 도감의 경쟁 상태]({{ site.baseurl }}{% post_url 2026-11-26-react-useeffect-fetch-pokemon %})) 11/30에는 TypeScript 기초(type alias, 유니온/인터섹션, 제네릭)를 배웠다. ([실행해 봐야 아는 오류를 실행 전에 잡기: TypeScript 타입 주석, 타입 별칭, 유니언·인터섹션, 제네릭]({{ site.baseurl }}{% post_url 2026-11-30-typescript-type-alias-union-generic %})) 오늘(12/01)은 그 둘을 합쳐 **TypeScript + Next.js**로 넘어갔다.

수업 프로젝트는 `02_next/next-app-skeleton`이다. 메뉴(`Navbar`)와 더미 데이터(`lib/*.ts`)는 미리 만들어져 있고, 챕터 폴더의 TODO를 같이 채우는 방식이다. `package.json` 기준 버전은 **Next.js `^16.4.6`, React `^19.3.1`, TypeScript `^7.0.2`** 다. 그 옆의 `02_next/test-app/my-app`은 `create-next-app`으로 만든 기본 프로젝트이고, 처음 설치했을 때 어떤 파일이 생기는지 보는 용도였다.

| 챕터 | 폴더 (`app/` 아래) | 주소 | 주제 |
|------|------|------|------|
| 00 | `page.tsx`, `layout.tsx`, `not-found.tsx` | `/` | React vs Next.js, CSR vs SSR, 루트 레이아웃, 404 |
| 01 | `(01_routing)/routing` | `/routing/...` | 파일 기반 라우팅, 중첩 레이아웃, 동적 라우트 `[id]`, `searchParams`, `next/form` |
| 02 | `(02_rsc)/rsc` | `/rsc/...` | 서버 컴포넌트, `'use client'`, 서버/클라이언트 조합 규칙 |
| 03 | `(03_fetching)/fetching` | `/fetching/...` | 서버에서 `fetch`, `loading.tsx`, `error.tsx`, CSR 비교, SSR/SSG/ISR, 스트리밍, 포켓몬 도감 |
| 04 | `(04_actions)/actions` | `/actions/...` | Server Actions, `revalidatePath`, `useFormStatus`, `useActionState` |

> 수업 저장소(`[12/01 Next.js]` 커밋) 기준으로 01 챕터의 게시글 목록·상세·검색 TODO만 채워져 있고, 나머지(02~04 챕터)는 TODO가 비어 있다. 아래에서 **수업 코드**라고 쓴 것은 저장소 파일 그대로(일부 생략)이고, 빈 TODO를 채운 코드는 **예시 코드**로 따로 표시했다. 예시 코드는 수업 주석의 설명을 따라 작성했지만 직접 실행해 보지는 않았다.

## 문제 상황 (Task)

이 글의 핵심 질문은 하나다.

> **"React(Vite)에서 `useState` + `useEffect` + `fetch`로 하던 일을, 서버에서 처리하면 무엇이 달라지는가?"**

11/26의 방식에는 이런 한계가 있었다.

1. 브라우저는 **빈 HTML**(`<div id="root"></div>`)과 JS를 받는다. JS가 실행되고, 마운트되고, effect가 돌고 나서야 `fetch`가 출발한다. 그때까지 화면은 `불러오는 중...`이다.
2. 데이터를 받을 때마다 **state, 의존성 배열, 로딩 처리, 경쟁 상태(`ignore`)** 를 직접 챙겨야 했다.
3. API 주소나 키가 **브라우저 코드에 그대로** 들어간다.
4. 데이터를 **바꾸려면**(추가, 삭제) 백엔드에 POST/DELETE API를 따로 만들고, `onSubmit`에서 `e.preventDefault()` → `fetch` → state 수정까지 해야 한다.

수업의 `app/page.tsx` 주석은 Next.js를 이렇게 소개한다.

> React는 화면(UI)을 컴포넌트로 만드는 "라이브러리"이고, Next.js는 React로 웹 서비스를 만들 때 필요한 기능을 모두 갖춘 "프레임워크"이다.

그리고 그 기능을 네 가지로 나눴고, 그게 그대로 오늘의 챕터 01~04다.

### 쉽게 비유하면

식당으로 다시 비유하면 이렇다.

- **React(CSR)**: 손님 테이블에 **빈 접시와 레시피**를 갖다준다. 손님이 직접 재료를 주문하고(브라우저 `fetch`) 요리한다.
- **Next.js(서버 컴포넌트)**: 주방(서버)에서 **완성된 요리**를 내보낸다. 손님은 바로 먹는다. 레시피(서버 코드)는 주방 밖으로 나가지 않는다.
- **클라이언트 컴포넌트**: 요리는 주방에서 내오지만, **소금통·후추통**(버튼, 입력창)처럼 손님이 직접 만져야 하는 것은 테이블에 같이 놓는다.
- **Server Actions**: 손님이 **주문서(form)** 를 작성해 벨을 누르면, 주방이 받아서 처리하고 새 접시로 바꿔 준다. 손님이 주방 내선 번호(API 주소)를 알 필요가 없다.

## 해결 과정 (Action)

### 0. React(Vite)와 비교해서 큰 그림 보기

수업 `app/layout.tsx` 주석이 React 프로젝트의 파일과 Next.js를 1:1로 대응시켜 줬다.

| React(Vite) | Next.js App Router |
|-------------|-------------------|
| `index.html` | `app/layout.tsx`의 `<html>`, `<body>` (index.html 파일이 없다) |
| `main.jsx` (`createRoot`) | Next.js가 알아서 처리 |
| `App.jsx` (`BrowserRouter`, `Routes`, `Route`) | **폴더 구조가 곧 라우팅** |
| `Layout.jsx`의 `<Outlet/>` | `layout.tsx`의 `{children}` |
| `<Route path="*" element={<Error404/>}/>` | `app/not-found.tsx` |
| `useParams()` | `const { id } = await params` |
| `useEffect` + `fetch` + `useState` | `async` 서버 컴포넌트에서 `await fetch` |

렌더링 방식도 다르다. `app/page.tsx`의 TODO 1은 브라우저에서 **페이지 소스 보기(Ctrl + U)** 를 열어 보는 것이다.

```tsx
// 수업 코드: app/page.tsx
export default function Home() {
    // 이 코드는 브라우저가 아닌 "서버"에서 실행된다. (02 챕터에서 자세히)
    const renderedAt = new Date().toLocaleTimeString('ko-KR');

    return (
        <>
            <h1>Next.js 챕터</h1>
            {/* ... */}
            <p className="box">이 문장은 서버에서 {renderedAt} 에 HTML 로 만들어졌습니다.</p>
        </>
    );
}
```

React(Vite) 앱의 소스에는 `<div id="root"></div>`만 있었지만, 여기서는 이 문장이 **이미 HTML 안에** 들어 있다. 서버가 컴포넌트를 실행해서 내용이 채워진 HTML을 보내기 때문이다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 서버
    Note over B,S: React(Vite) = CSR
    B->>S: GET /
    S-->>B: 빈 HTML (div id=root) + JS
    B->>B: JS 실행 → 렌더링 → useEffect
    B->>S: fetch(API)
    S-->>B: JSON
    B->>B: setState → 다시 렌더링 → 화면 완성
    Note over B,S: Next.js 서버 컴포넌트 = SSR
    B->>S: GET /
    S->>S: 컴포넌트 실행 (await fetch 포함)
    S-->>B: 내용이 채워진 HTML + RSC Payload + JS
    B->>B: HTML 바로 표시 → 클라이언트 컴포넌트만 하이드레이션
```

`test-app/my-app`(create-next-app 기본 프로젝트)도 구조는 같다. `app/layout.tsx`, `app/page.tsx`, `next.config.ts`가 있고, 루트 레이아웃의 `children` 타입을 `LayoutProps<"/">`라는 헬퍼 타입으로 쓴다는 점 정도가 수업 스켈레톤과 달랐다. 이 프로젝트에는 `AGENTS.md`도 같이 생성돼 있었는데, AI 에이전트에게 "학습 데이터 속 Next.js와 다를 수 있으니 `node_modules/next/dist/docs/`의 문서를 먼저 읽으라"고 안내하는 내용이었다. 버전마다 바뀌는 게 많다는 뜻이라, 이 글도 공식 문서로 하나씩 확인했다.

### 1. 라우팅 — 폴더가 곧 URL (`(01_routing)`)

#### 파일 기반 라우팅 규칙

React에서는 `App.jsx`에 `<Route path="..." element={...}/>`를 직접 등록했다. Next.js App Router에는 **라우터 설정 코드가 없다.** `app` 폴더 안의 폴더 구조가 URL이 된다.

```mermaid
flowchart TD
    A["app/"] --> L["layout.tsx (루트 레이아웃: Navbar + main)"]
    A --> P0["page.tsx → /"]
    A --> NF["not-found.tsx → 404"]
    A --> C["_components/ (프라이빗 폴더, URL 없음)"]
    A --> G["(01_routing)/ (라우트 그룹, URL에 안 들어감)"]
    G --> R["routing/"]
    R --> RL["layout.tsx (챕터 제목 + 탭)"]
    R --> RP["page.tsx → /routing"]
    R --> AB["about/page.tsx → /routing/about"]
    R --> PO["posts/page.tsx → /routing/posts"]
    PO --> ID["[id]/page.tsx → /routing/posts/1, /2 ..."]
    R --> SE["search/page.tsx → /routing/search?keyword=..."]
```

수업 주석(`routing/page.tsx`)에 정리된 규칙이다.

1. 폴더 = URL 경로, 폴더 안의 `page.tsx` = 그 주소에서 보여 줄 화면
2. `page.tsx`가 없는 폴더는 URL로 접근할 수 없다. (컴포넌트를 같이 두어도 안전하다)
3. `page.tsx`는 컴포넌트를 `export default` 해야 한다.

| 특수 폴더 | 의미 | 예 |
|-----------|------|-----|
| `_폴더` | 프라이빗 폴더. 라우팅에서 제외 | `app/_components` |
| `(폴더)` | 라우트 그룹. URL에 포함되지 않고 정리용 | `app/(01_routing)/routing` → `/routing` |
| `[폴더]` | 동적 라우트. 주소의 값을 변수로 받음 | `app/posts/[id]` |

| 특수 파일 | 역할 | 챕터 |
|-----------|------|------|
| `page.tsx` | 해당 주소의 화면 | 01 |
| `layout.tsx` | 하위 페이지를 감싸는 공통 레이아웃 | 01 |
| `not-found.tsx` | 404 화면 | 01 |
| `loading.tsx` | 페이지를 준비하는 동안 보여 줄 로딩 화면 | 03 |
| `error.tsx` | 에러가 발생했을 때 보여 줄 화면 | 03 |

수업 프로젝트는 챕터 순서대로 폴더를 정렬하려고 `(01_routing)` 같은 라우트 그룹을 썼다. ([Next.js 공식 문서 - Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups), [Project Structure](https://nextjs.org/docs/app/getting-started/project-structure))

#### 중첩 레이아웃

`routing/layout.tsx`는 `/routing`과 **모든 하위 폴더**의 페이지에 적용된다. 레이아웃은 바깥에서 안쪽으로 겹겹이 감싼다.

```text
app/layout.tsx                          ->  Navbar + <main>{children}</main>
  app/(01_routing)/routing/layout.tsx   ->  챕터 제목 + 탭 메뉴 + {children}
    app/(01_routing)/routing/page.tsx   ->  실제 페이지 내용
```

React의 중첩 `Route` + `<Outlet/>`을 **파일 위치만으로** 처리하는 셈이다. 탭을 이동해도 레이아웃은 그대로 있고 `{children}`만 바뀐다. 레이아웃 TODO 4(탭 메뉴)는 비어 있어서 예시로 채웠다.

```tsx
// 예시 코드: routing/layout.tsx TODO 4
<nav className="tabs">
    <Link href="/routing">개요</Link>
    <Link href="/routing/about">About</Link>
    <Link href="/routing/posts">게시글</Link>
    <Link href="/routing/search">검색</Link>
</nav>
```

`Link`(`next/link`)는 react-router-dom의 `<Link to>`와 같은 역할이다. `to` 대신 `href`를 쓴다. `<a href>`는 페이지 전체를 새로 불러오지만 `Link`는 새로고침 없이 필요한 부분만 바꾼다. 수업의 TODO 2는 `<a>`와 `Link`로 각각 이동하면서 개발자 도구 Network 탭에서 차이를 보는 것이었다.

`NavLink`의 `isActive` 같은 기능은 없어서, 미리 제공된 `Navbar.tsx`는 `usePathname()`으로 현재 주소를 직접 비교한다. 이 훅 때문에 `Navbar.tsx` 맨 위에는 `'use client'`가 붙어 있다(2번에서 설명).

#### 동적 라우트 `[id]` — `params`는 Promise다

이 부분은 수업 중에 채운 코드다.

```tsx
// 수업 코드: app/(01_routing)/routing/posts/[id]/page.tsx (주석 일부 생략)
import Link from 'next/link';
import { notFound } from 'next/navigation';
import { getPost } from '@/lib/posts';

type Props = {
    params : Promise< {id : string} >
}

export default async function PostDetailPage({params} : Props) {

    // 구조분해 할당으로 params 내부에 id 값을 변수이자 값으로 사용
    const {id} = await params;

    // url 로 타고 오는 값은 사용자가 조작이 가능하다. ex) posts/dkajhsdkljaskdljas
    // 따라서 우리가 가지고 있지 않는 데이터를 요청 시에 404 페이지를 라우팅하는 설정이 중요!

    // 현재 id 는 url 에서 꺼낸 값이기 때문에 string
    // 따라서 정수 자료형으로 변환
    const post = getPost(Number(id));
    // 일치하는 게시글이 없으면 notfound 페이지 실행
    if(!post) notFound();

    return (
        <>
            <h2>{post.title}</h2>
            <p>작성자 : {post.author}</p>
            <p className="box">{post.content}</p>
            <Link href="/routing/posts">목록으로</Link>
        </>
    );
}
```

| | react-router-dom | Next.js |
|---|---|---|
| 주소 정의 | `<Route path="posts/:id"/>` | `posts/[id]` 폴더 |
| 값 꺼내기 | `const { id } = useParams();` | `const { id } = await params;` |
| 값의 타입 | 문자열 | 문자열 (숫자로 쓰려면 `Number()`) |

주의할 점이 두 가지다.

1. **`params`는 Promise다.** 그래서 컴포넌트를 `async`로 만들고 `await`로 꺼낸다. 공식 문서에 따르면 14 버전까지는 동기 값이었고, 15부터 Promise로 바뀌었다. ([Next.js 공식 문서 - Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes), [Next.js 15 릴리스 노트](https://nextjs.org/blog/next-15))
2. **URL 값은 사용자가 마음대로 바꿀 수 있다.** `/routing/posts/100`처럼 없는 번호가 오면 `notFound()`로 404 화면(`app/not-found.tsx`)을 보여 준다.

11/30에 배운 TypeScript가 여기서 바로 쓰였다. `getPost`의 반환 타입은 `Post | undefined`(유니온)라서 그대로는 `post.title`에 빨간 줄이 생긴다. 그런데 `if (!post) notFound();` 다음 줄부터는 `post`가 `Post`로 **좁혀진다.** 수업 주석의 설명대로 `notFound()`의 반환 타입이 `never`(절대 돌아오지 않음)이기 때문이다.

또 하나, TODO 2에서 `console.log(id)`를 찍으면 브라우저 콘솔이 아니라 **`npm run dev`를 실행한 터미널**에 찍힌다. 이 페이지가 서버에서 실행된다는 첫 신호다.

#### `searchParams`와 `next/form` — URL이 곧 state

```tsx
// 수업 코드: app/(01_routing)/routing/search/page.tsx (주석 일부 생략)
import Form from 'next/form';
import Link from 'next/link';
import { posts } from '@/lib/posts';

type Props = {
    // ?keyword= 가 없을 수도 있으므로 선택적 속성
    searchParams: Promise<{ keyword?: string }>;
};

export default async function SearchPage({ searchParams }: Props) {
    const {keyword = ''} = await searchParams;

    // includes(전달인자.) 해당 값이 전달인자를 포함하는 지를 확인한다.
    const result = posts.filter(post => post.title.includes(keyword));

    return (
        <>
            <h2>게시글 검색</h2>
            <Form action="/routing/search">
                {/*
                    input 태그의 name 속성은 입력한 값의 key 값을 지정한다.
                    /routing/search?keyword=사용자입력값
                */}
                <input name="keyword" defaultValue={keyword} placeholder="제목 검색" />
                <button type="submit">검색</button>
            </Form>
            <p>검색어 : <b>{keyword || '(전체)'}</b> / 결과 {result.length}건</p>
            {/* result.map(...) 생략 */}
        </>
    );
}
```

React에서 검색창을 만들면 `useState`로 입력값을 관리했다. 여기서는 **검색어를 state로 관리하지 않는다.** `<Form action="/routing/search">`를 제출하면 `input`의 `name`과 값이 `?keyword=입력값`으로 붙어서 이동하고, 페이지는 그 값을 `searchParams`로 읽는다. URL 자체가 상태라서, 검색 결과 주소를 복사해 보내면 다른 사람도 같은 결과를 본다.

`next/form`의 `Form`은 `action`이 문자열이면 GET 방식 HTML form처럼 동작하되, **새로고침 대신 클라이언트 측 이동**을 하고 화면에 보이면 이동할 경로를 미리 불러온다(prefetch). ([Next.js 공식 문서 - Form Component](https://nextjs.org/docs/app/api-reference/components/form))

### 2. 서버 컴포넌트와 클라이언트 컴포넌트 (`(02_rsc)`)

#### 아무것도 안 쓰면 서버 컴포넌트

App Router의 컴포넌트는 **기본이 서버 컴포넌트**다. 수업 `rsc/page.tsx` 주석의 정리다.

1. **서버에서만 실행된다.** 실행 결과만 브라우저로 가고, 컴포넌트 JS 코드는 전송되지 않는다. `console.log`는 터미널에 찍힌다.
2. **`async` 컴포넌트로 만들 수 있다.** `await`로 DB/API/파일을 바로 읽는다.
3. **서버 자원을 직접 쓴다.** 파일 시스템(`fs`), DB, 비밀 환경 변수.

대신 `useState`, `useEffect` 같은 훅, `onClick` 같은 이벤트 핸들러, `window`/`localStorage` 같은 브라우저 API는 쓸 수 없다. 수업 주석에는 서버 컴포넌트에서 `useState`를 쓰면 `useState only works in Client Components` 에러가 난다고 적혀 있다(TODO 2).

TODO 3, 4는 비어 있어서 예시로 채웠다. 서버 파일(`package.json`)과 `.env`의 비밀 값을 서버에서 읽는 것이다.

```tsx
// 예시 코드: rsc/page.tsx TODO 3, 4
import { readFile } from 'node:fs/promises';

export default async function ServerComponentPage() {
    // TODO 3: 서버의 파일을 직접 읽는다 (브라우저에서는 불가능)
    const pkg: PackageJson = JSON.parse(await readFile('package.json', 'utf-8'));

    // TODO 4: 비밀 값은 터미널에서만 확인하고, JSX에는 절대 쓰지 않는다
    console.log('SECRET_API_KEY 있음? :', Boolean(process.env.SECRET_API_KEY));

    return (
        <div className="server">
            <p>프로젝트 이름 : {pkg.name}</p>
            <p>next 버전 : {pkg.dependencies.next}</p>
        </div>
    );
}
```

`PackageJson` 타입은 수업 코드에 `dependencies: Record<string, string>`으로 선언돼 있다. 11/30 TypeScript 수업의 유틸리티 타입 `Record<키, 값>`이 쓰인 곳이다.

비밀 값을 **JSX에 쓰면 안 되는 이유**도 주석에 있다. 서버 컴포넌트라도 JSX에 출력하면 그 값이 HTML에 담겨 브라우저로 간다. 코드가 서버에 있다고 해서 **출력 결과까지 숨겨지는 것은 아니다.**

#### `'use client'` — 상호작용이 필요한 부분만

```tsx
// 수업 코드: app/(02_rsc)/rsc/client/Counter.tsx (TODO 미작성 상태, 주석 일부 생략)
'use client';

import { useState } from 'react';

type Props = {
    title: string;
    initialCount?: number;
};

export default function Counter({ title, initialCount = 0 }: Props) {
    // TODO 2: useState<number> 로 count 를 만들고 버튼으로 증가 / 감소시키자.
    const count = initialCount;

    // TODO 1: 새로고침 후 브라우저 콘솔과 터미널을 모두 확인하자. 버튼을 누를 때는 브라우저 콘솔에만 출력된다.
    console.log('[클라이언트 컴포넌트] Counter 렌더링! count :', count);
    // ...
}
```

`'use client'`를 **파일 맨 위(import보다 먼저)** 에 쓰면 클라이언트 컴포넌트가 된다. React 수업 때처럼 `useState`, `onClick`을 그대로 쓸 수 있다.

헷갈리기 쉬운 부분이 있다. **클라이언트 컴포넌트도 첫 접속 때는 서버에서 한 번 HTML로 만들어진다.** 그다음 브라우저에서 JS가 연결되어(하이드레이션) 버튼이 동작한다. 그래서 TODO 1의 로그는 새로고침 때 **터미널에 한 번, 브라우저 콘솔에도** 찍히고, 버튼을 누를 때는 브라우저 콘솔에만 찍힌다.

공식 문서도 같은 순서로 설명한다. 서버에서 서버 컴포넌트는 **RSC Payload**라는 데이터로 렌더링되고, 클라이언트 컴포넌트와 RSC Payload로 HTML을 미리 만든다. 브라우저는 그 HTML을 먼저 보여 주고, JS로 클라이언트 컴포넌트를 하이드레이션한다. ([Next.js 공식 문서 - Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components))

```tsx
// 예시 코드: Counter.tsx TODO 2, 3 / client/page.tsx TODO 4
const [count, setCount] = useState<number>(initialCount);
// ...
<button onClick={() => setCount(count - 1)}>- 1</button>
<button onClick={() => setCount(count + 1)}>+ 1</button>
<p>NEXT_PUBLIC_APP_NAME : {process.env.NEXT_PUBLIC_APP_NAME}</p>

// client/page.tsx (서버 컴포넌트) 안에서
<Counter title="첫 번째 카운터" />
<Counter title="두 번째 카운터" initialCount={10} />
```

같은 `Counter`를 두 번 놓으면 **각자 state를 갖는다.** 11/25에 배운 그대로다.

환경 변수는 `NEXT_PUBLIC_`으로 시작하는 것만 브라우저로 가는 JS에 들어간다. 공식 문서에 따르면 이 값은 **`next build` 때 JS 번들에 값 자체가 박힌다(inline).** 접두사가 없는 변수는 Node.js 환경(서버)에서만 읽힌다. ([Next.js 공식 문서 - Environment Variables](https://nextjs.org/docs/app/guides/environment-variables))

| 필요한 기능 | 서버 컴포넌트 | 클라이언트 컴포넌트 |
|-------------|:------------:|:-------------------:|
| 데이터 가져오기 (DB, API) | O | △ (`useEffect`) |
| 비밀 값 사용 (API 키, 토큰) | O | X |
| `useState`, `useEffect` 등 훅 | X | O |
| `onClick`, `onChange` 등 이벤트 | X | O |
| 브라우저 API (`window`, `localStorage`) | X | O |
| `console.log`가 찍히는 곳 | 터미널 | 첫 로드: 터미널 + 브라우저 / 이후: 브라우저 |

(표는 `rsc/client/page.tsx` 수업 주석의 표에 로그 위치 행만 덧붙인 것이다.) 결론은 **"기본은 서버 컴포넌트, 상호작용이 필요한 부분만 클라이언트 컴포넌트로 분리"** 다.

#### 조합 규칙 3가지 (`rsc/composition`)

```mermaid
flowchart TD
    P["CompositionPage (서버)"] -->|"props: 숫자·문자열·배열·객체 O"| LB["LikeButton (클라이언트)"]
    P -.->|"props: 함수 X (에러)"| T1["Toggle (클라이언트)"]
    P -->|"children으로 전달"| T2["Toggle (클라이언트)"]
    T2 --> PL["PostList (서버)<br/>서버에서 미리 렌더링된 결과만 들어감"]
```

1. **서버 → 클라이언트 props는 직렬화 가능한 값만.** 문자열, 숫자, boolean, 배열, 일반 객체는 되고, **함수는 안 된다.** 서버의 함수를 브라우저로 보낼 수 없기 때문이다. (예외: Server Actions, 4번) 수업 TODO 2는 `<Toggle onToggle={() => console.log('클릭')}>`의 주석을 풀어 `Event handlers cannot be passed to Client Component props` 에러를 확인하는 것이었다.
2. **클라이언트 컴포넌트 안에 서버 컴포넌트를 넣으려면 `children`으로.** 클라이언트 파일에서 서버 컴포넌트를 `import`하면 그것도 클라이언트 컴포넌트가 된다. 대신 서버 컴포넌트(`page.tsx`)에서 `<Toggle><PostList/></Toggle>`로 넣어 준다.
3. **`'use client'`는 최대한 아래(작은 컴포넌트)에.** 페이지 전체를 클라이언트로 만들면 서버 컴포넌트의 장점이 사라진다. "게시글 목록은 서버에서, 좋아요 버튼만 클라이언트로!"

```tsx
// 수업 코드: app/(02_rsc)/rsc/composition/Toggle.tsx (주석 일부 생략)
'use client';

import { useState, type ReactNode } from 'react';

type Props = {
    title: string;
    children: ReactNode;
    onToggle?: () => void;   // 클라이언트 컴포넌트끼리는 함수를 전달할 수 있다. (서버 -> 클라이언트는 불가)
};

export default function Toggle({ title, children, onToggle }: Props) {
    const [isOpen, setIsOpen] = useState(false);

    const onClickHandler = () => {
        setIsOpen((prev) => !prev);
        onToggle?.();
    };

    return (
        <div className="client">
            <button onClick={onClickHandler}>
                {isOpen ? '▲ 닫기' : '▼ 열기'} - {title}
            </button>
            {isOpen && children}
        </div>
    );
}
```

```tsx
// 예시 코드: composition/page.tsx TODO 1, 3
{posts.slice(0, 2).map((post) => (
    <div key={post.id} className="server">
        <h3>{post.title}</h3>
        <LikeButton initialLikes={post.id * 10} />
    </div>
))}

<Toggle title="게시글 목록">
    <PostList />
</Toggle>
```

수업 TODO 3의 확인 포인트는 **"열기 버튼을 눌러도 터미널 로그는 다시 찍히지 않는다"** 였다. `PostList`는 페이지를 그릴 때 서버에서 이미 실행됐고, `Toggle`은 그 **결과물**을 보였다 숨겼다 할 뿐이다. 공식 문서도 `"use client"`의 경계는 그 파일이 import하는 모듈과 직접 렌더링하는 컴포넌트에 적용되고, children 같은 props로 받은 서버 컴포넌트에는 적용되지 않는다고 설명한다. ([Next.js 공식 문서 - Server and Client Components: Interleaving](https://nextjs.org/docs/app/getting-started/server-and-client-components#interleaving-server-and-client-components))

`fetching/_components/UserCard.tsx`의 주석도 같은 이야기를 한다. `'use client'`가 없고 훅도 안 쓰는 단순한 컴포넌트는 **서버 컴포넌트가 import하면 서버로, 클라이언트 컴포넌트가 import하면 클라이언트로** 동작한다. 그래서 `/fetching`(서버)과 `/fetching/csr`(클라이언트)이 같은 `UserCard`를 함께 쓴다.

### 3. 데이터 페칭 — `useEffect` 없이 `await fetch` (`(03_fetching)`)

#### 같은 화면, 두 가지 방식

수업은 같은 회원 목록 화면을 두 번 만든다. `/fetching/csr`은 11/26의 `06_fetch.jsx`를 TS로 옮긴 것이고, `/fetching`은 서버 컴포넌트 버전이다.

```tsx
// 수업 코드: app/(03_fetching)/fetching/csr/page.tsx (주석 일부 생략)
'use client';

import { useEffect, useState } from 'react';
import type { User } from '@/lib/users';
import UserCard from '../_components/UserCard';

export default function CsrPage() {
    // TODO 1: useState 에 제네릭으로 User[] 타입을 지정하자. (지정하지 않으면 아래 setUsers(json) 에 빨간 줄이 생긴다)
    const [users, setUsers] = useState([]);

    useEffect(() => {
        async function loadUsers() {
            const res = await fetch('https://jsonplaceholder.typicode.com/users');
            const json: User[] = await res.json();
            setUsers(json);
        }
        loadUsers();
    }, []);

    if (users.length === 0) return <h3>불러오는 중... (useEffect 방식)</h3>;
    // ...
}
```

TS로 옮기면서 생긴 TODO 1이 재밌다. `useState([])`만 쓰면 TS는 배열 요소 타입을 알 수 없어서 `never[]`(아무것도 넣을 수 없는 배열)로 추론한다고 수업 주석에 적혀 있다. 그래서 `useState<User[]>([])`처럼 **제네릭으로 타입을 알려 줘야** 한다. 11/30의 제네릭이 여기서 쓰인다.

서버 컴포넌트 버전은 TODO 1, 2가 비어 있어서 예시로 채웠다.

```tsx
// 예시 코드: fetching/page.tsx TODO 1, 2
export default async function FetchingPage() {
    // loading.tsx 를 확인하기 위해 1초 지연시킨다. (수업 코드)
    await new Promise((resolve) => setTimeout(resolve, 1000));

    const res = await fetch('https://jsonplaceholder.typicode.com/users');
    // fetch 는 404, 500 에도 reject 되지 않는다 → 직접 throw
    if (!res.ok) throw new Error(`회원 목록 요청 실패: ${res.status}`);
    const users: User[] = await res.json();

    return (
        <div>
            {users.map((user) => (
                <UserCard key={user.id} user={user} />
            ))}
        </div>
    );
}
```

| 항목 | CSR (`/fetching/csr`) | 서버 컴포넌트 (`/fetching`) |
|------|----------------------|---------------------------|
| 파일 첫 줄 | `'use client'` | 없음 |
| 데이터 요청 위치 | 브라우저 (`useEffect`) | 서버 (`await fetch`) |
| 필요한 것 | `useState`, `useEffect`, 의존성 배열, 로딩 분기 | `async` + `await` |
| 서버가 보내는 HTML | `불러오는 중...`만 | 회원 정보가 채워진 HTML |
| 개발자 도구 Network | 브라우저가 jsonplaceholder에 직접 요청 | 브라우저에서는 보이지 않음 (서버가 요청) |
| 로딩 화면 | `if (users.length === 0)` 직접 작성 | `loading.tsx` |
| 에러 화면 | `try/catch` + error state 직접 작성 | `throw` → `error.tsx` |

수업 주석이 꼽은 서버 쪽 장점은 세 가지다. 데이터가 채워진 HTML이 도착하고(SEO에 유리), API 주소·인증 키가 브라우저에 노출되지 않고, 데이터 요청 코드가 브라우저로 전송되지 않는다. 수업 주석은 CSR이 맞는 곳으로 로그인한 사용자만 보는 화면, 실시간으로 자주 바뀌는 데이터, 검색엔진 노출이 필요 없는 관리자 화면을 들었다.

#### `loading.tsx`와 `error.tsx`

```tsx
// 수업 코드: app/(03_fetching)/fetching/loading.tsx
export default function Loading() {
    return (
        <>
            <h3>불러오는 중...</h3>
            <p>(app/(03_fetching)/fetching/loading.tsx)</p>
        </>
    );
}
```

```tsx
// 수업 코드: app/(03_fetching)/fetching/error.tsx
'use client';

type Props = {
    error: Error & { digest?: string };
    reset: () => void;
};

export default function FetchingError({ error, reset }: Props) {
    return (
        <>
            <h3 className="error">에러가 발생했습니다.</h3>
            <p>{error.message}</p>
            <button onClick={() => reset()}>다시 시도</button>
        </>
    );
}
```

```mermaid
flowchart TD
    RL["app/layout.tsx (Navbar 유지)"] --> EB["error.tsx = Error Boundary"]
    EB --> SB["loading.tsx = Suspense fallback"]
    SB --> PG["page.tsx (await fetch)"]
    PG -->|"기다리는 중"| L1["loading.tsx 화면"]
    PG -->|"완료"| OK["page.tsx 화면으로 교체"]
    PG -->|"throw new Error"| E1["error.tsx 화면<br/>Navbar는 그대로"]
```

- **`loading.tsx`**: 같은 폴더의 `page.tsx`가 `await`로 기다리는 동안 먼저 보인다. 공식 문서 표현으로는 `page.js`와 그 아래 자식들을 `<Suspense>` 경계로 자동으로 감싼다. 같은 폴더의 `layout.js`는 감싸지 않는다. 그래서 하위 폴더(`/fetching/csr`, `/fetching/strategy` …)에도 적용된다. ([Next.js 공식 문서 - loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading))
- **`error.tsx`**: 같은 폴더와 하위 폴더에서 에러가 throw되면 페이지 대신 보인다. 공식 문서 기준으로 React Error Boundary로 감싸며, 같은 세그먼트의 `layout.js`는 감싸지 않는다. 그래서 에러가 나도 **Navbar는 그대로** 있다. **반드시 클라이언트 컴포넌트**여야 한다. ([Next.js 공식 문서 - error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error))

TODO 2의 확인 방법은 주소를 일부러 `users` → `userss`로 틀리게 바꾸는 것이다. jsonplaceholder가 404를 주면 `res.ok`가 `false`라서 직접 `throw` → `error.tsx`가 보인다. 11/26 글 시행착오 ③에서 "`fetch`는 404여도 성공으로 처리된다"고 적었는데, 그 처리를 이번에는 `error.tsx`가 받아 준다.

수업 주석에는 배포(production) 환경에서는 보안을 위해 서버 에러 메시지 대신 일반적인 메시지가 전달된다는 참고도 있다. 공식 문서도 서버 컴포넌트에서 온 에러는 일반적인 메시지와 `error.digest`(서버 로그와 맞춰 보는 식별자)만 보여 준다고 설명한다.

#### 렌더링 전략 — "HTML을 언제 만들 것인가?" (`fetching/strategy`)

| 전략 | 이름 | HTML을 만드는 시점 | 사용 예 (수업 주석) |
|------|------|-------------------|---------------------|
| CSR | Client Side Rendering | 브라우저에서 JS 실행 후 | 관리자 화면, 마이페이지 |
| SSR | Server Side Rendering | 요청이 올 때마다 서버에서 | 실시간 주문 현황, 검색 결과 |
| SSG | Static Site Generation | 빌드할 때 한 번 (이후 재사용) | 회사 소개, 공지, 블로그 글 |
| ISR | Incremental Static Regeneration | SSG + 정해진 시간마다 다시 | 상품 목록, 뉴스 목록 |

| | 속도 | 데이터 최신성 | 서버 부담 |
|---|---|---|---|
| SSG | 가장 빠름 (만들어 둔 HTML) | 빌드 이후 변경 반영 안 됨 | 가장 적음 |
| SSR | 요청마다 만들어서 상대적으로 느림 | 항상 최신 | 큼 |
| ISR | SSG에 가까움 | `revalidate` 주기마다 갱신 | 중간 |

App Router에서 전략을 정하는 방법은 `strategy/page.tsx` 수업 주석에 두 가지로 정리돼 있다.

```ts
// 수업 코드: app/(03_fetching)/fetching/strategy/page.tsx 의 주석 내용
// 1. 페이지 파일에서 "라우트 세그먼트 설정" 변수를 export 한다.
export const dynamic = 'force-static';   // SSG
export const dynamic = 'force-dynamic';  // SSR
export const revalidate = 10;            // ISR (10초)

// 2. fetch 의 옵션으로 정한다. (요청 단위)
fetch(url, { cache: 'force-cache' });       // 결과를 저장해서 재사용 (SSG)
fetch(url, { cache: 'no-store' });          // 매번 새로 요청 (SSR)
fetch(url, { next: { revalidate: 10 } });   // 10초마다 새로 요청 (ISR)
```

`ssr/`, `ssg/`, `isr/` 페이지의 TODO 1은 각각 이 중 한 줄을 쓰는 것이다. 세 페이지는 모두 미리 제공된 `RenderInfo`를 그린다. `RenderInfo`는 **렌더링 시각**과 **1~100번 중 무작위 게시글**을 보여 준다. 새로고침했을 때 두 값이 바뀌는지로 전략을 구분한다.

```tsx
// 수업 코드: app/(03_fetching)/fetching/strategy/_components/RenderInfo.tsx (일부)
export default async function RenderInfo({ strategy, description }: Props) {
    const randomId = Math.floor(Math.random() * 100) + 1;
    const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${randomId}`);
    const post: RandomPost = await res.json();

    return (
        <div className="box">
            <p>렌더링 시각 : {new Date().toLocaleTimeString('ko-KR')}</p>
            <p>게시글 {post.id}번 : {post.title}</p>
        </div>
    );
}
```

| 페이지 | 설정 (TODO 1) | 새로고침할 때 (빌드 후) |
|--------|---------------|------------------------|
| `/fetching/strategy/ssg` | `dynamic = 'force-static'` | 계속 같은 값 |
| `/fetching/strategy/ssr` | `dynamic = 'force-dynamic'` | 매번 바뀜 |
| `/fetching/strategy/isr` | `revalidate = 10` | 10초가 지난 뒤 바뀜 |

ISR은 동작 순서가 한 단계 더 있다. `isr/page.tsx` 주석은 stale-while-revalidate 방식으로 설명한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant N as Next.js 서버
    participant C as 저장된 HTML
    Note over N,C: next build: HTML 생성·저장 (SSG와 같음)
    U->>N: 요청 (10초 이내)
    N->>C: 저장된 HTML
    C-->>U: 이전 HTML 그대로
    Note over U,C: 10초 경과
    U->>N: 첫 요청
    C-->>U: 일단 이전(stale) HTML 응답
    N->>N: 뒤에서 새 HTML 생성 → 저장
    U->>N: 그다음 요청
    C-->>U: 새 HTML
```

그래서 **10초가 지나고 새로고침을 "두 번" 해야** 바뀐 값이 보인다. 공식 문서의 ISR 설명도 같다. 주기가 지난 뒤 다음 요청은 여전히 캐시된(stale) 페이지를 받고, 그 사이 백그라운드에서 새 버전이 만들어진다. ([Next.js 공식 문서 - ISR](https://nextjs.org/docs/app/guides/incremental-static-regeneration))

`ssr/page.tsx` 주석에는 **설정 없이도 SSR이 되는 경우**도 정리돼 있다. `cookies()`, `headers()`처럼 요청마다 달라지는 값을 쓸 때, `searchParams`를 쓸 때(01 챕터 검색 페이지), `fetch`에 `{ cache: 'no-store' }`를 줄 때다. 반대로 `ssg/page.tsx` 주석은 이런 동적 API를 쓰지 않는 페이지는 **아무 설정을 안 해도 정적 페이지**가 된다고 한다.

Pages Router(예전 방식) 프로젝트에서 보게 되는 이름과도 대응시켜 줬다.

| Pages Router | App Router | 전략 |
|--------------|------------|------|
| `getStaticProps` | `dynamic = 'force-static'` / `cache: 'force-cache'` | SSG |
| `getStaticProps` + `revalidate: 10` | `revalidate = 10` / `next: { revalidate: 10 }` | ISR |
| `getServerSideProps` | `dynamic = 'force-dynamic'` / `cache: 'no-store'` | SSR |

수업에서 가장 강조한 것은 이 경고였다.

> 개발 모드(npm run dev)에서는 코드 수정을 바로 반영하기 위해 "모든 페이지를 요청마다 새로" 만든다. 전략의 차이는 배포용으로 빌드해야 확인할 수 있다.

```bash
npm run build
npm run start     # -> http://localhost:3000/fetching/strategy
```

공식 문서에도 "개발 환경에서는 페이지가 항상 요청 시 렌더링되고 캐시되지 않는다"는 설명이 있고, ISR 동작은 `next build` 후 `next start`로 확인하라고 안내한다. ([Next.js 공식 문서 - Caching and Revalidating (Previous Model)](https://nextjs.org/docs/app/guides/caching-without-cache-components))

#### 스트리밍과 `<Suspense>` (`fetching/streaming`)

SSR에도 단점이 있다. 페이지 안의 데이터를 **전부** 받아야 HTML을 보낼 수 있어서, 가장 느린 API 하나 때문에 페이지 전체가 늦게 보인다. 스트리밍은 준비된 부분부터 먼저 보내고 느린 부분은 준비되는 대로 이어서 보낸다.

```tsx
// 수업 코드: app/(03_fetching)/fetching/streaming/page.tsx (일부)
import { Suspense } from 'react';

// 요청마다 새로 만들어야 스트리밍을 확인할 수 있다. (빌드 후에도 확인 가능하도록)
export const dynamic = 'force-dynamic';

// 응답이 느린 API 를 흉내 내는 서버 컴포넌트
async function SlowBox({ label, delay }: SlowBoxProps) {
    await sleep(delay);
    return (
        <div className="box">
            {label} 데이터 도착! ({delay / 1000}초 걸림)
        </div>
    );
}
```

```tsx
// 예시 코드: streaming/page.tsx TODO 1 → TODO 2
// TODO 1: Suspense 없이 → 가장 느린 3초 동안 페이지 전체가 안 보인다
<SlowBox label="빠른 API" delay={1000} />
<SlowBox label="느린 API" delay={3000} />

// TODO 2: 각각 Suspense 로 감싸기 → 1초, 3초에 나누어 나타난다
<Suspense fallback={<div className="box">빠른 API 불러오는 중...</div>}>
    <SlowBox label="빠른 API" delay={1000} />
</Suspense>
<Suspense fallback={<div className="box">느린 API 불러오는 중...</div>}>
    <SlowBox label="느린 API" delay={3000} />
</Suspense>
```

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 서버
    B->>S: GET /fetching/streaming
    S-->>B: 제목 + 안내 문장 + fallback 2개 (즉시)
    Note over S: SlowBox 1초 완료
    S-->>B: 빠른 API 조각 → fallback 교체
    Note over S: SlowBox 3초 완료
    S-->>B: 느린 API 조각 → fallback 교체
```

수업 주석의 한 줄 정리가 깔끔하다. **`loading.tsx`는 "페이지 전체"를 Suspense로 감싼 것**이고, `<Suspense>`를 직접 쓰면 **원하는 부분만** 따로 로딩 처리를 할 수 있다. 공식 문서의 `loading.js` 예제도 `<Suspense>`를 두 개 나란히 쓰는 같은 패턴이다.

#### 종합: 포켓몬 도감을 Next.js로 (`fetching/pokemon/[id]`)

11/26의 `07_pokemon.jsx`를 다시 만든다. 수업 주석의 비교표가 이 글 전체의 요약이다.

| React (`07_pokemon.jsx`) | Next.js (`pokemon/[id]/page.tsx`) |
|--------------------------|----------------------------------|
| `const [id, setId] = useState(1)` | **URL이 상태**: `/fetching/pokemon/[id]` (01 챕터) |
| `useEffect(() => { fetch... }, [id])` | 서버 컴포넌트에서 `await fetch` (02, 03 챕터) |
| 이전/다음 버튼 `onClick` → `setId` | `Link`로 주소 이동 |
| `ignore` 플래그로 이전 요청 결과 무시 | 필요 없다 (서버에서 완성된 화면만 전달) |
| 새로고침하면 다시 1번부터 | 주소가 남아 있으므로 그대로 / 링크 공유 가능 |

`Pokemon` 타입과 `PokemonCard`는 미리 제공됐다. 타입은 **API 응답 중 화면에 쓰는 속성만** 정의했다(`lib/users.ts`의 `User`도 마찬가지).

```tsx
// 수업 코드: app/(03_fetching)/fetching/pokemon/[id]/page.tsx (타입 부분)
type Pokemon = {
    id: number;
    name: string;
    height: number;
    weight: number;
    sprites: {
        front_default: string;
    };
    types: {
        type: {
            name: string;
        };
    }[];
};
```

페이지 컴포넌트(TODO 1, 2)는 비어 있어서 예시로 채웠다.

```tsx
// 예시 코드: pokemon/[id]/page.tsx TODO 1, 2
export default async function PokemonPage({ params }: Props) {
    const { id } = await params;
    const num = Number(id);

    const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${num}`);
    if (!res.ok) notFound();            // 없는 번호(404) → not-found.tsx
    const pokemon: Pokemon = await res.json();

    return (
        <>
            <h1>포켓몬 도감</h1>
            {num > 1 && <Link href={`/fetching/pokemon/${num - 1}`}>이전</Link>}
            <span> No.{num} </span>
            <Link href={`/fetching/pokemon/${num + 1}`}>다음</Link>
            <PokemonCard pokemon={pokemon} />
        </>
    );
}
```

11/26에 가장 공들였던 **경쟁 상태(race condition)** 가 왜 사라지는지 생각해 봤다. React 버전은 브라우저 한 화면 안에서 `id` state가 바뀔 때마다 요청이 여러 개 동시에 날아가고, 늦게 온 응답이 화면을 덮어썼다. Next.js 버전은 `다음`을 누르면 **주소가 바뀌고**, 서버가 그 주소의 페이지를 **완성해서** 보낸다. 화면에 반영되는 것은 그 주소의 결과다. 그래서 수업 주석도 `ignore`가 "필요 없다"고 정리했다. 다만 이 부분은 직접 빠르게 연타해서 확인하지는 않았다.

`Navbar`의 `포켓몬 도감` 메뉴에 `match: '/fetching/pokemon'`이 따로 있는 이유도 여기 있다. 주소가 `/fetching/pokemon/2`, `/3`으로 계속 바뀌어도 메뉴 선택 표시가 유지되게 하려는 것이다.

### 4. Server Actions — API 없이 서버 함수 호출 (`(04_actions)`)

#### React에서 데이터를 "바꾸던" 방법과 비교

`actions/page.tsx` 주석의 비교다.

| 단계 | React + 백엔드 API | Server Actions |
|------|--------------------|----------------|
| 1 | 백엔드에 POST/DELETE API 생성 (Spring Controller 등) | `'use server'` 함수 작성 (`actions.ts`) |
| 2 | `useState`로 입력값 관리, `onSubmit`에서 `fetch` 호출 | `<form action={서버함수}>`로 연결 |
| 3 | 응답 후 목록 재요청 또는 state 직접 수정 | 서버 함수 안에서 `revalidatePath` |
| 사라지는 것 | — | API 주소, `fetch`, `useState`, `onSubmit`, `e.preventDefault()` |

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as form (서버 컴포넌트가 그린 HTML)
    participant A as createTodo (Server Action)
    participant D as lib/todos.ts (메모리 배열)
    U->>F: 할 일 입력 → 추가 클릭
    F->>A: POST (Next.js가 자동으로 만듦) + FormData
    A->>A: console.log → 터미널 출력
    A->>D: addTodo(title)
    A->>A: revalidatePath('/actions')
    A-->>F: 다시 그린 /actions 화면
    F-->>U: 목록에 새 할 일 표시
```

수업 `actions.ts` 주석의 규칙이다.

1. `'use server'`를 파일 맨 위에 쓰면 이 파일에서 export하는 **모든 async 함수가 Server Action**이 된다. 브라우저에서 호출해도 실제 실행은 서버다. Next.js가 내부적으로 **POST 요청**을 만들어 준다.
2. `'use server'` 파일에서는 **async 함수만 export**한다. 그래서 회원가입 폼의 상태 타입은 `types.ts`로 따로 뺐다.
3. `<form action={함수}>`로 연결하면 함수의 매개변수로 **`FormData`** 가 온다. `input`의 `name`이 키다.
4. 서버에서 실행되니 DB, 비밀 키를 안전하게 쓸 수 있다. 단, **누구나 호출할 수 있는 공개 POST API와 같으므로** 입력값 검증과 권한 확인은 반드시 서버에서 한다.

공식 문서도 같은 경고를 한다. Server Function은 앱 UI뿐 아니라 **직접 보낸 POST 요청으로도 호출될 수 있으므로** 모든 Server Function 안에서 인증과 권한을 확인하라고 한다. ([Next.js 공식 문서 - Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data))

`lib/todos.ts`는 DB 대신 **서버 메모리의 배열**을 쓴다. 수업 주석대로 서버를 껐다 켜거나 파일을 수정하면 처음 데이터로 초기화된다.

#### 할 일 추가·삭제

`createTodo`와 `deleteTodo`는 본문이 비어 있어서 예시로 채웠다.

```ts
// 예시 코드: actions/actions.ts TODO 1, 2
'use server';

import { revalidatePath } from 'next/cache';
import { addTodo, removeTodo } from '@/lib/todos';

export async function createTodo(formData: FormData) {
    console.log('[Server Action] createTodo 실행');   // 터미널에 출력
    await sleep(500);                                 // 수업 코드: SubmitButton 확인용 지연

    // formData.get() 의 반환 타입: FormDataEntryValue | null (= string | File | null)
    const title = formData.get('title');
    if (typeof title !== 'string' || title.trim() === '') return;   // 타입 좁히기 + 서버 검증

    addTodo(title.trim());
    revalidatePath('/actions');
}

export async function deleteTodo(id: number) {
    removeTodo(id);
    revalidatePath('/actions');
}
```

`formData.get()`의 반환 타입이 `string | File | null`이라서 `typeof title !== 'string'`으로 **좁혀야** `title.trim()`을 쓸 수 있다. 수업 주석은 이것을 "TS 03 챕터의 타입 좁히기"라고 불렀다.

{% raw %}
```tsx
// 예시 코드: actions/page.tsx TODO 1, 2
<form action={createTodo}>
    <input name="title" placeholder="할 일을 입력하세요" required />
    <SubmitButton>추가</SubmitButton>
</form>

{todos.map((todo) => (
    <li key={todo.id} style={{ margin: '6px 0' }}>
        {todo.title}{' '}
        <form action={deleteTodo.bind(null, todo.id)} style={{ display: 'inline' }}>
            <button type="submit">삭제</button>
        </form>
    </li>
))}
```
{% endraw %}

삭제는 폼 입력값이 아니라 `id`가 필요하다. 수업 주석의 방법은 `bind`로 `id`를 **미리 넣은 새 함수**를 만드는 것이다. `deleteTodo.bind(null, todo.id)`는 "호출되면 `deleteTodo(todo.id)`를 실행하는 함수"다. 첫 번째 인자 `null`은 `this` 자리다. ([MDN - Function.prototype.bind()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Function/bind))

수업 TODO 4는 `revalidatePath`를 주석 처리하고 추가해 보는 것이었다. 수업 주석의 설명은 "호출하지 않으면 데이터는 바뀌었지만 화면은 이전 상태로 남을 수 있다"이다. `revalidatePath(경로)`는 그 경로의 화면을 다시 만들라고 Next.js에 알려 주는 함수다. ([Next.js 공식 문서 - revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath))

또 수업 주석에 따르면 이 폼은 **JS가 로딩되기 전에도(또는 꺼져 있어도) 일반 HTML form처럼 동작**한다. 공식 문서도 서버 컴포넌트의 Server Action 폼은 JS가 아직 로드되지 않았거나 꺼져 있어도 제출된다고 설명한다(progressive enhancement).

#### 제출 중 표시: `useFormStatus`

```tsx
// 수업 코드: app/(04_actions)/actions/SubmitButton.tsx
'use client';

import type { ReactNode } from 'react';
import { useFormStatus } from 'react-dom';

export default function SubmitButton({ children }: { children: ReactNode }) {
    const { pending } = useFormStatus();

    return (
        <button type="submit" disabled={pending}>
            {pending ? '처리 중...' : children}
        </button>
    );
}
```

`useFormStatus`는 이 버튼을 감싼 `<form>`이 제출 중인지 알려 주는 훅이다. **`<form>` 안쪽 컴포넌트**에서 불러야 하고, 훅이니까 클라이언트 컴포넌트여야 한다. 그래서 **폼은 서버 컴포넌트, 버튼만 클라이언트 컴포넌트**로 나눴다. 2번의 "`'use client'`는 최대한 아래로" 규칙이 그대로 적용된 예다. ([React 공식 문서 - useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus))

#### 서버 처리 결과를 화면에: `useActionState` (`actions/form`)

할 일 목록은 "다시 그리기"로 충분했다. 회원가입처럼 **서버의 검증 결과(에러/성공 메시지)를 화면에 보여 줘야** 할 때는 `useActionState`를 쓴다.

```ts
// 수업 코드: app/(04_actions)/actions/form/types.ts
export type SignupState = {
    success: boolean;
    message: string;
};
```

`useActionState`와 함께 쓰는 Server Action은 매개변수가 **두 개**다. `(prevState, formData)`를 받고, 반환값이 새 상태가 된다.

```ts
// 예시 코드: actions/form/actions.ts TODO 1, 2 (검증 규칙은 page.tsx 안내 문구를 따름)
export async function signup(prevState: SignupState, formData: FormData): Promise<SignupState> {
    await sleep(1000);   // 수업 코드: isPending 확인용 지연

    const username = String(formData.get('username') ?? '').trim();
    const email = String(formData.get('email') ?? '').trim();

    if (username.length < 2) {
        return { success: false, message: '이름은 2글자 이상 입력하세요.' };
    }
    if (!email.includes('@')) {
        return { success: false, message: '이메일 형식이 올바르지 않습니다.' };
    }

    console.log('[Server Action] 회원가입 완료 :', username, email);
    return { success: true, message: `${username}님, 가입을 환영합니다!` };
}
```

```tsx
// 예시 코드: actions/form/SignupForm.tsx TODO 1~3
'use client';

export default function SignupForm() {
    const [state, formAction, isPending] = useActionState(signup, initialState);

    return (
        <form action={formAction} className="client">
            <input name="username" placeholder="이름" />
            <input name="email" placeholder="이메일" />
            <button type="submit" disabled={isPending}>
                {isPending ? '가입 처리 중...' : '회원가입'}
            </button>
            {state.message && <p>{state.message}</p>}
        </form>
    );
}
```

| | 11/25 React 회원가입 폼 (`03_event.jsx`) | Server Action + `useActionState` |
|---|---|---|
| 입력값 | `useState`로 `{ username, email }` 관리, `onChange`마다 변경 | state로 관리 안 함, 제출 때 `FormData`로 한 번에 |
| 제출 | `onSubmit` + `e.preventDefault()` | `<form action={formAction}>` |
| 검증 위치 | 브라우저 | **서버** |
| 결과 표시 | 직접 state 관리 | `useActionState`의 `state` |
| 처리 중 | 직접 state 관리 | `isPending` |

수업 주석이 강조한 점은 **"입력값 검증은 반드시 서버에서"** 다. `required`, `type="email"` 같은 브라우저 검증은 개발자 도구로 쉽게 우회할 수 있기 때문이다. Server Action은 클라이언트 컴포넌트에서도 import해서 쓸 수 있고, 실행은 서버에서 된다. ([React 공식 문서 - useActionState](https://react.dev/reference/react/useActionState))

### 시행착오: 다시 볼 부분

#### ① 수업 코드에 TODO가 많이 남아 있다

`[12/01 Next.js]` 커밋 기준으로 01 챕터의 게시글 목록·상세·검색과 `about/page.tsx`만 작성돼 있다. 02(`rsc` TODO 3~5, `Counter`, `composition`), 03(`fetching/page.tsx`, `ssr`/`ssg`/`isr` 설정, `streaming`, `pokemon`), 04(`createTodo`/`deleteTodo`, `signup`, `SignupForm`)는 비어 있다. 이 글의 해당 부분은 수업 주석을 따라 쓴 **예시 코드**이고, 빌드·실행해서 확인한 것은 아니다. 특히 `ssr`/`ssg`/`isr`의 차이, `revalidatePath`를 뺐을 때의 화면, 스트리밍 순서는 `npm run build` → `npm run start`로 직접 확인해 봐야 한다.

#### ② 개발 모드에서는 SSG/ISR 차이가 안 보인다

`npm run dev`에서는 모든 페이지가 요청마다 새로 만들어진다. SSG 페이지를 새로고침했더니 값이 바뀐다고 "설정이 틀렸나?" 하고 고칠 필요가 없다. 렌더링 전략은 **빌드 후에만** 확인할 수 있다. ISR은 10초 뒤 **두 번** 새로고침해야 새 값이 보인다는 점도 같이 기억해 둔다.

#### ③ 캐시 기본값은 버전마다 다르다 (14 → 15 → 16)

인터넷의 Next.js 글을 볼 때 가장 조심해야 할 부분이다.

| 버전 | `fetch` 기본 캐시 | 비고 |
|------|------------------|------|
| 14 | 캐시함 | 예전 글은 이 기준이 많다 |
| 15 | **캐시 안 함** | `params`, `searchParams`, `cookies()`, `headers()`도 비동기로 바뀜 |
| 16 (`cacheComponents` 끔) | 캐시 안 함 | 이 수업 프로젝트. `dynamic`, `revalidate`, `cache` 옵션 그대로 사용 |
| 16 (`cacheComponents: true`) | `'use cache'` 지시어 중심 | `dynamic`, `revalidate` 등 세그먼트 설정을 쓸 수 없음 |

Next.js 15 릴리스 노트에 `fetch` 요청, `GET` Route Handler, 클라이언트 이동이 **더 이상 기본으로 캐시되지 않는다**고 적혀 있다. 16에는 `cacheComponents`라는 새 캐시 모델이 생겼고, 공식 문서의 Route Segment Config 버전 기록에는 "16.0.0부터 Cache Components를 켜면 `dynamic`, `dynamicParams`, `revalidate`, `fetchCache`가 제거된다"고 나온다. 수업 프로젝트의 `next.config.ts`는 `{}`(기본값)라서 이전 모델이 적용되고, 그래서 수업 코드의 `dynamic`/`revalidate`가 그대로 동작한다. 공식 문서도 이 경우를 "Caching and Revalidating (Previous Model)" 가이드로 따로 설명한다. ([Next.js 15 릴리스 노트](https://nextjs.org/blog/next-15), [Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config), [cacheComponents](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents))

그런데 `fetch`가 기본으로 캐시되지 않는데도 `ssg` 페이지는 정적으로 만들어진다. 이전 모델 가이드의 설명에 따르면 `cache` 옵션이 없는 `fetch`도 **요청 시점 API(`cookies()` 등)보다 먼저** 실행되면 `next build` 때 한 번 실행되고, 그 라우트가 프리렌더링된다. "fetch 캐시"와 "페이지(HTML) 프리렌더링"은 서로 다른 층이라는 점을 구분해서 기억해 둔다.

#### ④ `error.tsx`의 `reset`과 `retry`

수업 `error.tsx`는 `reset` prop을 쓴다. 현재 공식 문서(error.js)는 **`retry`** 를 먼저 소개한다. 버전 기록상 16.2에 `unstable_retry`가 추가됐고 16.3에서 `retry`가 안정화됐다. `retry()`는 에러 난 부분을 **다시 불러와서(re-fetch)** 다시 그리고, `reset()`은 다시 불러오지 않고 에러 상태만 지운 채 다시 그린다. 문서는 대부분의 경우 `retry()`를 권한다. 서버에서 데이터를 받다가 일시적으로 실패한 경우라면 `reset()`만으로는 같은 데이터로 다시 실패할 수 있으니, 이 프로젝트 버전(`^16.4.6`)에서는 `retry`를 써 보는 게 맞아 보인다. 문서 예시의 `error` 타입도 수업의 `Error & { digest?: string }`가 아니라 `unknown`이고, `instanceof Error`로 좁힌 뒤 `message`를 읽으라고 한다.

{% raw %}
```tsx
// 예시 코드: 공식 문서 방식으로 바꾼 error.tsx
'use client';

export default function FetchingError({ error, retry }: { error: unknown; retry: () => void }) {
    return (
        <>
            <h3 className="error">에러가 발생했습니다.</h3>
            <p>{error instanceof Error ? error.message : '알 수 없는 에러'}</p>
            <button onClick={() => retry()}>다시 시도</button>
        </>
    );
}
```
{% endraw %}

#### ⑤ 서버 컴포넌트라고 비밀 값이 안전한 것은 아니다

- 서버 컴포넌트에서 비밀 값을 **JSX에 출력**하면 HTML에 담겨 나간다.
- 클라이언트 컴포넌트도 첫 화면은 서버에서 HTML로 만들어지므로, 렌더링에 비밀 값을 쓰면 **페이지 소스 보기로 노출**된다(수업 `Counter.tsx` 주석).
- `NEXT_PUBLIC_` 변수는 **빌드 때 JS에 값이 박힌다.** 이름 그대로 공개 값만 넣는다.

수업 저장소의 `.gitignore`는 `.env*.local`만 제외하고 `.env`는 올려 두었다(주석: "수업용 .env 는 공유하고, 개인 비밀 값은 올리지 않는다"). 공식 문서는 `create-next-app` 기본 템플릿이 모든 `.env` 파일을 `.gitignore`에 넣는다고 안내한다. 실제 프로젝트에서는 `.env`도 올리지 않는 쪽이 기본이다.

#### ⑥ 서버 컴포넌트 → 클라이언트 컴포넌트로 함수를 못 넘긴다

React에서는 부모가 자식에게 `onClick` 같은 함수를 props로 자연스럽게 넘겼다. 서버 → 클라이언트 경계에서는 props가 **직렬화**되어 넘어가므로 함수를 넘길 수 없다. 넘길 수 있는 함수는 Server Action뿐이다. 반대로 **클라이언트끼리**는 함수 전달이 된다(`Toggle`의 `onToggle`). 같은 문법이라도 경계를 넘는지 아닌지에 따라 결과가 달라진다.

### 오늘의 Next.js 흐름 한눈에 보기

`/fetching/pokemon/1`에 들어가서 `다음`을 누를 때까지의 흐름이다.

```mermaid
flowchart TD
    A["1. /fetching/pokemon/1 요청"] --> B["2. 폴더 구조로 페이지 찾기<br/>(03_fetching)/fetching/pokemon/[id]/page.tsx"]
    B --> C["3. 레이아웃 감싸기<br/>app/layout.tsx → loading.tsx(Suspense) → page.tsx"]
    C --> D["4. 서버에서 page 실행<br/>await params → id = '1'"]
    D --> E["5. 서버에서 await fetch(pokeapi/1)<br/>기다리는 동안 loading.tsx 화면"]
    E --> F{"6. res.ok?"}
    F -->|"아니오"| G["notFound() → not-found.tsx"]
    F -->|"예"| H["7. PokemonCard까지 그린 HTML 전송<br/>Navbar만 클라이언트 컴포넌트로 하이드레이션"]
    H --> I["8. '다음' Link 클릭 → /fetching/pokemon/2"]
    I --> J["9. Navbar·레이아웃은 유지<br/>page 부분만 서버에서 다시 만들어 교체"]
```

초등학생에게 설명하듯 정리하면 이렇다.

1. **주소가 곧 책 페이지 번호**: `/fetching/pokemon/1`은 "포켓몬 도감 1쪽"이다. 폴더가 그대로 목차다.
2. **책 표지와 목차는 그대로**: 맨 바깥 레이아웃(왼쪽 메뉴)은 한 번 만들어 두고 계속 쓴다.
3. **주방에서 요리**: 서버가 포켓몬 연구소(PokeAPI)에 1번을 물어본다. 기다리는 동안에는 "불러오는 중..." 쪽지(`loading.tsx`)를 먼저 보여 준다.
4. **없는 번호면 안내문**: 연구소가 "그런 포켓몬 없어요"라고 하면 404 쪽지(`not-found.tsx`)를 붙인다.
5. **완성된 페이지 배달**: 카드까지 다 붙인 페이지를 통째로 보낸다. 손님이 직접 만져야 하는 메뉴(Navbar)에만 전원(JS)을 연결한다.
6. **다음 쪽 넘기기**: `다음`은 버튼이 아니라 **2쪽으로 가는 링크**다. 표지와 목차는 그대로 두고 본문만 2쪽으로 바꾼다.
7. **늦게 온 편지 걱정 없음**: 주방이 2쪽을 완성해서 보내니, 1쪽 답장이 늦게 와서 2쪽을 덮어쓸 일이 없다.

## 결과 (Result)

오늘은 성능 수치를 측정하지 않았다. 대신 수업 코드와 공식 문서로 확인한 내용을 정리한다.

| 11/26 React에서 하던 일 | 12/01 Next.js에서 바뀐 방법 | 줄어든 것 |
|------------------------|---------------------------|-----------|
| `Routes`/`Route` 등록 | 폴더 = URL, `[id]` = 동적 라우트 | 라우터 설정 코드 |
| `useParams()` | `await params` (Promise, 문자열) | — |
| 검색어 `useState` | `searchParams` + `next/form` | 입력값 state |
| `useState` + `useEffect` + `fetch` | `async` 서버 컴포넌트에서 `await fetch` | state, effect, 의존성 배열 |
| `if (users.length === 0) 불러오는 중` | `loading.tsx` / `<Suspense>` | 로딩 분기 코드 |
| `try/catch` + error state | `throw` → `error.tsx` | 에러 state |
| `ignore`로 경쟁 상태 처리 | 주소 이동 + 서버에서 완성된 화면 | 정리 함수 |
| POST API + `onSubmit` + `fetch` | `'use server'` + `<form action>` + `revalidatePath` | API 주소, `preventDefault` |

| 렌더링 전략 | 설정 | 확인 방법 |
|-------------|------|-----------|
| SSG | `dynamic = 'force-static'` (동적 API 없으면 기본) | 빌드 후 새로고침해도 값 고정 |
| SSR | `dynamic = 'force-dynamic'` / `cache: 'no-store'` / 동적 API 사용 | 새로고침마다 값 변경 |
| ISR | `revalidate = 10` / `next: { revalidate: 10 }` | 10초 뒤 두 번째 새로고침에서 변경 |
| 스트리밍 | `<Suspense fallback>` | 빠른 부분부터 나눠서 표시 |

**배운 점**

- Next.js의 첫 질문은 **"이 코드는 어디서 실행되는가(서버/브라우저)"** 와 **"HTML은 언제 만들어지는가(빌드/요청/주기)"** 다. React에서는 둘 다 "브라우저에서, JS 실행 후"로 고정이었다.
- 기본은 서버 컴포넌트이고, `'use client'`는 상호작용이 필요한 **가장 작은 컴포넌트**에만 붙인다. 서버 → 클라이언트 props는 직렬화 가능한 값만, 서버 컴포넌트를 클라이언트 안에 넣을 때는 `children`으로.
- 데이터 **조회**는 서버 컴포넌트, 데이터 **변경**은 Server Action. 둘 다 서버에서 실행되지만, Server Action은 공개 POST 엔드포인트라서 검증·권한 확인을 서버에서 해야 한다.
- 11/30 TypeScript가 곳곳에 쓰였다. `Promise<{ id: string }>`(제네릭), `Post | undefined`와 `notFound()`의 `never`(유니온·좁히기), `useState<User[]>`(제네릭), `FormDataEntryValue | null` 좁히기, `Record<string, string>`.
- Next.js는 버전마다 기본값이 크게 바뀐다(특히 캐시). 글이나 예제를 볼 때 **버전과 `next.config`의 설정**을 먼저 확인한다.

## 더 학습하면 좋은 개념

- **Cache Components와 `'use cache'`** — Next.js 16에서 생긴 새 캐시 모델이다. 켜면 오늘 배운 `dynamic`/`revalidate` 대신 `'use cache'`와 `cacheLife`로 캐시를 정한다. 새 프로젝트나 최신 문서는 이 방식 기준인 경우가 많아서, 오늘 배운 이전 모델과 무엇이 달라지는지 알아 둬야 문서를 읽을 수 있다.
- **`generateStaticParams`** — `[id]` 같은 동적 라우트를 빌드 때 미리 만들어 두는 함수다. 포켓몬 1~151번처럼 정해진 목록이 있으면 SSG/ISR을 동적 라우트에도 적용할 수 있다. 오늘의 렌더링 전략과 동적 라우트를 잇는 다음 단계다.
- **`revalidateTag`와 데이터 태그** — `revalidatePath`는 "경로" 단위로 다시 만든다. `fetch`에 태그를 붙이면 "이 데이터를 쓰는 모든 곳"을 한 번에 갱신할 수 있다. 같은 데이터를 여러 페이지가 쓸 때 필요하다.
- **Server Actions 보안 (인증·권한, `server-only`)** — Server Action은 공개 POST 엔드포인트다. 세션 확인, 소유자 확인을 어디서 어떻게 하는지, 서버 전용 모듈을 클라이언트에서 import하지 못하게 막는 `server-only` 패키지까지 알아 두면 실무 코드에 바로 쓸 수 있다.
- **낙관적 업데이트 (`useOptimistic`)** — 할 일 추가 시 서버 응답을 기다리지 않고 화면에 먼저 반영하는 패턴이다. `useFormStatus`/`useActionState` 다음으로 사용자 경험을 개선하는 단계다.

## 참고 자료

- [Next.js 공식 문서 - Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js 공식 문서 - Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js 공식 문서 - Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)
- [Next.js 공식 문서 - Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Next.js 공식 문서 - not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [Next.js 공식 문서 - Link Component](https://nextjs.org/docs/app/api-reference/components/link)
- [Next.js 공식 문서 - Form Component](https://nextjs.org/docs/app/api-reference/components/form)
- [Next.js 공식 문서 - Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js 공식 문서 - Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js 공식 문서 - Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js 공식 문서 - loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Next.js 공식 문서 - error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- [Next.js 공식 문서 - Caching and Revalidating (Previous Model)](https://nextjs.org/docs/app/guides/caching-without-cache-components)
- [Next.js 공식 문서 - Incremental Static Regeneration (ISR)](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [Next.js 공식 문서 - Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
- [Next.js 공식 문서 - cacheComponents](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents)
- [Next.js 공식 문서 - Streaming](https://nextjs.org/docs/app/guides/streaming)
- [Next.js 공식 문서 - Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Next.js 공식 문서 - revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [Next.js 블로그 - Next.js 15](https://nextjs.org/blog/next-15)
- [React 공식 문서 - Server Components](https://react.dev/reference/rsc/server-components)
- [React 공식 문서 - 'use client'](https://react.dev/reference/rsc/use-client)
- [React 공식 문서 - 'use server'](https://react.dev/reference/rsc/use-server)
- [React 공식 문서 - Suspense](https://react.dev/reference/react/Suspense)
- [React 공식 문서 - useActionState](https://react.dev/reference/react/useActionState)
- [React 공식 문서 - useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [MDN - FormData](https://developer.mozilla.org/ko/docs/Web/API/FormData)
- [MDN - Function.prototype.bind()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
