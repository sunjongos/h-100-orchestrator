# Harness Engineering H-100 — 검증 루프 & 롤백 규율 (Phase 3)

원본 `harness_engineering_h100`의 손실함수 검증을 Claude Code의 **adversarial verify 패턴**으로 구현한다.
동시에 대표님 헌법 제2장(Harness Engineering 4대 원칙)을 이 스킬의 하위 실행 규율로 강제한다.

## 채점 루브릭

```
Score = (1 - L(x)) × S_fact  ≥ 0.95
```

Claude Code에는 실제 수학적 손실함수가 없으므로, 이를 **3~5명의 독립 리뷰어 합의 점수**로 근사한다:

- `L(x)` (오류/누락/과잉수정 손실) → 각 리뷰어가 0~1 스코어로 채점 (0=완벽, 1=완전 실패)
- `S_fact` (팩트 밀도) → Phase 0 `[NEUROSYMBOLIC CONTEXT]` 범위를 벗어난 진술이 있으면 감점 (1.0 = 전부 접지됨)
- 리뷰어 점수의 **평균**이 0.95 미만이면 미승인

## 검증 스테이지 (Phase 3)

각 Dispatch 노드 산출물이 나오는 즉시 (배리어 없이 `pipeline()`으로) 검증한다:

```js
parallel(['correctness', 'scope-fidelity', 'fact-grounding'].map(lens => () =>
  agent(`다음 산출물을 "${lens}" 관점에서 반박 시도하며 채점하라. 근거 없이 통과시키지 마라.\n---\n${node.output}`,
    { phase: 'Verify', model: 'fable', schema: HARNESS_SCORE_SCHEMA }))
).then(scores => ({ node, avg: mean(scores.filter(Boolean).map(s => s.score)) }))
```

세 관점(correctness / scope-fidelity / fact-grounding)은 헌법 4대 원칙과 대응된다:
- **scope-fidelity** = 원칙③ 최소범위 수정 — 요청 밖 파일·범위를 건드렸는지 검사
- **fact-grounding** = 원칙① 사전사고 + 뉴로심볼릭 접지 — Phase 0 컨텍스트 밖 주장 여부
- **correctness** = 원칙④ 목표중심실행 — 원래 목표를 실제로 달성했는지

## 미달 시 처리 — 마이크로 핀포인트 재작업

`avg < 0.95`인 노드는:
1. **전면 재작성 금지** — 리뷰어가 지적한 정확한 결함 위치만 재작업 지시 (헌법 원칙③)
2. 재작업 프롬프트에 리뷰어 피드백 원문을 그대로 첨부 → 같은 결함 재발 방지
3. 재검증까지 1 사이클 = loop. 최대 **3회** 재시도 (헌법 "3회 이상 같은 방법 반복 시도 금지"와 정합 —
   같은 접근 3회 실패 시 재작업이 아니라 **재설계**로 승격: Phase 1로 되돌려 해당 Sub-Task Branch를 다시 분해)
4. 재설계도 실패하면 `Rerouted`로 표시하고 사용자에게 3회 실패 보고 포맷으로 블로커 보고 (헌법 제7장)

```
[블로커 보고] 오류: {내용} | 시도: {1차·2차·3차 방법} | 막힌 이유: {원인} | 요청: {방향 제시}
```

## 롤백 규율

- Workflow는 파일을 직접 수정하지 않는다 — `agent()`가 반환한 결과를 이 스킬을 호출한 상위 대화에서 **사람이 보기 전**에
  실제 파일 변경으로 적용하지 않는다. Harness Verify를 통과한 결과만 최종 종합 단계에서 실제 Edit/Write로 반영한다.
- 실제 파일을 이미 건드리는 노드(코드 수정형 Sub-Task Branch)는 Edit 전 `git status`/`git diff`로 현재 상태를 스냅샷 삼아
  기록해두고, Verify 실패 시 해당 파일만 되돌릴 수 있게 한다 — 전체 워크스페이스 리셋 금지.

## 최종 승인 기준

전체 파이프라인은 **모든 노드가 0.95 이상을 통과**했을 때만 "성공"으로 Phase 4(Persist)로 넘어간다.
일부 노드가 Rerouted 상태로 남으면, 통과분과 미통과분을 구분해 사용자에게 명시적으로 보고한다 —
미통과분을 조용히 누락시켜 "전부 완료"로 보고하지 않는다.
