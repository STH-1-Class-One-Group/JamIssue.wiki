# MSA Service Ownership

JamIssue는 서비스 책임을 Web Front, Backend/API, Admin/Data로 분리합니다. 이 문서는 `STH-1-Class-One-Group/JamIssue` 공개 저장소가 무엇을 소유하고 무엇을 소유하지 않는지 정의합니다.

## 결론

`STH-1-Class-One-Group/JamIssue`는 Web Front 공개 저장소입니다.

이 저장소는 production 웹 배포 저장소가 아닙니다. 공개 저장소에서 확인 가능한 배포 결과는 Cloudflare Pages preview와 build validation입니다. Production deploy와 production smoke는 private repo/CI가 소유합니다.

## 서비스 분리

| 서비스 | 저장소 범위 | 책임 |
| --- | --- | --- |
| Web Front service | public Web Front repo | 사용자-facing React Web Front, preview deploy, public env, consumer-side API contract |
| Backend/API service | private provider owner | Cloudflare Worker/API 구현, OAuth/session, provider-side API contract, runtime secret |
| Admin/Data service | private provider owner | 관리자 기능, DB schema/migration, 데이터 운영, service-role 작업 |

## Web Front service가 소유하는 것

- React Web Front source
- Cloudflare Pages preview deploy 설정
- public client environment
- API base URL 설정
- `src/api` consumer client
- `src/types` consumer DTO
- Web Front build/typecheck/lint/test
- Web Front Wiki와 README

## Web Front service가 소유하지 않는 것

- production deploy
- production smoke
- API endpoint 구현
- Cloudflare Worker route handler
- OAuth callback/session 발급 규칙
- Supabase schema/migration
- service-role key 작업
- 관리자 서비스 화면과 운영 기능
- provider-side API contract test

## API contract 기준

Web Front service는 API를 구현하지 않습니다. Web Front는 provider-side owner가 제공하는 API contract를 소비합니다.

- Consumer-side contract: 이 저장소의 `src/api`, `src/types`
- Provider-side contract: private provider owner
- API base URL: public runtime env로 주입

Endpoint path, request payload, response shape, auth/session semantics가 바뀌면 provider-side contract 변경입니다. 해당 변경은 provider owner에서 먼저 확정하고, 이 저장소는 그 변경에 맞춰 consumer client와 DTO를 수정합니다.

## 문서 작성 규칙

- 공개 문서는 이 저장소를 production deploy owner로 표현하지 않습니다.
- production 웹 확인은 public preview로 대체하지 않습니다.
- private repo 이름, URL, secret은 공개 문서에 쓰지 않습니다.
- 구현 방식 설명이 필요할 때만 `React SPA`라고 쓰고, 소유권 설명은 `Web Front service`라고 씁니다.
- backend/API/Worker/DB/admin 정본 문서는 공개 repo 문서가 아니라 provider owner 문서로 연결합니다.
