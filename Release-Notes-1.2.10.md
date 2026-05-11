# JamIssue 1.2.10

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 후보 |
| 릴리즈 날짜 | 미정 |
| 태그 | 미발행 |
| 기준 commit | `1470968e80c0c63bfa4bbcce5024ee1e7580e314` |
| GitHub Release | 미발행 |
| 비교 기준 | `1.2.9 / 6385c2172d17bb3e22794dd21619409ebef00acd` 이후 |
| 후보 사유 | Worker 잔여 결합 지점 제거와 traceability 정리 |

## 요약

1.2.10 후보는 신규 기능 릴리즈가 아니라 Worker-first backend 잔여 경계 리팩터링 후보입니다. 
실제 코드 기준으로 확인된 
- `festivals.ts` 책임 과밀, 
- mapper 계층의 `any` row 계약, 
- admin/stamp/notification/auth/review-interaction handler contract 미정형화를 제거했습니다.

이번 후보의 기준은 평가 문구가 아니라 아래 코드 결합 지점입니다.

- festival import/query/cache/response 책임 분리
- review/community/my mapper row/read-model contract 명시
- admin/stamp/notification/auth/review-interaction handler env/body/deps contract 명시
- source-quality gate로 같은 회귀 재발 방지

## 사용자 관점 변화

- 새 화면, 새 버튼, 새 사용 흐름은 없습니다.
- 지도, 리뷰, 커뮤니티, 알림, 스탬프, OAuth 사용 흐름은 기존과 동일하게 유지했습니다.
- 사용자-facing copy, API path, response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않았습니다.
- 사용자는 기능 변화를 학습할 필요가 없고, 운영자는 같은 API 계약을 더 명확한 내부 경계 위에서 유지할 수 있습니다.

## 운영/보안/품질 변화

- `services/festivals.ts`의 public handler는 유지하고 내부 책임을 `festival-domain` 하위 repository/mapper/import/cache/use-case로 분리했습니다.
- review/community/my mapper의 `any[]`, `Map<any, any>` row 계약을 domain-local 타입으로 대체했습니다.
- admin handler의 `env:any`, `category:any` contract를 `WorkerEnv`, `WorkerAdminServiceDeps`, `unknown` narrowing으로 축소했습니다.
- auth/review-interactions의 `readJsonBody(): Promise<any>`를 `WorkerJsonRecord` 기반으로 축소했습니다.
- stamp/notification handler의 env/body/payload/id contract를 명시 타입으로 좁혔습니다.
- `test/unit/worker-source-quality.test.ts`가 festival boundary, mapper `any`, handler `env:any`/`Promise<any>` 회귀를 차단합니다.
- Dependabot open alert와 Code scanning open alert는 최신 구현 기준 0건입니다.

## 포함 PR / 커밋

| Issue | PR | 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#273](https://github.com/STH-1-Class-One-Group/JamIssue/issues/273) | [#279](https://github.com/STH-1-Class-One-Group/JamIssue/pull/279) | residual boundary audit와 source-quality gate 기준선 | `5fddc64d0f8b8a1f94f3505d2fb911958aa49a35` |
| [#274](https://github.com/STH-1-Class-One-Group/JamIssue/issues/274) | [#280](https://github.com/STH-1-Class-One-Group/JamIssue/pull/280) | festival service boundary split | `cb04022cd5fd091ddf0c61d56726f8eb1f818975` |
| [#275](https://github.com/STH-1-Class-One-Group/JamIssue/issues/275) | [#281](https://github.com/STH-1-Class-One-Group/JamIssue/pull/281) | domain mapper row contract typing | `9852b88aafb2fadac60b9d7152e3acf56462d50f` |
| [#276](https://github.com/STH-1-Class-One-Group/JamIssue/issues/276) | [#282](https://github.com/STH-1-Class-One-Group/JamIssue/pull/282) | service handler contract typing | `1470968e80c0c63bfa4bbcce5024ee1e7580e314` |
| [#277](https://github.com/STH-1-Class-One-Group/JamIssue/issues/277) | [#283](https://github.com/STH-1-Class-One-Group/JamIssue/pull/283) | Wiki, roadmap, release candidate traceability | TBD |

## 검증 근거

최신 구현 SHA `1470968e80c0c63bfa4bbcce5024ee1e7580e314` 기준:

- main CI: [25652362768](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362768)
- production-smoke: [25652362938](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362938)
- CodeQL: [25652362433](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362433)
- Code Quality CodeQL: [25652362456](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362456)
- Dependabot open alert: 0건
- Code scanning open alert: 0건

각 구현 PR에서 확인한 로컬 검증:

- `npm.cmd run check:numeric-literals`
- `npm.cmd run lint`
- `npm.cmd run typecheck`
- `npm.cmd run test:unit`
- `npm.cmd run build`
- `git diff --check`
- UTF-8 integrity check

## 제외 범위

- 신규 사용자 기능 추가 없음
- API path/response shape 변경 없음
- DB schema 변경 없음
- OAuth provider 성공 경로 변경 없음
- 사용자-facing copy 변경 없음
- FastAPI `repository_normalized.py` 잔여 정리 제외
- 브라우저 수준 E2E smoke 확장 제외

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [리팩터 로드맵](Refactor-Roadmap)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [API 호환성 정책](API-Compatibility-Policy)
