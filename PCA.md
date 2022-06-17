 # PCA를 위한 수학적 개념
## 1차원 근사
### N=3 point 예제
#### 1) 2차원 평면 위에 3개의 2차원 벡터 a1,a2,a3 (N=3) 존재. 2) 원점을 지나면서 3개의 point와 가장 가까이 있는 직선을 만듦. Q) 직선의 방향을 나타내는 단위벡터 w는?
- **벡터 w와 점 a_i의 거리의 제곱**
   - ![image](https://user-images.githubusercontent.com/35058063/174199477-5f800c50-a542-4289-aa44-30c0eab16cc9.png)
- **벡터 a1, a2, a3를 행벡터로 가지는 행렬 A**
   - ![image](https://user-images.githubusercontent.com/35058063/174199526-18c435f7-75a3-466a-88a3-b54ab6358e62.png)
- **행벡터 놈의 제곱합 == 행렬의 놈 제곱**
  - ![image](https://user-images.githubusercontent.com/35058063/174199586-7d423932-8840-44b2-b872-2f8425ebe32b.png)
- **A 행렬은 고정이므로 거리 최소화를 위해선 다음과 같이 문제 변형**
  - ![image](https://user-images.githubusercontent.com/35058063/174200454-2cd30c34-4ee0-4d1a-bd5d-8a4ee0b73983.png)
- **A 행렬 특이분해**
  - ![image](https://user-images.githubusercontent.com/35058063/174200666-351821b5-d820-470c-a70f-311c22a4727b.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200674-95dd1f10-3175-4b1e-8825-15f04d3d8a95.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200733-d285ed71-f563-4922-8727-d9e783db6141.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200743-296252dd-9806-4635-bccf-acb02a6bbbc0.png)
- **|Aw|의 계산**
  - ![image](https://user-images.githubusercontent.com/35058063/174200809-ad0dad2f-d2d8-46ef-997d-cfbfafc3937f.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200871-fe0fbaee-3377-483e-b481-c7fbf6a63ca6.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200889-a0b8507b-0f32-4679-b2f5-1b6e12008bbc.png)
- **Solution**
  - ![image](https://user-images.githubusercontent.com/35058063/174200938-f7d4bcc2-9fe6-49b1-b2c1-411288ffb974.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200944-85a869a8-246e-43b8-a9b5-a22de6ef0202.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174200950-70e6efe3-2928-4bd1-b1db-09f004927fe3.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174201116-ed1c8ec8-ee16-44ec-804e-3019b48bd283.png) ![image](https://user-images.githubusercontent.com/35058063/174201112-084b62bb-f723-459b-923d-ec27cf762db2.png)
  - 최소 거리 제곱의 합
    - ![image](https://user-images.githubusercontent.com/35058063/174201698-c93f2510-3d42-4ae3-8194-a03a52b7f0a1.png)

### N 일반화
- **|Aw|의 계산**
  - ![image](https://user-images.githubusercontent.com/35058063/174202238-072931b3-0671-41b5-bbee-7067480f979d.png)
- **분산행렬의 고유분해**
  - ![image](https://user-images.githubusercontent.com/35058063/174202518-67048677-5fb8-47af-9a37-ad8f70fd6fd1.png)
    - M은 특잇값 개수
- **문제 정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174204694-53a6f48e-5ddf-412c-8980-44be07f7bcee.png)
    - w를 고유벡터 v1으로 하는 경우가 가장 큰 값을 가짐

### 랭크-1 근사 문제(rank-1 approximation problem)
- **a_i를 w에 투영한 벡터**
  - ![image](https://user-images.githubusercontent.com/35058063/174204851-bd324e7f-1e82-40c7-acde-a83ea32a33b4.png)
     - N개의 M차원 벡터 a_i를 w vector space에 투영하여 N개의 1차원(w vector space 관점) 벡터를 만들 수 있음
- **랭크-1 근사 행렬**
  - ![image](https://user-images.githubusercontent.com/35058063/174205001-16ed77b0-19f5-4338-ae52-630a85d17bf1.png)
- **w 벡터를 구하기 위한 문제 정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174205177-92c61ec8-073c-41e3-adfb-37974c18f360.png)

## K차원 근사
- **설명**
  - ![image](https://user-images.githubusercontent.com/35058063/174205287-3709fe58-0415-423a-8f70-d9f70e97bf73.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174205354-c3b41804-ec51-40af-8cc6-3e19646b0419.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174205400-585fa981-9247-4e7d-8f69-ba53903f86ee.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174205455-1601e9bb-207e-4ab2-9251-b8f9ff45dbeb.png)
- **기저벡터행렬 W**
  - ![image](https://user-images.githubusercontent.com/35058063/174205531-163a2569-f5dd-421d-bf72-3feea4a8ed6a.png)
- **W vector space에 투영**
  - ![image](https://user-images.githubusercontent.com/35058063/174205594-63913536-6161-469d-8a7d-281a0c469e2a.png)
- **행렬 A 정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174205629-6652f1ea-fbcc-438b-b424-cb445ddfe141.png)
- **모든 점들과의 거리 제곱합**
  - ![image](https://user-images.githubusercontent.com/35058063/174205803-7883a0ed-141c-4784-bcb0-109d0a9d5cab.png)
- **거리 제곱합 최소화 문제 재정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174205939-4f96402e-e32f-4d35-a227-7a5ebaabe898.png)
- **분산행렬의 고유분해**
  - ![image](https://user-images.githubusercontent.com/35058063/174206036-a006f579-2146-43ac-a122-e223d980ec6f.png)
- **Solution**
  - 가장 큰 K개의 특잇값에 대응하는 오른쪽 특이벡터가 기저벡터일 때 가장 값이 커진다
  - 가장 큰 특잇값 sigma1에 K개를 모두 대응하지 못하는 이유 -> 기저벡터이므로 선형독립성을 유지해야 함.
### 랭크-K 근사 문제(rank-1 approximation problem)
- **목표**
  - 위의 값을 가장 크게하는  K개의 0벡터가 아닌 직교하는 단위벡터 w_k를 찾는 것
- **W vector space 투영벡터**
  - ![image](https://user-images.githubusercontent.com/35058063/174206424-9b045eb0-cbce-47c0-b0bb-5005e3301cef.png)
- **투영벡터를 활용한 랭크-K 근사행렬**
  - ![image](https://user-images.githubusercontent.com/35058063/174206481-8e2ab83b-da49-444f-82e6-fece0cd390de.png)
- **w vector를 구하기 위한 문제 정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174206540-b5cdc192-4e0a-42a4-a7ad-980ae87dc93a.png)

# PCA
## Concept 설명
- PCA(Principal Component Analysis)는 주성분 분석이라고 하며 **고차원 데이터 집합을 차원축소(dimension reduction)하여 더 낮은 차원의 데이터 집합**으로 만드는 작업이며, 이는 복잡한 데이터를 핵심 원인 몇 가지로 설명할 수 있다는 뜻으로 해석된다.
- N개의 Feature가 있을 경우 N개의 상호작용 효과(결합효과)가 있는 경우는 **조합된 Feature**가 필요하다는 의미가 된다. 과최적화가 아닌 경우를 제외하고는 이런 **조합된 Feature**는 데이터의 기저에 숨어있지만 측정 값을 결정짓는 **잠재변수(latent variable)**이라고 한다.
- PCA는 잠재변수와 측정 값이 선형적인 관계로 연결되어 잇다고 가정한다. 
   - 잠재변수가 아닌 기존 데이터 변수와 선형적인 관계로 연결되어 있다고 가정하진 않음에 주의
   - 수학적 표현 (u_i : 잠재변수, x_i가 표본)
     - ![image](https://user-images.githubusercontent.com/35058063/174207256-571dcf0c-5a78-47e7-8136-efa3dfadce76.png)
     - ![image](https://user-images.githubusercontent.com/35058063/174207283-b9681ceb-93da-40da-9b2a-700bab642368.png)

- PCA의 차원 축소 == 로우-랭크 근사문제(low-rank approximation)
  - 문제를 쉽게 풀기 위한 제한 조건이 있는 경우 (원점 지나는 Case)
    - ![image](https://user-images.githubusercontent.com/35058063/174207448-313f9c0a-2c11-4a88-a2e5-7c62e6e5427b.png)
  - 원점 지나지 않는 경우도 포함한 Case
    - ![image](https://user-images.githubusercontent.com/35058063/174207517-311da4b7-0473-414b-b6c0-6a68c6feb668.png)
  - Solution
    - ![image](https://user-images.githubusercontent.com/35058063/174207563-6610661d-147b-420a-b7db-5ef6cc0eb117.png)

## 수학적 설명
- **표본**
  - ![image](https://user-images.githubusercontent.com/35058063/174207671-42be1991-e3ea-486a-bac7-b120fc30fd8a.png)
     - x vector = M x 1
- **변환 행렬**
  - ![image](https://user-images.githubusercontent.com/35058063/174207760-e1d112f0-39ac-4c11-bc49-2da2a69c6fe1.png)
    - 표본을 K(<M)차원으로 축소하면서 최대한 정보를 유지
- **각 열벡터 x에 대한 표현**
  - ![image](https://user-images.githubusercontent.com/35058063/174207841-2cfd59a5-10c7-4da5-9a34-4568f0d7295b.png)
- **모든 열벡터 x에 대한 행렬을 사용한 표현**
  - ![image](https://user-images.githubusercontent.com/35058063/174207909-87efbe1e-e02d-48c4-b980-1a38f5e8f3d4.png)
    - X 행렬은 x_i를 행으로 가지는 행렬, X^ 행렬은 x^_i를 행으로 가지는 행렬
- **역변환 행렬**
  - ![image](https://user-images.githubusercontent.com/35058063/174208999-4b943f6d-0bc7-4134-8d7f-939c15b6341e.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209078-300d53df-f9ec-4a5d-8c28-09c52f1e2de8.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209118-15809107-0a97-4dbe-8ed2-010d2ac994d2.png)
- **역변환 행렬 가정하고 문제 재정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174209592-3fa01a2f-0190-433a-8152-574dd2570f36.png)
- **목적함수 최소화 조건 찾기**
  - ![image](https://user-images.githubusercontent.com/35058063/174209753-c959569b-b15d-4307-8f8f-71852d767acd.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209835-d0aaded6-b17a-4637-9f03-f89a4c3cd12c.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209884-2109b552-38a5-4d44-a6ff-94015f1386e0.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209923-f939c332-ea21-434f-ba95-f2339291f383.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174209977-ad8e9ef3-4200-4347-940a-8a7f44467613.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174210013-3f99bc5a-ca11-4dbb-86ac-1ca026f6045a.png) 
     - 이론적으로는 온전한 Identity 행렬이나 실제 데이터 상에선 그렇지 않음
- **문제 재정의**
  - ![image](https://user-images.githubusercontent.com/35058063/174210331-a6f1c123-eb5d-465c-ae19-6f5e777b79fb.png)
  - ![image](https://user-images.githubusercontent.com/35058063/174210403-18a5bc38-10e6-4519-b78c-1ce828ca598a.png)
    - **X는 known이므로 최적화 기법을 활용해서 Minimize 하는 W를 찾으면 된다.**







