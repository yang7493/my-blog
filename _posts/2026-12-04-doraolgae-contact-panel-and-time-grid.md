---
layout: post
title: "돌아올개 개발 일지 12/4: 연락 패널이 자리를 옮겨도 입력이 남게 하고, 겹친 예약을 시간 격자에 놓기"
date: 2026-12-04 18:00:00 +0900
categories: [개발 일지]
tags: [react, css-grid, nextjs, calendar, frontend]
mermaid: true
---

## 들어가며 (Situation)

동물병원 재방문 관리 CRM **돌아올개**를 팀 다다익선이 만들고 있다. 이날은 화면 다듬기가 많은 날이었다. main에 들어간 내 PR은 13개였고(`git log origin/main --author=yang7493` 기준), 대부분 `design:` 커밋이다.

| PR | 한 일 |
|------|------|
| #536 · #562 | 연락 대상 화면(S-03)의 연락 패널 자리 옮기기 (이 글의 중심) |
| #609 | 주간 예약을 시간 격자 캘린더로, 보기 · 서비스 선택을 밑줄 탭으로 |
| #614 | 대시보드 누락 위험 아이 목록을 20마리에서 10마리로 |
| #611 | 선택 버튼 · 탭의 알약 모양을 둥근 사각형으로 |
| #557 · #558 · #589 | 관리자 설정 B-02 · B-03을 탭으로 나누기 |
| #596 | 대시보드 카드를 오늘 연락 대상 · 누락 · 오늘 예약 3개로 |
| #588 · #594 · #565 · #563 | 사이드바와 검색 바 잇기, 리포트 워터마크, 이름 누르면 상세로, 정책 문구 |

이 중 두 가지를 기록한다. 하나는 **연락 패널을 옮기다가 입력이 사라질 뻔한 문제**, 다른 하나는 **겹치는 예약을 시간 격자에 놓는 계산**이다.

## 문제 상황 (Task)

### 1. 연락 패널의 자리가 하루에 세 번 바뀌었다

연락 대상 화면은 왼쪽에 보호자 줄 목록이 있고, 줄을 누르면 연락 패널(S-04)이 펼쳐진다. 데스크 직원은 이 패널에 통화 결과, 다음 연락일, 메모를 입력한다. 이 패널 자리를 두고 디자인 결정이 이날 여러 번 바뀌었다.

| 시각(커밋) | 패널 자리 |
|------|------|
| 이전 | 목록 오른쪽의 별도 카드 (그림자, sticky) |
| 09:21 `2d1665e` | 누른 줄 바로 아래 펼침 |
| 09:31 `a2e9340` | 넓은 화면은 목록 오른쪽, **누른 줄 높이**에서 펼침. 좁은 화면은 줄 아래 |
| 10:52 `0963a1e` (#560) | 넓은 화면은 목록 **맨 위**에서 펼치고 스크롤해도 보이게 |

자리는 바뀌어도 지켜야 하는 제약이 있었다. 패널에는 **아직 저장하지 않은 입력**이 들어 있다. 화면 폭이 바뀌거나, 고른 줄이 목록에서 빠지거나(다른 탭 · 다음 쪽 · 재조회 실패), 패널 자리가 바뀌어도 입력이 사라지면 안 된다. 직원이 통화하면서 적은 메모가 날아가면 다시 물어볼 방법이 없다.

### 2. 겹치는 예약을 주간 화면에 그려야 했다

주간 예약 화면은 원래 요일별 카드에 예약을 세로로 나열했다. 이것을 구글 캘린더처럼 **세로축이 시각인 격자**로 바꾸기로 했다. 그런데 미용 예약은 2시간짜리도 있고, 접종은 30분 단위라 같은 시각에 여러 예약이 겹친다. 겹친 예약을 어떻게 놓을지 정해야 했다.

## 해결 과정 (Action)

### ① 연락 패널: 줄 높이를 재는 훅을 만들었다가 지웠다

#### 첫 시도: 줄 위치를 JS로 재서 패널을 내렸다

09:31 커밋에서 "누른 줄 높이에서 오른쪽에 펼치기"를 처음 구현할 때는 `useRowAnchor`라는 훅을 만들었다. 목록 맨 위에서 고른 줄까지의 거리를 `getBoundingClientRect()`로 재고, 화면 폭은 `matchMedia`로, 줄 높이 변화는 `ResizeObserver`로 감시하는 방식이다.

실제 코드 — `frontend/src/lib/hooks/useRowAnchor.ts` (a2e9340에서 추가, 93058c6에서 삭제)

```ts
export function useRowAnchor<T extends HTMLElement>(rowId: string | null) {
  const listRef = useRef<T>(null);
  const [wide, setWide] = useState(false);
  const [top, setTop] = useState(0);

  useLayoutEffect(() => {
    const mq = window.matchMedia(WIDE);
    const update = () => {
      setWide(mq.matches);
      const list = listRef.current;
      const row = rowId ? document.getElementById(rowId) : null;
      setTop(list && row ? Math.round(row.getBoundingClientRect().top - list.getBoundingClientRect().top) : 0);
    };
    update();
    mq.addEventListener("change", update);
    const ro = new ResizeObserver(update);
    if (listRef.current) ro.observe(listRef.current);
    return () => {
      mq.removeEventListener("change", update);
      ro.disconnect();
    };
  });

  return { listRef, wide, top };
}
```

그리고 화면에서는 `wide` 값에 따라 패널을 **서로 다른 JSX 위치**에 그렸다.

실제 코드 — `frontend/src/app/(main)/targets/page.tsx` (93058c6 이전)

{% raw %}
```tsx
{/* 고른 보호자가 지금 목록에 없을 때는 목록 위에 펼친다 */}
{selected !== null && !inList && panel}
...
<div className={side ? contactStyles.side : undefined}>
  <div ref={listRef} className={styles.list}>
    {loaded.result.items.map((line) => (
      <Fragment key={line.guardianId}>
        <TargetRow ... />
        {!side && line.guardianId === selected && panel}
      </Fragment>
    ))}
  </div>
  {side && <div style={{ marginTop: top }}>{panel}</div>}
</div>
```
{% endraw %}

#### 리뷰에서 걸린 것: 자리가 바뀌면 패널이 새로 만들어진다

PR #536에 CodeRabbit 리뷰가 달렸고, 그 내용을 반영한 커밋 메시지가 "패널 자리가 바뀌어도 입력 유지"다. 위 코드에서 `panel`은 같은 변수지만 화면에 놓이는 자리는 세 군데다.

- 목록 위 (`!inList`)
- 줄 사이의 `Fragment` 안 (`!side`)
- 오른쪽 칸 `div` 안 (`side`)

React는 **트리에서 같은 자리에 있는 같은 컴포넌트**일 때만 state를 이어 준다([React 공식 문서 - Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)). 부모가 다르면 같은 `ContactPanel`이라도 예전 것을 버리고 새로 만든다. 그러니 화면 폭이 1025px 경계를 넘거나, 저장 뒤 목록을 다시 불러와 고른 줄이 목록에서 빠지면 패널의 입력이 통째로 사라진다.

```mermaid
flowchart TD
    A["연락 패널에 메모 입력 중"] --> B{"자리를 바꾸는 일이 생김"}
    B -->|"화면 폭이 1025px 경계를 넘음"| C["side 값이 바뀜"]
    B -->|"고른 줄이 목록에서 빠짐"| D["inList 값이 바뀜"]
    C --> E["panel이 다른 부모 아래에 그려짐"]
    D --> E
    E --> F["React가 ContactPanel을 새로 만듦"]
    F --> G["입력한 메모 · 결과 사라짐"]
```

재미있는 점은, 이 패널에는 일부러 `key={selected}`를 주고 있었다는 것이다. 보호자가 바뀌면 이전 보호자의 입력이나 늦게 끝난 저장이 섞이지 않게 **일부러 새로 만들기 위해서**다. 즉 "보호자가 바뀔 때는 새로 만들고, 자리만 바뀔 때는 유지한다"가 원하는 동작인데, 자리 이동이 의도치 않게 첫 번째 경우처럼 동작하고 있었다.

| 상황 | 원하는 동작 | 수정 전 |
|------|------|------|
| 다른 보호자 줄을 누름 | 새로 만든다 (`key` 변경) | 새로 만든다 |
| 화면 폭 변경 · 줄이 목록에서 빠짐 | 유지한다 | **새로 만든다** |

#### 해결: 한 판에 그리고 자리는 CSS로만 옮긴다

해결 방향은 JSX 트리 모양을 고정하는 것이다. 줄과 패널을 **하나의 부모(판)** 안에 그리고, 패널은 늘 그 판의 마지막 자식으로 둔다. 자리를 옮기는 일은 React가 아니라 CSS가 한다.

- 넓은 화면: CSS Grid. 줄은 1열, 패널은 2열에서 `grid-row`로 고른 줄부터 끝까지 걸친다.
- 좁은 화면: 한 줄로 쌓되 flex `order`로 패널을 고른 줄 바로 다음에 끼운다. 줄은 `order: i * 2`, 패널은 `order: selIdx * 2 + 1`.
- 고른 줄이 목록에 없으면 `order: -1`로 맨 위.

실제 코드 — `frontend/src/app/(main)/targets/page.tsx` ([93058c6](https://github.com/DaDaYikSun/CRM/commit/93058c6ab81afef3c6783f3931232c69e711fbe4))

{% raw %}
```tsx
const rows = loaded?.kind === "targets" && hasRows ? loaded.result.items : [];
const selIdx = rows.findIndex((l) => l.guardianId === selected);
...
{(rows.length > 0 || panel) && (
  <div
    className={`${styles.list} ${contactStyles.board} ${selIdx >= 0 ? contactStyles.attached : ""}`}
    style={{ "--rows": rows.length } as CSSProperties}
  >
    {rows.map((line, i) => (
      <div key={line.guardianId} style={{ gridRow: i + 1, order: i * 2 }}>
        <TargetRow ... />
      </div>
    ))}
    {panel && (
      <div
        className={contactStyles.slot}
        style={selIdx >= 0 ? { gridRow: `${selIdx + 1} / -1`, order: selIdx * 2 + 1 } : { order: -1 }}
      >
        {panel}
      </div>
    )}
  </div>
)}
```
{% endraw %}

실제 코드 — `frontend/src/features/contact/contact.module.css` (93058c6)

```css
@media (min-width: 1025px) {
  .attached {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(340px, 440px);
    grid-template-rows: repeat(var(--rows), auto) 1fr;
  }

  .attached > * {
    grid-column: 1;
  }

  .attached > .slot {
    grid-column: 2;
    align-self: start;
  }
}
```

`grid-template-rows`의 마지막 `1fr` 줄이 핵심이다. 패널이 목록보다 길 때 남는 높이를 이 줄이 받아서, 위쪽 줄들이 패널 높이에 맞춰 늘어나지 않는다. 이 변경으로 `useRowAnchor` 훅(36줄)은 통째로 지웠다. 줄 위치를 JS로 잴 필요가 없어졌기 때문이다.

`order`는 화면에 보이는 순서만 바꾸고 DOM 순서는 그대로 둔다([MDN - order](https://developer.mozilla.org/en-US/docs/Web/CSS/order)). 이 구조에서는 패널이 DOM상 늘 맨 끝이라, 키보드로 이동할 때의 순서가 눈에 보이는 순서와 다를 수 있다. 같은 커밋 제목에 "펼친 줄 포커스 · 닫은 줄 다시 안 열기"가 함께 들어 있는 것도 이 리뷰에서 포커스와 열고 닫기 동작을 같이 정리했기 때문이다.

#### 하나 더: 저장 중에는 줄 다시 누르기로 닫지 않는다

같은 리뷰에서 하나가 더 나왔다. 펼친 줄을 다시 누르면 패널이 닫히는데, 저장 요청이 진행 중일 때 닫히면 결과 안내와 재시도에 쓰는 멱등 키가 사라진다. 그래서 패널이 "지금 바쁜지"를 부모에게 알리게 했다.

실제 코드 — `frontend/src/features/contact/ContactPanel.tsx` ([8f16ab4](https://github.com/DaDaYikSun/CRM/commit/8f16ab4dc94a9e45b8a724e749f2f5d1aec42519))

```tsx
const busy = saving || smsSending;
useEffect(() => {
  onBusyChange?.(busy);
}, [busy, onBusyChange]);
```

실제 코드 — `frontend/src/app/(main)/targets/page.tsx` (8f16ab4)

```tsx
onClick={() =>
  line.guardianId === selected
    ? !panelBusy && select(null) // 저장 · 문자 보내기 중에는 줄 다시 누르기로 닫지 않는다
    : select(line.guardianId)
}
```

이때 막은 것은 "같은 줄 다시 누르기"뿐이었다. 저장 중에 **다른 보호자**를 여는 경우는 3일 뒤(12/7) 저장 응답이 늦게 도착하는 문제로 다시 돌아왔다.

#### 오전 늦게: 자리를 맨 위로 바꿨지만 판 구조는 그대로 썼다

10:52에 디자인이 "목록 맨 위에서 펼치고 스크롤해도 보이게"로 다시 바뀌었다(#560). 판 구조 덕분에 바꿀 곳은 한 줄이었다. `gridRow`의 시작을 고른 줄이 아니라 첫 줄로 바꾸고, CSS에 `position: sticky`를 더했다.

실제 코드 — [e13f0cb](https://github.com/DaDaYikSun/CRM/commit/e13f0cbfc083a95902f93b5abf57eda9097aadeb) (#560, PR #562)

```tsx
- style={selIdx >= 0 ? { gridRow: `${selIdx + 1} / -1`, order: selIdx * 2 + 1 } : { order: -1 }}
+ style={selIdx >= 0 ? { gridRow: "1 / -1", order: selIdx * 2 + 1 } : { order: -1 }}
```

```css
@media (min-width: 1025px) {
  .slot {
    position: sticky;
    top: var(--topbar-height);
    max-height: calc(100vh - var(--topbar-height));
    overflow-y: auto;
  }
}
```

처음에는 sticky 규칙을 `.attached > .slot`에만 걸었다. 그러면 고른 줄이 목록에 없어 패널이 맨 위에 펼쳐질 때(`.attached`가 없을 때)는 sticky가 적용되지 않는다. PR #562 리뷰에서 이 점이 나와, 규칙을 넓은 화면의 `.slot` 전체로 옮겼다(`fb0e88e`).

### ② 주간 시간 격자: 겹친 예약을 줄(lane)에 나눠 놓기

#### 배치 규칙

시간 격자에서 예약 카드는 `top`(시작 시각)과 `height`(걸리는 시간)로 자리를 잡는다. 한 시간을 96px로 정했는데, 30분 칸이 48px이라 두 칸이 들어가기 때문이다(`HOUR_PX = 96`).

겹치는 예약은 다음 규칙으로 놓았다.

1. 시작이 빠른 순, 같으면 **긴 예약 먼저** 정렬한다.
2. 시간이 이어서 겹치는 예약들을 한 **묶음(group)**으로 본다. 끝 시각 = 다음 시작 시각이면 겹치지 않는다.
3. 묶음 안에서는 왼쪽 줄(lane)부터 비어 있는 줄에 넣는다. 빈 줄이 없으면 줄을 하나 늘린다.
4. 묶음이 닫힐 때, 그 묶음의 모든 예약에 같은 줄 수(`lanes`)를 적어 폭을 같게 한다.

```mermaid
flowchart TD
    S["예약을 시작순 · 긴 것 먼저 정렬"] --> L{"다음 예약 시작 >= 묶음 끝?"}
    L -->|"예"| C["지금 묶음 닫기: 모두에 lanes 기록"]
    C --> P
    L -->|"아니오"| P{"끝난 줄(laneEnd <= start) 있음?"}
    P -->|"있음"| R["그 줄을 다시 씀"]
    P -->|"없음"| N["새 줄 추가"]
    R --> U["묶음 끝 = max(묶음 끝, 이 예약 끝)"]
    N --> U
    U --> L
```

실제 코드 — `frontend/src/features/reservation/reservationView.ts` ([b0a9355](https://github.com/DaDaYikSun/CRM/commit/b0a9355bc33f50eecaf5b3b0c56b1106bd6e69c1))

```ts
export function placeDay(lines: ReservationLine[], rangeStart: number): PlacedLine[] {
  const sorted = [...lines].sort((a, b) => minutesOf(a.startTime) - minutesOf(b.startTime) || minutesOf(b.endTime) - minutesOf(a.endTime));
  const placed: PlacedLine[] = [];
  let group: PlacedLine[] = [];
  let laneEnds: number[] = []; // 줄마다 마지막 예약의 끝 분
  let groupEnd = -1;
  let groupNo = 0;
  const close = () => {
    for (const p of group) p.lanes = laneEnds.length;
    placed.push(...group);
    group = [];
    groupNo++;
    laneEnds = [];
  };
  for (const line of sorted) {
    const start = minutesOf(line.startTime);
    const end = Math.max(minutesOf(line.endTime), start + 1);
    if (start >= groupEnd && group.length) close();
    let lane = laneEnds.findIndex((e) => e <= start);
    if (lane < 0) lane = laneEnds.push(end) - 1;
    else laneEnds[lane] = end;
    group.push({ line, top: start - rangeStart, height: end - start, lane, lanes: 0, group: groupNo });
    groupEnd = Math.max(groupEnd, end);
  }
  if (group.length) close();
  return placed;
}
```

`end`를 `start + 1` 이상으로 잡은 것은 시작과 끝이 같은 잘못된 데이터가 와도 높이 0짜리 카드가 생기지 않게 하려는 것이다.

#### 테스트로 고정한 경우

이 계산은 화면 없이 테스트할 수 있어서 vitest로 세 가지 경우를 고정했다.

| 테스트 | 입력 | 기대 |
|------|------|------|
| 겹치지 않음 | 10:00~10:30, 10:30~11:00 | 둘 다 0번 줄, 줄 수 1 |
| 겹침 · 빈 줄 재사용 | 10:00~12:00(미용 2시간), 10:00~10:30, 10:30~11:00, 13:00~13:30 | 앞 셋은 한 묶음 · 줄 수 2, 2번과 3번은 같은 두 번째 줄, 13시는 다음 묶음 |
| 세로 범위 | 영업 10:00~19:00, 예약 09:30 · 19:20 끝 | 격자를 09:00~20:00으로 정시까지 넓힘 |

세 번째 테스트는 `gridRange`에 대한 것이다. 영업시간을 바꾸기 전에 잡힌 예약은 지금 영업시간 밖에 있을 수 있는데, 이것도 보여야 한다는 정책(POL-RSV-023)이 있어서 격자 세로 범위를 예약까지 넓히고 정시로 맞췄다.

#### 화면에서는 묶음의 맨 앞 하나만

계산은 줄을 나눠 놓았지만, 주간 화면은 요일 칸이 좁아 두세 줄로 쪼개면 글자가 안 보인다. 그래서 화면에서는 묶음의 맨 앞(가장 이르고 긴 예약) 카드 하나만 격자에 놓고, 나머지는 "외 N건" 칩으로 접었다. 칩을 누르면 시간표 **아래**에 그 묶음 전체를 넓게 펼친다. 시간표 안에서 펼치면 다른 시각 칸을 가리기 때문이다. 칸이 더 좁으면 CSS 컨테이너 쿼리로 "외 N건" 대신 "+N"만 보인다.

보기(일간 · 주간)와 서비스(전체 · 접종 · 미용) 선택은 B-03 설정 화면처럼 밑줄 탭 모양으로 바꿨다. 새 컴포넌트를 만들지 않고 기존 `SegmentedControl`에 `variant="underline"`만 더했다. 방향키 이동과 `role="radio"` 같은 접근성 동작은 원래 컴포넌트 것을 그대로 쓴다.

### ③ 작은 것들

- **누락 위험 아이 10마리 (#612)**: 대시보드 목록 상한 상수 `AT_RISK_LIST_LIMIT`를 20에서 10으로 바꿨다. 테스트가 숫자 `20`을 직접 쓰고 있어서, 상수를 참조하도록 함께 고쳤다. 전체 수(`total`)는 목록 상한과 따로 준다.
- **알약 → 둥근 사각형 (#610)**: CSS 파일 3개의 `border-radius: var(--radius-pill)`을 `--radius-6` · `--radius-10`으로 바꿨다. 디자인 토큰을 쓰고 있어서 7줄 변경으로 끝났다.
- **리포트 워터마크 (#593)**: 사이드바용 마크는 선이 흰색이라 흰 종이에서 보이지 않았다. 청록 선 마크로 바꾸고 크기 · 진하기를 60mm · 7%에서 110mm · 12%로 조정했다.

## 결과 (Result)

| 항목 | 전 | 후 |
|------|------|------|
| 연락 패널이 놓이는 JSX 자리 | 3곳 (목록 위 · 줄 사이 · 오른쪽 칸) | 1곳 (판의 마지막 자식) |
| 패널 위치 계산 | JS 훅 `useRowAnchor` (36줄, `ResizeObserver` · `matchMedia`) | CSS `grid-row` · `order` · `sticky`, 훅 삭제 |
| 디자인 변경(#560) 반영 | — | TSX 1줄 + CSS 규칙 추가 |
| 주간 예약 | 요일별 카드에 세로 나열 | 시간 격자, 겹침 묶음은 "외 N건" |
| 대시보드 누락 위험 목록 | 20마리 | 10마리 |
| 이날 main에 들어간 PR | — | 13개 |

### 배운 점

- 화면에서 "같은 컴포넌트"라도 React가 보는 것은 **트리 속 자리**다. 반응형 레이아웃을 조건부 JSX로 나누면 자리 이동이 곧 다시 만들기가 될 수 있다. 상태를 지켜야 하는 컴포넌트라면 트리 모양은 고정하고 배치는 CSS에 맡기는 편이 안전했다.
- JS로 위치를 재는 훅은 그 자체로 잘 동작했지만, 디자인이 한 번 더 바뀌자 CSS 한 줄로 끝났다. 위치 계산을 브라우저 레이아웃 엔진에 맡기면 바꿀 곳도 적어진다.
- 겹침 배치처럼 화면과 무관한 계산은 순수 함수로 떼어 두니 테스트 세 개로 규칙을 고정할 수 있었다.

## 더 학습하면 좋은 개념

- **React reconciliation과 `key`** — state가 언제 유지되고 언제 초기화되는지 결정하는 규칙이다. 이번 문제의 원인이 여기에 있었다.
- **CSS Grid의 명시적 배치 (`grid-row`, `grid-template-rows`)** — JS로 좌표를 계산하던 일을 레이아웃 엔진에 넘길 수 있다.
- **flex `order`와 접근성** — 시각 순서와 DOM 순서가 달라질 때 키보드 · 스크린리더 사용자에게 어떤 일이 생기는지 알아 두어야 한다.
- **구간 분할(interval partitioning) 문제** — 겹치는 구간을 최소 개수의 줄에 나누는 고전 알고리즘이다. 캘린더 배치 코드가 이 문제의 변형이다.
- **CSS 컨테이너 쿼리** — 화면 폭이 아니라 칸 폭에 따라 "외 N건"과 "+N"을 바꾼 방식이다.

## 참고 자료

- [React 공식 문서 - Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [MDN - grid-row](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-row)
- [MDN - order](https://developer.mozilla.org/en-US/docs/Web/CSS/order)
- [MDN - position (sticky)](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [MDN - ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)
- [MDN - CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [WAI-ARIA APG - Radio Group Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/radio/)
- [연락 패널 판 구조 커밋 (93058c6)](https://github.com/DaDaYikSun/CRM/commit/93058c6ab81afef3c6783f3931232c69e711fbe4)
- [주간 시간 격자 PR #609 (b0a9355)](https://github.com/DaDaYikSun/CRM/commit/b0a9355bc33f50eecaf5b3b0c56b1106bd6e69c1)
- [누락 위험 10마리 PR #614 (fc8ed54)](https://github.com/DaDaYikSun/CRM/commit/fc8ed54d415d72b20cc3af132abc010243415aa8)
