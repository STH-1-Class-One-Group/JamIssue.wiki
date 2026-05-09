# JamIssue 1.1.3

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-12 |
| 태그 | `release-v1.1.3` |
| 기준 commit | `66fd3fd75e5054a6f4f6b02dcf4040794904c304` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.1.3 |
| 비교 기준 | `1.1.2 / f496345109c4695c65f18aca55778eed598f012a..release-v1.1.3` |

## 요약

1.1.3은 코드 품질 경고 정리와 운영 안정성 보강에 집중한 유지보수 릴리즈입니다.

## 사용자 관점 변화

- 사용자 기능을 크게 바꾸지 않고 서비스 신뢰도를 높이는 데 초점을 맞췄습니다.
- 신규 기능 릴리즈가 아니라 품질 경고와 유지보수 비용을 줄이기 위한 안정화 업데이트입니다.

## 운영/보안/품질 변화

- 사용되지 않는 변수, import, helper, dead file을 정리했습니다.
- smoke 스크립트와 API worker shell에서 CodeQL이 지적하던 불필요한 import/assignment 패턴을 정리했습니다.
- `naver_oauth` 에러 처리 경로의 redundant assignment와 empty except 경고를 제거했습니다.
- 축제 데이터 변환 코드에서 dead conditional branch를 걷어냈습니다.
- 테스트 코드의 sentinel 변수 패턴과 중복 import 패턴을 정리했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #119 | Clean up code quality warnings | `1eb67cd` | 명시된 closing issue 없음 |
| PR #120 | Reduce remaining code quality warnings | `7373209` | 명시된 closing issue 없음 |
| PR #121 | Reduce remaining frontend code quality findings | `e74b7f6` | 명시된 closing issue 없음 |
| PR #122 | Trim exact remaining quality findings | `688e176` | 명시된 closing issue 없음 |
| PR #123 | Fix exact useless conditional and empty except findings | `613a9dd` | 명시된 closing issue 없음 |
| PR #124 | Remove empty except in naver oauth | `66fd3fd` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy-pages`, `deploy-worker`, `deploy`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 신규 사용자 기능 추가 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
