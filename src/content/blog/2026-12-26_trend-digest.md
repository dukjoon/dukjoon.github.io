---
title: '[Trend] 2026-12-26: Python, Claude Code 기반 계획·실행·검증 에이전트 역할 분리와 모듈형 런타임'
pubDatetime: '2026-12-26T00:00:00Z'
description: 2026-12-26 수집된 ClickHouse/loom, garrytan/gbrain, Tristan578/project-forge 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- python
- claude-md
- langgraph
- crewai
draft: false
---

2026-12-26 수집된 오픈소스 저장소들에서는 Python, Claude Code, LangGraph, CrewAI 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜 | `ClickHouse/loom`, `garrytan/gbrain`, `MarkusNeusinger/anyplot` | 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, MCP 도구 스키마 분리 및 런타임 세션 격리, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 |
| 풀스택 SaaS 인프라·결제 파이프라인 및 서비스 아키텍처 | `Tristan578/project-forge`, `dikatapulta/HospitalityAIPlatform`, `kaiharimoto/kai-master-tool` | Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일, FastAPI 비동기 계층 분리 및 모듈별 예외·기동 가드레일, 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화 |

---

## 2. 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜

### 2.1 Python 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`ClickHouse/loom`)

- **출처**: [`ClickHouse/loom`](https://github.com/ClickHouse/loom) · **핵심 스택**: `Python`, `Claude Code`, `LangGraph`, `CrewAI`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `bench/acceptance/memory_app.py` 발췌본을 기반으로 확인되는 `ClickHouse/loom` 저장소는 Python, Claude Code, LangGraph 스택 위에서 Python 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Claude Code`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `ClickHouse/loom`(TO-BE)에서는 `CLAUDE.md`, `bench/acceptance/memory_app.py` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.2 MCP 기반 `docs/architecture/brains-and-sources.md` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`garrytan/gbrain`)

- **출처**: [`garrytan/gbrain`](https://github.com/garrytan/gbrain) · **핵심 스택**: `MCP`, `Claude Code`, `Supabase`, `PostgreSQL`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `templates/bootstrap/CLAUDE.md.template` 발췌본을 기반으로 확인되는 `garrytan/gbrain` 저장소는 MCP, Claude Code, Supabase 스택 위에서 MCP 기반 `docs/architecture/brains-and-sources.md` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/architecture/brains-and-sources.md`, `skills/conventions/brain-routing.md`)를 분리해 구성하며 문서 내 주요 섹션(`North Star & Two Axes`, `Architecture and cross-cutting invariants`, `Claude Code specifics`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `garrytan/gbrain`(TO-BE)에서는 `CLAUDE.md`, `templates/bootstrap/CLAUDE.md.template`, `docs/architecture/brains-and-sources.md` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.3 Python 기반 `docs/project-guide.md` 모듈 분리와 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`MarkusNeusinger/anyplot`)

- **출처**: [`MarkusNeusinger/anyplot`](https://github.com/MarkusNeusinger/anyplot) · **핵심 스택**: `Python`, `Claude Code`, `Stripe`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `agents/main.py` 발췌본을 기반으로 확인되는 `MarkusNeusinger/anyplot` 저장소는 Python, Claude Code, Stripe 스택 위에서 Python 기반 `docs/project-guide.md` 모듈 분리와 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/project-guide.md`, `api/routers/agent.py`, `api/routers/agent_public.py`)를 분리해 구성하며 문서 내 주요 섹션(`Important Rules`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `MarkusNeusinger/anyplot`(TO-BE)에서는 `CLAUDE.md`, `agents/main.py`, `docs/project-guide.md` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

## 3. 풀스택 SaaS 인프라·결제 파이프라인 및 서비스 아키텍처

### 3.1 Next.js 기반 `src/bridge` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`Tristan578/project-forge`)

- **출처**: [`Tristan578/project-forge`](https://github.com/Tristan578/project-forge) · **핵심 스택**: `Next.js`, `React`, `TypeScript`, `Rust`, `MCP`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `.claude/CLAUDE.md`, `.cursorrules` 발췌본을 기반으로 확인되는 `Tristan578/project-forge` 저장소는 Next.js, React, TypeScript 스택 위에서 Next.js 기반 `src/bridge` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/bridge`)를 분리해 구성하며 문서 내 주요 섹션(`SpawnForge Constitution`, `Product Vision`, `Core Architecture ("The Sandwich")`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `Tristan578/project-forge`(TO-BE)에서는 `.claude/CLAUDE.md`, `.cursorrules`, `src/bridge` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

### 3.2 FastAPI 기반 `memory` 중심의 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화 (`dikatapulta/HospitalityAIPlatform`)

- **출처**: [`dikatapulta/HospitalityAIPlatform`](https://github.com/dikatapulta/HospitalityAIPlatform) · **핵심 스택**: `FastAPI`, `Python`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `ops/load/load_app.py` 발췌본을 기반으로 확인되는 `dikatapulta/HospitalityAIPlatform` 저장소는 FastAPI, Python, Claude Code 스택 위에서 FastAPI 기반 `memory` 중심의 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/GLOSSARY.md`, `docs/adr`)를 분리해 구성하며 핵심 심볼(`memory`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`CLAUDE.md — точка входа для LLM`, `Обязательно перед любой задачей`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 HTTP 라우터 안에 무거운 추론·데이터 수집·비즈니스 규칙을 한꺼번에 배치하면 요청 블로킹이 발생하고 선택적 모듈 장애가 전체 API 서버 중단으로 번지기 쉽습니다. 반면 `dikatapulta/HospitalityAIPlatform`(TO-BE)에서는 `CLAUDE.md`, `ops/load/load_app.py`, `memory` 등 명시적 아티팩트를 기준으로 API 엔트리포인트와 코어 도메인 엔진·비동기 태스크를 분리하고 의존성 로드 실패 시의 폴백(Fallback) 및 요청 검증 예외 핸들러를 명시하여 운영 복원력을 확보합니다. 다만 비동기 태스크와 외부 스토리지 간 커넥션 풀 관리나 백그라운드 예외 전파가 누락될 수 있어 기동 시점 헬스체크와 구조화된 로깅 설정을 반드시 동반해야 합니다.

---

### 3.3 Rust 기반 `docs/perf/RUST-PLAN.md` 모듈 분리와 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화 (`kaiharimoto/kai-master-tool`)

- **출처**: [`kaiharimoto/kai-master-tool`](https://github.com/kaiharimoto/kai-master-tool) · **핵심 스택**: `Rust`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK`, `Kotlin` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `docs/rust/start/CLAUDE.md` 발췌본을 기반으로 확인되는 `kaiharimoto/kai-master-tool` 저장소는 Rust, Claude Code, OpenAI SDK 스택 위에서 Rust 기반 `docs/perf/RUST-PLAN.md` 모듈 분리와 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/perf/RUST-PLAN.md`, `docs/rust/R0.md`, `docs/rust/R1.md`)를 분리해 구성하며 문서 내 주요 섹션(`Rust rewrite`, `Quick Start`, `What this is`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 모바일이나 데스크톱 클라이언트에서 UI 화면 코드 안에 각 AI 벤더 호출과 문서 파싱, 다국어 번역 리소스를 직접 결합하면 앱 빌드 시간과 유지보수 복잡도가 크게 증가합니다. 반면 `kaiharimoto/kai-master-tool`(TO-BE)에서는 `CLAUDE.md`, `docs/rust/start/CLAUDE.md`, `docs/perf/RUST-PLAN.md` 등 명시적 아티팩트를 기준으로 UI·AI SDK 추상화·문서 파서·검색 모듈을 다중 모듈 아키텍처로 격리하고 터미널 기반 번역·검증 도구나 시뮬레이터 테스트 규칙을 병행하여 클라이언트 품질을 관리합니다. 다만 네이티브 모듈과 내장 웹/TUI 도구 간 빌드 파이프라인이 나뉘므로 릴리스 아티팩트 패키징과 CI 러너의 리소스 제약을 고려한 테스트 설계가 요구됩니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `ClickHouse/loom`의 `CLAUDE.md` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `garrytan/gbrain`의 `CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Tristan578/project-forge`의 `.claude/CLAUDE.md` 구성처럼 Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-26 수집 시점의 공개 저장소 `CLAUDE.md`, `.claude/CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
