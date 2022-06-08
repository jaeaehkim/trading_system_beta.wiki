# Motivation
- 대부분의 Quant Researcher들은 Backtest를 Research Tool로 생각하는데 이것은 잘못되었다.
- Backtest를 여러 번 실행하게 되면 선택 편향의 결과로 대부분 결함을 갖게 됨. ([Bailey, Borwein, Lopez and Zhu, 2014](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2308659))
# Mission Impossible : The Flawless Backtest
## Backtest?
- **협의적 관점 : 역사적 시뮬레이션**
  - **의미** : 어떤 전략이 과거 시점 구간의 데이터에 적용됐더라면 어떤 성능을 나타냈을까? -> 실험(Experiment)이 아닌 가설(Hypothesis)
     - 실험 : **환경 변수를 통제**한 후 실험을 **반복**해 정밀한 **원인-결과 관계를 추론**하는 것
     - 실험이 아닌 가설은 어떤 것도 (실증적) 증명을 할 수 없다.
  - **필요성** : 베팅 크기 / 거래량 / 비용에 대한 복원력 / 시나리오에 대한 행동 측면에서의 **무결성 검사(sanity check)**
## Seven Sins of Quantitative Investing (Luo et al. 2014)
1. **Survivorship bias**
    - 투자 univers를 현재 것 기준으로 사용하여 상폐,파산 증권에 대한 정보 미반영
2. **Look-ahead bias**
    - 현 시점에서 공개되지 않은 정보를 그 시점에서 활용할 수 있었던 것처럼 실행. point in time 으로 데이터 filling
3. **Storytelling**
    - 특정 랜덤 패턴 정당화
4. **Data minig and data snooping**
    - 모델을 테스트 집합에서 훈련 혹은 리서처가 여러 번 미래 정보를 확인한 것을 자신도 모르게 모델에 반영
5. **Transaction costs**
    - 거래비용 시뮬레이션을 정밀하게 구현하는 것은 어려우나 거래비용을 단순하게라도 반영하지 않으면 알파가 있는 것처럼 착각하게 됨.
6. **Outliers**
    - 소수의 극단적 관측값을 염두에 두고 전략 수립
7. **Shorting**
    - 매도 포지션 취하는 경우에 1)대출 비용, 2)가용 대출금과 재고, 상대적 수요에 종속되어 있는데 이를 반영하기가 쉽지 않음
## Even if your Backtest is flawless, It is probably wrong
- 위의 seven sins를 이미 알고 있고 이를 피하려고 노력했어도 아마 잘못 됐을 가능성이 높다.
# Backtesting is not a Research Tool
# A Few General Recommendations
# Strategy Selection