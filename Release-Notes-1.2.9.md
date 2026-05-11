# JamIssue 1.2.9

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-11 |
| 태그 | `release-v1.2.9` |
| 기준 commit | `6385c2172d17bb3e22794dd21619409ebef00acd` |
| GitHub Release | [JamIssue 1.2.9](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.9) |
| 비교 기준 | `1.2.8 / ee7bde3f76f0d700ff774e2527b2061ce68d0108` 이후 |
| 재발행 사유 | 실제 코드 기준 재검증에서 확인된 Worker interface-locality 미완료 항목 보정 |

## 요약

1.2.9는 1.2.8 이후의 refactoring release입니다. 신규 사용자 기능보다 운영 안정성, 유지보수성, SOLID 경계 강화를 목표로 합니다.

주요 축은 두 가지입니다.

- `TSK-002`: 레포 전역 하드코딩 수치와 좌표를 config/token 계층으로 분리
- `TSK-003`: public API contract는 중앙에 유지하고 내부 구현 인터페이스는 소유 모듈 근처로 이동

최초 1.2.9 발행 이후 문서가 아니라 실제 코드 기준으로 다시 확인한 결과, Worker route runtime이 Supabase row/mapper 경계를 일부 노출하고 있었고 일부 Worker service constructor dependency contract가 `any`로 남아 있었습니다. PR #270에서 이를 보정했고, PR #271에서 문서 추적성을 갱신한 뒤 같은 태그를 final SHA 기준으로 재발행했습니다.

## 사용자 관점 변화

- 새로 학습해야 할 화면, 버튼, 문구, 사용 흐름 변화는 없습니다.
- 지도, 리뷰, 커뮤니티, OAuth 사용 흐름은 기존과 동일하게 유지했습니다.
- 사용자-facing copy, API path, response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않았습니다.
- 이번 버전은 기능 추가 릴리즈가 아니라 내부 구조 안정화 릴리즈입니다.

## 운영/보안/품질 변화

- 지도 marker 선택 업데이트와 관련 수치 config 분리로 지도 상호작용 로직의 유지보수성과 회귀 방지 근거를 개선했습니다.
- production numeric literal이 새로 들어오면 `check:numeric-literals`에서 검출되도록 품질 게이트를 유지합니다.
- Worker runtime/service/data contract가 central `types.ts`로 되돌아가지 않도록 source-quality gate를 강화했습니다.
- `RouteRuntime`이 Supabase row, static base row loader, mapper를 직접 노출하지 못하도록 source-quality gate를 추가했습니다.
- `/api/courses/curated`는 `loadCuratedCourses(env)` use-case 경계로 감싸 route handler가 row/mapper를 직접 조립하지 않게 했습니다.
- Worker service constructor dependency가 `any`로 회귀하지 못하도록 source-quality gate를 추가했습니다.
- 테스트가 global Worker type barrel에서 local contract를 import하지 못하도록 source-quality gate를 추가했습니다.
- `src/components`와 `src/hooks`의 root `src/types.ts` barrel import를 0개로 유지합니다.
- FastAPI active app code의 `.models` compatibility facade import를 0개로 유지합니다.
- Dependabot open alert와 Code scanning open alert는 GitHub API 기준 0건으로 확인했습니다.

## 포함 PR / 커밋

### 선행 최적화

| PR | 내용 | Main merge SHA |
| --- | --- | --- |
| [#237](https://github.com/STH-1-Class-One-Group/JamIssue/pull/237) | Naver Map marker selection update 최적화 | `ee6cf17cbe5dc2ac189d1486b2ae31ed7754c750` |

### TSK-002 Config hardening

| Issue | PR | 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#239](https://github.com/STH-1-Class-One-Group/JamIssue/issues/239) | [#246](https://github.com/STH-1-Class-One-Group/JamIssue/pull/246) | 하드코딩 수치 audit와 numeric literal gate | `e70ded4f21bd8f2e9a7fa0644d699e626c9a9897` |
| [#240](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240) | [#247](https://github.com/STH-1-Class-One-Group/JamIssue/pull/247), [#248](https://github.com/STH-1-Class-One-Group/JamIssue/pull/248) | 지도 좌표/마커 config 분리와 marker selection 회귀 테스트 | `141f27d1803e499dc74c49bccff2c272074aae1e`, `2597f982e1bff0ece06e98020f8cd624472721e4` |
| [#241](https://github.com/STH-1-Class-One-Group/JamIssue/issues/241) | [#249](https://github.com/STH-1-Class-One-Group/JamIssue/pull/249) | UI/layout token config 분리 | `1e87b79d113e0376345b5985440f8496982b240b` |
| [#242](https://github.com/STH-1-Class-One-Group/JamIssue/issues/242) | [#250](https://github.com/STH-1-Class-One-Group/JamIssue/pull/250) | frontend runtime limit config 분리 | `a20928a7ed64dd88fd91c3b6b9eb85781c1c15be` |
| [#243](https://github.com/STH-1-Class-One-Group/JamIssue/issues/243) | [#251](https://github.com/STH-1-Class-One-Group/JamIssue/pull/251) | Worker runtime config 분리 | `3bcbbc4fd9e28d3b70f4899461e95dafbb7eb9e4` |
| [#244](https://github.com/STH-1-Class-One-Group/JamIssue/issues/244) | [#252](https://github.com/STH-1-Class-One-Group/JamIssue/pull/252) | FastAPI runtime config boundary 정리 | `08bfdcfa9071b69bf84e33828b27f608529ea2b7` |
| [#245](https://github.com/STH-1-Class-One-Group/JamIssue/issues/245) | [#253](https://github.com/STH-1-Class-One-Group/JamIssue/pull/253) | config hardening 문서와 릴리즈 추적성 | `8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9` |

### TSK-003 Interface locality hardening

| Issue | PR | 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#255](https://github.com/STH-1-Class-One-Group/JamIssue/issues/255) | [#262](https://github.com/STH-1-Class-One-Group/JamIssue/pull/262) | interface-locality audit와 기준선 | `852728bda993710c09de8adb07711be0d5cb5968` |
| [#256](https://github.com/STH-1-Class-One-Group/JamIssue/issues/256) | [#263](https://github.com/STH-1-Class-One-Group/JamIssue/pull/263) | Worker runtime/service contract locality | `5d88d6a15536c6ac04ed58bc4d26ca43d01ad8d7` |
| [#257](https://github.com/STH-1-Class-One-Group/JamIssue/issues/257) | [#264](https://github.com/STH-1-Class-One-Group/JamIssue/pull/264), [#265](https://github.com/STH-1-Class-One-Group/JamIssue/pull/265) | Worker data row/DTO contract locality | `23b65010575e3f033dff44ec04f6801199b02ce8`, `3464b303004ca6409ca4c1b2d1ed96b313844cd5` |
| [#258](https://github.com/STH-1-Class-One-Group/JamIssue/issues/258) | [#266](https://github.com/STH-1-Class-One-Group/JamIssue/pull/266) | Frontend stage prop locality | `b7140db222b99cbc15c88e1eaefc0d2f1fc0202e` |
| [#259](https://github.com/STH-1-Class-One-Group/JamIssue/issues/259) | [#267](https://github.com/STH-1-Class-One-Group/JamIssue/pull/267) | Frontend type import locality | `d589761066188632a72f6adbb6b6099b61fd8a35` |
| [#260](https://github.com/STH-1-Class-One-Group/JamIssue/issues/260) | [#268](https://github.com/STH-1-Class-One-Group/JamIssue/pull/268) | FastAPI contract import locality | `3242d0ae6fa88c617f0bbcc681b469926fd06c31` |
| [#261](https://github.com/STH-1-Class-One-Group/JamIssue/issues/261) | [#269](https://github.com/STH-1-Class-One-Group/JamIssue/pull/269) | 1.2.9 docs/release traceability 1차 정리 | `f765939d78558e6f1fbb9fd575f4412c49842951` |

### 재검증 및 보정

| Issue | PR | 내용 | Main merge SHA |
| --- | --- | --- | --- |
| [#255](https://github.com/STH-1-Class-One-Group/JamIssue/issues/255), [#256](https://github.com/STH-1-Class-One-Group/JamIssue/issues/256), [#257](https://github.com/STH-1-Class-One-Group/JamIssue/issues/257) | [#270](https://github.com/STH-1-Class-One-Group/JamIssue/pull/270) | Worker type import, RouteRuntime row/mapper leak, service constructor `any` dependency 보정 | `da277d7f446198912cbfed2dffb5980cffeef2ea` |
| [#261](https://github.com/STH-1-Class-One-Group/JamIssue/issues/261) | [#271](https://github.com/STH-1-Class-One-Group/JamIssue/pull/271) | 1.2.9 재발행 추적성 문서 보정 | `6385c2172d17bb3e22794dd21619409ebef00acd` |

## 검증 근거

- Final main SHA: `6385c2172d17bb3e22794dd21619409ebef00acd`
- GitHub Release: [release-v1.2.9](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.9)
- main CI: [25646085108](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25646085108)
- production-smoke: [25646085079](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25646085079)
- CodeQL: [25646084766](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25646084766), [25646084919](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25646084919)
- Security: Dependabot open alert 0건, Code scanning open alert 0건
- Local validation on PR #270: `npm.cmd run check:numeric-literals`, `npm.cmd run lint`, `npm.cmd run typecheck`, `npm.cmd run test:unit`, `npm.cmd run build`, `git diff --check`, UTF-8 integrity check, backend `pytest` 통과

## 제외 범위

- 신규 사용자 기능은 포함하지 않았습니다.
- API path/response shape, DB schema, OAuth provider 성공 경로를 변경하지 않았습니다.
- 사용자-facing copy 변경과 시각 redesign은 포함하지 않았습니다.
- 1.2.9 이후 새 기능 또는 별도 운영자 기능은 포함하지 않았습니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [리팩터 로드맵](Refactor-Roadmap)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [API 호환성 정책](API-Compatibility-Policy)
