
# Trading (Research) & (System Architecture) Based on Machine Learning

<div align="center">
    <br>
</div>

> Beta version으로 제공한 Repository에 대한 이론적 기반을 정리하고 이에 근거해 System Architecture를 설계합니다.

<div align="center">
    <br>
</div>

## Research Direction
<div align="center">
    <br>
</div>

> ML 트레이딩 전략을 생성하는 과정에서 필요한 모든 스텝을 연구합니다. 데이터 전처리, 라벨링, 앙상블, 백테스팅, 백테스팅 통계량 등을 연구합니다.
많은 ML 관련 서적에선 '트레이딩'이란 도메인의 관점을 무시하고 기술을 적용하는 경향이 있습니다. ML 모델 자체에 집중하는 연구가 아닌 ML을 트레이딩에 어떻게 적용할 것인지, 어떻게 엔진과 파이프라인을 구성할지 연구합니다.
- 해당 연구는 마르코즈 로페즈 데 프라도의 "Advances in Financial Machine Learning"에 기반합니다.

<div align="center">
    <br>
</div>

## Recommended Reading Order
### Data Analysis
1. [Data Structures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures)
2. [Labeling](https://github.com/jaeaehkim/trading_system_beta/wiki/Labeling)
3. [Sample Weights](https://github.com/jaeaehkim/trading_system_beta/wiki/Sample-Weights)
### Modelling
4. [Ensemble Methods](https://github.com/jaeaehkim/trading_system_beta/wiki/Ensemble-Methods)
5. [Cross-Validataion in Model](https://github.com/jaeaehkim/trading_system_beta/wiki/Cross-Validataion-in-Model)
6. [Feature Importance](https://github.com/jaeaehkim/trading_system_beta/wiki/Feature-Importance)
7. [Hyper-Parameter Tuning with Cross-Validation](https://github.com/jaeaehkim/trading_system_beta/wiki/Hyper-Parameter-Tuning-with-Cross-Validation)
### Backtesting
8. [Bet Sizing](https://github.com/jaeaehkim/trading_system_beta/wiki/Bet-Sizing)
9. [Dangers of Backtesting](https://github.com/jaeaehkim/trading_system_beta/wiki/Dangers-of-Backtesting)
10. [Backtesting through Cross-Validation](https://github.com/jaeaehkim/trading_system_beta/wiki/Backtesting-through-Cross-Validation)
11. [Backtest Statistics](https://github.com/jaeaehkim/trading_system_beta/wiki/Backtest-Statistics)
12. [Machine Learning Asset Allocation](https://github.com/jaeaehkim/trading_system_beta/wiki/Machine-Learning-Asset-Allocation)
### Additional
#### Useful Financial Features
13. [Fractionally Differentiated Features](https://github.com/jaeaehkim/trading_system_beta/wiki/Fractionally-Differentiated-Features)
14. Structural Breaks
15. Entropy Features
16. Microstructural Features
#### Useful Financial Features
17. Understanding Strategy Risk
18. Backtesting on Syntehtic Data
#### High-Performance Computing Recipes
19. Multiprocessing and Vectorization
#### Others
20. [Machine Learning](https://github.com/jaeaehkim/trading_system_beta/wiki/Machine-Learning)
21. [Deep Learning]
22. [Reinforcement Learning](https://github.com/jaeaehkim/trading_system_beta/wiki/Reinforcement-Learning)
23. [CS : Data Structure]
24. [CS : Algorithm]
25. [Linear Algebra](https://github.com/jaeaehkim/trading_system_beta/wiki/Linear-Algebra)
26. [Calculus](https://github.com/jaeaehkim/trading_system_beta/wiki/Calculus)
27. [Optimization](https://github.com/jaeaehkim/trading_system_beta/wiki/Optimization)
28. [Probability and Statistics](https://github.com/jaeaehkim/trading_system_beta/wiki/Probability-and-Statistics)

<div align="center">
    <br>
</div>

## From Research to Production Level
### Insight
- 트레이딩 스타일 개요
- 왜 비트코인만 (Data-momentum) 트레이딩 하는 것으로 충분한가?
- 알트코인 트레이딩의 활용 방법
- Rule-Based vs Machine Learning 시스템의 본질적 차이는 무엇인가?

### System Architecture
- [Architecture Overview](https://github.com/jaeaehkim/trading_system_beta/wiki/Architecture-Overview)
#### Rule-Based System Architecture
- [Rule-Based Simulator System Architecture](https://github.com/jaeaehkim/trading_system_beta/wiki/Rule-Based-Simulator-System-Architecture)
#### ML-Based System Architecture
- [Simulator System Architecture](https://github.com/jaeaehkim/trading_system_beta/wiki/Simulator-System-Architecture)
- [Trader System Architecture](https://github.com/jaeaehkim/trading_system_beta/wiki/Trader-System-Architecture)
- [DB System Architecture](https://github.com/jaeaehkim/trading_system_beta/wiki/DB-System-Architecture)

### Reference
1. [mlops-architecture-guide](https://neptune.ai/blog/mlops-architecture-guide)
2. [How to utilize mlflow in a quant system](https://github.com/jaeaehkim/trading_system_beta/wiki/How-to-utilize-mlflow-in-a-quant-system)