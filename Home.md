# JamIssue Web Front Wiki

이 위키는 `STH-1-Class-One-Group/JamIssue` Web Front service 레포의 운영 문서입니다.

JamIssue는 MSA 전환을 위해 레포를 서비스 단위로 분리했습니다. 이 레포의 현재 역할은 **JamIssue 공개 Web Front service**입니다. React SPA는 이 서비스의 구현 방식이며, 레포 소유권 기준은 Web Front service입니다.

Backend API, Cloudflare Worker, DB schema/migration, 관리자 서비스, provider-side API contract의 정본은 `ClarusIubar/JamIssue_admin`에서 관리합니다.

## MSA 서비스 분리 기준

| 서비스 | 소유 범위 |
| --- | --- |
| Web Front service | 공개 React Web Front, Cloudflare Pages, public env, consumer-side API contract |
| Backend/API service | Cloudflare Worker/API 구현, OAuth/session, provider-side API contract, runtime secret |
| Admin/Data service | 관리자 기능, DB schema/migration, 데이터 운영, service-role 작업 |

## 현재 레포 역할

- 공개 Web Front service
- React SPA 구현
- Cloudflare Pages 배포 대상
- public client environment 관리
- JamIssue API consumer-side contract
- Web Front build, typecheck, smoke, UI 테스트

## 이 레포에서 하지 않는 일

- Backend API 구현
- Cloudflare Worker 배포
- Supabase service-role 작업
- DB schema/migration 관리
- OAuth secret 또는 backend runtime secret 관리
- 관리자 서비스 운영

위 항목은 `ClarusIubar/JamIssue_admin`에서 관리합니다.

## 운영 엔드포인트

- Web Front: [https://daejeon.jamissue.com](https://daejeon.jamissue.com)
- Backend API: [https://api.daejeon.jamissue.com](https://api.daejeon.jamissue.com)
- Web Pages project: `daejeon-jamissue-pages`
- API source of truth: `ClarusIubar/JamIssue_admin`

## 먼저 볼 문서

1. [MSA 서비스 소유권](MSA-Service-Ownership)
2. [배포 런북](Deploy-Runbook)
3. [아키텍처 개요](Architecture-Overview)
4. [API 호환성 정책](API-Compatibility-Policy)
5. [개발 가이드](Development-Guide)
6. [트러블슈팅](Troubleshooting)
7. [릴리즈 노트](Release-Notes)

## 릴리즈 상태

- 최신 릴리즈 노트: [1.3.2](Release-Notes-1.3.2)
- 1.3.2의 핵심 의미: KTO 관광장소 contract를 Worker public API로 소비하고 행사 탭 내부 관광장소 축을 추가했습니다. PR #391은 `typescript-coverage-95`에 병합됐으며 `main` 병합으로 표기하지 않습니다.

## 문서 정본 기준

- Web Front 운영, Pages 배포, React SPA 라우팅, public env, Web smoke: 이 위키
- Backend API, Worker, DB, secrets, admin service, provider-side contract test: `ClarusIubar/JamIssue_admin` 위키와 이슈
- 이관 작업 source of truth: GitHub issue, PR, Actions run, Wiki evidence
