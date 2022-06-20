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
# Integration
