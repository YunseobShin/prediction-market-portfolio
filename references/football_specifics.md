# Football Specifics

축구(soccer) 예측시장 분석에 한정된 가이드.

## 토너먼트별 구조

| 대회 | 노크아웃 형식 | 결승 | 비고 |
|---|---|---|---|
| UEFA Champions League | R16/QF/SF: 2-leg | 단판 (중립지) | away goals 폐지 (2021/22~) |
| UEFA Europa League | 동상 | 단판 | 동상 |
| UEFA Conference League | 동상 | 단판 | 동상 |
| FIFA World Cup | R16~결승: 단판 | 단판 | 연장 + 승부차기 |
| EURO | 동상 | 동상 | 동상 |
| FA Cup, Copa del Rey, DFB Pokal | 단판 | 단판 | 홈/원정 추첨 |

## 룰 체크리스트 (반드시 News Scout이 확인)

- **UEFA away goals rule**: **폐지됨 (2021/22~)** — UCL/EL/ECL 모두. 흔한 실수.
- VAR 적용범위: 대회별 다름
- 연장/승부차기: 토너먼트별 약간 차이
- 카드 누적: 보통 2장 옐로 = 정지, 단 대회별 룰 다름 (UEFA는 대회 종료까지 누적)
- 스쿼드 등록: UCL 25명, 일부 Substitution 추가 인원 (Liste B)

## 휴리스틱: 2-Leg Advance Probability

| 상황 | P(통과) |
|---|---|
| 2골+ 우위, 2차전 홈 | 75-85% |
| 2골+ 우위, 2차전 원정 | 65-75% |
| 1골 우위, 2차전 홈 | 60-70% |
| 1골 우위, 2차전 원정 | 50-60% |
| 1차전 무승부, 2차전 홈 | 55-65% |
| 1차전 무승부, 2차전 원정 | 35-45% |
| 1골 열세, 2차전 홈 | 40-50% |
| 2골 열세, 2차전 홈 | 25-35% |

핵심선수 결장: ±5-10pp.

## 부상 임팩트 가이드

| 결장 선수 | λ 변화 | 토너먼트 P 영향 |
|---|---|---|
| 톱스코어러 | -0.3 ~ -0.4 | -8 ~ -12pp |
| 키 플레이메이커 | -0.2 ~ -0.3 | -6 ~ -10pp |
| 주전 GK | 미세 | -5 ~ -8pp |
| 풀백 1명 | -0.05 | -2 ~ -4pp |
| CB 1명 | 상대 +0.10 | -3 ~ -5pp |
| CB 2명 | 상대 +0.20~0.25 | -8 ~ -12pp |

## News Scout Perplexity 쿼리 템플릿 (축구)

```
"<team> injury list before <opponent> <competition> <date>"
"<team> suspended players <competition> <round>"
"<team> predicted lineup vs <opponent>"
"<team> last 5 matches results form"
"<competition> <round> <year> away goals rule"  ← 룰 확인용
```

권장: `--recency week` 옵션, `sonar-pro` 모델.

## 매치업 분석 표 (Quant Modeler 출력 보조)

| 항목 | 비고 |
|---|---|
| 1차전 결과 | 점수 + 어웨이/홈 |
| 다음 경기장 | 홈/원정 |
| 직전 5경기 | WWLDW 형식 |
| Elo (clubelo.com) | 차이 100 ≈ 64% 우위 |
| H2H 직전 5 | 매치업 보너스 ±5pp |

## 결승 단판 P 디폴트

- 양팀 비슷한 리그 강도 → 50/50
- UEFA 계수 차이 +20 이상 → 60/40 또는 65/35
- 홈 어드밴티지 (중립지면 0) → 0~5pp
- 매치업 H2H 직전 5 → ±5pp

## 데이터 소스 (축구)

| 종류 | 소스 |
|---|---|
| 부상/팀뉴스 | 공식 사이트, BBC Sport, Sky Sports, ESPN, Sports Mole |
| 일정/결과 | UEFA.com, FIFA.com, Wikipedia (대회별 페이지) |
| Elo | clubelo.com (무료, 일일 업데이트) |
| 통계 | fbref.com, transfermarkt, whoscored |
| 시장가 비교 | polymarket.com, smarkets.com (cross-check) |

## 자주 빠지는 함정

1. away goals rule 가정 (폐지됨)
2. UCL/EL 시드 추첨 룰 변경 무시 (2024-25부터 swiss model)
3. 축구 결승은 거의 50/50인데 시장이 명확한 favorite 책정 → value play 가능
4. 1차전 vs 2차전 사이에 부상자 발생하면 시장이 늦게 반영 (2-3시간 lag)
