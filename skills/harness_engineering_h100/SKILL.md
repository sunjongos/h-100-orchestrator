---
name: harness_engineering_h100
description: Harness Engineering H-100 (World-Class Standard) - 무결성 롤백 스냅샷 보장, Mathematical Loss-Function L(x) 및 팩트 밀도 점수 수리적 검증, 마이크로 핀포인트 최적 교정 및 3~5회 평가기준표 독립 교차 검증 스킬
---

# 🛡️ Harness Engineering H-100 Skill (World-Class Standard)

## Overview
Harness Engineering H-100은 모든 자동화 및 코드 수정 작업 시 안전성, 무결성, 불변의 롤백 보장 및 **수학적 손실 함수 \(L(x)\) 기반 검증**을 제공하는 차세대 안전 하니스 엔진입니다.

---

## 📌 Core Principles & Mathematical Verification

### 1. Mathematical Loss-Function \(L(x)\) & Fact Density Rubric
- 단순 텍스트 검사를 넘어 **손실 함수 \(L(x)\)** 및 **Fact Density Score \(S_{fact}\)** 산출:
  $$\text{Score} = (1 - L(x)) \times S_{fact} \ge 0.95$$
- 검증 점수가 기준점(0.95) 미달 시 승인 불허 및 정밀 재작업 루프 자동 발동.

### 2. 롤백(Roll-back) 기준 작업 최우선 보장
- 모든 코드 및 엔진 수정 시, 가장 최근에 정상 동작했던 `backup_snapshots\` 또는 검증된 스냅샷 뼈대(Working State)를 최우선 원본으로 정밀 참고하여 작업합니다.
- 예기치 못한 실패 시 즉시 이전 롤백 스냅샷 상태로 복구할 수 있는 원복 메커니즘을 상시 유지합니다.

### 3. 마이크로 핀포인트 교정 (Minimal Target Modifications)
- 이미 검증된 기존 소스코드 전체를 과도하게 변경하거나 재작성하는 행위를 절대 금합니다.
- 오류 발생 지점 및 원인 위치만 핀포인트로 최점검하여 최소 범위 내에서만 정밀하게 보완합니다.
