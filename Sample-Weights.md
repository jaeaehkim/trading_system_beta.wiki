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
- **sol(1) : 베팅 가능한 horizon을 제한하는 방법**
    - ![4 2_3](https://user-images.githubusercontent.com/35058063/167588040-9c4af47a-9745-4498-b070-b51c7455ec9b.PNG) ![4 2_4](https://user-images.githubusercontent.com/35058063/167588049-2044030f-ed5b-46f0-bb66-19c64fe8823a.PNG)
    - 중첩만을 위해 일부 train data를 제거한다는 것은 간단하지만 이전의 데이터에 관한 심도 깊은 전처리 작업들에 큰 해를 끼치므로 좋은 방법은 아님.
- **sol(2) : 평균 고유성(average uniqueness) 활용**
    - train data의 모든 row를 활용해서 model에 넣어주는 것이 아니라 average uniqueness를 계산하여 해당 비율만큼 sampling 하여 중첩 효과를 줄이는 방식
- **sol(3) : 순차적 부트스트랩(sequential bootstrap) 활용**
    - train data의 row를 sampling할 때 순차적으로 진행하며 1회 진행할 때마다 나머지 row들에 대한 추출 확률분포를 변경해가면서 다음 추출을 이어나가는 방식.
# Number of Concurrent Labels
## Concept
- 공존(Concurrent)의 정의 : 두 개의 label이 하나의 중첩 수익률을 가지는 경우를 의미함. 위에서 설명했든 시간 구간이 완벽하게 동일하진 않아도 되고 중첩하기만 하면 공존한다고 표현.
  - ![4 3_1](https://user-images.githubusercontent.com/35058063/167754594-5d37695b-bcb0-4e09-9c11-2b4cb1e4d8f0.PNG) ![4 3_2](https://user-images.githubusercontent.com/35058063/167754596-72b9eff2-1ab5-4f1f-abf5-ada701ae27f5.PNG)
- 공존(Concurrent)의 수식 표현
   - ![4 3_3](https://user-images.githubusercontent.com/35058063/167755182-6929b993-0c2d-4a00-8dd1-737d39eca864.PNG)
   - ![4 3_4](https://user-images.githubusercontent.com/35058063/167755185-50db5d3b-0584-4595-8887-a10e259e72f2.PNG)
   - ![4 3_5](https://user-images.githubusercontent.com/35058063/167755187-2ad443c4-0662-40f8-a2c3-132927c3a5bf.PNG)
   - ![4 3_6](https://user-images.githubusercontent.com/35058063/167755180-c7533755-0db2-47f3-8d11-39f3d8d8eab1.PNG)
     - t는 시간 포인트를 의미하고 i는 레이블(train data의 row)의 넘버링을 의미한다. t와i를 구별하여 생각하는 것이 중요.
     - {1_(t,i)}_i라는 이진 **행렬**을 구성하고 벡터 1_(t,i)는 [t_(i,0) , t_(i,1)]과 [t-1, t]가 중첩하는 경우에는 해당 i th 이진 행 값에 1을 부여하고 중첩하지 않으면 0을 부여한다. 벡터 값을 설정하는 경우엔 i가 고정되어 있고 t가 1-T까지 변하면서 체크
     - 위의 작업을 하고 나면 I개의 벡터가 만들어지고 이것을 활용해 '공존 레이블 개수(the number of labels concurrent)'를 다음과 같이 정의
     - ![4 3_7](https://user-images.githubusercontent.com/35058063/167756947-a68ffa38-7108-4a23-b3e9-5c91d242eb83.PNG)
## Code 
```python
def mpNumCoEvents(priceIdx, tl, molecule):
    """
    refer to the explanation on Snippet 4.1
    :param priceIdx:
    :param tl: time limit
    :param molecule: events.index if numThreads=1 or subset otherwise
    :return: compute c_t for t in price.index
    """

    tl = tl.fillna(priceIdx[-1])
    tl = tl[tl >= molecule[0]]
    tl = tl.loc[:tl[molecule].max()]

    iloc = priceIdx.searchsorted(np.array([tl.index[0], tl.max()]))
    count = pd.Series(0, index=priceIdx[iloc[0]:iloc[1]+1])
    for tIn, tOut in tl.iteritems():
        count.loc[tIn:tOut] += 1

    return count.loc[molecule[0]:tl[molecule].max()]
```
# Average Uniqueness of a Label
# Bagging Classifiers and Uniqueness
## Sequential Bootstrap
## Implementation of Sequential Bootstrap
# Return Attribution
# Time Decay
# Class Weights
