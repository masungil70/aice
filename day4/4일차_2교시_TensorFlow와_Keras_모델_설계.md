# 4일차 2교시. TensorFlow와 Keras 모델 설계

## 1. 학습 흐름과 목표

### 이번 시간 전체 흐름

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["입력 특성 개수 확인"] --> B["문제 유형 확인"]
    B --> C["입력층과 은닉층 설계"]
    C --> D["출력층과<br/>활성화 함수 선택"]
    D --> E["Keras 코드로<br/>모델 구성"]
    E --> F["model.summary()로<br/>구조 확인"]
~~~

### 학습 목표

수업을 마치면 다음을 할 수 있다.

- TensorFlow와 Keras의 관계를 설명한다.
- 입력 특성 수에 맞게 입력 형태를 정한다.
- `Sequential`, `Input`, `Dense`, `Dropout`, `BatchNormalization`의 역할을 설명한다.
- 층을 목록으로 넣는 방법과 `add()`로 하나씩 추가하는 방법으로 모델을 만든다.
- 회귀와 분류 문제에 맞는 출력층을 고른다.
- `model.summary()`에서 층의 출력 형태와 파라미터 수를 읽는다.

### 수업 순서

1. TensorFlow와 Keras의 관계
2. 신경망 입력 형태 정하기
3. `Sequential`, `Input`, `Dense`, `Dropout`
4. 문제 유형에 맞는 출력층
5. Keras 모델 구조 코드 작성
6. `model.summary()` 읽기
7. `add()`로 모델 만들기, `BatchNormalization`, 출력층 바꿔 보기
8. 직접 풀어 보기
9. 핵심 내용 정리와 확인 문제

## 2. TensorFlow와 Keras

TensorFlow는 신경망을 계산하고 학습하는 데 사용하는 딥러닝 도구다. Keras는 TensorFlow 안에서 신경망을 더 간단한 코드로 구성할 수 있도록 돕는 API다.

이번 시간에는 Keras로 신경망의 **층과 출력 형태**를 만든다. 모델의 학습 방법을 정하는 `compile()`과 실제 학습을 수행하는 `fit()`은 3교시와 4교시에서 다룬다.

| 이름 | 역할을 쉽게 말하면 |
|---|---|
| TensorFlow | 신경망 계산과 학습을 지원하는 도구 |
| Keras | 신경망 구조를 편리하게 만들고 다루는 인터페이스 |

## 3. 입력 자료의 형태 정하기

모델은 입력 자료의 특성 개수를 알아야 첫 층을 만들 수 있다.

예를 들어 자동차의 입력 특성으로 실린더 수, 배기량, 마력, 무게, 가속도, 연식, 제조국 인코딩값 2개를 사용한다면 입력 특성 수는 8개다. 한 행의 입력 형태는 숫자 8개를 담는 1차원이다.

| 자료 형태 | 의미 |
|---|---|
| `X.shape = (행 수, 특성 수)` | 여러 자료가 행으로 있고, 각 행에 특성이 있음 |
| `Input(shape=(8,))` | 한 자료에 특성 8개가 들어온다고 모델에 알림 |
| `None` in `model.summary()` | 한 번에 처리할 행 수는 정해 두지 않았다는 표시 |

`Input(shape=(8,))`에는 행 수를 넣지 않는다. 입력 특성 수만 넣는다. 예를 들어 자료가 400행이고 특성이 8개라면 `X.shape`는 `(400, 8)`이고 입력 형태는 `shape=(8,)`이다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart LR
    A["X: 여러 행"] --> B["한 행 선택"]
    B --> C["특성 8개"]
    C --> D["Input(shape=(8,))"]
~~~

## 4. Keras 주요 구성 요소

### 4.0 불러오는 두 가지 방법

TensorFlow는 처음 불러올 때 시간이 조금 걸리고 안내 메시지가 나올 수 있다. 다음 두 방법은 같은 기능을 불러온다.

| 방법 | 불러오기 | 사용하는 모양 |
|---|---|---|
| 묶음으로 불러오기 | `from tensorflow import keras`<br>`from tensorflow.keras import layers` | `keras.Sequential`, `keras.Input`, `layers.Dense` |
| 필요한 것만 불러오기 | `from tensorflow.keras import Sequential, Input`<br>`from tensorflow.keras.layers import Dense, Dropout` | `Sequential`, `Input`, `Dense`, `Dropout` |

이 교재는 첫 번째 방법을 주로 쓰고, 5교시와 6교시 실습에서는 두 번째 방법을 쓴다. 다른 사람의 코드에 `Input`이 `tensorflow.keras.layers`에서 불러와져 있어도 같은 것이다.

### 4.1 `Sequential`

`Sequential`은 층을 앞에서 뒤로 순서대로 쌓는 모델이다. 입력에서 시작해 은닉층을 거쳐 출력층으로 이동하는 구조에 알맞다.

### 4.2 `Input`

`Input`은 한 자료에 들어오는 특성의 형태를 모델에 알려 준다. 입력 특성이 8개라면 `keras.Input(shape=(8,))`로 작성한다.

### 4.3 `Dense`

`Dense`는 이전 층의 출력과 현재 층의 모든 뉴런이 연결되는 층이다.

| 설정 | 뜻 | 예 |
|---|---|---|
| `units` | 이 층의 뉴런 수 | `Dense(64)`는 뉴런 64개 |
| `activation` | 층의 출력에 적용할 활성화 함수 | 은닉층에서 `"relu"` |
| `name` | 층에 붙이는 알아보기 쉬운 이름 | `name="hidden_1"` |

뉴런 수를 늘리면 모델이 더 많은 관계를 표현할 수 있지만, 계산량도 늘어난다. 뉴런 수가 많다고 언제나 결과가 좋아지는 것은 아니다.

은닉층 수와 뉴런 수에는 정해진 답이 없다. 다음 순서로 정한다.

1. 은닉층 1~2개, 뉴런 16~64개 정도의 작은 구조로 시작한다.
2. 학습 손실과 검증 손실이 모두 높으면 뉴런이나 층을 늘린다.
3. 학습 손실만 낮고 검증 손실이 높으면 구조를 줄이거나 Dropout을 넣는다.
4. 검증 손실이 비슷하면 더 작은 구조를 고른다.

은닉층의 뉴런 수는 이 교재처럼 64 → 32로 점점 줄이는 경우가 많지만 반드시 지켜야 하는 규칙은 아니다. 학습 손실과 검증 손실을 읽는 방법은 4교시에서 배운다.

### 4.4 `Dropout`

`Dropout`은 학습 중 일부 뉴런의 출력을 잠시 사용하지 않도록 해, 모델이 특정 뉴런에 지나치게 의존하는 것을 줄이는 방법이다.

- `Dropout(0.3)`은 학습 중 해당 층 입력의 약 30%를 무작위로 끈다.
- Dropout은 학습 중에 적용된다.
- 예측할 때는 전체 뉴런을 사용한다.
- Dropout 층 자체에는 학습할 가중치가 없다.

![학습할 때는 은닉 뉴런 10개 중 3개를 끄고 예측할 때는 10개를 모두 사용하는 Dropout 비교 그림](images/keras_dropout.png)

끄는 뉴런은 배치마다 새로 고른다. 그림에서는 3개를 껐지만, 뉴런마다 30% 확률로 정하므로 실제 개수는 매번 조금씩 다르다.

## 5. 문제 유형에 맞는 출력층

출력층은 모델이 최종적으로 어떤 값을 내야 하는지에 맞춘다.

| 문제 유형 | 출력층 예 | 의미 |
|---|---|---|
| 회귀 | `Dense(1, activation="linear")` | 연비나 집값처럼 숫자 하나 예측 |
| 이진 분류 | `Dense(1, activation="sigmoid")` | 양성 범주에 속할 확률 출력 |
| 다중 분류, 정수 정답 | `Dense(범주 수, activation="softmax")` | 범주별 확률 출력 |
| 다중 분류, 원-핫 정답 | `Dense(범주 수, activation="softmax")` | 범주별 확률 출력 |

![회귀는 뉴런 1개로 연비 27.4, 이진 분류는 뉴런 1개로 생존 확률 0.72, 다중 분류는 뉴런 3개로 확률 0.15, 0.72, 0.13을 출력하는 비교 그림](images/keras_output_layer.png)

예를 들어 붓꽃 종류가 3개라면 다중 분류 출력층은 뉴런 3개를 사용한다. 출력값은 세 종류의 확률이며, 합은 1이 된다.

- `linear`: 계산값을 그대로 내보내므로 회귀에 사용한다.
- `sigmoid`: 0과 1 사이의 값을 만들어 이진 분류 확률로 해석할 수 있다.
- `softmax`: 여러 출력값을 범주별 확률로 바꾼다.

출력층의 활성화 함수와 손실함수의 조합은 다음 교시의 `compile()`에서 함께 정리한다.

## 6. 실습: 회귀 모델 구조 만들기

아래 코드는 자동차 연비 예측을 가정해 입력 특성 8개를 받고, 은닉층 2개를 거쳐 연비 숫자 1개를 출력하는 모델 구조를 만든다. 이 코드는 구조를 만드는 단계이며, 아직 모델을 컴파일하거나 학습하지 않는다.

~~~python
from tensorflow import keras
from tensorflow.keras import layers

# 한 행에 입력 특성이 8개 있다고 가정
n_features = 8

model = keras.Sequential(
    [
        keras.Input(shape=(n_features,), name="input"),
        layers.Dense(64, activation="relu", name="hidden_1"),
        layers.Dropout(0.3, name="dropout"),
        layers.Dense(32, activation="relu", name="hidden_2"),
        layers.Dense(1, activation="linear", name="output")
    ],
    name="car_mpg_regression"
)

model.summary()
~~~

### 코드 흐름

1. `n_features`에 입력 특성 수를 저장한다.
2. `Input(shape=(n_features,))`로 입력 형태를 정한다.
3. 첫 번째 은닉층에 뉴런 64개와 ReLU를 지정한다.
4. Dropout으로 학습 중 일부 연결 출력을 사용하지 않는다.
5. 두 번째 은닉층에 뉴런 32개와 ReLU를 지정한다.
6. 회귀 문제이므로 숫자 하나를 출력하는 층을 만든다.
7. `model.summary()`로 모델 구조를 확인한다.

## 7. `model.summary()` 읽기

### 7.1 층별 출력 형태와 파라미터 수

위 모델에서 층의 출력 형태와 파라미터 수는 다음과 같다. Keras 버전에 따라 표의 세부 표현은 달라질 수 있지만, 구조와 숫자의 의미는 같다.

| 층 | 출력 형태 | 파라미터 수 | 설명 |
|---|---|---:|---|
| Input | `(None, 8)` | 0 | 특성 8개를 받음 |
| Dense 64 | `(None, 64)` | 576 | 은닉 뉴런 64개 |
| Dropout | `(None, 64)` | 0 | 출력 형태를 유지하고 일부를 끔 |
| Dense 32 | `(None, 32)` | 2,080 | 은닉 뉴런 32개 |
| Dense 1 | `(None, 1)` | 33 | 숫자 하나를 출력 |
| 전체 |  | **2,689** | 학습할 수 있는 가중치와 편향의 합 |

`None`은 한 번에 몇 행을 넣을지 모델을 만들 때 고정하지 않았다는 뜻이다. 예를 들어 한 번에 32행을 넣으면 실제 입력은 `(32, 8)` 형태가 된다.

### 7.2 파라미터 수 계산

Dense 층은 입력값마다 가중치를 하나씩 가지고, 뉴런마다 편향 하나를 가진다.

$$
Dense\ 파라미터\ 수 = (입력\ 뉴런\ 수 + 1) \times 출력\ 뉴런\ 수
$$

| 층 | 계산 | 파라미터 수 |
|---|---:|---:|
| Dense 64 | `(8 + 1) × 64` | 576 |
| Dense 32 | `(64 + 1) × 32` | 2,080 |
| Dense 1 | `(32 + 1) × 1` | 33 |
| 합계 | `576 + 2,080 + 33` | 2,689 |

![특성 8개, 뉴런 64개, 32개, 1개로 이어지는 층과 각 Dense 층의 파라미터 수 576, 2080, 33을 계산한 그림](images/keras_params.png)

Dropout과 Input에는 학습할 가중치와 편향이 없으므로 파라미터 수가 0이다.

### 7.3 코드로 층별 정보 확인하기

`model.layers`에는 모델의 층이 순서대로 들어 있다. Input은 층 목록에 나오지 않는다.

~~~python
for layer in model.layers:
    print(layer.name, layer.output.shape, layer.count_params())

print("전체 파라미터 수:", model.count_params())
~~~

예상 결과:

~~~text
hidden_1 (None, 64) 576
dropout (None, 64) 0
hidden_2 (None, 32) 2080
output (None, 1) 33
전체 파라미터 수: 2689
~~~

`count_params()`는 파라미터 수를 알려 준다. 앞에서 손으로 계산한 576, 2,080, 33과 같다.

## 8. `add()`로 층을 하나씩 추가하기

빈 `Sequential`을 만든 뒤 `add()`로 층을 차례로 붙일 수도 있다. 5교시와 6교시 이진 분류 실습에서는 이 방법으로 문제마다 층을 하나씩 추가한다.

입력 크기는 직접 8이라고 쓰지 않고 **자료의 열 개수**에서 가져온다. 전처리에서 컬럼이 늘거나 줄어도 코드를 고칠 필요가 없다.

~~~python
import numpy as np
import tensorflow as tf
from tensorflow.keras import Sequential, Input
from tensorflow.keras.layers import Dense, Dropout

# 5행 8열인 연습용 입력 자료
X_sample = np.zeros((5, 8))

tf.keras.utils.set_random_seed(42)

add_model = Sequential()

input_dim = X_sample.shape[1]
print("입력 특성 수:", input_dim)

add_model.add(Input(shape=(input_dim,)))
add_model.add(Dense(units=64, activation="relu"))
add_model.add(Dropout(0.3))
add_model.add(Dense(units=32, activation="relu"))
add_model.add(Dense(units=1, activation="linear"))

print("층의 수:", len(add_model.layers))
print("전체 파라미터 수:", add_model.count_params())
~~~

예상 결과:

~~~text
입력 특성 수: 8
층의 수: 4
전체 파라미터 수: 2689
~~~

| 코드 | 의미 |
|---|---|
| `X_sample.shape[1]` | 자료의 열 개수. `shape[0]`은 행 개수다. |
| `(input_dim,)` | 원소가 하나인 튜플. 쉼표를 빼면 튜플이 아니라 숫자가 된다. |
| `Dense(units=64)` | `Dense(64)`와 같다. |
| `set_random_seed(42)` | 가중치의 시작값과 Dropout의 무작위 선택을 고정한다. |

신경망의 가중치는 무작위 값에서 시작하므로 실행할 때마다 결과가 달라진다. **모델을 만들기 전에** 시드를 정하면 같은 환경에서 비슷한 결과를 다시 얻을 수 있다.

주피터에서 `add()`가 있는 셀을 두 번 실행하면 **층이 한 번 더 붙는다.** 구조가 이상하면 빈 `Sequential()`을 만드는 셀부터 다시 실행한다.

### 8.1 `BatchNormalization` 층 넣기

`BatchNormalization`(배치 정규화)은 앞 층의 출력을 배치마다 평균 0, 표준편차 1에 가깝게 맞춘 뒤 다음 층으로 넘긴다. 층을 지나는 값의 크기가 고르게 유지되어 학습이 안정되는 데 도움을 줄 수 있다. 보통 `Dense` 층 뒤에 넣는다.

~~~python
from tensorflow.keras.layers import BatchNormalization

bn_model = Sequential(name="with_batch_norm")
bn_model.add(Input(shape=(input_dim,)))
bn_model.add(Dense(64, activation="relu", name="hidden_1"))
bn_model.add(BatchNormalization(name="batch_norm"))
bn_model.add(Dropout(0.3, name="dropout"))
bn_model.add(Dense(32, activation="relu", name="hidden_2"))
bn_model.add(Dense(1, activation="linear", name="output"))

for layer in bn_model.layers:
    print(layer.name, layer.count_params())

print("전체 파라미터 수:", bn_model.count_params())
~~~

예상 결과:

~~~text
hidden_1 576
batch_norm 256
dropout 0
hidden_2 2080
output 33
전체 파라미터 수: 2945
~~~

Dropout과 달리 파라미터가 있다. 앞 층의 뉴런 하나마다 4개씩이므로 64 × 4 = 256개다. 그중 절반인 128개는 평균과 분산의 기록으로, 역전파로 학습하지 않는다. `summary()`에서는 `Non-trainable params: 128`로 표시된다.

| 층 | 주된 목적 | 파라미터 | 예측할 때 |
|---|---|---|---|
| `Dropout` | 과적합 줄이기 | 없음 | 끄지 않고 전체 뉴런 사용 |
| `BatchNormalization` | 학습 안정화 | 뉴런 수 × 4 | 학습 중 기록한 평균과 분산 사용 |

## 9. 출력층 바꿔 보기

앞의 모델은 회귀 구조다. 출력층을 문제 유형에 맞춰 바꾸면 분류 구조가 된다. 아래 코드는 구조의 차이를 보여 주는 예이며, 앞의 회귀 모델 코드와 섞어 실행하는 것이 아니라 각각 별도의 모델을 만든다.

### 이진 분류 구조

~~~python
binary_model = keras.Sequential(
    [
        keras.Input(shape=(8,)),
        layers.Dense(64, activation="relu"),
        layers.Dropout(0.3),
        layers.Dense(32, activation="relu"),
        layers.Dense(1, activation="sigmoid")
    ],
    name="binary_classifier"
)

binary_model.summary()
~~~

### 다중 분류 구조

범주가 3개일 때 출력 뉴런도 3개로 둔다.

~~~python
n_classes = 3

multi_model = keras.Sequential(
    [
        keras.Input(shape=(8,)),
        layers.Dense(64, activation="relu"),
        layers.Dropout(0.3),
        layers.Dense(32, activation="relu"),
        layers.Dense(n_classes, activation="softmax")
    ],
    name="multiclass_classifier"
)

multi_model.summary()
~~~

### 다중 분류 확률을 범주 번호로 바꾸기

`softmax` 출력층은 자료 한 개에 대해 범주별 확률을 돌려준다. 예를 들어 `[0.15, 0.72, 0.13]`이면 두 번째 범주의 확률이 가장 크다. 배열 위치는 0부터 세므로 예측 범주 번호는 `1`이다. 여러 자료의 결과에서는 `axis=1`로 각 행의 가장 큰 확률 위치를 찾는다.

~~~python
import numpy as np

probabilities = np.array([
    [0.80, 0.10, 0.10],
    [0.15, 0.72, 0.13],
    [0.05, 0.25, 0.70]
])

predicted_classes = np.argmax(probabilities, axis=1)
print(predicted_classes)
~~~

예상 결과:

~~~text
[0 1 2]
~~~

이 결과는 예측 범주의 번호다. 번호를 `Adelie`, `Chinstrap`, `Gentoo` 같은 이름으로 읽으려면 학습 때 사용한 레이블 인코더의 범주 순서를 확인한다. 이 실습 흐름은 4일차 6교시와 다중 분류 모의고사에서 다시 사용한다.

## 10. 직접 풀어 보기

1. 특성이 5개인 자료로 집값을 예측하는 모델을 목록 방식으로 만든다. 은닉층은 뉴런 32개와 16개, 활성화 함수는 ReLU이고, 두 은닉층 사이에 비율 0.2인 Dropout을 넣는다.
2. 1번 모델의 전체 파라미터 수를 손으로 계산하고 `count_params()`로 확인한다.
3. 행이 20개, 열이 6개인 `X_new = np.zeros((20, 6))`에 맞는 다중 분류 모델을 `add()`로 만든다. 은닉층은 뉴런 16개와 ReLU, 범주는 4개다. 층별 이름과 출력 형태를 출력한다.

### 정답과 해설

~~~python
# 1. 회귀 모델
house_model = keras.Sequential([
    keras.Input(shape=(5,)),
    layers.Dense(32, activation="relu"),
    layers.Dropout(0.2),
    layers.Dense(16, activation="relu"),
    layers.Dense(1, activation="linear")
], name="house_price")

# 2. (5+1)*32 + (32+1)*16 + (16+1)*1
print("손 계산:", (5 + 1) * 32 + (32 + 1) * 16 + (16 + 1) * 1)
print("모델   :", house_model.count_params())

# 3. 범주가 4개인 다중 분류 모델
X_new = np.zeros((20, 6))

class_model = Sequential(name="four_classes")
class_model.add(Input(shape=(X_new.shape[1],)))
class_model.add(Dense(16, activation="relu", name="hidden"))
class_model.add(Dense(4, activation="softmax", name="output"))

for layer in class_model.layers:
    print(layer.name, layer.output.shape)
~~~

예상 결과:

~~~text
손 계산: 737
모델   : 737
hidden (None, 16)
output (None, 4)
~~~

집값은 숫자 하나이므로 출력 뉴런은 1개이고 활성화 함수는 linear다. 범주가 4개인 다중 분류는 출력 뉴런 4개와 softmax를 사용한다.

## 11. 자주 하는 실수와 확인 문제

### 자주 하는 실수

| 실수 | 바르게 확인할 점 |
|---|---|
| `Input(shape=(400, 8))`로 작성한다. | 400은 행 수다. 한 행의 특성이 8개라면 `shape=(8,)`이다. |
| `add()`가 있는 셀을 여러 번 실행한다. | 층이 계속 추가되므로 빈 `Sequential()`부터 다시 만든다. |
| Dense의 숫자가 입력 특성 수라고 생각한다. | `Dense(64)`의 64는 해당 층의 출력 뉴런 수다. |
| 회귀와 분류에 같은 출력층을 사용한다. | 숫자 예측과 범주 예측은 출력 뉴런 수와 활성화 함수가 다르다. |
| Dropout이 뉴런을 영구적으로 삭제한다고 생각한다. | 학습 중 일부 출력을 무작위로 끄며, 예측 때는 전체를 사용한다. |
| Dropout 파라미터가 Dense처럼 있다고 생각한다. | Dropout은 학습할 가중치가 없어 파라미터 수가 0이다. |
| `model.summary()`의 `None`을 오류라고 생각한다. | 입력 행 수를 고정하지 않았다는 뜻이다. |

### 확인 문제

1. TensorFlow와 Keras는 각각 어떤 역할을 하는가?
2. 특성이 12개인 자료에 맞는 입력 형태는 무엇인가?
3. `Dense(32, activation="relu")`에서 32는 무엇을 뜻하는가?
4. Dropout은 학습 중 어떤 역할을 하는가?
5. 연비를 예측할 때 출력층은 어떻게 구성하는가?
6. 정답 범주가 4개인 다중 분류에서 출력 뉴런은 몇 개가 필요한가?
7. `model.summary()`의 `None`은 무엇을 뜻하는가?
8. 입력 뉴런 8개에서 출력 뉴런 64개인 Dense 층의 파라미터 수는 얼마인가?
9. `X_train_scaled`의 특성 수를 `input_dim`에 저장하는 코드를 작성하시오.
10. `model`에 비율 0.3인 Dropout 층을 추가하는 코드를 `add()`로 작성하시오.

### 정답과 설명

1. TensorFlow는 딥러닝 계산과 학습을 지원하고, Keras는 신경망을 쉽게 구성하고 다루도록 돕는다.
2. `Input(shape=(12,))`이다. 한 행의 특성 수를 넣는다.
3. 해당 Dense 층의 뉴런 수, 즉 출력값의 개수다.
4. 일부 출력을 잠시 끄며 특정 뉴런에 지나치게 의존하는 것을 줄인다.
5. 보통 `Dense(1, activation="linear")`로 숫자 하나를 출력한다.
6. 4개다. 범주별 확률 하나씩 출력한다.
7. 한 번에 처리할 행 수가 정해져 있지 않다는 뜻이다.
8. `(8 + 1) × 64 = 576`개다. 각 뉴런의 편향도 포함한다.
9. `input_dim = X_train_scaled.shape[1]`
10. `model.add(Dropout(0.3))` 또는 `model.add(layers.Dropout(0.3))`

## 수업 마무리 요약

입력 특성 수와 문제 유형을 확인해 층과 출력층을 구성하고, summary로 출력 형태와 파라미터 수를 읽었다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["특성 수 확인"] --> B["입력 형태 지정"]
    B --> C["은닉층과<br/>Dropout 구성"]
    C --> D["문제에 맞는<br/>출력층 선택"]
    D --> E["summary로 구조 확인"]
~~~

## 12. 다음 교시와 연결

이번 시간에는 입력 형태와 층, 출력층을 정해 모델 구조를 만들었다. 다음 교시에는 `compile()`에서 옵티마이저, 손실함수, 평가 지표를 설정하고 학습 준비를 마친다.
