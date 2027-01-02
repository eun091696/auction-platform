# ADR (Architecture Decision Record)

주요 기술 및 아키텍처 결정을 하나의 문서에 하나씩 기록한다.

## 작성 규칙

- 새 ADR은 [0000-template.md](0000-template.md)를 복사해서 작성한다.
- 파일 이름: `NNNN-<결정-요약>.md` (예: `0001-modular-monolith.md`). 번호는 순서대로 부여하고 재사용하지 않는다.
- 상태
  - **제안됨**: 논의 중이며 아직 승인되지 않음
  - **승인됨**: 사용자가 승인하여 구현 기준이 됨
  - **폐기됨**: 검토했으나 채택하지 않음
  - **대체됨**: 이후 다른 ADR로 바뀜. 대체한 ADR 번호를 적는다.
- 승인된 ADR의 결정 내용은 수정하지 않는다. 결정이 바뀌면 새 ADR을 작성하고 기존 ADR의 상태를 "대체됨"으로 바꾼다.
- 경매 규칙 같은 도메인 정책은 ADR이 아니라 요구사항 문서에 기록한다.

## 목록

| 번호 | 제목 | 상태 |
|---|---|---|
| [0001](0001-modular-monolith.md) | 모듈러 모놀리스 아키텍처 채택 | 승인됨 |
| [0002](0002-module-boundaries.md) | 모듈 경계 정의 | 승인됨 |
| [0003](0003-product-lock-and-dependency-direction.md) | 상품 수정 잠금 방식과 상품·경매 간 의존 방향 | 승인됨 |
| [0004](0004-consistency-principle-and-order-creation.md) | 모듈 간 정합성 원칙과 낙찰 주문 생성 방식 | 승인됨 |
| [0005](0005-auth-in-member-and-role-based-admin.md) | Auth는 member 모듈에 포함, Admin은 역할 기반으로 관리 | 승인됨 |
| [0006](0006-module-internal-structure.md) | 모듈 내부 구조 및 업무 규칙 배치 | 승인됨 |
| [0007](0007-code-placement-and-module-boundaries.md) | 코드 배치와 모듈 경계 검증 방식 | 승인됨 |
| [0008](0008-data-reference-between-entities-and-modules.md) | 엔티티와 모듈 간 데이터 참조 방식 | 승인됨 |
| [0009](0009-system-configuration-and-request-routing.md) | 전체 시스템 구성과 요청 경로 | 승인됨 |
| [0010](0010-state-model-and-state-transition-responsibility.md) | 상태 모델과 모듈 간 상태 전환 책임 | 승인됨 |
