---
layout: post
title: "GRAVIT 사무실을 지키는 백엔드: 요청마다 인가하고, 남은 토큰과 덮어쓰기 버그를 막기 (팀 프로젝트 결과물)"
date: 2026-11-12 09:00:00 +0900
categories: [Project]
tech_blog: true
tags: [spring, spring-security, jpa, authorization, debugging]
mermaid: true
deploy_url: https://gravit-showcase.vercel.app/
---

## 들어가며 (Situation)

MODULE 2에서 팀 **삼도류**(4명)는 2026-11-03부터 10일 동안 **GRAVIT**을 만들었다. 팀 GitHub 레포의 이슈와 PR을 읽어 3D 우주정거장 **사무실**로 보여 주고, PR 평가 · 회의 안건 · 도움 요청 · 회고 리포트를 앱 안에서 다루는 팀 프로젝트용 학습 플랫폼이다. 전체 결과물은 [GRAVIT 산출물 글]({{ site.baseurl }}{% post_url 2026-11-13-gravit-showcase %})에, 발표 장표는 [장표 모음]({{ site.baseurl }}{% post_url 2026-11-12-gravit-presentation-slides %})에 있다.

나는 **역할 B, 백엔드**를 맡았다. 이 글은 그중 1차 개인 발표에서 다룬 내용을 정리한 MODULE 2 팀 프로젝트 결과물 기록이다.

| 맡은 일 | 내용 |
|------|------|
| 공통 기반 | 인증 · 인가, 에러 응답, 계약 테스트 틀 |
| 사무실 | 사무실 열기, 팀원 · 책상, 강사 지정 |
| GitHub 연동 | GitHub App 연결, 이슈 · PR · 팀원 동기화 |
| 서비스 설계 | 기능 명세, API 계약, ERD, 대안 비교 |

## 문제 상황 (Task)

GRAVIT의 모든 데이터는 **사무실** 하나에 걸린다. 이슈, PR, 팀원, 회의 안건, 회고가 전부 `workspace`의 자식이다. 그래서 백엔드가 지켜야 할 것도 결국 하나였다. **남의 사무실 데이터는 어떤 경로로도 읽히거나 써지지 않아야 한다.**

| 위험 | 구체적인 모습 |
|------|------|
| 주소만 바꾸기 (IDOR) | `GET /api/workspaces/1/snapshot`에서 숫자만 2로 바꾸면 다른 팀의 이슈 · PR · 회고가 보인다 |
| 강사 권한 넘치기 | 허용 목록의 강사가 레포 권한도 있으면 팀원처럼 판정되어 쓰기를 할 수 있다 |
| 남은 로그인 정보 | 로그아웃 없이 다른 계정으로 로그인하면 이전 사용자의 GitHub 토큰이 세션에 남는다 |
| 동기화가 앱 데이터를 덮기 | 동기화가 팀원 행을 읽은 사이 앱에서 바꾼 책상 자리가 옛 값으로 돌아간다 |

제약도 있었다. 기간은 10일이고 사무실 API는 4명이 동시에 늘려 간다. 동료가 API를 새로 만들 때마다 내가 인가 검사를 확인할 수는 없었다.

## 해결 과정 (Action)

### 1. 코드 전에 계약부터: 검사 순서까지 문서로 정했다

사무실을 여는 `POST /api/workspaces`부터 요청 · 응답 · **검사 순서**를 API 계약으로 먼저 정했다. 순서를 정해 두지 않으면 같은 잘못된 요청에도 구현마다 다른 코드가 나온다.

| 순서 | 검사 | 아니면 |
|------|------|------|
| 1 | 본문 형식, 끝 날짜가 시작 날짜보다 앞 | `400 invalid` |
| 2 | 허용 목록의 강사 계정 | `403 forbidden` |
| 3 | GitHub 계정이 아님, 레포가 안 보임 | `404 not_found` |
| 4 | 레포 관리자가 아님 | `403 forbidden` |
| 5 | 이미 열린 레포 | `409 conflict` |
| 통과 | 사무실 생성 후 첫 동기화 시작 | `201` |

3번에서 **안 보이는 레포와 권한 없는 레포를 같은 404**로 돌려준 것이 핵심이다. 403을 주면 "그 레포는 있다"는 사실을 알려 주게 된다. GitHub API도 같은 이유로 비공개 레포에 404를 쓴다.

> GitHub uses a 404 Not Found response instead of a 403 Forbidden response to avoid confirming the existence of private repositories.
> — [GitHub REST API: Troubleshooting](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api)

GitHub 호출은 DB 트랜잭션 밖에서 하고, 저장(사무실 · 팀 설정 · 연 사람의 팀원 행)은 한 트랜잭션으로 묶었다. 통합 테스트(`WorkspaceOpeningIntegrationTest`)로 잘못된 요청 4종이 **workspace 행 0개, GitHub 호출 0회**로 끝나는 것을 확인했다.

### 2. DB 설계: 기록은 지우지 않고, 마지막엔 DB가 막는다

Flyway 마이그레이션으로 스키마를 관리했다(V1 테이블 15개, 이후 V2 · V4 · V5 · V7). 규칙은 네 가지였다.

| 규칙 | 방법 | 이유 |
|------|------|------|
| 행을 지우지 않고 상태를 남김 | 빠진 팀원 `removed_at`, 해제된 강사 `unassigned_at` | 과거 평가 · 안건이 그 행을 가리킨다. 지우면 기록이 깨진다 |
| "지금 것은 하나만" | 현재 행에만 1, 해제된 행은 NULL인 생성 열 + `UNIQUE` | MySQL에는 조건부 유일 인덱스가 없다. 이력은 여러 개, 현재는 하나 |
| 말이 안 되는 행은 `CHECK`로 | 머지 안 된 PR의 머지 시각, 빠진 팀원의 책상 같은 행은 저장 불가 | 코드에 버그가 있어도 DB가 마지막에 막는다 |
| cascade 대신 삭제 순서를 코드에 | 도움 요청 영구 삭제는 한 트랜잭션에서 순서대로 | 무엇이 지워지는지 코드에 보이고, 회의 결정 · 피드백은 남는다 |

### 3. 기술 선택: 버린 대안과 이유

| 결정 | 버린 대안 | 고른 것 | 이유 |
|------|------|------|------|
| GitHub 연동 | OAuth App | **GitHub App** | 설치한 계정이 고른 레포만, 권한은 전부 읽기 전용 |
| 변경 받기 | Webhook | **5분 폴링 + 수동 동기화** | 공개 URL 없이 동작, 변경분만 읽기 |
| 로그인 상태 | JWT | **서버 세션 + CSRF** | GitHub 토큰을 브라우저에 두지 않음, 강사 해제가 바로 반영 |
| 개발 순서 | 실제 GitHub 어댑터 먼저 | **Seed 어댑터 먼저** | GitHub App 키 없이 개발 · CI 테스트, 시연 사무실로 재사용 |
| 사용자 정보 출처 | 요청 본문 · 숨은 입력값의 ID | **서버 세션만** | 클라이언트 값은 바꿀 수 있다 |
| 권한 검사 단위 | 역할(URL)만 검사 | **역할 + 사무실 소속** | URL의 사무실 번호는 누구나 바꿔 넣을 수 있다 |
| 스키마 변경 | Hibernate `ddl-auto` | **Flyway** | 유일 · CHECK 제약을 계약대로 남기고 이력 관리 |

수업(Spring Security)에서는 **역할**로 URL을 막는 데까지 배웠다. 하지만 GRAVIT에서는 같은 "팀원" 역할이라도 **어느 사무실의 팀원인지**가 중요하다. 그래서 역할 검사 앞에 사무실 소속 검사를 하나 더 두기로 했다.

### 4. 사무실 번호만 바꿔 넣으면? 요청마다 거치는 인가

사무실 API는 모두 같은 순서를 거친다.

```mermaid
flowchart LR
    A["요청<br/>/api/workspaces/{id}/…"] --> B{"로그인 세션?"}
    B -- 없음 --> E401["401"]
    B -- 있음 --> C{"번호 형식?"}
    C -- 틀림 --> E404a["404"]
    C -- 맞음 --> D{"이 사무실 소속?<br/>심사용은 시연 사무실만"}
    D -- 아님 --> E404b["404<br/>존재를 숨김"]
    D -- 맞음 --> F{"이 동작을 해도<br/>되는 역할?"}
    F -- 아님 --> E403["403"]
    F -- 맞음 --> OK["200<br/>그 사무실 조건으로만 조회"]
```

소속 정보는 로그인할 때 GitHub 레포 권한으로 "몇 번 사무실의 팀원인지"를 세션에 저장해 두고, 요청마다 그 값과 경로의 사무실 번호를 비교한다. 실제 코드는 이렇다([#93](https://github.com/SamdoRyu/GRAVIT/commit/a028d79)).

```java
// AuthorizationService.java
public WorkspaceAccess requireWorkspaceAccess(String workspaceId) {
    AppPrincipal principal = currentPrincipal();   // 세션이 없으면 401
    Long id = Ids.fromPath(workspaceId);            // 형식 오류는 404

    // 심사용 계정은 시연 사무실에만(P15). 세션에 무엇이 들어 있든 실제 사무실은 존재를 숨긴다 — 요청마다 DB 확인.
    if (principal.accountType() == AccountType.REVIEW
            && workspaceService.requireWorkspace(id).getKind() != WorkspaceKind.DEMO) {
        throw new ApiException(ErrorCode.NOT_FOUND);
    }

    // 허용 목록의 강사 계정은 콜라보레이터여도 어느 사무실에서도 팀원 역할로 판정하지 않는다(P1 — 권한 상승 방지).
    if (isAllowlistedInstructor(principal)) {
        if (instructorAssignmentService.isCurrentlyAssigned(id, principal.githubUserId())) {
            return new WorkspaceAccess(id, principal.userId(), WorkspaceRole.INSTRUCTOR, null);
        }
        throw new ApiException(ErrorCode.NOT_FOUND);
    }

    AppPrincipal.Membership membership = principal.memberships().get(id);
    if (membership == null) {
        // (심사용 강사 처리 생략)
        throw new ApiException(ErrorCode.NOT_FOUND);   // 남의 사무실
    }
    return new WorkspaceAccess(id, principal.userId(), membership.role(), membership.memberId());
}
```

모든 사무실 API는 이 메서드를 먼저 부르고, 역할 검사(403)는 돌려받은 `WorkspaceAccess`로 한다. 요청 본문에 들어 있는 사용자 값은 믿지 않고 세션만 쓴다.

강사는 따로 막았다. 지금 지정된 사무실에만 들어갈 수 있고 해제되면 다음 요청부터 막힌다(`404`). 쓰기는 답변 · 피드백 · 꼬리질문만 허용하고, 나머지 쓰기는 Controller에 닿기 전에 `InstructorWriteGuard`가 기본으로 거부한다(`403`). 결정 카드 5개 경로 × 행위자 7종(지정, 해제, 지정된 적 없는 강사 등)으로 접근 표 테스트를 만들어 확인했다.

#### 동료가 만든 API도 빠지지 않게: 인가 누락 자동 감시

문제는 앞으로 생길 API였다. 사무실 API는 4명이 계속 늘려 가는데, 누군가 `requireWorkspaceAccess` 호출을 빠뜨리면 그 API 하나로 IDOR가 열린다. 그래서 **앱에 등록된 경로를 직접 모아서** 사무실 경로 전부를 검사하는 테스트를 만들었다.

```java
// WorkspaceEndpointGuardTest.java (발췌)
@BeforeEach
void setUp() throws Exception {
    endpoints = new ArrayList<>();
    for (RequestMappingInfo info : handlerMapping.getHandlerMethods().keySet()) {
        Set<String> patterns = info.getPathPatternsCondition() == null
                ? Set.of() : info.getPathPatternsCondition().getPatternValues();
        Set<RequestMethod> methods = info.getMethodsCondition().getMethods();
        for (String pattern : patterns) {
            if (!pattern.startsWith(PREFIX)) {   // PREFIX = "/api/workspaces/{workspaceId}"
                continue;
            }
            // … 메서드별로 Endpoint 목록에 담는다
        }
    }
}
```

이 목록의 모든 API에 대해 "세션 없음이면 401", "다른 사무실 팀원이면 2xx가 나오지 않음"을 확인한다. 새 API를 만들면 자동으로 목록에 들어가므로, **권한 테스트를 따로 쓰지 않아도 인가를 빠뜨리면 PR의 CI가 실패**한다. 발표 시점에 사무실 API 49개가 감시 대상이었고, 그중 29개는 동료가 만든 API였다.

### 5. 디버깅 ①: 로그아웃 없이 다른 계정으로 로그인하면? (#250)

심사용 계정(ID/PW로 로그인하는 시연 계정)을 테스트하다가 이상한 흐름을 발견했다.

```mermaid
sequenceDiagram
    participant U as 브라우저
    participant S as 서버 세션
    participant G as GitHub
    U->>S: ① GitHub 로그인
    Note over S: 세션에 GitHub 토큰 저장
    U->>S: ② 로그아웃 없이 심사용 ID/PW 로그인
    Note over S: 세션 ID만 바뀌고 토큰은 그대로 남음
    U->>S: ③ POST /api/workspaces
    S->>G: 앞사람 토큰으로 레포 조회
    S-->>U: 201 · 실제 팀 레포 사무실 생성
```

심사용 계정은 시연 사무실만 볼 수 있어야 하는데, **앞사람 권한으로 실제 팀 레포 사무실을 열 수 있었다.** 원인은 두 가지였다.

| 원인 | 설명 |
|------|------|
| 세션 고정 방어가 값까지 옮김 | Spring Security는 로그인 성공 시 세션 고정 공격을 막으려고 세션 ID를 바꾼다. 기본 방식(`changeSessionId`)은 ID만 바꾸고 세션 속성은 그대로 둔다. 그래서 이전 로그인의 토큰이 새 로그인에도 남았다 |
| 판정 기준이 "토큰이 있는가" | 사무실 열기는 세션에 토큰이 있는지만 봤다. 토큰이 남아 있으니 심사용 계정도 통과했다 |

한 곳만 고치면 다른 경로로 다시 생길 수 있어서 **두 곳 모두** 고쳤다([PR #257](https://github.com/SamdoRyu/GRAVIT/commit/d8247be)).

첫째, 로그인 성공 처리 **맨 앞에서** 이전 토큰을 지운다. GitHub 로그인과 심사용 로그인 모두 이 처리를 거친다.

```java
// GithubLoginSuccessHandler.java
@Override
public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
        Authentication authentication) throws IOException {
    // 같은 브라우저 세션의 이전 로그인 토큰을 먼저 지운다 — 이번 로그인이 토큰을 두지 않거나(강사) 실패해도 남지 않게(#250)
    GithubUserToken.clear(request.getSession(false));
    // …
}
```

둘째, 판정 기준을 토큰이 아니라 **계정 종류**로 바꿨다. GitHub 계정이 아니면 레포가 안 보일 때와 같은 404를 준다.

```java
// WorkspaceOpeningService.java
if (principal.accountType() != AccountType.GITHUB) {
    // 심사용 계정은 시연 사무실에만(P15) — 세션에 다른 로그인의 GitHub 토큰이 있어도 쓰지 않는다(#250)
    throw new ApiException(ErrorCode.NOT_FOUND);
}
```

이 흐름을 그대로 재현하는 테스트 4건을 만들었다.

| 시나리오 | 결과 |
|------|------|
| 토큰이 남은 세션에서 심사용 로그인 | 토큰 없음 |
| 그 세션으로 사무실 열기 | 404, 생성 0 |
| GitHub API 호출 | 0회 |
| 강사 로그인, 실패한 GitHub 로그인 | 토큰 없음 |

### 6. 디버깅 ②: 동기화 도중에 팀원이 자리를 옮기면? (#96)

팀원 동기화를 붙이자 CI의 통합 테스트가 실패했다. 동기화 뒤 팀원의 책상 번호가 바꾼 값 5가 아니라 옛 값 3이었다.

```mermaid
sequenceDiagram
    participant Sync as GitHub 동기화
    participant DB as team_member 행
    participant App as 앱 (책상 이동)
    Sync->>DB: ① 팀원 읽음 (책상 3)
    App->>DB: ② 책상 5로 이동 · 커밋
    Sync->>DB: ③ 저장: 모든 열 UPDATE (책상 3)
    Note over DB: 팀원이 옮긴 자리와 수집 동의가 옛 값으로 되돌아감
```

원인은 JPA 변경 감지였다. Hibernate는 기본적으로 엔티티의 **모든 열**을 UPDATE 문에 넣는다. 동기화는 GitHub 칸(로그인 이름 · 사진 · 관리자 여부)만 바꿨는데, 저장할 때는 읽은 시점의 책상 · 동의 값까지 같이 써서 그 사이 앱의 변경을 덮었다.

대안을 비교했다.

| 방법 | 장점 | 한계 | 판단 |
|------|------|------|------|
| 낙관적 락 (`@Version`) | 충돌을 확실히 잡음 | 충돌하면 동기화 전체가 실패하거나 사용자가 다시 시도해야 함 | 기각 |
| 비관적 락 | 덮어쓰기 없음 | 동기화가 도는 동안 사용자가 기다림 | 기각 |
| **`@DynamicUpdate`** | 바뀐 열만 UPDATE | 열마다 주인이 나뉘어 있어야 의미가 있음 | **채택** |

이 테이블은 처음부터 **열의 주인**을 나눠 두었다. GitHub 칸은 동기화가, 책상 · 수집 동의는 앱이 쓴다. 주인이 겹치지 않으니 "자기가 바꾼 열만 쓴다"로 충분했다.

```java
// Member.java
/**
 * GitHub 칸(로그인 이름 · 사진 · 레포 관리자 여부 · 시각)은 동기화가, 앱 칸(책상 · 수집 동의)은 앱이 쓴다(「2」 소유).
 * {@link DynamicUpdate}: 바뀐 열만 UPDATE한다. 동기화가 팀원을 읽은 뒤 그 사이에 앱이 책상 · 수집 동의를 바꿔도, 동기화는
 * 자기가 바꾼 GitHub 칸만 써서 앱 칸을 옛 값으로 덮어쓰지 않는다(#71 완료 조건 1).
 */
@Entity
@DynamicUpdate
@Table(name = "team_member")
public class Member { … }
```

같은 테스트(책상 5와 동의 시각 유지, GitHub 칸만 갱신)가 통과했고, 이후 PR마다 CI에서 다시 확인된다([#96](https://github.com/SamdoRyu/GRAVIT/commit/6e7060f)).

### 7. 팀이 그대로 쓰는 부품으로 남기기

내가 만든 테스트 도구와 공통 부품은 동료가 그대로 가져다 썼다. 아래 숫자는 파일 최초 작성자를 기준으로 센 것이다.

| 산출물 | 쓰는 법 | 동료 사용 |
|------|------|------|
| `TestLogin` (#74) | OAuth 없이 실제 로그인 세션 만들기 | 15개 파일 |
| `ContractShape` (#80) | 계약 JSON과 실제 응답 비교 | 13개 파일 |
| `AuthorizationService` (#93) | 한 번 호출로 401 · 404 · 403 | 9개 파일 |

동료가 이 부품을 고친 커밋은 0건이었다. 주석의 사용 예시만 보고 그대로 쓸 수 있었다는 뜻이다.

## 결과 (Result)

| 항목 | 결과 |
|------|------|
| 인가 자동 감시 | 사무실 API **49개** 전부 PR마다 CI가 검사 (동료 API 29개 포함) |
| 잘못된 사무실 열기 요청 4종 | workspace 행 **0**, GitHub 호출 **0** |
| #250 남은 토큰 | 심사용 계정의 실제 사무실 열기 `201` → **`404`, 생성 0** (재현 테스트 4건) |
| #96 덮어쓰기 | 동기화 뒤 책상 3(옛 값) → **5 유지** |
| 공통 부품 재사용 | `TestLogin` 15 · `ContractShape` 13 · `AuthorizationService` 9개 파일 |

### 배운 점

- **권한은 역할 하나로 끝나지 않는다.** 수업에서 배운 역할 검사만으로는 "같은 역할, 다른 사무실"을 막을 수 없었다. 리소스의 소속을 요청마다 확인하는 단계가 따로 필요했다.
- **"있는가"보다 "누구인가"로 판정한다.** #250은 토큰이 있는지로 판정해서 생긴 버그였다. 세션에 무엇이 남아 있든 계정 종류로 판정하니 다른 경로로도 다시 생기지 않았다.
- **열의 주인을 나누면 동시성 문제가 단순해진다.** #96은 락 없이 `@DynamicUpdate` 하나로 풀렸는데, 그건 처음부터 "이 열은 누가 쓰는가"를 정해 둔 덕분이었다.
- **사람이 챙기던 규칙은 CI로 옮긴다.** 인가 누락 감시 테스트 덕분에 동료가 API를 늘려도 내가 매번 확인하지 않아도 됐다.

## 더 학습하면 좋은 개념

- **IDOR와 OWASP의 Broken Access Control**: 이번 사무실 번호 문제의 정식 이름이다. OWASP Top 10의 1위 항목이라 다른 형태(파일 ID, 주문 번호)의 같은 문제를 찾는 눈을 기를 수 있다.
- **Spring Security 세션 고정 방어 방식 (`changeSessionId`, `migrateSession`, `newSession`)**: #250의 원인이 된 동작이다. 방식마다 세션 속성이 어떻게 옮겨지는지 알면 로그인 전후로 무엇을 지워야 할지 판단할 수 있다.
- **Hibernate 더티 체킹과 `@DynamicUpdate`의 비용**: 바뀐 열만 UPDATE하면 SQL을 매번 만들어야 해서 문장 캐시 이점이 줄어든다. 어떤 엔티티에 쓸지 고를 기준이 된다.
- **낙관적 락 (`@Version`)과 잃어버린 갱신(lost update)**: #96은 잃어버린 갱신의 한 형태다. 열 주인을 나눌 수 없는 경우에는 낙관적 락이 다음 선택지가 된다.
- **MySQL 생성 열과 유일 제약**: 조건부 유일 인덱스가 없는 MySQL에서 "현재 행은 하나만"을 DB가 보장하게 만든 방법이다.

## 참고 자료

- [SamdoRyu/GRAVIT 저장소](https://github.com/SamdoRyu/GRAVIT)
- [GRAVIT Showcase](https://gravit-showcase.vercel.app/)
- [Spring Security - Authentication Persistence and Session Management](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html)
- [Spring Security - Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Hibernate ORM - @DynamicUpdate (Javadoc)](https://docs.jboss.org/hibernate/orm/6.6/javadocs/org/hibernate/annotations/DynamicUpdate.html)
- [MySQL 8.0 Reference Manual - CREATE TABLE and Generated Columns](https://dev.mysql.com/doc/refman/8.0/en/create-table-generated-columns.html)
- [MySQL 8.0 Reference Manual - CHECK Constraints](https://dev.mysql.com/doc/refman/8.0/en/create-table-check-constraints.html)
- [OWASP Top 10 - A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [GitHub REST API - Troubleshooting (404 for private resources)](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api)
- [Flyway Documentation](https://documentation.red-gate.com/flyway)
