---
name: h-100-orchestrator
description: "h-100-orchestrator (sunjongos/h-100-orchestrator) 트라이엔진(Harness Loop · Graph DAG · Neuro-Symbolic Model)을 Claude Code 네이티브 멀티에이전트 팀(Workflow 도구의 parallel/pipeline/agent)으로 구동하는 오케스트레이터. Python/Gemini 오케스트레이터 없음 — 순수 Claude Code 구현. 'h-100-orchestrator', 'H100', 'H-100', '트라이엔진', '하네스 오케스트레이터', '그래프 엔지니어링', '뉴로심볼릭', '멀티에이전트 팀으로 병렬 실행'으로 복잡한 작업 요청 시 활성화."
---

# ⚡ H-100 Orchestrator — Claude Code 네이티브 트라이엔진

`sunjongos/h-100-orchestrator` 원본의 **트라이엔진**(Harness Engineering · Graph Engineering · Neuro-Symbolic Model)을
Claude Code의 핵심 기능인 **멀티에이전트 팀 병렬 실행**으로 그대로 구동한다.

Python 오케스트레이터 없음. Gemini/Antigravity CLI 서브프로세스 없음. `Workflow` 도구의
`phase()` / `parallel()` / `pipeline()` / `agent()`가 곧 DAG 엔진이고, 각 `agent()` 호출이 곧 팀원이다.

```
Tri-Engine 매핑
┌─────────────────────────┬──────────────────────────────────────────┐
│ Neuro-Symbolic Model     │ Phase 0 — 메모리 3-Layer 팩트 접지        │
│ Graph Engineering (DAG)  │ Phase 1-2 — DAG 분해 + parallel/pipeline  │
│ Harness Engineering      │ Phase 3 — L(x)≥0.95 adversarial 검증 loop │
│ (harness-100 core loop)  │ Phase 0→4 전체가 곧 loop 1회전            │
└─────────────────────────┴──────────────────────────────────────────┘
```

## 실행 프로토콜 (5-Phase)

### Phase 0 — NEURO-SYMBOLIC LOAD (필수, 최우선)

DAG 분해를 시작하기 **전에** Neo4j / Port 5050 / Obsidian 3개 레이어에서 작업 주제 팩트를 로드한다.
상세 조회 순서·fallback·주입 포맷은 **`references/neurosymbolic_grounding.md`를 반드시 읽고 그대로 따른다.**

이 단계 없이 Phase 1로 진행 금지 — 팩트 접지 없는 추론은 Phase 3에서 자동 0점 처리된다.

### Phase 1 — GRAPH DECOMPOSE (DAG 설계)

목표를 Goal Node → Sub-Task Branch(3~7개) → Conditional Edge로 분해한다.
분해 규칙·의존성 그래프 표기법은 **`references/graph_dag_dispatch.md`**를 따른다.

이 단계는 헌법 모델 라우팅상 **`fable`**(설계/전략) 담당.

### Phase 2 — MULTI-AGENT DISPATCH (병렬 팀 실행)

`Workflow` 도구를 호출하여 `workflows/tri_engine.js`를 실행한다. 이 스크립트가 Phase 1의 DAG를
`pipeline()`으로 흘려보내며 노드별 병렬 디스패치 + 즉시 검증을 수행한다:

```
Workflow({ scriptPath: "<이 스킬 디렉터리>/workflows/tri_engine.js", args: { goal, factBlock, dagNodes } })
```

- Workflow가 없거나 매우 가벼운 목표(노드 1~2개)라면 `tri_engine.js` 없이 **Agent 도구를 여러 개 한 메시지에 병렬 호출**하는
  경량 모드로 대체 가능하다 (Workflow 도구는 사용자가 명시적으로 멀티에이전트 오케스트레이션에 동의했을 때만 호출 —
  이 스킬 자체가 호출됐다는 것이 그 동의에 해당한다).
- 모델 라우팅·failover/reroute 규칙은 **`references/graph_dag_dispatch.md`**를 따른다.

### Phase 3 — HARNESS VERIFY (검증 loop)

노드별 산출물을 3개 관점(correctness / scope-fidelity / fact-grounding)으로 adversarial 채점,
`Score ≥ 0.95` 미달 시 마이크로 핀포인트 재작업 → 재검증. 최대 3회, 초과 시 재설계 또는 블로커 보고.

전체 루브릭·재시도 규율·롤백 원칙은 **`references/harness_verify.md`**를 반드시 읽고 그대로 따른다.
이 Phase는 헌법 원칙 ①②③④(사전사고·단순성·최소범위·목표중심)를 하위 실행 규율로 강제한다.

### Phase 4 — SELF-EVOLUTION PERSIST (필수)

전체 파이프라인 통과 후, 검증된 결과와 실행 패턴을 Port 5050 + Obsidian에 저장한다.
저장 커맨드는 `references/neurosymbolic_grounding.md`의 "Self-Evolution Persist" 절을 따른다.

완료 후 알림:
```bash
powershell -Command "[System.Media.SystemSounds]::Asterisk.Play()"
```

## 완료 보고 형식

```
[H-100 Orchestrator 완료]
목표: {원 요청}
DAG: {노드 수}개 노드 ({병렬 실행 N} / {순차 M})
Harness: 통과 {P}개 / Rerouted {R}개 (평균 점수 {avg})
산출물 경로: {...}
메모리 저장: {ingest 성공 여부}
```

일부 노드가 Rerouted 상태로 남으면 "전부 완료"로 보고하지 않고 반드시 미통과분을 명시한다.

## 기존 스킬과의 관계

- `~/.claude/skills/h100/`: **100개 사전정의 도메인 하네스**(YouTube 제작·풀스택 앱 등)에서 하나를 골라 실행하는 별개 스킬.
  이 스킬(`h-100-orchestrator`)은 도메인 무관하게 **임의의 복잡한 목표**를 트라이엔진 구조로 분해·병렬·검증하는 범용 오케스트레이터다.
- `.agents/skills/luca_multiagent-teams_harness`: Antigravity(Gemini) 측 UltraPlan→병렬→Harness 코어. 이 스킬은 그 축을
  Claude Code 네이티브(Workflow/Agent 도구)로 재구현한 버전이다.
