# Data Sources (통합)

축구·NBA 예측시장 분석에 쓰는 데이터 소스 정리. 신뢰도순.

## 시장 가격 (사용자 스크린샷 입력)

| 플랫폼 | 종목 | 비고 |
|---|---|---|
| Binance Predict | 축구·NBA 다양 | 메인 타겟 — 사용자가 직접 스크린샷 공유 (모바일 권장) |
| Predict.fun | Binance 통합 | BNB Chain, gasless |
| Polymarket | 축구·NBA·기타 | 가장 큰 예측시장, USDC |
| Kalshi | 미국 중심 | CFTC 규제, USD, 7% fee |
| smarkets / betfair | 축구 위주 | 베팅 거래소 (UK), 가격 매우 효율적 |

스킬 입력은 **사용자 스크린샷**이 primary. 다른 플랫폼 cross-reference가 필요하면 WebSearch로 가격 비교 가능.

---

## 축구

### 부상·팀뉴스

| 신뢰도 | 소스 |
|---|---|
| 매우 높음 | 클럽 공식 사이트, 공식 X 계정 |
| 매우 높음 | 매니저 기자회견 (UEFA.com 영상·인용) |
| 높음 | BBC Sport (영국), Sky Sports, ESPN, The Athletic |
| 중간 | Sports Mole (sportsmole.co.uk), Goal.com |
| 중간 | Bild(독), L'Équipe(프), Marca/AS(스), Sky Italia(이) |
| 낮음 (cross-check 필요) | Reddit r/soccer, ITK Twitter 계정 |

### 일정/결과

- UEFA.com (UCL/EL/ECL)
- FIFA.com (World Cup, Club World Cup)
- 리그 공식 (EPL, La Liga, Serie A, Bundesliga, Ligue 1)
- Wikipedia: "20XX-XX UEFA Champions League knockout phase" — 빠르게 업데이트

### Elo / 모델

- **clubelo.com** — 무료, 모든 EU 클럽, 일일 업데이트
- eloratings.net — 국가대표 Elo

### 통계

- fbref.com (xG, 패스, 슈팅)
- transfermarkt.com (이적, 부상 history)
- whoscored.com (매치 평점)

---

## NBA

### 부상 보고

| 신뢰도 | 소스 |
|---|---|
| 매우 높음 | NBA.com 공식 injury report (매일 5pm ET) |
| 매우 높음 | 팀 공식 X 계정 |
| 높음 | ESPN, The Athletic, Bleacher Report |
| 높음 | Shams Charania, Adrian Wojnarowski (X) |
| 중간 | rotowire.com, lineups.com |
| 낮음 | 일반 팬 트위터 |

### 일정/결과

- NBA.com 공식
- basketball-reference.com (history + 통계)
- ESPN.com NBA scoreboard

### Elo / 모델

- 538 NBA Elo (역사 데이터)
- ESPN BPI (Basketball Power Index)
- cleaningtheglass.com (advanced metrics, 일부 paywall)
- haralabos voulgaris 분석 (Twitter)

### 통계

- basketball-reference.com (가장 광범위)
- cleaningtheglass.com (advanced)
- nbastuffer.com (player projections)

---

## 룰 / 규정

### 축구
- UEFA 공식 (uefa.com/insideuefa)
- FIFA 공식 (fifa.com)
- 매년 변경 — Perplexity로 "<rule> <competition> <year> current"

### NBA
- NBA Operations 공식 (operations.nba.com)
- CBA (Collective Bargaining Agreement) — 7년 주기 갱신
- 플레이오프 룰: NBA.com/playoffs/format

---

## 검색 도구별 권장 호출 패턴

### 축구

내장 WebSearch:
```
Real Madrid injury list before Bayern Champions League semifinal 2026
```

Perplexity (desktop only, `PERPLEXITY_API_KEY` 있을 때):
```bash
python C:/Users/skwi2/.claude/skills/perplexity-research/scripts/research.py \
  "Real Madrid injury list before Bayern Champions League semifinal 2026" \
  --model sonar-pro --recency week
```

### NBA

내장 WebSearch:
```
Boston Celtics injury report Game 5 NBA Finals 2026
```

Perplexity (desktop only):
```bash
python C:/Users/skwi2/.claude/skills/perplexity-research/scripts/research.py \
  "Boston Celtics injury report Game 5 NBA Finals 2026" \
  --model sonar-pro --recency day
```

NBA는 시간 단위로 변동 → `--recency day` 권장. 축구는 `--recency week`.

**모바일/claude.ai web에서는 Bash가 없으므로 WebSearch 자동 사용.** 결과 형식·신뢰도가 살짝 다르나 워크플로우는 동일.

---

## 시간 민감도

### 축구
- 48시간 전: 잠정 명단
- 24시간 전: 거의 확정
- 매치데이 1시간 전: 라인업 발표

24시간 이내면 라인업 거의 set. 그 전이면 ±10% 불확실성.

### NBA
- 24시간 전: probable/questionable 발표
- 5pm ET: 공식 injury report
- 게임 시작 30분 전: 활성 선수 명단 (lineup 확정)

플레이오프 현장 결정도 가능 → 직전 채널 확인 필수.

---

## 봇 정책 / 약관 주의

- Binance, Polymarket, Kalshi: 정상 브라우저 페이지 보기는 OK, 대량 API 스크래핑 금지
- **거래 자동 실행 금지** (이 스킬은 분석만)
- robots.txt 존중 — Wikipedia/공식 사이트는 제한 없음, 일부 미디어 (The Athletic 등)은 paywall

---

## 출처 신뢰도 치트시트

| 종류 | 신뢰도 |
|---|---|
| 클럽/팀 공식 발표 | Very high |
| 매니저/감독 기자회견 (1-2일 pre-match) | Very high |
| 메이저 매체 (BBC, ESPN, NBA.com) | High |
| Shams/Woj/etc. NBA 인사이더 | High (NBA만) |
| Sports Mole, Goal.com | Medium |
| Reddit, 익명 X 계정 | Low (cross-check) |
| 베팅 사이트 분석 | Medium (편향 가능) |
