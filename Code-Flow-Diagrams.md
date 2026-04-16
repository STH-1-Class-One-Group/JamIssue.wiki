# Code Flow Diagrams

## 시스템 의존 관계
- GitHub `main`
- GitHub Actions
- Cloudflare Pages
- Cloudflare Worker
- Supabase
- 브라우저 클라이언트

## 프론트 부트스트랩 플로우
1. 앱 시작
2. route state / shell state 초기화
3. bootstrap API 호출
4. 장소 / 스탬프 / 인증 상태 반영
5. 마이페이지 / 피드 / 코스 warmup 조건 확인
6. 필요 시 탭별 데이터 로더 실행

## 스탬프 획득 플로우
1. 사용자가 장소 근처에서 스탬프 요청
2. 서버가 거리 계산
3. 반경 조건 통과 시 `user_stamp` 저장
4. travel session / stamp summary 갱신

## 리뷰 작성 플로우
1. 후기 작성 요청
2. 방문/스탬프 조건 확인
3. feed 저장
4. 댓글/좋아요/마이페이지 집계와 연결

## 소셜 로그인 플로우
### 네이버
- 로그인 시작
- callback 처리
- provider identity 연결
- 세션 사용자 갱신

### 카카오
- 로그인 시작
- callback 처리
- provider identity 연결
- 세션 사용자 갱신

## 마이페이지 집계 플로우
- 사용자 요약
- 방문/스탬프 집계
- 후기/댓글 집계
- 코스/여행 세션 집계
- 관리자 권한 사용자면 관리자 요약 추가

## 사용자 코스 발행 플로우
1. travel session 선택
2. 공개 코스 생성
3. community route cache 갱신
4. my page summary 재조회

## 병목 정리
### 프론트
- 상위 coordinator hook
- bootstrap / route / navigation wiring
- 탭별 데이터 로더

### 백엔드
- repository helper 계층
- storage/config/support helper
- my/admin/review 집계 경로

## 인터페이스 드리프트 주의점
- façade를 남겨야 할 곳과 제거해야 할 곳을 구분합니다.
- helper 분리는 public API 안정성을 깨지 않는 선에서만 진행합니다.
- 과분할은 오히려 추적 비용을 높일 수 있습니다.

## 추천 조사 순서
1. 상위 상태 조합 훅
2. 탭별 로더/액션
3. 백엔드 helper / repository 경계
4. 모델/DTO 경계
