# JamIssue 1.2.9

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 후보 |
| 릴리즈 날짜 | 미정 |
| 태그 | 미발행 |
| 기준 commit | `8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9` |
| GitHub Release | 해당 없음 |
| 비교 기준 | `1.2.8 / ee7bde3f76f0d700ff774e2527b2061ce68d0108..8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9` |

## 요약

1.2.9 후보는 1.2.8 이후 레포 전역의 하드코딩 수치, 좌표, 위치, 시간, 용량, 레이아웃 값을 소유권 있는 config class 또는 CSS token으로 분리한 유지보수성 강화 릴리즈입니다.

## 사용자 관점 변화

- 지도 marker 선택 업데이트의 불필요한 전체 순회를 줄여 지도 반응성의 안정성을 높였습니다.
- 지도 중심, marker anchor, z-index, selection pan, 위치 정확도, upload limit, API cache TTL 같은 동작 수치를 이름 있는 config로 관리해 이후 UI와 앱 연동 변경의 회귀 가능성을 줄였습니다.
- 사용자-facing copy, API path, 응답 shape, DB schema, Kakao/Naver OAuth 성공 경로는 변경하지 않았습니다.

## 운영/보안/품질 변화

- production code에 새 numeric literal이 들어오면 allowlist 또는 config class로 분류하도록 `check:numeric-literals` 품질 게이트를 추가했습니다.
- Frontend map/geo, UI token, runtime limit, Worker runtime, FastAPI local/fallback runtime config 경계를 분리했습니다.
- Worker와 FastAPI의 운영 limit, cache TTL, session/cookie age, public data window, notification limit, stamp radius 같은 값을 domain별 config로 모았습니다.
- Wiki, runbook, release note, parent/child issue traceability를 `TSK-002` 기준으로 연결합니다.

## 포함 PR / 커밋

### 선행 최적화

- [PR #237](https://github.com/STH-1-Class-One-Group/JamIssue/pull/237): Naver Map marker selection update 최적화 (`ee6cf17cbe5dc2ac189d1486b2ae31ed7754c750`)

### TSK-002 Config hardening

- [PR #246](https://github.com/STH-1-Class-One-Group/JamIssue/pull/246): 하드코딩 수치 audit 기준선과 numeric literal gate 추가 (`e70ded4f21bd8f2e9a7fa0644d699e626c9a9897`) / [#239](https://github.com/STH-1-Class-One-Group/JamIssue/issues/239)
- [PR #247](https://github.com/STH-1-Class-One-Group/JamIssue/pull/247): 지도/좌표/마커 config 분리 (`141f27d1803e499dc74c49bccff2c272074aae1e`) / [#240](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240)
- [PR #248](https://github.com/STH-1-Class-One-Group/JamIssue/pull/248): marker selection O(1) 회귀 테스트 보강 (`2597f982e1bff0ece06e98020f8cd624472721e4`) / [#240](https://github.com/STH-1-Class-One-Group/JamIssue/issues/240)
- [PR #249](https://github.com/STH-1-Class-One-Group/JamIssue/pull/249): frontend UI token config 분리 (`1e87b79d113e0376345b5985440f8496982b240b`) / [#241](https://github.com/STH-1-Class-One-Group/JamIssue/issues/241)
- [PR #250](https://github.com/STH-1-Class-One-Group/JamIssue/pull/250): frontend runtime limit config 분리 (`a20928a7ed64dd88fd91c3b6b9eb85781c1c15be`) / [#242](https://github.com/STH-1-Class-One-Group/JamIssue/issues/242)
- [PR #251](https://github.com/STH-1-Class-One-Group/JamIssue/pull/251): Worker runtime config 분리 (`3bcbbc4fd9e28d3b70f4899461e95dafbb7eb9e4`) / [#243](https://github.com/STH-1-Class-One-Group/JamIssue/issues/243)
- [PR #252](https://github.com/STH-1-Class-One-Group/JamIssue/pull/252): FastAPI runtime config 중앙화 (`08bfdcfa9071b69bf84e33828b27f608529ea2b7`) / [#244](https://github.com/STH-1-Class-One-Group/JamIssue/issues/244)
- [PR #253](https://github.com/STH-1-Class-One-Group/JamIssue/pull/253): config hardening 문서와 릴리즈 추적성 정리 (`8d9065ab70e3dd61f6b01eaab30f1ed1a5c8a2e9`) / [#245](https://github.com/STH-1-Class-One-Group/JamIssue/issues/245)

## 검증 근거

- main CI 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25621829788
- production-smoke 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25621829780
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25621829451
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25621829510
- GitHub Security API 기준 open Dependabot alert 없음, open code scanning alert 없음.

## 제외 범위

- 정식 GitHub Release/tag 발행은 아직 하지 않았습니다.
- 새 사용자 기능은 포함하지 않습니다.
- API path/response shape, DB schema, OAuth provider 성공 경로는 변경하지 않았습니다.
- 사용자-facing copy 변경과 시각 redesign은 포함하지 않았습니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
