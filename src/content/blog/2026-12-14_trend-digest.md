---
title: '[Trend] 2026-12-14: Python, MCP 기반 MCP 도구 스키마 분리와 모듈형 런타임'
pubDatetime: '2026-12-14T00:00:00Z'
description: 2026-12-14 수집된 kirodotdev/KiroCrew, vedangvatsa/Web3-Jobs, VehpuS/singing-synthesis 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- python
- mcp
- claude-md
- supabase
draft: false
---

2026-12-14 수집된 오픈소스 저장소들에서는 Python, MCP, Claude Code, Supabase 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처 | `kirodotdev/KiroCrew`, `vedangvatsa/Web3-Jobs`, `VehpuS/singing-synthesis` | MCP 도구 스키마 분리 및 런타임 세션 격리, DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 |
| 오픈소스 모듈러 아키텍처 및 도메인 워크플로우 자동화 | `jansonprotocol/tempo-guard`, `paiml/aprender`, `Timbukto/TeSentinel` | 핵심 도메인 모듈 격리 및 표준화된 로컬 실행·검증 구조, 모노레포 패키지 경계 및 공유 상수·타입체크 파이프라인, Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 |

---

## 2. MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처

### 2.1 Python 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`kirodotdev/KiroCrew`)

- **출처**: [`kirodotdev/KiroCrew`](https://github.com/kirodotdev/KiroCrew) · **핵심 스택**: `Python`, `MCP`, `Claude Code`, `Supabase`, `Stripe`, `OpenAI SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `src/kiro_crew/cli_commands_app.py` 발췌본을 기반으로 확인되는 `kirodotdev/KiroCrew` 저장소는 Python, MCP, Claude Code 스택 위에서 Python 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`CLAUDE.md — Kiro Crew`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `kirodotdev/KiroCrew`(TO-BE)에서는 `CLAUDE.md`, `src/kiro_crew/cli_commands_app.py` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.2 Next.js 기반 `api/email/unsubscribe` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리 (`vedangvatsa/Web3-Jobs`)

- **출처**: [`vedangvatsa/Web3-Jobs`](https://github.com/vedangvatsa/Web3-Jobs) · **핵심 스택**: `Next.js`, `TypeScript`, `MCP`, `Claude Code`, `Cursor Rules`, `Stripe` · **적용 판단**: `Trial`
- **기술 개요**: `.cursorrules`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `vedangvatsa/Web3-Jobs` 저장소는 Next.js, TypeScript, MCP 스택 위에서 Next.js 기반 `api/email/unsubscribe` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`api/email/unsubscribe`, `api/openapi.json`)를 분리해 구성하며 문서 내 주요 섹션(`Cursor Rules — Hashtagweb3.com Coding Agent Rules`, `Codebase Principles`, `API Conventions`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 문서 수집, 임베딩, 에이전트 추론 루프를 동기식 웹 서버 프로세스 하나에서 처리하면 대용량 문서 색인이나 장시간 추론 시 API 응답 지연이 급증합니다. 반면 `vedangvatsa/Web3-Jobs`(TO-BE)에서는 `.cursorrules`, `CLAUDE.md`, `api/email/unsubscribe` 등 명시적 아티팩트를 기준으로 백엔드 API와 비동기 태스크 큐(Celery/Worker), 프론트엔드 워크스페이스를 도메인 경계로 분리하고 마이그레이션 전용 엔트리포인트를 구분하여 대규모 RAG 워크플로우를 안정적으로 운영합니다. 다만 웹 서버와 워커 프로세스, 메시지 브로커를 함께 운영해야 하므로 로컬 개발 및 컨테이너 배포 시 헬스체크와 워커 동시성 튜닝이 필요합니다.

---

### 2.3 React 기반 `require_supported_numpy` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`VehpuS/singing-synthesis`)

- **출처**: [`VehpuS/singing-synthesis`](https://github.com/VehpuS/singing-synthesis) · **핵심 스택**: `React`, `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `NNSVS-proof-of-concept/streamlit_app/app.py` 발췌본을 기반으로 확인되는 `VehpuS/singing-synthesis` 저장소는 React, Python, Claude Code 스택 위에서 React 기반 `require_supported_numpy` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/oddvoices/js`, `src/sinsy/js`)를 분리해 구성하며 핵심 심볼(`require_supported_numpy`, `load_engine`, `build_labels`)을 중심으로 실행 흐름을 정의하고 `CLAUDE.md` 등에 명시된 실행·검증 명령(`npm run dev:skip-oddvoices`, `npm run dev`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `VehpuS/singing-synthesis`(TO-BE)에서는 `CLAUDE.md`, `NNSVS-proof-of-concept/streamlit_app/app.py`, `npm run dev:skip-oddvoices` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

## 3. 오픈소스 모듈러 아키텍처 및 도메인 워크플로우 자동화

### 3.1 Python 기반 `make it` 워크플로우 기반 도메인 기능 모듈 분리와 재현 가능한 실행 환경 구성 (`jansonprotocol/tempo-guard`)

- **출처**: [`jansonprotocol/tempo-guard`](https://github.com/jansonprotocol/tempo-guard) · **핵심 스택**: `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `backend/scripts/webapp.py` 발췌본을 기반으로 확인되는 `jansonprotocol/tempo-guard` 저장소는 Python, Claude Code 스택 위에서 Python 기반 `make it` 워크플로우 기반 도메인 기능 모듈 분리와 재현 가능한 실행 환경 구성을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/webapp.py`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`make it`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 도메인 기능과 설정·외부 연동 코드가 단일 스크립트로 얽혀 있으면 기능 확장이나 타 시스템 이식 시 사이드 이펙트를 예측하기 어렵습니다. 반면 `jansonprotocol/tempo-guard`(TO-BE)에서는 `CLAUDE.md`, `backend/scripts/webapp.py`, `make it` 등 명시적 아티팩트를 기준으로 핵심 실행 모듈과 설정·인터페이스 계층을 분리하고 명시적인 진입점 및 의존성 명세를 제공하여 로컬 개발과 자동화 파이프라인 양쪽에서 동일한 동작을 보장합니다. 다만 초기 모듈 분리 이후 실제 프로덕션 트래픽이나 엣지 케이스 입력에 대응하려면 단위 테스트 커버리지와 예외 처리 경계를 단계적으로 보강해야 합니다.

---

### 3.2 Python 기반 `cargo build` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리 (`paiml/aprender`)

- **출처**: [`paiml/aprender`](https://github.com/paiml/aprender) · **핵심 스택**: `Python`, `Rust`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `crates/aprender-compute/CLAUDE.md` 발췌본을 기반으로 확인되는 `paiml/aprender` 저장소는 Python, Rust, Claude Code 스택 위에서 Python 기반 `cargo build` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/specifications/aprender-monorepo-`, `docs/specifications/trueno-spec.md`, `docs/specifications/sub`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`cargo build`, `cargo test`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 브라우저 사이드패널, 백그라운드 워커, 콘텐츠 스크립트와 MCP 서버를 개별 저장소나 매직 넘버 위주로 작성하면 포트·타임아웃 불일치와 타입 오류가 빈번하게 발생합니다. 반면 `paiml/aprender`(TO-BE)에서는 `CLAUDE.md`, `crates/aprender-compute/CLAUDE.md`, `cargo build` 등 명시적 아티팩트를 기준으로 단일 모노레포 워크스페이스 안에서 엔트리포인트별 역할을 나누고 포트·타임아웃 상수를 공유 패키지로 중앙화하며 푸시 전 통합 린트·타입체크 게이트를 강제합니다. 다만 공유 패키지 수정이 전체 앱 빌드에 영향을 줄 수 있으므로 워크스페이스 패키지 간 의존성 방향을 단방향으로 유지해야 합니다.

---

### 3.3 FastAPI 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`Timbukto/TeSentinel`)

- **출처**: [`Timbukto/TeSentinel`](https://github.com/Timbukto/TeSentinel) · **핵심 스택**: `FastAPI`, `Python`, `Supabase`, `Stripe`, `SQLite`, `LangGraph` · **적용 판단**: `Trial`
- **기술 개요**: `src/tesentinel/webapp.py` 발췌본을 기반으로 확인되는 `Timbukto/TeSentinel` 저장소는 FastAPI, Python, Supabase 스택 위에서 FastAPI 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 저장소 발췌본(`src/tesentinel/webapp.py`)을 통해 컴포넌트 책임과 실행 구성을 정의합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `Timbukto/TeSentinel`(TO-BE)에서는 `src/tesentinel/webapp.py` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `kirodotdev/KiroCrew`의 `CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `vedangvatsa/Web3-Jobs`의 `.cursorrules` 구성처럼 DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `VehpuS/singing-synthesis`의 `CLAUDE.md` 구성처럼 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-14 수집 시점의 공개 저장소 `CLAUDE.md`, `.cursorrules` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
