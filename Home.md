# JamIssue Web Front Wiki

이 위키는 `STH-1-Class-One-Group/JamIssue` 레포의 운영 문서입니다.

이 레포의 현재 역할은 **JamIssue 공개 Web Front SPA**입니다. 백엔드 API, Cloudflare Worker, DB schema/migration, 관리자 페이지, provider-side contract의 정본은 `ClarusIubar/JamIssue_admin`으로 이관되었습니다.

## 현재 레포 역할

- 공개 Web Front SPA
- Cloudflare Pages 배포 대상
- public client environment 관리
- JamIssue API contract 소비자
- Web Front build, typecheck, smoke, UI 테스트

## 이 레포에서 하지 않는 일

- Backend API 구현
- Cloudflare Worker 배포
- Supabase service-role 작업
- DB schema/migration 관리
- OAuth secret 또는 backend runtime secret 관리
- 관리자 페이지 운영

위 항목은 `ClarusIubar/JamIssue_admin`에서 관리합니다.

## 운영 엔드포인트

- Web Front: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- Backend API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)
- Web Pages project: `daejeon-jamissue-pages`
- API source of truth: `ClarusIubar/JamIssue_admin`

## 먼저 볼 문서

1. [배포 런북](Deploy-Runbook)
2. [아키텍처 개요](Architecture-Overview)
3. [API 호환성 정책](API-Compatibility-Policy)
4. [개발 가이드](Development-Guide)
5. [트러블슈팅](Troubleshooting)
6. [릴리즈 노트](Release-Notes)

## 릴리즈 상태

- 최신 정식 릴리즈: [1.3.0](Release-Notes-1.3.0)
- 1.3.0의 핵심 의미: Web Front SPA 전용 레포 전환, backend/provider 제거, GitHub Actions 재검증

## 문서 정본 기준

- Web Front 운영, Pages 배포, SPA 라우팅, public env, Web smoke: 이 위키
- Backend API, Worker, DB, secrets, admin web, contract provider test: `ClarusIubar/JamIssue_admin` 위키와 이슈
- 이관 작업의 source of truth: GitHub issue, PR, Actions run, Wiki evidence

