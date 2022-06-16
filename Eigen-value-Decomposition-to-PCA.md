# 고윳값 분해
- 행렬 분해를 통해 내부 구조 파악 혹은 행렬을 이용한 연산을 효율적으로 할 수 있게 됨
## 고윳값과 고유벡터
- ![image](https://user-images.githubusercontent.com/35058063/173998560-117f707f-ba55-4916-b067-b5a6a4bde268.png)
- ![image](https://user-images.githubusercontent.com/35058063/173998583-bddae1c5-01c7-4035-b80f-5ff47b837f4a.png)
  - 정방행렬 A, 영벡터가 아닌 벡터 v, 실수 Lambda가 위의 식을 만족하는 v, Lambda를 찾는 과정을 고유 분해(eigen-decomposition)이라 부른다.

## 특성방정식
- ![image](https://user-images.githubusercontent.com/35058063/173998898-2420aec1-10aa-4cbb-86ba-9a9510194372.png)
  - 행렬 A의 고유값은 A-Lambda * I의 행렬식이 0이 되도록 특성방정식(characteristic equation)의 해를 구하면 된다.
  - A-Lambda * I가 역행렬이 존재한다면 v는 무조건 영벡터가 된다.
## 고윳값 관련 정리
#### 고윳값의 개수
  - 중복된 고윳값을 각각 별개로 생각하고 복소수인 고윳값도 고려한다면 N차원 정방행렬의 고윳값은 항상 N개
#### 고윳값의 행렬식
- ![image](https://user-images.githubusercontent.com/35058063/173999338-67e4bf12-f6f6-4971-9b77-398512ece431.png)
#### 고윳값의 대각합
- ![image](https://user-images.githubusercontent.com/35058063/173999386-b4ae583d-b40a-45c8-98c6-9925f2d02fab.png)
## 대각화
#### 정방행렬 A의 고윳값과 고유벡터
  - ![image](https://user-images.githubusercontent.com/35058063/173999656-c31d7584-6106-41aa-b003-d752d559150b.png)
#### 고유벡터 행렬
- ![image](https://user-images.githubusercontent.com/35058063/173999714-161f9d36-33dc-4433-b481-23575541e16b.png)
#### 고윳값 행렬
- ![image](https://user-images.githubusercontent.com/35058063/173999735-9ed4db72-a298-4a6c-a816-98a50bb8ed6f.png)
#### 정리
- ![image](https://user-images.githubusercontent.com/35058063/173999822-49e343a0-3a50-4842-931e-79e579003d56.png)
- ![image](https://user-images.githubusercontent.com/35058063/173999837-623ec9a3-b7c1-4fe6-9aa4-0fc121e17fc9.png)
#### 대각화(diagonalization, 고유벡터 행렬 V의 역행렬이 존재하는 경우)
- ![image](https://user-images.githubusercontent.com/35058063/173999871-4b6ec961-7383-4f3a-8e7c-6b56c4d8097f.png)
- ![image](https://user-images.githubusercontent.com/35058063/174000581-08de7270-dc82-443f-8f60-a8d4b7214967.png)
  - 행렬이 대각화 가능(diagonalizable)하려면 고유벡터가 선형독립이어야 한다. 즉, 고유벡터인 열벡터로 이루어진 행렬이 역행렬이 존재하면 대각화 가능하다.
## 대칭행렬
### 대칭행렬의 고유분해
#### [정리] 행렬A가 실수인 대칭행렬이면 고윳값이 실수이고 고유벡터는 서로 직교(orthogonal)한다.
- 고유벡터가 정규화된 상태라면 고유벡터 행렬 V는 정규직교(orthonormal) 행렬 >> V의 전치행렬은 V의 역행렬이된다.
  - ![image](https://user-images.githubusercontent.com/35058063/174006479-9e60242a-5672-428e-b39d-4926a8314793.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174006497-aa57226b-4deb-431b-8f41-56e31accfd5c.png)
- **실수인 대칭행렬은 항상 대각화 가능하다.**
### 랭크-1 행렬의 합으로 분해
- ![image](https://user-images.githubusercontent.com/35058063/174006637-5fdfda7d-d1be-4b24-be5d-db4830399817.png)
- ![image](https://user-images.githubusercontent.com/35058063/174008295-51166bd1-09c4-4895-8fd7-1f80267bc176.png)
- ![image](https://user-images.githubusercontent.com/35058063/174008913-bbd94bef-e313-4617-9b77-f6b40576303d.png)
   - 0인 고윳값 lambda가 없다면 역행렬이 존재하고 위와 같이 표현 가능
   - [주의] 정규직교행렬의 전치행렬이 역행렬인 것과 대칭행렬은 전치행렬과 자기 자신이 같은 것을 헷갈리지 말 것.
### 대칭행렬의 고윳값 부호
#### 대칭행렬이 양의 정부호(positive difinite)이면 고윳값은 모두 양수이고 역도 성립한다.
#### 대칭행렬이 양의 준정부호(positive semidifinite)이면 고윳값은 모두 0이거나 양수다. 역도 성립한다.
- 증명(양의 정부호 -> 고윳값 모두 양수)
  - ![image](https://user-images.githubusercontent.com/35058063/174009268-9c7bef82-0a98-434b-b60e-f78b565e144b.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174009329-6043248a-139c-4612-a334-c452c6e727f9.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174009339-7cc90dc5-fd18-4909-bf95-1ddef0a91738.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174009372-656e3e54-9af3-4a7d-8c55-5195003032b3.png)
- 증명(고윳값 모두 양수 -> 양의 정부호)
  - ![image](https://user-images.githubusercontent.com/35058063/174009786-ab4729aa-b9bc-4d66-9d36-c5a9b2fee923.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174009882-9814340c-b64d-4e40-9496-88336a166a6a.png)
    - x와 모든 v_i가 직교해야하는 상황이 존재할 수 없기 때문에 0보다 크다. 고유벡터의 집합은 N차원에서 기저벡터를 이루기 때문에.

## 분산행렬
![image](https://user-images.githubusercontent.com/35058063/174010535-7f984b66-9b63-4beb-a672-4df8f0ab559b.png)

#### [정리] 분산행렬은 양의 준정부호(positive semidefinite)이고 고윳값은 0보다 같거나 크다.
- ![image](https://user-images.githubusercontent.com/35058063/173998502-7853812c-cd34-49d0-a87d-7000b1791119.png)
- ![image](https://user-images.githubusercontent.com/35058063/174010597-010ed5c2-a13d-496c-9361-eea4f6fd5395.png)
### 분산행렬의 역행렬
#### [정리] 행렬 X가 풀랭크이면 분산행렬 X^T*X의 역행렬이 존재하고 양의 정부호이다.
- 역행렬이 존재하는 것은 정리로 수용.
- 양의 정부호 여부
  - ![image](https://user-images.githubusercontent.com/35058063/174011633-e20802eb-4aa8-4dcb-a12d-132a24d79617.png)
     - Xv=u는 풀랭크이기 때문에 영벡터가 될 수 없음.


# 특잇값 분해
# PCA