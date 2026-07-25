---
name: graph_engineering_h100
description: Graph Engineering H-100 (World-Class Standard) - 동적 DAG(State-Graph) 오케스트레이션, Live Visualizer Engine, Sub-Agent Failover Cluster (3s Heartbeat Auto-Healing), 노드/엣지 기반 멀티에이전트 비동기 병렬 가동 스킬
---

# 🕸️ Graph Engineering H-100 Skill (World-Class Standard)

## Overview
Graph Engineering H-100은 단순 선형 루프를 넘어 복잡한 작업을 **동적 그래프(State-Graph / DAG)** 노드와 엣지로 모델링하고, **Antigravity CLI**를 오케스트레이터로 사용하여 서브 에이전트(Gemini CLI, Claude Code CLI, Gemma4 등)를 노드별로 비동기 병렬 가동하는 엔터프라이즈급 2세대 에이전트 오케스트레이션 엔진입니다.

---

## 🌐 World-Class Advanced Features

### 1. Dynamic Live Visualizer Engine (`memory_graph_local.html` 실시간 연동)
- **Real-time Status Rendering**: 멀티에이전트 노드의 실시간 상태변화를 UI에 즉시 동기화.
  - 🟢 `Running`: 서브에이전트 노드 실행 중 (애니메이션 펄스)
  - 🔵 `Verified`: Harness 검증 완료
  - 🟡 `Rerouted`: 노드 대체 리라우팅 실행 중
  - 🔴 `Failed`: 에러 감지 및 복구 진행

### 2. Sub-Agent Failover Cluster & 3-Second Heartbeat Auto-Healing
- **Process Failure Immune System**: 백그라운드 서브 프로세스(`Gemini CLI`, `Claude Code CLI`, `gemma4`)를 가동 시 3초 주기 Heartbeat 감지.
- 서브에이전트 멈춤/타임아웃 감지 시 **즉시 프로세스 termination → 대체 서브 모델 노드로 자율 리라우팅(Failover Routing)**.
