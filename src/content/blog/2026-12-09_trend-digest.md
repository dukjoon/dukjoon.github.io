---
title: '[Trend] 2026-12-09: Claude Code, Supabase 기반 계획·실행·검증 에이전트 역할 분리와 모듈형 런타임'
pubDatetime: '2026-12-09T00:00:00Z'
description: 2026-12-09 수집된 KEYFLOWOS/KEYFLOWOS, antoine2vey/lily, beveradb/home-area-helper 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- claude-md
- supabase
- stripe
- postgresql
draft: false
---

2026-12-09 수집된 오픈소스 저장소들에서는 Claude Code, Supabase, Stripe, PostgreSQL 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜 | `KEYFLOWOS/KEYFLOWOS`, `n0tgod/algoth_v2`, `ReviewStage/vespin` | 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화, 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정 |
| 브라우저 확장·모노레포 워크스페이스 및 공유 상수 아키텍처 | `antoine2vey/lily`, `beveradb/home-area-helper`, `withmarfa/marfa` | 모노레포 패키지 경계 및 공유 상수·타입체크 파이프라인, Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일, 정적 타입 계약 기반 런타임 분리 및 빌드·검증 파이프라인 |

---

## 2. 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜

### 2.1 Claude Code 기반 `docs/development/agent-memory/README.md` 모듈 분리와 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`KEYFLOWOS/KEYFLOWOS`)

- **출처**: [`KEYFLOWOS/KEYFLOWOS`](https://github.com/KEYFLOWOS/KEYFLOWOS) · **핵심 스택**: `Claude Code`, `Supabase`, `Stripe`, `PostgreSQL`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `agents/skills/supabase-postgres-best-practices/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `KEYFLOWOS/KEYFLOWOS` 저장소는 Claude Code, Supabase, Stripe 스택 위에서 Claude Code 기반 `docs/development/agent-memory/README.md` 모듈 분리와 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/development/agent-memory/README.md`, `docs/reconstruction/handoff/ORCHESTRATOR-STATE.md`, `docs/reconstruction/handoff/V1-STATUS.md`)를 분리해 구성하며 문서 내 주요 섹션(`Supabase Postgres Best Practices`, `Structure`, `Usage`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `KEYFLOWOS/KEYFLOWOS`(TO-BE)에서는 `agents/skills/supabase-postgres-best-practices/CLAUDE.md`, `CLAUDE.md`, `docs/development/agent-memory/README.md` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.2 Claude Code 기반 `docs/MAP.md` 모듈 분리와 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`n0tgod/algoth_v2`)

- **출처**: [`n0tgod/algoth_v2`](https://github.com/n0tgod/algoth_v2) · **핵심 스택**: `Claude Code`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `.claude/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `n0tgod/algoth_v2` 저장소는 Claude Code, Anthropic SDK 스택 위에서 Claude Code 기반 `docs/MAP.md` 모듈 분리와 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/MAP.md`, `docs/memory`, `docs/journal`)를 분리해 구성하며 문서 내 주요 섹션(`graphify — граф кода вместо чтения файлов (решение владельца`, `Контекст проекта`, `Куда смотреть дальше`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `n0tgod/algoth_v2`(TO-BE)에서는 `.claude/CLAUDE.md`, `CLAUDE.md`, `docs/MAP.md` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

### 2.3 TypeScript 기반 `pnpm check:affected` 워크플로우 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합 (`ReviewStage/vespin`)

- **출처**: [`ReviewStage/vespin`](https://github.com/ReviewStage/vespin) · **핵심 스택**: `TypeScript`, `Claude Code`, `Supabase`, `Stripe`, `OpenAI SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `apps/desktop/src/renderer/CLAUDE.md` 발췌본을 기반으로 확인되는 `ReviewStage/vespin` 저장소는 TypeScript, Claude Code, Supabase 스택 위에서 TypeScript 기반 `pnpm check:affected` 워크플로우 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/bootstrap.sh`, `scripts/check.sh`, `scripts/run.sh`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`pnpm check:affected`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 LLM 벤더 SDK에 비즈니스 로직이 강하게 결합되고 코딩 에이전트에게 구두 프롬프트로만 아키텍처 규칙을 전달하면 모델 전환이나 장기 세션에서 코드 일관성이 쉽게 무너집니다. 반면 `ReviewStage/vespin`(TO-BE)에서는 `CLAUDE.md`, `apps/desktop/src/renderer/CLAUDE.md`, `pnpm check:affected` 등 명시적 아티팩트를 기준으로 OpenAI·Anthropic·Gemini 등을 추상화한 프로바이더 계층을 두고 저장소 루트 규칙 파일에 빌드·테스트 명령과 모듈 경계를 명시하여 에이전트 협업의 재현성을 높입니다. 다만 다중 모델 지원에 따른 프롬프트·토큰 특성 차이와 규칙 문서 드리프트를 방지하기 위해 CI 파이프라인에서 계약 테스트와 문서 최신성 검증을 병행해야 합니다.

---

## 3. 브라우저 확장·모노레포 워크스페이스 및 공유 상수 아키텍처

### 3.1 React 기반 `bun run --filter` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리 (`antoine2vey/lily`)

- **출처**: [`antoine2vey/lily`](https://github.com/antoine2vey/lily) · **핵심 스택**: `React`, `TypeScript`, `Claude Code`, `Stripe`, `OpenAI SDK`, `Bun` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `packages/admin/CLAUDE.md` 발췌본을 기반으로 확인되는 `antoine2vey/lily` 저장소는 React, TypeScript, Claude Code 스택 위에서 React 기반 `bun run --filter` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/check-docs.sh`, `packages/admin`, `api/v1/admin`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`bun run --filter`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 브라우저 사이드패널, 백그라운드 워커, 콘텐츠 스크립트와 MCP 서버를 개별 저장소나 매직 넘버 위주로 작성하면 포트·타임아웃 불일치와 타입 오류가 빈번하게 발생합니다. 반면 `antoine2vey/lily`(TO-BE)에서는 `CLAUDE.md`, `packages/admin/CLAUDE.md`, `bun run --filter` 등 명시적 아티팩트를 기준으로 단일 모노레포 워크스페이스 안에서 엔트리포인트별 역할을 나누고 포트·타임아웃 상수를 공유 패키지로 중앙화하며 푸시 전 통합 린트·타입체크 게이트를 강제합니다. 다만 공유 패키지 수정이 전체 앱 빌드에 영향을 줄 수 있으므로 워크스페이스 패키지 간 의존성 방향을 단방향으로 유지해야 합니다.

---

### 3.2 FastAPI 기반 `uv run` 워크플로우 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`beveradb/home-area-helper`)

- **출처**: [`beveradb/home-area-helper`](https://github.com/beveradb/home-area-helper) · **핵심 스택**: `FastAPI`, `Python`, `Claude Code`, `Stripe`, `Pydantic`, `uv` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `listings/hah_listings/app.py` 발췌본을 기반으로 확인되는 `beveradb/home-area-helper` 저장소는 FastAPI, Python, Claude Code 스택 위에서 FastAPI 기반 `uv run` 워크플로우 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/handoff`, `docs/roadmap/README.md`, `docs/ARCHITECTURE.md`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`uv run`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `beveradb/home-area-helper`(TO-BE)에서는 `CLAUDE.md`, `listings/hah_listings/app.py`, `uv run` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

### 3.3 TypeScript 기반 `scripts/ci-required.ts` 모듈 분리와 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계 (`withmarfa/marfa`)

- **출처**: [`withmarfa/marfa`](https://github.com/withmarfa/marfa) · **핵심 스택**: `TypeScript`, `Rust`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `.github/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `withmarfa/marfa` 저장소는 TypeScript, Rust, Claude Code 스택 위에서 TypeScript 기반 `scripts/ci-required.ts` 모듈 분리와 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/ci-required.ts`)를 분리해 구성하며 문서 내 주요 섹션(`What runs when`, `Marfa`, `What Marfa promises its owner`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 고빈도 입출력이나 프로세스 체크포인팅, 동시성 처리를 동적 스크립트 단일 계층으로만 처리하면 런타임 오류와 메모리·지연 시간 병목을 조기에 통제하기 어렵습니다. 반면 `withmarfa/marfa`(TO-BE)에서는 `.github/CLAUDE.md`, `CLAUDE.md`, `scripts/ci-required.ts` 등 명시적 아티팩트를 기준으로 핵심 실행 경로와 상태 덤프·복원 또는 API 계약을 시스템 언어와 벤치마크 도구로 격리하고 재현 가능한 측정·빌드 절차를 문서에 고정하여 런타임 신뢰성을 높입니다. 다만 커널·네이티브 의존성이나 다중 언어 툴체인 유지에 따른 환경 제약이 존재하므로 컨테이너 격리와 플랫폼별 호환성 검증을 선행해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `KEYFLOWOS/KEYFLOWOS`의 `agents/skills/supabase-postgres-best-practices/CLAUDE.md` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `antoine2vey/lily`의 `CLAUDE.md` 구성처럼 모노레포 패키지 경계 및 공유 상수·타입체크 파이프라인 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `beveradb/home-area-helper`의 `CLAUDE.md` 구성처럼 Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-09 수집 시점의 공개 저장소 `agents/skills/supabase-postgres-best-practices/CLAUDE.md`, `CLAUDE.md`, `.claude/CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
