---
title: '[Trend] 2026-12-13: Python, Go 기반 정적 타입 계약 기반 런타임 분리와 모듈형 런타임'
pubDatetime: '2026-12-13T00:00:00Z'
description: 2026-12-13 수집된 Prajaktha-Jayakumar/router, Medellin-Social/urbi-map-vision, StewartScottRogers/Surl 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- python
- golang
- claude-md
- docker
draft: false
---

2026-12-13 수집된 오픈소스 저장소들에서는 Python, Go, Claude Code, Docker 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처 | `StewartScottRogers/Surl`, `dfed/SafeDI`, `openclaw/openclaw` | MCP 도구 스키마 분리 및 런타임 세션 격리, DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화, 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 |
| 시스템 런타임·타입 안전 백엔드 및 컨테이너 인프라 | `Prajaktha-Jayakumar/router`, `Medellin-Social/urbi-map-vision` | 정적 타입 계약 기반 런타임 분리 및 빌드·검증 파이프라인, Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 |

---

## 2. MCP 도구 프로토콜 및 멀티 에이전트 런타임 아키텍처

### 2.1 MCP 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계 (`StewartScottRogers/Surl`)

- **출처**: [`StewartScottRogers/Surl`](https://github.com/StewartScottRogers/Surl) · **핵심 스택**: `MCP`, `Claude Code` · **적용 판단**: `Trial`
- **기술 개요**: `Application/Surl.Api/CLAUDE.md`, `Application/Surl.Cli.Help.UnitLibrary/CLAUDE.md` 발췌본을 기반으로 확인되는 `StewartScottRogers/Surl` 저장소는 MCP, Claude Code 스택 위에서 MCP 기반 MCP 도구 서버 인터페이스와 컨텍스트 경계 설계을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Surl.Api`, `What it is`, `Surl.Cli.Help.UnitLibrary`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 에이전트마다 외부 API 호출 래퍼와 도구 스키마를 개별 코드베이스에 중복 구현하면 프로토콜 변경이나 권한 제어 시 유지보수 병목이 발생합니다. 반면 `StewartScottRogers/Surl`(TO-BE)에서는 `Application/Surl.Api/CLAUDE.md`, `Application/Surl.Cli.Help.UnitLibrary/CLAUDE.md` 등 명시적 아티팩트를 기준으로 표준화된 MCP 서버 엔드포인트와 도구 등록 계층을 분리하고 프로젝트 규칙 문서로 입출력 스키마와 실행 명령을 고정하여 다양한 에이전트 클라이언트에서 재사용성을 확보합니다. 다만 도구 서버와 호스트 에이전트 간 프로세스·네트워크 통신 경계가 추가되므로 타임아웃, 세션 상태 정리 및 비신뢰 입력 검증 정책을 함께 구성해야 합니다.

---

### 2.2 Claude Code 기반 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리 (`dfed/SafeDI`)

- **출처**: [`dfed/SafeDI`](https://github.com/dfed/SafeDI) · **핵심 스택**: `Claude Code` · **적용 판단**: `Assess`
- **기술 개요**: `CLAUDE.md`, `Plugins/CLAUDE.md` 발췌본을 기반으로 확인되는 `dfed/SafeDI` 저장소는 Claude Code 스택 위에서 Claude Code 기반 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`SafeDI — Claude Code Guidelines`, `Documentation`, `Build & Test`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 문서 수집, 임베딩, 에이전트 추론 루프를 동기식 웹 서버 프로세스 하나에서 처리하면 대용량 문서 색인이나 장시간 추론 시 API 응답 지연이 급증합니다. 반면 `dfed/SafeDI`(TO-BE)에서는 `CLAUDE.md`, `Plugins/CLAUDE.md` 등 명시적 아티팩트를 기준으로 백엔드 API와 비동기 태스크 큐(Celery/Worker), 프론트엔드 워크스페이스를 도메인 경계로 분리하고 마이그레이션 전용 엔트리포인트를 구분하여 대규모 RAG 워크플로우를 안정적으로 운영합니다. 다만 웹 서버와 워커 프로세스, 메시지 브로커를 함께 운영해야 하므로 로컬 개발 및 컨테이너 배포 시 헬스체크와 워커 동시성 튜닝이 필요합니다.

---

### 2.3 Python 기반 `scripts/install-skills` 모듈 분리와 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`openclaw/openclaw`)

- **출처**: [`openclaw/openclaw`](https://github.com/openclaw/openclaw) · **핵심 스택**: `Python`, `Claude Code`, `OpenAI SDK`, `Anthropic SDK`, `Gemini SDK` · **적용 판단**: `Assess`
- **기술 개요**: `agents/skills/CLAUDE.md` 발췌본을 기반으로 확인되는 `openclaw/openclaw` 저장소는 Python, Claude Code, OpenAI SDK 스택 위에서 Python 기반 `scripts/install-skills` 모듈 분리와 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/install-skills`)를 분리해 구성하며 문서 내 주요 섹션(`Skill ownership and installation`, `Maintainer setup`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `openclaw/openclaw`(TO-BE)에서는 `agents/skills/CLAUDE.md`, `scripts/install-skills` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

## 3. 시스템 런타임·타입 안전 백엔드 및 컨테이너 인프라

### 3.1 Python 기반 `make generate-agent-guides` 워크플로우 기반 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계 (`Prajaktha-Jayakumar/router`)

- **출처**: [`Prajaktha-Jayakumar/router`](https://github.com/Prajaktha-Jayakumar/router) · **핵심 스택**: `Python`, `Go`, `Claude Code`, `Docker`, `OpenAI SDK`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `bench/weave_bench/tap/app.py` 발췌본을 기반으로 확인되는 `Prajaktha-Jayakumar/router` 저장소는 Python, Go, Claude Code 스택 위에서 Python 기반 `make generate-agent-guides` 워크플로우 기반 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`docs/ROUTER_ARCHITECTURE.md`)를 분리해 구성하며 `CLAUDE.md` 등에 명시된 실행·검증 명령(`make generate-agent-guides`, `make arch-ratchet`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 고빈도 입출력이나 프로세스 체크포인팅, 동시성 처리를 동적 스크립트 단일 계층으로만 처리하면 런타임 오류와 메모리·지연 시간 병목을 조기에 통제하기 어렵습니다. 반면 `Prajaktha-Jayakumar/router`(TO-BE)에서는 `CLAUDE.md`, `bench/weave_bench/tap/app.py`, `make generate-agent-guides` 등 명시적 아티팩트를 기준으로 핵심 실행 경로와 상태 덤프·복원 또는 API 계약을 시스템 언어와 벤치마크 도구로 격리하고 재현 가능한 측정·빌드 절차를 문서에 고정하여 런타임 신뢰성을 높입니다. 다만 커널·네이티브 의존성이나 다중 언어 툴체인 유지에 따른 환경 제약이 존재하므로 컨테이너 격리와 플랫폼별 호환성 검증을 선행해야 합니다.

---

### 3.2 FastAPI 기반 `src/routes/realtor` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처 (`Medellin-Social/urbi-map-vision`)

- **출처**: [`Medellin-Social/urbi-map-vision`](https://github.com/Medellin-Social/urbi-map-vision) · **핵심 스택**: `FastAPI`, `Python`, `Claude Code`, `Stripe` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `api/main.py` 발췌본을 기반으로 확인되는 `Medellin-Social/urbi-map-vision` 저장소는 FastAPI, Python, Claude Code 스택 위에서 FastAPI 기반 `src/routes/realtor` 모듈 분리와 관리형 인증·데이터베이스와 결제 웹훅 결합 SaaS 아키텍처을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`src/routes/realtor`, `src/routes/realtor/AGENTS.md`)를 분리해 구성하며 문서 내 주요 섹션(`Dashboard de realtor: el realtor manda`, `Secretos: nunca en archivos trackeados`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 초기 프로덕션 서비스에서 인증, 데이터베이스 스키마, 결제 상태 동기화 및 AI 기능을 각각 별도 보일러플레이트로 구축하면 트랜잭션 정합성 관리와 배포 리드타임이 길어집니다. 반면 `Medellin-Social/urbi-map-vision`(TO-BE)에서는 `CLAUDE.md`, `api/main.py`, `src/routes/realtor` 등 명시적 아티팩트를 기준으로 Supabase 기반 데이터·인증 계층과 Stripe 결제 파이프라인을 모듈 단위로 통합하고 에이전트 지침 파일로 스키마 마이그레이션 및 환경변수 분리 규칙을 강제해 상용화 속도를 높입니다. 다만 외부 관리형 서비스와 결제 웹훅에 의존하는 구조이므로 로컬 테스트 시 웹훅 재시도 멱등성(Idempotency)과 역할 기반 접근 제어(RBAC) 정책을 별도로 검증해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `Prajaktha-Jayakumar/router`의 `CLAUDE.md` 구성처럼 정적 타입 계약 기반 런타임 분리 및 빌드·검증 파이프라인 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `Medellin-Social/urbi-map-vision`의 `CLAUDE.md` 구성처럼 Supabase·Stripe 기반 상태 동기화 및 에이전트 개발 가드레일 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `StewartScottRogers/Surl`의 `Application/Surl.Api/CLAUDE.md` 구성처럼 MCP 도구 스키마 분리 및 런타임 세션 격리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-13 수집 시점의 공개 저장소 `CLAUDE.md`, `Application/Surl.Api/CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
