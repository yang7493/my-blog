---
layout: post
title: "도움 요청 삭제를 '나에게서만 숨김'과 '모두에게서 영구 삭제'로 나누기: 서로 가리키는 행을 순서대로 지우기"
date: 2026-11-10 18:00:00 +0900
categories: [개발 일지]
tags: [spring-boot, jpa, mysql, transaction, react]
mermaid: true
---

## 들어가며 (Situation)

MODULE 2 팀 프로젝트 **GRAVIT**(Spring Boot + React 3D 학습 플랫폼) 8일 차 기록이다. 전날에는 "강사에게 요청"을 받을 수 없는 경우를 409로 막았다([11-09 개발 일지]({{ site.baseurl }}{% post_url 2026-11-09-gravit-instructor-request-conflict %})). 이날도 같은 도움 요청 게시판을 다뤘다.

| 시각 | 커밋 | 내용 |
|------|------|------|
| 14:15 | [6a65d1f](https://github.com/SamdoRyu/GRAVIT/commit/6a65d1f) | 도움 요청 나에게서만 삭제(숨김) · 모두에게서 영구 삭제 API (#315) |
| 14:59 | [214af38](https://github.com/SamdoRyu/GRAVIT/commit/214af38) | 강사 우주선: 사무실을 열 때 첫 상태는 비행 없이 (#328) |

중심은 #315다. 커밋 하나에 26개 파일, +1396줄이 들어갔는데, 그중 테스트 파일이 9개였다.

## 문제 상황 (Task)

도움 요청에는 **삭제가 없었다.** 엔티티 주석이 그 설계를 그대로 말하고 있었다.

> 도움 요청(CONTRACTS.md 「2」 · FR-LRN-15). 행을 지우지 않는다.
> — 수정 전 `HelpRequest.java`

코멘트(`HelpComment`)도 "지우지 않는다"였다. #315는 여기에 두 종류의 삭제를 요구했다.

| 구분 | ① 나에게서만 삭제 | ② 모두에게서 영구 삭제 |
|------|------|------|
| 누가 | 그 글을 볼 수 있는 사람 누구나 (팀원 · 지정된 강사) | 요청자만 |
| 무엇이 바뀌나 | 내 화면에서만 사라진다. 원본 · 코멘트 · 다른 사람 화면은 그대로 | 도움 요청 · 코멘트(남의 코멘트 · 강사 답변 포함)가 실제로 지워진다 |
| 되돌리기 | 숨김 해제 | 없음 |
| API | `PUT` · `DELETE W/help-requests/{id}/hidden`, `GET W/help-requests/hidden` | `DELETE W/help-requests/{id}` |

②가 어려웠다. 도움 요청은 혼자 있는 행이 아니었다.

```mermaid
erDiagram
    HELP_REQUEST ||--o{ HELP_COMMENT : "코멘트"
    HELP_REQUEST |o--o| HELP_COMMENT : "helpful_comment (도움이 된 코멘트)"
    HELP_REQUEST ||--o{ HELP_REQUEST_HIDDEN : "사용자별 숨김 (V7 새 테이블)"
    HELP_REQUEST ||--o{ AGENDA_ITEM : "source_help_request_id (안건 전환)"
```

| 제약 | 내용 |
|------|------|
| 서로 가리키는 외래키 | 코멘트는 도움 요청을 가리키고, 도움 요청은 "도움이 된 코멘트"를 가리킨다. 어느 쪽을 먼저 지워도 외래키에 걸린다 |
| 안건은 남겨야 함 | 도움 요청에서 만든 회의 안건에는 결정 기록 · 강사 피드백이 붙는다. 이것은 팀의 기록이라 지우면 안 된다 |
| 안건의 CHECK 제약 | `HELP_REQUEST` 안건은 원본 ID가 꼭 있어야 한다는 DB 제약이 있었다 |
| 동시 요청 | 지우는 사이에 다른 팀원이 코멘트를 달거나, 안건으로 옮기거나, 숨길 수 있다 |
| 강사 쓰기 제한 | 강사는 허용 목록에 있는 쓰기만 할 수 있다. 숨김은 강사도 해야 한다 |

## 해결 과정 (Action)

### 1. ① 숨김: 원본은 그대로, 사용자별 행 하나

숨김은 원본을 건드리지 않으므로 별도 테이블 `help_request_hidden`에 `(도움 요청, 사용자)` 한 행으로 두었다. 해제하면 행을 지운다.

**실제 코드** — `backend/src/main/resources/db/migration/V7__help_request_hidden_and_delete.sql`

```sql
CREATE TABLE help_request_hidden (
    id              BIGINT      NOT NULL AUTO_INCREMENT,
    help_request_id BIGINT      NOT NULL,
    user_id         BIGINT      NOT NULL,
    hidden_at       DATETIME(6) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_help_request_hidden UNIQUE (help_request_id, user_id),
    CONSTRAINT fk_help_request_hidden_help_request FOREIGN KEY (help_request_id) REFERENCES help_request (id),
    CONSTRAINT fk_help_request_hidden_user FOREIGN KEY (user_id) REFERENCES app_user (id),
    INDEX ix_help_request_hidden_user (user_id)
);
```

`user_id`가 팀원(`team_member`)이 아니라 **앱 사용자**(`app_user`)를 가리키는 것은 강사 때문이다. 강사는 팀원 행이 없지만 숨길 수 있어야 한다.

#### "이미 숨겼으면 그대로"를 한 문장으로

"숨기기"를 두 번 눌러도, 두 탭에서 동시에 눌러도 행은 하나여야 하고 처음 숨긴 시각이 남아야 한다. 엔티티를 조회한 뒤 없으면 `save`하는 방식은 조회와 저장 사이에 다른 요청이 끼면 유일 제약에 걸린다. 그래서 MySQL의 `INSERT … ON DUPLICATE KEY UPDATE`로 한 문장에 끝냈다.

**실제 코드** — `HelpRequestHiddenRepository.java`

```java
/** 없으면 만든다 — 이미 숨겼으면(동시에 두 번 포함) 처음 시각을 그대로 두고 아무것도 바꾸지 않는다. */
@Modifying
@Query(value = "INSERT INTO help_request_hidden (help_request_id, user_id, hidden_at)"
        + " VALUES (:helpRequestId, :userId, :hiddenAt) ON DUPLICATE KEY UPDATE hidden_at = hidden_at",
        nativeQuery = true)
int insertIfAbsent(@Param("helpRequestId") Long helpRequestId, @Param("userId") Long userId,
        @Param("hiddenAt") Instant hiddenAt);
```

`hidden_at = hidden_at`은 값을 자기 자신으로 두는 "아무것도 안 함"이다. 키가 겹치면 처음 시각이 그대로 남는다.

남은 경우는 숨기려는 순간 요청자가 그 글을 영구 삭제한 때다. 존재 확인은 통과했는데 저장에서 외래키에 걸린다. 이 예외는 "이제 없는 글"이라는 뜻이라 404로 바꿨다.

**실제 코드** — `HelpRequestService.hide`

```java
@Transactional
public void hide(WorkspaceAccess access, Long helpRequestId) {
    requireInWorkspace(access.workspaceId(), helpRequestId);
    try {
        hiddenRepository.insertIfAbsent(helpRequestId, access.userId(), Instant.now());
    } catch (DataIntegrityViolationException e) {
        // 위 확인과 이 저장 사이에 요청자가 영구 삭제했다(외래키) — 이제 없는 요청이다
        throw new ApiException(ErrorCode.NOT_FOUND);
    }
}
```

숨김은 **보는 사람**의 결과에만 반영된다. Snapshot의 `helpRequests`와 강사 요청함에서 세션 사용자가 숨긴 ID만 거른다. 다른 사람의 화면은 바뀌지 않으므로 변경 알림도 보내지 않는다.

```java
// 실제 코드 — HelpRequestService.listSummaries
Set<Long> hidden = hiddenRepository.findHelpRequestIdsByUserIdAndWorkspaceId(viewerUserId, workspaceId);
return helpRequestRepository.findByWorkspaceIdOrderByCreatedAtAscIdAsc(workspaceId).stream()
        .filter(helpRequest -> !hidden.contains(helpRequest.getId()))
        .map(helpRequest -> HelpRequestSummary.of(helpRequest, now))
        .toList();
```

강사는 허용된 쓰기만 할 수 있으므로 `InstructorWriteGuard`의 허용 목록에 숨김 · 해제 두 경로를 더했다. 영구 삭제는 목록에 넣지 않았다. 강사가 `DELETE`를 보내면 가드가 먼저 막는다.

### 2. ② 영구 삭제: 지우는 순서를 코드로 못 박았다

#### cascade 대신 서비스에서 순서대로

연쇄 삭제를 걸면 코드는 짧아진다. 하지만 이 데이터 모양에서는 맞지 않았다.

| 방법 | 이 상황에서 생기는 일 | 사용 |
|------|------|------|
| DB `ON DELETE CASCADE` | 코멘트 · 숨김은 따라 지워지지만, 안건 외래키에 걸면 **결정 기록이 있는 안건까지** 지워진다. 도움이 된 코멘트의 순환 참조도 따로 풀어야 한다 | 안 씀 |
| JPA `cascade = REMOVE` | 연관을 엔티티에 매핑해야 한다. 안건은 다른 패키지(meeting)에서 도움 요청을 ID로만 들고 있어 매핑 대상이 아니다 | 안 씀 |
| **서비스에서 순서대로 지우기** | 무엇을 지우고 무엇을 남기는지가 한 메서드에 드러난다 | **씀** |

마이그레이션 주석에도 "ON DELETE CASCADE를 걸지 않는다"를 적어 두었다. 나중에 누가 편의상 cascade를 더하면 안건이 사라질 수 있기 때문이다.

#### 순서

```mermaid
sequenceDiagram
    participant C as Controller
    participant D as HelpRequestDeletionService
    participant H as HelpRequestService
    participant A as AgendaItemService
    participant DB as MySQL
    C->>D: delete(access, id)
    D->>H: lockForPermanentDelete
    H->>DB: SELECT … FOR UPDATE (404 / 403 검사)
    D->>A: detachDeletedHelpRequest
    A->>DB: 안건 원본 연결 끊기, confirmed면 withdrawn
    D->>H: deletePermanently
    H->>DB: helpful_comment = NULL, flush
    H->>DB: 숨김 행 전부 삭제
    H->>DB: 코멘트 전부 삭제
    H->>DB: 도움 요청 삭제, flush
    D-->>C: 204, 커밋 뒤 변경 알림
```

**실제 코드** — `HelpRequestService.deletePermanently`

```java
@Transactional
public void deletePermanently(HelpRequest helpRequest) {
    helpRequest.clearHelpfulCommentForDeletion();
    helpRequestRepository.flush(); // 안건 연결 끊기와 도움이 된 코멘트 비우기를 아래 일괄 삭제보다 먼저 DB에
    hiddenRepository.deleteAllByHelpRequestId(helpRequest.getId());
    helpCommentRepository.deleteAllByHelpRequestId(helpRequest.getId());
    helpRequestRepository.delete(helpRequest);
    helpRequestRepository.flush();
}
```

첫 `flush()`가 중요했다. 숨김 · 코멘트 삭제는 `@Modifying` JPQL `delete`라 영속성 컨텍스트를 거치지 않고 SQL로 바로 나간다. 반면 `helpfulComment = null`과 안건 연결 끊기는 엔티티 변경이라 flush 전까지 영속성 컨텍스트에 머물 수 있다. 코멘트 일괄 삭제가 먼저 DB에 닿으면 DB에서는 도움 요청이 아직 그 코멘트를 가리키고 있어 외래키에 걸린다. 자동 flush에 기대지 않고, 코드 주석에 적은 대로 "안건 연결 끊기와 도움이 된 코멘트 비우기를 아래 일괄 삭제보다 먼저 DB에" 내보내도록 명시했다.

`clearHelpfulCommentForDeletion()`은 엔티티에 이름까지 "삭제용"으로 붙여 두었다. 주석에도 "삭제 말고는 부르지 않는다"고 적었다. 일반 흐름에서 도움이 된 코멘트를 비우는 길이 생기지 않게 하려는 것이다.

#### 잠금: 지우는 동안 끼어들지 못하게

삭제 대상은 비관적 쓰기 잠금으로 읽었다.

**실제 코드** — `HelpRequestRepository.java`

```java
/**
 * 영구 삭제 전 잠금 읽기(#315) — REPEATABLE READ 스냅샷이 아니라 최신 커밋 행을 보고, 지울 때까지 같은 글의 코멘트 추가(외래키
 * 확인) · 안건 전환(상태 갱신) · 숨김(외래키 확인)을 기다리게 한다.
 */
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select h from HelpRequest h where h.id = :id and h.workspace.id = :workspaceId")
Optional<HelpRequest> findForDeleteByIdAndWorkspaceId(@Param("id") Long id,
        @Param("workspaceId") Long workspaceId);
```

InnoDB(REPEATABLE READ)에서 일반 `SELECT`는 트랜잭션의 스냅샷을 읽지만, `PESSIMISTIC_WRITE`가 만드는 잠금 읽기(`SELECT … FOR UPDATE`)는 최신 커밋 행을 읽고 그 행에 잠금을 건다. 다른 트랜잭션이 이 글에 코멘트나 숨김 행을 넣으려 하면 외래키 확인 때문에 삭제가 끝날 때까지 기다린다. 여기서 막으려는 것은 같은 행의 수정 충돌이 아니라 **다른 테이블에 이 행을 가리키는 행이 새로 생기는 것**이다. 기다린 쪽이 숨김이었다면 앞의 `DataIntegrityViolationException` 처리로 404가 된다.

### 3. 안건은 남기고 원본 연결만 끊었다

도움 요청에서 만든 안건은 지우지 않는다. 대신 원본 연결을 비우고, 결정 전이면 회의에서 뺀다.

**실제 코드** — `backend/src/main/java/com/samdoryu/backend/meeting/domain/AgendaItem.java`

```java
public void detachDeletedHelpRequest() {
    if (kind != AgendaKind.HELP_REQUEST) {
        throw new IllegalStateException("도움 요청 안건만 원본 도움 요청 삭제로 연결을 끊는다");
    }
    if (isConfirmed()) {
        this.status = AgendaStatus.WITHDRAWN;
    }
    this.sourceHelpRequestId = null;
    this.title = DELETED_HELP_REQUEST_TITLE; // "삭제된 도움 요청"
}
```

제목까지 바꾼 이유는 안건 제목이 도움 요청 본문 첫 줄에서 복사됐을 수 있어서다. 요청자가 "모두에게서" 지웠는데 회의실에 원문이 남으면 영구 삭제가 아니다. 사람이 직접 적은 결론 · 배운 점은 그대로 둔다.

| 안건 상태 | 영구 삭제 뒤 |
|------|------|
| `confirmed` (결정 전) | `withdrawn`으로 거둠, 원본 연결 끊김, 제목 고정 문구 |
| `discussed` (결정 기록 있음) | 상태 · 결정 · 강사 피드백 유지, 원본 연결 끊김, 제목 고정 문구 |
| `withdrawn` (이미 거둠) | 그대로 거둠, 원본 연결 끊김, 제목 고정 문구 |

이렇게 하려면 DB 제약도 바꿔야 했다. 기존 `ck_agenda_item_source`는 `HELP_REQUEST` 안건에 원본 ID가 꼭 있어야 했다. V7에서 이 조건만 풀었다.

**실제 코드** — `V7__help_request_hidden_and_delete.sql` (일부)

```sql
ALTER TABLE agenda_item DROP CHECK ck_agenda_item_source;
ALTER TABLE agenda_item
    ADD CONSTRAINT ck_agenda_item_source CHECK (
        (kind = 'ISSUE' AND source_task_id IS NOT NULL AND source_submission_id IS NULL
            AND source_help_request_id IS NULL)
        OR (kind = 'PR' AND source_submission_id IS NOT NULL AND source_task_id IS NULL
            AND source_help_request_id IS NULL)
        OR (kind = 'HELP_REQUEST' AND source_task_id IS NULL AND source_submission_id IS NULL)
        OR (kind IN ('LEARNING', 'OTHER') AND source_task_id IS NULL AND source_submission_id IS NULL
            AND source_help_request_id IS NULL));
```

`HELP_REQUEST` 안건이 다른 종류의 원본(Task · Submission)을 가리키지 못하게 하는 부분은 남기고, `source_help_request_id IS NOT NULL`만 뺐다.

### 4. 순환 의존을 피하려고 서비스를 하나 더 두었다

삭제는 도움 요청과 안건을 **한 트랜잭션**으로 바꿔야 한다. 처음 떠오르는 자리는 `HelpRequestService`가 `AgendaItemService`를 부르는 것이다. 하지만 `AgendaItemService`는 이미 `HelpRequestService`에 기대고 있었다(안건 전환 · 거두기 · 결정 때 도움 요청 상태를 바꾼다). 거꾸로 부르면 순환 의존이 된다.

```mermaid
flowchart LR
    Ctl["HelpRequestController"] --> Del["HelpRequestDeletionService (새로 추가)"]
    Del --> H["HelpRequestService"]
    Del --> A["AgendaItemService"]
    A -->|"기존: 전환 · 거두기 · 결정"| H
    H -.->|"만들지 않은 방향"| A
```

**실제 코드** — `HelpRequestDeletionService.java`

```java
@Transactional
public void delete(WorkspaceAccess access, Long helpRequestId) {
    HelpRequest helpRequest = helpRequestService.lockForPermanentDelete(access, helpRequestId);
    boolean agendaChanged = agendaItemService.detachDeletedHelpRequest(access.workspaceId(), helpRequestId);
    helpRequestService.deletePermanently(helpRequest);
    if (agendaChanged) {
        eventHub.publishChangeAfterCommit(access.workspaceId(), SnapshotResource.HELP_REQUESTS,
                SnapshotResource.AGENDA_ITEMS);
    } else {
        eventHub.publishChangeAfterCommit(access.workspaceId(), SnapshotResource.HELP_REQUESTS);
    }
}
```

바깥 `@Transactional`이 하나라서 세 단계 중 어디서 실패해도 전부 롤백된다. 변경 알림은 `publishChangeAfterCommit`이라 커밋이 성공했을 때만 나간다. 안건이 실제로 바뀌었을 때만 `agenda_items`도 알려, 다른 팀원 화면이 회의 안건까지 다시 읽게 한다.

### 5. 테스트: 순서 · 롤백 · 권한

이 커밋의 백엔드 테스트 메서드는 22개다.

| 테스트 클래스 | 확인한 것 |
|------|------|
| `HelpRequestPermanentDeleteTest` (단위) | 상태 5가지 모두(`@EnumSource`) 같은 순서로 지움, 안건 없으면 `help_requests`만 알림, 404 · 403, 안건 끊기 실패 시 삭제 전에 멈춤 |
| `AgendaItemDetachDeletedHelpRequestTest` (도메인) | confirmed는 거둠, discussed는 결정 유지, withdrawn은 그대로, 다른 종류 안건은 예외 |
| `HelpRequestHideIntegrationTest` | 숨긴 사람 Snapshot에서만 빠지고 행은 남음, 숨김 목록 · 해제, 강사 숨김, 다른 사무실 404, CSRF 없으면 거부 |
| `HelpRequestPermanentDeleteIntegrationTest` | 코멘트 · 강사 답변 · 숨김 행까지 삭제, 연결 안건 처리, 다른 팀원 · 강사 403, 다른 사무실 404, CSRF |
| `HelpRequestDeleteCommitIntegrationTest` | 커밋 뒤 두 조각 알림, **마지막 단계 실패 시 아무것도 지워지지 않음** |

순서는 Mockito `InOrder`로 고정했다.

**실제 코드** — `HelpRequestPermanentDeleteTest.java` (일부)

```java
InOrder order = inOrder(agendaItemService, helpRequestRepository, hiddenRepository, helpCommentRepository,
        eventHub);
order.verify(agendaItemService).detachDeletedHelpRequest(WS_ID, HELP_ID);
order.verify(helpRequestRepository).flush();
order.verify(hiddenRepository).deleteAllByHelpRequestId(HELP_ID);
order.verify(helpCommentRepository).deleteAllByHelpRequestId(HELP_ID);
order.verify(helpRequestRepository).delete(help);
order.verify(helpRequestRepository).flush();
```

롤백은 단위 테스트로 확인할 수 없다. 그래서 `HelpRequestDeleteCommitIntegrationTest`는 테스트 트랜잭션 없이 돌려, 운영처럼 서비스가 가장 바깥 트랜잭션이 되게 했다. 마지막 단계(도움 요청 행 삭제)를 실패시키려고, **다른 사무실의** 거둔 안건이 이 도움 요청을 가리키게 넣었다. 연결 끊기는 사무실 조건으로만 하므로 이 행은 남고, 마지막 `DELETE`가 외래키에 걸린다.

**실제 코드** — `HelpRequestDeleteCommitIntegrationTest.java` (일부)

```java
assertThat(deleteAsAlice()).isGreaterThanOrEqualTo(500);

assertThat(count("SELECT COUNT(*) FROM help_request WHERE id = ?")).isEqualTo(1);
assertThat(count("SELECT COUNT(*) FROM help_comment WHERE help_request_id = ?")).isEqualTo(1);
assertThat(count("SELECT COUNT(*) FROM help_request_hidden WHERE help_request_id = ?")).isEqualTo(1);
assertThat(jdbc.queryForMap("SELECT status, title, source_help_request_id FROM agenda_item WHERE id = ?",
        confirmed.getId()))
        .containsEntry("status", "CONFIRMED")
        .containsEntry("title", "세션이 끊겨요")
        .containsEntry("source_help_request_id", helpRequest.getId());
verify(eventHub, never()).publishChangeAfterCommit(eq(ws.getId()), any(SnapshotResource[].class));
```

앞 단계(안건 끊기, 숨김 · 코멘트 삭제)는 이미 SQL이 나갔지만 모두 원래대로 돌아왔고, 알림도 나가지 않았다. 테스트 트랜잭션이 없으므로 이 클래스는 만든 행을 `@AfterEach`에서 직접 지운다.

### 6. 같은 날 작은 수정: 강사 우주선의 첫 상태 (#328)

전날 만든 강사 우주선(답을 기다리는 도움 요청이 있으면 게시판 위로 날아오는 3D 장식)에 문제가 있었다. 3D 장면은 사무실을 옮겨도 그대로 유지되고, 강사 답변 확인은 비동기로 끝난다. 그래서 사무실에 들어가거나 새로고침할 때, 확인이 끝나기 전 값과 끝난 뒤 값이 달라지면 **이미 기다리던 글인데도 우주선이 새로 날아오는** 장면이 나왔다.

입장 · 새로고침 · 사무실 이동 때는 확인이 처음 끝난 결과를 **비행 없이** 보이도록 바꿨다.

**실제 코드** — `frontend/src/scene/InstructorShip.tsx` (일부)

```tsx
const [settledFor, setSettledFor] = useState<string | null>(null)
if (workspaceId !== settledFor) {
  if (checked) {
    setSettledFor(workspaceId)
    setSeen(waiting)
    setPhase(waiting ? 'here' : 'away')
  } else {
    if (phase !== 'away') setPhase('away')
    if (seen) setSeen(false)
  }
} else if (waiting !== seen) {
  // 같은 사무실에서 기다리는 글이 생기면 오고, 다 답하면 간다
  // …
}
```

`checked`는 새 훅 `useInstructorAnswersChecked`가 준다. Snapshot이 있고 다시 확인할 글(`needsInstructorCheck`)이 하나도 없으면 true다. "어느 사무실의 첫 상태를 이미 맞췄는가"를 `settledFor`에 두고, 렌더 중에 비교해 상태를 맞췄다. 이전 렌더의 값을 상태로 들고 렌더 중에 갱신하는 것은 React 문서가 안내하는 방식이다. 날아오기 · 날아가기는 **같은 사무실 안에서** 기다리는 글이 생기거나 다 답해졌을 때만 남는다.

E2E 테스트에 사무실 이동과 새로고침 경우를 더했다. 커밋 메시지에 적은 대로 수정 전 코드에서 실패하는 것을 먼저 확인했다.

## 결과 (Result)

| 항목 | 수정 전 | 수정 후 |
|------|------|------|
| 도움 요청 삭제 | 없음 | 숨김(사용자별) · 영구 삭제(요청자) |
| 숨김 API | 없음 | `PUT` · `DELETE …/hidden`, `GET …/hidden` (강사도 가능) |
| 영구 삭제 시 안건 | (해당 없음) | 행 유지, 원본 연결 · 원문 제목 제거, 결정 전이면 거둠 |
| 중간 실패 시 | (해당 없음) | 전부 롤백, 알림 없음 (통합 테스트로 확인) |
| 사무실 입장 시 강사 우주선 | 확인이 끝날 때 날아올 수 있음 | 첫 상태는 비행 없이 |

#315 커밋은 26개 파일, +1396 / −20줄이고, 백엔드 테스트 메서드 22개를 더했다. #328은 3개 파일 +120 / −5줄이다.

### 배운 점

- **"지운다"는 한 단어가 아니다.** 내 화면에서만 치우는 것과 모두에게서 없애는 것은 권한 · 저장 위치 · 알림이 전부 다르다. 처음에 둘을 표로 나눈 것이 설계의 출발점이 됐다.
- **일괄 삭제 JPQL과 엔티티 변경은 DB에 나가는 시점이 다르다.** 둘을 섞을 때는 flush 위치가 외래키 오류를 가른다.
- **롤백은 롤백이 일어나는 구조로 테스트해야 한다.** 테스트 트랜잭션 안에서는 모든 것이 어차피 되돌려지므로, 서비스가 가장 바깥 트랜잭션인 상태에서 실패를 일부러 만들어야 확인된다.

## 더 학습하면 좋은 개념

- **논리 삭제(soft delete)와 물리 삭제(hard delete)** — 이번에는 "영구 삭제"라 물리 삭제를 골랐다. 감사 기록 · 복구 요구가 있을 때 각각의 비용을 비교해 두면 다음 설계가 빨라진다.
- **InnoDB 잠금 읽기(`FOR UPDATE` · `FOR SHARE`)와 일관된 읽기** — REPEATABLE READ의 스냅샷 읽기와 잠금 읽기가 다른 행 버전을 본다는 점이 이번 잠금의 근거였다.
- **JPA 영속성 컨텍스트의 flush 시점과 벌크 연산** — `@Modifying` 쿼리가 영속성 컨텍스트를 거치지 않는다는 점, `clearAutomatically` · `flushAutomatically` 옵션이 왜 있는지 이어서 보면 좋다.
- **Spring 선언적 트랜잭션의 롤백 규칙** — 어떤 예외에서 롤백되는지, 테스트의 `@Transactional`이 결과를 어떻게 가리는지 알아야 롤백 테스트를 바르게 짠다.
- **패키지 간 순환 의존 끊기** — 조정 역할의 서비스를 따로 두는 방법 외에 이벤트 발행으로 방향을 뒤집는 방법도 있다.

## 참고 자료

- [Spring Data JPA - Locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [Spring Data JPA - Query Methods (Modifying Queries 포함)](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Framework - Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [React - useState (Storing information from previous renders)](https://react.dev/reference/react/useState)
