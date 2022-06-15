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
## 벡터/행렬 덧셈 & 뺄셈
- 요소별(element-wise) 연산