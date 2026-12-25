# 4일차 2교시. TensorFlow와 Keras 모델 설계

## 1. 학습 흐름과 목표

### 이번 시간 전체 흐름

~~~mermaid
flowchart TD
    A["입력 특성 개수 확인"] --> B["문제 유형 확인"]
    B --> C["입력층과 은닉층 설계"]
    C --> D["출력층과 활성화 함수 선택"]
    D --> E["Keras 코드로 모델 구성"]
    E --> F["model.summary()로 구조 확인"]
~~~

### 학습 목표

수업을 마치면 다음을 할 수 있다.

- TensorFlow와 Keras의 관계를 설명한다.
- 입력 특성 수에 맞게 입력 형태를 정한다.
- `Sequential`, `Input`, `Dense`, `Dropout`의 역할을 설명한다.
- 회귀와 분류 문제에 맞는 출력층을 고른다.
- `model.summary()`에서 층의 출력 형태와 파라미터 수를 읽는다.

### 수업 순서

1. TensorFlow와 Keras의 관계
2. 신경망 입력 형태 정하기
3. `Sequential`, `Input`, `Dense`, `Dropout`
4. 문제 유형에 맞는 출력층
5. Keras 모델 구조 코드 작성
6. `model.summary()` 읽기
7. 핵심 내용 정리와 확인 문제

## 2. TensorFlow와 Keras

TensorFlow는 신경망을 계산하고 학습하는 데 사용하는 딥러닝 도구다. Keras는 TensorFlow 안에서 신경망을 더 간단한 코드로 구성할 수 있도록 돕는 API다.

이번 시간에는 Keras로 신경망의 **층과 출력 형태**를 만든다. 모델의 학습 방법을 정하는 `compile()`과 실제 학습을 수행하는 `fit()`은 다음 교시에서 다룬다.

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
flowchart LR
    A["X: 여러 행"] --> B["한 행 선택"]
    B --> C["특성 8개"]
    C --> D["Input(shape=(8,))"]
~~~

## 4. Keras 주요 구성 요소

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

### 4.4 `Dropout`

`Dropout`은 학습 중 일부 뉴런의 출력을 잠시 사용하지 않도록 해, 모델이 특정 뉴런에 지나치게 의존하는 것을 줄이는 방법이다.

- `Dropout(0.3)`은 학습 중 해당 층 입력의 약 30%를 무작위로 끈다.
- Dropout은 학습 중에 적용된다.
- 예측할 때는 전체 뉴런을 사용한다.
- Dropout 층 자체에는 학습할 가중치가 없다.

## 5. 문제 유형에 맞는 출력층

출력층은 모델이 최종적으로 어떤 값을 내야 하는지에 맞춘다.

| 문제 유형 | 출력층 예 | 의미 |
|---|---|---|
| 회귀 | `Dense(1, activation="linear")` | 연비나 집값처럼 숫자 하나 예측 |
| 이진 분류 | `Dense(1, activation="sigmoid")` | 양성 범주에 속할 확률 출력 |
| 다중 분류, 정수 정답 | `Dense(범주 수, activation="softmax")` | 범주별 확률 출력 |
| 다중 분류, 원-핫 정답 | `Dense(범주 수, activation="softmax")` | 범주별 확률 출력 |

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

Dropout과 Input에는 학습할 가중치와 편향이 없으므로 파라미터 수가 0이다.

## 8. 출력층 바꿔 보기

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

```python
import numpy as np

probabilities = np.array([
    [0.80, 0.10, 0.10],
    [0.15, 0.72, 0.13],
    [0.05, 0.25, 0.70]
])

predicted_classes = np.argmax(probabilities, axis=1)
print(predicted_classes)
```

```text
[0 1 2]
```

이 결과는 예측 범주의 번호다. 번호를 `Adelie`, `Chinstrap`, `Gentoo` 같은 이름으로 읽으려면 학습 때 사용한 레이블 인코더의 범주 순서를 확인한다. 이 실습 흐름은 4일차 6교시와 다중 분류 모의고사에서 다시 사용한다.

## 9. 자주 하는 실수와 확인 문제

### 자주 하는 실수

| 실수 | 바르게 확인할 점 |
|---|---|
| `Input(shape=(400, 8))`로 작성한다. | 400은 행 수다. 한 행의 특성이 8개라면 `shape=(8,)`이다. |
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

### 정답과 설명

1. TensorFlow는 딥러닝 계산과 학습을 지원하고, Keras는 신경망을 쉽게 구성하고 다루도록 돕는다.
2. `Input(shape=(12,))`이다. 한 행의 특성 수를 넣는다.
3. 해당 Dense 층의 뉴런 수, 즉 출력값의 개수다.
4. 일부 출력을 잠시 끄며 특정 뉴런에 지나치게 의존하는 것을 줄인다.
5. 보통 `Dense(1, activation="linear")`로 숫자 하나를 출력한다.
6. 4개다. 범주별 확률 하나씩 출력한다.
7. 한 번에 처리할 행 수가 정해져 있지 않다는 뜻이다.
8. `(8 + 1) × 64 = 576`개다. 각 뉴런의 편향도 포함한다.

## 수업 마무 요약

입력 특성 수와 문제 유형을 확인해 층과 출력층을 구성하고, summary로 출력 형태와 파라미터 수를 읽었다.

~~~mermaid
flowchart TD
    A["특성 수 확인"] --> B["입력 형태 지정"]
    B --> C["은닉층과 Dropout 구성"]
    C --> D["문제에 맞는 출력층 선택"]
    D --> E["summary로 구조 확인"]
~~~

## 10. 다음 교시와 연결

이번 시간에는 입력 형태와 층, 출력층을 정해 모델 구조를 만들었다. 다음 교시에는 `compile()`에서 옵티마이저, 손실함수, 평가 지표를 설정하고 학습 준비를 마친다.
