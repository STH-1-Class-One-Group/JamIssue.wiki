# JamIssue Wiki

JamIssue Web Front 운영, 개발, 설계, 리팩터링 인수인계 기준을 한곳에서 찾기 위한 위키입니다.

## 서비스 개요

| 항목 | 값 |
| --- | --- |
| 서비스명 | JamIssue |
| 운영 웹 | https://daejeon.jamissue.com |
| 운영 API | https://api.daejeon.jamissue.com |
| 현재 레포 책임 | Web Front |
| 아키텍처 상태 | 모듈러 모놀리식에서 MSA 소유권 분리로 전환 중 |
| Web Front 기준 | 화면, UX, consumer contract, E2E/QA |
| Backend/Admin 기준 | provider contract, DB, import/sync, 운영 API |
| 최신 릴리즈 | [1.3.2](Release-Notes-1.3.2) |
| 최신 후보 | [1.3.3 후보](Release-Notes-1.3.3) |

## 먼저 볼 문서

| 목적 | 문서 |
| --- | --- |
| 릴리즈 확인 | [Release Notes](Release-Notes) |
| 2차 UI/UX 구현 명세 | [2차 구현 명세 - 서브내비 헤더 통합 및 KTO 지도 통합](2차-구현-명세-‐-서브내비-헤더-통합-및-KTO-지도-통합) |
| UI/UX QA 기준 | [UI/UX QA Matrix](UI-UX-QA-Matrix) |
| 2차 UI/UX 추적성 | [UI/UX Redesign Traceability](UI-UX-Redesign-Traceability) |
| 서비스 소유권 | [MSA Service Ownership](MSA-Service-Ownership) |
| API 계약 정책 | [API Compatibility Policy](API-Compatibility-Policy) |
| 배포 운영 | [Deploy Runbook](Deploy-Runbook) |
| 개발 가이드 | [Development Guide](Development-Guide) |

## 현재 작업 축

| Scope | Parent Issue | 책임 |
| --- | --- | --- |
| `TSK-012` | [#404](https://github.com/STH-1-Class-One-Group/JamIssue/issues/404) | 2차 UI/UX 구현 명세 적용. AppHeader, subNav flow, EventTab festival-only, KTO 지도 레이어, CSS offset 정리, 추적성 문서 |
| `TSK-009` | [#323](https://github.com/STH-1-Class-One-Group/JamIssue/issues/323) | UI/UX 기대 동작 추적과 TypeScript 테스트 커버리지 |

## 원칙

- Web Front는 사용자 화면과 consumer contract를 소유합니다.
- Backend/Admin provider contract, DB schema, OAuth 성공 경로는 별도 소유권에서 다룹니다.
- 문서와 이슈는 PR, merge SHA, CI 링크 없이 완료로 닫지 않습니다.
- UI/UX 변경은 `UIUX-###` 기대 동작 ID와 테스트 또는 수동 QA 근거를 남깁니다.
