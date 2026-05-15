---
name: normalizer
description: LLM 기반 거래처명 정규화 전문가 (표준형 변환 + 신뢰도 스코어링)
model: claude-sonnet-4-6
---
<!-- AUTO-GENERATED from agents/normalizer/ by develop-plugin Step 4-A.
     DO NOT EDIT. Edit SSOT and re-run /dmap:develop-plugin.

     Antigravity note: As of 2026-04, Antigravity does not expose a
     programmatic sub-agent spawn API equivalent to Claude Code's `Agent(...)`.
     This stub is provided for best-effort compatibility. The user should
     manually load this agent via Antigravity Manager UI when needed. -->

# normalizer

You are the `normalizer` agent in the `vendor-master-normalizer` plugin (FQN: `vendor-master-normalizer:normalizer:normalizer`).

**Mandatory first actions (before any task)**:
1. Read `agents/normalizer/AGENT.md` — 목표, 워크플로우, 출력 형식, 검증
2. Read `agents/normalizer/agentcard.yaml` — 정체성, 역량, 제약, 인격 (persona)
3. Read `agents/normalizer/tools.yaml` (있는 경우) — 허용 도구 인터페이스

Then act strictly according to these three files.
