# Motivation
- 전략의 특성을 파악하고 비교하기 위한 용도
- Backtesting 모듈을 구현할 때 아래 Stat을 계산하기 위한 정보를 logging하는게 중요
# General Characteristics
- **Time Range**
  - 시작 날짜와 종료 날짜의 길이
- **Average AUM**
  - 운용 중인 자산의 평균 달러 가치. 매수,매도 포지션의 달러 가치를 양의 실수로 간주.
- **Capacity**
  - 전략의 용량은 목표하는 퍼포먼스를 성취할 수 있는 최대 AUM으로 측정. 최소AUM ~ 최대AUM 까지 성능이 저하됨.
- **Leverage**
  - 평균 AUM과 평균 달러 포지션의 크기의 비율을 계산
- **Maximum Dollar Position Size**
  - 특정 포인트에서 최대 달러 포지션 크기를 계산함으로써 평균 AUM 대비 얼마나 튀는지 확인
- **Ratio of Longs** 
  - 베팅 중 매수 포지션의 비율을 보여줌. 시장 중립적 전략인 Long-Short은 이상적으로 0.5에 가깝다.
- **Frequency of Bets**
  - Backtest 내에서 연간 베팅 개수를 의미함. 연속적으로 같은 방향의 베팅은 하나의 베팅으로 간주한다. 베팅은 포지션의 위치가 사라지거나 뒤집힐 때 끝난다.
  - 포지션의 개수 >= 베팅의 개수
- **Average Holding Period**
  - 베팅이 유지되는 일 수의 평균, 고빈도 전략은 '초'단위, 저빈도 전략은 몇 달 ~ 몇 년.
- **Annualized Turnover**
  - 연간 거래된 평균 달러량과 평균 연간 AUM의 비율로 측정. 낮은 베팅에도 포지션 튜닝으로 인해서 높은 거래량이 가능함. 극단적으로 횟수는 적으나 최대 매수, 최대 매도가 반복되는 경우 높은 거래량을 보인다.
- **Correlation to Underlying**
  - 전략의 수익률과 기저 투자 상품 수익률과의 상관관계. 양,음으로 너무 크게 나오는 경우는 해당 상품을 홀딩하는 것과 다름 없기에.
# Performance
- **PnL**
- **PnL from Long Positions**
- **Annualized Rate of Return**
- **Hit Ratio**
- **Average Return from Hits**
- **Average Return from Misses**
- **Time-Weighted Rate of Return**
- **Returns Concentration**
- **Drawdown and Time under Water**
# Implementation Shortfall
- **Broker Fees per Turnover**
- **Average Slippage per Turnover**
- **Dollar Performance per Turnover**
- **Return on Execution Costs**
# Efficiency
- **The Sharpe Ratio**
- **The Probabilistic Sharpe Ratio**
- **The Deflated Sharpe Ratio**
- **Annualized Sharpe Ratio**
- **Informatio Ratio**
# Classification Scores
- **Accuracy**
- **Precision**
- **Recall**
- **F1**
- **Negative log-loss**