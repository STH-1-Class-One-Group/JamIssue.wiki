# JamIssue Wiki

JamIssue 운영, 개발, 설계, 리팩터링 인수인계 기준을 한곳에서 찾기 위한 위키입니다.

## 서비스 개요

- 서비스명: JamIssue
- 운영 웹: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- 운영 API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)
- 운영 구조: Cloudflare Pages + Cloudflare Worker + Supabase
- 운영 기준: Worker-first BFF, FastAPI는 local/fallback 성격
- 최신 정식 릴리즈: [1.2.8](Release-Notes-1.2.8)
- 최신 릴리즈 후보: [1.2.9](Release-Notes-1.2.9)

## 먼저 볼 문서

1. [릴리즈 노트](Release-Notes)
2. [1.2.9 릴리즈 후보](Release-Notes-1.2.9)
3. [1.2.8 릴리즈 노트](Release-Notes-1.2.8)
4. [개발 가이드](Development-Guide)
5. [배포 런북](Deploy-Runbook)
6. [데이터 운영](Data-Operations)
7. [아키텍처 개요](Architecture-Overview)
8. [API 호환성 정책](API-Compatibility-Policy)
9. [리팩터 로드맵](Refactor-Roadmap)

## 제품 기준 문서

- [도데카곤 개발 프레임워크](Dodecagon-Dev-Framework)
- [PRD 구현 현황](PRD-Compliance)
- [화면 명세](Screen-Spec)
- [커뮤니티 경로](Community-Routes)

## 배포와 운영 문서

- [릴리즈 노트](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [데이터 운영](Data-Operations)
- [트러블슈팅](Troubleshooting)

## 내부 설계 문서

- [아키텍처 개요](Architecture-Overview)
- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
- [알림 SSE 구조](Notification-SSE-Architecture)
- [코드 흐름 다이어그램](Code-Flow-Diagrams)
- [리팩터 로드맵](Refactor-Roadmap)

## 에이전트 작업 기준

다른 agent나 모델에게 작업을 넘길 때는 아래 문서를 먼저 전달합니다.

- [Agent Plan Template](Agent-Plan-Template)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)
- [GitHub Label Convention](GitHub-Label-Convention)

## Wiki-safe 작성 규칙

- 문서 링크는 [개발 가이드](Development-Guide)처럼 클릭 가능한 Wiki 링크를 사용합니다.
- 문서명을 백틱으로만 감싸 접근 불가능하게 만들지 않습니다.
- `.md` 확장자 대신 GitHub Wiki page slug를 링크합니다.
- 운영, 제품, 설계 문서는 한국어를 기본으로 작성합니다.
- agent 주입용 문서만 필요할 때 영어를 허용합니다.
- Mermaid 노드에는 따옴표를 사용해 GitHub 렌더링 실패를 줄입니다.

## 문서 보존 기준

위키 정리 작업은 내용을 줄이는 작업이 아닙니다.

보존해야 하는 것:

- 기존 의사결정
- 완료 판단 근거
- 운영 절차
- 체크리스트
- API, 배포, 보안 제약
- parent issue와 sub-issue 맥락

줄여야 하는 것:

- 중복 문장
- 깨진 인코딩
- 클릭되지 않는 문서명 나열
- GitHub Wiki에서 렌더링되지 않는 Mermaid 문법
