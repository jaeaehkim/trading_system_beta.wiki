# Function
## Concept
- 함수의 정의 : 입력 값(변수)과 출력 값(변수)의 '관계(relationship)' : map, mapping, dictionary
  - 정의역(Domain) : 입력 변수가 가질 수 있는 값의 집합
  - 공역(Co-Domain) : 출력 변수가 가질 수 있는 값의 집합 (치역 : Range)
- 변수 : 어떤 숫자를 대표하는 기호

## Examples of various funcitions
#### 부호 함수(Sign function)
- ![image](https://user-images.githubusercontent.com/35058063/174504609-6fbbebd2-af0a-492f-9122-18d225d61733.png)
#### 단위계단 함수(Heaviside step function)
- ![image](https://user-images.githubusercontent.com/35058063/174504644-6ed07be6-7fa0-434b-bd18-8c77fa8b1280.png)
#### 지시 함수(Indicator function)
- ![image](https://user-images.githubusercontent.com/35058063/174504665-700397fc-84db-40ff-a3a7-7044b100282b.png)
- ![image](https://user-images.githubusercontent.com/35058063/174504694-779f3012-f9e2-4481-ad25-5f654696e68e.png)
  - 특정 데이터의 갯수를 세는 경우
#### 역함수(Inverse function)
- ![image](https://user-images.githubusercontent.com/35058063/174504714-7c033e39-214a-4c4b-a2b7-5b2c15fa8358.png)
   - 존재 조건 : 일대일 대응, 가역성, 전단사
#### 다항식 함수(Polynomial function)
- ![image](https://user-images.githubusercontent.com/35058063/174504765-2d008024-42b1-4cf5-9aac-a29c869ab2d3.png)
#### 최대/최소 함수(max/min function)
- ![image](https://user-images.githubusercontent.com/35058063/174504770-6918a5f4-9b10-4a60-a00c-f3a061a15bce.png)
- ![image](https://user-images.githubusercontent.com/35058063/174504775-5d421dbd-fc1d-48bd-ab62-deec53b3c201.png)
- ReLU(Rectified Linear Unit)
  - ![image](https://user-images.githubusercontent.com/35058063/174504802-f006794a-76e4-442b-b225-b32e53016a36.png)
#### 지수 함수(Exponential function)
- ![image](https://user-images.githubusercontent.com/35058063/174504825-f4872fb7-2d5e-4c1b-8b65-fe426e901246.png)
- ![image](https://user-images.githubusercontent.com/35058063/174504836-6245fbec-440e-4ad2-a9b7-eaf972e0baf1.png)
#### 로지스틱 함수(Logistic function)
- ![logistic](https://user-images.githubusercontent.com/35058063/174504966-d2682daf-3eeb-4fff-8ddb-4cc1813597cc.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174504942-bacee415-ca28-4b54-908f-9abe679beffc.png)
    - 지수함수를 변형한 함수. 시그모이드 함수 종류의 하나이고 로지스틱 함수가 가장 많이 쓰임
#### 로그함수(Log function)
- ![image](https://user-images.githubusercontent.com/35058063/174505019-0d8aac10-c427-415a-a22a-7bb9489dccc9.png)
  - 자주 쓰이는 로그함수 성질
    1. 로그함수는 곱하기를 더하기로 변환함
    2. 어떤 함수에 로그를 적용해도 최고,최저가 바뀌지 않음
      - ![image](https://user-images.githubusercontent.com/35058063/174505128-751cfda4-6d6e-4d12-a1c9-60a57189e04e.png)
    3. 0 ~ 1 사이의 작은 값을 확대시켜 줌
#### 소프트플러스 함수(Softplus function)
- ![image](https://user-images.githubusercontent.com/35058063/174505214-0adcf216-c549-422e-acdf-ef58d030c86a.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174505183-76cc493e-21c4-44bf-b21c-a3d55426a63d.png)

#### 다변수 함수(Multivariate function)
- ![image](https://user-images.githubusercontent.com/35058063/174505349-e397af0d-74bb-40dc-bd91-4443b6bd35b2.png)
  - 입력변수 x,y를 받아 z를 출력하는 구조
  - 2차원 함수는 3차원의 surface plot으로 그릴 수 있음
    - ![image](https://user-images.githubusercontent.com/35058063/174505400-58f616e5-47a6-43cf-bd7a-2d531def1ffc.png)

#### 분리 가능 다변수 함수(Separable multivariate function
- ![image](https://user-images.githubusercontent.com/35058063/174505456-30109bc4-5bc3-4d4a-ada9-86f9c21a3c72.png)
  - Example
    - ![image](https://user-images.githubusercontent.com/35058063/174505478-b4c1bae9-2654-4dd8-8942-2ac334c51a50.png)

#### 다변수 다출력 함수
- 입력 변수 뿐만 아니라 출력 변수도 여러 개인 경우
- Example
  - 소프트맥스(Softmax)
    - ![image](https://user-images.githubusercontent.com/35058063/174505555-84765203-71eb-4a3c-8e77-cd6098915eb1.png)
      - 모든 출력 원소는 0 ~ 1 사잇값을 갖는다
      - 모든 출력 원소의 합은 1이다
      - 입력 원소의 크기 순서와 출력 원소의 크기 순서가 같다
      - 다변수 입력을 확률처럼 보이게 출력한다

# Differentiation
## Motivation
![image](https://user-images.githubusercontent.com/35058063/176330486-769ecafe-eef6-4ba3-81de-2511d8a73003.png)
- 데이터 분석의 경우 "예측 오차가 가장 작은 최적의 예측 모형"을 구하는 것이 목표
  - 반복적으로 예측 오차를 계산하고 예측 모형의 함수의 계수(모수)를 바꾸는 것
  - 예측 오차를 정량화 하는 방법으로 성능/손실/비용/오차(performance/loss/cost/error function)을 사용하고 이름은 다르지만 모두 최적화의 대상이 되는 목표 함수(objective function)이란 측면에선 동일
  - 목적함수를 가장 크게/작게 할 때의 함수의 모수를 구하는 것이 최적화(optimizaition)
  - 위의 작업을 하기 위해선 입력 값에 따른 출력 값의 변화를 계속 관찰해야하는데 이때 미분(differentiation)을 사용하게 됨

## Basics
### 수치 미분(numerical differentiation)의 개념
- ![image](https://user-images.githubusercontent.com/35058063/176331155-06006227-0abf-45de-9b50-e6c556b8774b.png)
   - 수치적 최적화 : 가장 적은 횟수로 여러 x값을 시도하여 최적의 값을 찾는 방법
      - 위 과정에서 기울기란 정보를 통해서 최대한 적은 횟수를 시도하게 함
- ![image](https://user-images.githubusercontent.com/35058063/176331499-08acda87-be04-4d7e-b4b1-5feb0a91d6cc.png)
    - 미분 : 어떤 함수로부터 그 함수 **기울기**를 출력하는 새로운 함수를 만들어 내는 작업 (도함수라고 부름)
      - 수렴(converge), 극한(limit)의 개념을 활용해 정의 함
- ![image](https://user-images.githubusercontent.com/35058063/176331702-8432c2c1-2ca8-480e-9284-d4a65846949d.png)
   - 수치 미분 : 위에서 말한 미분은 수렴,극한이라는 다소 추상적인 수학적 개념이지만 수치적으로 표현할 땐 매우 작은 값이 dx를 통해 미분의 출력 값과 유사한 출력 값을 수치 미분을 통해서 만들어 낸다.

### 기본 공식
#### Basic
![image](https://user-images.githubusercontent.com/35058063/176332006-407e5da2-3512-4f35-bf8d-063743b9789c.png)
![image](https://user-images.githubusercontent.com/35058063/176332014-efe2fd87-1061-4766-861f-4694c48ecca4.png)
![image](https://user-images.githubusercontent.com/35058063/176332034-c025ee08-2c19-4b1c-8c1b-640c3f429373.png)
![image](https://user-images.githubusercontent.com/35058063/176332044-6ab98184-ed51-493a-871e-5ba90bd2cb65.png)
![image](https://user-images.githubusercontent.com/35058063/176332059-2c2d1d0e-492b-4185-8b31-bcf8bdc61753.png)
#### Linear combination
![image](https://user-images.githubusercontent.com/35058063/176332083-5381996e-8898-4512-9020-86fcf4281905.png)
#### Chain rule
![image](https://user-images.githubusercontent.com/35058063/176332106-c938219e-cd98-4852-ba55-b5661a4d29b1.png)
![image](https://user-images.githubusercontent.com/35058063/176332207-685dcdfd-5cba-46eb-9e42-6b38dd1e0015.png)
#### Second derivative
![image](https://user-images.githubusercontent.com/35058063/176332367-b014d755-eb15-48b3-be91-45b680c3fc70.png)
#### partial differentiation
![image](https://user-images.githubusercontent.com/35058063/176332406-0df3784e-2276-48b0-8716-ccc2c3c064e3.png)
- 둘 이상의 독립변수를 가지는 경우, 하나의 변수에 대해서만 미분하는 방식. 관습적으로 미분 기호를 다르게 써줌.
#### Multi-variable chain rule
- case 1
  - ![image](https://user-images.githubusercontent.com/35058063/176332976-7399940e-32a1-4ece-8f44-c72064231145.png)
  - ![image](https://user-images.githubusercontent.com/35058063/176332983-b6ecb3f4-a8a0-477c-a323-cd41553db43f.png)
  - 변수 x의 값에 따른 z 값의 변화   
     - ![image](https://user-images.githubusercontent.com/35058063/176332997-f7ead30a-cc54-4b4a-8e11-cc15021019a3.png)
- case 2 
  - ![image](https://user-images.githubusercontent.com/35058063/176333036-2a766fee-635a-488e-9e23-a3ff7321f044.png)
  - 변수 x1의 값에 따른 z 값의 변화   
    - ![image](https://user-images.githubusercontent.com/35058063/176333049-aee0cc07-7940-4ad4-8c6d-2d04c6230880.png)
#### Second partial differentiation
- x 미분 후 x 미분
  - ![image](https://user-images.githubusercontent.com/35058063/176333283-9d052bf5-115a-477d-958e-c0bf6d14b7fc.png)
- y 미분 후 y 미분
  - ![image](https://user-images.githubusercontent.com/35058063/176333289-fa2ab354-efcc-4836-b04b-4eedf70c95eb.png)
- x 미분 후 y 미분
  - ![image](https://user-images.githubusercontent.com/35058063/176333297-f782baf1-4bca-4ea8-81e6-37b286c1489d.png)
- y 미분 후 x 미분
  - ![image](https://user-images.githubusercontent.com/35058063/176333304-3bed4ed8-8077-4785-a715-5c4805a724ad.png)
- 슈와르츠 정리(Schwarz’s theorem)
  - (함수의 연속 및 미분가능 전제) 미분 순서 상관 없이 같은 함수가 된다. (x->y == y->x)

#### Taylor expansion
- Motivation
  - 함수의 기울기를 통한 함수 근사
  - 
- Mathematical Expression
  - n=1 case
    - ![image](https://user-images.githubusercontent.com/35058063/176333566-59dca56b-4a11-4488-88b2-7e46f341c23a.png)
    - ![image](https://user-images.githubusercontent.com/35058063/176333576-36de5e89-3b42-42e8-8db0-d69caf0c4c04.png)
  - general case
    - ![image](https://user-images.githubusercontent.com/35058063/176333849-60b649fe-e621-4c45-98c9-9b2dfdc00169.png)
       - a=0일때 Maclaurin series라 부름
    - ![image](https://user-images.githubusercontent.com/35058063/176333947-ac3e64a4-f708-4eba-9762-811c91f0ef66.png)
      - 변수가 2개인 경우
        - ![image](https://user-images.githubusercontent.com/35058063/176334147-a314f7e9-4836-43eb-b9ec-7aebdf11eecc.png)

### sympy
- symbolic 연산을 지원하는 패키지, 사람이 손으로 계산하는 방식으로 연산함
- tensorflow, pytorch에서도 심볼릭 연산 지원
```python
import sympy
sympy.init_printing(use_latex='mathjax')
x = sympy.symbols('x')

# ex1
f = x * sympy.exp(x)
sympy.diff(f)
print(f)

# ex2
sympy.simplify(sympy.diff(f))
print(f)

# ex3
x, y = sympy.symbols('x y')
f = x ** 2 + 4 * x * y + 4 * y ** 2
print(f)

# ex4
x, y = sympy.symbols('x y')
f = x ** 2 + 4 * x * y + 4 * y ** 2
print(f)

# ex5
x, mu, sigma = sympy.symbols('x mu sigma')
f = sympy.exp((x - mu) ** 2 / sigma ** 2)
print(f)
```
# Integration
## 부정적분 (indefinite integral)
### 기본형
![image](https://user-images.githubusercontent.com/35058063/176334786-cb719f80-96d5-467e-be16-f96157c2bf23.png)
- 부정적분 = 미분의 반대 (anti-derivative) , 미분 되기 전의 원래의 함수를 찾는 과정
### 편미분의 부정적분
![image](https://user-images.githubusercontent.com/35058063/176335977-7e5680ee-404f-4daf-937c-361a3e57b414.png)
![image](https://user-images.githubusercontent.com/35058063/176335989-c0742409-210c-4621-8ca6-08241b916336.png)
### 다차 도함수와 다중적분
![image](https://user-images.githubusercontent.com/35058063/176336718-23b3b695-98eb-4bba-aa51-b3822848dd8c.png)
![image](https://user-images.githubusercontent.com/35058063/176336731-d6f891f1-5e43-4d5f-b078-35b8b727fae7.png)

## 정적분 (definite integral)
![image](https://user-images.githubusercontent.com/35058063/176336802-b0619f05-3895-4f38-8c05-e543a918190e.png)
![image](https://user-images.githubusercontent.com/35058063/176336955-1728674c-ee52-47d6-81e7-69c348b1dc80.png)
- 독립변수 x가 어떤 구간 [a,b] 사이에 있을 때 그 구간에서 f(x)의 값과 x축의 면적을 구하는 행위 (integration)
![image](https://user-images.githubusercontent.com/35058063/176336849-be9d0c7c-5436-479b-a0e2-e4c9a155c877.png)
- 부정적분 F(x)를 활용하여 미분과의 연관성을 만들어 내는 **미적분학의 기본 정리(Fundamental Theorem of Calculus)**
- 계산 방법
  - 미적분학의 기본 정리를 사용하여 푸는 방법
  - 원래 함수의 면적 부분을 잘게 쪼개어 근사하게 구하는 수치적분 방법
### 다변수 정적분
![image](https://user-images.githubusercontent.com/35058063/176337235-b4627b90-90d0-4962-a291-dc8fdba41969.png)
### 다변수 단일 정적분
![image](https://user-images.githubusercontent.com/35058063/176337301-094d637c-21a7-4643-b708-b336ce69e94c.png)

