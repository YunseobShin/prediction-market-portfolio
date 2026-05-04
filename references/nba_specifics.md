# NBA Specifics

NBA 농구 예측시장 분석에 한정된 가이드.

## 시즌·플레이오프 구조

| 단계 | 형식 | 비고 |
|---|---|---|
| 정규시즌 | 82경기 | 컨퍼런스별 동/서 각 15팀 |
| Play-in | 4팀 토너먼트 | 7~10시드, 단판/2단계 |
| Round 1 | best-of-7 | 1-8, 2-7, 3-6, 4-5 |
| Conference Semi | best-of-7 | 진출 4팀 |
| Conference Finals | best-of-7 | 진출 2팀 |
| NBA Finals | best-of-7 | 양 컨퍼런스 우승팀 |

홈코트 패턴: **2-2-1-1-1** (상위시드 1, 2, 5, 6, 7번 게임 홈)

## 마켓 종류

| 마켓 | 분석 난이도 | 비고 |
|---|---|---|
| NBA Champion (시즌 우승) | 중 | 4 라운드 곱 |
| Conference Winner (Eastern/Western) | 중 | 3 라운드 곱 |
| Series Winner (특정 시리즈) | 저 | binary, half-Kelly 적용 |
| Finals MVP | 고 | 우승 + 개인 stat — 시장가 신뢰 |
| 정규시즌 MVP | 고 | 미디어 내러티브 의존 |
| 정규시즌 우승 | 저 | 누적 스탠딩 |

## 단일경기 P (Elo)

```
P(home wins) = 1 / (1 + 10^((R_away - R_home - HCA) / 400))
```

- HCA(NBA) ≈ **100 Elo** → 홈팀 약 64% 단일경기 승률
- 538 NBA Elo 또는 ESPN BPI에서 최신 ratings (web 검색으로 확인)

부상 보정 (단일경기 P):
- 슈퍼스타(All-NBA 1st team) 결장: -0.10 ~ -0.15
- 올스타급 결장: -0.05 ~ -0.08
- 주전 4번째/5번째: -0.02 ~ -0.04
- 둘 이상 결장: -0.15 ~ -0.25

## Best-of-7 시리즈 P

홈/원정 차이 무시 단순:

```
P_series = Σ_{k=4..7} C(k-1,3) × p^4 × (1-p)^(k-4)
```

| p (단일경기) | P_series |
|---|---|
| 0.50 | 0.500 |
| 0.55 | 0.608 |
| 0.60 | 0.710 |
| 0.65 | 0.800 |
| 0.70 | 0.874 |

**시리즈는 마진 증폭** — 단일경기 0.55면 시리즈 0.61로 점프.

홈/원정 차이 반영하려면 시뮬레이션 (probability_models.md 참조).

## 토너먼트 우승 분해

```
P(NBA Champion) = P(R1) × P(ConfSemi) × P(ConfFinal) × P(Finals)
```

각 라운드 best-of-7. 다음라운드 상대 미정시:

```
P(R_next) = Σ_opp [P(opp가 R_prev 통과) × P(opp 격파 in 7)]
```

## 휴리스틱: 라운드별 P (시드 기반)

R1만 시즌 데이터 풍부:

| 시드 매치업 | 상위 시드 P_series |
|---|---|
| 1 vs 8 | 80~85% |
| 2 vs 7 | 70~75% |
| 3 vs 6 | 60~65% |
| 4 vs 5 | 52~58% |

이후 라운드는 매치업·부상에 따라 가변. 휴리스틱 표 사용 자제 — 모델 기반 추정 권장.

## 부상 / 로드 매니지먼트 / DNP

NBA 특유:
- **Load management**: 배백투백·연속경기 일부 출장 X. 시즌 마감/플레이오프는 풀가동 회귀.
- **DNP-CD** (Did Not Play - Coach's Decision): 컨디션 OK이지만 미출장
- **G-League assignment**: 영입 가능
- **Probable / Questionable / Doubtful / Out**: 출장 가능성 hierarchy
- **Two-way contract**: 플레이오프 출장 제한

News Scout 시 확인:
- "ruled out" → 확정 결장
- "probable" → 출장 가능성 75%+
- "questionable" → 50/50, 직전 발표 확인 필수
- "load management decision pending" → 위 시리즈 패턴 참고

## News Scout Perplexity 쿼리 템플릿 (NBA)

```
"<team> injury report <date>"
"<team> probable questionable doubtful <opponent>"
"<player> load management <date>"
"<series> Game <n> starting lineup"
"<team> playoff rotation <date>"
```

권장: `--recency day` (NBA 부상은 시간 단위로 변동), `sonar-pro` 모델.

## 데이터 소스 (NBA)

| 종류 | 소스 |
|---|---|
| 부상 보고 | NBA.com 공식 injury report (매일 5pm ET 업데이트) |
| 부상/팀뉴스 | ESPN, The Athletic, Bleacher Report, Shams Charania (X) |
| Elo / 모델 | 538 NBA Elo (이전 데이터), ESPN BPI, kenpom (대학) |
| 통계 | basketball-reference.com, cleaningtheglass.com |
| 라인업/플레이 | rotowire.com, lineups.com |
| 시장가 비교 | Polymarket, Kalshi, DraftKings (참고용) |

## 자주 빠지는 함정

1. **단일경기 vs 시리즈 P 혼동** — 시리즈 4승 필요. 단순 binomial 적용 필수.
2. **홈코트 영향 무시** — 시리즈 동안 게임별로 P 다름. 정밀 분석은 시뮬.
3. **Load management = 부상 아님** — 풀가동 가능, 단지 휴식
4. **정규시즌 ratings 곧이곧대로** — 플레이오프 ratings 별도 필요
5. **로테이션 단축** — 플레이오프는 8-9명 vs 정규 11-12명 → 부상 임팩트 ↑
6. **시리즈 1-1, 2-2 split 후 승률** — 홈코트 가진 쪽 선호 60%+
7. **Game 7 홈 어드밴티지** — 약 80% (시리즈 평균보다 큼)

## NBA Champion 추정 시 주의

플레이오프 한 시즌 = 4 라운드 × best-of-7 = 최대 28경기. 각 라운드 P 추정 오차가 누적. 시즌 시작 직후 시장가 ≈ 정확하지만 라운드 진행하며 정보가 빠르게 가격에 반영. **R1 직후 ~ ConfSemi 시작 전이 정보우위 윈도우**.
