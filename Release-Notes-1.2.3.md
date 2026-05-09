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

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #147 | Refactor normalized stamp and my-page repositories | `ee1b6ba` | 명시된 closing issue 없음 |
| PR #148 | Retire thin repository wrappers | `9b2bc9d` | 명시된 closing issue 없음 |
| PR #149 | Centralize storage backend wiring | `a810f3c` | 명시된 closing issue 없음 |
| PR #150 | Split startup seed policy | `fe2b831` | 명시된 closing issue 없음 |
| PR #151 | Add repository error contracts | `ce11b7e` | 명시된 closing issue 없음 |
| PR #152 | Refactor content query repository boundaries | `fc211f3` | 명시된 closing issue 없음 |
| direct commit | Refactor Daejeon event sync fetch and normalize boundaries | `d7ba63a` | 해당 없음 |
| direct commit | Refactor Daejeon event sync upload and reporting boundaries | `db8e53d` | 해당 없음 |
| direct commit | Refactor frontend types into domain modules | `b974d33` | 해당 없음 |
| direct commit | Refactor app bootstrap lifecycle boundaries | `53b6734` | 해당 없음 |
| direct commit | Refactor review write repository boundaries | `67657f7` | 해당 없음 |
| PR #158 | Refactor normalized repository admin delegation | `6d5309a` | 명시된 closing issue 없음 |
| PR #159 | Refactor app navigation helper boundaries | `8ffed01` | 명시된 closing issue 없음 |
| PR #160 | Refactor notification store action boundaries | `2052c35` | 명시된 closing issue 없음 |
| PR #161 | Fix repository_normalized unused utcnow import | `2259bb2` | 명시된 closing issue 없음 |
| PR #162 | Refactor my routes tab section composition | `53da9a4` | 명시된 closing issue 없음 |
| PR #163 | Refactor feed tab section composition | `8354422` | 명시된 closing issue 없음 |
| PR #164 | Refactor global notification center boundaries | `0385e6b` | 명시된 closing issue 없음 |
| PR #165 | Refactor review list rendering boundaries | `36603f9` | 명시된 closing issue 없음 |
| PR #166 | Refactor floating back button behavior | `bbe79a6` | 명시된 closing issue 없음 |
| PR #167 | Refactor course tab rendering | `f3a7edc` | 명시된 closing issue 없음 |
| PR #168 | Refactor my feed tab editing | `4b69b95` | 명시된 closing issue 없음 |
| PR #169 | Refactor my page panel states | `cae49e2` | 명시된 closing issue 없음 |
| PR #170 | Refactor map tab stage composition | `c25da24` | 명시된 closing issue 없음 |
| PR #171 | Refactor app page stage content | `8dfcd1a` | 명시된 closing issue 없음 |
| PR #172 | Refactor place detail sheet responsibilities | `d326f51` | 명시된 closing issue 없음 |
| PR #173 | Refactor app route state orchestration | `13522b6` | 명시된 closing issue 없음 |
| PR #174 | Refactor app view models | `43d0ab2` | 명시된 closing issue 없음 |
| PR #175 | Refactor bootstrap effect runtime helpers | `f36684a` | 명시된 closing issue 없음 |
| PR #176 | Refactor roadmap banner preview data flow | `3e39446` | 명시된 closing issue 없음 |
| PR #177 | Refactor comment thread item interactions | `127d56d` | 명시된 closing issue 없음 |
| PR #178 | Refactor naver map helper responsibilities | `c5dad51` | 명시된 closing issue 없음 |
| PR #179 | Repair solid maintenance hotspots | `22e5082` | 명시된 closing issue 없음 |
| PR #180 | Slim normalized repository facade | `f9b0ebf` | 명시된 closing issue 없음 |
| PR #181 | Split storage core helpers | `aedde22` | 명시된 closing issue 없음 |
| PR #182 | Extract config helper modules | `d3b97b5` | 명시된 closing issue 없음 |
| PR #183 | Refactor repository support helpers | `f80a9d1` | 명시된 closing issue 없음 |
| PR #184 | Refactor app state coupling | `e899b95` | 명시된 closing issue 없음 |
| PR #185 | Refactor navigation and loader coupling | `5b88096` | 명시된 closing issue 없음 |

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
