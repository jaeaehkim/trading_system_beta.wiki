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
## 선형독립과 선형 연립방정식
- ![image](https://user-images.githubusercontent.com/35058063/173974321-214fb7dc-34e5-4cbc-bd6c-c6af51bc067d.png)

## 선형종속의 경우
