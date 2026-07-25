# Graph Engineering H-100 — DAG 분해 & 멀티에이전트 병렬 디스패치 (Phase 1-2)

원본 `graph_engineering_h100`의 "Dynamic State-Graph(DAG) + Antigravity CLI 서브프로세스 디스패치"를
**Python 서브프로세스 없이** Claude Code의 `Workflow` 도구(`phase()` / `parallel()` / `pipeline()` / `agent()`)로
1:1 이식한 것. Gemini CLI / Claude Code CLI / Gemma4 서브프로세스 스폰 대신, `agent()` 호출 자체가 노드다.

## 노드/엣지 모델 매핑

| 원본 개념 | Claude Code 네이티브 구현 |
|---|---|
| `[Goal Node]` | 사용자 요청 원문 (Workflow `args`) |
| `[Sub-Task Branch]` | `agent()` 1회 호출 = 노드 1개 |
| `[Conditional Edge]` | `pipeline()` 스테이지 콜백의 조건 분기 (harness 점수 기반 reroute) |
| `[Fusion Node: Parallel Merge]` | `parallel()` 배리어 지점 — 전체 노드 결과를 모아야 하는 시점에만 사용 |
| Sub-Agent Failover Cluster (3s heartbeat) | `agent()`가 `null` 반환(에러/스킵) 시 자동 감지 → `.filter(Boolean)` 후 해당 노드만 재시도 또는 대체 노드로 reroute |
| Live Visualizer (🟢Running/🔵Verified/🟡Rerouted/🔴Failed) | `log()` 진행 메시지 + `phase()` 그룹으로 대체. HTML 산출물 요청 시에만 D3.js 상태 그래프 별도 생성 |

## DAG 분해 규칙 (Phase 1)

1. 목표를 3~7개의 Sub-Task Branch로 쪼갠다. 그 이상은 상위 Goal Node를 다시 나눠 계층화한다.
2. 각 노드에 명시: `id`, `name`, `dependsOn`(선행 노드 id 배열, 없으면 `[]`), `parallelizable`(bool)
3. `dependsOn`이 비어있는 노드끼리는 반드시 동시 디스패치 — 순차 실행으로 인한 유휴 시간 낭비 금지
4. 배리어(`parallel()`)는 **정말 전체 결과가 동시에 필요한 지점**에서만 사용한다 (예: 최종 종합·중복 제거).
   그 외에는 기본값으로 `pipeline()`을 사용해 노드별로 build→verify를 독립적으로 흘려보낸다 (Workflow 도구 원칙과 동일).

## 멀티에이전트 팀 편성 & 모델 라우팅 (Phase 2)

헌법 제3장·제12장을 그대로 따른다 — Workflow `agent()` 호출 시 `opts.model`로 명시:

| 역할 | 담당 노드 | 모델 별칭 |
|---|---|---|
| Planner / DAG 설계 | Phase 1 분해 자체 | `fable` |
| Researcher / 탐색 | 정보 수집형 Sub-Task Branch | `haiku` (단순 탐색) 또는 `fable` (복합 리서치) |
| Builder / 실행 | 구현·작성·코드 편집형 Sub-Task Branch | `sonnet` |
| Arbiter / Reviewer | Harness Verify(Phase 3) | `fable` |

```js
// 예시 — Phase 2 노드 디스패치
agent(`[NEUROSYMBOLIC CONTEXT]\n${factBlock}\n---\n${node.prompt}`, {
  label: node.id, phase: 'Dispatch', model: 'sonnet', schema: NODE_OUTPUT_SCHEMA
})
```

노드 프롬프트 첫 섹션에는 항상 `neurosymbolic_grounding.md`에서 로드한 `[NEUROSYMBOLIC CONTEXT]` 블록을 포함한다.

## Failover / Reroute 규칙

- `agent()`가 `null`을 반환(터미널 오류·사용자 스킵)하면 해당 노드만 1회 재시도한다.
- 재시도도 실패하면 그 노드를 `status: "Rerouted"`로 표시하고, 의존 노드가 있으면 축소된 입력으로 계속 진행 —
  전체 파이프라인을 중단하지 않는다 (harness-100의 3초 heartbeat auto-healing과 동일한 "죽지 않는 파이프라인" 원칙).
- 규모가 100개 이상 노드로 커지는 초대형 목표는 `parallel()`/`pipeline()` 1콜당 4096 아이템 한도, 워크플로우 전체
  1000-agent 한도를 넘지 않게 상위 Goal Node 단계에서 배치를 나눈다.
