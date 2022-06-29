# Motivation
- 스칼라 입력을 받고 스칼라 출력을 하는 함수 >> 벡터/행렬 입력으로 받아서 벡터/행렬 출력하는 함수로 확장
- 더 다양한 문제를 함수로 모델링 할 수 있음
- 행렬을 입출력을 미분하는 것을 matrix differentiation이라 하고 편미분의 확장하는 개념
- 표현 방식이 1)분자중심 표현법(Numerator-layout notation), 2)분모중심 표현법(Denominator-layout notation)이 있고, 많은 페이퍼에서 한 가지 방식으로 서술하나 일부 페이퍼는 혼용하는 경우가 있기 때문에 정확히 읽는 습관을 갖는 것이 중요

# Input/Output Case 
### vector -> scalar
![image](https://user-images.githubusercontent.com/35058063/176338616-2ecd66cf-569f-4bf4-b37c-047dfee24377.png)
### matrix -> scalar
![image](https://user-images.githubusercontent.com/35058063/176338663-d501776a-8ab8-468f-90a1-c40ec581d9be.png)

### scalar -> vector
![image](https://user-images.githubusercontent.com/35058063/176338771-6ce6f447-e791-4f14-bf6d-8a91ebbf399e.png)

### scalar -> matrix
![image](https://user-images.githubusercontent.com/35058063/176338853-89b8c1b9-3ac1-4e14-8426-669eb6a40a99.png)

### vector -> vector
![image](https://user-images.githubusercontent.com/35058063/176338873-8650c7c4-0f2e-41fe-90f2-0884c86f95d3.png)

### vector -> matrix
![image](https://user-images.githubusercontent.com/35058063/176338964-bce54ff9-79aa-4fdf-9370-44ffb28e3aab.png)

# scalar를 vector로 미분하는 경우 (입력 : vector -> 출력 : scalar)
![image](https://user-images.githubusercontent.com/35058063/176353427-46c2d6a1-7893-4ada-961e-63f9b0e061b0.png)
- delta f 를 gradient vector라고 부른다.
- 데이터 분석에선 입력을 벡터로 받고 출력을 스칼라로 하는 경우가 많음.
## 행렬미분 공식1 : 선형모형
![image](https://user-images.githubusercontent.com/35058063/176353196-7b1b4697-7e78-4cfe-b06c-00925a3a2671.png)
- w, x 는 모두 vector
## 행렬미분 공식2 : 이차형식
![image](https://user-images.githubusercontent.com/35058063/176353242-ec250623-d589-49e6-bdac-ec89d29329e1.png)
- x는 vector, A는 matrix

# vector를 scalr로 미분하는 경우 (입력 : scalar -> 출력 : vector)
![image](https://user-images.githubusercontent.com/35058063/176353912-39e9a3c0-2b7a-4532-94ff-d15bdf1bd323.png)
![image](https://user-images.githubusercontent.com/35058063/176353920-2a53c959-71dd-43d8-ae4e-05c9ae74b7e6.png)

# vector를 vector로 미분하는 경우 (입력 : vector -> 출력 : vector)
![image](https://user-images.githubusercontent.com/35058063/176354093-9f4d0bb0-0e14-4b53-8573-3ed3783fab39.png)
## 행렬미분 공식3 : 행렬과 벡터의 곱의 미분
![image](https://user-images.githubusercontent.com/35058063/176356546-72046056-cff9-4dd4-a426-7cdc45dc5a95.png)
- 행렬A와 벡터x
### 자코비안 행렬 (Jacobian Matrix)
![image](https://user-images.githubusercontent.com/35058063/176356782-e38e6c09-89ef-4879-beae-22e46e2a32fd.png)
- 함수의 입출력 모두 다차원인 경우 **도함수**를 구하면 행렬 형태를 갖게 된다.
- 자코비안 행렬은 벡터 함수를 벡터 변수로 미분해서 생기는 행렬의 전치행렬 (도함수 행렬)

### 헤시안 행렬 (Hessian Matrix)
![image](https://user-images.githubusercontent.com/35058063/176357424-b065f796-2cfa-46c2-9f44-90197aa9b88f.png)
![image](https://user-images.githubusercontent.com/35058063/176357456-f38c55f2-acc8-42a9-a794-72cdc1092034.png)
![image](https://user-images.githubusercontent.com/35058063/176357463-858050b0-f4e2-4be5-a0a2-51f3893763e2.png)
- gradient vector를 입력 변수 vector로 미분한 것이고 다변수 함수의 2차 도함수

# scalar를 matrix로 미분하는 경우 (입력 : matrix -> 출력 : scalar)
![image](https://user-images.githubusercontent.com/35058063/176357835-6c9cfd0a-29ba-456f-ae53-b1d8f6caaef4.png)
## 행렬미분 공식4 : 행렬 곱의 대각성분
![image](https://user-images.githubusercontent.com/35058063/176358187-69e303b8-de8d-4437-acb9-8855f9e8a758.png)
## 행렬미분 공식5 : 행렬식의 로그
![image](https://user-images.githubusercontent.com/35058063/176358230-16dce1cb-fc39-4a3c-802e-dd82c96f904c.png)

# Summary
![image](https://user-images.githubusercontent.com/35058063/176358435-9e796c2e-54a4-4966-b2f6-0beb04abff66.png)
- a,b : 상수 벡터
- A : 상수 행렬
- y,z : x와 함수관계 갖는 벡터

#### Ref
- https://en.wikipedia.org/wiki/Matrix_calculus
- https://datascienceschool.net/
- https://darkpgmr.tistory.com/141