---
name: prediction-market-portfolio
description: 바이낸스 Prediction Market(또는 Polymarket·Predict.fun·Kalshi) 스크린샷과 예산을 받아 3-에이전트(News Scout + Quant Modeler + Portfolio Optimizer)로 3-tier 배당 포트폴리오를 산출하는 범용 스킬. 축구(UCL/EPL/월드컵 등)와 NBA(플레이오프/챔피언/MVP) 모두 지원. 사용자가 예측시장 스크린샷을 공유하거나, "예측시장", "바이낸스 prediction", "배당", "포트폴리오", "arbitrage" 등을 언급하면 트리거. 모바일 + 데스크톱 양쪽에서 동작. 외부 검색 도구 우선순위: Perplexity MCP 커넥터 → Bash + Perplexity script → 내장 WebSearch (자동 감지). **자율 실행** — 명백한 오류·치명적 누락 외에는 사용자에게 다시 묻지 않고 끝까지 진행.
---

# Prediction Market Portfolio Optimizer (Multi-Agent, Multi-Sport)

사용자가 공유한 예측시장 스크린샷과 예산을 받아 3개 에이전트가 협업해 3-tier 배당 포트폴리오를 산출.

## 자율 실행 원칙 (중요)

**한 번 트리거되면 사용자에게 되묻지 말고 끝까지 진행.** 모호한 부분은 합리적 디폴트로 메우고 결과에 caveat으로 명시.

| 누락/모호 | 디폴트 행동 |
|---|---|
| 예산 미명시 | **$500 가정** (출력에 명시) — 사용자는 비례 곱으로 적용 |
| 종목 분류 모호 | 키워드로 best-guess, 결과에 분류 근거 1줄 |
| 종료일 안 보임 | "30일 가정" + caveat |
| outcome 일부 가격 흐림 | 보이는 가격으로 진행, 누락 outcome은 분석에서 제외 |
| News Scout 도구 모두 실패 | 모델 추정만으로 진행 + 신뢰도 낮음 caveat |
| 모든 edge < 3pp | "skip" 추천 자동 출력 |

**되묻기 허용 케이스 (이 외에는 묻지 마)**:
- 스크린샷이 예측시장이 아닌 다른 화면 (스킬 트리거 자체가 잘못됨)
- 추출된 outcome 0개 (이미지 자체를 못 읽음)

## 입력

**필수 1**: 예측시장 화면 스크린샷 (바이낸스 Prediction / Polymarket / Predict.fun / Kalshi 어느 것이든)
**필수 2**: 예산 (선택 — 없으면 $500 디폴트)

스크린샷에서 추출:
- 이벤트 제목 + 종목 (축구/NBA)
- 각 outcome 이름 + Yes/No 가격
- 거래량 / 참여자 수 (있으면)
- 종료일 / 마감 시각

---

## 아키텍처 (Light Multi-Agent)

```
[Phase 0: Parse Screenshot]  ← main thread
         │
         ▼
  Outcome 목록 + 가격 + 종목 식별
         │
         ├──▶ [Agent A: News Scout]    ← subagent (WebSearch 또는 Perplexity)
         │     팀별 부상·라인업·룰·폼 → 보정계수
         │
         ├──▶ [Agent B: Quant Modeler] ← subagent (베이스레이트 모델)
         │     Elo / Poisson / Best-of-7 binomial → P̂_i
         │
         ▼
[Phase 3: Portfolio Optimizer]  ← main thread (inline)
         │
         ▼
  3-tier 포트폴리오 + 최종 추천
```

**A와 B는 반드시 병렬 실행** — 한 메시지에 두 개의 Agent tool 호출.

---

## Phase 0: Screenshot Parsing

### 추출 항목

| 필드 | 추출 위치 |
|---|---|
| event_title | 화면 상단 헤더 |
| sport | 제목·키워드로 분류 (football/basketball — 아래 키워드 표) |
| stage | "Round 1", "Conference Semis", "Quarter-finals" 등 |
| end_date | "Ends in Xd Yh" / "Resolution: YYYY-MM-DD" |
| outcomes[] | 각 행: name + yes_price + no_price + volume |

### 종목 분류 키워드

```
football: champions league, uefa, europa, premier league, la liga, bundesliga,
          serie a, ligue 1, world cup, euro, fc, real madrid, barcelona,
          bayern, arsenal, psg, manchester, liverpool, chelsea, atletico,
          inter, milan, juventus, ballon d'or
basketball: nba, lakers, celtics, warriors, nuggets, thunder, spurs, knicks,
            76ers, heat, conference, finals mvp, playoffs, eastern, western
```

### "Other" 마켓 처리

Yes 가격 ≤ 0.01 또는 No ≥ 0.99인 outcome은 사실상 dead — **arb 계산에서 제외**.

### 가격 정규화

화면이 cents(1¢~99¢)로 표시되면 0.01~0.99로 변환. 0~1 스케일로 통일.

### 추출 결과 표시 (검증 위해 묻지 마)

추출한 outcome 표를 짧게 한 번 보여주되 **"맞나요?" 같은 확인 질문 없이 바로 Phase 1+2 진행**. 사용자가 잘못된 걸 발견하면 알아서 정정해줄 것.

---

## Phase 1: News Scout (Subagent A, 병렬)

### 도구 선택 (환경 자동 감지, 우선순위)

서브에이전트가 사용 가능한 도구를 위에서부터 시도하고 첫 성공한 것 사용:

| 우선순위 | 도구 | 환경 | 키 위치 |
|---|---|---|---|
| **1** | Perplexity MCP 커넥터 (`mcp__*perplexity*` 또는 `mcp__*sonar*` 패턴) | 모바일·웹·Claude Code 모두 | claude.ai 계정 connector 설정 |
| 2 | Bash + `perplexity-research/scripts/research.py` | Claude Code (desktop) | OS 환경변수 `PERPLEXITY_API_KEY` |
| 3 | 내장 **WebSearch** 도구 | 모든 환경 (디폴트 fallback) | 불필요 |

**모바일에서는 1번 또는 3번만 동작** — Bash 없으므로 2번 자동 skip. 1번 등록되어 있으면 자동 사용, 없으면 3번. **사용자에게 도구 묻지 말고 자동 선택**.

결과 형식은 도구 무관 동일하게 통일.

### 호출 방법

`Agent` tool, `subagent_type: general-purpose`. 프롬프트는 자기완결.

### 서브에이전트 프롬프트 템플릿

```
당신은 스포츠 예측시장의 News Scout입니다. 외부 정보 검색으로 각 후보의 부상·폼·라인업 뉴스를 수집하고 보정계수로 변환합니다.

이벤트: {event_title}
종목: {sport}                  (football | basketball)
대회/단계: {tournament} / {stage}
종료일: {end_date}
오늘: {today}
후보 목록 + 시장 Yes 가격: {team_list_with_prices}

도구 우선순위 (위에서부터 시도, 첫 성공 사용):
1. **Perplexity MCP 커넥터**: 사용 가능한 도구 목록에서 `perplexity` 또는 `sonar` 키워드 매칭되는 MCP 도구 호출. 모바일·웹·Claude Code 모두에서 작동.
2. **Bash + perplexity-research script** (Claude Code desktop only):
   `python C:/Users/skwi2/.claude/skills/perplexity-research/scripts/research.py "<query>" --model sonar-pro --recency day --max-tokens 1000`
3. **내장 WebSearch 도구** (디폴트 fallback): 키 불필요, 모든 환경 작동.

3개 모두 실패하면 모델 내부 지식만으로 진행하고 결과에 "외부 검색 실패 — 신뢰도 낮음" caveat 명시.

각 후보별 1개 쿼리. 쿼리 패턴:
- 축구: "<team> injury list before <opponent> <competition> <date>"
- NBA: "<team> injury report Game <n> <date>"
- 룰 변경 의심: "<rule> <competition> <year> current"

수집 항목:
1. 부상자 명단 + 핵심도
2. 정지 / 누적 경고 / 테크니컬 파울
3. 직전 5경기 폼 (WWLDW)
4. 라인업 변동 / load management / DNP-CD
5. 룰·일정 변경

보정계수 가이드 (references/probability_models.md 참조):
- 슈퍼스타/톱스코어러 결장: 0.78~0.85
- 키 플레이메이커/주전 GK 결장: 0.85~0.92
- 직전 5경기 4승+ 시장 미반응: 1.05~1.10
- 1승 이하 부진: 0.90~0.95
- 0.6~1.4 클램프

출력 (Markdown):
## News Scout Report — {event_title}

### Per-team intel
| Team | Series/Form | Key Absences | Adj Factor | Rationale |

### Aggregate notes
2-3 문장 (전반 리스크·정보 신뢰도)

### Sources
URL 리스트

700 단어 이하. 시장가 기반 추정은 하지 말 것 — 그건 Optimizer 역할.
```

---

## Phase 2: Quant Modeler (Subagent B, 병렬)

### 서브에이전트 프롬프트 템플릿

```
당신은 스포츠 예측시장의 Quant Modeler입니다. 시장가에 anchor하지 말고 base rate 모델만으로 P̂_i를 추정하세요.

이벤트: {event_title}
종목: {sport}
대회/단계: {tournament} / {stage}
오늘: {today}
후보: {team_list}
시장 가격(참고용, anchor 금지): {market_yes_prices}

종목별 모델:

축구:
- 1차: Elo (clubelo.com 등) — WebSearch 또는 Perplexity로 최신 ratings 확인
- 2차: Poisson goal model
- Two-leg: 1차전 점수 + Poisson → P(advance)
- 토너먼트 우승 = P(advance) × Σ(다음라운드 매치업)

NBA:
- 1차: Elo (538 NBA Elo / ESPN BPI) — 최신 ratings WebSearch
- Best-of-7 시리즈: P_series = Σ_{k=4..7} C(k-1,3)·p^4·(1-p)^(k-4)
- 라운드 곱: P(우승) = P(R1) × P(ConfSemi) × P(ConfFinal) × P(Final)
- 시리즈 진행 중이면 conditional P (예: 3-1 lead → 1 - (1-p)^3)

도구:
- WebSearch 또는 Perplexity로 시리즈 점수·Elo 확인
- 계산: Bash python -c (있으면) 또는 직접 산수

출력 (Markdown):
## Quant Modeler Report — {event_title}

### Inputs
- 검증된 시리즈/대진 상태
- 사용 Elo / 단일경기 P
- 가정·휴리스틱

### Step 1 — P(advance) 또는 P(현재 라운드 통과)
| Team | Matchup | Single-game p | P(advance) |

### Step 2 — Conditional P(win | reach final)
| Pairing | p | P_series |

### Step 3 — Final estimates
| Team | P_quant | Rationale |

### Validation
Σ(P_quant) ≈ 1.0 확인.
시장과 ±10pp 이상 벗어나면 사유 명시.

800 단어 이하. News/부상 정보는 보지 말 것 — 그건 News Scout 역할.
```

---

## Phase 3: Portfolio Optimizer (Main thread inline)

### 1. 확률 앙상블

```
P_news_i  = P_market_i × adj_i
P_final_i = w_M·P_market_i + w_Q·P_quant_i + w_N·P_news_i
P_final_i /= Σ_j P_final_j        # multi-outcome winner면 합 1로 정규화
```

기본 가중치 `(w_M, w_Q, w_N) = (0.30, 0.35, 0.35)`. 신호 강도 따라 조정:

| 상황 | 권장 가중치 |
|---|---|
| 기본 | 0.30 / 0.35 / 0.35 |
| News Scout이 정보 부족 보고 | 0.35 / 0.45 / 0.20 |
| Quant Modeler 신뢰도 낮음 (큰 sum 오차, 휴리스틱 의존, 부상 미반영) | **0.45 / 0.20 / 0.35** |
| 토너먼트 종료 1주 이내 (시장 효율성 ↑) | 0.45 / 0.275 / 0.275 |

조정 시 사용자에게 그 사유 1줄 명시.

### 2. 마켓 구조

```
N        = outcome 수 ("Other" dead market 제외)
Σ_yes    = Σ(Yes price)
Σ_no     = Σ(No price)
arb_size = (N - 1) - Σ_no
```

`arb_size > 0` → Tier 1 가능.

### 3. 3-tier 포트폴리오

| Tier | 전략 | 목표 EV | 최대손실 |
|---|---|---|---|
| 1 Conservative | 모든 No 동수 매수 (arb 있을 때만) | arb % | ~0 |
| 2 Balanced | 가장 과대평가 No 36% + 나머지 가중, max-loss ≤ 15% | +3~5% | -10~15% |
| 3 Aggressive | 최대 edge 40~50% + lottery Yes 10~15% | +10~15% | -50~70% |

상세 공식과 worked example: [references/portfolio_templates.md](references/portfolio_templates.md).

**Edge가 모두 < 3pp**면 마켓이 efficient — 3 tier 모두 표시하되 **"베팅 안 함" 추천**이 옳을 수 있음.

### 4. 수수료·슬리피지·기회비용

| Platform | Fee | Slippage 추정 |
|---|---|---|
| Binance Predict / Predict.fun | 0% | (order/volume) × 1.5 |
| Polymarket | 0% (spread) | 동상 + Polygon gas |
| Kalshi | 7% on winnings | USD |

```
opportunity_cost ≈ 자본 락업일/365 × 4-5%   (USDC 스테이킹 기준)
net_EV = gross_EV - fees - slippage - opportunity_cost
```

### 5. 예산 처리

- 사용자 예산 명시 → 절대 dollar amounts
- 미명시 → **% 기반 + $500 디폴트** 예시

### 6. 출력 형식

```
## 1. 마켓 구조
- N outcomes, Σ(No), arb 여부
- 종목·단계·종료일

## 2. News Scout 요약 (표)
| Team | Form | 핵심 결장 | 보정계수 |

## 3. 확률 비교 + 테이블 바로 추천 (Quick Pick)
| Team | P_market | P_quant | P_news | P_final | Edge (pp) | Quick Pick | Size |

## 4. 3-tier 포트폴리오 (예산 ${B})
### Tier 1 / Tier 2 / Tier 3 — 각각 투자 표 + per-outcome P&L 표 + EV/SD

## 5. Net EV 비교
| Tier | Gross EV | Cost | Net EV | Max Loss | Sharpe-like |

## 6. 추천
1줄 추천 + 이유 3가지 + caveats
```

### Quick Pick (테이블 바로 추천)

스크린샷의 outcome 표 그대로 한 줄 한 줄에 **즉시 매수 신호**를 부여. 3-tier 포트폴리오를 보지 않고도 "어느 행에 어느 사이드를 살까"가 한눈에 들어와야 함.

**판정 (edge_i = P_final_i − p_i^Y, 단위 pp):**

| edge_i | Quick Pick | 비고 |
|---|---|---|
| `≥ +5pp` | **BUY YES** | Yes 저평가 |
| `≤ −5pp` | **BUY NO** | Yes 과대평가 → No에 가치 |
| `−5 ~ +5pp` 사이 | **SKIP** | 효율적, 베팅 안 함 |
| `−3 ~ +3pp` 정밀 구간 | **SKIP**(strong) | 강한 efficient 신호 |

**Size 칼럼 (예산 B 대비 %):** half-Kelly, 한 outcome 당 25%·B로 캡, 합산 60%·B로 캡.

```
# BUY YES 사이즈 (p = P_final, q = 1 − p, b = 1/p_yes − 1)
f_yes  = max(0, (b·p − q) / b)
size_i = min(0.25, 0.5 · f_yes)         # half-Kelly + outcome cap

# BUY NO 사이즈 (b' = 1/p_no − 1, p' = 1 − P_final, q' = P_final)
f_no   = max(0, (b'·p' − q') / b')
size_i = min(0.25, 0.5 · f_no)
```

총합이 60%·B를 넘으면 비례 축소.

**모든 행이 SKIP**이면 "마켓 efficient — 매수 추천 없음"을 표 하단에 1줄 기재. 3-tier 표는 그래도 출력 (사용자 비교용).

**Quick Pick는 단일 outcome 판정**이므로 Tier 2/3의 dutching/헷지 구조와 다름. 두 개 다 출력해서 사용자가 선택.

---

## 종목별 분기

- **Football**: [references/football_specifics.md](references/football_specifics.md)
- **NBA**: [references/nba_specifics.md](references/nba_specifics.md)
- **확률 모델 일반**: [references/probability_models.md](references/probability_models.md)
- **포트폴리오 공식**: [references/portfolio_templates.md](references/portfolio_templates.md)
- **데이터 소스**: [references/data_sources.md](references/data_sources.md)

---

## 안전·금지

- **거래 자동 실행 금지** — 분석/추천만, 실제 매수는 사용자 직접
- **개인정보 자동 입력 금지** — 로그인·결제 시도 안 함
- 외부 도구 부재 시(`PERPLEXITY_API_KEY` 없고 WebSearch도 안 됨) → 사용자에게 알리고 모델 추정만으로 진행 + 신뢰도 caveats

---

## 자주 빠지는 함정 (체크리스트)

1. UEFA away goals rule이 폐지된 사실(2021/22~) 빼먹기 → News Scout이 룰 확인
2. "Other" 0% 마켓을 arb 계산에 포함 → 반드시 제외
3. NBA Best-of-7 시리즈 P를 단일경기 P로 착각 → binomial 적용
4. 시리즈 진행 중인 케이스를 0-0으로 가정 → 현재 점수 verify
5. 에이전트 A·B를 순차 실행 → **단일 메시지 다중 tool 호출로 병렬화**
6. 사용자 예산 짐작 → 명시 안 됐으면 % + $500 디폴트
7. Edge 모두 < 3pp인 efficient 마켓을 강제로 베팅 추천 → "skip" 추천이 옳음
8. Quant Modeler가 부상 정보 없이 추정 → 가중치 자동으로 quant ↓ 조정
