# Motivation
- ML Model을 학습시키고 Real World에서 좋은 퍼포먼스를 보이기 위해선 데이터가 가장 중요하다. 이것은 인간이 학습하는 방식과 다르지 않다. 일단, 좋은 교재가 있어야 한다.
- 가장 Raw한 '비구조화된 금융 데이터'에서 Bar(구조화된 데이터 형태, Table의 row)로 변환하는 과정을 소개한다. 
- 핵심은 Bar와 ML model간의 연결이다. 금융에 ML을 적용하려는 대부분의 사람들이 놓치는 부분은 ML Model의 대전제이다.
- ML Model의 대전제는 데이터가 IID(Independent and identically distributed)한 상태여야 한다는 것이다. 
- Bar를 IID화 시키면서도 데이터에 있는 시그널을 유지시킬 수 있는 방법에 대해 소개한다.

# Essential Types of Financial Data
## Financial raw data
- 기초데이터 : 감독 기관 제출 데이터, 대부분 재무제표. 백필링(backfilled) & 수정값(reinstated value)의 심각한 오류가 많아서 point in time 처리를 해줘야 함.
- 시장데이터 : 거래소에서 발생하는 모든 데이터. FIX 메세지를 통해 모든 거래 사항 재구성 가능, 하루에 10TB씩 쌓임
- 분석데이터 : 기초, 시장, 대체 또는 다른 종합 데이터로 부터 파생된 데이터 ex) 수익 예측, 뉴스 분석, 신용 평가 데이터
- 대체데이터 : 비즈니스 프로세스, 센서, 위성 데이터 등. 차별점 : 최초 정보. 분명 시그널을 찾아내면 메리트는 있으나 비용이 클 것이라는 점에서 Trade-off
# Bars
- 구조화 되지 않은 위의 데이터를 구조화 시킨 상태를 말한다. 구조화는 'Table'과 같은 상태라고 보고 Bar는 Table의 row를 의미. 
- 흔히, API를 통해서 주는 모든 가격 데이터들이 Bar 형태를 띄고 있음.
## Standard Bars
### Time Bars
- Time Bar의 경우 고정된 시간 간격으로 정보를 추출하고, 보편적으로 사용되어서 간편함
- 데이터 : timestamp, ohlcv, vwap
- 문제점 : 중요한 정보가 있는 구간에선 많은 거래가 이뤄진다. 하지만 Time Bar는 이를 고려하지 않고 모든 시간 단위에 따라 일정한 중요도를 부여해 signal이 왜곡된다.
### Tick Bars
- 거래 체결일 발생하는 시점마다 정보를 추출함. 체결 단위로는 원소 데이터.
- 문제점 : 매우 큰 이상치가 존재함. 예를들어, 동시호가의 경우 요청만 쌓이고 거래는 일어나지 않으며 최종적으로는 하나의 bar로 처리됨.
### Volume Bars
- Tick Bars를 기준으로 Mandelbrot & Taylor (1967)은 표본 추출을 거래 건수의 함수로 수행하면 IID한 데이터 형태로 바꿀 수 있음을 주장하.
- 위의 이론을 바탕으로 예를 들어보면, 거래 건수 1만개가 발생하는 순간마다 추출을 하여 Bars를 구성함. 그렇게 되면 옆에 Timestamp는 비주기적인 형태가 됨. Volume Bars는 Time/Tick Bars에 비해 데이터가 IID화 되며 ML Model에 적용할 수 있는 상태가 됨.
### Dollar Bars
- 어떤 함수를 통해서 추출을 하면 IID한 형태로 만들 수 있다는 것을 앎. 물론, 퀀트 모델과 같이 이론적 근거가 있는 추출 방법을 써야함.
- 근거
    1) 실질적으로 주식을 거래하는 사람 입장에선 '거래 개수'가 중요한 것이 아니라 '거래 금액'이기 때문에 '거래 금액' 기반 추출이 더 질 좋은 데이터를 만들어 냄
    2) 주식의 경우 회사 사정에 따라 액면분할, 발행주식수 변경이 된다. 코인의 경우도 더 찍어낼 수 있다. 해당 volume을 constant하게 하는 경우 왜곡 가능.
- 이런 근거에 따라 실제로 IID를 체크해보면 Volume Bars 보다 좋게 나옴
## Information-Driven Bars
- 이전엔 거래량, 거래금액으로 추출하는 함수를 구성하였다면 이번엔 정보를 좀 더 입체적으로 파악하는 함수를 통해 표본을 추출하는 것으로 세계관을 확장시킬 수 있다.
- 정보의 양을 어떻게 정량화 시킬 것인지가 핵심이고, 이전엔 거래량,거래금액이 Constant였다면 조금 더 Dynamic하게 바뀌었다고 이해하면 됨.
### Tick Imbalance Bars
````For any given $t$, where $p_t$ is the price associated with $t$ and $v_t$ is volume, the tick rule $b_t$ is defined as:````
> `$$b_t = \begin{cases} b_{t-1}, & \mbox{if } \Delta p_t\mbox{=0} \\ |\Delta p_t| / \Delta p_{t}, & \mbox{if } \Delta p_t \neq\mbox{0} \end{cases}$$`

### Volume/Dollar Imbalance Bars
```
num_prev_bars = 3
expected_num_ticks_init = 100000
expected_num_ticks = expected_num_ticks_init
cum_theta = 0
num_ticks = 0
imbalance_array = []
imbalance_bars = []
bar_length_array = []
for row in data.rows:
    # Track high,low,close, volume info  
    num_ticks += 1
    tick_rule = get_tick_rule(price, prev_price)
    volume_imbalance = tick_rule * row['volume']
    imbalance_array.append(volume_imbalance)
    cum_theta += volume_imbalance
    if len(imbalance_bars) == 0 and len(imbalance_array) >= expected_num_ticks_init:
        expected_imbalance = ewma(imbalance_array, window=expected_num_ticks_init)
       
    if abs(cum_theta) >= expected_num_ticks * abs(expected_imbalance):
        bar = form_bar(open, high, low, close, volume)
        imbalance_bars.append(bar)
        bar_length_array.append(num_ticks)
        cum_theta, num_ticks = 0, 0
        expected_num_ticks = ewma(bar_lenght_array, window=num_prev_bars)
        expected_imbalance = ewma(imbalance_array, window = num_prev_bars * expected_num_ticks)
```
### Tick Runs Bars
### Volume/Dollar Runs Bars
# Sampling Features
## Sampling for Reduction
## Event-Based Sampling
### The CUSUM Filter
### Volume/Dollar Imbalance Bars
### Tick Runs Bars
### Volume/Dollar Runs Bars
# Sampling Features
## Sampling for Reduction
## Event-Based Sampling
### The CUSUM Filter> * 