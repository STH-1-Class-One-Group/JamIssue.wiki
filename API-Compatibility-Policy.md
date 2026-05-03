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

## 상세 계약 분류

### 반드시 유지할 계약

| 계약 | 설명 |
| --- | --- |
| endpoint path | web/app client가 직접 호출하는 URL |
| HTTP method | GET/POST/PATCH/DELETE 의미 |
| success status | 성공 응답 status code |
| error status | 인증/권한/검증 실패 status |
| response field name | client parser가 의존하는 key |
| response field type | string/number/boolean/array/object/null 가능성 |
| pagination | cursor, page, limit 의미 |
| auth cookie/session | 로그인 상태 판단 방식 |
| SSE event name | client event listener가 의존 |

### 변경 가능하지만 기록이 필요한 계약

- 새 optional field 추가
- 새 endpoint 추가
- 새 enum value 추가
- error detail field 추가
- pagination metadata 추가
- deprecated field 병행 제공

## Breaking change 예시

금지 예시:

- `reviews`를 `reviewItems`로 rename
- `id` type을 number에서 string으로 변경
- empty list를 `null`로 변경
- 401을 200 + error body로 변경
- `created_at` format 변경
- notification event name 변경
- Kakao login callback path 변경

## 호환 변경 예시

허용 가능:

- 기존 response에 `isNew` optional field 추가
- 새 API version endpoint 추가
- 기존 field 유지 + 새 field 추가
- deprecated 문서화 후 일정 기간 병행

## Provider-side test 기준

테스트는 “현재 구현이 맞다”가 아니라 “기존 client가 계속 동작한다”를 증명해야 합니다.

검증 항목:

- required field 존재
- optional field 누락 시 client-safe
- empty state shape
- auth required endpoint의 anonymous response
- forbidden response
- not found response
- pagination metadata
- notification event payload

## PR 체크리스트

API 변경 PR에는 아래를 포함합니다.

- [ ] 변경 endpoint 목록
- [ ] 기존 response shape 유지 여부
- [ ] 추가 field 여부
- [ ] 제거/rename/type change 없음 확인
- [ ] web 영향 확인
- [ ] app 영향 확인 또는 app 레포 전달 필요 여부
- [ ] 테스트 결과

## 앱 레포와의 공유 방식

앱 레포에는 이 문서를 공유 기준으로 전달합니다.

앱 레포가 참고해야 할 것:

- API base URL
- 인증/session 방식
- response shape
- error handling
- notification strategy

이 저장소가 책임질 것:

- provider-side contract
- backend security
- data quality
- deployment stability
