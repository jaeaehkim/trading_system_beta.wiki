# 학습의 분류
![image](https://user-images.githubusercontent.com/35058063/171095688-1afad35d-3a9e-4c6f-9afb-2adf5a7f6bde.png)
- **Machine Learning (기계학습)**
  - 기계에 무언가를 배우게 하는 것
- Supervised Learning(지도학습)
  - 훈련 데이터(Training Data)로부터 하나의 함수를 유추해내기 위한 기계 학습의 한 방법
    - 하나의 함수를 유추해내기 위해 정답지(Label)가 존재해야 함.
    - 함수의 유효성을 검증하기 위해 테스트 데이터(Test Data)가 존재하는 것이 관습적.
  - 훈련 데이터는 Raw Input이 될 수도 있고 Raw Input을 가공한 데이터 -> Feature 데이터로 구성할 수도 있음
  - 신경망 학습(or 딥러닝)과 기존의 통계적 머신러닝(Logistic, Decision Tree, Random Forest, SVM etc)의 본질적인 차이는 Layer를 쌓아서 다층적 구조를 만들어 **더 동적인 패턴**을 발견할 수 있느냐 여부
    - 하지만 일반적으로는 Raw Input만으로도 feature를 자동으로 추출하는 학습 방식이라고도 말하나 이는 엄밀히는 **설계의 차이**에 가까움
- **Unsupervised Learning(비지도학습)**
  - 훈련 데이터까진 지도학습과 동일하나 정답지(Label)이 없이 학습하는 방법론
  - 주로, 데이터가 어떻게 구성되어 있는 지(특징,구조)에 관한 문제를 품
    - ex) 클러스터링, PCA 
- **Reinforcement Learning(강화학습)**
  - 순차적 의사결정 문제에서 누적보상을 최대화 하기 위해 시행착오를 통해 행동을 교정하는 학습 과정
    - 순차적 의사결정 문제를 푸는 것을 전제로 하기 때문에 '퀀트'와도 잘 맞는다.
    - 특히, 전제가 순차적 의사결정이기 때문에 non iid여도 상관없다. ML은 iid여야 하기 때문에 다음과 같은 복잡한 절차가 필요 [DataStructures](https://github.com/jaeaehkim/trading_system_beta/wiki/Data-Structures)

# 강화학습의 구조
![image](https://user-images.githubusercontent.com/35058063/171097920-66cc74a4-e16a-44a0-87e5-296ba81b34be.png)
- Architecture
  - Agent : 강화학습의 주체
  - Environment : Agent를 제외한 모든 요소
  - Flow : Agent는 action을 하고 action에 대한 반응을 Environment에서 제공함. State & Reward를 Agent는 응답 받음. 해당 Loop를 일정 주기(time step)로 반복함. 이런 trial & error를 반복하여 정답지(Label, 어떻게)가 없이 최적의 action을 할 수 있는 Agent가 될 때까지 반복. 
     - Reward 개념과 지도학습의 Label 데이터 개념은 구별됨.
- vs 지도학습
  - 보상(Reward) 개념 자체가 sparse(희소) & delay(지연) 될 수 있다는 것 자체에서 지도학습의 Label 데이터를 통한 학습과 본질적으로 다르게 만듦.
    - 지도학습에선 훈련데이터와 Label 데이터 간의 관계를 '직접 & 바로' 함수로 표현하기 때문
    - 강화학습에선 action에 시간의 흐름에 따른 고려 자체도 학습의 대상 안에 들어간다고 볼 수 있음
  - Quant 관점
    - 1. 지도학습을 통해 여러 전처리 작업(for iid)을 하는 과정과 리서치를 통한 feature 생성하는 Factory를 만드는 퀀트 시스템
    - 2. 강화학습을 통해 feature(사전지식) 없이 철저한 trial & error를 통한 다수의 agent를 보유한 퀀트 시스템
    - **무조건 한쪽이 좋다고 말할 수 없고 서로가 구조적으로 다르기에 다른 패턴을 찾아낼 가능성은 높다고 보기 때문에 퀀트 시스템 자체도 Ensemble하여야 함.**

# MDP (Markov Decision Process)
## Markov Property
- 마르코프 성질
- ![image](https://user-images.githubusercontent.com/35058063/171100779-32af7979-89aa-4513-bc56-a02369b4c5d1.png)

## MP (Markov Process)
![image](https://user-images.githubusercontent.com/35058063/171100935-3cabd737-8047-4bf4-b343-7467a6da598f.png)

## MRP (Markov Reward Process)
![image](https://user-images.githubusercontent.com/35058063/171100978-cda4dfd9-7fa1-4364-b722-cddc1f32ef43.png)
![image](https://user-images.githubusercontent.com/35058063/171101035-64d26897-58a0-4f7b-a255-58d5602f13d2.png)
![image](https://user-images.githubusercontent.com/35058063/171101069-f0f9bc30-d746-485b-b7e8-948f89a037e7.png)

## MDP (Markov Decision Process)
![image](https://user-images.githubusercontent.com/35058063/171101203-712028ec-cbdd-4c44-a78e-696e0124ff90.png)
![image](https://user-images.githubusercontent.com/35058063/171101230-8364b5bd-6ae6-4ceb-87e9-bbb4ed03d0fb.png)
![image](https://user-images.githubusercontent.com/35058063/171101284-00b09daa-38da-4f8e-97ea-9dd04931689d.png)
![image](https://user-images.githubusercontent.com/35058063/171101300-6f61c1bc-a81f-484d-b11f-8dba80226d7e.png)

## For What

# Bellman Equation (MDP)

## Bellman Expectation Equation
![image](https://user-images.githubusercontent.com/35058063/171103513-7413ea98-fc7a-49e4-8bc2-00c2af03a9bd.png)
![image](https://user-images.githubusercontent.com/35058063/171103519-f541ac3c-a6ed-49b9-9307-d688c6a13e4c.png)
![image](https://user-images.githubusercontent.com/35058063/171103551-0f52138c-fe39-459b-a3f6-6754530826cf.png)
![image](https://user-images.githubusercontent.com/35058063/171103566-97f736db-d0f5-4074-aa89-ae3315dcb896.png)
![image](https://user-images.githubusercontent.com/35058063/171103587-272b2ae4-76b9-494a-a4a6-109450e5dc03.png)
![image](https://user-images.githubusercontent.com/35058063/171103603-c49393c8-fc36-4f17-8b5e-6a93020b6375.png)
![image](https://user-images.githubusercontent.com/35058063/171103694-65cb02f5-920e-4dc6-a23d-018308079299.png)
![image](https://user-images.githubusercontent.com/35058063/171103706-c3c58883-e5f6-4c60-adf3-cd0aa8d3b04a.png)

## Bellman Optimal Equation
![image](https://user-images.githubusercontent.com/35058063/171103880-68f06b49-f42b-4c67-ab96-485dab794d81.png)
![image](https://user-images.githubusercontent.com/35058063/171104304-fa8791f8-657a-43aa-81b4-65caaa31a4c3.png)

![image](https://user-images.githubusercontent.com/35058063/171104324-72815ff3-59be-456a-b043-3f4851806c38.png)
![image](https://user-images.githubusercontent.com/35058063/171104349-8c96e10d-5ef3-400a-9453-9834b0e00cda.png)
![image](https://user-images.githubusercontent.com/35058063/171104411-aed3330c-ce0d-4612-99fa-a4627868f24a.png)
![image](https://user-images.githubusercontent.com/35058063/171104423-0a007679-525e-4da6-b2ec-dbccfba3a4d0.png)




[DAVID SILVER, UCL Course on RL](https://www.davidsilver.uk/teaching/)
