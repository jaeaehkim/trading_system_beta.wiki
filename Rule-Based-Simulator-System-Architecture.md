# Motivation
- 초기
- 확장
# Simulator System
![image](https://user-images.githubusercontent.com/35058063/174716731-eeccd1d0-5f60-4184-940a-f630666364f1.png)
![image](https://user-images.githubusercontent.com/35058063/174716756-a2fa1c06-ed01-4ab7-a77f-6bf94833079c.png)
# Directory Structure
```
├── .git
├── analysis
│   ├── engine.py
│   ├── schema.json
│   ├── utils.py
│   ├── __init__.py
│   └── __pycache__
├── app
│   ├── app.py
│   ├── request.json
│   └── __pycache__
├── dataloader
│   ├── mongo_dataloader.py
│   ├── mongo_server.py
│   └── __pycache__
├── logs
│   ├── config.py
│   ├── handler.py
│   ├── logfiles
│   │   ├── agent.log
│   │   ├── all.log
│   │   └── trade.log
│   ├── logger.py
│   └── __pycache__
├── requirements
│   ├── requirements_220406.txt
│   ├── requirements_220412.txt
│   ├── requirements_220517.txt
│   └── TA_Lib-0.4.24-cp38-cp38-win_amd64.whl
├── simulator
│   ├── base
│   │   ├── agent.py
│   │   ├── config.py
│   │   ├── order.py
│   │   ├── trade.py
│   │   └── __pycache__
│   ├── cfg
│   │   ├── agent_config.json
│   │   ├── info_config.json
│   │   ├── order_config.json
│   │   └── trade_config.json
│   ├── engine.py
│   ├── utils.py
│   └── __pycache__
├── test
│   ├── analysis_test.py
│   ├── cal_logic_test.py
│   ├── es_test.py
│   └── https
│       └── portofolio_execute
│           ├── http-client.env.json
│           └── portofolio_execute.http
└── __pycache__
```