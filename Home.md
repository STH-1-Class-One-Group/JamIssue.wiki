# JamIssue Wiki

## Agent Handoff And Planning
- [Agent Plan Template](Agent-Plan-Template)
- [Refactor Agent Handoff](Refactor-Agent-Handoff)
- [GitHub Label Convention](GitHub-Label-Convention)

JamIssue 운영 및 개발 문서를 한 곳에서 찾을 수 있도록 정리한 위키입니다.

## 서비스 개요
- 서비스: JamIssue
- 운영 웹: `https://daejeon.jamissue.com`
- 운영 API: `https://api.daejeon.jamissue.com`
- 배포 구조: Cloudflare Pages + Cloudflare Worker + Supabase

## 빠른 링크
- [Development Guide](Development-Guide)
- [Dodecagon Dev Framework](Dodecagon-Dev-Framework)
- [Architecture Overview](Architecture-Overview)
- [API Compatibility Policy](API-Compatibility-Policy)
- [PRD Compliance](PRD-Compliance)
- [Screen Spec](Screen-Spec)
- [Deploy Runbook](Deploy-Runbook)
- [Data Operations](Data-Operations)
- [Auth and Identity](Auth-and-Identity)
- [Community Routes](Community-Routes)
- [Notification SSE Architecture](Notification-SSE-Architecture)
- [Code Flow Diagrams](Code-Flow-Diagrams)
- [Refactor Roadmap](Refactor-Roadmap)
- [Troubleshooting](Troubleshooting)

## 문서 기준
### 제품 기준 문서
- `prd-compliance.md`
- `screen-spec.md`
- `community-routes.md`

### 배포 및 운영 문서
- `growgardens-deploy-runbook.md`
- `data-operations-runbook.md`

### 세부 설계 문서
- `notification-sse-architecture.md`
- `account-identity-schema.md`
- `code-flow-diagrams.md`
- `operations-refactor-roadmap.md`

## 운영 요약
- 기본 브랜치: `main`
- 실제 운영 배포: Cloudflare Pages + Cloudflare Worker
- 인증: 네이버, 카카오
- 데이터 저장: Supabase
- 문서-only 변경은 `[skip ci]` 운영을 사용

## 위키 사용 방식
- 운영 절차가 궁금하면 [Deploy Runbook](Deploy-Runbook)과 [Data Operations](Data-Operations)을 먼저 봅니다.
- 제품 구현 현황은 [PRD Compliance](PRD-Compliance)에서 확인합니다.
- 계정/로그인/탈퇴 규칙은 [Auth and Identity](Auth-and-Identity)를 기준으로 봅니다.
- 실시간 알림 흐름은 [Notification SSE Architecture](Notification-SSE-Architecture)에서 확인합니다.

## 추천 읽기 순서
1. [Development Guide](Development-Guide)
2. [Dodecagon Dev Framework](Dodecagon-Dev-Framework)
3. [Architecture Overview](Architecture-Overview)
4. [PRD Compliance](PRD-Compliance)
5. [Deploy Runbook](Deploy-Runbook)
6. [Data Operations](Data-Operations)
7. [Troubleshooting](Troubleshooting)
