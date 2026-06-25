# JamIssue Wiki

JamIssue Web Front 운영, 개발, 설계, 릴리즈 인수인계 기준을 한곳에서 찾기 위한 Wiki입니다.

## 서비스 개요

| 항목 | 값 |
| --- | --- |
| 서비스명 | JamIssue |
| 운영 웹 | https://daejeon.jamissue.com |
| 운영 API | https://api.daejeon.jamissue.com |
| 현재 배포 책임 | Web Front |
| Web Front 기준 | 화면, UX, consumer contract, E2E/QA |
| Backend/Admin 기준 | provider contract, DB, import/sync, 운영 API |
| 최신 정식 릴리즈 | [1.3.2](Release-Notes-1.3.2) |
| 최신 RC | [1.4.0-rc.1](Release-Notes-1.4.0-rc.1) |

## 먼저 볼 문서

| 목적 | 문서 |
| --- | --- |
| 릴리즈 확인 | [Release Notes](Release-Notes) |
| 최신 RC | [1.4.0-rc.1](Release-Notes-1.4.0-rc.1) |
| UI/UX QA 기준 | [UI/UX QA Matrix](UI-UX-QA-Matrix) |
| 계절 테마 QA | [Season Theme QA and Operations](Season-Theme-QA-and-Operations) |
| 서비스 소유권 | [MSA Service Ownership](MSA-Service-Ownership) |
| API 계약 정책 | [API Compatibility Policy](API-Compatibility-Policy) |
| 배포 운영 | [Deploy Runbook](Deploy-Runbook) |
| 개발 가이드 | [Development Guide](Development-Guide) |

## 현재 작업 축

| Scope | Parent Issue | 책임 |
| --- | --- | --- |
| `TSK-025` | [#690](https://github.com/STH-1-Class-One-Group/JamIssue/issues/690) | App-wide UI kit 기반 화면 리듬 현대화와 release-v1.4.0 RC 추적 |
| `TSK-021` | [#620](https://github.com/STH-1-Class-One-Group/JamIssue/issues/620) | 앱 내비게이션, 마이페이지, 설정 책임 분리 |
| `TSK-012` | [#404](https://github.com/STH-1-Class-One-Group/JamIssue/issues/404) | KTO 지도 통합과 관련 UI/UX 잔여 보정 |
| `TSK-009` | [#323](https://github.com/STH-1-Class-One-Group/JamIssue/issues/323) | UI/UX 기본 동작 추적과 테스트 커버리지 |

## 원칙

- Web Front는 사용자 화면과 consumer contract를 소유합니다.
- Backend/Admin provider contract, DB schema, OAuth 성공 경로는 별도 소유권에서 다룹니다.
- 문서는 issue, PR, merge SHA, CI 링크 없이 완료로 보지 않습니다.
- UI/UX 변경은 QA matrix나 E2E/수동 QA 근거를 포함해야 합니다.