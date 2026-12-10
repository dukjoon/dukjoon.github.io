---
title: '[Trend] 2026-12-07: MCP, Claude Code 기반 MCP 도구 스키마 분리와 모듈형 런타임'
pubDatetime: '2026-12-07T00:00:00Z'
description: 2026-12-07 수집된 WhiteChronos/ChatGPT, Cle0726/cle-core, openshift/release-tests 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- mcp
- claude-md
- supabase
- langgraph
draft: false
---

2026-12-07 수집된 오픈소스 저장소들에서는 MCP, Claude Code, Supabase, LangGraph 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처 | `WhiteChronos/ChatGPT`, `openshift/release-tests`, `expat-ready/xpatready`, `parkhb018-source/benefits_on` | MCP 도구 스키마 분리 및 런타임 세션 격리, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화, 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화 |
| 크로스 플랫폼·모바일 에이전트 클라이언트 및 내장 런타임 | `Cle0726/cle-core`, `AdamHoppe98/Factory` | 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화, Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 |

---

## 2. MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처

### 2.1 MCP 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`WhiteChronos/ChatGPT`)

- **출처**: [`WhiteChronos/ChatGPT`](https://github.com/WhiteChronos/ChatGPT) · **핵심 스택**: `MCP`, `Claude Code`, `Supabase`, `LangGraph`, `CrewAI`, `OpenAI SDK` · **적용 판단**: `Trial`
- **기술 개요**: `vendor/affaan-m-ecc/CLAUDE.md`, `vendor/affaan-m-ecc/docs/es/CLAUDE.md` 발췌본을 기반으로 확인되는 `WhiteChronos/ChatGPT` 저장소는 MCP, Claude Code, Supabase 스택 위에서 MCP 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Prompt Defense Baseline`, `Descripción General del Proyecto`, `Línea de Base de Defensa de Prompts`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `WhiteChronos/ChatGPT`(TO-BE)에서는 `vendor/affaan-m-ecc/CLAUDE.md`, `vendor/affaan-m-ecc/docs/es/CLAUDE.md` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.2 Python 기반 `GitHubApp` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`openshift/release-tests`)

- **출처**: [`openshift/release-tests`](https://github.com/openshift/release-tests) · **핵심 스택**: `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `oar/core/github_app.py` 발췌본을 기반으로 확인되는 `openshift/release-tests` 저장소는 Python, Claude Code 스택 위에서 Python 기반 `GitHubApp` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 핵심 심볼(`GitHubApp`, `__init__`)을 중심으로 실행 흐름을 정의하고 `CLAUDE.md` 등에 명시된 실행·검증 명령(`make install`, `make uninstall`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `openshift/release-tests`(TO-BE)에서는 `CLAUDE.md`, `oar/core/github_app.py`, `make install` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

### 2.3 React 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`expat-ready/xpatready`)

- **출처**: [`expat-ready/xpatready`](https://github.com/expat-ready/xpatready) · **핵심 스택**: `React`, `Claude Code`, `Stripe`, `PostgreSQL`, `Prisma` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `ai-workers/problem-1-pathway-setup-and-form-filling/CLAUDE.m` 발췌본을 기반으로 확인되는 `expat-ready/xpatready` 저장소는 React, Claude Code, Stripe 스택 위에서 React 기반 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Expat Ready — working folder`, `Current work: Pathway Configurator reference build`, `Solution 1 folder`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `expat-ready/xpatready`(TO-BE)에서는 `CLAUDE.md`, `ai-workers/problem-1-pathway-setup-and-form-filling/CLAUDE.m` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.4 Python 기반 `docs/tools/business-survival-calc/03_QA_Test_Cases` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리 (`parkhb018-source/benefits_on`)

- **출처**: [`parkhb018-source/benefits_on`](https://github.com/parkhb018-source/benefits_on) · **핵심 스택**: `Python`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `pages/tools/business-survival-calc/CLAUDE.md` 발췌본을 기반으로 확인되는 `parkhb018-source/benefits_on` 저장소는 Python, Claude Code 스택 위에서 Python 기반 `docs/tools/business-survival-calc/03_QA_Test_Cases` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/tools/business-survival-calc/03_QA_Test_Cases`)를 분리해 구성하며 문서 내 주요 섹션(`프로젝트 개요`, `기술 스택 / 빌드`, `데이터 흐름 (중요)`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 문서 수집, 임베딩, 에이전트 추론 루프를 동기식 웹 서버 프로세스 하나에서 처리하면 대용량 문서 색인이나 장시간 추론 시 API 응답 지연이 급증합니다. 반면 `parkhb018-source/benefits_on`(TO-BE)에서는 `CLAUDE.md`, `pages/tools/business-survival-calc/CLAUDE.md`, `docs/tools/business-survival-calc/03_QA_Test_Cases` 등 명시적 아티팩트를 기준으로 백엔드 API와 비동기 태스크 큐(Celery/Worker), 프론트엔드 워크스페이스를 도메인 경계로 분리하고 마이그레이션 전용 엔트리포인트를 구분하여 대규모 RAG 워크플로우를 안정적으로 운영합니다. 다만 웹 서버와 워커 프로세스, 메시지 브로커를 함께 운영해야 하므로 로컬 개발 및 컨테이너 배포 시 헬스체크와 워커 동시성 튜닝이 필요합니다.

---

## 3. 크로스 플랫폼·모바일 에이전트 클라이언트 및 내장 런타임

### 3.1 Claude Code 기반 `pnpm install` 워크플로우 기반 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화 (`Cle0726/cle-core`)

- **출처**: [`Cle0726/cle-core`](https://github.com/Cle0726/cle-core) · **핵심 스택**: `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK`, `pnpm` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `apps/android/CLAUDE.md` 발췌본을 기반으로 확인되는 `Cle0726/cle-core` 저장소는 Claude Code, OpenAI SDK, Anthropic SDK 스택 위에서 Claude Code 기반 `pnpm install` 워크플로우 기반 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/build-cle-core.mjs`, `scripts/pack-cle-core.mjs`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`pnpm install`, `pnpm build`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 모바일이나 데스크톱 클라이언트에서 UI 화면 코드 안에 각 AI 벤더 호출과 문서 파싱, 다국어 번역 리소스를 직접 결합하면 앱 빌드 시간과 유지보수 복잡도가 크게 증가합니다. 반면 `Cle0726/cle-core`(TO-BE)에서는 `CLAUDE.md`, `apps/android/CLAUDE.md`, `pnpm install` 등 명시적 아티팩트를 기준으로 UI·AI SDK 추상화·문서 파서·검색 모듈을 다중 모듈 아키텍처로 격리하고 터미널 기반 번역·검증 도구나 시뮬레이터 테스트 규칙을 병행하여 클라이언트 품질을 관리합니다. 다만 네이티브 모듈과 내장 웹/TUI 도구 간 빌드 파이프라인이 나뉘므로 릴리스 아티팩트 패키징과 CI 러너의 리소스 제약을 고려한 테스트 설계가 요구됩니다.

---

### 3.2 Python 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`AdamHoppe98/Factory`)

- **출처**: [`AdamHoppe98/Factory`](https://github.com/AdamHoppe98/Factory) · **핵심 스택**: `Python`, `Claude Code`, `Stripe` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `projects/AdamAddon/.claude/CLAUDE.md` 발췌본을 기반으로 확인되는 `AdamHoppe98/Factory` 저장소는 Python, Claude Code, Stripe 스택 위에서 Python 기반 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`CLAUDE.md – Factory`, `How we work (important)`, `AdamAddon — ground rules`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `AdamHoppe98/Factory`(TO-BE)에서는 `CLAUDE.md`, `projects/AdamAddon/.claude/CLAUDE.md` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `WhiteChronos/ChatGPT`의 `vendor/affaan-m-ecc/CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Cle0726/cle-core`의 `CLAUDE.md` 구성처럼 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `openshift/release-tests`의 `CLAUDE.md` 구성처럼 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-07 수집 시점의 공개 저장소 `vendor/affaan-m-ecc/CLAUDE.md`, `CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
