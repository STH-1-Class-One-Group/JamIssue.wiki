# JamIssue Web Front Wiki

이 위키는 `STH-1-Class-One-Group/JamIssue` Web Front service 레포의 운영, 개발, 설계, QA 추적성 문서입니다.

JamIssue는 MSA 전환을 위해 레포를 서비스 단위로 분리했습니다. 이 레포의 현재 역할은 **JamIssue 공개 Web Front service**입니다. React SPA는 구현 방식이며, 레포 소유권 기준은 Web Front service입니다.

Backend API, Cloudflare Worker, DB schema/migration, 관리자 서비스, provider-side API contract의 정본은 `ClarusIubar/JamIssue_admin`에서 관리합니다.

## 서비스 분리 기준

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
- UI/UX 기대 동작과 QA 추적성 관리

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
6. [화면 설계 기준](Screen-Spec)
7. [UI/UX QA 매트릭스](UI-UX-QA-Matrix)
8. [앱 전환 UI/UX 추적성](UI-UX-Redesign-Traceability)
9. [릴리즈 노트](Release-Notes)

## UI/UX 개편 상태

- 기준 parent issue: #380
- 현재 완료된 구현 PR: #396, #397, #398, #399, #400, #401
- 핵심 기준: `Status Safe Area -> App Header -> Sub Navigation -> Content -> Bottom Tab Bar`
- 하단 탭: `지도 / 행사 / 피드 / 코스 / 마이`
- QA 추적: [UI/UX QA 매트릭스](UI-UX-QA-Matrix)

## 릴리즈 상태

- 최신 릴리즈 노트: [1.3.2](Release-Notes-1.3.2)
- 앱 전환 UI/UX 개편은 1.3.x 후속 후보 문서화 대상으로 추적합니다.

## 문서 정본 기준

- Web Front 운영, Pages 배포, React SPA flow, public env, Web smoke: 이 위키
- Backend API, Worker, DB, secrets, admin service, provider-side contract test: `ClarusIubar/JamIssue_admin`
- 현재 작업 source of truth: GitHub issue, PR, Actions run, Wiki evidence
