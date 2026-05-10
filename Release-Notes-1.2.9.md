# JamIssue 1.2.9

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-11 |
| 태그 | `release-v1.2.9` |
| 기준 commit | `f765939d78558e6f1fbb9fd575f4412c49842951` |
| GitHub Release | [JamIssue 1.2.9](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.9) |
| 비교 기준 | `1.2.8 / ee7bde3f76f0d700ff774e2527b2061ce68d0108` 이후 |

## 요약

1.2.9는 1.2.8 이후의 refactoring release입니다. 신규 사용자 기능보다 운영 안정성, 유지보수성, SOLID 경계 강화를 목표로 합니다.

주요 축은 두 가지입니다.

- `TSK-002`: 레포 전역 하드코딩 수치와 좌표를 config/token 계층으로 분리
- `TSK-003`: public API contract는 중앙에 유지하고 내부 구현 인터페이스는 소유 모듈 근처로 이동

## 사용자 관점 변화

- 지도 marker 선택 업데이트와 관련 수치 config 분리로 지도 상호작용 유지보수성이 좋아졌습니다.
- 사용자-facing copy, API path, response shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않았습니다.
- 이번 버전은 기능 추가 릴리즈가 아니라 내부 구조 안정화 릴리즈입니다.

## 운영/보안/품질 변화

- production numeric literal이 새로 들어오면 `check:numeric-literals`에서 검출되도록 품질 게이트를 유지합니다.
- Worker runtime/service/data contract가 central `types.ts`로 되돌아가지 않도록 source-quality gate를 강화했습니다.
- `src/components`와 `src/hooks`의 root `src/types.ts` barrel import를 0개로 줄였습니다.
- FastAPI active app code의 `.models` compatibility facade import를 0개로 줄였습니다.
- main CI, production-smoke, CodeQL은 최종 main 기준 성공 상태를 확인했습니다.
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
| [#240](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240) | [#247](https://github.com/STH-1-Class-One-Group/JamIssue/pull/247), [#248](https://github.com/STH-1-Class-One-Group/JamIssue/pull/248) | 지도/좌표/마커 config 분리와 marker selection 회귀 테스트 | `141f27d1803e499dc74c49bccff2c272074aae1e`, `2597f982e1bff0ece06e98020f8cd624472721e4` |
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
| [#261](https://github.com/STH-1-Class-One-Group/JamIssue/issues/261) | [#269](https://github.com/STH-1-Class-One-Group/JamIssue/pull/269) | 1.2.9 docs/release traceability | `f765939d78558e6f1fbb9fd575f4412c49842951` |

## 검증 근거

- main CI: [25632031588](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25632031588)
- production-smoke: [25632031596](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25632031596)
- CodeQL: [25632031285](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25632031285), [25632031299](https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25632031299)
- Security: Dependabot open alert 0건, Code scanning open alert 0건
- Local validation: `check:numeric-literals`, `lint`, `typecheck`, `test:unit`, `build`, `git diff --check`, UTF-8 integrity check
- FastAPI validation: `..\.tools\python313\python.exe -m pytest tests`

## 제외 범위

- 신규 사용자 기능은 포함하지 않습니다.
- 신규 사용자 기능은 포함하지 않습니다.
- API path/response shape, DB schema, OAuth provider 성공 경로를 변경하지 않았습니다.
- 사용자-facing copy 변경과 시각 redesign은 포함하지 않았습니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [리팩터 로드맵](Refactor-Roadmap)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [API 호환성 정책](API-Compatibility-Policy)
