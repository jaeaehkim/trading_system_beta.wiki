# Motivation
- 잘못된 절차 : 특정 Data 선택 > ML 알고리즘 fitting > backtest 해당 loop 반복
  - 동일한 데이터에 대해 지속적으로 테스트를 반복하는 것은 잘못된 발견으로 귀결 가능성 높음. 거짓 투자 전략을 발견하는데는 20번 정도의 반복이면 가능.
# The Importance of Feature Importance
- Backtest는 매우 쉽게 과적화 될 수 있다. 이 사실을 첫 번째로 인지해야 함
- [Cross Validation](https://github.com/jaeaehkim/trading_system_beta/wiki/Cross-Validataion-in-Model)으로 모델을 fitting한 후 해당 모델의 metric을 보고 어떤 Feature에 의해서 모델의 metric이 좋은 성과를 냈는지를 판단해야 함. Feature에 대해 연구하고 Importance를 정량화 하여 최종적으로 선택하는 과정이 Research
- 지도학습 모델들의 Feature를 연구하는 순간 black box가 아니게 된다. 머신러닝의 핵심은 학습하는 과정에서 지정해줘야 할 수많은 프로세스를 **자동**으로 처리한다는 점.
  - Lopez의 비유 : 사냥꾼들은 자신의 사냥개가 잡아온 모든 것을 먹지 않는다.
- Research
  - Q1) 해당 Feature가 늘 중요한가? 특정 환경에서만 중요한가?
  - Q2) 시간에 따라 Feature의 중요성을 다르게 하는 것은 무엇인가? 
  - Q3) 상황 변화(regime)을 예측할 수 있는가?
  - Q4) 중요하다고 결론낸 Feature가 다른 금융 상품에서도 중요한가?
  - Q5) 다른 자산 부류와도 관련이 있는가?
  - Q6) 모든 금융상품에 있어서 가장 공통적으로 관련있는 Feature는 무엇인가?
# Feature Importance with Substitution Effects
- **Feature Importance**를 해석할 때 주의해야 할 점은 **Substitution Effects**이다. 이는 통계에서 **다중공선성(Multi-collinearity)**과 철학적으론 동일하다. 
- 방법론들은 **Substitution Effects**에 영향을 받아서 **실제로 받아야 할 중요성 보다 낮게 나타날 수** 있다. 즉, **결합 효과**를 고려한 Feature Importance 방법론이 있고 개별 단위로 **Feature Importance**를 계산하면 **대체 효과**에 관해선 영향 받지 않으나 **결합 효과**를 고려하지 못한다는 단점이 있다. 2가지 카테고리의 방법론을 **Ensemble**해서 쓰는 것이 좋음.
- 위의 방법은 **Quant Researcher**들이 만들어낸 다양한 Feature 중에서 noise가 아닌 **Feature Selection**을 하는 방식이다. 여기서 **PCA(Principal Component Analysis)** 같은 방법을 사용하면 차원을 재조합하고 주요 특징으로만 Feature를 만들어내서 사용할 수도 있다. 다만, 이 방법은 선형 조합된 주요 특징들은 도메인이 반영되지 않은 수치 자체로만 최적화 되는 경향이 강하기 때문에 **PCA**를 통해 나온 요약 결과를 검증하는 **Tool**로 사용하는 것이 좋을 것으로 보임.
- Importance를 정량적으로 계산할 때 데이터를 어떻게 활용하느냐에 따라 In-sample(IS) 방식과 Out-of-sample(OS) 방식이 있는데 여러 용어가 혼용되는 경향이 있어 정리
  - Explanatory 방식 (In-Sample)
    - 설명(Explanation), Train data, 표본내 성능 검증(in-sample testing), explanatory-importance, explanatory-regression analysis
  - Predictve 방식 (Out-of-Sample)
    - 예측(Prediction), Test data, 표본외 성능 검증(out-of-sample testing), predictive-importance, predictive-regression analysis
## MDI (Mean Decrease Impurity)
### MDI에 대한 설명
![image](https://user-images.githubusercontent.com/35058063/171800439-51e0a780-b132-405b-963f-eb75d20ea04b.png)
- ![image](https://user-images.githubusercontent.com/35058063/171798291-60978905-c679-4528-8062-2fbd6ff7b975.png)
  - 다른 이름으로는 **Gini Importance** 라고도 불린다. 위의 식은 **Gini Impurity** 라고 불리며 Decision-Tree 모델에서 각 노드의 Impurity를 낮추기 위해 최적화 작업이 진행된다. 위의 식을 직관적으로 해석하면 각 Class에 Sample이 골고루 분포되어 있을수록 Impurity는 높아지고 한 방향에 치우칠 수록 낮아진다. (순도, homogeneity 증가)
- ![image](https://user-images.githubusercontent.com/35058063/171799408-85fd8d1f-bbfe-4090-b978-d68ca4393d72.png)
  - Tree 모델은 Node를 계속 타고 내려가는 구조이고 각 Node의 Importance도 계산할 수 있다. w_j는 전체 샘플 수에 대한 노드 C_j에 해당하는 샘플 수의 비율로 계산할 수 있고 j_left, j_right는 c_j 다음에서 갈라지는 두 node를 의미한다. node importanc 값이 클수록 해당 노드에서 Impurity가 크게 감소했다는 것을 의미한다.
- ![image](https://user-images.githubusercontent.com/35058063/171800362-35e7c571-26f7-42c3-81f3-94f7e32cfe91.png) ![image](https://user-images.githubusercontent.com/35058063/171800380-28041416-6c54-41e1-96b6-361b1f77121f.png)
  - 각 feature의 계산은 Node Importance를 기반으로 중요도를 나타낼 수 있고, 2번째 식은 normalize한 것이다
  - Question) Split하는 Feature의 Order에 따라 Importance 계산 값이 달라질 것 같은데 DecisionTree model은 어떤 식으로 해결하는가? 
    - 추측) 첫 node 마다 impurity를 가장 낮게 해주는 주요 feature부터 계산하는 식으로 ordering을 진행할 것으로 예상
### MDI 특징
- Random Forest, Decision-Tree 모델에 특화되어 있어 Feature Importance 계산 시에 model dependency가 존재. (Tree 기반 아닌 모델에서 사용 X) [Louppe, 2013](https://proceedings.neurips.cc/paper/2013/file/e3796ae838835da0b6f6ea37bcf8bcb7-Paper.pdf)
   - **Model Specific**
- 특정 Feature에 Bias를 갖을 수 있어서 다른 특징을 무시하는 Mask Effect 발생할 수 있음. [Storbl, 2007](https://pubmed.ncbi.nlm.nih.gov/17254353/)
- 표본 내 성능 검증이므로 예측력이 없는 Feature도 중요도를 갖는 것처럼 나옴.
- 중요도는 0~1의 값을 갖는 수학적으로 좋은 특성을 지님.
- 대체효과에 의해서 동일한 두 가지 특징이 있는 경우 실질 중요도 보다 절반으로 감소됨.

```python
def featImpMDI(fit, featNames):
    # feat importance based on IS mean impurity reduction
    df0 = {i: tree.feature_importances_ for i, tree in enumerate(fit.estimators_)}
    df0 = pd.DataFrame.from_dict(df0, orient='index')
    df0.columns = featNames
    df0 = df0.replace(0, np.nan) # because max_features = 1
    imp = pd.concat({'mean': df0.mean(), 'std': df0.std() * df0.shape[0] ** -0.5}, axis=1)
    imp /= imp['mean'].sum()
    return 
```
## Mean Decrease Accuracy
### MDA에 대한 설명
- Permutation Feature Importance 
### MDA 특징
```python
def featImpMDA(clf, X, y, cv, sample_weight, t1, pctEmbargo, scoring='neg_log_loss'):
    # feat importance based on OOS score reduction
    if scoring not in ['neg_log_loss', 'accuracy']:
        raise ValueError('wrong scoring method')
    from sklearn.metrics import log_loss, accuracy_score
    cvGen = PurgedKFold(n_splits=cv, t1=t1, pctEmbargo=pctEmbargo)
    scr0, scr1 = pd.Series(), pd.DataFrame(columns=X.columns)
    for i, (train, test) in enumerate(cvGen.split(X=X)):
        X0, y0, w0 = X.iloc[train, :], y.iloc[train], sample_weight.iloc[train]
        X1, y1, w1 = X.iloc[test, :], y.iloc[test], sample_weight.iloc[test]
        fit = clf.fit(X=X0, y=y0, sample_weight=w0.values)
        if scoring == 'neg_log_loss':
            prob = fit.predict_proba(X1)
            scr0.loc[i] = -log_loss(y1, prob, sample_weight=w1.values, labels=clf.classes_)
        else:
            pred = fit.predict(X1)
            scr0.loc[i] = accuracy_score(y1, pred, sample_weight=w1.values)
        
        for j in X.columns:
            X1_ = X1.copy(deep=True)
            np.random.shuffle(X1_[j].values) # permutation of a single column
            if scoring == 'neg_log_loss':
                prob = fit.predict_proba(X1_)
                scr1.loc[i, j] = -log_loss(y1, prob, sample_weight=w1.values, labels=clf.classes_)
            else:
                pred = fit.predict(X1_)
                scr1.loc[i, j] = accuracy_score(y1, pred, sample_weight=w1.values)
    
    imp = (-scr1).add(scr0, axis=0)
    if scoring == 'neg_log_loss':
        imp = imp / -scr1
    else:
        imp = imp / (1.0 - scr1)
    
    imp = pd.concat({'mean': imp.mean(), 'std': imp.std() * imp.shape[0] ** -0.5}, axis=1)
    return imp, scr0.mean()
```
# Feature Importance without Substitution Effects
## Single Feature Importance
## Orthogonal Features
# Paralleized VS. Stacked Feature Importance

