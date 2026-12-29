# 1일차 2교시. Python과 NumPy 기초

## 1. 학습 흐름과 목표

### 학습 흐름

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["Python의 값과<br/>자료 구조"] --> B["조건문·반복문·함수"]
    B --> C["인덱싱·슬라이싱"]
    C --> D["NumPy 배열<br/>만들기와 구조 확인"]
    D --> E["계산·통계·조건에<br/>맞는 값 선택"]
    E --> F["배열 모양 바꾸기와<br/>종합 실습"]
```

### 학습 목표

수업을 마치면 다음을 할 수 있다.

- 변수와 기본 자료형을 구분한다.
- 리스트와 딕셔너리에 값을 저장하고 꺼낸다.
- 조건문, 반복문, 함수를 이용해 간단한 작업을 수행한다.
- NumPy 배열을 만들고 배열의 차원과 크기를 확인한다.
- 배열 계산, 조건 검색, 기본 통계 계산을 수행한다.
- `axis`에 따라 행별·열별 계산 결과가 달라지는 이유를 설명한다.
- `reshape()`, `ravel()`, `flatten()`을 이용해 배열 모양을 바꾼다.

### 수업 순서

1. Python 변수와 자료형
2. 리스트와 딕셔너리
3. 조건문, 반복문, 함수
4. 인덱싱과 슬라이싱
5. NumPy 배열 생성과 배열 계산
6. 배열의 차원·크기 확인과 값 선택
7. 기본 통계 함수와 `axis`
8. 배열 모양 변경과 종합 실습

## 2. Python의 값과 자료 구조

### 2.1 변수와 기본 자료형

변수는 값을 담아 두는 이름표다. 변수 이름에는 어떤 값이 들어 있는지 알기 쉬운 이름을 붙인다.

```python
age = 20
height = 165.5
name = "민수"
is_passed = True

print(age, type(age))
print(height, type(height))
print(name, type(name))
print(is_passed, type(is_passed))
```

| 자료형 | 담는 값 | 예 |
|---|---|---|
| `int` | 정수 | `20` |
| `float` | 소수 | `165.5` |
| `str` | 문자 | `"민수"` |
| `bool` | 참 또는 거짓 | `True`, `False` |

숫자와 문자는 다르다. 숫자로 계산할 값에는 따옴표를 붙이지 않는다.

```python
age = 20       # 숫자
age_text = "20"  # 문자
```

### 2.2 리스트와 딕셔너리

리스트(List)는 여러 값을 **순서대로** 담는다. 위치 번호는 0부터 시작한다.

```python
scores = [80, 95, 70]

print(scores)      # 리스트 전체 출력 
print(scores[0])   # 첫 번째 값
print(len(scores)) # 값의 개수
scores.append(85)  # 마지막에 값 추가
print(scores)      # 리스트 전체 출력 
```

딕셔너리(Dictionary)는 이름표(key)와 값(value)을 짝으로 담는다.

```python
student = {
    "name": "민수",
    "score": 80
}

print(student["name"])
print(student["score"])
student["score"] = 90
print(student)
```

| 자료 구조 | 값을 찾는 방법 | 예 |
|---|---|---|
| 리스트 | 위치 번호 | `scores[0]` |
| 딕셔너리 | 이름표 | `student["score"]` |

다음 차시에서 Pandas DataFrame을 만들 때 딕셔너리 형태의 데이터를 사용하므로, 두 자료 구조의 차이를 구분한다.

### 2.3 조건문

조건문은 조건이 참인지에 따라 실행할 내용을 고른다.

```python
score = 78

if score >= 70:
    print("합격")
else:
    print("다시 확인")
```

조건이 여러 개일 때는 `and`, `or`를 사용할 수 있다.

```python
score = 78
attendance = 90

if score >= 70 and attendance >= 80:
    print("통과")
```

- `and`: 두 조건이 모두 참이어야 한다.
- `or`: 둘 중 하나라도 참이면 된다.

### 2.4 반복문

반복문은 여러 값에 같은 작업을 되풀이한다.

```python
scores = [80, 95, 60]

for score in scores:
    print(score)
```

조건문과 함께 사용하면 각 점수의 결과를 차례로 확인할 수 있다.

```python
scores = [80, 95, 60]

for score in scores:
    if score >= 70:
        print(score, "합격")
    else:
        print(score, "다시 확인")
```

### 2.5 함수

함수는 자주 하는 작업에 이름을 붙여 다시 사용하는 방법이다.

```python
# 함수 선언 
def check_score(score):
    if score >= 70:
        return "합격"
    return "다시 확인"

#함수 호출 
print(check_score(78))
print(check_score(60))
```

- `def`: 함수를 만든다.
- `score`: 함수에 전달하는 값이다.
- `return`: 함수의 결과를 돌려준다.

### 2.6 인덱싱과 슬라이싱

인덱싱은 위치 하나의 값을 가져오고, 슬라이싱은 여러 값을 범위로 가져온다.

```python
scores = [80, 95, 70, 60, 85]

print(scores[0])     # 첫 번째 값: 80
print(scores[1:3])   # 1번부터 3번 직전까지: [95, 70]
print(scores[:2])    # 처음부터 2번 직전까지: [80, 95]
print(scores[1:])    # 두번째 부터 끝까지: [95, 70, 60, 85]
print(scores[-1])    # 마지막 값: 85
```

슬라이싱에서 끝 위치는 결과에 포함되지 않는다. 위치 번호는 0부터 시작한다.

## 3. NumPy 배열

### 3.1 NumPy 설치와 불러오기

NumPy는 Python에서 숫자 배열을 만들고 여러 값을 한꺼번에 계산하는 라이브러리다.

앞 교시에서 만든 가상환경을 켠다. NumPy가 없다면 수업 폴더에서 설치한다.

```powershell
python -m pip install numpy
```

노트북의 Code 셀에서 NumPy를 불러온다.

```python
import numpy as np
```

`as np`는 NumPy를 코드에서 `np`라는 짧은 이름으로 사용하겠다는 뜻이다.

### 3.2 배열 만들기

NumPy 배열은 여러 숫자를 한꺼번에 계산하고 선택할 때 쓰는 자료 구조다.

```python
scores = np.array([70, 85, 60])
sequence = np.arange(1, 6)

print(scores)
print(sequence)
```

```text
[70 85 60]
[1 2 3 4 5]
```

- `np.array([...])`: 주어진 값으로 배열을 만든다.
- `np.arange(1, 6)`: 1부터 6 바로 전까지의 숫자를 만든다.

### 3.3 리스트 계산과 NumPy 배열 계산

리스트에서 `+`는 리스트끼리 이어 붙이는 데 쓴다. NumPy 배열에서 숫자를 더하면 배열의 각 값에 숫자를 더한다.

```python
python_scores = [70, 85, 60]
numpy_scores = np.array([70, 85, 60])

print(python_scores + [5])
print(numpy_scores + 5)
```

```text
[70, 85, 60, 5]
[75 90 65]
```

NumPy 배열은 더하기뿐 아니라 빼기, 곱하기, 나누기도 각 값에 적용한다.

```python
scores = np.array([70, 85, 60])

print(scores - 10)
print(scores * 2)
print(scores / 10)
```

```text
[60 75 50]
[140 170 120]
[7.  8.5 6. ]
```

### 3.4 1차원 배열과 2차원 배열

- 1차원 배열은 값이 한 줄로 놓인 배열이다.
- 2차원 배열은 행과 열로 이루어진 표 모양 배열이다.

```python
one_dim = np.array([80, 90, 70])
two_dim = np.array([
    [80, 90, 70],
    [75, 85, 95]
])

print(one_dim.shape, one_dim.ndim, one_dim.size)
print(two_dim.shape, two_dim.ndim, two_dim.size)
```

```text
(3,) 1 3
(2, 3) 2 6
```

| 속성 | 확인하는 내용 | 예 | 
|---|---|---|
| `shape` | 각 차원의 크기 | `(2, 3)`은 2행 3열 |
| `ndim` | 차원의 수 | 2차원 배열이면 `2` |
| `size` | 배열에 들어 있는 값의 총 개수 | 위 배열은 `6` |

`shape`, `ndim`, `size`는 속성이므로 뒤에 괄호를 붙이지 않는다.

### 3.5 배열에서 값 선택하기

2차원 배열에서 쉼표 앞은 행, 쉼표 뒤는 열을 가리킨다.

![2차원 배열에서 scores[0, 1], scores[:, 0], scores[1, :]로 선택되는 값](images/numpy_indexing.png)

```python
scores = np.array([
    [80, 90, 70],
    [75, 85, 95]
])

print(scores[0, 1])  # 첫 번째 행, 두 번째 값: 90
print(scores[:, 0])  # 모든 행의 첫 번째 값: [80 75]
print(scores[1, :])  # 두 번째 행의 모든 값: [75 85 95]
```

`:`는 해당 방향의 모든 값을 선택한다.

### 3.6 조건에 맞는 값 고르기

비교 연산 결과는 값마다 `True` 또는 `False`로 나온다. 배열에 조건을 적용하면 참인 값만 고를 수 있다.

```python
scores = np.array([70, 85, 60, 95])

print(scores >= 70)
print(scores[scores >= 70])
```

```text
[ True  True False  True]
[70 85 95]
```

두 조건을 함께 사용할 때는 각 조건에 괄호를 쓰고 `&` 또는 `|`로 연결한다.

```python
scores = np.array([60, 70, 80, 90, 100])

print(scores[(scores >= 70) & (scores < 90)])
print(scores[(scores < 70) | (scores >= 90)])
```

```text
[70 80]
[ 60  90 100]
```

- `&`: 두 조건이 모두 참인 값 선택(AND)
- `|`: 둘 중 하나라도 참인 값 선택(OR)
- 배열 조건에서는 `and`, `or` 대신 `&`, `|`를 사용한다.

### 3.7 `np.where()`로 조건에 따라 값 만들기

조건에 맞는 원래 값을 고를 때는 `배열[조건]`을 사용한다. 조건에 따라 새 값을 정할 때는 `np.where()`를 사용한다.

```python
scores = np.array([70, 85, 60, 95])
result = np.where(scores >= 70, "합격", "다시 확인")

print(result)
```

```text
['합격' '합격' '다시 확인' '합격']
```

`np.where(조건, 참일 때 값, 거짓일 때 값)` 순서로 작성한다.

### 3.8 기본 통계 함수

다음 함수는 숫자 배열의 합계, 가운데 값, 흩어진 정도를 확인할 때 쓴다.

```python
values = np.array([60, 70, 80, 90, 100])

print("합계:", np.sum(values))
print("평균:", np.mean(values))
print("중앙값:", np.median(values))
print("표준편차:", np.std(values))
print("최솟값:", np.min(values))
print("최댓값:", np.max(values))
```

| 함수 | 뜻 |
|---|---|
| `np.sum()` | 모든 값의 합 |
| `np.mean()` | 평균 |
| `np.median()` | 크기순으로 놓았을 때 가운데 값 |
| `np.std()` | 평균을 중심으로 값이 퍼진 정도 |
| `np.min()` / `np.max()` | 가장 작은 값 / 가장 큰 값 |

평균은 큰 값이나 작은 값의 영향을 받는다. 중앙값은 순서상 가운데 값을 보여 준다. 표준편차가 크면 값들이 평균에서 더 넓게 퍼져 있다.

절댓값과 제곱근도 숫자 계산에 자주 쓰인다.

```python
changes = np.array([-2, 0, 3])
print(np.abs(changes))
print(np.sqrt(np.array([4, 9, 16])))
```

```text
[2 0 3]
[2. 3. 4.]
```

- `np.abs()`: 음수와 양수의 부호를 없애 크기만 남긴다.
- `np.sqrt()`: 각 값의 제곱근을 구한다.

`np.mean()`, `np.abs()`, `np.sqrt()`는 뒤의 머신러닝 회귀 실습에서 예측 오차를 이해할 때 다시 활용한다. 여기서는 각 함수가 하는 일을 익힌다.

### 3.9 `axis`에 따른 계산 방향

2차원 배열에서 `axis`는 어느 방향으로 값을 모아 계산할지 정한다. `axis=0`은 각 열의 결과, `axis=1`은 각 행의 결과를 만든다.

```python
scores = np.array([
    [80, 90, 70],
    [75, 85, 95]
])

print(np.mean(scores, axis=0))  # 열별 평균
print(np.mean(scores, axis=1))  # 행별 평균
```

```text
[77.5 87.5 82.5]
[80. 85.]
```

| 코드 | 계산 결과의 의미 |
|---|---|
| `np.mean(scores, axis=0)` | 과목별 평균: 열을 따라 계산 |
| `np.mean(scores, axis=1)` | 학생별 평균: 행을 따라 계산 |

같은 배열을 표로 보면 계산 방향을 더 쉽게 비교할 수 있다.

| 학생 | 수학 | 영어 | 과학 |
|---|---:|---:|---:|
| 1번 | 80 | 90 | 70 |
| 2번 | 75 | 85 | 95 |
| `axis=0` 결과 | 77.5 | 87.5 | 82.5 |

`axis=0`은 학생 행을 따라 내려가며 과목별 평균을 만든다. `axis=1`은 각 학생 행 안에서 과목 점수를 모아 학생별 평균을 만든다.

![axis=0은 세로로 모아 과목별 평균, axis=1은 가로로 모아 학생별 평균을 계산하는 그림](images/numpy_axis.png)

**기억하기:** `axis=0`은 세로 방향으로 모아 열별 계산, `axis=1`은 가로 방향으로 모아 행별 계산이다.

### 3.10 `argmax()`: 가장 큰 값의 위치 찾기

`np.argmax()`는 argument of the maximum(최댓값의 인수)을 줄여서 만든 함수로, 배열에서 가장 큰 값이 아니라, 그 값이 있는 **위치(인덱스)** 를 돌려준다. 딥러닝 다중 분류에서는 모델이 범주별 확률을 내므로, 확률이 가장 큰 위치를 예측 범주 번호로 바꿀 때 사용한다.

```python
probabilities = np.array([0.15, 0.72, 0.13])

print(np.argmax(probabilities))
print(probabilities[np.argmax(probabilities)])
```

```text
1
0.72
```

가장 큰 확률은 `0.72`이고, 그 위치가 `1`이므로 예측한 범주 번호는 `1`이다. 위치 번호는 0부터 시작한다.

한 번에 여러 행의 확률을 처리할 때는 `axis=1`을 사용한다. 행마다 가장 큰 확률의 위치를 하나씩 찾는다.

```python
probability_rows = np.array([
    [0.80, 0.10, 0.10],
    [0.15, 0.72, 0.13],
    [0.05, 0.25, 0.70]
])

predicted_class = np.argmax(probability_rows, axis=1)
print(predicted_class)
```

```text
[0 1 2]
```

![각 행에서 가장 큰 확률 0.80, 0.72, 0.70의 위치 0, 1, 2를 예측 범주 번호로 구하는 그림](images/numpy_argmax.png)

`axis=1`은 각 행 안에서 가장 큰 값을 찾는다. 따라서 결과는 각 자료의 예측 범주 번호가 된다. 이 번호가 실제 범주 이름과 어떻게 연결되는지는 인코더의 범주 순서나 모델의 클래스 목록을 함께 확인해야 한다.

### 3.11 배열 모양 바꾸기와 펼치기

`reshape()`는 값의 개수를 그대로 두고 배열의 행과 열 모양을 바꾼다.

```python
values = np.arange(1, 7)

print(values.reshape(2, 3))
print(values.reshape(3, 2))
```

```text
[[1 2 3]
 [4 5 6]]
[[1 2]
 [3 4]
 [5 6]]
```

![1부터 6까지의 값을 reshape(2, 3)은 2행 3열로, reshape(3, 2)는 3행 2열로 바꾸는 그림](images/numpy_reshape.png)

값의 개수가 맞지 않으면 원하는 모양으로 바꿀 수 없다. `reshape(-1, 1)`은 원소 개수에 맞춰 행 수를 자동으로 정하고 열을 1개로 만든다.

```python
one_dim = np.array([70, 80, 90])
column = one_dim.reshape(-1, 1)

print(column)
print(column.shape)
```

```text
[[70]
 [80]
 [90]]
(3, 1)
```

![1차원 배열 70, 80, 90을 reshape(-1, 1)로 3행 1열의 2차원 배열로 바꾸는 그림](images/numpy_reshape_column.png)

머신러닝에서 입력변수 `X`는 보통 2차원, 목표변수 `y`는 보통 1차원 형태로 다룬다. 정확한 데이터 준비 방법은 3일차 머신러닝 수업에서 다시 연결한다.

`ravel()`과 `flatten()`은 여러 차원의 배열을 1차원으로 펼친다.

```python
matrix = np.array([[1, 2, 3], [4, 5, 6]])

print(matrix.ravel())
print(matrix.flatten())
```

```text
[1 2 3 4 5 6]
[1 2 3 4 5 6]
```

![2행 3열 배열을 ravel()과 flatten()으로 0행부터 이어 붙여 1차원 배열로 펼치는 그림](images/numpy_flatten.png)

두 함수의 목적은 비슷하다. 메모리를 공유하는지 복사하는지에 대한 세부 차이는 이번 차시에서 외우지 않는다.

## 4. 종합 실습: 학생 점수 배열 분석

다음 코드를 위에서부터 실행한다. 각 셀을 실행한 뒤 결과가 예상과 같은지 확인한다.

```python
import numpy as np

scores = np.array([78, 92, 65, 84, 55])

# 점수에 5점 더하기
bonus_scores = scores + 5

# 70점 이상 90점 미만인 점수 고르기
middle_scores = scores[(scores >= 70) & (scores < 90)]

# 점수별 결과 만들기
results = np.where(scores >= 70, "합격", "다시 확인")

print("점수:", scores)
print("5점 추가:", bonus_scores)
print("70점 이상 90점 미만:", middle_scores)
print("결과:", results)
print("개수:", scores.size)
print("평균:", np.mean(scores))
print("표준편차:", np.std(scores))
```

예상 결과:

```text
점수: [78 92 65 84 55]
5점 추가: [83 97 70 89 60]
70점 이상 90점 미만: [78 84]
결과: ['합격' '합격' '다시 확인' '합격' '다시 확인']
개수: 5
평균: 74.8
표준편차: 약 13.26
```

### 확인할 질문

- 리스트에 숫자 5를 더하는 것과 NumPy 배열에 5를 더하는 것은 어떻게 다른가?
- `scores[(scores >= 70) & (scores < 90)]`에서 괄호를 쓰는 이유는 무엇인가?
- 배열의 평균을 구할 때 `np.mean()`은 어떤 일을 하는가?

## 5. 자주 하는 실수

| 실수 | 바르게 쓰기 | 이유 |
|---|---|---|
| `scores.shape()` | `scores.shape` | `shape`는 함수가 아니라 속성이다. |
| `scores[scores >= 70 and scores < 90]` | `scores[(scores >= 70) & (scores < 90)]` | NumPy 배열 조건에는 `and` 대신 `&`를 쓴다. |
| `(scores >= 70 & scores < 90)` | `(scores >= 70) & (scores < 90)` | 조건마다 괄호를 써야 한다. |
| `scores.reshape(2, 4)` (값이 6개인 배열) | 값의 개수에 맞는 모양 사용 | 모양을 바꿔도 값의 개수는 같아야 한다. |
| `np.where(scores >= 70)`만 사용 | `np.where(scores >= 70, "합격", "다시 확인")` | 조건에 따라 넣을 참·거짓 값을 지정한다. |

## 6. 확인 문제와 정답

### 문제

1. 리스트와 딕셔너리는 값을 어떤 방식으로 찾는가?
2. `np.array([1, 2, 3]) + 2`의 결과를 쓰시오.
3. 2행 3열 배열의 `shape`, `ndim`, `size`는 각각 무엇인가?
4. `np.mean(scores, axis=0)`은 행별 평균과 열별 평균 중 무엇을 구하는가?
5. `reshape(-1, 1)`은 배열을 어떤 모양으로 바꾸는가?
6. 여러 조건이 모두 참인 값을 고를 때 사용하는 연산자는 무엇인가?

### 정답 및 해설

1. 리스트는 위치 번호, 딕셔너리는 이름표(key)로 찾는다.
2. `[3, 4, 5]` — NumPy 배열은 각 값에 2를 더한다.
3. `shape=(2, 3)`, `ndim=2`, `size=6`이다.
4. 열별 평균이다. `axis=0`은 행 방향으로 모아 각 열의 결과를 만든다.
5. 열이 1개인 2차원 배열이다. 행 수는 원소 개수에 맞춰 자동으로 정해진다.
6. `&`를 사용한다. 각 조건에는 괄호를 붙인다.

## 수업 마무리 요약

Python의 기본 자료 구조와 NumPy 배열을 사용해 값을 만들고 계산했다. 배열 모양과 axis를 확인하고 조건 선택과 모양 변경을 연습했다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["Python 값과<br/>자료 구조"] --> B["조건문·반복문·함수"]
    B --> C["NumPy 배열<br/>생성과 계산"]
    C --> D["차원·shape·axis 확인"]
    D --> E["조건 선택과<br/>배열 모양 변경"]
~~~

## 7. 다음 차시와 연결

이번 시간은 Python의 기본 자료 구조와 NumPy 배열을 다뤘다. 다음 3교시에는 Pandas의 Series와 DataFrame으로 표 형태의 데이터를 읽고 선택한다. NumPy의 배열과 Pandas의 표가 어떤 점에서 다른지 비교하면서 학습한다.
