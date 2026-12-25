---
title: '[Trend] 2026-12-26: Python, Claude Code 기반 계획·실행·검증 에이전트 역할 분리와 모듈형 런타임'
pubDatetime: '2026-12-26T00:00:00Z'
description: 2026-12-26 수집된 ClickHouse/loom, Tristan578/project-forge, MarkusNeusinger/anyplot 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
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
| 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜 | `ClickHouse/loom`, `Tristan578/project-forge`, `daniel-stephens/Literate` | 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, MCP 도구 스키마 분리 및 런타임 세션 격리, 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정 |
| 풀스택 SaaS 인프라·결제 파이프라인 및 서비스 아키텍처 | `MarkusNeusinger/anyplot`, `albiexai/synth-city`, `pytorch/pytorch` | Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일, FastAPI 비동기 계층 분리 및 모듈별 예외·기동 가드레일, Ray 기반 분산 오케스트레이션 및 학습·추론 엔진 계층화 |

---

## 2. 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜

### 2.1 Python 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`ClickHouse/loom`)

- **출처**: [`ClickHouse/loom`](https://github.com/ClickHouse/loom) · **핵심 스택**: `Python`, `Claude Code`, `LangGraph`, `CrewAI`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `bench/acceptance/memory_app.py` 발췌본을 기반으로 확인되는 `ClickHouse/loom` 저장소는 Python, Claude Code, LangGraph 스택 위에서 Python 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Claude Code`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `ClickHouse/loom`(TO-BE)에서는 `CLAUDE.md`, `bench/acceptance/memory_app.py` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.2 Next.js 기반 `src/bridge` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`Tristan578/project-forge`)

- **출처**: [`Tristan578/project-forge`](https://github.com/Tristan578/project-forge) · **핵심 스택**: `Next.js`, `React`, `TypeScript`, `Rust`, `MCP`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `.claude/CLAUDE.md`, `.cursorrules` 발췌본을 기반으로 확인되는 `Tristan578/project-forge` 저장소는 Next.js, React, TypeScript 스택 위에서 Next.js 기반 `src/bridge` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/bridge`)를 분리해 구성하며 문서 내 주요 섹션(`SpawnForge Constitution`, `Product Vision`, `Core Architecture ("The Sandwich")`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `Tristan578/project-forge`(TO-BE)에서는 `.claude/CLAUDE.md`, `.cursorrules`, `src/bridge` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.3 Python 기반 `_no_auto` 중심의 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합 (`daniel-stephens/Literate`)

- **출처**: [`daniel-stephens/Literate`](https://github.com/daniel-stephens/Literate) · **핵심 스택**: `Python`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `pytest`, `WebSocket` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `tests/api/test_app.py` 발췌본을 기반으로 확인되는 `daniel-stephens/Literate` 저장소는 Python, Claude Code, OpenAI SDK 스택 위에서 Python 기반 `_no_auto` 중심의 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/review.sh`, `docs/SPEC.md`)를 분리해 구성하며 핵심 심볼(`_no_auto`, `client`)을 중심으로 실행 흐름을 정의하고 `CLAUDE.md` 등에 명시된 실행·검증 명령(`pytest from`, `pytest`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 LLM 벤더 SDK에 비즈니스 로직이 강하게 결합되고 코딩 에이전트에게 구두 프롬프트로만 아키텍처 규칙을 전달하면 모델 전환이나 장기 세션에서 코드 일관성이 쉽게 무너집니다. 반면 `daniel-stephens/Literate`(TO-BE)에서는 `CLAUDE.md`, `tests/api/test_app.py`, `pytest from` 등 명시적 아티팩트를 기준으로 OpenAI·Anthropic·Gemini 등을 추상화한 프로바이더 계층을 두고 저장소 루트 규칙 파일에 빌드·테스트 명령과 모듈 경계를 명시하여 에이전트 협업의 재현성을 높입니다. 다만 다중 모델 지원에 따른 프롬프트·토큰 특성 차이와 규칙 문서 드리프트를 방지하기 위해 CI 파이프라인에서 계약 테스트와 문서 최신성 검증을 병행해야 합니다.

---

## 3. 풀스택 SaaS 인프라·결제 파이프라인 및 서비스 아키텍처

### 3.1 Python 기반 `docs/project-guide.md` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`MarkusNeusinger/anyplot`)

- **출처**: [`MarkusNeusinger/anyplot`](https://github.com/MarkusNeusinger/anyplot) · **핵심 스택**: `Python`, `Claude Code`, `Stripe`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `agents/main.py` 발췌본을 기반으로 확인되는 `MarkusNeusinger/anyplot` 저장소는 Python, Claude Code, Stripe 스택 위에서 Python 기반 `docs/project-guide.md` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/project-guide.md`, `api/routers/agent.py`, `api/routers/agent_public.py`)를 분리해 구성하며 문서 내 주요 섹션(`Important Rules`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `MarkusNeusinger/anyplot`(TO-BE)에서는 `CLAUDE.md`, `agents/main.py`, `docs/project-guide.md` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

### 3.2 FastAPI 기반 `npm run dev` 워크플로우 기반 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화 (`albiexai/synth-city`)

- **출처**: [`albiexai/synth-city`](https://github.com/albiexai/synth-city) · **핵심 스택**: `FastAPI`, `Python`, `MCP`, `Claude Code`, `OpenAI SDK`, `SQLAlchemy` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `backend/app/main.py` 발췌본을 기반으로 확인되는 `albiexai/synth-city` 저장소는 FastAPI, Python, MCP 스택 위에서 FastAPI 기반 `npm run dev` 워크플로우 기반 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/install.sh`, `scripts/dev.sh`, `scripts/build.sh`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`npm run dev`, `npm run build`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 HTTP 라우터 안에 무거운 추론·데이터 수집·비즈니스 규칙을 한꺼번에 배치하면 요청 블로킹이 발생하고 선택적 모듈 장애가 전체 API 서버 중단으로 번지기 쉽습니다. 반면 `albiexai/synth-city`(TO-BE)에서는 `CLAUDE.md`, `backend/app/main.py`, `npm run dev` 등 명시적 아티팩트를 기준으로 API 엔트리포인트와 코어 도메인 엔진·비동기 태스크를 분리하고 의존성 로드 실패 시의 폴백(Fallback) 및 요청 검증 예외 핸들러를 명시하여 운영 복원력을 확보합니다. 다만 비동기 태스크와 외부 스토리지 간 커넥션 풀 관리나 백그라운드 예외 전파가 누락될 수 있어 기동 시점 헬스체크와 구조화된 로깅 설정을 반드시 동반해야 합니다.

---

### 3.3 Python 기반 분산 액터 기반 롤아웃 생성과 학습·추론 백엔드 분리 (`pytorch/pytorch`)

- **출처**: [`pytorch/pytorch`](https://github.com/pytorch/pytorch) · **핵심 스택**: `Python`, `Claude Code`, `PyTorch` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `benchmarks/instruction_counts/main.py` 발췌본을 기반으로 확인되는 `pytorch/pytorch` 저장소는 Python, Claude Code, PyTorch 스택 위에서 Python 기반 분산 액터 기반 롤아웃 생성과 학습·추론 백엔드 분리을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`AI Policy — MANDATORY`, `mypy: ignore-errors`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 언어모델의 강화학습(RL)이나 고속 추론 서버에서 롤아웃 생성, 보상 계산, 가중치 동기화를 단일 스크립트로 묶으면 GPU 유휴 시간과 체크포인트 병목이 심각해집니다. 반면 `pytorch/pytorch`(TO-BE)에서는 `CLAUDE.md`, `benchmarks/instruction_counts/main.py` 등 명시적 아티팩트를 기준으로 오케스트레이션 코어, 추론 엔진(SGLang/vLLM), 학습 백엔드(Megatron), 분산 체크포인트 서비스를 계층별로 분리하고 게이트웨이 어댑터로 실험 프로토콜을 표준화합니다. 다만 다중 노드 클러스터와 GPU 메모리 토폴로지에 민감하므로 단위 컴포넌트 모킹 테스트와 실제 분산 환경의 가중치 변환 회귀 테스트를 이원화해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `ClickHouse/loom`의 `CLAUDE.md` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Tristan578/project-forge`의 `.claude/CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `MarkusNeusinger/anyplot`의 `CLAUDE.md` 구성처럼 Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-26 수집 시점의 공개 저장소 `CLAUDE.md`, `.claude/CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
