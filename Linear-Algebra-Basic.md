# 데이터와 행렬
## 데이터 유형
- 스칼라(scalar) : 숫자 하나로 이루어진 data
  - ![image](https://user-images.githubusercontent.com/35058063/173723487-b9264f22-cf83-46ee-a62e-f71a5ea7155a.png)

- 벡터(vector) : 여러 숫자로 이루어진 data record
  - ![image](https://user-images.githubusercontent.com/35058063/173723707-44f0b786-2c79-47a1-a341-935d559b5b54.png) ![image](https://user-images.githubusercontent.com/35058063/173723538-a5a9a0c3-572c-4234-8582-1377d16e29c7.png)

- 행렬(matrix) : vector가 여럿인 data collection
   - ![image](https://user-images.githubusercontent.com/35058063/173723725-e56b1b57-d9af-4395-8585-c2b079ef10c0.png) ![image](https://user-images.githubusercontent.com/35058063/173723740-3e20cd9f-a4dd-4b64-a0c1-e43a0c0b0fa1.png)

- 텐서(tensor) : 같은 크기의 행렬이 여러 개 있는 것 (768 x 1024 x 3)

## Matrix의 행/열 표기법
### 전치 연산
- ![image](https://user-images.githubusercontent.com/35058063/173724932-e2b4c1ff-6dac-47e6-8a6f-0b811ec1b649.png)
- ![image](https://user-images.githubusercontent.com/35058063/173725031-ef2c0003-10de-456a-b3b3-542e7bf15718.png)
### 행렬 표기법
- ![image](https://user-images.githubusercontent.com/35058063/173726418-15472f77-29a2-4120-8751-b83c8c9814c5.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173727048-efb2fc65-2d34-4afa-adb2-acd0c1794bce.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173727072-62d054f4-b094-4463-a34c-372520014daa.png)

## 특수 행렬 종류
### 정방행렬(square matrix)
- 열 개수 == 행 개수
### 대각행렬(diagonal matrix)
- ![image](https://user-images.githubusercontent.com/35058063/173727358-5b416833-6205-4b7d-9917-8ce9c29ea3ca.png)
- ![image](https://user-images.githubusercontent.com/35058063/173727522-6459d853-7c19-45e3-816c-8bc0ff579abd.png)
### 항등행렬(identity matrix)
- ![image](https://user-images.githubusercontent.com/35058063/173727624-30aea663-21b7-442e-953d-447906cd9611.png)
### 대칭행렬(symmetric matrix)
- ![image](https://user-images.githubusercontent.com/35058063/173727707-c7aa28c6-6a77-4bc7-8d8c-9c081966d664.png)

<div align="center">
    <br>
</div>

-------

<div align="center">
    <br>
</div>


# 벡터/행렬 연산
## 벡터/행렬 덧셈 & 뺄셈 & 곱셈
- 요소별(element-wise) 연산
  - ![image](https://user-images.githubusercontent.com/35058063/173728890-66aa152e-000c-403c-9d81-68ab43544bbf.png)
     - ![image](https://user-images.githubusercontent.com/35058063/173728919-35dab9f6-0be7-4c79-9f86-6cce9614f2e4.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173728952-7d41025a-cbc2-43f0-aae4-4f36443b51da.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173728967-3624d132-9154-4965-91d8-6b30d3d8df20.png)

## 브로드캐스팅(broadcasting)
- 1-vector를 활용해 스칼라를 벡터로 변환한 연산을 자동으로 수행하는 것
  - ![image](https://user-images.githubusercontent.com/35058063/173729071-c5cc2bcd-20a2-45c9-9524-0111c53e8dc1.png)

## 선형조합(linear combination)
- 벡터/행렬에 스칼라 값을 곱한 후 더하거나 뺀 것을 의미. 선형조합을 해도 크기는 변하지 않음.
  - ![image](https://user-images.githubusercontent.com/35058063/173729526-0b86bd9c-678d-44ab-ad8e-4bed778f90a2.png)

## 벡터와 벡터의 곱셈 : 내적(inner product / dot product)
- ![image](https://user-images.githubusercontent.com/35058063/173729599-c2141b64-845a-4446-aa10-06d385736e5d.png)
- ![image](https://user-images.githubusercontent.com/35058063/173729961-08f5d307-4c64-4d65-916b-5090894b3ae2.png)
  - 조건 1 : 벡터의 차원(길이)이 동일해야 함.
  - 조건 2 : 벡터가 전자는 행 벡터, 후자는 열 벡터여야 함.

## 가중합(weighted sum)
- ![image](https://user-images.githubusercontent.com/35058063/173730096-43a3977a-5432-4236-a554-d09a274c1fe8.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173730150-0d328a55-f40a-4e87-a932-568a8102564b.png)
    - w = weight vector , x = data vector

## 유사도(similarity): 코사인 유사도
- ![image](https://user-images.githubusercontent.com/35058063/173730330-e5dd54d6-11f9-436d-a89f-82c2f888cc3e.png)
  - A,B vector

## 행렬과 행렬의 곱셈
- ![image](https://user-images.githubusercontent.com/35058063/173731306-8e575f83-a2a4-4b0c-a18e-079fb0e98c12.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173731312-999f9a4d-578a-41d5-841f-620f40814de1.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173731338-6fb2fe96-584c-4d6b-8304-5d4122516b74.png)

## 행렬의 교환/분배 법칙
- ![image](https://user-images.githubusercontent.com/35058063/173731401-510c2ee2-e84d-4954-997b-a7a2bb31bdc6.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173731445-48f8adae-6c57-4518-b892-7dd4862fc66f.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173731455-bc0698bd-6ae5-41c3-94b2-20e8f2312f0e.png)

## 행렬의 결합 법칙
- ![image](https://user-images.githubusercontent.com/35058063/173731537-b942dfab-ae8e-4a6e-b424-ea00687b917d.png)

## 항등행렬의 곱셈
- ![image](https://user-images.githubusercontent.com/35058063/173731733-be41200c-6fc1-4a83-84ba-423b4b10b2ab.png)

## 행렬과 벡터의 곱
- ![image](https://user-images.githubusercontent.com/35058063/173731781-53ec8b1d-67bb-4785-96f3-e77b92dd17fa.png)

## 열 벡터의 선형조합
- ![image](https://user-images.githubusercontent.com/35058063/173752304-5dc6f590-091f-428c-aa7b-c642f1908c06.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173752317-de457f54-5c1a-469b-a19f-6b19359a8679.png)

## 선형회귀 모형(linear regression model)
### 선형회귀 기본 원리
- ![image](https://user-images.githubusercontent.com/35058063/173752852-a96fe3d7-534e-47e0-a0de-0da262219924.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173752873-99b8de65-ac33-4a03-81df-357b4eeaec78.png)
    - 독립변수 x에서 종속변수 y를 '설명' or '예측'할 때 사용함 y hat은 예측 또는 추정 값이 된다.
    - 어떤 독립변수를 쓰느냐에 따라 설명,예측 퍼포먼스가 달라지고 선형 결합만으로 설명해야 한다는 단점이 존재한다.

### 제곱합(sum of squares)
- ![image](https://user-images.githubusercontent.com/35058063/173731253-0f74a2be-989f-40f9-9da4-c094dff98e78.png)

### 다수 벡터의 가중합 계산
- ![image](https://user-images.githubusercontent.com/35058063/173752531-7358375e-9f91-4fb9-8dc6-667898c9b89e.png)
   - ![image](https://user-images.githubusercontent.com/35058063/173752631-820722f0-adb0-433d-9eaf-7ee03a342215.png)
  
### 잔차(residual)
- ![image](https://user-images.githubusercontent.com/35058063/173753265-be394960-93bb-41fb-b229-15a2e6de7481.png)
- ![image](https://user-images.githubusercontent.com/35058063/173753273-7f033bc3-331f-42fc-9eea-d533035c053d.png)
  - 예측치와 실젯값(target)의 차이를 오차(error) 또는 잔차(residual)이라고 부른다.
- ![image](https://user-images.githubusercontent.com/35058063/173753315-b33775de-fb70-4c2f-97eb-a5ed4b1ecc2d.png)
- ![image](https://user-images.githubusercontent.com/35058063/173753578-e44b1ced-9a19-42b1-97a0-8ffb34839cd6.png)
  - 잔차 벡터의 제곱 합을 간단하게 표현 가능하며, 분배법칙을 활용해 풀어쓰는 것도 가능하다.

### 이차형식(Quadratic Form)
- ![image](https://user-images.githubusercontent.com/35058063/173753423-0ade416a-459b-49ca-9b46-7eb0a3ad5564.png)
   - "행벡터 X 정방행렬 X 열벡터"의 형식으로 되어 있음

<div align="center">
    <br>
</div>

-------

<div align="center">
    <br>
</div>

# 행렬의 성질
## 정부호(positive definite) & 준정부호(positive semi-definite)
- 정부호 
  - ![image](https://user-images.githubusercontent.com/35058063/173755129-ce4f9b97-c623-413b-864c-63b7c3a0d15c.png)
- 준정부호
  - ![image](https://user-images.githubusercontent.com/35058063/173755137-d4193edd-1777-451e-a52d-7b156d1b97a6.png)
- Example
  - ![image](https://user-images.githubusercontent.com/35058063/173755253-83a6a1da-7fb1-4606-8592-f8f9c116cfc1.png)
## 행렬 놈(norm)
- ![image](https://user-images.githubusercontent.com/35058063/173755754-ee7bca17-f811-4a45-8bae-755f4e03c8e3.png)
  - 행렬의 norm에 다양한 정의가 있지만 entrywise matrix norm로 정의한다. p=2가 일반적인 경우
  - Case : p==2:
    - ![image](https://user-images.githubusercontent.com/35058063/173755771-77f40e17-37b3-47eb-8887-89ef285e3a74.png)
      - norm은 항상 0보다 크거나 같다.
- ![image](https://user-images.githubusercontent.com/35058063/173756114-59b23952-7a4b-4613-81cc-b619091ee442.png)
  - 벡터의 norm은 **벡터의 제곱합**과 같다. 
  - 벡터의 norm을 최고화 하는 것은 **벡터의 제곱합**을 최소화 하는 것과 같다.


## 대각합(trace)
- ![image](https://user-images.githubusercontent.com/35058063/173756324-e345a220-1fd7-4d4f-b0b4-1f201bf55f44.png)
  - 대각합은 정방행렬에서만 정의되며 대각 원소의 합으로 계산된다.
- 성질  
  - ![image](https://user-images.githubusercontent.com/35058063/173756427-feac77c6-5bcc-4477-a0d8-ec9c21ffdaed.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173756442-2f16bfcb-c0cc-4b01-9850-7fa10e457185.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173756455-c0b30df9-a2c2-4ee5-9789-e2a8553a9206.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173756464-e3d81bfa-bb30-42f4-9ded-dd2fa4b58947.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173756481-17e061b4-5b22-465b-bc6c-bdb4ad339857.png)
  - **Trace Trick**
    - ![image](https://user-images.githubusercontent.com/35058063/173756515-5d7753f0-a96f-460c-8de6-fd0d55744af8.png)
    - **Quadratic Form** : ![image](https://user-images.githubusercontent.com/35058063/173756658-ad1b7f2b-6d91-455a-ad81-75c6603847bb.png)


## 행렬식(determinant)
- 행렬 A가 스칼라(1X1)인 경우의 행렬식은 자기 자신의 값이 된다.
- 행렬 A가 스칼라가 아닌 경우 : 여인수 전개(cofactor expansion)
  - ![image](https://user-images.githubusercontent.com/35058063/173756986-2790d689-7a8e-4fb7-befc-85282a71882a.png)
    - **Cofactor** : ![image](https://user-images.githubusercontent.com/35058063/173757196-105bc61e-438e-455f-9340-f696a7a1f131.png)
  - ![image](https://user-images.githubusercontent.com/35058063/173757262-9fee8892-adeb-43f4-8c0c-b9e6cf646989.png)

<div align="center">
    <br>
</div>

-------

<div align="center">
    <br>
</div>