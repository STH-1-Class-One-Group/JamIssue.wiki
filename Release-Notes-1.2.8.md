# JamIssue 1.2.8 후보

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 후보 |
| 릴리즈 날짜 | 2026-05-09 |
| 태그 | 미발행 |
| 기준 commit | `cc1e2d15eec3d753cfd9630c09e71a5930d16144` |
| GitHub Release | 해당 없음 |
| 비교 기준 | `1.2.7 / c6e1db0f36baeb7232c475ba35639a29133a12e9..origin/main` |

## 요약

1.2.8 후보는 1.2.7 이후 렌더링 낭비를 더 줄이고, production secret 검증과 GitHub Security alert 대응을 포함해 Worker-first 백엔드 안정성을 보강한 릴리즈 후보입니다.

## 사용자 관점 변화

- 피드, 코스, 리뷰 탐색 흐름에서 불필요한 배열 복사와 렌더링 비용을 줄여 화면 반응성을 개선했습니다.
- 리뷰 목록과 마이페이지 편집 화면의 render-skip 경계를 보강해 입력 중 주변 카드가 함께 흔들리는 상황을 줄였습니다.
- 사용자-facing API path, 응답 shape, DB schema는 변경하지 않았습니다.

## 운영/보안/품질 변화

- Worker runtime contract, base data read-model, review domain, account/community/admin, routing runtime 경계를 route, service/use-case, repository/adapter, mapper/assembler 기준으로 정리했습니다.
- production/staging 환경에서 session/JWT secret을 명시적으로 요구하도록 검증을 강화했습니다.
- `postcss`를 `8.5.10`으로 올리고 Worker error response에서 stack/Error detail 노출을 차단해 Dependabot과 CodeQL open alert를 0건으로 정리했습니다.
- Worker tracked-source one-line blob 방지, route boundary, response shape, owner/403/security 회귀 테스트를 보강했습니다.

## 포함 PR / 커밋

- #214 Optimize review list re-renders: https://github.com/STH-1-Class-One-Group/JamIssue/pull/214
- #217 Review list performance follow-up: https://github.com/STH-1-Class-One-Group/JamIssue/pull/217
- #218 Production secret validation: https://github.com/STH-1-Class-One-Group/JamIssue/pull/218
- #219 Filter places test coverage: https://github.com/STH-1-Class-One-Group/JamIssue/pull/219
- #220 Optimize place lookup: https://github.com/STH-1-Class-One-Group/JamIssue/pull/220
- #223 Optimize review navigation lookup: https://github.com/STH-1-Class-One-Group/JamIssue/pull/223
- #224 Worker baseline refactor gate: https://github.com/STH-1-Class-One-Group/JamIssue/pull/224
- #225 Worker contract boundaries: https://github.com/STH-1-Class-One-Group/JamIssue/pull/225
- #226 Worker base data read-model split: https://github.com/STH-1-Class-One-Group/JamIssue/pull/226
- #227 Worker review domain service split: https://github.com/STH-1-Class-One-Group/JamIssue/pull/227
- #228 Worker account/community/admin boundaries: https://github.com/STH-1-Class-One-Group/JamIssue/pull/228
- #229 Worker routing runtime cleanup: https://github.com/STH-1-Class-One-Group/JamIssue/pull/229
- #230 Worker docs and release traceability: https://github.com/STH-1-Class-One-Group/JamIssue/pull/230
- #233 Fix GitHub security alerts: https://github.com/STH-1-Class-One-Group/JamIssue/pull/233
- #235 Fix remaining Dependabot and CodeQL alerts: https://github.com/STH-1-Class-One-Group/JamIssue/pull/235

## 검증 근거

- main CI 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25593507918
- production-smoke 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25593507921
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25593507688
- CodeQL 성공: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/25593507703
- GitHub Security API 기준 open Dependabot alert 없음, open code scanning alert 없음.

## 제외 범위

- 1.2.7에 포함된 PR #207~#213은 이번 후보 범위에서 제외합니다.
- 정식 GitHub Release/tag 생성은 아직 하지 않았습니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
