# Motivation
- 협의적 : 역사적 시뮬레이션 , 광의적 : (과거에 발생하지 않았던) 시나리오 시뮬레이션
   - **시나리오 시뮬레이션을 통해서 과거 Path 한 개에 bias되지 않고 stress test를 진행할 수 있게 됨.**
- 현재는 역사적 시뮬레이션이 Backtesting의 동의어처럼 되어버림. Walk-Forward 방식과 CPCV 방식을 아래에 소개함.
# The Walk-Forward Method
![image](https://user-images.githubusercontent.com/35058063/172743580-4e25a681-c741-48f9-84ac-1615916f0ad5.png)
- **Concept** : '과거에 이 전략을 사용했더라면 어떻게 됐을까?'에 대한 역사적 시뮬레이션
  - Train 하는 기간을 어떻게 잡을 것이냐에 따라 약간의 Variation을 줄 수 있음.
- **Walk-Forward**를 실행하는 과정에서도 정교하게 실행하려 한다면 data source knowledge / market microstructure / risk-management / performance measurement 등 모두 고려해야 한다. 물론, 실행하는 전략에 따라서 각 부분의 강약 조절을 할 수 있다.
   - **장점** 
      - 명백한 역사적 해석을 갖고 있으므로 시뮬레이션 거래를 통해 일치시킴. -> **Production Level에서 Monitoring할 때 주요함**
      - Purge가 적절히 구현된다면 information leakage가 없는 것이 보장된다. 또한, embargo는 필요없다. 훈련 집합이 항상 테스트 집합 이전이기에 (참고 : [Cross Validation in Model](https://github.com/jaeaehkim/trading_system_beta/wiki/Cross-Validataion-in-Model))
   - **단점**
     - 단일 시나리오 테스트가 되어버리고 이는 쉽게 과적합 가능
     - WF는 미래의 성능을 나타내려고 표현하기 때문에 특정 Data Point Sequence에 편향될 수 있음
        - 역사도 몇가지 결정적 선택들로 인해 **Data Sequence**가 바뀔 수 있는데 이 부분에 대한 것을 하나로만 편향되게 결과를 뽑고 이 중에서 좋은 것을 뽑기 때문에 미래의 여러 상황에 대한 **Stress test**가 매우 부족함. **Walk-Backward test** 같은 것을 할 때 더 좋은 성능이 나오지 않는다면 과적합의 증거가 됨.
     - 초기 결정은 전체 표본 중 더 작은 부분에서 학습되어 이뤄졌다는 점. 특히, 첫 포인트를 fix하면서 train 하는 경우는 전략 결정의 절반을 전체 기간의 절반 이하의 데이터로만 학습하고 진행하게 됨. 물론 위의 그림처럼 모든 구간에서 학습량을 일정하게 하는 방법도 있으나 이 부분은 많은 양을 학습하지 않는다는 단점이 존재.

# The Corss Validation Method
- 투자자가 원하는 것은 08년, 닷컴 버블, 긴축 발작, 15~16년 중국 주식 요동과 같은 전례 없는 스트레스 시나리오에 직면했을 때 투자 전략의 성능을 알고 싶음
  - Simple CV Method
    - 관측 값을 두 가지 집합으로 나누어 2009년~2017년의 데이터로 Train하고 08년에 대해 Test 하는 방식
    - **이 방법은 역사적으로 정확하지 않다.** 이 방법의 목표는 역사적 정확도가 아닌 08년도의 내용을 모르는 전략이 08년도와 같은 Stress test를 해보는 것에 있다.
  - 장점
    - CV는 k개의 대체 시나리오를 테스트하고 하나만 과거 sequence에 해당
    - 모든 결정은 동일한 크기의 집합에 대해 이뤄진다. 훈련하는 정보의 양이 동일.
    - 가장 긴 OOS 시뮬레이션을 얻을 수 있다. Walk-Forward 대비해 warm-up 부분이 없기 때문.
  - 단점
    - Walk-Forward처럼 단일 Backtesting 경로가 시뮬레이션된다. (역사적이진 않지만 관측별로 오직 하나의 예측만 생성됨)
    - 명확한 역사적 해석을 하지는 못한다.
    - Purge/Embargo를 하지 않으면 inforamtion leakage가 발생할 수 있다.
# The Combinatorial Purged Cross-Validation(CPCV) Method
- Walk-Forward와 (Simple) Cross-Validation 
## Combinatorial Splits
## The CPCV Backtesting Algorithm
## A Few Examples
# How Combinatorial Purged Cross-Validation Addresses Backtest Overfitting