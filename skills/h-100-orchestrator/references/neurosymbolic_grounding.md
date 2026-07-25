# Neuro-Symbolic Model H-100 — 팩트 접지 프로토콜 (Phase 0)

원본 `neurosymbolic_model_h100` 스킬의 "MANDATORY PRE-EXECUTION PROTOCOL"을 Claude Code 네이티브로 이식한 것.
Python `engine.py` / Gemini 없이, 이미 연결된 3개 레이어(Neo4j / Port 5050 / Obsidian)를 **직접 조회**하여
좌뇌(팩트) 결과를 우뇌(LLM) 추론의 하드 제약으로 고정한다.

## 🛑 강제 규칙

> DAG 분해(Phase 1)나 서브에이전트 디스패치(Phase 2)를 시작하기 **전에** 반드시 이 단계를 완료한다.
> 팩트 조회 없이 일반 지식만으로 추론을 진행하면 Harness 검증(Phase 3)에서 자동 0점 처리한다.

## 조회 순서 (우선순위 fallback)

**1순위 — Neo4j MCP** (세션에 연결돼 있으면):
```
mcp__luca_brain__neurosymbolic_context(task="{작업 핵심 주제}")
```

**2순위 — Port 5050 빠른 조회**:
```bash
python "C:\Users\USER\OneDrive\바탕 화면\luca연구에이전트\shared\claude_memory_bridge.py" raw-query "{작업 핵심 주제}"
```

**3순위 — ASMR 딥 분석** (Phase 1의 목표가 다인과·복합 리서치일 때만):
```bash
python shared/claude_memory_bridge.py query "{분석 질문}"
```

**4순위 — Obsidian 직접 읽기** (Port 5050 오프라인 시):
- `Luca_Memory_Vault/Wiki/*.md` (관련 위키 우선)
- `Luca_Memory_Vault/Raw/*.md` (최신 2~3개)

세션 시작 SessionStart hook에 `Neo4j=running | Port5050=running | Obsidian=path_not_found` 같은 인프라 상태가
표시되면 그 상태를 우선 신뢰하고 오프라인 레이어는 건너뛴다.

## 팩트 주입 포맷

로드된 결과는 **모든 Phase 1/2 에이전트 프롬프트의 첫 번째 섹션**에 아래 형식 그대로 주입한다:

```
[NEUROSYMBOLIC CONTEXT — Luca Brain 3-Layer]
Symbolic (Neo4j): {인과관계·엔티티·토픽}
Episodic (Port 5050): {과거 경험·의사결정 이력}
Declarative (Obsidian): {관련 문서·위키 지식}
---
위 컨텍스트를 반드시 추론 근거로 활용하라. 컨텍스트에 없는 사실은 "확인 필요"로 표시하고 추측하지 마라.
```

레이어가 비어있으면(신규 주제 등) 해당 줄에 `(관련 기록 없음)`을 명시한다 — 빈 줄로 생략하지 않는다.
빈 컨텍스트도 "조회했지만 없었다"는 사실 자체가 검증 가능한 정보이기 때문이다.

## Self-Evolution Persist (Phase 4에서 사용)

작업 완료 후 성공 패턴을 동일 브릿지로 저장한다:

```bash
python shared/claude_memory_bridge.py ingest "[H100:{작업명}] {요약}. 핵심 결과: {1~3줄} #ClaudeCode #H100"
```

또는 MCP 활성 시:
```
mcp__luca_brain__save_memory(text="...", tags="#ClaudeCode #H100")
```

## 장애 시 처리

Port 5050 / Neo4j 둘 다 오프라인이고 Obsidian 경로도 `path_not_found`인 경우:
1. Phase 0을 "조회 시도했으나 3개 레이어 모두 불가"로 명시하고 계속 진행 (전면 중단 금지 — 목표중심실행 원칙)
2. 완료 보고 시 사용자에게 메모리 인프라 장애를 명시적으로 보고
