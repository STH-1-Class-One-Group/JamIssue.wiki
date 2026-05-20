# MSA 서비스 소유권

JamIssue는 MSA 전환을 위해 레포를 서비스 단위로 분리합니다. 이 문서는 `STH-1-Class-One-Group/JamIssue` Web Front service가 무엇을 소유하고, 어떤 책임을 다른 서비스 레포로 넘겼는지 정의합니다.

## 결론

`STH-1-Class-One-Group/JamIssue`는 **Web Front service 레포**입니다.

`SPA`는 이 서비스의 구현 방식입니다. 레포 분리의 목적은 SPA 자체가 아니라, Web Front, Backend/API, Admin/Data 책임을 분리해 MSA 운영 경계를 명확하게 만드는 것입니다.

## 서비스 분리

| 서비스 | 레포 | 책임 |
| --- | --- | --- |
| Web Front service | `STH-1-Class-One-Group/JamIssue` | 사용자-facing React Web Front, Cloudflare Pages, public env, consumer-side API contract |
| Backend/API service | `ClarusIubar/JamIssue_admin` | Cloudflare Worker/API 구현, OAuth/session, provider-side API contract, runtime secret |
| Admin/Data service | `ClarusIubar/JamIssue_admin` | 관리자 기능, DB schema/migration, 데이터 운영, service-role 작업 |

## Web Front service가 소유하는 것

- React Web Front source
- Cloudflare Pages 배포 설정
- public client environment
- API base URL 설정
- `src/api` consumer client
- `src/types` consumer DTO
- Web Front build/typecheck/lint/smoke/UI test
- Web Front Wiki와 README

## Web Front service가 소유하지 않는 것

- API endpoint 구현
- Cloudflare Worker route handler
- OAuth callback/session 발급 규칙
- Supabase schema/migration
- service-role key 작업
- 관리자 서비스 화면과 운영 기능
- provider-side API contract test

## API contract 기준

Web Front service는 API를 구현하지 않습니다. Web Front는 `ClarusIubar/JamIssue_admin`이 제공하는 API contract를 소비합니다.

- Consumer-side contract: 이 레포의 `src/api`, `src/types`
- Provider-side contract: `ClarusIubar/JamIssue_admin`
- API base URL: `https://api.daejeon.jamissue.com`

Endpoint path, request payload, response shape, auth/session semantics가 바뀌면 provider-side contract 변경입니다. 해당 변경은 `ClarusIubar/JamIssue_admin`에서 먼저 확정하고, 이 레포는 그 변경에 맞춰 consumer client와 DTO를 수정합니다.

## 문서 작성 규칙

- 소유권/아키텍처 문맥에서는 `Web Front service`라고 씁니다.
- 구현 방식 설명이 필요할 때만 `React SPA`라고 씁니다.
- SPA만 담당하는 레포라는 표현은 사용하지 않습니다.
- backend/API/Worker/DB/admin의 정본 문서는 `ClarusIubar/JamIssue_admin`으로 연결합니다.
