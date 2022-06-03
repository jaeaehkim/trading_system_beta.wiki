# Motivation
- CV의 목적은 Test Data를 최대한 활용하여 ML 모델의 일반적인 오차를 알아내어 과적합을 막는 것이다. K-Fold의 경우 Test Data 구간을 여러 번 돌아가며 평가 데이터의 편중을 막아 과적합을 방지하고 여러 구간을 나누어 병렬적으로 사용하기 때문에 데이터의 분포가 IID해야 하는 특징을 가지고 있다. 
- 금융에서 CV를 적용할 때 어떤 이슈가 있는 지를 연구
# The Goal of Cross-Validation
![image](https://user-images.githubusercontent.com/35058063/171586891-de272881-3f19-4848-b426-700a7915470b.png)
- ML의 목적 : 데이터의 일반 구조를 알아내서 unseen feature를 보고 미래를 예측하고자 함
- Test Data란 부분도 Train을 시킨다면 데이터를 요약하는 능력만 증가할 뿐 예측력은 전혀 없게 됨.
- 데이터가 IID 하다는 전제 하에서 K-Fold는 ML 모델을 일반적으로 검증하기에 좋은 Tool이 됨.
- CV 정확도는 각 Fold 별의 Test Metric으로 계산하고 이때, 1/2를 넘는다면 ML Model이 무엇인가 학습했다고 간주한다.
- ML Model의 CV는 **Hyper Parameter Tuning**으로 사용하고 다른 하나는 Backtesting이다. 
# Why K-Fold CV Fails in Finance
- 모델 개발 관점: IID Process를 따른 Data를 사용하는 경우가 거의 없기 때문
  - [Data Structures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures), [Fractionally Differentiated Features](https://github.com/jaeaehkim/trading_system_beta/wiki/Fractionally-Differentiated-Features)를 통해서 데이터를 IID화 시키려고 '이미' 노력함.
  - CV에선 Test Data가 여러 구간에서 생기면서 시계열 상관성으로 인해 정보가 약간 누출될 수 있는 부분을 방지하고자 Purge, Embargo를 제시함.
- 백테스팅 관점: 백테스트의 목적인 나쁜 모델을 폐기하는 것에 쓰는 것이 아닌 모델 자체를 조정하기 위해 사용하기 때문
## Information Leakage
- ![image](https://user-images.githubusercontent.com/35058063/171589442-6ac39ed2-ce3a-4be4-99d7-1a4550e770bb.png)
  - Information Leakage는 Train 데이터가 Test 데이터에도 등장하는 정보를 포함하는 경우에 발생함. 다만, Train/Test를 물리적으론 정확하게 나누기 때문에 기술적 오류가 아니라면 이런 부분은 발생하지 않음. 다만, 계열 상관 특징에 의해 위와 같이 X_t ~ X_(t+1) , Y_t ~ Y_(t+1)인 경우에 물리적인 index의 마지막이 t까지라면 t+1이 Test로 분류되고 이는 '사실상' Inforamtion Leakage라고 볼 수 있음.
  - ![image](https://user-images.githubusercontent.com/35058063/171589512-7895343f-a150-4790-a142-7fafa38b4c04.png) ![image](https://user-images.githubusercontent.com/35058063/171589547-06302b9c-a5c3-4300-9753-8c92b73b952d.png)
    - ![image](https://user-images.githubusercontent.com/35058063/171589608-edc6d620-531d-4307-878f-3d956bf7a439.png) : X가 무관한 특징이라 하더라도 Expectation 값이 사실상 Y_(t+1)로 수렴하게 되는 현상이 발생하게 됨.
      - ![image](https://user-images.githubusercontent.com/35058063/171595456-6833ad89-25ff-40e0-89d6-c12e485130c7.png) ![image](https://user-images.githubusercontent.com/35058063/171595757-79bfe31b-cc35-4dec-bb87-0ceb550711da.png) ![image](https://user-images.githubusercontent.com/35058063/171595773-3ce0b1da-fc9e-4d48-8a4a-50838a1213f4.png) 
        - Information Leakage로 판단하려면 (Xt,Yt) ~ (X_(t+1), Y_(t+1))이 되어야 하고 한쪽만 맞아서는 충분하지 않다.

# A Solution : Purged K-Fold CV
![image](https://user-images.githubusercontent.com/35058063/171596900-820498f3-c8cc-4a3f-8388-85276590b3ff.png)
- Purging : Train/Test 데이터의 'Label'이 중첩된 경우의 Observation을 모두 제거하는 것
- Embargo : 
## Purging the Trainig Set
![image](https://user-images.githubusercontent.com/35058063/171596126-6bad9cf6-568c-4b85-840b-d9deaf762edd.png)
![image](https://user-images.githubusercontent.com/35058063/171596421-8c1ba137-259d-4443-a39d-8c611d5036fa.png)
![image](https://user-images.githubusercontent.com/35058063/171596448-b2d93672-f347-4972-9bf4-c00f7dd71f5b.png)

## Embargo
![image](https://user-images.githubusercontent.com/35058063/171596997-79c04615-ebef-4ea0-b008-02280a706703.png)

## The Purged K-Fold Class
```python
class PurgedKFold(_BaseKFold):
    def __init__(self, cv_config, tl=None):
        self._cv_config = cv_config
        n_splits = self._cv_config.get('n_splits', 3)
        pctEmbargo = self._cv_config.get('pctEmbargo', 0.)
        if not isinstance(tl, pd.Series):
            raise ValueError('Label Through Dates must be a pd.Series')
        super().__init__(n_splits=n_splits, shuffle=False, random_state=None)
        self.tl = tl
        self.pctEmbargo = pctEmbargo

    def split(self, X, y=None, groups=None):
        if False in X.index == self.tl.index:
            raise ValueError('X and ThruDateValues must have the same index')
        indices = np.arange(X.shape[0])
        mbrg = int(self.pctEmbargo*X.shape[0])
        test_starts = [(i[0], i[-1]+1) for i in np.array_split(indices, self.n_splits)]
        for i, j in test_starts:
            t0 = self.tl.index[i]
            test_indices = indices[i:j]
            maxTlIdx = self.tl.index.searchsorted(self.tl[test_indices].max())
            train_indices = self.tl.index.searchsorted(self.tl[self.tl <= t0].index)
            if maxTlIdx < X.shape[0]:
                train_indices = np.concatenate([train_indices, indices[maxTlIdx+mbrg:]])
            yield train_indices, test_indices
```