# Code Flow Diagrams

JamIssue의 핵심 흐름을 텍스트 대신 Mermaid 다이어그램으로 정리한 페이지입니다.

## 1. 시스템 의존 관계

```mermaid
flowchart LR
    A["GitHub main"] --> B["GitHub Actions"]
    B --> C["Cloudflare Pages"]
    B --> D["Cloudflare Worker"]
    D --> E["Supabase"]
    C --> F["Browser Client"]
    D --> F
```

## 2. 프론트 부트스트랩 플로우

```mermaid
flowchart TD
    A["App start"] --> B["route/shell state init"]
    B --> C["bootstrap API call"]
    C --> D["places/stamps/auth state apply"]
    D --> E["review caches reset"]
    E --> F["my page refresh if signed in"]
    F --> G["tab warmup checks"]
    G --> H["feed/community/my/admin loaders"]
```

## 3. 스탬프 획득 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant W as Worker/API
    participant DB as Supabase

    U->>F: 스탬프 요청
    F->>W: claim stamp
    W->>W: 거리 계산
    W->>W: 반경 조건 확인
    W->>DB: user_stamp 저장
    W->>DB: travel_session 갱신
    DB-->>W: 저장 결과
    W-->>F: stamp summary 응답
    F-->>U: 획득 결과 표시
```

## 4. 리뷰 작성 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant W as Worker/API
    participant DB as Supabase

    U->>F: 후기 작성
    F->>W: create review
    W->>W: 방문/스탬프 조건 확인
    W->>DB: feed 저장
    W->>DB: comment/like 집계 경로 반영
    DB-->>W: 저장 결과
    W-->>F: review summary 응답
    F-->>U: 피드/장소 시트 갱신
```

## 5. 소셜 로그인 플로우

### 네이버 / 카카오 공통

```mermaid
flowchart TD
    A["Login button click"] --> B["Provider authorize URL"]
    B --> C["Provider callback"]
    C --> D["Worker token exchange"]
    D --> E["Provider profile fetch"]
    E --> F["user_identity link or create"]
    F --> G["session issue"]
    G --> H["auth query state apply"]
    H --> I["my page/bootstrap refresh"]
```

## 6. 마이페이지 집계 플로우

```mermaid
flowchart TD
    A["Session user"] --> B["my summary request"]
    B --> C["profile/account read"]
    C --> D["visited places/stamps read"]
    D --> E["reviews/comments read"]
    E --> F["routes/travel sessions read"]
    F --> G["admin summary append if admin"]
    G --> H["MyPageResponse"]
```

## 7. 사용자 코스 발행 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant W as Worker/API
    participant DB as Supabase

    U->>F: 코스 발행
    F->>W: create user route
    W->>DB: user_route 저장
    W->>DB: user_route_place 저장
    DB-->>W: created route
    W-->>F: created route 반환
    F->>F: community route cache 갱신
    F->>F: my page summary refresh
```

## 8. 병목 정리

### 프론트
- 상위 coordinator hook
- bootstrap / route / navigation wiring
- 탭별 데이터 로더와 액션 조합

### 백엔드
- repository helper 계층
- storage / config / support helper
- my/admin/review 집계 경로

## 9. 인터페이스 드리프트 주의점
- façade를 남겨야 할 곳과 제거해야 할 곳을 구분합니다.
- helper 분리는 public API 안정성을 깨지 않는 선에서만 진행합니다.
- 과분할은 추적 비용을 높일 수 있으므로, 결합도 감소가 명확할 때만 분리합니다.

## 10. 추천 조사 순서
1. 상위 상태 조합 훅
2. 탭별 로더/액션
3. 백엔드 helper / repository 경계
4. 모델 / DTO 경계
