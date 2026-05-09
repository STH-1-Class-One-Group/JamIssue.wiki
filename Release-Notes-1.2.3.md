# JamIssue 1.2.3

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-16 |
| 태그 | `release-v1.2.3` |
| 기준 commit | `5b88096095748402c5de6438faaab8bcd2984d90` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.3 |
| 비교 기준 | `1.2.2 / 3c91ed488b17ccea689dd2a699a55c966ff6585b..release-v1.2.3` |

## 요약

1.2.3은 1.2.2 이후 누적된 구조 정리와 운영 안정화 내용을 반영한 유지보수 릴리즈입니다.

## 사용자 관점 변화

- 신규 사용자 기능 추가보다 기존 화면과 동작의 안정성 유지에 집중했습니다.
- 문서 링크를 Git-safe 상대 경로 기준으로 정리해 GitHub에서 문서 접근이 가능하도록 했습니다.
- GitHub Pages 중복 legacy 배포를 제거해 실제 운영 배포 흐름을 명확하게 했습니다.

## 운영/보안/품질 변화

- `repository_normalized`, `storage`, `config`, `repository_support`를 helper/module 단위로 분리했습니다.
- 리뷰 조회/쓰기, 알림, 관리자 요약, 스탬프, 프로필 관련 repository 경계를 정리했습니다.
- `useAppDataState`, `useAppBootstrapLifecycle`, `useAppRouteActions`, `useAppTabDataLoaders`, `useAppShellNavigation`의 책임을 분리했습니다.
- `MyPagePanel`, `FeedTab`, `CourseTab`, `ReviewList`, `MapTabStage` 등 화면 조합 책임을 줄였습니다.
- `sync-daejeon-events` 스크립트에서 fetch, normalize, upload, report 경계를 분리했습니다.
- unused import, unreachable code, redundant assignment, useless conditional, empty except 등 정적 분석 항목을 정리했습니다.

## 포함 PR / 커밋

- tag commit: `refactor: reduce navigation and loader coupling (#185)`
- GitHub Release 원문 기준 상세 PR 목록은 당시 Release에 미기록

## 검증 근거

- `backend`, `frontend`, `build`, `deploy-pages`, `deploy-worker`, `deploy`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 사용자 기능 추가보다 코드베이스 유지보수성 개선에 집중했습니다.
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
