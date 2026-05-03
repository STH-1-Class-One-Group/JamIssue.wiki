# JamIssue Wiki

JamIssue 운영, 개발, 설계, 리팩터링 인수인계를 한곳에서 찾기 위한 위키입니다.

## 서비스 개요

- 서비스명: JamIssue
- 운영 웹: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- 운영 API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)
- 운영 구조: Cloudflare Pages + Cloudflare Worker + Supabase
- 운영 기준: Worker-first BFF, FastAPI는 local/fallback 성격

## 먼저 읽을 문서

1. [개발 가이드](Development-Guide)
2. [배포 런북](Deploy-Runbook)
3. [데이터 운영](Data-Operations)
4. [아키텍처 개요](Architecture-Overview)
5. [API 호환성 정책](API-Compatibility-Policy)
6. [리팩터 로드맵](Refactor-Roadmap)

## 에이전트 작업 기준

에이전트에게 작업을 위임하거나 세션이 끊긴 뒤 이어서 작업할 때는 아래 문서를 먼저 읽습니다.

- [Agent Plan Template](Agent-Plan-Template)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)
- [GitHub 라벨 컨벤션](GitHub-Label-Convention)

Agent 문서는 토큰 효율과 주입 안정성을 위해 영어를 유지합니다. 그 외 운영/제품/설계 문서는 사람이 읽는 기준이므로 한글을 기본으로 합니다.

## 제품 기준 문서

- [도데카곤 개발 프레임워크](Dodecagon-Dev-Framework)
- [PRD 구현 현황](PRD-Compliance)
- [화면 명세](Screen-Spec)
- [커뮤니티 경로](Community-Routes)

## 배포와 운영 문서

- [배포 런북](Deploy-Runbook)
- [데이터 운영](Data-Operations)
- [트러블슈팅](Troubleshooting)

## 세부 설계 문서

- [아키텍처 개요](Architecture-Overview)
- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
- [알림 SSE 구조](Notification-SSE-Architecture)
- [코드 흐름 다이어그램](Code-Flow-Diagrams)
- [리팩터 로드맵](Refactor-Roadmap)

## Wiki-safe 작성 규칙

- 문서 링크는 예를 들어 [개발 가이드](Development-Guide)처럼 클릭 가능한 Wiki 링크를 사용합니다.
- 문서명을 백틱으로 감싸서 접근 불가능하게 만들지 않습니다.
- md 확장자 파일명 대신 GitHub Wiki 페이지 slug를 링크합니다.
- 사람용 문서는 한글을 기본으로 작성합니다.
- Agent 주입용 문서만 영어를 허용합니다.
- Mermaid 노드에는 따옴표를 사용해 GitHub 렌더링 실패를 줄입니다.

## 문서군별 역할

| 문서군 | 독자 | 목적 |
| --- | --- | --- |
| 운영/개발 기준 | 개발자, 운영자, agent | 작업과 배포를 안전하게 반복 |
| 제품/기획 기준 | 팀원, 기획 검토자 | 왜 이 기능과 UX를 선택했는지 설명 |
| 아키텍처/설계 | 개발자, app repo, reviewer | backend/API 계약과 구조를 이해 |
| 에이전트 인수인계 | agent, 다른 모델, 미래 세션 | 맥락 손실 없이 작업 재개 |

## 문서 복원 기준

위키 정리 작업은 내용을 줄이는 작업이 아닙니다.

정리할 때 유지해야 할 것:

- 기존 의사결정
- 완료 판단 근거
- 운영 절차
- 체크리스트
- API/배포/보안 제약
- parent issue와 sub-issue 맥락

줄여도 되는 것:

- 중복 문장
- 깨진 인코딩
- 클릭되지 않는 문서명 나열
- GitHub Wiki에서 렌더링되지 않는 Mermaid 문법
