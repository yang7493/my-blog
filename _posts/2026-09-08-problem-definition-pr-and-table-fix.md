---
layout: post
title: "문제 정의서를 개인 브랜치 PR로 채우고, 고친 표가 main에 못 들어간 이유를 찾다"
date: 2026-09-08 18:00:00 +0900
categories: [개발 일지]
tags: [git, pull-request, markdown, planning]
mermaid: true
---

## 들어가며 (Situation)

MODULE 1 팀 프로젝트는 주소만 넣으면 동선을 짜 주는 AI 플래너였다. 전날까지 팀은 각자 겪은 불편을 모으고 유사 서비스 6개를 직접 써 봤다. 그 과정은 [동선 짜주는 AI — 팀 프로젝트 문제 정의, 유사 서비스 분석]({{ site.baseurl }}{% post_url 2026-09-07-team-project-idea-market-research %})에 정리해 두었다.

이날은 그 내용을 **기획 저장소(`hello-planning`)에 문서로 옮기는 날**이었다. 팀은 아침에 작업 방식부터 정했다.

| 시각 | 누가 | 무엇을 |
|------|------|--------|
| 11:14 | 팀원 | `rule.md` — "파일명은 본인 성 이니셜로 시작한다" |
| 11:19 | 팀원 | `PR-problem-definition.md` — 문제 정의 템플릿 |
| 12:10~12:14 | 각자 | 자기 브랜치에서 `01-<이니셜>-problem.md` 작성 |
| 12:31~12:34 | 각자 | PR로 `main`에 합치기 |

나는 `y-branch`에서 `01-y-problem.md`를 맡았다. 이날 내 커밋은 3개(파일 작성 1, 유사 서비스 추가 1, 표 수정 1)와 PR 머지 1개다.

## 문제 상황 (Task)

할 일은 세 가지였다.

1. 템플릿의 **아이디어 선택 기록**과 **4요소(문제·대상·현재해법·불편)** 칸을 내 말로 채운다.
2. 전날 조사한 유사 서비스를 템플릿 형식에 맞게 줄여 넣는다.
3. 팀원들 파일과 함께 `main`에 합친다.

그런데 마지막에 고친 표 한 줄이 `main`에 들어가지 않았다. 이 글은 문서를 채운 과정과, 그 한 줄이 왜 빠졌는지 git 기록으로 따라간 과정을 남긴다.

## 해결 과정 (Action)

### 1. 템플릿이 묻는 기준대로 아이디어를 다시 적었다

템플릿의 아이디어 선택 기록 표는 후보마다 세 가지를 묻는다.

| 기준 | 템플릿의 질문 |
|------|---------------|
| 구체적 장면 | 이 문제가 실제로 일어나는 장면을 한 줄로 쓸 수 있나 |
| 저장·공유 | 저장하거나 남과 공유할 이유가 있나 |
| 5일 안에 | 5일 안에 만들 수 있나 |

내가 채운 표는 이렇다. (실제 문서: `01-y-problem.md`, [6fded1c](https://github.com/team-hello-pj/hello-planning/commit/6fded1c))

| 후보 | 구체적 장면 | 저장·공유 | 5일 안에 | 결과 |
|---|---|---|---|---|
| 동행플랜·루트셰어 | O — 여행 전날 동행자끼리 각자 갈 곳을 올리고 앱이 동선과 이동수단을 묶어서 보여준다 | O — 동행자와 공유해야 하기 때문 | ? | 미정 |
| 대화형 AI | 여행일정을 생성할 때 대화형 AI와 같이 대화로 수정할 수 있음 | ? | ? | 미정 |
| 교통수단 표시 | 여행을 할때 목적지 까지의 경로를 알려줌 | O/X | ? | 미정 |
| 경로 설정 | 도보. 자차. 대중교통 사용 중 어느 것을 사용하는 설정할 수 있음 | X | ? | 미정 |

적고 나니 빈 곳이 그대로 보였다. "5일 안에" 칸은 네 후보 모두 `?`였다. 기술 조사를 하지 않은 상태라 만들 수 있는지 판단할 근거가 없었기 때문이다. 결과 칸도 전부 "미정"으로 두었다. 이 표는 혼자 결론을 내는 곳이 아니라, 팀이 합칠 때 비교할 재료라고 봤다.

### 2. 4요소는 "내 답"과 "보탠 후보"를 나눠 적었다

4요소 칸에는 내가 쓴 문장과, 그 문장을 더 구체적으로 만들 후보를 섞지 않고 나눴다. 후보 줄에는 `[제안]` 표시와 근거를 한 줄 붙였다.

```markdown
| **불편** | 생소한 지역에서는 가고싶은 장소만 알지 동선을 짜기에는 어려움<br>[제안] 장소별로 검색·이동시간 확인을 반복하느라 계획에 30분~1시간 이상 소요 — 근거: 현재해법이 지도뿐이라 이동경로 확인 외의 장소 검색·정보 확인은 따로 해야 함 |
```

> 실제 코드 — `01-y-problem.md` ([6fded1c](https://github.com/team-hello-pj/hello-planning/commit/6fded1c))

이렇게 나눈 이유는 템플릿의 불편 칸 질문이 "시간/숫자는?"이었기 때문이다. 내 답에는 숫자가 없었다. 그래서 "30분~1시간"은 확인된 사실이 아니라 **확인해야 할 후보**로 남겼고, 문서 끝 "아직 확인하지 못한 것"에도 같은 내용을 다시 적었다.

```markdown
- [제안] 동선 계획에 실제로 걸리는 시간, 참여 인원, 방문 장소 수(정량 데이터) — 근거: 불편 답변에 시간/숫자가 없어 "시간/숫자는?" 질문에 아직 답이 안 됨
```

| 칸 | 내가 쓴 답 | 아직 빈 것 |
|----|-----------|-----------|
| 문제 | 일정을 못 정함 / 생소한 지역에서 비효율적으로 움직임 / 이동에 막막함 | — |
| 대상 | 연인이나 가족끼리 여행 갔을 때 | 인원수, 관계 유형 |
| 현재해법 | 지도 | 다른 수단(후기 검색 등) |
| 불편 | 가고 싶은 장소만 알지 동선을 짜기 어려움 | 걸리는 시간·장소 수 같은 숫자 |

### 3. 유사 서비스는 "우리 4요소 중 푸는 것 / 못 푸는 것"으로 줄였다

12:33에 [PR #2](https://github.com/team-hello-pj/hello-planning/pull/2)를 머지한 뒤, 같은 브랜치에서 유사 서비스 절을 추가했다([b5e19bd](https://github.com/team-hello-pj/hello-planning/commit/b5e19bd)). 전날 조사표는 "좋았던 점 / 불편했던 점"이었는데, 문제 정의 문서 안에서는 **우리가 정한 4요소 기준**으로 다시 봐야 의미가 있었다. 그래서 열을 "푸는 것 / 못 푸는 것" 두 개로 줄였다.

| 서비스 | 우리 4요소 중 푸는 것 | 못 푸는 것 |
|---|---|---|
| 유니다고 | 최적 경로 계산 가능, 경로 방식 설정 | 상호가 아닌 주소를 직접 입력해야함 |
| 데이코드 | 내비 앱 설정 가능, 이동수단 설정 가능 | 가게 리뷰 기능 없음 |
| 트리플 | 장소 리뷰 볼 수 있음, AI 일정 추천 받을 수 있음 | |
| 뚜르 제이 | AI 기능 사용 가능 | 내비를 볼려면 앱을 다시 열어야함 |

> 문서에 적힌 그대로 옮겼다. 절 제목은 "유사 서비스 3개"인데 행은 4개이고, 트리플의 "못 푸는 것"은 비어 있다. 이날 커밋에서 손대지 않은 부분이다.

### 4. 표가 표로 안 보였다 — 구분선 칸 수

5분 뒤 커밋한 "유사 서비스 표 수정"은 딱 한 줄, 표의 구분선만 바꿨다. 머리글 줄과 구분선 줄의 칸 수가 달랐다.

```diff
 | 서비스 | 우리 4요소 중 푸는 것 | 못 푸는 것 | 
-|---|---|---|---|
+|---|---|---|
 | 유니다고 | 최적 경로 계산 가능, 경로 방식 설정 | 상호가 아닌 주소를 직접 입력해야함  | 
```

> 실제 코드 — `01-y-problem.md` ([fc781ba](https://github.com/team-hello-pj/hello-planning/commit/fc781ba))

머리글은 3칸인데 구분선은 4칸이었다. GitHub가 따르는 GFM(GitHub Flavored Markdown) 명세는 표 확장에서 이 경우를 분명히 정해 두었다.

> The header row must match the delimiter row in the number of cells. If not, a table will not be recognized
> — [GFM Spec, Tables (extension)](https://github.github.com/gfm/#tables-extension-)

머리글과 구분선의 칸 수가 다르면 표 자체로 인식되지 않고 그냥 글자로 남는다. 열을 "푸는 것 / 못 푸는 것" 두 개로 줄이면서 구분선 칸 수는 맞추지 않은 것이다. 구분선을 3칸으로 고쳐 12:48에 커밋하고 `y-branch`에 push했다.

### 5. 그런데 고친 줄이 main에는 없었다

이 일지를 쓰려고 `main`의 파일을 다시 열어 보니 구분선은 여전히 4칸이었다.

```bash
$ git log --oneline -3 -- 01-y-problem.md    # main 기준
b5e19bd 유사 서비스 추가
6fded1c 첫번째 파일
```

유사 서비스 추가(b5e19bd)는 들어갔는데 바로 다음 커밋인 표 수정(fc781ba)만 빠져 있었다. 어느 브랜치가 그 커밋을 갖고 있는지 확인했다.

```bash
$ git branch -a --contains fc781ba
  remotes/origin/y-branch

$ git log origin/main..origin/y-branch --oneline
fc781ba 유사 서비스 표 수정
```

`--contains`는 그 커밋을 조상으로 가진 브랜치만 보여 준다([git-branch 문서](https://git-scm.com/docs/git-branch)). 표 수정은 `y-branch`에만 있었다. 그러면 b5e19bd는 어떻게 들어갔을까. 머지 기록을 거꾸로 따라가 보니 경로가 나왔다.

```bash
$ git log --ancestry-path --merges --format='%h %ad %s' b5e19bd..origin/main
55a6025 2026-09-10 17:11 Merge pull request #10 from team-hello-pj/K-branch
89a6103 2026-09-10 11:50 Merge pull request #7 from team-hello-pj/K-branch
7b4840f 2026-09-08 12:44 Merge branch 'y-branch' ... into K-branch
```

```mermaid
flowchart LR
    A["12:14 6fded1c<br/>첫번째 파일"] --> B["12:33 PR #2 머지<br/>main에 들어감"]
    A --> C["12:43 b5e19bd<br/>유사 서비스 추가"]
    C --> D["12:44 팀원이 y-branch를<br/>K-branch에 머지"]
    D --> E["9/10 PR #7<br/>K-branch → main"]
    C --> F["12:48 fc781ba<br/>표 수정"]
    F --> G["y-branch에만 남음"]
```

정리하면 이렇다.

| 커밋 | 내가 한 일 | main에 들어간 길 |
|------|-----------|------------------|
| 6fded1c 첫번째 파일 | PR #2로 머지 | PR #2 (12:33) |
| b5e19bd 유사 서비스 추가 | PR 없이 `y-branch`에 push | 팀원이 12:44에 `y-branch`를 `K-branch`로 가져간 뒤, 9/10 PR #7로 |
| fc781ba 표 수정 | PR 없이 `y-branch`에 push | 없음 |

PR #2는 머지된 순간 끝난 PR이다. 그 뒤에 같은 브랜치로 push한 커밋은 **새 PR을 열지 않는 한 main으로 가는 길이 없다**([GitHub Docs — About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)). b5e19bd가 들어간 것은 팀원이 마침 4분 뒤 내 브랜치를 자기 브랜치로 합쳤기 때문이고, fc781ba는 그 머지보다 4분 늦었다. 내가 의도한 경로로 들어간 커밋은 6fded1c 하나뿐이었다.

## 결과 (Result)

| 항목 | 값 (git 기준) |
|------|---------------|
| 이날 내 커밋 | 3개 + PR 머지 1개 |
| `01-y-problem.md` 변경 | 42줄 추가 → 9줄 추가 → 1줄 수정 |
| main에 반영된 커밋 | 2개 (6fded1c, b5e19bd) |
| main에 반영되지 않은 커밋 | 1개 (fc781ba, 표 구분선 수정) |

배운 점은 두 가지다.

- **마크다운 표는 구분선 칸 수까지 맞아야 표다.** 열을 줄이거나 늘릴 때는 머리글, 구분선, 본문 행을 같이 센다.
- **머지된 PR의 브랜치에 계속 push하면 그 커밋은 떠 있는 상태가 된다.** 후속 수정은 새 PR로 올리고, 들어갔는지는 `git branch -a --contains <sha>`나 `git log origin/main..<브랜치>`로 확인한다.

## 더 학습하면 좋은 개념

- **GFM 명세의 표 규칙** — 칸 수, 정렬(`:---:`), 파이프 이스케이프까지 정해져 있다. 문서를 표 위주로 쓰는 팀이라면 한 번 읽어 둘 만하다.
- **`git log A..B` 범위 문법** — "B에는 있고 A에는 없는 커밋"을 보는 방법이다. 브랜치가 어디까지 합쳐졌는지 확인할 때 가장 빠르다.
- **브랜치 보호 규칙(branch protection)** — main에 PR로만 들어오게 강제하면, 이날처럼 다른 사람 브랜치를 거쳐 우연히 들어가는 경로를 줄일 수 있다.
- **markdownlint** — 표 칸 수 불일치 같은 형식 오류를 커밋 전에 잡아 주는 린터다. 문서 저장소에도 CI를 붙일 수 있다는 점에서 볼 만하다.

## 참고 자료

- [GFM Spec — Tables (extension)](https://github.github.com/gfm/#tables-extension-)
- [GitHub Docs — Organizing information with tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables)
- [GitHub Docs — About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Git — git-branch (`--contains`)](https://git-scm.com/docs/git-branch)
- [Git — git-merge](https://git-scm.com/docs/git-merge)
- [markdownlint (GitHub)](https://github.com/DavidAnson/markdownlint)
