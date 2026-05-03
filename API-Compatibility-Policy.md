# API 호환성 정책

## 목적

JamIssue의 웹과 별도 앱 레포가 같은 백엔드를 믿고 사용할 수 있도록 API 계약을 보존합니다.

운영 백엔드는 이 저장소가 소유합니다. 앱 레포는 소비자입니다. 따라서 API 호환성 검증은 앱 레포에만 맡기지 않고 이 저장소에서 provider-side 기준으로 지켜야 합니다.

## 소유 범위

이 저장소가 소유하는 것:

- Worker API
- 인증/session 동작
- 데이터베이스 동작
- 알림 payload
- 공공데이터 import 동작
- Storage 접근 정책

앱 레포가 소유하는 것:

- API 응답 parsing
- 앱 UI 상태
- offline/network error 처리
- push/realtime 표시 방식

## 호환성 원칙

Backend 변경은 기본적으로 additive해야 합니다.

명시적인 호환성 계획 없이 금지되는 변경:

- 기존 response field 삭제
- 기존 response field 이름 변경
- field type 변경
- client가 의존하는 enum/string 값 변경
- success status code 변경
- error response shape 변경
- 인증/session 동작 변경
- notification event name 또는 payload shape 변경
- pagination cursor 의미 변경
- public data visibility 변경

## 권장 변경 방식

- 기존 field를 바꾸지 말고 새 field를 추가합니다.
- 기존 endpoint를 깨뜨리지 말고 새 endpoint를 추가합니다.
- web/app migration이 끝날 때까지 old field를 유지합니다.
- 제거 전 문서에서 deprecated 상태를 명시합니다.
- error object는 안정적으로 유지하고 detail field만 추가합니다.

## 우선 계약 테스트 endpoint

- `GET /api/bootstrap`
- `GET /api/map-bootstrap`
- `GET /api/auth/me`
- `GET /api/my/summary`
- `GET /api/review-feed`
- `POST /api/reviews`
- `GET /api/community-routes`
- `GET /api/my/notifications`
- Notification SSE stream

## 완료 판단 근거

API 변경 PR은 아래 근거를 남겨야 합니다.

- 응답 shape가 유지됐다는 테스트 또는 diff
- 인증 required endpoint의 anonymous 거부 확인
- empty state 응답 확인
- error shape 유지 확인
- web/app 영향 여부 기록

## 관련 문서

- [아키텍처 개요](Architecture-Overview)
- [배포 런북](Deploy-Runbook)
- [인증과 계정](Auth-and-Identity)
