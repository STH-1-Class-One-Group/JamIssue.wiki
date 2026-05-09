# GitHub 라벨 컨벤션

## 결정

JamIssue는 이슈와 PR을 `type:*`, `area:*`, `priority:*`, `status:*`, `topic:*`, `quality:*` 축으로 분류합니다.

GitHub 기본 라벨은 유지할 수 있지만, 계획된 작업과 리팩터링 작업은 prefix 기반 라벨을 우선 사용합니다.

## 사용하는 이유

- 부모 이슈, 서브 이슈, PR, 릴리즈 노트를 같은 기준으로 추적하기 위해서입니다.
- 작업 성격과 코드 영역, 우선순위를 한눈에 구분하기 위해서입니다.
- 에이전트나 다른 모델이 임의 라벨을 만들지 못하게 하기 위해서입니다.

## 승인된 라벨 축

| 축 | 형식 | 목적 | 규칙 |
| --- | --- | --- | --- |
| Type | `type:*` | 작업 성격 | 필수, 하나만 사용 |
| Area | `area:*` | 코드/제품 영역 | 필수, 하나 이상 사용 |
| Priority | `priority:*` | 우선순위 | 계획 작업에는 필수 |
| Status | `status:*` | 현재 상태 | 선택, 동시에 하나만 활성 |
| Topic | `topic:*` | 횡단 관심사 | 선택 |
| Quality | `quality:*` | 품질 기준 | 선택 |

## Type 라벨

| 라벨 | 사용 기준 |
| --- | --- |
| `type:bug` | 의도하지 않은 동작 수정 |
| `type:feature` | 사용자에게 보이는 기능 추가 |
| `type:refactor` | 동작 변경 없는 구조 개선 |
| `type:docs` | 문서 변경 |
| `type:test` | 테스트 추가 또는 수정 |
| `type:chore` | 유지보수성 작업 |
| `type:security` | 보안 수정 또는 보안 강화 |

## Area 라벨

| 라벨 | 사용 기준 |
| --- | --- |
| `area:worker-backend` | Cloudflare Worker API, BFF, 라우팅, 인증, Supabase REST 연동 |
| `area:fastapi-backend` | FastAPI local/fallback backend |
| `area:frontend` | React UI, hook, coordinator, client service |
| `area:ci` | GitHub Actions, 품질 게이트, 배포 워크플로우 |
| `area:docs` | README, wiki, runbook, release note |
| `area:data` | seed, public event import, storage, 데이터 품질 |

## Priority 라벨

| 라벨 | 의미 |
| --- | --- |
| `priority:critical` | 운영 장애 또는 보안 차단 |
| `priority:high` | 현재 마일스톤이나 리팩터 게이트에 필요 |
| `priority:medium` | 중요하지만 현재 릴리즈 차단은 아님 |
| `priority:low` | 백로그 또는 선택 작업 |

## Status 라벨

| 라벨 | 의미 |
| --- | --- |
| `status:needs-triage` | 범위, 담당, 완료 기준이 필요 |
| `status:ready` | 구현 가능 |
| `status:in-progress` | 작업 중 |
| `status:blocked` | 결정 또는 선행 작업 대기 |
| `status:needs-verification` | 구현 후 증거 검증 대기 |

## Topic / Quality 라벨

| 라벨 | 사용 기준 |
| --- | --- |
| `topic:architecture` | 책임 경계, 의존성 흐름, 모듈 구조 |
| `topic:oauth` | Kakao/Naver 로그인과 세션 흐름 |
| `topic:deployment` | Cloudflare/GitHub Actions 배포 |
| `topic:security` | 인증, 권한, 토큰, secret |
| `quality:solid` | SOLID 원칙 강화 |
| `quality:codeql` | CodeQL 또는 security-quality finding |
| `quality:utf8` | 인코딩 무결성 |

## 리팩터 이슈 라벨

Worker-first SOLID 리팩터 부모/서브 이슈는 아래 라벨을 사용합니다.

- `type:refactor`
- `area:worker-backend`
- `priority:high`
- `topic:architecture`
- `quality:solid`

기존 이슈에 붙은 라벨은 삭제 후 재생성하지 않습니다. 이름 변경이 필요하면 GitHub label rename으로 연결을 보존합니다.

## 상세 운영 규칙

### 새 이슈 생성 시

필수:

- 작업 유형에 맞는 `type:*`
- 작업 영역에 맞는 `area:*`
- 계획 작업이면 `priority:*`

권장:

- 아키텍처 관련이면 `topic:architecture`
- 보안 관련이면 `topic:security`
- OAuth 관련이면 `topic:oauth`
- SOLID 리팩터면 `quality:solid`
- CodeQL finding이면 `quality:codeql`

### PR 라벨

PR 라벨은 연결된 이슈의 핵심 라벨을 따라갑니다.

예시:

- Worker 리팩터 PR: `type:refactor`, `area:worker-backend`, `quality:solid`
- 문서 PR: `type:docs`, `area:docs`
- 배포 워크플로우 수정: `type:chore`, `area:ci`, `topic:deployment`
- 보안 수정: `type:security`, `topic:security`, `priority:critical` 또는 `priority:high`

## 금지되는 라벨

아래처럼 임의 단어 라벨을 새로 만들지 않습니다.

- `solid`
- `architecture`
- `urgent`
- `worker`
- `cleanup`
- `misc`

대신 prefix 라벨을 사용합니다.

| 나쁜 예 | 좋은 예 |
| --- | --- |
| `solid` | `quality:solid` |
| `architecture` | `topic:architecture` |
| `worker` | `area:worker-backend` |
| `urgent` | `priority:critical` |
| `cleanup` | `type:chore` 또는 `type:refactor` |

## 라벨 변경 절차

1. 기존 라벨이 이슈/PR에 붙어 있는지 확인합니다.
2. 삭제하지 않고 rename 가능한지 확인합니다.
3. 새 convention에 맞는 이름을 정합니다.
4. GitHub label rename으로 연결을 유지합니다.
5. 관련 이슈가 새 이름을 반영하는지 확인합니다.

## 이슈 계층과 라벨

부모 이슈:

- 전체 작업 성격과 영역 라벨을 가집니다.
- `priority:*`를 반드시 가집니다.
- 관련 topic/quality 라벨을 포함합니다.

서브 이슈:

- 부모 이슈와 핵심 라벨을 공유합니다.
- 세부 영역이 다르면 `area:*`를 추가합니다.
- 상태가 막히면 `status:blocked`를 추가합니다.

브랜치:

- 부모 이슈가 아니라 서브 이슈별로 만듭니다.
- `<area>-<purpose>` 형식의 목적형 이름을 사용합니다.
- 브랜치명에는 GitHub 이슈 번호를 넣지 않습니다.
- `codex/`, `copilot/`, 개인명 prefix 같은 작성자/도구 접두사를 쓰지 않습니다.

PR:

- 닫는 서브 이슈를 `Closes #서브이슈번호`로 연결합니다.
- 이슈 번호는 브랜치명이 아니라 PR 본문, 부모 이슈 체크리스트, merge SHA, 릴리즈 근거에 남깁니다.

완료 후:

- closed 상태만으로 충분하면 `status:*`는 제거할 수 있습니다.
- 릴리즈 노트에는 label보다 issue/PR 링크를 우선 기록합니다.
