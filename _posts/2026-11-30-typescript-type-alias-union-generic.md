---
layout: post
title: "실행해 봐야 아는 오류를 실행 전에 잡기: TypeScript 타입 주석, 타입 별칭, 유니언·인터섹션, 제네릭"
date: 2026-11-30 09:00:00 +0900
categories: [TypeScript]
tags: [typescript, type-alias, union-type, generic, tsconfig]
mermaid: true
---

## 들어가며 (Situation)

11/26에 `useEffect`와 포켓몬 도감으로 React 파트를 마쳤다. 다음 과정은 Next.js인데, 그 전에 오늘(11/30) 하루 동안 **TypeScript**를 배웠다. Next.js 프로젝트를 TypeScript로 만들기 때문이다.

수업 저장소는 `13_Next.js`이고, 오늘 커밋(`[11/30 TypeScript]`)에서 `01_typescript` 폴더가 추가됐다. 챕터 폴더마다 `.ts` 파일이 있고, 파일 안의 주석이 곧 수업 설명이다.

| 순서 | 파일 | 주제 |
|------|------|------|
| 0 | `00_intro/hello.ts` | TypeScript가 무엇이고 왜 쓰는가 (JS와 같은 함수 비교) |
| 1 | `01_type/01_basic-type.ts` | 타입 주석, 타입 추론, 배열, 튜플, 객체 타입, `any` / `unknown` |
| 2 | `01_type/02_function-type.ts` | 매개변수·반환 타입, `void` |
| 3 | `02_alias/01_type-alias.ts` | 타입 별칭 `type` (Java의 DTO 같은 역할) |
| 4 | `03_union-intersection/01_union.ts` | 유니언 `\|`, `User \| null` 패턴 |
| 5 | `03_union-intersection/02_intersection.ts` | 인터섹션 `&` |
| 6 | `04_generic/01_generic.ts` | 제네릭 `<T>` (Java의 `List<MemberDTO>`) |
| - | `tsconfig.json`, `package.json` | 컴파일러 설정, 개발 의존성 (`typescript`, `tsx`, `@types/node`) |

수업은 Java와 계속 비교하면서 진행됐다. 지금까지 Java로 Spring을 했고, 11월에는 JavaScript로 React를 했으니, TypeScript는 **"JavaScript에 Java처럼 타입을 붙인 것"** 으로 시작했다.

## 문제 상황 (Task)

이 글의 핵심 질문은 하나다.

> **"JavaScript는 왜 실행해 봐야 오류를 알 수 있고, TypeScript는 그걸 어떻게 실행 전에 잡아 주는가?"**

`hello.ts`의 첫 예제가 문제를 그대로 보여 준다.

```typescript
// 수업 코드: 00_intro/hello.ts
function js(a: any, b: any) {
    return a + b;
}

console.log('js 방식의 문제 :' , js(10 , '20'));
```

숫자 두 개를 더하려고 만든 함수에 실수로 문자열 `'20'`을 넣었다. 실행해 보면 에러 없이 이렇게 찍힌다.

```text
js 방식의 문제 : 1020
```

`30`이 아니라 `1020`이다. 숫자 + 문자열은 **문자열 이어 붙이기**가 되기 때문이다. 에러가 나지 않으니 더 위험하다. 이 값이 화면이나 DB까지 흘러간 뒤에야 알게 된다.

수업 주석은 이유를 이렇게 정리한다.

> JS 는 "동적타입" 언어이다. (변수에 어떤 자료형이든 들어갈 수 있다.)
> TS 는 "정적타입" 언어이다. (변수에 지정한 자료형만 들어갈 수 있다.)
> 따라서 실행하기 전 컴파일 시점에서 오류를 발생시킬 수 있으며 협업 시 다른 사람이 작성 한 코드의 문맥을 이해하기 쉬워진다.

그래서 오늘 배울 것은 **"값에 타입을 어떻게 붙이는가"** 다. 하나씩 붙이는 법(타입 주석) → 이름 붙여 재사용하는 법(별칭) → 여러 타입을 묶는 법(유니언·인터섹션) → 타입 자체를 나중에 정하는 법(제네릭) 순서로 진행됐다.

### 쉽게 비유하면

택배 상자에 **내용물 이름표**를 붙이는 것과 같다.

- **JavaScript**: 이름표가 없는 상자. 아무거나 넣을 수 있지만, 열어 봐야(실행해 봐야) 뭐가 들었는지 안다.
- **타입 주석**: 상자에 "숫자만" 이름표를 붙인다. 문자열을 넣으려 하면 **포장 단계(컴파일)** 에서 막힌다.
- **타입 별칭**: 자주 쓰는 이름표를 **도장**으로 만든다. `User` 도장 하나로 같은 이름표를 여러 상자에 찍는다.
- **유니언**: "사과 **또는** 배" 이름표. **인터섹션**: "사과 칸 **그리고** 배 칸이 다 있는" 이름표.
- **제네릭**: 이름표에 빈칸을 남겨 둔 상자. 무엇을 넣는 순간 빈칸이 채워진다.

## 해결 과정 (Action)

### 0. 전체 흐름 먼저 보기

브라우저와 Node.js는 TypeScript를 이해하지 못한다. 그래서 `tsc`(TypeScript 컴파일러)가 **타입을 검사한 뒤 JavaScript로 번역**하고, 실행되는 것은 번역된 JavaScript다.

```mermaid
flowchart LR
    A["hello.ts<br/>(타입이 붙은 코드)"] --> B{"tsc<br/>타입 검사"}
    B -->|"타입이 안 맞음"| C["컴파일 에러<br/>실행 전에 멈춤"]
    B -->|"통과"| D["dist/hello.js<br/>(타입이 지워진 JS)"]
    D --> E["Node.js / 브라우저에서 실행"]
```

중요한 점은 **타입은 실행 결과에 남지 않는다**는 것이다. 타입은 컴파일할 때 검사하고 지워진다. 그래서 `any`처럼 검사를 포기한 곳의 실수는 실행할 때(런타임) 그대로 터진다(1번에서 확인).

이 글의 실행 결과는 수업 파일을 **Node.js 24.20.0**으로 직접 실행해서 확인한 것이다. Node.js는 v23.6.0부터 `.ts` 파일의 타입 문법을 **지우고(type stripping)** 바로 실행한다. 다만 공식 문서에 "no type checking is performed"라고 나와 있듯이 **타입 검사는 하지 않는다**. 컴파일 에러는 `tsc`로 확인해야 하는데, 이 PC에는 `tsc`가 설치되어 있지 않아서 **컴파일 에러 부분은 수업 주석과 공식 Handbook 기준으로** 정리했다. ([Node.js 문서 - Modules: TypeScript](https://nodejs.org/api/typescript.html))

### 1. JS와 TS 비교, 그리고 타입 주석 문법 (`00_intro/hello.ts`)

같은 덧셈 함수를 TypeScript로 쓰면 이렇다.

```typescript
// 수업 코드: 00_intro/hello.ts
// 변수 : 자료형
// func 함수명() : 반환타입 {}

// public String test() { return "";}

function ts(a: number , b: number) : number {
    return a + b;
}

// typescript 는 컴파일 시점에 자료형 검사를 실행하여 오류를 발생시킨다.
// console.log('ts 의 장점 : ', ts(10 , '20'));
console.log('ts 의 장점 : ', ts(10 , 20));
```

```text
ts 의 장점 :  30
```

Java와 비교하면 **타입을 쓰는 위치가 반대**다.

| | Java | TypeScript |
|---|---|---|
| 변수 | `String name = "raccoon";` | `let name: string = 'raccoon';` |
| 매개변수 | `int a` | `a: number` |
| 반환 타입 | 이름 **앞** `public int add(...)` | 괄호 **뒤** `function add(...): number` |
| 숫자 타입 | `int`, `long`, `double` … | `number` 하나 |

주석 처리된 `ts(10, '20')`은 `b`가 `number`인데 `string`을 넣었으므로 `tsc`에서 컴파일 에러가 난다. 그래서 수업에서는 주석으로 막아 두었다.

#### 직접 해 본 것: 주석을 풀고 Node.js로 실행하면?

궁금해서 저 줄의 주석만 풀어 scratch 파일로 Node.js 24에서 실행해 봤다.

```text
ts 의 장점 :  1020
```

**에러 없이 `1020`이 나왔다.** Node.js는 타입을 지우기만 하고 검사하지 않기 때문이다. 타입을 지우고 나면 `js()` 함수와 똑같은 코드가 된다. 즉 **TypeScript의 보호는 `tsc`(또는 에디터의 타입 검사)를 거쳐야만 생긴다.** `.ts` 확장자만 붙인다고 안전해지는 게 아니다.

| 실행 방법 | 타입 검사 | `ts(10, '20')` 결과 |
|-----------|-----------|---------------------|
| `tsc`로 컴파일 | 함 | 컴파일 에러 (JS가 만들어지기 전에 멈춤) |
| Node.js 24로 `.ts` 바로 실행 | **안 함** | `1020` (직접 확인) |

### 2. 기본 타입: 주석, 추론, 배열, 튜플, 객체 (`01_type/01_basic-type.ts`)

#### 타입 주석 vs 타입 추론

```typescript
// 수업 코드: 01_type/01_basic-type.ts
let name : string = 'raccoon';
// age 뒤에 : number 작성하지 않았지만, ts 가 알아서
// 타입을 대입 연산자 뒤에 있는 값을 통해 추론한다.
let age = 20;
```

| 방식 | 코드 | 결정되는 타입 |
|------|------|---------------|
| 타입 주석 | `let name: string = 'raccoon'` | 직접 쓴 `string` |
| 타입 추론 | `let age = 20` | 초기값 `20`을 보고 `number` |

Handbook도 "변수의 타입은 초기값의 타입으로 추론된다"고 설명하고, 추론이 되는 곳에는 굳이 주석을 쓰지 않아도 된다고 한다. 추론된 뒤에는 `age = '스물'`처럼 다른 타입을 넣을 수 없다. ([TypeScript Handbook - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html))

#### 배열과 튜플

```typescript
// 수업 코드: 01_type/01_basic-type.ts
// 배열
// - 타입[]         : 가장 많이 쓰이는 형태
// - Array<타입>    : 제네릭 형태로 작성할 수 있다

let scores : number[] = [10 , 20 , 30];
let scores2 : Array<number> = [10 , 20 , 30];

// 튜플
// 길이와 각 위치의 타입이 고정이 된 배열이다.
let person : [string , number] = ['raccoon' , 20];
```

| 종류 | 예 | 길이 | 각 칸의 타입 |
|------|----|------|-------------|
| 배열 `number[]` | `[10, 20, 30]` | 자유 | 모두 `number` |
| 튜플 `[string, number]` | `['raccoon', 20]` | **2로 고정** | 0번은 `string`, 1번은 `number` |

`number[]`와 `Array<number>`는 **같은 뜻**이다(Handbook). `Array<number>`의 `<>`가 6번에서 배울 제네릭이다. 튜플은 길이가 정해져 있어서 `person[2]`처럼 없는 칸에 접근하면 컴파일 에러가 난다. ([TypeScript Handbook - Object Types: Tuple Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#tuple-types))

#### 객체 타입: `readonly`와 선택 속성 `?`

```typescript
// 수업 코드: 01_type/01_basic-type.ts
let menu : {
    // 읽기 전용 -> 즉 함부로 값을 수정할 수 없다.
    readonly id : number,
    name : string,
    // 입력을 할 수도 있고, 안 할 수도 있다.
    email? : string
} = {id : 1 , name : 'raccon'};

// menu.id = 2; 수정 불가
// menu.price = 2000; 정의하지 않은 속성은 추가할 수 없다.
```

| 표기 | 의미 | 주석 처리된 줄이 막히는 이유 |
|------|------|------------------------------|
| `readonly id` | 처음 넣은 뒤 다시 대입할 수 없음 | `menu.id = 2` → 읽기 전용 속성에 대입 |
| `email?` | 있어도 되고 없어도 됨 | (초기값에 `email`이 없어도 통과) |
| (선언 안 한 `price`) | 타입에 없는 속성 | `menu.price = 2000` → 타입에 없는 속성 |

`email?`은 없을 수도 있으니 꺼내 쓸 때는 `string | undefined`가 된다. Handbook은 선택 속성을 읽을 때 `undefined`인지 먼저 확인하라고 한다(4번의 좁히기와 같은 이야기).

`readonly`는 **그 속성 자체에 다시 대입하는 것만** 막는다. 속성 값이 객체라면 그 안의 값은 바꿀 수 있다(Handbook: "doesn't necessarily imply that a value is totally immutable"). ([TypeScript Handbook - Object Types: readonly Properties](https://www.typescriptlang.org/docs/handbook/2/objects.html#readonly-properties))

#### `any` vs `unknown`

이 파일에서 가장 강조된 부분이다.

```typescript
// 수업 코드: 01_type/01_basic-type.ts
// any : 타입 검사를 포기한다. 즉 어떤 값이든 들어갈 수 있다.
// TS 를 사용하는 이유를 포기한다. => js 처럼 동작하게

let test : any = 'hi';
test = 20;  // any 는 어떠한 자료형이 와도 된다.
console.log(test.toUpperCase()); // 대문자 변환 메서드
// 위 출력 구문을 실행하면 컴파일 시점에는 에러가 발생하지 않지만
// 실행 시점(런타임 시점)에 에러가 발생하게 된다.
```

실행해서 주석의 말이 맞는지 확인했다.

```text
console.log(test.toUpperCase()); // 대문자 변환 메서드
                 ^

TypeError: test.toUpperCase is not a function
```

`test`에 지금 들어 있는 값은 숫자 `20`이고, 숫자에는 `toUpperCase()`가 없다. `any`라서 컴파일러는 아무 말도 하지 않았고, **실행하는 순간에야** 터졌다. 게다가 이 에러로 파일 실행이 47번째 줄에서 멈춰서, 아래의 `unknown` 예제는 실행되지도 않았다.

```typescript
// 수업 코드: 01_type/01_basic-type.ts
// unknown
// 어떤 값이든 들어갈 수 있지만, 사용 전 타입을 확인해야 한다.
// 안전한 any 라고 보면 좋다.
// 외부 API 응답, json() 파싱 등의 결과처럼 타입을 미리 
// 판단할 수 없는 경우에 any 대신 작성한다.

let test2 : unknown = 'hi';
test2 = 20;

// unknown 변수를 사용할 때 타입을 확인하지 않으면 컴파일 에러 발생
if(typeof test2 === 'string') {
    // 해당 구역은 test2 가 string 이라는 것이 확실하다.
    console.log(test2.toUpperCase()); // 대문자 변환 메서드
}
```

| | `any` | `unknown` |
|---|---|---|
| 넣을 수 있는 값 | 아무거나 | 아무거나 |
| 바로 `.toUpperCase()` 호출 | 컴파일 통과 → **런타임 에러** | **컴파일 에러** |
| 쓰는 방법 | 그냥 씀 (검사 포기) | `typeof` 등으로 **확인한 뒤** 씀 |
| 수업에서 말한 쓰임 | 쓰지 말 것 (JS처럼 동작) | 외부 API 응답, `json()` 결과 |

Handbook의 표현도 같다. `unknown`은 "any와 비슷하지만 더 안전하다. unknown 값으로는 아무것도 할 수 없기 때문"이다. ([TypeScript Handbook - More on Functions: unknown](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown))

11/26 포켓몬 도감의 `const json = await res.json()`이 바로 "타입을 미리 알 수 없는 값"이다. Next.js에서 API 응답을 받을 때 이 구분이 다시 나올 것 같다.

### 3. 함수 타입과 `void` (`01_type/02_function-type.ts`)

```typescript
// 수업 코드: 01_type/02_function-type.ts
/*
    기본 구조
    function 함수명(매개변수 : 타입) : 함수 반환타입 {}
*/

function add(a : number , b : number) : string {
    return "a + b 의 결과 : " + (a + b);
}

console.log(add(10 , 20));

const multiply = (a : number , b : number) : void => console.log(a * b);
multiply(10, 20);
```

```text
a + b 의 결과 : 30
200
```

- `add`는 **매개변수는 `number`, 반환은 `string`** 이다. 입력과 출력 타입이 달라도 된다. 괄호 `(a + b)`가 있어서 먼저 숫자 덧셈 `30`을 한 뒤 문자열에 붙는다. 괄호가 없으면 1번처럼 문자열 이어 붙이기가 된다.
- 화살표 함수는 `(매개변수): 반환타입 => 본문` 순서로 쓴다.
- `void`는 **돌려주는 값이 없는 함수**의 반환 타입이다. Java의 `void`와 같다. Handbook에 따르면 `return`이 없는 함수는 자동으로 `void`로 추론된다. ([TypeScript Handbook - More on Functions: void](https://www.typescriptlang.org/docs/handbook/2/functions.html#void))

### 4. 타입 별칭 `type` (`02_alias/01_type-alias.ts`)

2번의 `menu`처럼 객체 타입을 변수마다 직접 쓰면 문제가 생긴다. 수업 주석이 문제를 먼저 적어 두었다.

```typescript
// 수업 코드: 02_alias/01_type-alias.ts
/*
    문제사항
    - 객체의 타입을 매번 작성을 하게 된다면 생기는 문제
    - 같은 구조를 여러 곳에서 사용할 때 반복 작성
    - 구조가 변경되면 모든 곳을 찾아서 수정해야 한다.
*/

type User = {
    id : number,
    name : string,
    age : number
}

/*
    여러 곳에서 사용될 수 있는 구조를 미리 type 으로
    선언을 해둔 뒤, 사용되는 변수에 별칭으로 타입 주석을
    작성한다. == Java 에서의 DTO 같은 역할
*/
const user1 : User = {id : 1 , name : 'raccoon' , age : 20};

const user2 : User = {id : 2 , name : 'tiger' , age : 40};
```

| | 별칭 없이 | 타입 별칭 사용 |
|---|---|---|
| 선언 | 변수마다 `{ id: number, name: string, age: number }` 반복 | `type User = {...}` 한 번 |
| 사용 | `const user1: { id: number, ... } = ...` | `const user1: User = ...` |
| `email` 속성 추가 시 | 쓴 곳을 **모두** 찾아 수정 | `type User` **한 곳만** 수정 |

Java의 DTO와 비교한 것이 이해하기 쉬웠다. 다만 차이가 있다. Java의 DTO는 `new`로 객체를 만드는 **클래스**지만, `type`은 **이름표일 뿐**이라 컴파일하면 사라진다. 실제로 이 파일을 실행하면 아무것도 출력되지 않는다(`console.log`가 없고, `type` 선언은 JS에 남지 않는다).

Handbook은 타입 별칭을 "어떤 타입에든 붙이는 **이름**"이라고 정의한다. 객체뿐 아니라 `type ID = string | number`처럼 유니언에도 이름을 붙일 수 있다. ([TypeScript Handbook - Everyday Types: Type Aliases](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases))

### 5. 유니언 `|`: "A 이거나 B" (`03_union-intersection/01_union.ts`)

```typescript
// 수업 코드: 03_union-intersection/01_union.ts
/*
    union : 합치기 (|)
    A | B : "A 이거나 B" 인 타입을 허용한
*/

let id : string | number | boolean;
id = 1;
id = 'user01';
id = true;
```

`id`에는 세 타입 중 **아무거나 하나**가 들어갈 수 있다. 수업에서 "많이 쓰이는 구조"라고 한 것은 `null`과의 유니언이다.

```typescript
// 수업 코드: 03_union-intersection/01_union.ts
// 많이 쓰이는 구조 : null 과 union
// 값이 없을 수도 있는 경우에 사용된다.

type User = {id : number , name : string};

// 로그인이 되어 있으면 user.name 으로 사용자 이름 출력
// 로그인이 안 되어 있으면 로그인이 필요합니다 출력
function printUserName(user : User | null) : void {

    if(user === null) {
        console.log('로그인 해주세요~');
        return;
    }

    console.log(`${user.name} 님 환영합니다~`);
}

let loginUser : User | null = null;
printUserName(loginUser);
loginUser = {id : 1 , name : 'raccoon'};
printUserName(loginUser);
```

```text
로그인 해주세요~
raccoon 님 환영합니다~
```

#### 왜 `if (user === null)`이 꼭 있어야 할까? — 타입 좁히기

`user`는 `User`일 수도, `null`일 수도 있다. `null.name`은 에러이므로, Handbook 규칙대로 TypeScript는 **유니언의 모든 멤버에서 가능한 동작만** 허용한다. `null`에는 `.name`이 없으니 `user.name`을 바로 쓰면 컴파일 에러다.

`if (user === null) { ...; return; }` 다음 줄에서는 `null`인 경우가 이미 빠져나갔다. TypeScript는 코드 흐름을 따라가서 이 자리의 `user`를 **`User`로 좁힌다(narrowing)**. 2번 `unknown`의 `typeof test2 === 'string'`도 같은 원리다.

```mermaid
flowchart TD
    A["printUserName(user)<br/>user: User 또는 null"] --> B{"user === null ?"}
    B -->|"예"| C["이 칸에서 user는 null<br/>'로그인 해주세요~' 출력 후 return"]
    B -->|"아니오"| D["이 아래에서 user는 User로 좁혀짐<br/>user.name 사용 가능"]
    D --> E["'raccoon 님 환영합니다~' 출력"]
```

이 검사가 강제되는 것은 `tsconfig.json`의 `"strict": true` 덕분이다. `strict`는 `strictNullChecks`를 포함하는 여러 검사를 한꺼번에 켠다. `strictNullChecks`가 꺼져 있으면 `null`을 확인하지 않아도 그냥 통과된다(Handbook). ([TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html), [TSConfig - strict](https://www.typescriptlang.org/tsconfig/#strict))

### 6. 인터섹션 `&`: "A 이면서 동시에 B" (`03_union-intersection/02_intersection.ts`)

```typescript
// 수업 코드: 03_union-intersection/02_intersection.ts
/*
    intersection (&)

    A & B : "A 이면서 동시에 B" 인 타입을 의미한다.
    - 여러 타입을 하나로 합쳐서 , 모든 타입의 속성을
    - 전부 가진 새로운 타입을 만들 때 사용된다.
*/

type Person = {
    name : string,
    age : number
}

type Student = {
    school : string,
    salary : number
}

type StudentPerson = Person & Student;

const sp : StudentPerson = 
    {name : "조평훈" , age: 20 , school : "을지대" , salary : 300000}; 
```

`StudentPerson`은 `Person`의 속성 2개 + `Student`의 속성 2개 = **4개를 모두** 가져야 한다. 하나라도 빠지면 컴파일 에러다.

유니언과 인터섹션은 기호가 비슷해서 헷갈렸다. **값이 무엇을 가져야 하는지** 기준으로 정리했다.

| | 유니언 `Person \| Student` | 인터섹션 `Person & Student` |
|---|---|---|
| 읽는 법 | Person **이거나** Student | Person **이면서** Student |
| 값이 가져야 할 속성 | 둘 중 **한 쪽**의 속성을 다 가지면 됨 | **양쪽 속성을 모두** 가져야 함 |
| 바로 꺼낼 수 있는 속성 | 둘 다 있는 것만 (여기서는 없음) | 4개 전부 |
| 수업 예 | `User \| null` | `StudentPerson` |

Handbook은 인터섹션을 "기존 객체 타입을 **합치는**" 방법으로 소개한다. 그리고 양쪽에 같은 이름의 속성이 **다른 타입**으로 있으면 그 속성은 `never`(어떤 값도 넣을 수 없는 타입)가 된다고 한다.

```typescript
// 예시 코드: 같은 속성이 다른 타입으로 겹치면
type A = { id: number };
type B = { id: string };
type AB = A & B;   // id: number & string → never
// const ab: AB = { id: 1 };  // id에 넣을 수 있는 값이 없어서 에러
```

([TypeScript Handbook - Object Types: Intersection Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types))

### 7. 제네릭 `<T>`: 타입을 나중에 정하기 (`04_generic/01_generic.ts`)

```typescript
// 수업 코드: 04_generic/01_generic.ts
/*
    Generic (제네릭)

    기본 문법
    function 함수명<T> (value : T) : T {}
    - 함수 호출 시 전달되는 값에 따라 T 가 결정이 된다.
*/

function test<T>(value : T) : T {
    return value;
}

// 타입 주석으로 타입을 명시
const num = test<number>(10);
// 타입 추론으로 전달되는 값을 통해 TS 가 타입을 추론
const str = test('raccoon');
```

`T`는 **타입이 들어갈 빈칸(타입 변수)** 이다. 함수를 만들 때는 비워 두고, **호출할 때** 채워진다.

```mermaid
flowchart TD
    A["function test#lt;T#gt;(value: T): T"] --> B{"호출할 때 T를 어떻게 정하나?"}
    B -->|"직접 지정"| C["test#lt;number#gt;(10)"]
    B -->|"추론"| D["test('raccoon')<br/>인자 'raccoon'을 보고 판단"]
    C --> E["T = number<br/>num: number"]
    D --> F["T = string<br/>str: string"]
```

#### 왜 `any`로 쓰면 안 될까?

`function test(value: any): any`로 써도 아무 값이나 받을 수 있다. 차이는 **돌려받는 값의 타입**이다.

```typescript
// 예시 코드: any 버전과 제네릭 버전 비교
function testAny(value: any): any { return value; }

const a = testAny('raccoon');   // a: any    → a.toFixed() 같은 실수도 통과
const s = test('raccoon');      // s: string → s.toFixed()는 컴파일 에러
```

Handbook은 `any`를 쓰면 "함수가 반환될 때 그 타입이 무엇이었는지에 대한 **정보를 잃는다**"고 설명한다. 제네릭은 **들어온 타입을 기억해서 그대로 돌려준다**. 2번의 `any` 런타임 에러를 생각하면 왜 제네릭이 필요한지 알 수 있다. ([TypeScript Handbook - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html))

#### 별칭 + 배열 + 제네릭 합치기

```typescript
// 수업 코드: 04_generic/01_generic.ts
// 타입 별칭
type Member = {
    id : number,
    name : string
}

/*
    Java 에서의 List<MemberDTO> 와 같은 의미
*/

const memberList : Member[] = [
    {id : 1 , name : 'raccoon'},
    {id : 2 , name : 'tiger'}
];

function getFirst<T>(list : T[]) : T {
    return list[0];
}

console.log(getFirst<Member>(memberList));
```

```text
{ id: 1, name: 'raccoon' }
```

오늘 배운 것이 한 번에 쓰였다.

| 오늘 배운 것 | 쓰인 곳 |
|--------------|---------|
| 타입 별칭 (4번) | `type Member` |
| 배열 타입 (2번) | `Member[]` (= Java `List<MemberDTO>`) |
| 제네릭 (7번) | `getFirst<T>(list: T[]): T` |
| 제네릭 직접 지정 | `getFirst<Member>(...)` → 반환 타입 `Member` |

`getFirst`는 `Member[]`든 `number[]`든 `string[]`이든 **첫 번째 요소를 그 타입 그대로** 돌려준다. Java의 `List<T>`처럼 **하나의 코드를 여러 타입에 재사용**하면서 타입 안전성도 지킨다.

### 8. 설정 파일 `tsconfig.json`과 `package.json`

수업에서는 `npx tsc --init`이 만드는 많은 옵션 중 **꼭 필요한 것만** 남겼다.

```json
// 수업 코드: 01_typescript/tsconfig.json (주석 일부 생략)
{
  "compilerOptions": {
    "target": "es2022",          // 변환 결과 JS 의 문법 버전
    "module": "nodenext",        // 모듈 방식 (import / export) - Node.js 기준
    "moduleDetection": "force",  // 모든 파일을 독립된 모듈로 취급 (파일끼리 변수 이름이 겹쳐도 에러 X)
    "rootDir": "./",             // .ts 원본 파일 위치
    "outDir": "./dist",          // tsc 실행 시 .js 결과물이 생성되는 위치
    "strict": true,              // 엄격한 타입 검사 (null 체크, 암묵적 any 금지 등) - 항상 켜고 사용한다.
    "types": ["node"],           // @types/node 의 타입(console, process 등)을 사용
    "skipLibCheck": true         // node_modules 내부 라이브러리 타입 파일은 검사 생략 (속도 향상)
  },
  "exclude": ["node_modules", "dist"]
}
```

| 옵션 | 값 | 공식 문서 기준 설명 |
|------|----|---------------------|
| `target` | `es2022` | 어떤 JS 문법은 옛 문법으로 바꾸고 어떤 건 그대로 둘지 결정 |
| `moduleDetection` | `force` | 선언 파일이 아닌 **모든 파일을 모듈로** 취급 (기본값 `auto`는 `import`/`export` 등이 있을 때만 모듈) |
| `outDir` | `./dist` | `.js` 결과물을 이 폴더에 원본과 같은 폴더 구조로 생성 |
| `strict` | `true` | `strictNullChecks`, `noImplicitAny` 등 strict 계열 옵션 전체를 켬 |
| `types` | `["node"]` | 여기 적은 `@types` 패키지만 전역에 포함 (TypeScript 6.0부터 기본값 `[]`) |
| `skipLibCheck` | `true` | `.d.ts` 선언 파일 타입 검사 생략 → 컴파일 시간 절약 |

([TSConfig Reference](https://www.typescriptlang.org/tsconfig/))

`moduleDetection: "force"`가 왜 필요한지는 오늘 파일에서 바로 보인다. `02_alias/01_type-alias.ts`와 `03_union-intersection/01_union.ts`가 **둘 다 `type User`를 선언**하는데, 모양이 다르다(`age` 유무). 오늘 파일들에는 `import`/`export`가 하나도 없어서, 수업 주석 설명대로라면 이 옵션이 있어야 파일끼리 이름이 겹쳐도 에러가 나지 않는다.

`package.json`의 `devDependencies`에는 `typescript`(^7.0.2), `tsx`, `@types/node` 세 개가 있다. `tsx`는 `.ts` 파일을 바로 실행해 주는 도구로, Node.js 공식 문서도 `tsconfig.json`까지 지원해야 할 때 `npx tsx your-file.ts` 방식을 안내한다. 세 패키지가 모두 **개발 의존성**인 이유는 타입이 실행 결과에 남지 않기 때문이다. 배포되는 것은 번역된 JS뿐이다.

### 시행착오: 다시 볼 부분

#### ① `.ts`로 실행했다고 타입 검사를 받은 게 아니다

1번에서 직접 확인한 것처럼, Node.js 24로 `.ts`를 실행하면 타입 에러가 있어도 **그냥 실행된다**(`ts(10, '20')` → `1020`). Node.js 문서에 따르면 Node.js는 `tsconfig.json`도 읽지 않는다. 타입 검사는 `tsc`(또는 `npx tsc --noEmit`)나 에디터에서 따로 해야 한다. "TS로 짰으니 안전하다"는 **검사를 돌렸을 때만** 맞는 말이다.

#### ② `any`는 "에러가 없는" 게 아니라 "에러를 나중으로 미룬" 것이다

`01_basic-type.ts`를 실행하면 `TypeError: test.toUpperCase is not a function`으로 멈춘다. 컴파일러가 조용했던 이유는 `any`가 검사를 꺼 버렸기 때문이다. 수업 주석처럼 외부에서 들어온 값은 `any` 대신 `unknown`으로 받고 `typeof`로 확인한 뒤 쓰는 습관을 들여야 한다.

#### ③ `getFirst`에 빈 배열을 넣으면?

`getFirst<T>(list: T[]): T`는 "항상 `T`를 돌려준다"고 약속한다. 하지만 빈 배열이면 `list[0]`은 `undefined`다. scratch 파일로 실행해 보니 실제로 이렇게 나왔다.

```text
빈 배열 getFirst: undefined
```

타입은 `Member`라고 하는데 값은 `undefined`인 상태다. 이걸 `.name`으로 꺼내면 런타임 에러가 난다. TypeScript는 기본적으로 배열 인덱스 접근 결과에 `undefined`를 붙이지 않기 때문이다. `tsconfig`의 `noUncheckedIndexedAccess`를 켜면 `list[0]`이 `T | undefined`가 되어 이런 경우를 컴파일 단계에서 잡을 수 있다. 반환 타입을 솔직하게 바꾸는 것도 방법이다. ([TSConfig - noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess))

```typescript
// 예시 코드: 빈 배열 가능성을 반환 타입에 드러내기
function getFirst<T>(list: T[]): T | undefined {
    return list[0];
}
```

#### ④ `readonly`는 얕다

`menu.id = 2`는 막히지만, `readonly` 속성이 객체라면 **그 안의 값은 바꿀 수 있다**(Handbook). Java의 `final` 필드가 가리키는 객체 내부를 바꿀 수 있는 것과 비슷하다.

#### ⑤ 유니언 `|`와 인터섹션 `&`를 집합으로 생각하면 헷갈린다

"`|`는 합집합이니 속성이 더 많겠지"라고 생각하기 쉬운데 반대다. `Person | Student` 값에서 바로 꺼낼 수 있는 속성은 **양쪽에 공통인 것**뿐이고, `Person & Student`는 **양쪽 속성을 다** 가진다. "값의 집합"으로 보면 유니언이 더 넓고(허용하는 값이 많음), "속성"으로 보면 인터섹션이 더 많다. 처음에는 6번 표처럼 **"값이 무엇을 가져야 하나"** 로 판단하는 게 덜 헷갈렸다.

### 오늘의 TypeScript 흐름 한눈에 보기

```mermaid
flowchart TD
    A["1. JS의 문제<br/>js(10, '20') → 1020 (에러 없이 틀림)"] --> B["2. 타입 주석<br/>a: number → tsc가 실행 전에 차단"]
    B --> C["3. 기본 타입<br/>추론 · 배열 · 튜플 · readonly · ?"]
    C --> D["4. any vs unknown<br/>any는 런타임 에러, unknown은 확인 후 사용"]
    D --> E["5. 타입 별칭<br/>type User = {...} 한 곳에서 관리"]
    E --> F["6. 유니언 · 인터섹션<br/>User 또는 null + 좁히기 / Person & Student"]
    F --> G["7. 제네릭<br/>getFirst(memberList) → Member 타입 유지"]
    G --> H["8. tsconfig<br/>strict · moduleDetection · outDir"]
```

초등학생에게 설명하듯 정리하면 이렇다.

1. **이름표 없는 상자**: JS는 상자에 뭐든 넣을 수 있어서, 숫자 상자에 글자를 넣어도 모른다.
2. **이름표 붙이기**: "숫자만" 이름표를 붙이면 포장하는 사람(`tsc`)이 글자를 넣을 때 막아 준다.
3. **이름표 종류**: 숫자 줄(배열), 칸이 정해진 상자(튜플), 못 바꾸는 칸(`readonly`), 비워 둬도 되는 칸(`?`).
4. **아무거나 상자**: `any`는 이름표를 떼는 것, `unknown`은 "열어 보고 확인하세요" 스티커다.
5. **도장 만들기**: 자주 쓰는 이름표를 `type` 도장으로 만들어 찍는다.
6. **또는 / 그리고**: "사과 또는 빈 상자"(유니언)는 열어 보고 쓰고, "사과 칸과 배 칸이 다 있는"(인터섹션) 상자는 둘 다 채운다.
7. **빈칸 이름표**: 제네릭 상자는 넣는 물건에 따라 이름표 빈칸이 채워진다.
8. **포장 규칙표**: `tsconfig.json`은 포장하는 사람이 얼마나 꼼꼼히 볼지 적은 규칙표다.

## 결과 (Result)

오늘 수업 파일 7개(`.ts`)와 설정 파일 2개를 읽고, `.ts` 파일 7개를 Node.js 24.20.0으로 실행해 확인했다. (Node.js는 타입을 지우고 실행만 하므로 컴파일 에러는 수업 주석과 Handbook 기준)

| 파일 | 실행 결과 | 배운 규칙 |
|------|-----------|-----------|
| `hello.ts` | `js(10, '20')` → **`1020`** / `ts(10, 20)` → `30` | 타입이 없으면 틀린 값이 에러 없이 흘러간다 |
| `hello.ts` (주석 해제, 직접 실험) | Node.js로는 `1020` 그대로 | 타입 검사는 `tsc`를 거쳐야 생긴다 |
| `01_basic-type.ts` | **`TypeError: test.toUpperCase is not a function`** | `any`는 에러를 런타임으로 미룬다 |
| `02_function-type.ts` | `a + b 의 결과 : 30`, `200` | 매개변수·반환 타입, `void` |
| `01_type-alias.ts` | 출력 없음 | `type`은 컴파일 후 사라지는 이름표 |
| `01_union.ts` | `로그인 해주세요~` → `raccoon 님 환영합니다~` | `User \| null` + 좁히기 |
| `02_intersection.ts` | 출력 없음 | `&`는 양쪽 속성을 모두 요구 |
| `01_generic.ts` | `{ id: 1, name: 'raccoon' }` | 제네릭은 들어온 타입을 기억해 돌려준다 |
| `getFirst([])` (직접 실험) | `undefined` | 타입이 `T`여도 값은 없을 수 있다 |

수업 주석이 컴파일 에러가 난다고 짚은 곳은 4개였다. 주석 처리된 줄 3개(`ts(10, '20')`, `menu.id = 2`, `menu.price = 2000`)와, 타입 확인 없이 `unknown` 값을 쓰는 경우다. 넷 다 **JS였다면 실행 전에는 알 수 없는** 실수다.

**배운 점**

- TypeScript는 **실행 전(컴파일 시점)에** 타입이 맞는지 검사하는 언어이고, 검사가 끝나면 타입은 지워지고 JS만 남는다. 그래서 검사를 건너뛰면(`any`, 타입 검사 없는 실행) JS와 똑같이 위험하다.
- 타입은 **추론이 되는 곳은 맡기고**, 함수의 매개변수·반환값처럼 경계가 되는 곳에 직접 쓴다.
- 반복되는 객체 구조는 `type`으로 이름을 붙여 **한 곳에서** 관리한다. Java의 DTO 역할이지만 클래스가 아니라 이름표다.
- `User | null`처럼 "없을 수도 있는 값"은 타입에 드러내고, `if`로 **좁힌 뒤** 쓴다. `strict: true`가 이 확인을 강제한다.
- 제네릭은 `any`처럼 아무 타입이나 받으면서도 **타입 정보를 잃지 않는** 방법이다. Java의 `List<T>`와 같은 생각이다.
- 11/26의 `res.json()` 결과, `useState(null)`의 `pokemon`처럼 React에서 쓰던 값들이 바로 `unknown`, `Pokemon | null` 같은 타입이 필요한 자리다. 내일 Next.js에서 이어서 쓰게 된다.

## 더 학습하면 좋은 개념

- **`interface`와 `type`의 차이** — 오늘은 `type`만 배웠지만 객체 타입은 `interface`로도 선언한다. Handbook은 `interface`는 선언 병합이 되고 `extends`로 확장하며, `type`은 인터섹션 `&`로 확장한다고 설명한다. 다른 사람 코드나 라이브러리에서 둘 다 보게 되므로 언제 무엇을 쓰는지 알아야 한다.
- **제네릭 제약 (`T extends ...`)** — `getFirst<T>`는 `T`에 아무 타입이나 들어온다. `T extends { id: number }`처럼 조건을 걸면 "`id`가 있는 타입만" 받으면서 함수 안에서 `value.id`를 안전하게 쓸 수 있다.
- **구별된 유니언 (Discriminated Union)** — `{ status: 'loading' } | { status: 'success', data: User[] } | { status: 'error', message: string }`처럼 공통 속성으로 좁히는 패턴이다. 11/26 시행착오에서 "불러오는 중 / 결과 없음 / 오류"를 구분하지 못했던 문제를 타입으로 해결할 수 있다.
- **유틸리티 타입 (`Partial`, `Pick`, `Omit`, `Readonly`)** — 기존 타입에서 일부 속성만 고르거나 모두 선택 속성으로 바꾼 새 타입을 만든다. 회원 "수정 요청"처럼 DTO 변형이 필요할 때 `type`을 새로 쓰지 않아도 된다.
- **`noUncheckedIndexedAccess` 등 strict 이후 옵션** — `strict: true`에 포함되지 않는 추가 검사들이다. 시행착오 ③처럼 배열 인덱스 접근의 `undefined`까지 잡아 준다.

## 참고 자료

- [TypeScript Handbook - The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- [TypeScript Handbook - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook - More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [TypeScript Handbook - Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [TypeScript Handbook - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook - Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [Node.js 문서 - Modules: TypeScript](https://nodejs.org/api/typescript.html)
