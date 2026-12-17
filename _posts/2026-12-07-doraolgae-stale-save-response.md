---
layout: post
title: "돌아올개 개발 일지 12/7: 늦게 도착한 저장 응답이 다른 보호자 패널을 닫지 않게 하기"
date: 2026-12-07 18:00:00 +0900
categories: [개발 일지]
tags: [react, stale-closure, unicode, validation, frontend]
mermaid: true
---

## 들어가며 (Situation)

동물병원 재방문 관리 CRM **돌아올개** 작업 기록이다. 이날 main에 들어간 내 PR은 12개였다(`git log origin/main --author=yang7493` 기준). 오전에는 백엔드, 오후에는 화면 작업이 많았다.

| PR | 한 일 | 이 글에서 |
|------|------|------|
| #626 (#620) | 예약 안내 문자를 reservation 창구로 받아 contact ↔ reservation 순환 끊기 | 따로 쓴 글로 |
| #648 (#638) · #659 (#657) | 연락 저장 잠금 순서로 교착 막기, 같은 집 일괄 저장은 범위 안 형제만 잠그기 | 따로 쓴 글로 |
| #644 (#637) | 생년월일을 첫 방문일보다 뒤로 고치면 400으로 막기 | ③ |
| #658 (#653) | 화면 메모 글자 수를 서버처럼 코드 포인트로 세기 | ② |
| #649 (#640) | 안 쓰는 코드 지우기 · 같은 계산 하나로 | 결과 |
| #681 (#680) | 연락 결과 저장 뒤 패널 닫기, 늦은 응답 처리 | ① (중심) |
| #673 · #676 · #682 | 예약관리 · 미용 화면 이전 · 다음을 화살표로, 설계 문서 맞춤 | 결과 |
| #630 · #631 | 누락 기간 거르기 '전체'를 맨 앞으로, 서비스 이름을 '돌아올개'로 | — |

순환 의존성과 교착은 [도메인 순환 의존성을 끊고 동시 저장 교착을 199회에서 0회로]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-domain-cycle-and-deadlock %}) 글에 정리했으니 여기서는 다시 설명하지 않는다. 이 글은 나머지 중 화면 쪽 문제를 다룬다.

## 문제 상황 (Task)

### 1. 저장하면 패널을 닫기로 했다

연락 대상 화면에서 보호자 줄을 누르면 연락 패널이 열리고, 결과를 저장하면 그동안은 패널이 열린 채로 저장 안내만 보였다. 이날 디자인이 "저장하면 패널을 닫고 목록을 보이게"로 바뀌었다(#680).

닫기 자체는 쉽다. 저장이 끝나면 `setSelected(null)`을 부르면 된다. 문제는 **저장이 비동기**라는 점이다. 직원이 [저장]을 누르고 응답을 기다리는 사이 다른 보호자 줄을 누르거나 패널을 닫을 수 있다. 12/4에 막은 것은 "같은 줄 다시 누르기로 닫기"뿐이었다. 그 상태에서 응답이 늦게 도착해 패널을 닫으면, 그 사이 새로 연 **다른 보호자의 패널과 입력**이 닫혀 버린다.

### 2. 메모 글자 수를 화면과 서버가 다르게 셌다

같은 날 오전 #638에서 서버의 연락 · 방문 메모 길이 검사를 `codePointCount`로 바꿨다. 그런데 화면은 `<textarea maxLength>`와 `memo.length`로 세고 있었다. 둘은 이모지에서 다르게 센다.

### 3. 생년월일을 고치면 500이 날 수 있었다

아이 정보 수정에서 생년월일을 첫 방문일보다 뒤로 고칠 수 있었다. 커밋 주석에 적은 대로, 방문보다 늦은 생년월일이면 접종 예정일 계산이 500으로 끝났다.

## 해결 과정 (Action)

### ① 늦게 도착한 저장 응답

#### 문제가 생기는 순서

`ContactPanel`에는 `key={selected}`가 있어서, 다른 보호자를 고르면 이전 패널은 화면에서 사라지고 새 패널이 만들어진다. 하지만 이전 패널이 시작한 `await saveContact(...)`는 화면에서 사라져도 계속 진행되고, 끝나면 그 패널이 받았던 `onSaved` 콜백을 부른다.

```mermaid
sequenceDiagram
    participant U as 데스크 직원
    participant P as 페이지(Targets)
    participant A as 패널 A(보호자 7)
    participant B as 패널 B(보호자 8)
    participant S as 서버
    U->>A: [저장]
    A->>S: saveContact
    U->>P: 보호자 8 줄 누름
    P->>B: selected=8, 새 패널
    U->>B: 메모 입력 중
    S-->>A: 저장 응답(늦게)
    A->>P: onSaved() (selected=7 때 만든 콜백)
    Note over P: 그대로 setSelected(null) 하면 B가 닫히고 입력이 사라진다
```

여기서 `onSaved`는 보호자 7의 패널을 그릴 때 만든 함수다. 그래서 그 안에서 읽는 `selected`는 **7**이다. 지금 열린 패널이 8이라는 사실을 이 콜백은 모른다. 이렇게 콜백이 만들어질 때의 값을 계속 붙잡고 있는 현상을 흔히 stale closure라고 부른다.

#### 옛 값과 지금 값을 둘 다 쓴다

흥미로운 점은, 이 경우 옛 값이 쓸모없는 게 아니라는 것이다. 콜백이 붙잡고 있는 `selected`(7)는 정확히 **"저장한 보호자"**다. 부족한 것은 **"지금 열린 보호자"**뿐이다. 그래서 지금 값은 렌더마다 갱신하는 `ref`로 따로 읽었다. `useRef`가 돌려주는 객체는 렌더 사이에 같은 객체라, 오래된 콜백 안에서도 최신 값을 볼 수 있다([React 공식 문서 - useRef](https://react.dev/reference/react/useRef)).

| 값 | 어디서 읽나 | 뜻 |
|------|------|------|
| `selected` (클로저) | 콜백이 만들어진 렌더 | 저장한 보호자 |
| `selectedRef.current` | 응답이 도착한 지금 | 지금 열린 보호자 (닫혔으면 `null`) |

닫을지 말지는 순수 함수로 떼어 테스트했다.

실제 코드 — `frontend/src/features/target/lineInfo.ts` ([ad7c4c0](https://github.com/DaDaYikSun/CRM/commit/ad7c4c0941fbec3830dc1fa2083870b03b169eed))

```ts
/**
 * 연락 결과 저장 뒤 패널을 닫는지 (#680). 결과 저장(안내 문구가 있음)이고, 저장한 보호자의 패널이 아직 열려 있을 때만.
 * 저장 응답을 기다리는 사이 다른 보호자 패널을 열었으면 그 패널과 입력을 지킨다 (FR-COM-003, PR #681 리뷰)
 */
export function closesAfterSave(savedMessage: string | undefined, savedGuardianId: number, openGuardianId: number | null): boolean {
  return savedMessage !== undefined && openGuardianId === savedGuardianId;
}
```

실제 코드 — `frontend/src/app/(main)/targets/page.tsx` (ad7c4c0)

```tsx
// 저장 응답이 늦게 와도 지금 열린 패널을 보고 닫을지 정한다: 콜백이 잡은 selected는 옛 값일 수 있다 (PR #681 리뷰)
const selectedRef = useRef(selected);
selectedRef.current = selected;
...
onSaved={(savedMessage) => {
  // 저장 응답이 왔을 때 저장한 보호자의 패널이 아직 열려 있는지. 닫기 전에 읽는다 (PR #681 리뷰)
  const openGuardian = selectedRef.current;
  setReload((n) => n + 1);
  if (savedMessage !== undefined) setToast(savedMessage);
  if (closesAfterSave(savedMessage, selected, openGuardian)) {
    setPanelDirty(false);
    setPanelBusy(false);
    setSelected(null);
  }
  // 그 사이 다른 보호자를 열었거나 패널을 닫았으면 다음 보호자 버튼을 다시 띄우지 않는다 (PR #681 CodeRabbit 리뷰)
  if (openGuardian !== selected) return;
  ...
}}
```

한 가지 짚어 둘 점이 있다. `selectedRef.current = selected`는 렌더 중에 ref를 쓰는 코드인데, [React 공식 문서](https://react.dev/reference/react/useRef)는 초기화 말고는 렌더 중에 `ref.current`를 읽거나 쓰지 말라고 권한다. 지금 코드는 동작하지만, 더 엄격하게 하려면 이 대입을 `useEffect`(또는 `useLayoutEffect`) 안으로 옮기는 방법이 있다.

`savedMessage`가 `undefined`인 경우도 닫지 않는다. 패널은 연락 결과 저장일 때만 안내 문구를 넘기고, 문자 보내기나 같은 저장을 다시 보낸 경우에는 넘기지 않는다. 즉 "패널을 닫는 저장"은 연락 결과 저장 하나로 한정했다.

#### 커밋 세 번에 나눠 고쳤다

PR #681 안의 커밋을 보면 한 번에 끝나지 않았다.

| 커밋 | 내용 |
|------|------|
| `e8a3704` 14:57 | 저장 뒤 패널을 닫고 목록 보이기 |
| `317ee1c` 15:24 | 저장 응답이 늦게 오면 그 사이 연 다른 보호자 패널은 닫지 않기 |
| `26f4ab3` 15:38 | 저장 응답 전에 패널을 바꾸거나 닫았으면 다음 보호자 버튼을 다시 띄우지 않기 |

두 번째 커밋은 패널 닫기만 고쳤고, 세 번째 커밋은 리뷰에서 나온 같은 종류의 문제를 하나 더 막았다. 저장이 끝나면 "다음 보호자 열기" 버튼을 띄우는데, 응답이 도착하기 전에 이미 다른 보호자로 넘어갔다면 그 버튼은 의미가 없다. 그래서 `openGuardian !== selected`면 버튼 계산 전에 돌아간다.

#### 안내 문구는 페이지로 옮겼다

패널을 닫으면 패널 안에 있던 저장 안내(Toast)도 함께 사라진다. 그래서 패널은 안내 문구를 직접 띄우지 않고 `onSaved(savedMessage)`로 넘기고, 페이지가 Toast를 띄우게 바꿨다.

```tsx
- setToast(savedToast(saved.followUp));
- clearAfterSave();
+ // 안내는 부르는 쪽이 패널을 닫으며 띄운다 (#680)
+ clearAfterSave(savedToast(saved.followUp));
```

#### 테스트

| 경우 | `closesAfterSave` |
|------|------|
| 결과 저장, 저장한 보호자(7) 패널이 열려 있음 | 닫는다 |
| 응답 전에 다른 보호자(8) 패널을 엶 | 닫지 않는다 |
| 문자 보내기 · 같은 저장 다시 보냄 (안내 없음) | 닫지 않는다 |
| 이미 닫혀 있음 (`null`) | 닫지 않는다 |

### ② 메모 글자 수: 이모지 하나를 몇 글자로 셀까

#### 원인

정책상 메모는 200자까지다. 서버는 오전에 `memo.codePointCount(0, memo.length())`로 바꿨다. 반면 화면의 두 군데는 UTF-16 코드 유닛으로 센다.

| 세는 곳 | 기준 | `"😀"` |
|------|------|------|
| 서버 `String.codePointCount` | 코드 포인트 | 1 |
| 화면 `memo.length` | UTF-16 코드 유닛 | 2 |
| `<textarea maxLength>` | UTF-16 코드 유닛 ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/maxlength)) | 2 |
| `[...memo].length` | 코드 포인트 | 1 |

이모지 같은 BMP 밖 문자는 UTF-16에서 서로게이트 쌍, 즉 코드 유닛 2개로 표현된다([MDN - String length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length)). 그래서 이모지 150개(코드 유닛 300개) 메모는 서버 기준으로는 150자라 통과인데, 화면은 200자를 넘었다고 보고 저장을 막는다. 테스트 주석에도 이 경우를 남겼다.

#### `maxLength`를 쓰지 않으면 직접 잘라야 한다

`charCount`는 한 줄이다. 문자열을 전개하면 코드 포인트 단위로 나뉜다.

실제 코드 — `frontend/src/lib/utils/text.ts` ([3419d08](https://github.com/DaDaYikSun/CRM/commit/3419d084633a5c488e42f81c149f595c9c6d429b))

```ts
export function charCount(text: string): number {
  return [...text].length;
}
```

어려운 쪽은 입력 제한이었다. `maxLength`를 빼면 브라우저가 대신 잘라 주지 않는다. 처음 커밋(`2f07a0b`)의 `clipChars(text, max)`는 넘으면 **뒷부분**을 잘랐다. 그러면 기존 메모 맨 앞에 글을 붙여 넣었을 때 새 글이 아니라 기존 메모 끝이 잘린다. PR #658 리뷰에서 이 점을 반영했다. 그래서 두 번째 커밋(`ea23f48`)에서 **새로 들어온 부분만** 자르도록 바꿨다. 이전 값과 새 값의 앞뒤 공통 부분을 찾고, 가운데(새로 들어온 부분)만 남는 칸만큼 자른다.

```mermaid
flowchart LR
    A["prev, next를 코드 포인트 배열로"] --> B{"next가 max 이하?"}
    B -->|"예"| Z["next 그대로"]
    B -->|"아니오"| C["앞 공통 길이 head 찾기"]
    C --> D["뒤 공통 길이 tail 찾기"]
    D --> E["room = max - head - tail"]
    E --> F["앞(head) + 가운데 앞 room개 + 뒤(tail)"]
```

실제 코드 — `frontend/src/lib/utils/text.ts` (3419d08)

```ts
/**
 * 입력칸에서 max 글자를 넘으면 새로 들어온 부분만 남는 칸만큼 자른다 (`maxLength` 대신, 코드 포인트 기준).
 * 앞뒤 같은 부분(기존 글)은 그대로 두어, 맨 앞에 붙여 넣어도 기존 메모가 사라지지 않는다 (PR #658 리뷰).
 * shortcut: 잘린 경우 커서가 글 끝으로 간다, 불편하다는 말이 나오면 selectionStart로 커서를 되돌린다.
 */
export function clipChars(prev: string, next: string, max: number): string {
  const b = [...next];
  if (b.length <= max) return next;
  const a = [...prev];
  let head = 0;
  while (head < a.length && head < b.length && a[head] === b[head]) head++;
  let tail = 0;
  while (tail < a.length - head && tail < b.length - head && a[a.length - 1 - tail] === b[b.length - 1 - tail]) tail++;
  const room = Math.max(0, max - head - tail);
  return [...b.slice(0, head), ...b.slice(head, b.length - tail).slice(0, room), ...b.slice(b.length - tail)].join("");
}
```

알고 남긴 한계도 주석에 적었다. 잘렸을 때 커서가 글 끝으로 간다. 지금은 불편하다는 말이 나오면 고치기로 했다.

적용한 곳은 연락 패널, 방문 기록, 기록 수정, 예약 모달의 메모 4곳이다. 저장 가능 여부를 판단하는 규칙 함수 3개(`contactRules`, `visitRules`, `recordEditRules`)도 `memo.length` 대신 `charCount`를 쓰게 바꾸고, 각각 "이모지 200개는 저장 가능, 201개는 불가" 테스트를 더했다.

| `clipChars` 테스트 | 입력 | 결과 |
|------|------|------|
| 끝에 붙임 | `"가"×199` 뒤에 `"😀😀😀"` | `"가"×199 + "😀"` (이모지를 반으로 쪼개지 않음) |
| 맨 앞에 붙임 | `"나"×199` 앞에 `"가"×200` | `"가" + "나"×199` (기존 글 유지) |
| 선택 영역 바꿔 붙임 | `"가"×100 + "나"×100`의 `"나"`를 `"다"×150`으로 | `"가"×100 + "다"×100` |

### ③ 생년월일이 첫 방문일보다 늦으면 400

서버에서 막았다. 생년월일이 바뀌었고, 첫 방문일보다 늦으면 400 검증 오류로 돌려준다. 방문 저장 쪽이 이미 같은 상황을 400으로 막고 있어서 같은 오류 형식을 맞췄다.

실제 코드 — `backend/src/main/java/com/dadayiksun/crm/customer/service/PetProfileService.java` ([eb1591d](https://github.com/DaDaYikSun/CRM/commit/eb1591da3f3f1de4f244978aa173114639ab1c93))

```java
} else if (patch.birthDate() != null && !patch.birthDate().equals(pet.getBirthDate())
        && patch.birthDate().isAfter(firstVisitDate(petId))) {
    // 방문보다 늦은 생년월일은 접종 예정일 계산이 500으로 끝난다. 방문 저장과 같은 400 (#637, K17: visit 조회만)
    // 같은 날짜는 '추정' 떼기라 막지 않는다 (PR #644 리뷰)
    errors.add(invalid("birthDate"));
}
...
/** 방문이 없으면 LocalDate.MAX (막을 것이 없다). */
private LocalDate firstVisitDate(Long petId) {
    LocalDate first = jdbc.queryForObject("SELECT MIN(visit_date) FROM visit WHERE pet_id = ?", LocalDate.class, petId);
    return first == null ? LocalDate.MAX : first;
}
```

여기서도 리뷰로 한 번 고쳤다. 기존 데이터 중에는 이미 첫 방문일보다 늦은 "추정" 생년월일이 있을 수 있다. 직원이 날짜는 그대로 두고 "추정" 표시만 떼려고 저장해도 처음 버전은 이를 막았다. 그래서 `!patch.birthDate().equals(pet.getBirthDate())` 조건을 더해, **날짜가 실제로 바뀔 때만** 검사하도록 했다. 테스트도 두 개 더했다.

| 테스트 | 결과 |
|------|------|
| 첫 방문 2026-03-01인데 생년월일을 2026-04-01로 | `birthDate` 칸 400, 이름 · 생년월일 그대로, 이벤트 없음 |
| 같은 날 2026-03-01로 | 저장됨 |
| 같은 생년월일로 추정만 뗌 (첫 방문이 더 이름) | 저장됨, `birthDateEstimated = false` |

## 결과 (Result)

| 항목 | 전 | 후 |
|------|------|------|
| 저장 응답 전에 다른 보호자 패널을 열면 | 그 패널을 닫을 수 있었음 | 저장한 보호자 패널일 때만 닫음 (테스트 4개) |
| 저장 안내 위치 | 패널 안 (닫으면 사라짐) | 페이지 Toast |
| 이모지만 쓴 메모 | 화면은 100개(코드 유닛 200)까지 | 서버와 같이 200개까지 |
| 메모 초과 입력 | `maxLength`가 뒤를 자름 | 새로 들어온 부분만 자름 |
| 생년월일 > 첫 방문일 | 접종 예정일 계산 500 | 400 `birthDate` 칸 오류 |
| #640 정리 | — | 18개 파일, 206줄 삭제 · 42줄 추가 |

#640은 리팩터링이다. 프론트에서 안 쓰는 함수 7개(`getGrooming`, `searchPets`, `groomingBadge` 등)와 백엔드의 안 쓰는 메서드 · 생성자를 지우고, 'HH:mm' ↔ 분 계산과 `weekOf`처럼 여러 곳에 있던 같은 계산을 한 곳으로 모았다. 오후의 #672 · #675는 예약관리와 미용 화면의 [이전] · [다음] 글자 버튼을 화살표 아이콘으로 바꾼 것이다. 아이콘만 보이지만 `aria-label="이전"`을 남겨 화면 읽기 프로그램에는 이름이 그대로 전달된다.

### 배운 점

- 비동기 콜백에서 상태를 읽을 때는 **"이 값은 언제의 값인가"**를 먼저 따져야 했다. 옛 값이 틀린 값은 아니다. 이번에는 옛 값(저장한 보호자)과 지금 값(열린 보호자)을 둘 다 써야 정답이 나왔다.
- "글자 수"는 하나의 숫자가 아니다. 서버와 화면이 같은 규칙을 지키려면 세는 단위까지 맞춰야 한다. 브라우저 기본 기능(`maxLength`)도 그 단위가 다르면 쓸 수 없다.
- 검증을 더할 때는 기존 데이터가 그 검증을 이미 어기고 있을 수 있다. "바뀔 때만 검사한다"는 조건이 없으면 기존 데이터를 가진 사용자가 아무것도 저장하지 못한다.

## 더 학습하면 좋은 개념

- **Stale closure와 React의 렌더 스냅샷** — 각 렌더의 props · state는 그 렌더에 고정된다. 비동기 콜백, 타이머, 이벤트 핸들러에서 같은 문제가 반복된다.
- **요청 경쟁 상태(race condition)와 `AbortController`** — 응답을 무시하는 대신 요청 자체를 취소하는 방법이다. 저장처럼 서버에 반영되는 요청에는 취소보다 "응답을 어떻게 다룰지"가 더 중요하다는 점도 함께 비교해 보면 좋다.
- **유니코드 코드 포인트와 서로게이트 쌍** — JS의 `length`와 Java의 `length()`는 둘 다 UTF-16 코드 유닛을 센다. 왜 그런지 알면 다른 언어에서도 같은 함정을 피할 수 있다.
- **자소 클러스터와 `Intl.Segmenter`** — 국기 이모지나 피부색 이모지는 코드 포인트로도 여러 개다. 사용자가 보는 "한 글자"를 세려면 한 단계 더 가야 한다.
- **멱등 키(Idempotency Key)** — 연락 패널은 재시도 때 같은 키를 다시 보낸다. 늦은 응답, 재시도, 중복 저장을 함께 다루는 방법이다.

## 참고 자료

- [React 공식 문서 - useRef](https://react.dev/reference/react/useRef)
- [React 공식 문서 - Synchronizing with Effects (race conditions)](https://react.dev/learn/synchronizing-with-effects)
- [MDN - HTML maxlength attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/maxlength)
- [MDN - String: length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length)
- [MDN - Intl.Segmenter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter)
- [MDN - AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [Java 21 API - String (codePointCount)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [저장 뒤 패널 닫기 · 늦은 응답 PR #681 (ad7c4c0)](https://github.com/DaDaYikSun/CRM/commit/ad7c4c0941fbec3830dc1fa2083870b03b169eed)
- [메모 코드 포인트 PR #658 (3419d08)](https://github.com/DaDaYikSun/CRM/commit/3419d084633a5c488e42f81c149f595c9c6d429b)
- [생년월일 검사 PR #644 (eb1591d)](https://github.com/DaDaYikSun/CRM/commit/eb1591da3f3f1de4f244978aa173114639ab1c93)
