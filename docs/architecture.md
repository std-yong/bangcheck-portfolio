# 아키텍처 — 체크리스트 도메인

## 전체 흐름

```
[Client]
   │
   ▼
[ChecklistController] — @Valid 요청 검증
   │
   ▼
[ChecklistService] — @Transactional, 도메인 로직
   │
   ▼
[*Repository] — Spring Data JPA
   │
   ▼
[MySQL 8] — Flyway 마이그레이션
```

## 도메인 — 3계층 항목 구조

| 타입 | 의미 | 노출 대상 |
|---|---|---|
| `DEFAULT` | 공통 항목 | 전체 사용자 |
| `USER_TYPE` | 유형별 항목 | 해당 유형을 선택한 사용자 |
| `CUSTOM` | 사용자가 직접 추가 | 본인 (`owner_user_id` 격리, 최대 3개) |

자세한 설계 배경: [incidents/01-checklist-3tier-redesign.md](incidents/01-checklist-3tier-redesign.md)

## 주요 테이블

| 테이블 | 역할 | 마이그레이션 |
|---|---|---|
| `checklist_items` | 항목 정의 (`item_type`, `is_enabled`, `owner_user_id`) | V6, V8 |
| `checklist_options` | 항목의 선택지 | V6 |
| `checklist_item_user_types` | 항목 ↔ 유저 타입 매핑 (V23에서 컬럼 정리됨) | V6, V23 |
| `user_type_selections` | 사용자 ↔ 유형 N:M 연결 | V9 |
| `user_checklist_settings` | 사용자별 항목 활성/비활성 설정 | V10 |

시드 정합성 복구: V19 / V20 / V22 / V24 (운영 중 중복 INSERT / 분류 오류 누적 정리)

## API

| 메서드 + 경로 | 설명 | 회고 |
|---|---|---|
| `GET /api/checklist/items` | 작성 화면용 — 활성 + 유저 타입 필터 적용 | — |
| `GET /api/checklist/items/all` | 설정 화면용 — 전체 항목 + `isEnabled` 상태 | [incidents/02](incidents/02-api-split-source-of-truth.md) |
| `POST /api/checklist/items/custom` | CUSTOM 항목 추가 (최대 3개) | [incidents/03](incidents/03-actionqueue-flush-409.md) |
| `DELETE /api/checklist/items/custom/{id}` | CUSTOM 항목 삭제 (소유자 검증) | — |
| `POST /api/checklist/settings` | 설정 벌크 저장 (활성/비활성) | [incidents/03](incidents/03-actionqueue-flush-409.md) |
| `POST /api/checklist/user-types` | 사용자 유형 선택 | — |
| `GET /api/checklist/user-types/me` | 선택한 유형 조회 | — |

## 핵심 결정

| 결정 | 이유 | 자세히 |
|---|---|---|
| 항목 분류를 단일 enum → 3계층 + 연결 테이블 | 한 사용자가 여러 유형 동시 보유 가능해야 함 | [incidents/01](incidents/01-checklist-3tier-redesign.md) |
| `/items` 와 `/items/all` API 분리 | 같은 엔티티라도 화면 목적 다르면 책임 분리 + 서버가 source of truth | [incidents/02](incidents/02-api-split-source-of-truth.md) |
| `saveSettings`에서 `deleteByUserId` 직후 `flush()` 명시 | ActionQueue가 INSERT를 DELETE보다 먼저 flush해 UNIQUE 충돌 | [incidents/03](incidents/03-actionqueue-flush-409.md) |
| 에러 응답을 `ErrorCode` enum + `code` 필드로 표준화 | HTTP 상태만으론 FE가 분기 불가, 코드로 분기 가능하게 | [incidents/04](incidents/04-prod-500-validation.md) |

## 테스트

`tests/ChecklistServiceTest.java` — Mockito 기반 단위 테스트 12개 케이스
- FIRST_TIMER 사용자 유형별 조회
- CUSTOM 항목 추가 시 3개 제한
- 소유자 검증 (다른 사용자 항목 삭제 시도 차단)
- 설정 저장 / 비활성 항목 응답 포함 등

## CI/CD

`ci-cd/deploy-backend.yml` — GitHub Actions가 `main` 브랜치 푸시 시 빌드 후 EC2에 SSH로 배포. `ec2-setup.sh`는 systemd 서비스 등록 + 환경 초기 세팅.
