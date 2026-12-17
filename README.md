# Macroeconomic Scenario-Based Automotive Supply Chain & Logistics Optimization

> **대한산업공학회 · KAIST FIELD CAMP 장려상 (본선 진출)**  
> **Operations Research · Scenario Simulation · Supply Chain Risk Modeling**

---

## 1. Problem & Objective

미국 대선 결과(공화당 vs 민주당 집권)에 따른 통상·환경 정책 변동성이 글로벌 자동차 산업의 **원자재 수요 및 수송비용**에 미치는 파급력을 정량화하고, 현대자동차(미국 시장 판매 165만 대 규모, 해외 생산 20%+)의 **순이익을 극대화하는 차종별(내연기관차 vs 전기차) 최적 수송 배분 전략**을 수립했습니다.

---

## 2. Scenario & Optimization Framework

```mermaid
flowchart TD
    A[미국 대선 정책 시나리오] --> B[공화당 집권 시나리오<br/>환경규제 완화 · EV 보조금 축소 · 내연기관 원가 절감]
    A --> C[민주당 집권 시나리오<br/>친환경 정책 유지 · 배터리 핵심 원자재 공급망 확보]
    B --> D[시나리오별 수송비용표 & 원자재 수요 추정]
    C --> D
    D --> E[목적함수 Z 최적화 모델<br/>오차율 5% 기준 순이익 극대화]
    E --> F[ICE vs EV 최적 수송 배분안 도출]
```

---

## 3. Key Outcomes
- **정량적 의사결정 모델링**: 정책 리스크를 수송비용표 및 목적함수($Z$) 수식으로 변환하여 오차율 5% 기준 하의 순이익 시뮬레이션 수행
- **수상**: 대한산업공학회 · KAIST FIELD CAMP **본선 진출 및 장려상 수상**
