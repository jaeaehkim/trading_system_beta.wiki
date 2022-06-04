# Motivation
- Train data에 대해 [Feature Selection](https://github.com/jaeaehkim/trading_system_beta/wiki/Feature-Importance)을 마치고 난 뒤에 Hyper Parameter Tuning은 필수적인 과정이다.
- Feature가 정해지고 난 뒤  Model의 HP를 정하기 위해 CV를 통해 Metric(Score function)을 최대화 하는 Parameter로 최종 결정 짓는다. 이전에 모델을 과적합 시키지 않기 위한 많은 고민을 했으므로 HP Tuning 작업에선 최대 성능의 모델을 선택하면 된다.
- Search 방법론을 배울텐데 이것이 Meta-Label로 여러 ML 모델 혹은 Rule-based 모델로 확장되면 각 파트에 계속 적용할 수 있게 된다.
# Grid Search Cross Validation
- Grid Search는 완전 탐색에 가깝
# Randomized Search Cross Validation
## Log Uniform Distribution
# Scoring and Hyper Parameter Tuning
# Application to Quant System