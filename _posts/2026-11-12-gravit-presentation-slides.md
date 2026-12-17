---
layout: post
title: "GRAVIT 발표 장표 모음: 팀 발표와 개인 발표 (팀 프로젝트 결과물)"
date: 2026-11-12 10:00:00 +0900
categories: [Project]
tags: [presentation, slides, lms, spring]
deploy_url: https://gravit-showcase.vercel.app/
team_slides:
  - "표지: GRAVIT, 부트캠프 팀 프로젝트를 위한 3D LMS"
  - "발표 순서"
  - "한 장 요약: 팀 프로젝트의 학습을 관리하는 3D LMS"
  - "주제는 우리가 겪고 있는 상황에서 시작했습니다"
  - "팀 프로젝트에서 반복된 세 가지 문제"
  - "대상 사용자는 팀원과 강사"
  - "프로젝트 목표: 일은 GitHub에서, 학습은 GRAVIT에서"
  - "GRAVIT은 팀 프로젝트를 위한 LMS입니다"
  - "서비스 구조는 한 줄로 이어집니다"
  - "데이터는 세 갈래로 흐릅니다"
  - "데이터 구조: 모든 데이터는 사무실에 속합니다"
  - "기술은 2주와 4명에 맞춰 골랐습니다"
  - "기술 선택: 버린 대안과 그 이유"
  - "핵심 서비스 흐름은 네 단계입니다"
  - "일의 흐름: 막힘이 먼저 보입니다"
  - "배움의 흐름: 토론이 학습이 됩니다"
  - "매일의 학습 활동이 기록으로 쌓입니다"
  - "회고 리포트: 배운 것이 글로 남습니다"
  - "강사 화면: 요청받은 학습만 돕습니다"
  - "기술 결정과 배운 점을 한 회고에"
  - "안정성은 자동 테스트로 확인했습니다"
  - "AI는 규칙을 먼저 만들고 그 안에서 썼습니다"
  - "기술적 도전: Snapshot 병목을 증거로 추적"
  - "Git 협업은 Issue에서 squash merge까지 한 길"
  - "역할 분담과 문서 관리"
  - "한계와 확장 가능성"
  - "시연은 한 학생의 흐름을 따라 5장면입니다"
  - "LIVE DEMO: GRAVIT을 직접 보여 드립니다"
  - "마무리: 막힘은 먼저 드러나고 배운 것은 글로 남습니다"
personal_slides:
  - "표지: GRAVIT 사무실을 지키는 백엔드"
  - "내가 맡은 범위"
  - "요구사항과 기능 명세"
  - "API 계약: 사무실 열기, 검사 순서까지 정했다"
  - "데이터 모델: 사무실 하나에 모든 것이 걸린다"
  - "DB 설계: 기록은 지우지 않고, 마지막엔 DB가 막는다"
  - "대안 비교: 왜 이 구조를 골랐나"
  - "사무실 번호만 바꿔 넣으면 어떻게 될까?"
  - "BE 구현: 사무실 열기가 실제로 남기는 것"
  - "강사는 지정된 사무실만, 정해진 쓰기만"
  - "로그아웃 없이 다른 계정으로 로그인하면?"
  - "수정 → 재검증 → 재발 방지"
  - "동기화 도중에 팀원이 자리를 옮기면?"
  - "조직기여: 동료가 그대로 쓰고, CI가 대신 챙긴다"
---

MODULE 2 팀 프로젝트 결과물인 GitHub 기반 3D 학습 플랫폼 **GRAVIT**의 1차 발표 장표를 모아 둔 글이다. 장표는 옆으로 넘겨 보고, 누르면 크게 열린다.

| 발표 | 내용 | 장수 |
|------|------|------|
| 팀 발표 | 문제 정의, 서비스 구조, 핵심 흐름, 협업 과정, 한계 | 29장 |
| 개인 발표 (양다연) | 인증 · 인가, 사무실, GitHub 동기화 백엔드와 디버깅 | 14장 |

개인 발표 내용을 글로 풀어 쓴 기록은 [GRAVIT 사무실을 지키는 백엔드]({{ site.baseurl }}{% post_url 2026-11-12-gravit-workspace-authorization %})에 있다. 결과물 모음은 [GRAVIT Showcase](https://gravit-showcase.vercel.app/), 코드는 [SamdoRyu/GRAVIT](https://github.com/SamdoRyu/GRAVIT) 저장소에 있다.

{% include slide-carousel.html title="팀 발표" prefix="team" dir="/assets/images/2026-11-12-gravit-slides/" slides=page.team_slides %}

{% include slide-carousel.html title="개인 발표" prefix="personal" dir="/assets/images/2026-11-12-gravit-slides/" slides=page.personal_slides %}
