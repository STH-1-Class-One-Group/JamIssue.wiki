# JamIssue 1.1.0

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-12 |
| 태그 | `release-v1.1` |
| 기준 commit | `78c4759758249a60bd76a83d630d51efbbbf35cc` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.1 |
| 비교 기준 | `1.0.0 / 47070fe0151451adb3beadf0238281ce7111b112..release-v1.1` |

## 요약

1.1.0은 앱 구조 안정화, 유지보수성 개선, 운영 검증 체계 강화에 초점을 맞춘 릴리즈입니다.

## 사용자 관점 변화

- 마이페이지에서 내가 발행한 코스를 코스 탭의 공개 코스로 바로 이동해 확인할 수 있도록 개선했습니다.
- 마이페이지 내부 탭 이동 시 특정 탭에서 화면이 튀는 스크롤 복원 문제를 수정했습니다.
- 마이 피드 영역에서 모바일 기준 액션 버튼 정렬이 어긋나던 문제를 수정했습니다.
- 방문 장소 피드, 스탬프, 공유 코스, 지역 축제와 장소 정보를 한 흐름 안에서 확인하는 모바일 웹 서비스 완성도를 높였습니다.

## 운영/보안/품질 변화

- 지도 화면과 코스 미리보기, 장소 선택 흐름의 내부 구조를 정리했습니다.
- `App.tsx`에 몰려 있던 책임을 여러 훅과 상태 경계로 분리했습니다.
- 리뷰, 댓글, 코스, 장소, 스탬프, 마이페이지, 부트스트랩 데이터 흐름의 서비스/리포지토리 경계를 단계적으로 분리했습니다.
- public smoke와 protected smoke를 구분해 배포 후 자동 검증 흐름을 강화했습니다.
- 운영/배포 문서와 리팩토링 로드맵을 현재 구조 기준으로 업데이트했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #76 | fix: restore weekly public-event-sync cron (#75) | `d076962` | #75 커밋 제목 참조 |
| PR #77 | Refactor map stage prop contracts | `cfa8bc8` | 명시된 closing issue 없음 |
| PR #78 | Refactor feed and my-page panel contracts | `94bbc23` | 명시된 closing issue 없음 |
| PR #79 | Refactor review service policy helpers | `73cd35b` | 명시된 closing issue 없음 |
| PR #80 | Test review state contracts | `db083ed` | 명시된 closing issue 없음 |
| PR #81 | refactor: split store domains and review repository facade | `8367b3d` | 명시된 closing issue 없음 |
| PR #82 | Refactor app store domains and page repository facade | `efbcd2c` | 명시된 closing issue 없음 |
| PR #83 | Refactor bootstrap status runtime store | `d363034` | 명시된 closing issue 없음 |
| PR #84 | Refactor bootstrap fetch responsibilities | `20bd0e0` | 명시된 closing issue 없음 |
| PR #85 | Add my-page route navigation into course tab | `aaba987` | 명시된 closing issue 없음 |
| PR #86 | Fix my-page route tab scroll jump | `22b1e6f` | 명시된 closing issue 없음 |
| PR #87 | fix: clean up mojibake strings | `e2be86b` | 명시된 closing issue 없음 |
| PR #88 | Refactor runtime store split | `1db07ac` | 명시된 closing issue 없음 |
| PR #89 | Refactor notification and admin wiring | `96334c0` | 명시된 closing issue 없음 |
| PR #90 | Extract app shell selector hooks | `6d32326` | 명시된 closing issue 없음 |
| PR #91 | Refactor my-page service boundary | `21e87bd` | 명시된 closing issue 없음 |
| PR #92 | Refactor stamp service boundary | `88b1212` | 명시된 closing issue 없음 |
| PR #93 | Refactor place service boundary | `3b7bf82` | 명시된 closing issue 없음 |
| PR #94 | Refactor course service boundary | `f7f24d9` | 명시된 closing issue 없음 |
| PR #95 | Refactor bootstrap service boundary | `0e3d580` | 명시된 closing issue 없음 |
| PR #96 | Remove remaining page service boundary | `bb8d0de` | 명시된 closing issue 없음 |
| PR #97 | Harden service facade contracts | `e488aa9` | 명시된 closing issue 없음 |
| PR #98 | Refresh backend refactor roadmap | `2240b7a` | 명시된 closing issue 없음 |
| PR #99 | Fix my-feed action button alignment | `9882513` | 명시된 closing issue 없음 |
| PR #100 | Refactor public and protected smoke checks | `b6fa28f` | 명시된 closing issue 없음 |
| PR #101 | Clean up broken encoding and dead code | `79a37ff` | 명시된 closing issue 없음 |
| PR #102 | Refactor app shell composition cleanup | `7b61883` | 명시된 closing issue 없음 |
| PR #103 | Cut over review service repository boundary | `500ce07` | 명시된 closing issue 없음 |
| PR #104 | Refactor auth, admin, notification, and account repository facades | `fed24b1` | 명시된 closing issue 없음 |
| PR #105 | Refactor app shell coordinator composition | `5f7df73` | 명시된 closing issue 없음 |
| PR #106 | Refactor NaverMap interaction boundaries | `2fd78f1` | 명시된 closing issue 없음 |
| PR #107 | Refactor app domain state selectors | `cdc6e5d` | 명시된 closing issue 없음 |
| PR #108 | Harden protected smoke contracts and docs | `3c1bfcf` | 명시된 closing issue 없음 |
| PR #109 | Refactor auth admin notification account service boundaries | `dbf7d4f` | 명시된 closing issue 없음 |
| PR #110 | Refactor app shell coordinator composition | `f61146e` | 명시된 closing issue 없음 |
| PR #111 | Refactor NaverMap viewport and status boundaries | `f2f5d8f` | 명시된 closing issue 없음 |
| PR #112 | Refactor grouped app domain state | `ed17e11` | 명시된 closing issue 없음 |
| PR #113 | Harden protected smoke contracts and docs (redo) | `5dd3c8e` | 명시된 closing issue 없음 |
| direct commit | [skip ci] docs: refresh root readme | `78c4759` | 해당 없음 |

## 검증 근거

- `frontend`, `backend`, `build`, `deploy-pages`, `deploy-worker`, `smoke`, `protected-smoke` 기준 검증된 상태로 기록됨

## 제외 범위

- 대규모 신규 기능 추가보다 구조 안정화 중심
- DB schema 변경 여부는 당시 Release에 별도 미기록

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
