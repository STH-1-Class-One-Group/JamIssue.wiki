# JamIssue 1.2.7

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-05 |
| 태그 | `release-v1.2.7` |
| 기준 commit | `c6e1db0f36baeb7232c475ba35639a29133a12e9` |
| GitHub Release | https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.2.7 |
| 비교 기준 | `1.2.6 / 4da3cdba9243528d812af45f5198497be9700f5c..release-v1.2.7` |

## 요약

1.2.7은 피드, 코스, 마이페이지 리뷰 편집 화면의 불필요한 렌더링을 줄이고 리뷰 상태 갱신 및 네이버 로그인 콜백 구조를 정리한 성능/유지보수 패치입니다.

## 사용자 관점 변화

- 피드 리뷰 카드의 불필요한 재렌더를 줄였습니다.
- 피드 화면의 callback/object props 안정성을 개선해 `React.memo`가 실제로 동작하도록 정리했습니다.
- 마이페이지 내 피드 수정 중 입력 중인 카드 외의 다른 리뷰 카드가 함께 재렌더되는 문제를 줄였습니다.

## 운영/보안/품질 변화

- 코스/커뮤니티 경로 카드의 stable props 경계를 보강했습니다.
- 리뷰 수정/좋아요 반영 시 컬렉션 갱신 로직을 더 효율적으로 개선했습니다.
- 네이버 로그인 콜백 파라미터를 구조화해 백엔드 auth route/service 유지보수성을 높였습니다.
- `useEventCallback` 계약 테스트와 render-skip 회귀 테스트를 추가했습니다.

## 포함 PR / 커밋

| 구분 | 제목 | merge/tag SHA | 해결 이슈 |
| --- | --- | --- | --- |
| PR #207 | Optimize ReviewListItem to prevent unnecessary re-renders | `67b6a82` | 명시된 closing issue 없음 |
| PR #208 | Refactor Naver login callback to use structured query parameters | `3bfcc94` | 명시된 closing issue 없음 |
| PR #209 | Optimize and stabilize review patch updates in useReviewCollectionState | `f7c091f` | 명시된 closing issue 없음 |
| PR #210 | preserve React.memo in feed review list | `cb78b76` | 명시된 closing issue 없음 |
| PR #212 | Refactor render prop stability | `2aef09d` | 명시된 closing issue 없음 |
| PR #213 | Memoize MyFeedReviewCard to prevent list-wide re-renders on keystrokes | `c6e1db0` | 명시된 closing issue 없음 |

## 검증 근거

- Frontend checks passed
- Backend checks passed
- CodeQL checks passed
- Worker validation passed
- `deploy-worker`는 PR 조건상 skipped

## 제외 범위

- 사용자-facing copy 변경 없음
- 외부 API shape 변경 없음
- DB schema 변경 없음

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [배포 런북](Deploy-Runbook)
- [개발 가이드](Development-Guide)
- [리팩터 로드맵](Refactor-Roadmap)
- [API 호환성 정책](API-Compatibility-Policy)
