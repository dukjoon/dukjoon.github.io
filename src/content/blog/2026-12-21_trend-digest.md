---
title: '[Trend] 2026-12-21: Python, Claude Code 기반 계획·실행·검증 에이전트 역할 분리와 모듈형 런타임'
pubDatetime: '2026-12-21T00:00:00Z'
description: 2026-12-21 수집된 marcusquinn/aidevops, groeneai/ClickHouse, drmanojkurmana/StewardMD 등 오픈소스 저장소의 아키텍처 경계, 에이전트 규칙 및 실무 적용 패턴을 분석합니다.
category: trend
tags:
- trend
- python
- claude-md
- supabase
- stripe
draft: false
---

2026-12-21 수집된 오픈소스 저장소들에서는 Python, Claude Code, Supabase, Stripe 스택을 중심으로 에이전트 협업 규칙(`CLAUDE.md`, `.cursorrules`)을 코드베이스에 내재화하고, 비동기 API·도구 프로토콜·도메인 실행 모듈의 경계를 명확히 분리하는 엔지니어링 패턴이 확인됩니다. 각 저장소의 실제 설정과 엔트리포인트 발췌본을 바탕으로 실무 도입 시의 구조적 이점과 트레이드오프를 정리합니다.

## 1. 오늘의 핵심 패턴 요약

| 테마 | 대표 프로젝트 / 시그널 | 실무 적용 포인트 |
|---|---|---|
| 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜 | `marcusquinn/aidevops`, `groeneai/ClickHouse`, `NicolasAllevato/Deli--Gastro-` | 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리, DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화, 멀티 LLM 어댑터 추상화 및 CLAUDE.md 작업 규율 고정 |
| 크로스 플랫폼·모바일 에이전트 클라이언트 및 내장 런타임 | `drmanojkurmana/StewardMD`, `saadshahd/roundup`, `doxynix/doxynix` | 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화, 정적 타입 계약 기반 런타임 분리 및 빌드·검증 파이프라인, 모노레포 패키지 경계 및 공유 상수·타입체크 파이프라인 |

---

## 2. 계층형 서브에이전트 오케스트레이션 및 상태 인계 프로토콜

### 2.1 Python 기반 `_assert_binding` 중심의 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계 (`marcusquinn/aidevops`)

- **출처**: [`marcusquinn/aidevops`](https://github.com/marcusquinn/aidevops) · **핵심 스택**: `Python`, `Claude Code`, `Supabase`, `Stripe`, `SQLite`, `CrewAI` · **적용 판단**: `Trial`
- **기술 개요**: `agents/scripts/_knowledge_social_whatsapp.py`, `agents/scripts/knowledge_social_whatsapp.py` 발췌본을 기반으로 확인되는 `marcusquinn/aidevops` 저장소는 Python, Claude Code, Supabase 스택 위에서 Python 기반 `_assert_binding` 중심의 역할 기반 서브에이전트 분리와 핸드오프 게이트 설계을(를) 구현한 프로젝트입니다. 핵심 심볼(`_assert_binding`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`SPDX-License-Identifier: MIT`, `SPDX-FileCopyrightText: 2025-2026 Marcus Quinn`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 에이전트 세션에서 전략 수립, 코드 작성, 디버깅을 한꺼번에 수행하면 컨텍스트 윈도우가 빠르게 오염되고 실패 시 무작위 재시도 루프에 빠지기 쉽습니다. 반면 `marcusquinn/aidevops`(TO-BE)에서는 `agents/scripts/_knowledge_social_whatsapp.py`, `agents/scripts/knowledge_social_whatsapp.py`, `_assert_binding` 등 명시적 아티팩트를 기준으로 계획(Plan)·실행(Exec)·원인 분석(RCA) 역할을 서브에이전트로 분리하고 명시적인 핸드오프 체크리스트와 컨텍스트 압축 임계치를 두어 장기 태스크의 정확도를 유지합니다. 다만 단계별 핸드오프 검증이 추가되면서 단순 수정 작업의 초기 레이턴시가 늘어날 수 있으므로 작업 복잡도에 따라 오케스트레이션 깊이를 분기해야 합니다.

---

### 2.2 Claude Code 기반 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리 (`groeneai/ClickHouse`)

- **출처**: [`groeneai/ClickHouse`](https://github.com/groeneai/ClickHouse) · **핵심 스택**: `Claude Code`, `Supabase`, `Stripe`, `Pydantic`, `LangGraph`, `CrewAI` · **적용 판단**: `Trial`
- **기술 개요**: `.claude/CLAUDE.md`, `ci/CLAUDE.md` 발췌본을 기반으로 확인되는 `groeneai/ClickHouse` 저장소는 Claude Code, Supabase, Stripe 스택 위에서 Claude Code 기반 도메인 주도(DDD) 에이전트 워크플로우와 비동기 큐 분리을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Working with CI (praktika) from an agent`, `Reading a run's results`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 문서 수집, 임베딩, 에이전트 추론 루프를 동기식 웹 서버 프로세스 하나에서 처리하면 대용량 문서 색인이나 장시간 추론 시 API 응답 지연이 급증합니다. 반면 `groeneai/ClickHouse`(TO-BE)에서는 `.claude/CLAUDE.md`, `ci/CLAUDE.md` 등 명시적 아티팩트를 기준으로 백엔드 API와 비동기 태스크 큐(Celery/Worker), 프론트엔드 워크스페이스를 도메인 경계로 분리하고 마이그레이션 전용 엔트리포인트를 구분하여 대규모 RAG 워크플로우를 안정적으로 운영합니다. 다만 웹 서버와 워커 프로세스, 메시지 브로커를 함께 운영해야 하므로 로컬 개발 및 컨테이너 배포 시 헬스체크와 워커 동시성 튜닝이 필요합니다.

---

### 2.3 Claude Code 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합 (`NicolasAllevato/Deli--Gastro-`)

- **출처**: [`NicolasAllevato/Deli--Gastro-`](https://github.com/NicolasAllevato/Deli--Gastro-) · **핵심 스택**: `Claude Code`, `Supabase`, `OpenAI SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `Skills/the-architect/CLAUDE.md` 발췌본을 기반으로 확인되는 `NicolasAllevato/Deli--Gastro-` 저장소는 Claude Code, Supabase, OpenAI SDK 스택 위에서 Claude Code 기반 다중 LLM 프로바이더 라우팅과 에이전트 작업 규약 통합을(를) 구현한 프로젝트입니다. 문서 내 주요 섹션(`Comentarios en el código`, `Al escribir`, `Al leer`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 단일 LLM 벤더 SDK에 비즈니스 로직이 강하게 결합되고 코딩 에이전트에게 구두 프롬프트로만 아키텍처 규칙을 전달하면 모델 전환이나 장기 세션에서 코드 일관성이 쉽게 무너집니다. 반면 `NicolasAllevato/Deli--Gastro-`(TO-BE)에서는 `CLAUDE.md`, `Skills/the-architect/CLAUDE.md` 등 명시적 아티팩트를 기준으로 OpenAI·Anthropic·Gemini 등을 추상화한 프로바이더 계층을 두고 저장소 루트 규칙 파일에 빌드·테스트 명령과 모듈 경계를 명시하여 에이전트 협업의 재현성을 높입니다. 다만 다중 모델 지원에 따른 프롬프트·토큰 특성 차이와 규칙 문서 드리프트를 방지하기 위해 CI 파이프라인에서 계약 테스트와 문서 최신성 검증을 병행해야 합니다.

---

## 3. 크로스 플랫폼·모바일 에이전트 클라이언트 및 내장 런타임

### 3.1 Python 기반 `ECG` 중심의 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화 (`drmanojkurmana/StewardMD`)

- **출처**: [`drmanojkurmana/StewardMD`](https://github.com/drmanojkurmana/StewardMD) · **핵심 스택**: `Python`, `Claude Code`, `Stripe`, `OpenAI SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `backend/kardiox-image/main.py` 발췌본을 기반으로 확인되는 `drmanojkurmana/StewardMD` 저장소는 Python, Claude Code, Stripe 스택 위에서 Python 기반 `ECG` 중심의 모바일·데스크톱 네이티브 UI와 다중 AI 프로바이더 추상화을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`scripts/build-www.sh`)를 분리해 구성하며 핵심 심볼(`ECG`, `screen`, `argmax`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`StewardMD — Claude Code guide`, `It is a MOBILE APP. Never call it a web app`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 모바일이나 데스크톱 클라이언트에서 UI 화면 코드 안에 각 AI 벤더 호출과 문서 파싱, 다국어 번역 리소스를 직접 결합하면 앱 빌드 시간과 유지보수 복잡도가 크게 증가합니다. 반면 `drmanojkurmana/StewardMD`(TO-BE)에서는 `CLAUDE.md`, `backend/kardiox-image/main.py`, `ECG` 등 명시적 아티팩트를 기준으로 UI·AI SDK 추상화·문서 파서·검색 모듈을 다중 모듈 아키텍처로 격리하고 터미널 기반 번역·검증 도구나 시뮬레이터 테스트 규칙을 병행하여 클라이언트 품질을 관리합니다. 다만 네이티브 모듈과 내장 웹/TUI 도구 간 빌드 파이프라인이 나뉘므로 릴리스 아티팩트 패키징과 CI 러너의 리소스 제약을 고려한 테스트 설계가 요구됩니다.

---

### 3.2 Python 기반 `base_branch` 중심의 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계 (`saadshahd/roundup`)

- **출처**: [`saadshahd/roundup`](https://github.com/saadshahd/roundup) · **핵심 스택**: `Python`, `Rust`, `Claude Code`, `Anthropic SDK` · **적용 판단**: `Trial`
- **기술 개요**: `CLAUDE.md`, `loop/merge_main.py` 발췌본을 기반으로 확인되는 `saadshahd/roundup` 저장소는 Python, Rust, Claude Code 스택 위에서 Python 기반 `base_branch` 중심의 컴파일 타임 타입 안전성과 고성능 시스템 런타임 설계을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`packages/contracts/generated`)를 분리해 구성하며 핵심 심볼(`base_branch`)을 중심으로 실행 흐름을 정의하고 문서 내 주요 섹션(`The session the user talks to`, `L82: the paths a fix run's script regenerates instead of a m`, `(crates/contracts writes packages/contracts/generated/)`)을 통해 아키텍처와 개발 규약을 안내합니다.

**실무 적용 해설**: 기존(AS-IS)에는 고빈도 입출력이나 프로세스 체크포인팅, 동시성 처리를 동적 스크립트 단일 계층으로만 처리하면 런타임 오류와 메모리·지연 시간 병목을 조기에 통제하기 어렵습니다. 반면 `saadshahd/roundup`(TO-BE)에서는 `CLAUDE.md`, `loop/merge_main.py`, `base_branch` 등 명시적 아티팩트를 기준으로 핵심 실행 경로와 상태 덤프·복원 또는 API 계약을 시스템 언어와 벤치마크 도구로 격리하고 재현 가능한 측정·빌드 절차를 문서에 고정하여 런타임 신뢰성을 높입니다. 다만 커널·네이티브 의존성이나 다중 언어 툴체인 유지에 따른 환경 제약이 존재하므로 컨테이너 격리와 플랫폼별 호환성 검증을 선행해야 합니다.

---

### 3.3 TypeScript 기반 `bun run validate` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리 (`doxynix/doxynix`)

- **출처**: [`doxynix/doxynix`](https://github.com/doxynix/doxynix) · **핵심 스택**: `TypeScript`, `Claude Code`, `Stripe`, `PostgreSQL`, `OpenAI SDK`, `Gemini SDK` · **적용 판단**: `Trial`
- **기술 개요**: `agents/skills/drizzle-best-practices/CLAUDE.md`, `CLAUDE.md` 발췌본을 기반으로 확인되는 `doxynix/doxynix` 저장소는 TypeScript, Claude Code, Stripe 스택 위에서 TypeScript 기반 `bun run validate` 워크플로우 기반 모노레포 기반 에이전트 확장 UI와 백그라운드 워커 분리을(를) 구현한 프로젝트입니다. 주요 모듈 경로(`apps/web`, `apps/siem-server`, `packages/cli`)를 분리해 구성하며 `agents/skills/drizzle-best-practices/CLAUDE.md` 등에 명시된 실행·검증 명령(`bun run validate`, `bun run format`)으로 개발 루프를 표준화합니다.

**실무 적용 해설**: 기존(AS-IS)에는 브라우저 사이드패널, 백그라운드 워커, 콘텐츠 스크립트와 MCP 서버를 개별 저장소나 매직 넘버 위주로 작성하면 포트·타임아웃 불일치와 타입 오류가 빈번하게 발생합니다. 반면 `doxynix/doxynix`(TO-BE)에서는 `agents/skills/drizzle-best-practices/CLAUDE.md`, `CLAUDE.md`, `bun run validate` 등 명시적 아티팩트를 기준으로 단일 모노레포 워크스페이스 안에서 엔트리포인트별 역할을 나누고 포트·타임아웃 상수를 공유 패키지로 중앙화하며 푸시 전 통합 린트·타입체크 게이트를 강제합니다. 다만 공유 패키지 수정이 전체 앱 빌드에 영향을 줄 수 있으므로 워크스페이스 패키지 간 의존성 방향을 단방향으로 유지해야 합니다.

---

## 4. 엔지니어링 체크리스트 및 관찰 한계

- **실무 검토 포인트**:
  - `marcusquinn/aidevops`의 `agents/scripts/_knowledge_social_whatsapp.py` 구성처럼 계획·실행·검증 에이전트 역할 분리 및 컨텍스트 예산 관리 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `groeneai/ClickHouse`의 `.claude/CLAUDE.md` 구성처럼 DDD 기반 API·워커 분리 및 RAG 파이프라인 모듈화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
  - `drmanojkurmana/StewardMD`의 `CLAUDE.md` 구성처럼 네이티브 UI·AI SDK 모듈 분리 및 로컬 리소스 자동화 원칙을 사내 유사 서비스 모듈에 적용할 수 있는지 점검합니다.
- **관찰 범위 및 한계**:
  - 본 정리는 2026-12-21 수집 시점의 공개 저장소 `agents/scripts/_knowledge_social_whatsapp.py`, `.claude/CLAUDE.md`, `CLAUDE.md` 등 루트 설정 및 진입점 발췌본에 근거하며, 실제 프로덕션 트래픽 환경에서의 처리량·지연 시간 및 전체 테스트 스위트 통과 여부는 별도 검증이 필요합니다.
