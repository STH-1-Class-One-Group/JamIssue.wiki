# Refactor Roadmap

## 목적
- 운영 가능한 상태를 유지하면서 구조 부채를 줄입니다.
- mixed responsibility를 줄이고, 배포/검증 가능 상태로 각 슬라이스를 닫습니다.

## 우선순위
1. 운영 안정성에 직접 영향이 큰 것
2. 상위 상태 결합도가 높은 것
3. helper/repository 계층의 혼합 책임
4. 작은 UI 세분화는 후순위

## 1. 운영 스모크 테스트 자동화
### 배경
- 배포 후 동작 확인을 자동화해야 운영 신뢰도가 올라갑니다.

### 목표
- public smoke와 protected smoke를 분리하고 배포 후 기준 체크로 사용

### 완료
- smoke / protected-smoke 흐름 정리
- Cloudflare 배포 후 확인 루프 정리

### 남은 후속
- 실패 메시지 가독성 개선
- 운영 장애 원인 분류 고도화

## 2. 프론트 상태 분리
### 목표
- 상위 app coordinator의 mixed responsibility를 줄임

### 진행됨
- bootstrap / route / navigation / actions / tab loaders / view models 다수 분리
- state, loaders, actions, bindings를 보조 helper로 정리

### 남은 TODO
- 상위 coordinator 잔여 wiring 점검
- 과분할 helper 흡수 여부 점검

## 3. 백엔드 repository/helper 분리
### 목표
- `repository_normalized`, `storage`, `config`, `repository_support`의 혼합 책임 제거

### 진행됨
- façade화 / helper 모듈 분리 완료
- review write/query, notification, admin summary, support helper 경계 정리

### 남은 TODO
- `db_models.py`, `models.py` 응집도 점검
- serializer / DTO / ORM 경계 보강

## 실행 원칙
- 한 브랜치에는 하나의 응집된 주제만 담습니다.
- public behavior는 유지합니다.
- 문자열은 기능적으로 필요하지 않으면 바꾸지 않습니다.
- 각 슬라이스는 `lint`, `typecheck`, `build`, `test`, UTF-8 체크를 통과해야 합니다.

## 현재 결론
- 대규모 리팩토링은 많이 진행되었고, 이제는 “무조건 더 쪼개기”보다 결합도 점검과 과분할 정리가 더 중요합니다.
