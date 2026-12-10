---
title: '[Trend] 2026-11-28: FastAPI, Python 기반 DDD 기반 API·워커 분리와 모듈형 런타임'
pubDatetime: '2026-11-28T00:00:00Z'
description: 2026-11-28 수집된 graalsystems/tranibor, HoferTool/hofertool, Infrawaves/sglang 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- fastapi
- python
- claude-md
- supabase
draft: false
---

2026-11-28 수집된 오픈소스 저장소들에서는 FastAPI, Python, Claude Code, Supabase 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| 에이전틱 RAG 파이프라인 및 도메인 주도 워크플로우 엔진 | `graalsystems/tranibor`, `HoferTool/hofertool` | DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화, 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 |
| 분산 강화학습·추론 엔진 및 고성능 컴퓨팅 파이프라인 | `Infrawaves/sglang`, `sirosfoundation/sirosid-dev`, `agent-of-empires/agent-of-empires`, `Nirmaan-app/nirmaan_stack_frappe15_postgres_14` | Ray 기반 분산 오케스트레이션 및 학습·추론 엔진 계층화, 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화, 정적 타입 계약 기반 런타임 분리 및 빌드·검증 파이프라인, 핵심 도메인 모듈 격리 및 표준화된 로컬 실행·검증 구조 |

---

## 2. 에이전틱 RAG 파이프라인 및 도메인 주도 워크플로우 엔진

### 2.1 FastAPI 기반 `tests/docs/test_agent_instructions.py` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리 (`graalsystems/tranibor`)

- **출처**: [`graalsystems/tranibor`](https://github.com/graalsystems/tranibor) · **핵심 스택**: `FastAPI`, `Python`, `Claude Code`, `Supabase`, `Stripe`, `Pydantic` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `apps/api/src/tranibor_api/main.py` 발췌본을 기반으로 확인되는 `graalsystems/tranibor` 저장소는 FastAPI, Python, Claude Code 스택 위에서 FastAPI 기반 `tests/docs/test_agent_instructions.py` 모듈 분리와 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`tests/docs/test_agent_instructions.py`, `docs/plan`, `docs/adr`)를 분리해 구성하며 문서 내 주요 섹션(`Choregos — instructions for agents`, `Context`, `Languages`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 문서 수집, 임베딩, 에이전트 추론 루프를 동기식 웹 서버 프로세스 하나에서 처리하면 대용량 문서 색인이나 장시간 추론 시 API 응답 지연이 급증합니다. 반면 `graalsystems/tranibor`(TO-BE)에서는 `CLAUDE.md`, `apps/api/src/tranibor_api/main.py`, `tests/docs/test_agent_instructions.py` 등 명시적 아티팩트를 기준으로 백엔드 API와 비동기 태스크 큐(Celery/Worker), 프론트엔드 워크스페이스를 도메인 경계로 분리하고 마이그레이션 전용 엔트리포인트를 구분하여 대규모 RAG 워크플로우를 안정적으로 운영합니다. 다만 웹 서버와 워커 프로세스, 메시지 브로커를 함께 운영해야 하므로 로컬 개발 및 컨테이너 배포 시 헬스체크와 워커 동시성 튜닝이 필요합니다.

---

### 2.2 Python 기반 `pruefe` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화 (`HoferTool/hofertool`)

- **출처**: [`HoferTool/hofertool`](https://github.com/HoferTool/hofertool) · **핵심 스택**: `Python`, `Claude Code`, `Supabase`, `OpenAI SDK`, `Playwright` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `pruefstand/einrichtblatt_app.py` 발췌본을 기반으로 확인되는 `HoferTool/hofertool` 저장소는 Python, Claude Code, Supabase 스택 위에서 Python 기반 `pruefe` 중심의 선언적 에이전트 규칙 파일과 디렉터리별 작업 경계 구조화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/alt/app.js`, `src/alt/stil.css`)를 분리해 구성하며 핵심 심볼(`pruefe`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`Hofer Tool`, `Zuerst lesen: Kontext sparen`, `Einrichtblatt in der App (Test): Excel einlesen, Blatt je Ty`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 코드베이스에서 AI 코딩 에이전트가 프로젝트 고유 컨벤션이나 테스트 실행 방식을 모른 채 수정을 반복하면 불필요한 전체 빌드와 회귀 버그가 누적됩니다. 반면 `HoferTool/hofertool`(TO-BE)에서는 `CLAUDE.md`, `pruefstand/einrichtblatt_app.py`, `pruefe` 등 명시적 아티팩트를 기준으로 저장소 내 에이전트 규칙 문서에 아키텍처 디렉터리 구조, 필수 검증 커맨드, 금지 패턴을 선언적으로 정의하여 에이전트가 최소 컨텍스트만으로 정확한 수정·검증 루프를 수행하게 합니다. 다만 코드 구조가 변경될 때 에이전트 규칙 문서가 함께 갱신되지 않으면 오히려 잘못된 경로·명령을 유도할 수 있으므로 PR 리뷰에서 규칙 파일 동기화를 함께 점검해야 합니다.

---

## 3. 분산 강화학습·추론 엔진 및 고성능 컴퓨팅 파이프라인

### 3.1 Python 기반 `version` 중심의 분산 액터 기반 롤아웃 생성과 학습·추론 백엔드 분리 (`Infrawaves/sglang`)

- **출처**: [`Infrawaves/sglang`](https://github.com/Infrawaves/sglang) · **핵심 스택**: `Python`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK`, `PyTorch` · **적용 판단**: `Trial`
- **기술 개요**: `python/sglang/cli/main.py`, `python/sglang/multimodal_gen/.claude/CLAUDE.md` 발췌본을 기반으로 확인되는 `Infrawaves/sglang` 저장소는 Python, Claude Code, OpenAI SDK 스택 위에서 Python 기반 `version` 중심의 분산 액터 기반 롤아웃 생성과 학습·추론 백엔드 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/cookbook/diffusion`)를 분리해 구성하며 핵심 심볼(`version`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`complex sub commands`, `CLAUDE.md — sglang-diffusion (multimodal_gen)`, `What is this?`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 대규모 언어모델의 강화학습(RL)이나 고속 추론 서버에서 롤아웃 생성, 보상 계산, 가중치 동기화를 단일 스크립트로 묶으면 GPU 유휴 시간과 체크포인트 병목이 심각해집니다. 반면 `Infrawaves/sglang`(TO-BE)에서는 `python/sglang/cli/main.py`, `python/sglang/multimodal_gen/.claude/CLAUDE.md`, `version` 등 명시적 아티팩트를 기준으로 오케스트레이션 코어, 추론 엔진(SGLang/vLLM), 학습 백엔드(Megatron), 분산 체크포인트 서비스를 계층별로 분리하고 게이트웨이 어댑터로 실험 프로토콜을 표준화합니다. 다만 다중 노드 클러스터와 GPU 메모리 토폴로지에 민감하므로 단위 컴포넌트 모킹 테스트와 실제 분산 환경의 가중치 변환 회귀 테스트를 이원화해야 합니다.

---

### 3.2 Python 기반 `panel` 중심의 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화 (`sirosfoundation/sirosid-dev`)

- **출처**: [`sirosfoundation/sirosid-dev`](https://github.com/sirosfoundation/sirosid-dev) · **핵심 스택**: `Python`, `Claude Code`, `Docker` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `bootmgr/sirosid_bootmgr/app.py` 발췌본을 기반으로 확인되는 `sirosfoundation/sirosid-dev` 저장소는 Python, Claude Code, Docker 스택 위에서 Python 기반 `panel` 중심의 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/stack.py`)를 분리해 구성하며 핵심 심볼(`panel`)을 중심으로 실행 흐름을 정의하고 `CLAUDE.md` 등에 명시된 실행·검증 명령(`make help`, `make setup`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 모바일이나 데스크톱 클라이언트에서 UI 화면 코드 안에 각 AI 벤더 호출과 문서 파싱, 다국어 번역 리소스를 직접 결합하면 앱 빌드 시간과 유지보수 복잡도가 크게 증가합니다. 반면 `sirosfoundation/sirosid-dev`(TO-BE)에서는 `CLAUDE.md`, `bootmgr/sirosid_bootmgr/app.py`, `make help` 등 명시적 아티팩트를 기준으로 UI·AI SDK 추상화·문서 파서·검색 모듈을 다중 모듈 아키텍처로 격리하고 터미널 기반 번역·검증 도구나 시뮬레이터 테스트 규칙을 병행하여 클라이언트 품질을 관리합니다. 다만 네이티브 모듈과 내장 웹/TUI 도구 간 빌드 파이프라인이 나뉘므로 릴리스 아티팩트 패키징과 CI 러너의 리소스 제약을 고려한 테스트 설계가 요구됩니다.

---

### 3.3 TypeScript 기반 `cargo build` 워크플로우 기반 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계 (`agent-of-empires/agent-of-empires`)

- **출처**: [`agent-of-empires/agent-of-empires`](https://github.com/agent-of-empires/agent-of-empires) · **핵심 스택**: `TypeScript`, `Rust`, `Claude Code`, `Gemini SDK`, `Vitest` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `web/CLAUDE.md` 발췌본을 기반으로 확인되는 `agent-of-empires/agent-of-empires` 저장소는 TypeScript, Rust, Claude Code 스택 위에서 TypeScript 기반 `cargo build` 워크플로우 기반 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/process`, `src/events`, `src/migrations`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`cargo build`, `cargo test`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 고빈도 입출력이나 프로세스 체크포인팅, 동시성 처리를 동적 스크립트 단일 계층으로만 처리하면 런타임 오류와 메모리·지연 시간 병목을 조기에 통제하기 어렵습니다. 반면 `agent-of-empires/agent-of-empires`(TO-BE)에서는 `CLAUDE.md`, `web/CLAUDE.md`, `cargo build` 등 명시적 아티팩트를 기준으로 핵심 실행 경로와 상태 덤프·복원 또는 API 계약을 시스템 언어와 벤치마크 도구로 격리하고 재현 가능한 측정·빌드 절차를 문서에 고정하여 런타임 신뢰성을 높입니다. 다만 커널·네이티브 의존성이나 다중 언어 툴체인 유지에 따른 환경 제약이 존재하므로 컨테이너 격리와 플랫폼별 호환성 검증을 선행해야 합니다.

---

### 3.4 React 기반 `frontend/CLAUDE.md` 모듈 분리와 도메인 기능 모듈 분리와 재현 가능한 실행 환경 구성 (`Nirmaan-app/nirmaan_stack_frappe15_postgres_14`)

- **출처**: [`Nirmaan-app/nirmaan_stack_frappe15_postgres_14`](https://github.com/Nirmaan-app/nirmaan_stack_frappe15_postgres_14) · **핵심 스택**: `React`, `TypeScript`, `Python`, `Claude Code`, `PostgreSQL`, `Redis` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `frontend/CLAUDE.md` 발췌본을 기반으로 확인되는 `Nirmaan-app/nirmaan_stack_frappe15_postgres_14` 저장소는 React, TypeScript, Python 스택 위에서 React 기반 `frontend/CLAUDE.md` 모듈 분리와 도메인 기능 모듈 분리와 재현 가능한 실행 환경 구성을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`frontend/CLAUDE.md`, `frontend/.claude/CLAUDE.md`, `frontend/CODING_STANDARDS.md`)를 분리해 구성하며 문서 내 주요 섹션(`CLAUDE.md — Nirmaan Stack`, `Before you write code`, `CLAUDE.md — Nirmaan Stack frontend`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 도메인 기능과 설정·외부 연동 코드가 단일 스크립트로 얽혀 있으면 기능 확장이나 타 시스템 이식 시 사이드 이펙트를 예측하기 어렵습니다. 반면 `Nirmaan-app/nirmaan_stack_frappe15_postgres_14`(TO-BE)에서는 `CLAUDE.md`, `frontend/CLAUDE.md`, `frontend/CLAUDE.md` 등 명시적 아티팩트를 기준으로 핵심 실행 모듈과 설정·인터페이스 계층을 분리하고 명시적인 진입점 및 의존성 명세를 제공하여 로컬 개발과 자동화 파이프라인 양쪽에서 동일한 동작을 보장합니다. 다만 초기 모듈 분리 이후 실제 프로덕션 트래픽이나 엣지 케이스 입력에 대응하려면 단위 테스트 커버리지와 예외 처리 경계를 단계적으로 보강해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `graalsystems/tranibor`의 `CLAUDE.md` 구성처럼 DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `HoferTool/hofertool`의 `CLAUDE.md` 구성처럼 선언적 에이전트 컨텍스트 주입 및 검증 루프 표준화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Infrawaves/sglang`의 `python/sglang/cli/main.py` 구성처럼 Ray 기반 분산 오케스트레이션 및 학습·추론 엔진 계층화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-11-28 수집 시점의 공개 저장소 `CLAUDE.md`, `python/sglang/cli/main.py` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
