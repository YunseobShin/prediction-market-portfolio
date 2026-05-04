# Portfolio Templates (3-Tier)

3개 위험 단계 포트폴리오 공식과 worked example. 종목(축구·NBA) 무관하게 적용.

## 표기

- N: outcome 수 ("Other" 0% 제외)
- p_i^Y, p_i^N: i번째 outcome의 Yes/No 가격 (Yes+No≈1)
- v_i: 거래량 (depth indicator)
- B: 예산
- P̂_i: 최종 추정 확률 (앙상블 결과)
- shares_i: i 마켓에서 살 share 수

---

## Tier 0: Quick Pick (테이블 바로 추천)

**용도:** 사용자가 스크린샷에서 본 outcome 표 그대로, 한 행 한 행에 즉시 매수 신호를 부여하는 단일-outcome 추천. 3-tier dutching/헷지를 짜기 전 가장 단순한 "row-by-row" view.

**입력:** 각 outcome의 시장 Yes 가격 `p_i^Y`, Yes 가격에서 파생된 No 가격 `p_i^N = 1 − p_i^Y`, 앙상블 최종 확률 `P̂_i`.

### 판정 규칙 (edge_i = P̂_i − p_i^Y, 단위 pp)

| edge_i | Quick Pick | 의미 |
|---|---|---|
| `≥ +5pp` | **BUY YES** | Yes 저평가 |
| `≤ −5pp` | **BUY NO** | Yes 과대평가 → No 가치 |
| `−5 ~ +5pp` | **SKIP** | 시장 효율적 |

### Size (half-Kelly, 캡 적용)

```
# BUY YES
b      = 1/p_i^Y − 1
f*     = max(0, (b·P̂_i − (1−P̂_i)) / b)
size_i = min(0.25, 0.5·f*) · B          # outcome 당 25%·B 캡

# BUY NO
b'     = 1/p_i^N − 1
p'     = 1 − P̂_i
f*     = max(0, (b'·p' − P̂_i) / b')
size_i = min(0.25, 0.5·f*) · B
```

총합이 0.60·B를 넘으면 비례 축소 (전 자본의 60%까지만 노출).

### Worked example — 2026 NBA Champion (스크린샷 기반)

시장 가격 (Yes):
| Team | p_i^Y | p_i^N |
|---|---|---|
| Oklahoma City Thunder | 0.579 | 0.421 |
| San Antonio Spurs | 0.220 | 0.780 |
| New York Knicks | 0.099 | 0.901 |
| Detroit Pistons | 0.062 | 0.938 |
| Cleveland Cavaliers | 0.040 | 0.960 |

가정: News+Quant 앙상블 결과 `P̂` (예시값):
`OKC 0.52 / SAS 0.18 / NYK 0.13 / DET 0.05 / CLE 0.04`

```
OKC: edge = 0.52 − 0.579 = −0.059 → BUY NO  (5.9pp 과대평가)
SAS: edge = 0.18 − 0.22  = −0.04  → SKIP    (4pp, 임계 미만)
NYK: edge = 0.13 − 0.099 = +0.031 → SKIP    (3.1pp, 임계 미만)
DET: edge = 0.05 − 0.062 = −0.012 → SKIP
CLE: edge = 0.04 − 0.040 = 0.000  → SKIP
```

OKC No half-Kelly (B = $500):
```
b'  = 1/0.421 − 1 = 1.375
p'  = 1 − 0.52 = 0.48
f*  = (1.375·0.48 − 0.52) / 1.375 = 0.102
size = min(0.25, 0.5·0.102)·500 = 0.051·500 = $25.5
```

→ **Quick Pick: OKC No 약 $26 (5% of B), 나머지 SKIP.**

이 예시는 매수 표가 단순할 때(efficient 마켓에 가까움) Quick Pick이 어떻게 1-2 행만 가리키는지 보여줌. 3-tier는 dutching 구조라 다르게 분포 (Tier 2/3에는 OKC 외 행도 등장 가능).

---

## Tier 1: Pure Arbitrage (Conservative)

**조건:** Σ(p_i^N) < N - 1 (positive arb)

**전략:** 모든 팀의 No를 동일 share로 매수.

```
arb_size      = (N - 1) - Σ(p_i^N)            # share 1개당 수익
shares        = B / Σ(p_i^N)                   # 모든 팀 동일
investment_i  = shares × p_i^N
total_payout  = (N - 1) × shares                # outcome 무관 동일
profit        = total_payout - B = arb_size × shares
return_pct    = arb_size / Σ(p_i^N)
```

### Worked example (4팀, B=$500)

가격: PSG 0.676, Bayern 0.678, Arsenal 0.702, Atletico 0.914
- Σ(No) = 2.97, arb = 3 - 2.97 = 0.03 (1.01% return)

```
shares       = 500 / 2.97 = 168.35
PSG No:      168.35 × 0.676 = $113.80
Bayern No:   168.35 × 0.678 = $114.14
Arsenal No:  168.35 × 0.702 = $118.18
Atletico No: 168.35 × 0.914 = $153.87
─────────────────────────────────────
Total: $500.00
Payout: 3 × 168.35 = $505.05
Profit: $5.05 (1.01%)
```

**경고:** "Other" 0% 마켓 절대 포함 X — arb 희석.

---

## Tier 2: Balanced (Tilted Dutching)

**전략:** Arb 베이스 + 가장 과대평가된 팀 No 오버웨이트. 손실 시나리오를 한 outcome으로 한정.

**제약:** 어느 시나리오도 -15% 손실 초과 X.

```
maximize:    E[P&L] = Σ_i P̂_i × payoff(i)
subject to:  Σ_i investment_i = B
             payoff(i) ≥ -0.15 × B  for all i
             investment_i ≥ 0
```

### 휴리스틱

```python
# 가장 과대평가된 팀 j 식별 (P̂_j << p_j^Y)
investment[j] = 0.36 * B          # 그 팀 No
remaining     = 0.64 * B
for i ≠ j:
    investment[i] = remaining * p_i^N / Σ_{k≠j}(p_k^N)
```

### Worked example (Bayern 과대평가)

```
PSG No:      $130
Bayern No:   $180   (오버웨이트)
Arsenal No:  $130
Atletico No: $60
────────────────────
Total:       $500

Shares:
PSG: 130/0.676 = 192.3
Bayern: 180/0.678 = 265.5
Arsenal: 130/0.702 = 185.2
Atletico: 60/0.914 = 65.6

Per-outcome P&L:
PSG wins:      0 + 265.5 + 185.2 + 65.6 - 500 = +$16.3
Bayern wins:   192.3 + 0 + 185.2 + 65.6 - 500 = -$56.9
Arsenal wins:  192.3 + 265.5 + 0 + 65.6 - 500 = +$23.4
Atletico wins: 192.3 + 265.5 + 185.2 + 0 - 500 = +$143.0
```

P̂ = [0.35, 0.24, 0.30, 0.11]:
EV = 0.35×16.3 + 0.24×(-56.9) + 0.30×23.4 + 0.11×143
   = +$14.80 (3.0% return)

---

## Tier 3: Aggressive (Concentrated Value)

**전략:** 최대 edge play 집중 + asymmetric upside lottery + 부분 헷지.

```
1. 최대 edge play (보통 과대평가 No):  40~50% B
2. 비대칭 upside (저평가 underdog Yes — 복권):  10~15% B
3. 부분 헷지 (잔여):  35~50% B
```

### Worked example

```
Bayern No:    $200    (최대 edge: 시장 32% vs 추정 24%)
Atletico Yes: $80     (저평가 복권: 시장 8.6% vs 추정 12%)
PSG Yes:      $80     (mild edge: 시장 32% vs 추정 35%)
Arsenal No:   $90     (헷지)
Atletico No:  $50     (Bayern 우승시 쿠션)
────────────────────────
Total: $500

Shares:
Bayern No:    200/0.678 = 295.0
Atletico Yes: 80/0.086  = 930.2
PSG Yes:      80/0.324  = 246.9
Arsenal No:   90/0.702  = 128.2
Atletico No:  50/0.914  = 54.7

Per-outcome P&L:
PSG wins:      246.9 + 295.0 + 128.2 + 54.7 - 500 = +$224.8
Bayern wins:   0 + 0 + 128.2 + 54.7 + 0 - 500     = -$317.1
Arsenal wins:  0 + 295.0 + 0 + 54.7 + 0 - 500     = -$150.3
Atletico wins: 0 + 295.0 + 128.2 + 930.2 - 500    = +$853.4
```

EV ≈ +$68 (13.7%), SD ≈ $440, Sharpe ~0.15.

---

## 표준 비교 표 (분석 마무리)

```
| Tier | Gross EV | Slip+Fees | Net EV | Max Loss | Max Gain | Volatility |
|------|----------|-----------|--------|----------|----------|------------|
| 1    | +$5  (1%) | -$5~-$7 | -$2~$0 | $0       | +$5      | None       |
| 2    | +$15 (3%) | -$3~-$5 | +$10~$12| -$57    | +$143    | Medium     |
| 3    | +$68(14%) | -$5~-$8 | +$60~$63| -$317   | +$853    | High       |
```

---

## NBA 시리즈 마켓 (Series Winner)

NBA는 binary outcome (A 시리즈 승 vs B 시리즈 승)이 흔함. N=2면 arb 거의 불가능 — 보통 Tier 1 skip.

```
시장: A 시리즈 승 0.55, B 시리즈 승 0.45
Σ(No) = 0.45 + 0.55 = 1.0  ← N-1 = 1.0 → arb 0
```

이 경우:
- Tier 1 skip
- Tier 2: 추정 P가 시장과 5pp+ 차이날 때만 진입 (Yes 한 쪽 단순 매수)
- Tier 3: half-Kelly로 사이즈 산정

```
시장: A 0.55 → 0.62로 추정시
b = (1/0.55) - 1 = 0.818
p = 0.62, q = 0.38
f* = (0.818 × 0.62 - 0.38) / 0.818 = 0.155
half-Kelly = 7.7% of bankroll
```

---

## NBA Champion / Conference Winner (multi-outcome)

축구 토너먼트와 동일 구조. 다만 라운드가 4개 (R1 → ConfSemi → ConfFinal → Final), best-of-7. 라운드별 곱.

---

## Temporal Hedging (다단계 매수)

토너먼트 1주+ 남았을 때:

```
Phase 1 (지금):           50% Tier 2 구조
Phase 2 (다음 매치 후):   25% 추가 + rebalance
Phase 3 (결승 확정 후):   잔여 25%
```

**언제:** 핵심 매치 결과로 가격이 크게 움직일 가능성.
**언제 안 함:** Arb 명확하고 곧 사라질 때 → 한 번에 진입.

---

## Additional Capital Scenario

사용자가 "Atletico Yes도 추가하고 싶다"고 하면:

```
원 Tier 2 ($500): stable EV
+ Atletico Yes lottery ($40-50 추가)
= 총 $540-550 budget
효과: non-Atletico 시나리오에서도 EV 유지하면서 Atletico upside 추가
```

만약 $500 안에서 Atletico Yes를 끼우려면 다른 No를 줄여야 → non-Atletico 시나리오가 손실로 변환. trade-off 명시.

---

## 무예산 모드 출력

사용자가 예산 안 줬으면 모든 금액을 % + $500 디폴트로:

```
Tier 2 (% allocation):
| Team | Side | %B | $ (if B=$500) |
| PSG | No | 26% | $130 |
...
```

사용자가 실제 budget을 말하면 비례 곱.
