---
layout: post
title: "돌아올개 발표 장표 모음: 팀 발표와 개인 발표 (팀 프로젝트 결과물)"
date: 2026-12-10 10:00:00 +0900
categories: [Project]
tags: [presentation, slides, crm, spring]
team_slides:
  - "표지: 동물병원 재방문 관리 CRM 돌아올개"
  - "발표 순서"
  - "해결하려는 문제"
  - "시장 근거: 1인 원장 병원 71.8%, 강아지는 감소"
  - "기존 서비스 조사: 접종과 미용을 잇는 곳 없음"
  - "대상 사용자: 데스크 · 미용사 · 원장"
  - "해결책: 기억 대신 오늘의 연락 목록"
  - "서비스 구조"
  - "유스케이스: 누가 무엇을 하는가"
  - "업무 흐름: 0시 판정에서 다음 예정일까지"
  - "상태 흐름: 예정 항목과 예약"
  - "시연: 데스크의 아침부터 원장의 지표까지"
  - "14개 패키지, 4명이 동시에"
  - "AI 활용: 팀 규칙을 지키는 AI"
  - "기술적 도전"
  - "한계와 다음 단계"
  - "마무리"
personal_slides:
  - "표지: 도메인 순환 끊기 · 동시 저장 교착 없애기"
  - "담당 범위: 도메인"
  - "데이터 흐름: 예약 전날 안내 문자"
  - "기술 선택 근거: 문자 창구 위치"
  - "문제 → 해결 → 결과: 순환 의존성 제거"
  - "기능개선: 연락 저장만 잠금 순서가 달랐다"
  - "기술 선택 근거 · 성능 결과"
  - "정리: 규칙은 주인에게, 순서는 하나로"
---

MODULE 3 팀 프로젝트 결과물인 동물병원 재방문 관리 CRM **돌아올개**의 2차 발표 장표를 모아 둔 글이다. 장표는 옆으로 넘겨 보고, 누르면 원본 크기로 열린다.

| 발표 | 내용 | 장수 |
|------|------|------|
| 팀 발표 | 문제 정의, 사용자, 구조, 흐름, 협업, 한계 | 17장 |
| 개인 발표 (양다연) | 도메인 순환 끊기, 동시 저장 교착 없애기 | 8장 |

개인 발표 내용을 글로 풀어 쓴 기록은 [도메인 순환 의존성을 끊고 동시 저장 교착을 199회에서 0회로]({{ site.baseurl }}{% post_url 2026-12-10-doraolgae-domain-cycle-and-deadlock %})에 있다. 코드는 [DaDaYikSun/CRM](https://github.com/DaDaYikSun/CRM) 저장소에 있다.

{% include slide-carousel.html title="팀 발표" prefix="team" dir="/assets/images/2026-12-10-doraolgae-slides/" slides=page.team_slides %}

{% include slide-carousel.html title="개인 발표" prefix="personal" dir="/assets/images/2026-12-10-doraolgae-slides/" slides=page.personal_slides %}
