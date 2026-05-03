# 데이터 운영

## 목적

장소, 이미지, 공공데이터, 이벤트 데이터를 운영 중 안전하게 수정하기 위한 기준입니다.

## 운영 원칙

- 운영 기준 데이터는 Supabase에 저장된 데이터입니다.
- 단순 데이터 수정은 일반적으로 Pages/Worker 재배포가 필요하지 않습니다.
- 자동 동기화가 수동 수정값을 덮어쓰지 않도록 override 플래그를 확인합니다.
- 대량 수정 전에는 영향 테이블과 롤백 방법을 먼저 기록합니다.

## 주요 데이터 영역

| 영역 | 설명 |
| --- | --- |
| 장소 | 지도 마커, 상세 정보, 카테고리, 좌표 |
| 이미지 | 장소 이미지, storage path, 대표 이미지 |
| 공공데이터 | 공공 API import 결과 |
| 이벤트 | 행사/축제/공연 데이터 |
| 사용자 데이터 | 리뷰, 댓글, 스탬프, 좋아요, 알림 |

## 장소 수정

장소 수정 시 확인할 항목:

- 장소명
- 카테고리
- 위도/경도
- 주소
- 대표 이미지
- 활성 여부
- 수동 override 여부

운영 중 삭제보다 `is_active = false`를 우선 검토합니다.

## 이미지 교체

이미지는 Supabase Storage의 `place-images` 버킷과 연결됩니다.

확인 순서:

1. 새 이미지 업로드
2. `image_url` 또는 storage path 갱신
3. 지도/상세/카드 화면 확인
4. 기존 이미지 참조 여부 확인

## 공공데이터 동기화

관련 endpoint:

- `POST /api/admin/import/public-data`
- `POST /api/internal/public-events/import`

내부 import endpoint는 보호 token 없이 호출되면 안 됩니다.

## 운영 확인 endpoint

- `GET /api/map-bootstrap`
- `GET /api/review-feed`
- `GET /api/community-routes`
- `GET /api/my/summary`

## 관련 문서

- [배포 런북](Deploy-Runbook)
- [API 호환성 정책](API-Compatibility-Policy)
- [아키텍처 개요](Architecture-Overview)
