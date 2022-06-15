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

