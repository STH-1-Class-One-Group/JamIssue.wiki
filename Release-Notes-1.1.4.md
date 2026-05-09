# JamIssue 1.1.4

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-04-13 |
| 태그 | `release-v1.1.4` |
| 기준 commit | `a542c0d5b7f9787ce14b5dd1ec0f2213cc2b9969` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.1.4 |
| 비교 기준 | `1.1.3 / 66fd3fd75e5054a6f4f6b02dcf4040794904c304..release-v1.1.4` |

## 요약

1.1.4는 리팩토링 과정에서 일부 화면과 서버 응답에 섞인 UTF-8 깨짐 문구를 복구한 안정화 패치 릴리즈입니다.

## 사용자 관점 변화

- 댓글 작성, 수정, 삭제, 답글 관련 문구를 정상 한글로 복구했습니다.
- 삭제된 댓글 표시 문구와 확인 문구를 정상화했습니다.
- 알림 관련 오류 메시지와 관리자 장소 조회 오류 문구를 정상 한글로 복구했습니다.
- 잘못 인코딩된 사용자 노출 텍스트가 다시 보이지 않도록 관련 경로를 정리했습니다.

## 운영/보안/품질 변화

- UTF-8 표시 품질을 정상 상태로 되돌렸습니다.
- 문구 복구 범위는 사용자 노출 텍스트와 오류 메시지 중심입니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #125 | Refactor API client domain split | `70b731e` | 명시된 closing issue 없음 |
| PR #126 | Refactor FastAPI routers by domain | `2ca9e6f` | 명시된 closing issue 없음 |
| PR #127 | Refactor notification and admin repository data access | `d79513f` | 명시된 closing issue 없음 |
| PR #128 | Refactor MyPagePanel into section components | `64500c6` | 명시된 closing issue 없음 |
| PR #129 | Refactor app coordinator services | `77694b0` | 명시된 closing issue 없음 |
| PR #130 | Refactor app coordinator actions | `2152ca0` | 명시된 closing issue 없음 |
| PR #131 | Refactor profile and public bundle repositories | `8193cab` | 명시된 closing issue 없음 |
| PR #132 | Refactor review action boundaries | `d169944` | 명시된 closing issue 없음 |
| PR #133 | Refactor page stage view contracts | `c76fd83` | 명시된 closing issue 없음 |
| PR #134 | Refactor comment thread components | `e8c2753` | 명시된 closing issue 없음 |
| PR #135 | Fix broken UTF-8 copy | `a542c0d` | 명시된 closing issue 없음 |

## 검증 근거

- `backend`, `frontend`, `build`, `deploy-pages`, `deploy-worker`, `deploy`, `smoke`, `protected-smoke` 성공
- `Analyze (python)`, `Analyze (javascript-typescript)` 성공

## 제외 범위

- 기능 추가 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
