
# Motivation
- ML Model 실험의 체계적 파악의 필요성
   - 어떤 데이터를 이용해서 학습했는가?
   - 이 모델에서 사용된 Feature는 어떤 것이었는가?
   - 어떤 Parameter를 이용해서 학습했는가?
   - 실험 결과 관리, 모델 버전 관리, 모델 코드 관리
- 해결 방법
   - DB Architecture 밑바닥 부터 구성
   - mlflow와 같이 이미 고안된 솔루션 활용
# Overview
- **Tracking**
  - Code version (from an mlflow project)
  - Start & End Time
  - Source (from an mlflow project)
  - Parameters (key-value)
  - Metrics 
     - records and visualize metric's full history
  - Artifacts
     - output files any format.
       - image, model, data files
- **Project**
  - Name : human-readable
  - Entry Points
    - mlproject files
  - Enviroment
     - include all library dependencies by the project code 
     - Conda, Virtualenv, Docker Containers
- **Models**
  - time_created : UTC ISO 8601 format
  - run_id
  - signature (JSON)
  - input_example
  - databricks_runtime
  - mlflow_version
- **Model Registry**
  - Model
     - created from an experiment or run that is logged
  - Registered Model
  - ModelVersion
     - Same model name increments the version number
  - ModelStage
     - Staging / Production / Archived
  - Annotations and Descriptions
     - annotate the top-level model , using Markdown (description, relevant information, algo description, dataset employed )

# Ref
- Mlflow + ray : https://medium.com/distributed-computing-with-ray/ray-mlflow-taking-distributed-machine-learning-applications-to-production-103f5505cb88
- Async : https://www.youtube.com/watch?v=zAvWv_Wi0z0&list=TLPQMjgwNzIwMjI19aJ1ZCV9rw&index=1