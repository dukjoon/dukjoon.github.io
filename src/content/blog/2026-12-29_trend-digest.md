---
title: '[Trend] 2026-12-29: FastAPI, Python 기반 계획·실행·검증 에이전트 역할 분리와 모듈형 런타임'
pubDatetime: '2026-12-29T00:00:00Z'
description: 2026-12-29 수집된 mattf/llama-stack, shepherdjerred/monorepo, Aquaticats/Monochromatic 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- fastapi
- python
- claude-md
- langgraph
draft: false
---

2026-12-29 수집된 오픈소스 저장소들에서는 FastAPI, Python, Claude Code, LangGraph 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜 | `mattf/llama-stack`, `shepherdjerred/monorepo`, `Aquaticats/Monochromatic`, `debarpan-bose-chowdhury/Swing-Trading-System` | 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, 독립 스킬 디렉터리 격리 및 등록·버전 드리프트 게이트, 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 |
| 비동기 API 서버·백그라운드 워커 및 도메인 모듈 분리 | `cs9527h/RikkaM`, `LunarWingOrg/lunarwing2` | FastAPI 비동기 계층 분리 및 모듈별 예외·기동 가드레일, Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 |

---

## 2. 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜

### 2.1 FastAPI 기반 `_get_protocol_method` 중심의 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`mattf/llama-stack`)

- **출처**: [`mattf/llama-stack`](https://github.com/mattf/llama-stack) · **핵심 스택**: `FastAPI`, `Python`, `Claude Code`, `LangGraph`, `CrewAI`, `OpenAI SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `scripts/openapi_generator/app.py` 발췌본을 기반으로 확인되는 `mattf/llama-stack` 저장소는 FastAPI, Python, Claude Code 스택 위에서 FastAPI 기반 `_get_protocol_method` 중심의 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 핵심 심볼(`_get_protocol_method`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`Design Context`, `Users`, `Brand Personality`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `mattf/llama-stack`(TO-BE)에서는 `CLAUDE.md`, `scripts/openapi_generator/app.py`, `_get_protocol_method` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.2 Claude Code 기반 `bun run check-system-budgets` 워크플로우 기반 플러그인·스킬 패키지 분리와 매니페스트 정합성 검증 (`shepherdjerred/monorepo`)

- **출처**: [`shepherdjerred/monorepo`](https://github.com/shepherdjerred/monorepo) · **핵심 스택**: `Claude Code`, `Supabase`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK`, `Bun` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `config/CLAUDE.md` 발췌본을 기반으로 확인되는 `shepherdjerred/monorepo` 저장소는 Claude Code, Supabase, OpenAI SDK 스택 위에서 Claude Code 기반 `bun run check-system-budgets` 워크플로우 기반 플러그인·스킬 패키지 분리와 매니페스트 정합성 검증을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`packages/docs/wiki`, `packages/docs/wiki/src/content/docs/explanation`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`bun run check-system-budgets`, `bun run check-single-owners`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트 확장 스킬과 훅 스크립트를 루트 프로젝트 의존성에 뒤섞어 관리하면 플러그인 간 패키지 충돌과 버전 드리프트를 추적하기 어렵습니다. 반면 `shepherdjerred/monorepo`(TO-BE)에서는 `CLAUDE.md`, `config/CLAUDE.md`, `bun run check-system-budgets` 등 명시적 아티팩트를 기준으로 개별 스킬과 플러그인을 독립 워크스페이스 패키지로 격리하고 단일 매니페스트 검증 스크립트로 설치 스크립트 쌍과 종료 코드를 사전 점검해 확장 생태계의 안정성을 지킵니다. 다만 플러그인별 독립 매니페스트를 유지해야 하므로 공통 유틸리티 변경 시 버전 동기화 자동화 스크립트가 뒷받침되어야 합니다.

---

### 2.3 Python 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합 (`Aquaticats/Monochromatic`)

- **출처**: [`Aquaticats/Monochromatic`](https://github.com/Aquaticats/Monochromatic) · **핵심 스택**: `Python`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `doc/planning/the-secret-store-without-sops-evidence/first-ve` 발췌본을 기반으로 확인되는 `Aquaticats/Monochromatic` 저장소는 Python, Claude Code, OpenAI SDK 스택 위에서 Python 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`An app that keeps its own app password and asks for one secr`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 LLM 벤더 SDK에 비즈니스 로직이 강하게 결합되고 코딩 에이전트에게 구두 프롬프트로만 아키텍처 규칙을 전달하면 모델 전환이나 장기 세션에서 코드 일관성이 쉽게 무너집니다. 반면 `Aquaticats/Monochromatic`(TO-BE)에서는 `CLAUDE.md`, `doc/planning/the-secret-store-without-sops-evidence/first-ve` 등 명시적 아티팩트를 기준으로 OpenAI·Anthropic·Gemini 등을 추상화한 프로바이더 계층을 두고 저장소 루트 규칙 파일에 빌드·테스트 명령과 모듈 경계를 명시하여 에이전트 협업의 재현성을 높입니다. 다만 다중 모델 지원에 따른 프롬프트·토큰 특성 차이와 규칙 문서 드리프트를 방지하기 위해 CI 파이프라인에서 계약 테스트와 문서 최신성 검증을 병행해야 합니다.

---

### 2.4 Python 기반 `uv run` 워크플로우 기반 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`debarpan-bose-chowdhury/Swing-Trading-System`)

- **출처**: [`debarpan-bose-chowdhury/Swing-Trading-System`](https://github.com/debarpan-bose-chowdhury/Swing-Trading-System) · **핵심 스택**: `Python`, `Claude Code`, `SQLite`, `uv` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `tests/marketdata/test_main.py` 발췌본을 기반으로 확인되는 `debarpan-bose-chowdhury/Swing-Trading-System` 저장소는 Python, Claude Code, SQLite 스택 위에서 Python 기반 `uv run` 워크플로우 기반 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. `CLAUDE.md` 등에 명시된 실행·검증 명령(`uv run`, `uv sync`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `debarpan-bose-chowdhury/Swing-Trading-System`(TO-BE)에서는 `CLAUDE.md`, `tests/marketdata/test_main.py`, `uv run` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

## 3. 비동기 API 서버·백그라운드 워커 및 도메인 모듈 분리

### 3.1 FastAPI 기반 `pnpm run dev` 워크플로우 기반 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화 (`cs9527h/RikkaM`)

- **출처**: [`cs9527h/RikkaM`](https://github.com/cs9527h/RikkaM) · **핵심 스택**: `FastAPI`, `React`, `TypeScript`, `Python`, `Claude Code`, `Pydantic` · **적용 판단**: `Trial`
- **기술 개요**: `telemetry-server/app/main.py`, `web-ui/CLAUDE.md` 발췌본을 기반으로 확인되는 `cs9527h/RikkaM` 저장소는 FastAPI, React, TypeScript 스택 위에서 FastAPI 기반 `pnpm run dev` 워크플로우 기반 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/TELEMETRY.md`, `src/main/resources/static`, `server/index.js`)를 분리해 구성하며 `telemetry-server/app/main.py` 등에 명시된 실행·검증 명령(`pnpm run dev`, `pnpm run build`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 HTTP 라우터 안에 무거운 추론·데이터 수집·비즈니스 규칙을 한꺼번에 배치하면 요청 블로킹이 발생하고 선택적 모듈 장애가 전체 API 서버 중단으로 번지기 쉽습니다. 반면 `cs9527h/RikkaM`(TO-BE)에서는 `telemetry-server/app/main.py`, `web-ui/CLAUDE.md`, `pnpm run dev` 등 명시적 아티팩트를 기준으로 API 엔트리포인트와 코어 도메인 엔진·비동기 태스크를 분리하고 의존성 로드 실패 시의 폴백(Fallback) 및 요청 검증 예외 핸들러를 명시하여 운영 복원력을 확보합니다. 다만 비동기 태스크와 외부 스토리지 간 커넥션 풀 관리나 백그라운드 예외 전파가 누락될 수 있어 기동 시점 헬스체크와 구조화된 로깅 설정을 반드시 동반해야 합니다.

---

### 3.2 Rust 기반 `cargo check` 워크플로우 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`LunarWingOrg/lunarwing2`)

- **출처**: [`LunarWingOrg/lunarwing2`](https://github.com/LunarWingOrg/lunarwing2) · **핵심 스택**: `Rust`, `Claude Code`, `Stripe`, `PostgreSQL`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `ic/src/db/CLAUDE.md`, `ic/vendor/tar/.claude/CLAUDE.md` 발췌본을 기반으로 확인되는 `LunarWingOrg/lunarwing2` 저장소는 Rust, Claude Code, Stripe 스택 위에서 Rust 기반 `cargo check` 워크플로우 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/db/postgres.rs`, `src/db/libsql`, `src/db/mod.rs`)를 분리해 구성하며 `ic/src/db/CLAUDE.md` 등에 명시된 실행·검증 명령(`cargo check`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `LunarWingOrg/lunarwing2`(TO-BE)에서는 `ic/src/db/CLAUDE.md`, `ic/vendor/tar/.claude/CLAUDE.md`, `cargo check` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `mattf/llama-stack`의 `CLAUDE.md` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `shepherdjerred/monorepo`의 `CLAUDE.md` 구성처럼 독립 스킬 디렉터리 격리 및 등록·버전 드리프트 게이트 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Aquaticats/Monochromatic`의 `CLAUDE.md` 구성처럼 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-29 수집 시점의 공개 저장소 `CLAUDE.md`, `telemetry-server/app/main.py` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
