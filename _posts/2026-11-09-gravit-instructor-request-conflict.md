---
layout: post
title: "강사가 답할 수 없는 '강사에게 요청'을 409로 막기: 상태 · 지정 강사 검사 순서 정하기"
date: 2026-11-09 18:00:00 +0900
categories: [개발 일지]
tags: [spring-boot, jpa, rest-api, react]
mermaid: true
---

## 들어가며 (Situation)

MODULE 2 팀 프로젝트 **GRAVIT**(Spring Boot + React 3D 학습 플랫폼) 7일 차 기록이다. 프로젝트 전체 그림은 [GRAVIT 산출물 글]({{ site.baseurl }}{% post_url 2026-11-13-gravit-showcase %})에 있다.

이날 내 커밋은 5개였다.

| 시각 | 커밋 | 내용 |
|------|------|------|
| 09:07 | [d8247be](https://github.com/SamdoRyu/GRAVIT/commit/d8247be) | 사무실 열기는 GitHub 계정만, 로그인 때 이전 GitHub 토큰 지우기 (#250) |
| 09:46 | [dc6968a](https://github.com/SamdoRyu/GRAVIT/commit/dc6968a) | PR 커밋 저장 · 팀원별 커밋 읽기 (#261) |
| 12:19 | [a865ae6](https://github.com/SamdoRyu/GRAVIT/commit/a865ae6) | 강사 요청 상태 · 강사 없음 409, 요청함 제외 (#272) |
| 13:40 | [0177c7b](https://github.com/SamdoRyu/GRAVIT/commit/0177c7b) | 컨벤션 라이브러리 목록 카드 테두리 잘림 (#280) |
| 17:18 | [b2fe2e2](https://github.com/SamdoRyu/GRAVIT/commit/b2fe2e2) | 강사 라코 우주선 · 새 강사 답변 빨간 점 (#290) |

아침의 #250(남은 GitHub 토큰 문제)은 [사무실 인가 글]({{ site.baseurl }}{% post_url 2026-11-12-gravit-workspace-authorization %})의 "디버깅 ①"에 원인과 수정을 자세히 적어 두었으므로 여기서는 다루지 않는다. 이 글의 중심은 #272, **"강사에게 요청" 버튼이 받아 주면 안 되는 요청**을 막은 일이다.

## 문제 상황 (Task)

GRAVIT의 도움 요청은 팀원이 막힌 점을 올리고 팀원 · 강사가 코멘트로 답하는 게시판이다. 요청자는 글마다 **"강사에게 요청"**을 켤 수 있고, 켜진 글은 강사의 **요청함**에 들어간다.

수정 전 `requestInstructor`의 주석은 이랬다.

> 계약에 상태 조건이 없어 어느 상태에서든 켤 수 있고, 이미 켜져 있으면 그대로(처음 시각 유지)다.

검사는 "대상이 있는가(404) → 요청자인가(403)" 두 가지뿐이었다. 그래서 다음 경우가 모두 성공(200)으로 끝났다.

| 경우 | 수정 전 | 왜 문제인가 |
|------|------|------|
| 해결(`resolved`) · 종료(`ended`)된 글에 요청 | 켜짐 | 닫힌 글은 코멘트를 받지 않는다. 강사가 와도 답을 달 수 없다 |
| 사무실에 지정된 강사가 0명 | 켜짐 | 요청이 아무의 요청함에도 들어가지 않는다 |
| 답 없이 닫힌 글 | 요청함에 계속 남음 | 강사가 열어도 답할 수 없는 글이 쌓인다 |

제약도 있었다.

- **시연 사무실**은 지정 행 없이 심사용 강사 계정이 강사 역할을 한다. 지정 행만 보면 시연 사무실에서는 늘 409가 난다.
- 화면(mock 데이터 소스 포함)과 서버가 같은 규칙으로 버튼을 보이고 막아야 한다.

## 해결 과정 (Action)

### 1. 검사 순서부터 정했다

같은 요청이 여러 조건에 동시에 걸릴 수 있으므로 **어느 검사가 먼저인지**를 먼저 정했다. 커밋 메시지에 적은 순서는 "대상 → 요청자 → 상태 → 이미 켜짐이면 그대로 → 지정된 강사 없음"이다.

```mermaid
flowchart TD
    A["POST 강사에게 요청"] --> B{"대상 도움 요청이 있는가"}
    B -->|아니오| E404["404 not_found"]
    B -->|예| C{"요청자 본인인가"}
    C -->|아니오| E403["403 forbidden_role"]
    C -->|예| D{"상태가 open / discussing / on_agenda 인가"}
    D -->|아니오| E409a["409 conflict (닫힌 글)"]
    D -->|예| F{"이미 켜져 있는가"}
    F -->|예| OK1["200 그대로 (처음 시각 유지, 알림 없음)"]
    F -->|아니오| G{"시연 사무실이거나 지정된 강사가 있는가"}
    G -->|아니오| E409b["409 conflict (강사 없음)"]
    G -->|예| OK2["200 켜짐 + 변경 알림"]
```

순서를 이렇게 둔 이유는 각 검사가 무엇을 지키는지에서 나온다.

| 순서 | 검사 | 이 자리에 둔 이유 |
|------|------|------|
| 3 | 상태 | 닫힌 글은 **이미 켜져 있어도** 409다. "이미 켜짐" 검사보다 앞에 있어야 닫힌 글이 200으로 새지 않는다 |
| 4 | 이미 켜짐 | 이미 켜진 글은 강사 지정 여부를 보지 않는다. 켠 뒤에 강사 지정이 풀려도 같은 요청을 다시 보내면 200이다 |
| 5 | 지정된 강사 | **새로 켤 때만** 본다. 이미 켜진 글까지 막으면 같은 요청이 언제 보내느냐에 따라 200과 409로 갈린다 |

요청자 검사가 상태 검사보다 앞이라, 다른 팀원은 닫힌 글이어도 409가 아니라 403을 받는다. 이 순서는 단위 테스트(`nonRequesterIsForbiddenBeforeTheStatusCheck`)로 고정했다.

### 2. 서버: 상태와 지정 강사 검사를 넣었다

**실제 코드** — `backend/src/main/java/com/samdoryu/backend/help/service/HelpRequestService.java`

```java
@Transactional
public HelpRequestSummary requestInstructor(WorkspaceAccess access, Long helpRequestId) {
    // … 대상(404) 조회
    if (!access.isSelf(helpRequest.getRequester().getId())) {
        throw new ApiException(ErrorCode.FORBIDDEN_ROLE);
    }
    if (!helpRequest.getStatus().acceptsComments()) {
        throw new ApiException(ErrorCode.CONFLICT);
    }
    Instant now = Instant.now();
    if (helpRequest.isInstructorRequested()) {
        return HelpRequestSummary.of(helpRequest, now);
    }
    if (helpRequest.getWorkspace().getKind() != WorkspaceKind.DEMO
            && !instructorAssignmentService.hasCurrentInstructor(access.workspaceId())) {
        throw new ApiException(ErrorCode.CONFLICT);
    }
    helpRequest.requestInstructor(now);
    eventHub.publishChangeAfterCommit(access.workspaceId(), SnapshotResource.HELP_REQUESTS);
    return HelpRequestSummary.of(helpRequest, now);
}
```

상태 조건은 새로 만들지 않고 이미 있던 `acceptsComments()`를 그대로 썼다. "강사가 답할 수 있다"는 곧 "코멘트를 받는다"이기 때문이다. 코멘트 작성과 강사 요청이 같은 기준을 보므로 둘이 어긋날 일이 없다.

이미 켜진 글은 `publishChangeAfterCommit`을 부르기 전에 돌아간다. 바뀐 것이 없으니 다른 팀원 화면에 변경 알림도 가지 않는다.

"지정된 강사가 있는가"는 강사 지정 쪽에 메서드를 하나 더했다. 기준은 강사 목록 API(`GET W/instructors`)와 같은 "해제되지 않은 지정 행"이다.

**실제 코드** — `InstructorAssignmentRepository.java`, `InstructorAssignmentService.java`

```java
/** 그 사무실에 현재 지정된 강사가 한 명이라도 있는가 — {@code GET W/instructors}와 같은 기준. */
boolean existsByWorkspaceIdAndUnassignedAtIsNull(Long workspaceId);

@Transactional(readOnly = true)
public boolean hasCurrentInstructor(Long workspaceId) {
    return instructorAssignmentRepository.existsByWorkspaceIdAndUnassignedAtIsNull(workspaceId);
}
```

Spring Data JPA의 파생 쿼리(`existsBy…`)라 JPQL을 따로 쓰지 않았다. 메서드 이름 그대로 "있는가"만 묻는다.

#### 왜 409인가

두 실패 모두 요청 형식은 맞고 권한도 있지만, **지금 자원의 상태** 때문에 받아 줄 수 없는 경우다. 400(형식 오류)이나 403(권한 없음)과 구분되는 코드로 HTTP 명세의 409를 골랐다.

> The 409 (Conflict) status code indicates that the request could not be completed due to a conflict with the current state of the target resource.
> — [RFC 9110 §15.5.10](https://www.rfc-editor.org/rfc/rfc9110#name-409-conflict)

화면은 409를 받으면 둘 중 어느 경우인지 문구로 구분한다(아래 4절).

### 3. 강사 요청함: 답 없이 닫힌 글만 뺐다

요청함에서는 무엇을 뺄지가 문제였다. 닫힌 글을 모두 빼면 **강사가 이미 답한 기록**까지 사라진다. 그래서 "닫혔고, 강사 답변도 없는 글"만 뺐다.

**실제 코드** — `backend/src/main/java/com/samdoryu/backend/instructor/service/InstructorInboxService.java`

```java
// 답 없이 닫힌(resolved · ended) 도움 요청은 강사가 더 답할 수 없어 빼고, 답한 기록은 남긴다(계약 「16」)
helpRequests.stream()
        .filter(help -> help.getStatus().acceptsComments() || helpAnswers.containsKey(help.getId()))
        .forEach(help -> items.add(InboxItem.of(Kind.HELP_REQUEST, help.getWorkspace(), help.getId(),
                help.getRequester().getId(), helpRequestTitle(help.getContent()),
                help.getInstructorRequestedAt(), helpAnswers.get(help.getId()))));
```

`helpAnswers`는 원래 요청함이 "첫 강사 답변 시각"을 보여 주려고 읽던 값이다. 새 쿼리를 더하지 않고 이미 읽은 값으로 걸렀다.

| 글 상태 | 강사 답변 | 요청함 |
|------|------|------|
| open · discussing · on_agenda | 없음 | 보임 (답할 차례) |
| open · discussing · on_agenda | 있음 | 보임 |
| resolved · ended | 있음 | 보임 (답한 기록) |
| resolved · ended | 없음 | **뺌** |

### 4. 화면: 같은 규칙을 한 함수로, 강사 목록은 네 가지 상태로

프런트에는 서버 없이 도는 mock 데이터 소스가 있다. mock과 화면이 각자 조건을 쓰면 서버와 또 어긋나므로, 규칙을 `rules/help.ts`의 함수 하나로 두고 둘 다 이것을 부르게 했다.

**실제 코드** — `frontend/src/data/rules/help.ts`

```ts
export function instructorRequestError(help: Pick<HelpRequestSummary, 'status' | 'instructorRequested'>, hasInstructor: boolean): string | null {
  if (!acceptsComments(help.status)) return HELP_MSG.closedForInstructor
  if (help.instructorRequested) return null
  return hasInstructor ? null : HELP_MSG.noInstructor
}
```

서버와 같은 순서(상태 → 이미 켜짐 → 지정 강사)다. mock은 이 함수가 문구를 돌려주면 `conflict`로 던지고, 화면은 같은 함수로 버튼을 비활성화한다.

화면에서 새로 생긴 고민은 **강사 목록을 읽는 동안**이었다. 버튼을 켤지 정하려면 지정 강사 수를 알아야 하는데, 목록 조회는 비동기다. 그래서 상태를 네 가지로 나눴다.

| 상태 | 버튼 | 안내 문구 |
|------|------|------|
| `loading` | 비활성 (`aria-busy`) | 없음 |
| `none` (0명) | 비활성 | "이 사무실에 지정된 강사가 없어요 — 레포 관리자가 강사를 지정하면 요청할 수 있어요" |
| `some` (1명 이상) | 활성 | 없음 |
| `failed` (조회 실패) | **활성** | "강사 목록을 불러오지 못했어요 — 요청하면 서버가 확인해요" |

조회 실패일 때 버튼을 막지 않은 것이 핵심이다. 컴포넌트 주석에 적은 대로 "버튼은 UX용이고 최종 판정은 서버"다. 목록을 못 읽었다고 막으면 강사가 있는데도 요청을 못 하게 된다. 눌러 보게 두고, 강사가 없으면 서버의 409를 알림으로 보인다.

**실제 코드** — `frontend/src/ui/HelpBoard.tsx` (일부)

```tsx
const needsList = !demo && !summary.instructorRequested && acceptsComments(summary.status)
useEffect(() => {
  if (!needsList) return
  let alive = true
  void useOffice
    .getState()
    .loadInstructors()
    .then((list) => {
      if (alive) setAvailability(list === null ? 'failed' : list.length > 0 ? 'some' : 'none')
    })
  return () => {
    alive = false
  }
}, [needsList])
```

시연 사무실이거나, 이미 켰거나, 닫힌 글이면 목록을 아예 읽지 않는다. `alive` 플래그는 응답이 오기 전에 컴포넌트가 사라지거나 조건이 바뀌면 늦게 온 결과로 상태를 바꾸지 않게 하는 정리(cleanup)다.

### 5. 테스트로 순서를 고정했다

| 테스트 | 확인한 것 |
|------|------|
| `requesterTurnsItOnWhileTheInstructorCanStillAnswer` | open · discussing · on_agenda에서 켜짐 + 변경 알림 |
| `closedHelpRequestIsAConflictEvenIfAlreadyRequested` | resolved · ended는 이미 켜져 있어도 409, 지정 강사 조회 · 알림 없음 |
| `nonRequesterIsForbiddenBeforeTheStatusCheck` | 다른 팀원은 닫힌 글이어도 403 |
| `newRequestWithoutAnAssignedInstructorIsAConflict` | 강사 없이 새로 켜면 409, 그대로 꺼져 있음 |
| `alreadyRequestedStaysAsIsWithoutAnInstructorCheckOrChangeEvent` | 이미 켜진 글은 처음 시각 유지, 강사 조회 · 알림 없음 |
| `demoWorkspaceDoesNotLookAtAssignmentRows` | 시연 사무실은 지정 행을 보지 않음 |
| `helpRequestsClosedWithoutAnAnswerLeaveTheInbox` | 답 없이 닫힌 글은 요청함에서 빠지고, 답한 글 · on_agenda 글은 남음 (통합) |

상태별 경우는 `@ParameterizedTest` + `@EnumSource`로 상태 값을 넘겨 한 메서드로 돌렸다. "알림이 가지 않았다"는 `verifyNoInteractions(instructorAssignmentService, eventHub)`로 확인했다. 검사 순서가 바뀌면 조회가 일어나 이 테스트가 깨진다.

### 6. 같은 날 한 다른 작업

#### PR 커밋을 팀원별로 저장하기 (#261)

스탠드업 "어제 한 일"을 미리 채우려면 **팀원마다 어떤 커밋을 했는지**가 필요했다. 동기화는 이미 PR마다 `GET …/pulls/{n}/commits`를 호출하고 있었지만, 그 응답에서 마지막 커밋 시각 하나만 꺼내고 나머지는 버렸다.

```java
// 수정 전 — GithubReader
Optional<Instant> lastCommitAt(GithubRepoRef repo, int pullRequestNumber);
// 수정 후
List<GithubCommit> pullRequestCommits(GithubRepoRef repo, int pullRequestNumber);
```

GitHub 호출을 늘리지 않고, 이미 받던 목록을 통째로 돌려받게 바꿨다. 마지막 커밋 시각은 목록의 마지막 원소에서 꺼낸다.

커밋에는 시각이 두 개 있어서 어느 쪽을 쓸지 정해야 했다.

| 시각 | git 의미 | GRAVIT에서 쓰는 곳 |
|------|------|------|
| `authoredAt` (author date) | 변경을 처음 작성한 시각 | 스탠드업 "어제 한 일"의 기준 |
| `committedAt` (committer date) | 커밋이 마지막으로 만들어진 시각 | PR의 마지막 커밋 시각 ("커밋 없음" 막힘 판정) |

rebase나 amend를 하면 committer date는 바뀌지만 author date는 남는다. "언제 한 일인가"는 author date가 맞다고 봤다.

저장은 새 테이블 `submission_commit`(V5)에 했다. 같은 커밋이 PR 여러 개에 올라갈 수 있으므로 `(workspace_id, sha)`를 유일 제약으로 두고, 처음 본 PR에 둔다.

**실제 코드** — `IssuePullRequestSyncService.saveCommits` (일부)

```java
Map<String, SubmissionCommit> existing = submissionCommitRepository
        .findByWorkspaceIdAndShaIn(workspace.getId(), commits.stream().map(GithubCommit::sha).toList())
        .stream()
        .collect(Collectors.toMap(SubmissionCommit::getSha, Function.identity()));
for (GithubCommit commit : commits) {
    Member authorMember = matcher.find(commit.author()).orElse(null);
    SubmissionCommit row = existing.get(commit.sha());
    if (row != null) {
        row.refresh(authorMember, now);
        continue;
    }
    // … 없으면 새로 저장하고 existing에도 넣는다
}
```

PR마다 이미 저장한 SHA를 `IN` 쿼리 한 번으로 읽는다. 커밋마다 조회하지 않는다. 다시 동기화할 때는 커밋 내용이 바뀌지 않으므로 작성자–팀원 짝만 다시 맞춘다. 이때 지금 짝이 없으면 **이전 짝을 지우지 않는다**. 엔티티 주석의 표현으로 "빠진 팀원의 지난 커밋도 그 사람이 한 일"이기 때문이다.

읽는 쪽은 `[from, to)` 반열린 구간으로 그 팀원이 작성한 커밋을 돌려준다. 하루 경계가 겹치지 않게 끝은 포함하지 않는다. 스탠드업 미리 채우기에 연결하는 일은 다른 역할(A)이 맡았다.

#### 강사 우주선과 새 강사 답변 빨간 점 (#290)

오전에 정한 "강사에게 요청"이 켜진 글을 화면에서도 보이게 했다. 강사 답변을 기다리는 글이 있으면 강사 캐릭터(라코)가 우주선을 타고 3D 사무실의 게시판 위로 날아오고, 답이 달리면 날아간다. 강사 답변이 새로 달리면 도움 요청 탭 · 그 글 · 게시판에 빨간 점이 켜지고, 팀원이 그 글을 열어 보면 꺼진다.

문제는 Snapshot의 도움 요청 요약에 **강사 답변 여부가 없다**는 점이었다. 계약을 바꾸지 않고, 상세 API의 `comments[].isInstructorAnswer`를 읽어 판정했다. 대신 모든 글을 매번 읽지 않도록 **코멘트 수가 바뀐 글만** 다시 읽는다.

**실제 코드** — `frontend/src/data/rules/help.ts`

```ts
/** 상세를 (다시) 읽어 강사 답변을 확인해야 하는 글 — 강사가 답할 수 있는데 확인 전이거나 그 뒤로 코멘트 수가 바뀌었다 */
export function needsInstructorCheck(h: HelpRequestSummary, checks: InstructorAnswerChecks): boolean {
  return instructorMayAnswer(h) && checks[h.id]?.commentCount !== h.commentCount
}
```

여기서 쓰는 `instructorMayAnswer`도 오전의 `acceptsComments`를 다시 쓴다. "본 답변"은 서버에 저장하지 않고 사무실 · 사용자별 키로 `localStorage`에만 둔다(다른 기기에서는 점이 다시 보인다). 비행 경로는 순수 함수(`instructorShipPose`)로 분리했고, 운영체제의 "움직임 줄이기"(`prefers-reduced-motion`) 설정이면 비행 없이 나타나고 사라진다.

#### 컨벤션 라이브러리 카드 테두리 잘림 (#280)

목록(`.conv-list`)이 `overflow-y: auto` 스크롤 영역이라, 카드 바깥 1px 테두리(`box-shadow`)와 키보드 포커스 링(2px + 간격 1px)이 목록 가장자리에서 잘렸다. 스크롤 영역은 안쪽 내용 밖으로 나간 그림을 자르기 때문이다.

**실제 코드** — `frontend/src/ui/conventionLibrary.css`

```css
/* 안쪽 여백 3px를 두고, 같은 크기의 음수 바깥 여백으로 카드 위치는 그대로 둔다. */
.conv-list { list-style: none; margin: -3px; padding: 3px; display: grid; gap: 6px; max-height: 50vh; overflow-y: auto; }
```

3px는 포커스 링(2px)과 간격(1px)을 더한 값이다. E2E 테스트에 카드 테두리와 포커스 링이 목록의 보이는 영역 안에 있는지 확인하는 경우를 더했다.

## 결과 (Result)

| 항목 | 수정 전 | 수정 후 |
|------|------|------|
| 닫힌 글에 강사 요청 | 200, 켜짐 | 409 (이미 켜져 있어도) |
| 지정 강사 0명에서 새 요청 | 200, 켜짐 | 409 |
| 이미 켜진 글에 다시 요청 | 200 | 200, 처음 시각 유지, 변경 알림 없음 |
| 강사 요청함의 답 없이 닫힌 글 | 남음 | 빠짐 (답한 기록은 남음) |
| 강사 목록 조회 실패 시 버튼 | (조회 없음) | 활성, 서버가 판정 |

#272 커밋(a865ae6)은 12개 파일, +423 / −23줄이고, 백엔드 테스트 메서드 10개(`@Test` · `@ParameterizedTest`)를 더했다. 같은 날 #261은 16개 파일 +426줄, #290은 18개 파일 +642줄이었다.

### 배운 점

- **검사 순서도 명세다.** 같은 요청이 여러 조건에 걸릴 때 어느 응답이 나갈지는 순서가 정한다. "이미 켜짐"을 상태 검사보다 앞에 두었다면 닫힌 글이 200으로 새었다.
- **새 조건은 이미 있는 판단에 기대는 것이 안전하다.** "강사가 답할 수 있다"를 `acceptsComments()`로 표현하니, 코멘트 · 강사 요청 · 요청함 · 우주선이 모두 같은 기준을 본다.
- **화면 검사는 서버 검사를 대신하지 않는다.** 화면이 판단할 재료를 못 얻었을 때는 막기보다 서버에 맡기는 편이 사용자를 덜 막는다.

## 더 학습하면 좋은 개념

- **HTTP 상태 코드의 의미 구분 (400 · 403 · 404 · 409 · 422)** — 같은 "실패"라도 클라이언트가 다르게 대응해야 한다. 상태 충돌을 409로 구분한 근거를 명세에서 직접 확인해 두면 API 설계가 일관된다.
- **멱등성(Idempotency)** — 이미 켜진 글에 다시 요청해도 결과와 부작용(알림)이 같게 만든 것이 멱등 설계다. PUT · DELETE가 왜 멱등이어야 하는지와 함께 보면 좋다.
- **Spring Data JPA 파생 쿼리와 `exists` 투영** — `existsBy…` 같은 메서드 이름이 어떤 SQL로 바뀌는지 알면 "있는가"만 물을 때 행 전체를 읽지 않게 된다.
- **git author date와 committer date** — rebase · cherry-pick · amend가 어느 시각을 바꾸는지 알아야 "언제 한 일인가"를 정확히 셀 수 있다.
- **`prefers-reduced-motion`과 접근성** — 장식 애니메이션을 넣을 때 사용자의 움직임 설정을 존중하는 방법이다.

## 참고 자료

- [RFC 9110 - 409 Conflict](https://www.rfc-editor.org/rfc/rfc9110#name-409-conflict)
- [MDN - 409 Conflict](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/409)
- [Spring Data JPA - Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [GitHub REST API - List commits on a pull request](https://docs.github.com/en/rest/pulls/pulls#list-commits-on-a-pull-request)
- [Git - git-commit (Commit Information)](https://git-scm.com/docs/git-commit)
- [MDN - overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
- [MDN - prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [MDN - Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
