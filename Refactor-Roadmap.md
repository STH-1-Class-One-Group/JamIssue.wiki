# Refactor Roadmap

이 문서는 기능 안정화 이후, 팀 단위로 계속 다듬어야 할 구조 정리 방향을 기록합니다. 즉시 머지 필수 목록이 아니라, 유지보수성과 운영 체계성을 높이기 위한 후속 리팩터링 가이드입니다.

## 목적

- 프론트 상태 관리 규칙을 팀 차원에서 정리
- 백엔드 도메인 경계를 더 분명히 하여 책임을 고립
- 운영 배포 후 실제 동작을 자동으로 확인하는 체계를 유지
- mixed responsibility를 줄이고, 과분할은 다시 정리

## 우선순위

1. 운영 스모크 테스트 자동화
2. 프론트 상위 state와 navigation 결합도 축소
3. 백엔드 repository/helper 경계 명확화
4. 모델/DTO/ORM 경계 재정리

## 단계별 로드맵

```mermaid
flowchart TD
    A["운영 안정성"] --> A1["smoke / protected-smoke"]
    A1 --> A2["배포 후 실제 동작 확인"]

    B["프론트 구조 정리"] --> B1["bootstrap / route / navigation / actions"]
    B1 --> B2["loader / store binding 분리"]
    B2 --> B3["과분할 여부 재평가"]

    C["백엔드 구조 정리"] --> C1["repository facade 축소"]
    C1 --> C2["storage / config / support helper 분리"]
    C2 --> C3["model / DTO / serializer 경계 정리"]
```

## 1. 운영 스모크 테스트 자동화

상태: DONE  
우선순위: 높음  
성격: 운영 체계 / 배포 안정성

### 목표

- 배포 직후 핵심 사용자 흐름의 실패를 자동으로 감지
- public smoke와 protected smoke를 분리
- 운영자가 브라우저를 열기 전에 실패 여부를 알 수 있게 만들기

### 완료

- smoke / protected-smoke 흐름 정리
- Cloudflare 배포 후 검사 루프 정리
- 핵심 API 응답 검증 추가
- protected smoke skip 계약 정리

### 남은 후속

- 브라우저 수준 smoke 시나리오 확장
- protected smoke 토큰 발급과 로테이션 절차 문서화
- protected smoke 대상 엔드포인트 주기 점검

## 2. 프론트 상태 및 네비게이션 정리

상태: IN PROGRESS  
우선순위: 높음  
성격: 프론트 구조 표준화

### 목표

- 상위 coordinator와 orchestration 훅의 mixed responsibility 감소
- state, loader, action, navigation 결합도 축소
- public behavior는 유지하면서 추적 비용을 줄이기

### 진행됨

- `bootstrap`, `route`, `navigation`, `actions`, `tab loaders`, `view models` 분리
- store binding helper 추가
- `MapTabStage`, `AppPageStage`, `MyPagePanel`, `FeedTab`, `CourseTab`, `ReviewList` 등 상위 조합 컴포넌트 정리
- 과분할이 된 일부 façade와 barrel 정리

### 남은 TODO

- 상위 coordinator 직접 wiring 더 줄일 필요가 있는지 점검
- leaf helper가 façade만 추가하는지 재평가
- 작은 UI 분할보다 실제 결합도 감소 중심으로 유지보수 방향 고정

## 3. 백엔드 repository/helper 정리

상태: IN PROGRESS  
우선순위: 높음  
성격: 백엔드 구조 표준화

### 목표

- `repository_normalized`, `storage`, `config`, `repository_support`의 혼합 책임 제거
- `main.py -> service -> repository` 흐름을 일관되게 유지
- façade는 호환성 가치가 있는 경우만 유지

### 진행됨

- review write/query 경계 정리
- notification/admin/profile/stamp/my-page/course/bootstrap 경계 정리
- `storage`, `config`, `repository_support` helper 모듈 분리
- repository thin wrapper 제거와 explicit error contract 도입

### 남은 TODO

- `db_models.py`, `models.py`의 응집도 재평가
- serializer / DTO / ORM 경계 보강
- import surface를 더 줄일 필요가 있는지 재점검

## 4. 모델과 계약 정리

상태: TODO  
우선순위: 중간  
성격: 장기 구조 안정화

### 목표

- ORM 모델, 응답 모델, 내부 조립용 DTO 경계를 더 분명하게 정리
- 모델 파일이 “만능 타입 파일”이 되지 않게 막기

### 후보

- `db_models.py`
- `models.py`
- serializer helper
- API response contract 정리

## 실행 원칙

- public behavior는 유지
- 문자열은 기능상 필요하지 않으면 바꾸지 않음
- 각 단계는 `lint`, `typecheck`, `build`, `test`, UTF-8 check를 통과해야 함
- 작은 UI 파일을 무조건 쪼개기보다 실제 결합도 감소가 있는지 먼저 확인
- 한 번에 전부 하지 않고, coherent slice 단위로 진행

## 현재 결론

대규모 구조 부채는 상당 부분 줄었고, 앞으로는 “무조건 더 쪼개기”보다 아래에 집중하는 편이 맞습니다.

- 남은 mixed responsibility 제거
- 과분할 여부 재평가
- façade와 helper의 실질 가치 점검
- 모델/계약 경계 정리
