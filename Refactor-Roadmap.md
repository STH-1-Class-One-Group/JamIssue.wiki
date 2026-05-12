# 리팩터 로드맵

JamIssue는 운영 가능한 기능 구현 상태를 넘어, 웹/앱이 함께 신뢰할 수 있는 백엔드와 유지보수 가능한 프론트 구조를 목표로 리팩터링을 진행합니다.

현재 운영 구조는 Worker-first BFF + React SPA + Supabase이며, FastAPI는 local/fallback 성격으로 유지합니다.

## 작업 원칙

- parent issue는 roadmap/context 컨테이너입니다.
- 실제 구현은 child issue별 목적형 브랜치와 PR에서만 진행합니다.
- 브랜치명에는 이슈 번호나 도구 접두사를 넣지 않습니다.
- 사용자-facing copy, API path/response shape, DB schema, Kakao/Naver OAuth 성공 경로는 명시 범위가 아니면 변경하지 않습니다.
- 체크리스트는 PR 링크, merge SHA, CI 링크, 검증 결과 없이 닫지 않습니다.

## 현재 리팩터 Epic

### #199 Worker-first backend SOLID hardening

목표:

- Worker 운영 백엔드를 route, service/use-case, repository/adapter, mapper/assembler 기준으로 분리합니다.
- Supabase REST 직접 호출을 repository/adapter 경계로 제한합니다.
- Worker `index.ts`는 composition root, `routing.ts`는 dispatch 책임으로 제한합니다.

| Issue | 상태 | PR | Main merge SHA |
| --- | --- | --- | --- |
| [#200 Baseline audit and refactor gate](https://github.com/STH-1-Class-One-Group/JamIssue/issues/200) | 완료 | [#224](https://github.com/STH-1-Class-One-Group/JamIssue/pull/224) | `64bd982e1ca8880d81ff3e9608a77ab8f9ce06c3` |
| [#201 Worker contracts and dependency boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/201) | 완료 | [#225](https://github.com/STH-1-Class-One-Group/JamIssue/pull/225) | `4583b15985f832790e3399306f7ba2f7f4ac24a3` |
| [#202 Base data read-model split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/202) | 완료 | [#226](https://github.com/STH-1-Class-One-Group/JamIssue/pull/226) | `cdf774a4ec1ea39f332e9c8a3f0fe085c05e5bcc` |
| [#203 Review domain service split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/203) | 완료 | [#227](https://github.com/STH-1-Class-One-Group/JamIssue/pull/227) | `93d13f7ab58908727c291028486bd6b7159a26e7` |
| [#204 My/community/admin service boundaries](https://github.com/STH-1-Class-One-Group/JamIssue/issues/204) | 완료 | [#228](https://github.com/STH-1-Class-One-Group/JamIssue/pull/228) | `21dd8d58ac51ea3a980018e68261e493a47d7264` |
| [#205 Routing runtime cleanup](https://github.com/STH-1-Class-One-Group/JamIssue/issues/205) | 완료 | [#229](https://github.com/STH-1-Class-One-Group/JamIssue/pull/229) | `3da0fdd7bf9aafadd0aeaa5300169ddab7036fd3` |
| [#206 Docs and release traceability](https://github.com/STH-1-Class-One-Group/JamIssue/issues/206) | 완료 | [#230](https://github.com/STH-1-Class-One-Group/JamIssue/pull/230) | `0507f773dcd0fd97b1df74b675abaaf4a6c9501c` |

완료 기준:

- Worker route, service/use-case, repository/adapter, mapper 책임이 분리됨
- Kakao/Naver OAuth 성공 경로 유지
- API path/response shape 유지
- CI, CodeQL, UTF-8, typecheck, unit test 통과

### #238 Repo-wide numeric and coordinate config hardening

목표:

- 좌표, marker anchor, z-index, zoom, pan delay, geolocation radius, API cache TTL, upload limit, pagination, Worker/FastAPI runtime limit을 owner-specific config class 또는 CSS token으로 분리합니다.
- 새 production numeric literal은 allowlist 또는 config로 분류되지 않으면 `check:numeric-literals`에서 실패하도록 유지합니다.

| Issue | 상태 | PR | Main merge SHA |
| --- | --- | --- | --- |
| [#239 하드코딩 수치 audit와 품질 게이트 기준선](https://github.com/STH-1-Class-One-Group/JamIssue/issues/239) | 완료 | [#246](https://github.com/STH-1-Class-One-Group/JamIssue/pull/246) | `e70ded4f21bd8f2e9a7fa0644d699e626c9a9897` |
| [#240 지도/좌표/마커 Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240) | 완료 | [#247](https://github.com/STH-1-Class-One-Group/JamIssue/pull/247), [#248](https://github.com/STH-1-Class-One-Group/JamIssue/pull/248) | `141f27d1803e499dc74c49bccff2c272074aae1e`, `2597f982e1bff0ece06e98020f8cd624472721e4` |
| [#241 UI/layout token 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/241) | 완료 | [#249](https://github.com/STH-1-Class-One-Group/JamIssue/pull/249) | `1e87b79d113e0376345b5985440f8496982b240b` |
| [#242 Frontend runtime limit Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/242) | 완료 | [#250](https://github.com/STH-1-Class-One-Group/JamIssue/pull/250) | `a20928a7ed64dd88fd91c3b6b9eb85781c1c15be` |
| [#243 Worker runtime Config 분리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/243) | 완료 | [#251](https://github.com/STH-1-Class-One-Group/JamIssue/pull/251) | `3bcbbc4fd9e28d3b70f4899461e95dafbb7eb9e4` |
| [#244 FastAPI runtime Config 검토](https://github.com/STH-1-Class-One-Group/JamIssue/issues/244) | 완료 | [#252](https://github.com/STH-1-Class-One-Group/JamIssue/pull/252) | `08bfdcfa9071b69bf84e33828b27f608529ea2b7` |
| [#245 문서와 릴리즈 추적성 정리](https://github.com/STH-1-Class-One-Group/JamIssue/issues/245) | 완료 | [#253](https://github.com/STH-1-Class-One-Group/JamIssue/pull/253) | `8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9` |

완료 기준:

- frontend, Worker, FastAPI 기준 config class/token layer 분리
- numeric literal quality gate 추가
- 1.2.9 릴리즈 노트에 config hardening 축 기록

### #254 1.2.9 interface-locality 리팩터링

목표:

- 공용 타입을 제거하지 않고 public API DTO와 cross-domain model은 중앙에 유지합니다.
- runtime/service dependency, Supabase row, mapper input, stage/view props처럼 구현 내부에 가까운 인터페이스는 소유 모듈 근처로 이동합니다.

| Issue | 상태 | PR | Main merge SHA |
| --- | --- | --- | --- |
| [#255 interface-locality audit와 기준선](https://github.com/STH-1-Class-One-Group/JamIssue/issues/255) | 완료 | [#262](https://github.com/STH-1-Class-One-Group/JamIssue/pull/262) | `852728bda993710c09de8adb07711be0d5cb5968` |
| [#256 Worker runtime/service contract locality](https://github.com/STH-1-Class-One-Group/JamIssue/issues/256) | 완료 | [#263](https://github.com/STH-1-Class-One-Group/JamIssue/pull/263) | `5d88d6a15536c6ac04ed58bc4d26ca43d01ad8d7` |
| [#257 Worker data row/DTO contract locality](https://github.com/STH-1-Class-One-Group/JamIssue/issues/257) | 완료 | [#264](https://github.com/STH-1-Class-One-Group/JamIssue/pull/264), [#265](https://github.com/STH-1-Class-One-Group/JamIssue/pull/265) | `23b65010575e3f033dff44ec04f6801199b02ce8`, `3464b303004ca6409ca4c1b2d1ed96b313844cd5` |
| [#258 Frontend stage prop locality](https://github.com/STH-1-Class-One-Group/JamIssue/issues/258) | 완료 | [#266](https://github.com/STH-1-Class-One-Group/JamIssue/pull/266) | `b7140db222b99cbc15c88e1eaefc0d2f1fc0202e` |
| [#259 Frontend type import locality](https://github.com/STH-1-Class-One-Group/JamIssue/issues/259) | 완료 | [#267](https://github.com/STH-1-Class-One-Group/JamIssue/pull/267) | `d589761066188632a72f6adbb6b6099b61fd8a35` |
| [#260 FastAPI contract import locality](https://github.com/STH-1-Class-One-Group/JamIssue/issues/260) | 완료 | [#268](https://github.com/STH-1-Class-One-Group/JamIssue/pull/268) | `3242d0ae6fa88c617f0bbcc681b469926fd06c31` |
| [#261 1.2.9 docs/release traceability](https://github.com/STH-1-Class-One-Group/JamIssue/issues/261) | 완료 | [#269](https://github.com/STH-1-Class-One-Group/JamIssue/pull/269), [#271](https://github.com/STH-1-Class-One-Group/JamIssue/pull/271) | `f765939d78558e6f1fbb9fd575f4412c49842951`, `6385c2172d17bb3e22794dd21619409ebef00acd` |

실제 코드 기준 재검증 보정:

| Issue | 보정 PR | 보정 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#255](https://github.com/STH-1-Class-One-Group/JamIssue/issues/255), [#256](https://github.com/STH-1-Class-One-Group/JamIssue/issues/256), [#257](https://github.com/STH-1-Class-One-Group/JamIssue/issues/257) | [#270](https://github.com/STH-1-Class-One-Group/JamIssue/pull/270) | Worker test owner import, RouteRuntime row/mapper leak, service constructor `any` dependency 보정 | `da277d7f446198912cbfed2dffb5980cffeef2ea` |
| [#261](https://github.com/STH-1-Class-One-Group/JamIssue/issues/261) | [#271](https://github.com/STH-1-Class-One-Group/JamIssue/pull/271) | 1.2.9 재발행 추적성 문서 보정 | `6385c2172d17bb3e22794dd21619409ebef00acd` |

완료 기준:

- `deploy/api-worker-shell/types.ts`는 Worker primitive 중심으로 축소
- `src/components`와 `src/hooks`의 root `src/types.ts` import 0개
- FastAPI active app code의 `.models` facade import 0개
- `RouteRuntime`이 Supabase row, static base row loader, mapper를 노출하지 않음
- Worker service constructor dependency contract가 `any`로 회귀하지 않음
- Worker test가 global Worker type barrel에서 local contract를 import하지 않음
- source-quality gate가 위 회귀를 차단
- 1.2.9 릴리즈 노트와 parent/child issue evidence를 final SHA `6385c2172d17bb3e22794dd21619409ebef00acd` 기준으로 갱신

## 진행 중인 운영 리팩터 후속

### 프론트 store 도메인 분리

상태: 진행 중

완료된 부분:

- `review-ui-store` 1차 분리
- `my-page-store` 1차 분리
- `auth-store` 1차 분리
- `app-map-store` 1차 분리
- `app-route-store` 1차 분리
- `app-shell-runtime-store`, `app-page-runtime-store` 분리

남은 TODO:

- 기존 selector/action 사용처 매핑
- 컴포넌트별 store 의존 범위 최소화
- cross-cutting 상태의 `ui-shell` 또는 `app-shell` 유지 기준 결정

### FastAPI repository/service 잔여 정리

상태: 진행 중

완료된 부분:

- review/comment domain repository facade 1차 추가
- my-page, stamp, place, course, bootstrap service/repository 경계 분리
- `page_service.py`, `page_repository.py` 제거
- service facade 계약 테스트 추가
- JWT `crit` 헤더 거부 보안 회귀 복구
- repository 예외 계약 통일

남은 TODO:

- `repository_normalized.py` 공개 함수 목록 재분류
- profile 경계 분리 여부 결정
- facade별 import surface 재평가
- main 기준 dead code와 문서 drift 재점검

### #272 Worker residual boundary hardening

상태: 구현 완료, 문서 정리 진행 중

목표:

- 실제 Worker 코드 기준으로 남은 잔여 결합 지점을 제거합니다.
- `services/festivals.ts` 책임 과밀, mapper 계층의 `any` row 계약, handler contract 미정형화를 source-quality gate로 고정합니다.
- 사용자-facing copy, API path/response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않습니다.

| Issue | 상태 | PR | Main merge SHA | 완료 근거 |
| --- | --- | --- | --- | --- |
| [#273 Worker residual boundary audit and quality gates](https://github.com/STH-1-Class-One-Group/JamIssue/issues/273) | 완료 | [#279](https://github.com/STH-1-Class-One-Group/JamIssue/pull/279) | `5fddc64d0f8b8a1f94f3505d2fb911958aa49a35` | residual boundary inventory와 source-quality gate 기준선 |
| [#274 Worker festival service boundary split](https://github.com/STH-1-Class-One-Group/JamIssue/issues/274) | 완료 | [#280](https://github.com/STH-1-Class-One-Group/JamIssue/pull/280) | `cb04022cd5fd091ddf0c61d56726f8eb1f818975` | festival repository/mapper/import/cache/use-case 책임 분리 |
| [#275 Worker domain mapper row contracts](https://github.com/STH-1-Class-One-Group/JamIssue/issues/275) | 완료 | [#281](https://github.com/STH-1-Class-One-Group/JamIssue/pull/281) | `9852b88aafb2fadac60b9d7152e3acf56462d50f` | review/community/my mapper row contract 명시 |
| [#276 Worker service handler contract typing](https://github.com/STH-1-Class-One-Group/JamIssue/issues/276) | 완료 | [#282](https://github.com/STH-1-Class-One-Group/JamIssue/pull/282) | `1470968e80c0c63bfa4bbcce5024ee1e7580e314` | admin/stamp/notification/auth/review-interaction handler contract typing |
| [#277 Worker boundary traceability and release docs](https://github.com/STH-1-Class-One-Group/JamIssue/issues/277) | 완료 | [#283](https://github.com/STH-1-Class-One-Group/JamIssue/pull/283) | `a9338dc93e57dc61f008b5655b6604a30c98cde6` | Wiki, roadmap, 1.2.10 후보 릴리즈 노트 정리 |

검증 근거:

- main CI: [25652362768](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362768)
- production-smoke: [25652362938](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362938)
- CodeQL: [25652362433](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362433)
- Code Quality CodeQL: [25652362456](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25652362456)
- Dependabot open alert: 0건
- Code scanning open alert: 0건

남은 TODO:

- 1.2.10 정식 릴리즈 여부는 열린 PR/이슈/Security 상태를 다시 확인한 뒤 결정

### #286 Architecture and interface-locality regression hardening

상태: 구현 완료, 문서 정리 진행 중

목표:

- TSK-004 이후 정리한 Worker-first backend와 interface-locality 경계가 이후 작업에서 이전 구조로 회귀하지 않도록 fitness function을 보강합니다.
- 사용자-facing copy, API path/response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않습니다.

| Issue | 상태 | PR | Main merge SHA | 완료 근거 |
| --- | --- | --- | --- | --- |
| [#287 Architecture regression audit and gates](https://github.com/STH-1-Class-One-Group/JamIssue/issues/287) | 완료 | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | `7a9a08f71ed35efeccb52d790cd37af8700575da` | source-quality gate 기준선 |
| [#288 Frontend interface regression gates](https://github.com/STH-1-Class-One-Group/JamIssue/issues/288) | 완료 | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | `7a9a08f71ed35efeccb52d790cd37af8700575da` | `src/types` 역방향 import와 root type barrel 회귀 차단 |
| [#289 Worker review read persistence boundary](https://github.com/STH-1-Class-One-Group/JamIssue/issues/289) | 완료 | [#295](https://github.com/STH-1-Class-One-Group/JamIssue/pull/295) | `bbbc572f6fd6c6869d5ba2b810d82d452e458aad` | review read persistence repository 경계 |
| [#290 Worker source readability gate](https://github.com/STH-1-Class-One-Group/JamIssue/issues/290) | 완료 | [#293](https://github.com/STH-1-Class-One-Group/JamIssue/pull/293) | `7a9a08f71ed35efeccb52d790cd37af8700575da` | Worker line/statement-density 회귀 차단 |
| [#291 Frontend Naver map SDK contract](https://github.com/STH-1-Class-One-Group/JamIssue/issues/291) | 완료 | [#294](https://github.com/STH-1-Class-One-Group/JamIssue/pull/294) | `fc6e8b81f02e1409202c6c03fc5d377fb5503abf` | Naver map SDK `any` local contract 격리 |
| [#292 Architecture regression traceability docs](https://github.com/STH-1-Class-One-Group/JamIssue/issues/292) | 완료 | [#300](https://github.com/STH-1-Class-One-Group/JamIssue/pull/300) | `35f4152f5d638a9ebcb5db1836eb04e45c2d5088` | Wiki, roadmap, 1.2.11 후보 릴리즈 노트 정리 |
| [#296 Worker stamp persistence boundary](https://github.com/STH-1-Class-One-Group/JamIssue/issues/296) | 완료 | [#298](https://github.com/STH-1-Class-One-Group/JamIssue/pull/298) | `d8eff3e8d4ed26484f1735fbf4ee9ca3ef83fe4c` | stamp persistence repository 경계 |
| [#297 Worker notification persistence boundary](https://github.com/STH-1-Class-One-Group/JamIssue/issues/297) | 완료 | [#299](https://github.com/STH-1-Class-One-Group/JamIssue/pull/299) | `29b89092aeb6dd6dce07e4b09302edea8651564f` | notification persistence와 realtime publisher 경계 |

검증 근거:

- main CI: [25714238159](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714238159)
- production-smoke: [25714238174](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714238174)
- CodeQL: [25714237560](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714237560)
- Code Quality CodeQL: [25714237446](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25714237446)
- Dependabot open alert: 0건
- Code scanning open alert: 0건

남은 TODO:

- 1.2.11 정식 릴리즈 여부는 열린 PR/이슈/Security 상태를 다시 확인한 뒤 결정

## 중단 조건

아래 상황이면 리팩터링을 멈추고 범위를 재확인합니다.

- API response shape 변경 필요
- DB schema 변경 필요
- OAuth 성공 경로 변경 필요
- 사용자-facing copy 변경 필요
- 관리자 권한 모델 변경 필요
- 테스트 없는 대규모 이동 필요
- child issue에 없는 작업 발견

## 완료 평가 기준

- SOLID 평가가 설명 가능한 수준으로 개선되는가
- Worker 운영 backend가 안정적인 API provider로 유지되는가
- 다른 agent가 parent issue와 wiki만 보고 후속 작업을 이어갈 수 있는가
- CodeQL/Security/Quality finding이 새로 생기지 않는가
- 릴리즈 노트가 실제 PR, merge SHA, CI 근거와 맞는가
