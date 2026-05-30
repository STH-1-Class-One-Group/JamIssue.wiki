# JamIssue 1.3.1

## 요약

1.3.1은 소셜 로그인과 계정 연동 contract를 정리한 Web Front 릴리즈입니다.

Backend/provider repo `ClarusIubar/JamIssue_admin`에서 provider contract가 확정된 뒤, Web Front는 비로그인 로그인과 로그인 상태 계정 연동을 명확히 분리했습니다.

## 릴리즈 메타

| 항목 | 값 |
| --- | --- |
| 상태 | 정식 릴리즈 |
| 릴리즈 날짜 | 2026-05-30 |
| 태그 | `release-v1.3.1` |
| 기준 commit | `be513bc475ba9e7470a8b945e8e9032e18c36cbe` |
| GitHub Release | [JamIssue 1.3.1](https://github.com/STH-1-Class-One-Group/JamIssue/releases/tag/release-v1.3.1) |

## 사용자 변경

- 비로그인 상태의 네이버/카카오 로그인 버튼은 계속 일반 로그인용 `loginUrl`로 이동합니다.
- 로그인 상태의 설정 화면에는 소셜 계정 연결 상태가 표시됩니다.
- 이미 연결된 provider는 `연결됨` 상태로 보이고, 다시 연동 버튼으로 노출되지 않습니다.
- 미연결 provider 중 `linkUrl`이 제공되는 항목만 `계정 연동` 버튼으로 표시됩니다.
- 계정 연동 버튼은 `/api/auth/{provider}/link` 기반 URL로 이동합니다.

## Contract 기준

| 필드 | 의미 |
| --- | --- |
| `loginUrl` | 비로그인 일반 로그인용 |
| `linkUrl` | 로그인 상태 계정 연동 시작용 |
| `SessionUser.linkedProviders` | 연결된 provider 상태의 source of truth |

Backend Worker의 authenticated `/api/auth/{provider}/login` guard는 오사용 방어입니다. Web Front 정상 연동 UI와 action은 계속 `providers[].linkUrl`을 사용합니다.

## 포함된 Web Front 변경

| PR | 내용 |
| --- | --- |
| [#358](https://github.com/STH-1-Class-One-Group/JamIssue/pull/358) | `linkUrl` 기반 소셜 계정 연동 contract 반영 |
| [#360](https://github.com/STH-1-Class-One-Group/JamIssue/pull/360) | 설정 화면 소셜 계정 상태/액션 UI 분리 |
| [#363](https://github.com/STH-1-Class-One-Group/JamIssue/pull/363) | backend login guard 계약 문서화와 회귀 테스트 보강 |

## Backend/provider 참조

| PR | 내용 |
| --- | --- |
| [ClarusIubar/JamIssue_admin #37](https://github.com/ClarusIubar/JamIssue_admin/pull/37) | `/api/auth/{provider}/link`, `providers[].linkUrl` 추가 |
| [ClarusIubar/JamIssue_admin #39](https://github.com/ClarusIubar/JamIssue_admin/pull/39) | `auth.user.linkedProviders` contract 추가 |
| [ClarusIubar/JamIssue_admin #57](https://github.com/ClarusIubar/JamIssue_admin/pull/57) | authenticated `/login` 오사용 방어 guard 추가 |

## 검증

- PR #363 checks: `frontend`, `deploy-pages`, CodeQL 통과
- main `ci`: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26670622854
- main `production-smoke`: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26670622851
- main CodeQL: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26670622576
- main CodeQL: https://github.com/STH-1-Class-One-Group/JamIssue/actions/runs/26670622574

## 운영 기준

- Web Front: https://daejeon.jamissue.com
- API base URL: https://api.daejeon.jamissue.com
- Backend/API, Worker runtime secret, DB schema, provider-side contract 정본은 `ClarusIubar/JamIssue_admin`에서 관리합니다.

## 관련 문서

- [릴리즈 노트 인덱스](Release-Notes)
- [인증과 계정](Auth-and-Identity)
- [API Compatibility Policy](API-Compatibility-Policy)