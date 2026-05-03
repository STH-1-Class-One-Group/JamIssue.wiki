# 알림 SSE 구조

## 목적

JamIssue 알림은 댓글, 답글, 시스템 알림 등을 사용자가 즉시 확인할 수 있도록 설계합니다.

기존 REST 목록 조회는 유지하되, 실시간 반영은 SSE로 보강합니다.

## 목표

- 알림 목록이 새로고침 없이 갱신됩니다.
- 읽음, 전체 읽음, 삭제 상태가 client/server에서 일관되게 유지됩니다.
- SSE가 실패해도 REST 조회로 fallback할 수 있습니다.
- 알림 payload shape는 web/app 호환성을 위해 안정적으로 유지합니다.

## 흐름

```mermaid
flowchart TD
    A["댓글/답글/이벤트 발생"] --> B["notification 저장"]
    B --> C["SSE event 발행"]
    C --> D["client notification store"]
    D --> E["알림 UI 갱신"]
    E --> F["읽음/삭제 action"]
    F --> G["Worker API"]
    G --> B
```

## API 기준

주요 동작:

- 알림 목록 조회
- 단일 알림 읽음
- 전체 읽음
- 알림 삭제
- SSE 연결

주의할 점:

- event name 변경 금지
- payload field 삭제 금지
- 인증 없는 SSE 접근 차단
- owner 검증 유지

## 관련 문서

- [API 호환성 정책](API-Compatibility-Policy)
- [인증과 계정](Auth-and-Identity)
- [아키텍처 개요](Architecture-Overview)

## 상세 이벤트 모델

알림은 사용자의 직접 행동과 다른 사용자의 상호작용에서 발생합니다.

주요 이벤트:

| 이벤트 | 발생 조건 | 수신자 |
| --- | --- | --- |
| 댓글 | 내 피드/리뷰에 댓글 작성 | 원 작성자 |
| 답글 | 내 댓글에 답글 작성 | 댓글 작성자 |
| 시스템 알림 | 운영자가 발행하거나 시스템이 생성 | 대상 사용자 |
| 코스 상호작용 | 내 공개 코스에 반응 발생 | 코스 작성자 |

## 저장 모델 기준

알림 row는 최소한 아래 개념을 가져야 합니다.

- 알림 id
- 사용자 id
- 알림 종류
- 읽음 여부
- 연결 대상 id
- 생성 시각
- 표시 payload

주의:

- payload shape는 web/app 호환성을 위해 안정적으로 유지합니다.
- 삭제는 UI에서 사라지는 동작과 실제 row 제거 여부를 구분합니다.
- 읽음 처리와 삭제 처리는 id와 owner를 반드시 검증합니다.

## SSE 연결 기준

SSE는 실시간성 보강 수단입니다. SSE 실패가 서비스 전체 실패가 되면 안 됩니다.

연결 기준:

- 인증된 사용자만 연결 가능
- session user 기준으로 본인 알림만 stream
- 연결 실패 시 REST 목록 조회 fallback 가능
- reconnect를 고려해 event id 또는 최신 목록 동기화 전략 유지

## REST fallback

SSE가 끊겨도 아래 동작은 REST로 가능해야 합니다.

- 알림 목록 조회
- 단일 알림 읽음
- 전체 읽음
- 알림 삭제

## 상태 동기화

클라이언트 상태와 서버 상태가 어긋나기 쉬운 지점:

- SSE event 수신 직후 REST 목록 재조회
- 전체 읽음 직후 새 알림 도착
- 삭제 직후 같은 알림 event 수신
- 여러 탭 또는 여러 기기 접속

권장:

- 서버 응답을 최종 상태로 인정
- optimistic update는 실패 시 rollback
- event payload는 최소 정보만 담고 필요하면 REST 재조회

## 보안 체크리스트

- [ ] 익명 사용자는 SSE 연결 불가
- [ ] 다른 사용자의 알림 id로 읽음/삭제 불가
- [ ] session 만료 시 stream 종료
- [ ] event payload에 불필요한 개인정보 없음
- [ ] admin/system 알림 발행 권한 검증

## 테스트 시나리오

- 새 댓글 작성 시 알림 생성
- 답글 작성 시 부모 댓글 작성자에게 알림 생성
- 알림 목록 empty state
- 단일 읽음
- 전체 읽음
- 삭제
- SSE 연결 실패 후 REST fallback
- 다른 사용자 알림 접근 시 403 또는 not found

## 상세 payload 기준

알림 payload는 클라이언트가 화면에 바로 사용할 수 있어야 하지만, 과도한 개인정보나 내부 구조를 담으면 안 됩니다.

권장 field:

- notification id
- type
- title 또는 summary
- related resource id
- is_read
- created_at
- actor display hint

피해야 할 field:

- provider access token
- 내부 service key
- 다른 사용자의 민감한 계정 정보
- DB 내부 row 전체

## SSE event 설계 주의

event name은 contract입니다.

변경 시 영향:

- web client listener 수정 필요
- app client listener 수정 필요
- 기존 배포 버전과 호환성 깨짐

권장:

- event name은 안정적으로 유지
- payload에 optional field 추가는 가능
- 큰 shape 변경은 새 event name 검토
- 기존 REST 목록 조회와 shape 차이를 최소화

## 읽음 처리 상세

단일 읽음:

1. session user 확인
2. notification id 파싱
3. owner 확인
4. `is_read = true`
5. updated response 반환

전체 읽음:

1. session user 확인
2. user의 unread notification 조회
3. bulk update
4. 변경 count 반환

삭제:

1. session user 확인
2. owner 확인
3. hard delete 또는 숨김 처리
4. 목록 갱신

## 실패 모드

| 실패 | 대응 |
| --- | --- |
| SSE 연결 실패 | REST 목록 조회 유지 |
| 중복 event | id 기준 dedupe |
| event 순서 역전 | created_at 또는 id 기준 정렬 |
| 읽음 후 event 재수신 | 서버 상태 재조회 |
| 권한 없는 id 접근 | 403 또는 not found |

## 운영 점검

운영에서 확인할 것:

- 댓글 작성 후 알림 생성 여부
- 알림 패널 즉시 반영 여부
- 전체 읽음 후 unread count 0 여부
- 삭제 후 목록에서 제거 여부
- SSE 실패 시 화면이 멈추지 않는지
