# Data Operations

## 운영 데이터 수정 범위
- 장소 데이터
- 이미지 및 대표 이미지
- 공공데이터 적재 결과
- 이벤트/축제 동기화 결과

## 운영 원칙
- 운영 중 정본은 `public.map` 기준으로 봅니다.
- 장소 이미지는 Supabase Storage `place-images` 버킷과 연결됩니다.
- `map.is_manual_override = true` 인 장소는 자동 동기화가 덮어쓰지 않습니다.
- 단순 DB 데이터 수정은 일반적으로 Worker/Pages 재배포가 필요하지 않습니다.

## 작업 원칙
- 운영 수정 전 현재 데이터 상태 확인
- 대량 변경 전 백업 또는 재적재 경로 확인
- 수정 후 실제 반영 여부 확인

## 대표 작업
- 장소 정보 수정
- 공개 데이터 import
- 전체 리셋 및 재적재
- 이미지 교체

## 장소 단건 수정
주요 컬럼:
- `name`
- `district`
- `category`
- `longitude`
- `latitude`
- `summary`
- `description`
- `vibe_tags`
- `visit_time`
- `route_hint`
- `stamp_reward`
- `hero_label`
- `jam_color`
- `accent_color`
- `image_url`
- `image_storage_path`
- `is_active`

## 장소 숨김 / 삭제
- 운영 중에는 완전 삭제보다 `is_active = false` 를 우선 권장합니다.
- 완전 삭제 시 연관 테이블 영향도 함께 확인해야 합니다.
- 영향 가능 테이블:
  - `user_stamp`
  - `feed`
  - `feed_like`
  - `user_comment`
  - `course_place`
  - `user_route_place`
  - `public_place_map_link`
  - `public_event_map_link`

## 이미지 교체
- Storage 업로드 후 `map.image_url`, `map.image_storage_path`를 갱신합니다.
- 샘플 이미지 일괄 업로드 스크립트는 로컬 입력 데이터 기준으로 동작합니다.

## 공공데이터 동기화
- `POST /api/admin/import/public-data`
- `POST /api/internal/public-events/import`
- 자동 동기화는 수동 보호된 장소를 덮어쓰지 않습니다.

## 운영 체크리스트
- `GET /api/map-bootstrap`
- `GET /api/review-feed`
- `GET /api/community-routes`
- `GET /api/my/summary`

## 참고 문서
- `data-operations-runbook.md`
