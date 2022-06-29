# 변분법 (Calculus of Variations)
- 미적분학의 한 분야로, 일반 미적분학과는 달리 범함수를 다룬다. 이런 미적분학은 알려지지 않은 함수와 이 함수의 도함수를 다루는데, 주로, 어떠한 값을 최대화 하거나, 최소화하는 함수 모양이 어떻게 되는가를 다룬다.
## 범함수
![image](https://user-images.githubusercontent.com/35058063/176359230-66bb8678-a303-43c8-ba0d-3dc16f50dd56.png)
![image](https://user-images.githubusercontent.com/35058063/176359277-85662146-e363-4735-bac5-524273e7973c.png)
- 함수를 입력 받아서 실수를 출력하는 것
- 기댓값, 엔트로피 등에서 많이 활용 됨
![image](https://user-images.githubusercontent.com/35058063/176359310-361d30a7-9fb2-4210-81e1-8a7d5386a862.png)
- 대부분 정적분으로 계산되고 활용됨

## 범함수의 테일러 전개
### F : 단변수 함수
![image](https://user-images.githubusercontent.com/35058063/176359401-33161214-be05-42b2-89a8-97d14c500587.png)
### F : 다변수 함수
![image](https://user-images.githubusercontent.com/35058063/176359474-ec4ee30d-49d4-45c7-a90d-e14fe6fea7ed.png)
- 실수 벡터를 입력받아 실수를 출력하는 함수에 대한 테일러 전개
### F : 범함수
- 모델링 확장
  - ![image](https://user-images.githubusercontent.com/35058063/176359858-82d9f21a-7ef2-4f5d-99f0-9a567d5862ea.png)
  - ![image](https://user-images.githubusercontent.com/35058063/176359877-2ab191c1-7609-4185-a8b2-c6d4d08ab201.png)
- 기존 식 변형
  - ![image](https://user-images.githubusercontent.com/35058063/176359922-e5b4dae6-fee9-4875-bb33-3c0c6989df18.png)
- 범함수의 테일러 전개
  - ![image](https://user-images.githubusercontent.com/35058063/176360002-ea341e91-4f01-4748-a95a-77e4209b0649.png)
    - y(x_i), epsilon sequence를 하나의 함수로 치환
    - 함수를 입력 받아 실수를 출력하는 함수에 대한 테일러 전개

## 범함수와 도함수
### 범함수의 도함수
![image](https://user-images.githubusercontent.com/35058063/176362261-a6aeeeaf-1614-4948-ba03-5d2742a667fd.png)
### 적분형 범함수의 도함수
![image](https://user-images.githubusercontent.com/35058063/176362138-171c73a6-25c7-4378-9ea1-e778ff29d60f.png)
![image](https://user-images.githubusercontent.com/35058063/176362120-b4065a09-309c-41b8-b5b7-2d4d5e2c8a46.png)
### 오일러 라그랑주 공식
![image](https://user-images.githubusercontent.com/35058063/176362349-3432a990-07c2-4d86-ba1b-c4515cfd427f.png)
![image](https://user-images.githubusercontent.com/35058063/176362355-bfa0bb07-a838-452d-9313-7d6b661ecbe0.png)
- 범함수 F의 함수 y에 대한 미분

## 최적제어
- ![image](https://user-images.githubusercontent.com/35058063/176362487-a31139a6-4a63-4822-8aed-0038d2497beb.png)
  - 일반함수 : 함수 f(x)가 가장 커지도록 혹은 작아지도록 하는 x를 찾아내는 조건
- ![image](https://user-images.githubusercontent.com/35058063/176362502-1dc87653-3bfa-48f8-89f1-cdf290d91a5e.png)
  - 범함수 : 범함수 F[y(x)]가 가장 커지도록 혹은 작아지도록 하는 y(x)를 찾아내는 조건


Ref
- https://en.wikipedia.org/wiki/Calculus_of_variations
- https://ko.wikipedia.org/wiki/%EB%B3%80%EB%B6%84%EB%B2%95