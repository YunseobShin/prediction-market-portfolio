# Probability Models (Football + NBA)

종목별 확률 추정 모델. 정확도-복잡도 trade-off에 맞춰 선택.

## 0. 모델 선택 가이드

| 상황 | 권장 모델 |
|---|---|
| 시간 < 5분, 정보 sparse | 휴리스틱 표 (각 종목별 specifics 참조) |
| 30분 + 부상/폼 정보 있음 | **Bayesian Update** (시장 prior + 보정) ← 대부분 sweet spot |
| 정밀 필요 (축구) | Bivariate Poisson + Elo 합성 |
| 정밀 필요 (NBA) | Elo + Series binomial + 홈코트 시뮬 |
| 다팀 비교 한 번에 | Elo 기반 |

대부분 케이스는 **Bayesian Update가 sweet spot** — 시장 컨센서스 활용 + 사적 정보 반영.

---

## 1. 공통: Bayesian Market Update (가장 실용적)

```
P_prior     = P_market         # 시장가가 가장 균형 잡힌 추정
P_posterior = P_prior × adjustment_factor
```

### 보정 계수 가이드

| 정보 | 계수 |
|---|---|
| 핵심 공격수 결장 (축구) / 슈퍼스타 결장 (NBA) | 0.78 ~ 0.85 |
| 키 플레이메이커 결장 | 0.85 ~ 0.90 |
| 주전 골키퍼 결장 (축구) / 주전 가드 결장 (NBA) | 0.85 ~ 0.92 |
| 핵심 수비수 2명 이상 결장 | 0.80 ~ 0.85 |
| 1명 정지 (벤치 두꺼움) | 0.92 ~ 0.96 |
| 직전 5경기 4승 이상 + 시장 미반응 | 1.05 ~ 1.10 |
| 직전 5경기 1승 이하 | 0.90 ~ 0.95 |
| 1차전 결과 가격에 미반영 | 1.05 ~ 1.15 |
| 홈코트 변경 (NBA 시리즈 swing) | 0.93 ~ 0.97 |

복수 적용시 곱. **0.6~1.4 클램프**.

### 예시

```
시장: PSG = 32%
정보: Hakimi out, 직전 4-1
보정: 0.92 × 1.07 = 0.984
P_posterior = 32% × 0.984 = 31.5%   → 거의 efficient
```

---

## 2. 축구 (Football)

### 2-1. Bivariate Poisson

```
P(home=i, away=j) = Pois(i; λ_h) × Pois(j; λ_a)

λ_h = team_avg_goals × (opp_avg_conceded / league_avg_conceded) × 1.10
λ_a = team_avg_goals × (opp_avg_conceded / league_avg_conceded) × 0.90
```

전형적 λ: 0.8~2.0. 빅리그 평균 약 1.4.

### 2-2. Two-Leg Knockout

```python
agg_target = opp_first_leg - my_first_leg

P_advance = 0
for i in range(0, 7):
    for j in range(0, 7):
        diff = i - j - agg_target
        if diff > 0:
            P_advance += poisson(i, λ_h) * poisson(j, λ_a)
        elif diff == 0:
            P_advance += 0.5 * poisson(i, λ_h) * poisson(j, λ_a)  # 연장→가정
```

부상 보정: 핵심 공격수 결장 → λ -0.2~-0.4, 핵심 수비수 결장 → 상대 λ +0.15.

### 2-3. Elo 기반

```
P(home wins) = 1 / (1 + 10^((R_away - R_home - 100) / 400))
```

100은 홈 어드밴티지. **clubelo.com**에서 무료로 EU 클럽 Elo 일일 업데이트.

### 2-4. 토너먼트 우승 분해

```
P(우승) = P(다음라운드 통과) × Σ_opp [P(opp가 결승까지 옴) × P(opp 격파)]
```

결승 단판 P 디폴트 50%, 강자 우위면 60/40 또는 65/35.

**검증: Σ(P 모든 후보) ≈ 1.0** 아니면 재조정.

---

## 3. NBA (Basketball)

### 3-1. 단일경기 P (Elo 기반)

```
P(home wins) = 1 / (1 + 10^((R_away - R_home - HCA) / 400))
```

NBA HCA: **약 100 Elo (~64% 홈승률)**. 538 NBA Elo, BPM, BPI 등 사용.

### 3-2. Best-of-7 시리즈 확률

홈/원정 게임 패턴이 다르면 게임별로 P 다르게:

```python
# NBA 플레이오프 표준 패턴 2-2-1-1-1 (상위시드 1,2,5,6,7번 홈)
# 시뮬레이션이 가장 정확
import random

def simulate_series(p_home_a, p_home_b, n=100_000):
    # p_home_a: A가 홈일 때 A가 이길 확률
    # p_home_b: B가 홈일 때 A가 이길 확률 (낮음)
    home_pattern = ['A','A','B','B','A','B','A']  # 게임별 홈팀
    a_wins = 0
    for _ in range(n):
        a, b = 0, 0
        for h in home_pattern:
            p = p_home_a if h == 'A' else p_home_b
            if random.random() < p: a += 1
            else: b += 1
            if a == 4 or b == 4: break
        if a == 4: a_wins += 1
    return a_wins / n
```

홈/원정 P 차이 무시한 단순 binomial:

```
p = P(A가 단일경기 승) — 양쪽 평균
P_series = Σ_{k=4..7} C(k-1,3) × p^4 × (1-p)^(k-4)
```

### 3-3. 토너먼트 분해 (NBA Champion)

```
P(우승) = P(R1) × P(ConfSemi) × P(ConfFinal) × P(Final)
```

각 라운드는 best-of-7. 다음 라운드 상대가 미정이면:
```
P(ConfSemi) = Σ_opp [P(opp가 R1 통과) × P(우리가 opp 격파 in 7)]
```

### 3-4. Conference Winner 마켓

```
P(Conf 우승) = P(R1) × P(ConfSemi) × P(ConfFinal)
```

NBA Finals MVP 마켓은 더 복잡 — 우승 + 개인 stats 결합. 보통 시장에 맡기고 시장가 그대로 활용.

### 3-5. 부상·로드 매니지먼트 보정

NBA는 슈퍼스타 의존도가 축구보다 큼:
- 슈퍼스타 1명 결장: 단일경기 P 약 -0.10~-0.15
- 둘 이상 결장: 토너먼트 본격 평가에서 제외 가능
- 로드 매니지먼트: 일부 경기 출장 X 가정 → 시리즈 P 약 -0.05

---

## 4. Variance / Sharpe-like

3 tier 비교용:

```
Var(P&L) = Σ_outcomes [P(outcome) × (P&L_outcome - E[P&L])²]
SD = sqrt(Var)
Sharpe-ish = E[P&L] / SD
```

Sharpe-ish가 높은 tier가 자본 효율적.

## 5. Half-Kelly (선택)

```
f* = (b × p - q) / b
b = (1 / market_price) - 1
p = 추정 P, q = 1 - p
```

실무: **half-Kelly** (f*/2). 추정 오차로 full-Kelly는 너무 공격적.

---

## 검증 체크리스트

- Σ(P_quant) ≈ 1.0 (multi-outcome winner 마켓)
- 어느 후보의 P_quant가 시장가에서 ±10pp 이상 벗어나면 사유 명시
- Best-of-7 시리즈 P가 단일경기 P보다 더 극단(0/1쪽)으로 가는 게 맞음 (시리즈는 마진 증폭)
- 부상 보정 후 P가 0.6~1.4 범위 벗어나면 재조정
