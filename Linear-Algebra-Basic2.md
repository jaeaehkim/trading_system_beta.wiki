# 선형대수와 해석기하의 기초
## 벡터의 길이
- ![image](https://user-images.githubusercontent.com/35058063/173777481-5d944052-8493-4b6e-aca0-f0d8d926f250.png)
  - 벡터의 norm으로 벡터의 길이를 정의
## 단위 벡터
- ![image](https://user-images.githubusercontent.com/35058063/173777509-f320d2a4-960f-4045-ae87-49ad41920591.png)
  - 길이가 1인 벡터, 방향은 동일
## 유클리드 거리
- ![image](https://user-images.githubusercontent.com/35058063/173777590-94bb12c0-a3e7-4cc9-9a63-04acabce56d1.png)
  - 두 벡터가 가리키는 점 사이의 거리
  - 벡터의 차의 길이로 계산
## 벡터의 내적과 삼각함수
- ![image](https://user-images.githubusercontent.com/35058063/173777637-d52f9801-9eca-4ee1-a14a-eb88e531fd40.png)
- ![image](https://user-images.githubusercontent.com/35058063/173777655-3bf871af-416e-41a3-aee6-446cb48731b9.png)
  - 내적을 활용해서 두 벡터 사이의 각도 theta를 계산
## 직교
- ![image](https://user-images.githubusercontent.com/35058063/173777698-871f181a-1b9f-4c0f-8694-346bae31fa27.png)
  - 두 벡터 a,b가 이루는 각도가 90도인 경우, 두 벡터의 내적은 0이 된다.
## 정규 직교
- ![image](https://user-images.githubusercontent.com/35058063/173777734-ac94e42c-72ae-4e9c-a4c1-fe0c152e5d0f.png)
  - N개의 단위벡터가 서로 직교하면 정규직교(orthonormal)
## 코사인 유사도
- ![image](https://user-images.githubusercontent.com/35058063/173777834-97e822cd-3ea6-460d-8be0-5ebe020fa69d.png)
- ![image](https://user-images.githubusercontent.com/35058063/173777857-93facddc-8ba1-465a-9eec-620b262a6449.png)
  - 두 벡터의 방향이 비슷할수록 벡터가 비슷하다고 전제 > 두 벡터 사이의 각의 코사인 값을 Cosine Similarity
## 벡터의 분해
- 특정 벡터가 n개의 벡터의 합으로 나타낼 수 있다면 분해(decomposition)된다고 말함.
- 평행 성분
  - 길이 : ![image](https://user-images.githubusercontent.com/35058063/173780569-93ca61ef-758a-4254-a340-d9293c07dcfb.png)
  - 벡터 : ![image](https://user-images.githubusercontent.com/35058063/173780843-63692456-eb72-4f5a-93e5-89f9849b9c25.png)
     - **벡터 b가 단위 벡터인 경우**
       - ![image](https://user-images.githubusercontent.com/35058063/173780629-01e88367-78b3-4640-aedb-af563ef5211c.png)
- 직교 성분
  - ![image](https://user-images.githubusercontent.com/35058063/173780957-abed707b-5a89-4d74-b4a1-7cd4e6c1d5ab.png)
## 직선의 방정식
- ![image](https://user-images.githubusercontent.com/35058063/173788129-f5b390f2-2edd-4bf0-97a9-fd1c91c2ab3b.png)
- ![image](https://user-images.githubusercontent.com/35058063/173788729-46c4efcd-f415-4684-b042-14e81532cc4a.png)
  - **직선의 방정식** : 1) 원점에서 출발한 벡터 w가 가리키는 점을 지나기 2) 벡터 w에 수직

- ![image](https://user-images.githubusercontent.com/35058063/173789591-a54df1a4-8ffa-47f6-a462-868e6cf41929.png)
  - **벡터 w에 수직인 직선의 방정식** -> w'벡터를 지난다고 가정 (위의 경우보다 좀 더 일반화 하는 Case)
  - ![image](https://user-images.githubusercontent.com/35058063/173789692-e730bf99-d2b7-444f-8d08-62e092720e64.png)
- ![image](https://user-images.githubusercontent.com/35058063/173789768-ff9097a7-ae36-4c95-bffe-844741e2a039.png)
  - w0 == c|w|^2
- ![image](https://user-images.githubusercontent.com/35058063/173790666-6ec45bb5-6306-42f7-8970-89c3dc0fe2fa.png)
  - 직선과 원점 사이의 거리
### 직선과 점의 거리
- ![image](https://user-images.githubusercontent.com/35058063/173792463-124e010b-680e-449a-9aa3-de47e5f6ecd4.png)과 직선 위에 있지 않은 점 x'의 거리
  - ![image](https://user-images.githubusercontent.com/35058063/173792545-dccd9965-7327-463c-a80e-2ca2c9db8677.png)
    - 벡터 w에 대한 벡터 x'의 투영 성분의 길이
  - ![image](https://user-images.githubusercontent.com/35058063/173792644-ee6e098a-82d4-4461-842a-982cf31a5166.png)
    - 직선과 점 x'의 거리는 위의 거리에서 |w|를 밴 것
  - ![image](https://user-images.githubusercontent.com/35058063/173793047-411090a3-f04c-4e5b-87a5-867a2082762f.png) ![image](https://user-images.githubusercontent.com/35058063/173792885-5bd8521d-e38d-4757-99dd-65424b46062d.png)
    - 직선과 점 사이의 거리, w0 = |w|^2


# 좌표 변환
## 선형종속과 선형독립
### 선형종속(linearly dependent)
- ![image](https://user-images.githubusercontent.com/35058063/173974144-0925bcd8-905e-4309-aa7a-a9d18c39171e.png)
   - c_i가 모두 0인 경우를 제외하고 위의 식을 만족하는 스칼라 계수 c가 존재하면 선형종속
### 선형독립(linearly independent)
- ![image](https://user-images.githubusercontent.com/35058063/173974194-8aa8db83-3435-40fa-8300-357f717d1e89.png)
  - 모든 c_i가 모두 0인 경우밖에 없다면 선형 독립
## 선형 연립방정식 판단
- ![image](https://user-images.githubusercontent.com/35058063/173974321-214fb7dc-34e5-4cbc-bd6c-c6af51bc067d.png)
  - 행렬과 벡터의 곱, x1~xN은 열벡터 -> 벡터 간의 성형 독립/종속 여부를 판단할 수 있음
### 선형독립 Case
- ![image](https://user-images.githubusercontent.com/35058063/173974935-83ef7ba4-5722-4edc-8d0d-d58fff03176e.png)
  - 위의 식을 만족하는 c 벡터가 0벡터 밖에 없다면 각 벡터 x1~xN은 선형독립
### 선형종속 Case
1. **X의 행의 개수보다 열의 개수가 많은 경우**
   - 미지수의 수가 방정식의 수보다 많은 경우
2. **x vector중 같은 값을 가지는 경우**
   - simple한 계수 조작이 가능해짐
3. **x_i vector가 x_j, x_k의 선형조합인 경우**
   - 2번의 general한 케이스

## 랭크(rank)
### 개념
- 열랭크(column rank) / 행랭크(row rank)
  - 행렬의 열/행벡터 중 독립인 최대 개수를 의미
  - [정리]에 의해 행랭크와 열랭크는 항상 동일
- ![image](https://user-images.githubusercontent.com/35058063/173976790-9cb0b7b3-544c-4994-9a63-fc4370b3a638.png)

### 풀랭크(full rank)
- ![image](https://user-images.githubusercontent.com/35058063/173976895-a2977815-9b84-452c-8e9d-ae2009968035.png)
  - 선형 독립인 벡터들을 가지고 행,열을 만드는 경우

### 로우-랭크 행렬
#### 랭크-1 행렬 (rank-1 matrix)
![image](https://user-images.githubusercontent.com/35058063/173976997-3bc49688-fde0-4fc8-8e88-447ea1ec2c19.png)
![image](https://user-images.githubusercontent.com/35058063/173977028-1fde7589-f43f-4d6c-bde6-65bee08486f4.png)
- N차원 벡터 x를 활용하여 만들어지는 행렬, rank = 1
#### 랭크-2 행렬 (rank-2 matrix)
![image](https://user-images.githubusercontent.com/35058063/173977089-f22fa4e9-feff-4a19-882f-0b0a9fb593e4.png)
- N차원 벡터 x1,x2를 활용하여 만든 행렬, rank = 2
#### 랭크-M 행렬 (rank-M matrix)
![image](https://user-images.githubusercontent.com/35058063/173977318-9a87f757-489c-449c-9f84-5e6c2dcc9f12.png)
- M개의 N차원 벡터를 활용하여 rank = m
### 랭크와 역행렬
- **[정리]** : 정방행렬이 풀랭크면 역행렬이 존재한다. 역도 성립한다.
  - 정방행렬이 풀랭크 <-> 역행렬이 존재

### 벡터공간
#### 벡터공간과 기저벡터
- ![image](https://user-images.githubusercontent.com/35058063/173977996-445cd075-ebe2-40c4-8a5c-81640bb6b12a.png)
  - N개의 N차원 벡터 x1~xN이 선형 독립이면 모든 N차원 벡터를 만들 수 있다.
  - 벡터 공간(Vector Space)은 **기저벡터**의 개수로 정의된다.
#### 벡터공간의 투영
![image](https://user-images.githubusercontent.com/35058063/173978746-a0bc5c6b-60f4-4c82-9388-a7786b72f1c6.png)
- M개의 N차원 기저벡터가 존재하는 경우(M<N) 
- v1 ~ vm을 조합하여 만든 x벡터가 있고, x벡터의 직교성분 벡터가 모든 기저벡터(v1 ~ vm)에 직교하면 **x벡터의 평행성분은 벡터공간에 대한 투영벡터**라고 한다.
#### 정규직교인 기저벡터로 이루어진 벡터공간
- ![image](https://user-images.githubusercontent.com/35058063/173978998-9e014d05-b871-4ae0-b1e4-de96f9e787c7.png)
- ![image](https://user-images.githubusercontent.com/35058063/173979101-fbbffa25-1f38-40ff-9dab-d5d7d4b6f470.png)
   - 투영벡터(projection vector)는 내적을 통해 스칼라 값을 계산하고 해당 기저벡터 방향으로 표현해준 것들의 합으로 나타낼 수 있다.
   - x벡터의 Space V에 대한 모든 기저벡터와 직교하는지를 두 번째 식을 통해서 입증할 수 있다.
#### 표준 기저벡터
![image](https://user-images.githubusercontent.com/35058063/173978827-bfa592bd-35f7-4bc1-887a-ea28cc2aef31.png)
![image](https://user-images.githubusercontent.com/35058063/173978844-a352868b-87d8-46b2-8bca-62b7fd07e2f0.png)
- 기저벡터 중에서도 원소 중 하나만 값이 1이고 다른 값은 0으로 이루어진 것들을 말함.
- 표준기저벡터를 열로 가지는 행렬은 항등행렬이 된다.
#### 좌표
- ![image](https://user-images.githubusercontent.com/35058063/173978885-5a1b32de-2598-4ff6-a14e-ce9cef43217a.png)
- ![image](https://user-images.githubusercontent.com/35058063/173978905-8d9608e8-eab1-4a03-8964-72f55f2395c6.png)
- ![image](https://user-images.githubusercontent.com/35058063/173978956-66c50238-40ea-4861-bfb8-f923414e4159.png)
  - 좌표는 기저벡터를 선형조합하여 그 벡터를 나타내기 위한 **계수 벡터**를 의미한다.

#### 변환행렬
- ![image](https://user-images.githubusercontent.com/35058063/173993429-1c753a86-26ff-4b1e-b488-1126ae78e3dd.png)
- ![image](https://user-images.githubusercontent.com/35058063/173993436-f21a3574-c356-4800-8ef0-0db953245512.png)
- ![image](https://user-images.githubusercontent.com/35058063/173993451-6329fec1-4e0f-4875-aca3-3f3b62351663.png)
- 기존의 기저벡터를 변환행렬을 통해 새로운 기저벡터를 생성
#### 좌표변환
- ![image](https://user-images.githubusercontent.com/35058063/173993494-785a89c8-46a4-41d2-b631-c8e5e9f4fbee.png)
- ![image](https://user-images.githubusercontent.com/35058063/173993684-a6f45ed2-ea39-478d-b8c5-389fb84ea67c.png)
- ![image](https://user-images.githubusercontent.com/35058063/173993721-afe110de-4df5-4e30-b312-8022c949e156.png)
- ![image](https://user-images.githubusercontent.com/35058063/173993749-1ff6b493-b1cb-496c-bf4e-d8f883fd3bc0.png)
   - 벡터 x의 기저벡터 {e1, e2} -> 좌표 x_e ; 새로운 기저벡터 {g1, g2} -> 좌표 x_g
   - A의 역행렬 T를 변환행렬이라 한다.

