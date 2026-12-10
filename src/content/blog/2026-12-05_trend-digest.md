---
title: '[Trend] 2026-12-05: TypeScript, MCP 기반 MCP 도구 스키마 분리와 모듈형 런타임'
pubDatetime: '2026-12-05T00:00:00Z'
description: 2026-12-05 수집된 iannuttall/seo, SanderKnape/kandev, fuirian/series-keeper 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- typescript
- mcp
- claude-md
- stripe
draft: false
---

2026-12-05 수집된 오픈소스 저장소들에서는 TypeScript, MCP, Claude Code, Stripe 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처 | `iannuttall/seo`, `SanderKnape/kandev`, `luoshaozhuo/wind-hub`, `arisnachy/phoenix-harnes`, `ertanok/mila-yatirim-sistemi` | MCP 도구 스키마 분리 및 런타임 세션 격리, 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, 독립 스킬 디렉터리 격리 및 등록·버전 드리프트 게이트, 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 |
| 비동기 API 서버·백그라운드 워커 및 도메인 모듈 분리 | `fuirian/series-keeper` | FastAPI 비동기 계층 분리 및 모듈별 예외·기동 가드레일 |

---

## 2. MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처

### 2.1 TypeScript 기반 `apps/mcp` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`iannuttall/seo`)

- **출처**: [`iannuttall/seo`](https://github.com/iannuttall/seo) · **핵심 스택**: `TypeScript`, `MCP`, `Claude Code`, `Stripe`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `apps/web/CLAUDE.md` 발췌본을 기반으로 확인되는 `iannuttall/seo` 저장소는 TypeScript, MCP, Claude Code 스택 위에서 TypeScript 기반 `apps/mcp` 모듈 분리와 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`apps/mcp`, `apps/web`, `apps/web/AGENTS.md`)를 분리해 구성하며 문서 내 주요 섹션(`Agent Notes`, `Code patterns`, `Site agent notes`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `iannuttall/seo`(TO-BE)에서는 `CLAUDE.md`, `apps/web/CLAUDE.md`, `apps/mcp` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.2 React 기반 `pnpm from` 워크플로우 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`SanderKnape/kandev`)

- **출처**: [`SanderKnape/kandev`](https://github.com/SanderKnape/kandev) · **핵심 스택**: `React`, `Claude Code`, `OpenAI SDK`, `Gemini SDK`, `pnpm`, `Tauri` · **적용 판단**: `Trial`
- **기술 개요**: `.github/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `SanderKnape/kandev` 저장소는 React, Claude Code, OpenAI SDK 스택 위에서 React 기반 `pnpm from` 워크플로우 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`packages/types`, `apps/backend`)를 분리해 구성하며 `.github/CLAUDE.md` 등에 명시된 실행·검증 명령(`pnpm from`, `make -`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `SanderKnape/kandev`(TO-BE)에서는 `.github/CLAUDE.md`, `CLAUDE.md`, `pnpm from` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.3 Python 기반 `scripts/dev.py` 모듈 분리와 플러그인·스킬 패키지 분리와 매니페스트 정합성 검증 (`luoshaozhuo/wind-hub`)

- **출처**: [`luoshaozhuo/wind-hub`](https://github.com/luoshaozhuo/wind-hub) · **핵심 스택**: `Python`, `Claude Code`, `Stripe`, `gRPC` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `src/cli/main.py` 발췌본을 기반으로 확인되는 `luoshaozhuo/wind-hub` 저장소는 Python, Claude Code, Stripe 스택 위에서 Python 기반 `scripts/dev.py` 모듈 분리와 플러그인·스킬 패키지 분리와 매니페스트 정합성 검증을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/dev.py`)를 분리해 구성하며 문서 내 주요 섹션(`Claude Code / Codex 执行入口`, `1. 环境`, `2. 规则入口`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트 확장 스킬과 훅 스크립트를 루트 프로젝트 의존성에 뒤섞어 관리하면 플러그인 간 패키지 충돌과 버전 드리프트를 추적하기 어렵습니다. 반면 `luoshaozhuo/wind-hub`(TO-BE)에서는 `CLAUDE.md`, `src/cli/main.py`, `scripts/dev.py` 등 명시적 아티팩트를 기준으로 개별 스킬과 플러그인을 독립 워크스페이스 패키지로 격리하고 단일 매니페스트 검증 스크립트로 설치 스크립트 쌍과 종료 코드를 사전 점검해 확장 생태계의 안정성을 지킵니다. 다만 플러그인별 독립 매니페스트를 유지해야 하므로 공통 유틸리티 변경 시 버전 동기화 자동화 스크립트가 뒷받침되어야 합니다.

---

### 2.4 Claude Code 기반 `docs/AGENTS.md` 모듈 분리와 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합 (`arisnachy/phoenix-harnes`)

- **출처**: [`arisnachy/phoenix-harnes`](https://github.com/arisnachy/phoenix-harnes) · **핵심 스택**: `Claude Code`, `SQLite`, `OpenAI SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `agents/notes/implemented/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `arisnachy/phoenix-harnes` 저장소는 Claude Code, SQLite, OpenAI SDK 스택 위에서 Claude Code 기반 `docs/AGENTS.md` 모듈 분리와 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/AGENTS.md`, `skills/dsh-archive-agent-notes/SKILL.md`, `docs/architecture.md`)를 분리해 구성하며 문서 내 주요 섹션(`AGENTS.md — Implemented Agent Notes`, `Keep an implemented Agent Note current with what actually sh`, `This is not a license to rewrite the decision`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 LLM 벤더 SDK에 비즈니스 로직이 강하게 결합되고 코딩 에이전트에게 구두 프롬프트로만 아키텍처 규칙을 전달하면 모델 전환이나 장기 세션에서 코드 일관성이 쉽게 무너집니다. 반면 `arisnachy/phoenix-harnes`(TO-BE)에서는 `agents/notes/implemented/CLAUDE.md`, `CLAUDE.md`, `docs/AGENTS.md` 등 명시적 아티팩트를 기준으로 OpenAI·Anthropic·Gemini 등을 추상화한 프로바이더 계층을 두고 저장소 루트 규칙 파일에 빌드·테스트 명령과 모듈 경계를 명시하여 에이전트 협업의 재현성을 높입니다. 다만 다중 모델 지원에 따른 프롬프트·토큰 특성 차이와 규칙 문서 드리프트를 방지하기 위해 CI 파이프라인에서 계약 테스트와 문서 최신성 검증을 병행해야 합니다.

---

### 2.5 Python 기반 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`ertanok/mila-yatirim-sistemi`)

- **출처**: [`ertanok/mila-yatirim-sistemi`](https://github.com/ertanok/mila-yatirim-sistemi) · **핵심 스택**: `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `Justin/backtest_H5_main.py` 발췌본을 기반으로 확인되는 `ertanok/mila-yatirim-sistemi` 저장소는 Python, Claude Code 스택 위에서 Python 기반 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`MiLA YATIRIM SiSTEMi — CLAUDE CODE TALiMATLARI`, `Genel`, `Proje Listesi (guncel — PI_cekirdek.md ile ayni numaralandir`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `ertanok/mila-yatirim-sistemi`(TO-BE)에서는 `CLAUDE.md`, `Justin/backtest_H5_main.py` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

## 3. 비동기 API 서버·백그라운드 워커 및 도메인 모듈 분리

### 3.1 FastAPI 기반 `create_app` 중심의 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화 (`fuirian/series-keeper`)

- **출처**: [`fuirian/series-keeper`](https://github.com/fuirian/series-keeper) · **핵심 스택**: `FastAPI`, `Next.js`, `React`, `TypeScript`, `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `api/src/skapi/main.py` 발췌본을 기반으로 확인되는 `fuirian/series-keeper` 저장소는 FastAPI, Next.js, React 스택 위에서 FastAPI 기반 `create_app` 중심의 비동기 API 엔트리포인트와 코어 도메인 엔진 모듈화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/backend-plan.md`, `src/lib/api.ts`)를 분리해 구성하며 핵심 심볼(`create_app`, `lifespan`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`SeriesKeeper — Claude 작업 규칙`, `아키텍처 원칙 (docs/backend-plan.md)`, `서버가 켜질 때 DB 연결 풀을 만들고, 꺼질 때 닫는다`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 HTTP 라우터 안에 무거운 추론·데이터 수집·비즈니스 규칙을 한꺼번에 배치하면 요청 블로킹이 발생하고 선택적 모듈 장애가 전체 API 서버 중단으로 번지기 쉽습니다. 반면 `fuirian/series-keeper`(TO-BE)에서는 `CLAUDE.md`, `api/src/skapi/main.py`, `create_app` 등 명시적 아티팩트를 기준으로 API 엔트리포인트와 코어 도메인 엔진·비동기 태스크를 분리하고 의존성 로드 실패 시의 폴백(Fallback) 및 요청 검증 예외 핸들러를 명시하여 운영 복원력을 확보합니다. 다만 비동기 태스크와 외부 스토리지 간 커넥션 풀 관리나 백그라운드 예외 전파가 누락될 수 있어 기동 시점 헬스체크와 구조화된 로깅 설정을 반드시 동반해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `iannuttall/seo`의 `CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `SanderKnape/kandev`의 `.github/CLAUDE.md` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `fuirian/series-keeper`의 `CLAUDE.md` 구성처럼 FastAPI 비동기 계층 분리 및 모듈별 예외·기동 가드레일 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-05 수집 시점의 공개 저장소 `CLAUDE.md`, `.github/CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
