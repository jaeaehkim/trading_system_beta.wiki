# Motivation
- [Data Structures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures), [Labeling](https://github.com/jaeaehkim/trading_system_beta/wiki/Labeling), [Sample Weights](https://github.com/jaeaehkim/trading_system_beta/wiki/Sample-Weights)를 통해서 Financial Raw Data를 어떻게 가공하여 정보를 살리면서 IID화 시켜 ML 모델이 학습 할 수 있는 기본적인 토대를 만들 것인가 부터(Data Structures) 시작해서 그 토대를 바탕으로 좋은 정답지를 만들 것인지(Labeling) 이를 ML 모델에 넣기 직전에 발생하는 문제점인 중첩성 문제를 어떻게 해결할 수 있는지를 고민한다. 특히, Bagging의 Weak model에게 줄 Bootstrap Sampling을 질 좋게 만드는 것에 관한 이야기다. 
- 이번엔 모델에 관한 직접적인 얘기를 하지만 개별 모델에 관한 이야기 보다는 Ensemble Methods에 관한 이야기다. 모델 파트에서 개별 모델보다 중요한 것은 Ensemble에 대한 이해이다. 하나의 예제인 Random Forest에 대해선 sklearn에 나오는 다양한 파라미터에 대한 이해를 높이면서 응용력을 높이는 것이 중요하다고 보인다. 근본적인 부분을 다져놓으면 다른 모델로 확장할 때 올바른 방향으로 작업할 수 있기 때문이다. 
# The Three Sources of Errors
## Mathematical Expression of ML Model
- 수식 
- 머신러닝 모델의 오류의 원인은 크게 3가지이다. 오류의 원인을 정확하게 안다는 것의 의미는 이를 줄이는 것을 목표함수로 잡을 때 좋은 모델을 만들 수 있다는 것이다. 
  - 편향(Bias) 
    - 편향이란 "실제 값과 추정 값의 차이의 평균"을 의미한다. (데이터 집단을 어떻게 정의하느냐에 따라 바이어스란 것이 다양하게 표현될 수 있을 것) 편향이 크면 "과소적합(Underfitting) 이슈가 발생한다.
  - 분산(Variance)
    - 수식을 통해 보면 이 부분은 "훈련 데이터의 변화에 대한 민감도"를 의미한다. 즉, 훈련 데이터의 안정성이 ML Model을 학습시키는데 굉장히 중요하다는 것을 의미함. (이를 만들기 위한 노력 : [Data Structures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures), [Labeling](https://github.com/jaeaehkim/trading_system_beta/wiki/Labeling), [Sample Weights])
    - 분산이 작으면 "일반적인 패턴"을 모델링하지만 분산이 크면 신호를 잡음으로 오판하게 되어 과적합(Overfitting) 이슈가 발생한다.
  - 잡음(Noise)
    - 예측하지 못한 변수나 측정 오류로 더이상 줄일 수 없는 오류
    - (*) 더이상 줄일 수 없다는 것이 위의 수식에서 사용된 변수 x_i외의 것에서 나온 경우를 말한다. 대부분의 복잡한 문제는 우리가 가지고 있는 데이터(변수) 외의 다른 변수로 인해 시장이 움직일 때가 있는데 이런 오류는 필연적으로 발생할 수 밖에 없음을 인지해야 한다. 이를 위해 극단적인 상황에 대한 보수적인 리스크 관리는 필수적인 것이다. AI는 정량화를 통한 자동화를 도와주는 것이지 모든 것을 해결하지 못한다. 어디까지 해결할 수 있고 어디까지 해결하지 못하는지를 구분하는 것이 매우 중요하다.
- Ensemble 기법을 활용하면 많은 Weak Model을 만들고 이를 Aggregation하면서 편향 또는 분산을 축소하여 더 좋은 성능을 내게 만드는 것이 핵심 원리이다.
# Bootstrap Aggregation
## Variance Reduction
## Improved Accuracy
## Observation Redundancy
# Random Forest
# Boosting
# Bagging vs Boosting
# Bagging For Scalability