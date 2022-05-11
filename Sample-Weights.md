# Motivation
- 많은 머신러닝 문헌은 데이터가 IID 라는 가정하에서 진행하는데 사용하는 데이터를 보면 이런 가정은 비현실적
- 위의 문제를 해결하기 위해서 [Data Structures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures), [Labeling](https://github.com/jaeaehkim/trading_system_beta/wiki/Labeling) 을 통해 해결하고자 했음
## issue
  - [Labeling](https://github.com/jaeaehkim/trading_system_beta/wiki/Labeling) 에서 제안하 Triple Barrier를 활용학 되면 Overlapping outcomes 문제가 발생하게 됨

  - i와 j 두 개의 구간에서 각각 feature(X), label(y)이 있다고 가정. 
     - ![4 2_1](https://user-images.githubusercontent.com/35058063/167586735-1e5dce41-27b6-4c3f-bb79-dadf28020f68.PNG)
     - ![4 2_2](https://user-images.githubusercontent.com/35058063/167587212-5a61382e-3f62-46f7-8ed6-16dda04bdcce.PNG)
     - 위와 같은 조건에선 y_i, y_j는위의 return에 종속되게 됨. 즉 y_i가 i={1... I} 까지 있을 때 연속 결과에서 중첩이 지속적으로 발생할 수 있다는 얘기이고 이는 데이터가 IID와 멀어진다는 것을 얘기함.
          - 엄밀하게는 하나의 중첩만 있어도 IID가 아님.
## solution
1. sol(1) : 베팅 가능한 horizon을 제한하는 방법
    - ![4 2_3](https://user-images.githubusercontent.com/35058063/167588040-9c4af47a-9745-4498-b070-b51c7455ec9b.PNG) ![4 2_4](https://user-images.githubusercontent.com/35058063/167588049-2044030f-ed5b-46f0-bb66-19c64fe8823a.PNG)
    - 중첩만을 위해 일부 train data를 제거한다는 것은 간단하지만 이전의 데이터에 관한 심도 깊은 전처리 작업들에 큰 해를 끼치므로 좋은 방법은 아님.

2. sol(2) : 평균 고유성(average uniqueness) 활용
    - 각 trad
3. sol(3) : 순차적 부트스트랩(sequential bootstrap) 활용

# Number of Concurrent Labels
# Average Uniqueness of a Label
# Bagging Classifiers and Uniqueness
## Sequential Bootstrap
## Implementation of Sequential Bootstrap
# Return Attribution
# Time Decay
# Class Weights
