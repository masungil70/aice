# 1일차 3교시. Pandas 데이터 처리

## 1. 학습 흐름과 목표

### 학습 흐름

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["Series와<br/>DataFrame 이해"] --> B["CSV 파일 읽기"]
    B --> C["데이터 구조 살펴보기"]
    C --> D["인덱스 이해와<br/>행·열 선택하기"]
    D --> E["조건에 맞는 행 찾기"]
    E --> F["필요한 기본 정리와<br/>실습"]
~~~

### 학습 목표

수업을 마치면 다음을 할 수 있다.

- Pandas의 Series와 DataFrame을 구분한다.
- CSV 파일을 읽어 DataFrame으로 만든다.
- 행과 열의 수, 컬럼 이름, 자료형을 확인한다.
- 인덱스의 뜻을 설명하고, 상황에 맞는 인덱스를 고른다.
- loc[]와 iloc[]로 원하는 컬럼과 행을 선택한다.
- 하나 또는 여러 조건에 맞는 행을 찾는다.
- 컬럼을 추가하고, 이름과 자료형을 바꾸며, 필요 없는 컬럼을 정리한다.
- 조건에 맞춰 선택한 뒤 인덱스를 다시 정리한다.

### 수업 순서

1. Pandas, Series, DataFrame 이해하기
2. CSV 파일 읽기
3. 데이터 구조 살펴보기
4. 인덱스를 이해하고 컬럼과 행 선택하기
5. 조건에 맞는 데이터 찾기
6. 컬럼 이름·자료형·인덱스 정리하기
7. Titanic 데이터로 종합 실습하기

## 2. Pandas와 표 형태의 데이터

### 2.1 Pandas란?

Pandas는 Python에서 표 형태의 데이터를 읽고 정리하는 도구다. CSV 파일을 읽거나 필요한 행과 열을 골라낼 때 사용한다.

NumPy 배열은 숫자 계산에 편하고, Pandas DataFrame은 컬럼 이름이 있는 표를 다루기 편하다.

Pandas가 아직 설치되지 않았다면, 노트북에서 사용할 가상환경을 켠 뒤 터미널에서 설치한다.

~~~powershell
python -m pip install pandas
~~~

### 2.2 Series와 DataFrame

Series는 한 줄의 값으로 이루어진 자료다. DataFrame은 여러 Series를 컬럼으로 모아 만든 표다.

~~~python
import pandas as pd

score_series = pd.Series([80, 90, 75], name="score")

student_df = pd.DataFrame({
    "name": ["민수", "지영", "서준"],
    "score": [80, 90, 75]
})

display(score_series)
display(student_df)
~~~

![score_series는 인덱스와 값 한 줄로, student_df는 같은 인덱스를 쓰는 name과 score 컬럼으로 이루어진 구조를 비교한 그림](images/pandas_series_dataframe.png)

그림에서 다음 세 가지를 확인한다.

- Series는 인덱스와 값 한 줄로 이루어진다. `name="score"`로 정한 이름은 출력 결과의 아래쪽에 `Name: score`로 표시된다.
- DataFrame은 name과 score 두 컬럼이 같은 인덱스를 함께 쓰는 표다. 세로로 보면 컬럼 하나, 가로로 보면 학생 한 명의 자료다.
- 왼쪽의 0, 1, 2는 입력한 값이 아니라 Pandas가 자동으로 붙인 인덱스다.

| 용어 | 표에서의 뜻 | 예 |
|---|---|---|
| Series | 컬럼 하나에 해당하는 한 줄의 자료 | student_df["score"] |
| DataFrame | 여러 컬럼으로 이루어진 표 | student_df |
| 컬럼(Column) | 표의 세로 항목 | name, score |
| 인덱스(Index) | 각 행을 구분하는 번호 또는 이름 | 0, 1, 2 |

한 컬럼을 꺼내면 DataFrame 전체 표에서 Series 하나가 나온다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart LR
    A["DataFrame:<br/>여러 컬럼의 표"] --> B["name 컬럼"]
    A --> C["score 컬럼"]
    C --> D["Series:<br/>컬럼 하나"]
~~~

### 2.3 한 컬럼 선택 결과 비교

~~~python
print(type(student_df["score"]))
print(type(student_df[["score"]]))
~~~

- student_df["score"]는 Series를 반환한다.
- student_df[["score"]]는 컬럼 하나인 DataFrame을 반환한다.

![student_df["score"]는 1차원 Series, student_df[["score"]]는 컬럼이 하나인 2차원 DataFrame이 되는 그림](images/pandas_column_select.png)

대괄호 한 개와 두 개는 결과의 모양이 다르다. 머신러닝 입력 자료처럼 표 형태가 필요할 때는 선택 결과의 모양을 확인한다.

## 3. CSV 파일 읽기

### 3.1 CSV 파일과 위치

CSV는 행과 열의 값을 쉼표 등으로 구분해 저장하는 파일이다. 수업 폴더의 data 폴더에 Titanic CSV 파일을 둔다.

~~~text
aice-associate/
├─ day1_3.ipynb
└─ data/
   └─ titanic.csv
~~~

위와 같은 폴더 구조라면 노트북에서 파일을 읽을 경로는 ./data/titanic.csv다. 경로는 노트북이 실행되는 폴더를 기준으로 찾는다.

### 3.2 실습 데이터 준비

교사가 미리 CSV를 제공하면 아래 데이터 생성 코드는 실행하지 않는다.

Seaborn Titanic CSV가 준비되지 않았고 인터넷 연결이 가능하면, 한 번만 다운로드해 CSV로 저장할 수 있다. 이 방법은 Seaborn 설치도 필요하다.

~~~powershell
python -m pip install seaborn
~~~

~~~python
from pathlib import Path
import seaborn as sns

Path("./data").mkdir(exist_ok=True)

titanic_source = sns.load_dataset("titanic")
titanic_source.to_csv("./data/titanic.csv", index=False)
~~~

이 수업의 예제는 Seaborn Titanic 데이터의 소문자 컬럼 이름(survived, pclass, sex 등)을 기준으로 한다. 다른 Titanic 파일을 사용할 때는 먼저 컬럼 이름을 확인하고 코드의 이름을 맞춘다.

### 3.3 pd.read_csv()로 읽기

파일을 읽는 순서는 다음과 같다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart LR
    A["titanic.csv<br/>파일"] --> B["pd.read_csv()"]
    B --> C["DataFrame"]
    C --> D["head(),<br/>info()로 확인"]
~~~

~~~python
import pandas as pd

titanic = pd.read_csv("./data/titanic.csv")

titanic.head()
~~~

- pd.read_csv(): CSV 파일을 읽어 DataFrame으로 만든다.
- 파일 경로: 읽을 파일의 위치와 이름을 적는다.
- titanic: 읽은 표를 저장한 변수 이름이다.

### 3.4 파일 경로를 찾지 못하는 경우

FileNotFoundError가 나오면 현재 폴더, data 폴더, 파일 이름과 확장자를 확인한다.

~~~python
from pathlib import Path

print(Path.cwd())
print(Path("./data/titanic.csv").exists())
~~~

두 번째 결과가 True이면 현재 위치에서 파일을 찾은 것이다.

### 3.5 CSV 읽기에서 자주 쓰는 설정

| 설정 | 하는 일 | 예 |
|---|---|---|
| encoding | 문자 인코딩 지정 | encoding="utf-8" |
| usecols | 읽을 컬럼 선택 | usecols=["age", "sex"] |
| nrows | 읽을 행 개수 제한 | nrows=10 |
| na_values | 결측치로 볼 문자 지정 | na_values=["?"] |

수업 파일에서 글자가 깨질 때는 파일을 만든 환경에 맞는 encoding을 지정한다. 모든 파일에 같은 인코딩 값을 무조건 넣지는 않는다.

~~~python
# 필요한 경우에만 사용한다.
# titanic = pd.read_csv("./data/titanic.csv", encoding="cp949")
~~~

## 4. 데이터 구조 살펴보기

데이터를 읽은 뒤에는 바로 값을 바꾸지 말고, 먼저 표의 크기와 컬럼을 확인한다.

### 4.1 일부 행 보기: head(), tail()

~~~python
display(titanic.head())       # 처음 5개 행
display(titanic.head(3))      # 처음 3개 행
display(titanic.tail(3))      # 마지막 3개 행
~~~

노트북은 한 셀에서 마지막 줄의 결과만 자동으로 보여 준다. 여러 표를 한 셀에서 보려면 display()로 감싼다.

head()와 tail()은 원본 데이터를 바꾸지 않고 일부 행을 보여 준다.

### 4.2 표의 크기: shape

~~~python
print(titanic.shape)
~~~

결과가 (891, 15)처럼 나오면 행이 891개, 컬럼이 15개라는 뜻이다. 실제 결과는 사용하는 CSV 파일에 따라 다를 수 있다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart LR
    A["shape 결과"] --> B["(행 수, 열 수)"]
    B --> C["(891, 15)"]
    C --> D["891행, 15열"]
~~~

shape는 함수가 아니라 속성이므로 괄호를 붙이지 않는다.

### 4.3 컬럼 이름: columns

~~~python
print(titanic.columns)
print(list(titanic.columns))
~~~

첫 코드는 컬럼 이름 목록을 보여 주고, 두 번째 코드는 Python 리스트 형태로 보여 준다.

### 4.4 자료형과 값의 상태: info()

~~~python
titanic.info()
~~~

출력에서 다음을 살핀다.

- 전체 행 수와 컬럼 수
- 컬럼 이름
- 각 컬럼의 자료형
- 값이 있는 행의 개수

자료형(Dtype)은 컬럼에 어떤 종류의 값이 들어 있는지 나타낸다.

| 자료형 | 뜻 | Titanic 컬럼 예 |
|---|---|---|
| int64 | 정수 | survived, pclass |
| float64 | 소수가 있는 숫자 | age, fare |
| object | 주로 문자열 | sex, embarked |
| bool | True 또는 False | adult_male, alone |

문자열 컬럼은 Pandas 3 이상에서 object 대신 str로 표시될 수 있다. 정수처럼 보이는 컬럼도 빈 값이 있으면 float64로 읽히는 경우가 많다.

info()는 데이터의 기본 상태를 확인하는 함수다. 컬럼별 결측값 개수도 확인할 수 있다.

~~~python
print(titanic.isna().sum())
~~~

오늘은 결측값이 어느 컬럼에 있는지만 살펴본다. 삭제하거나 채우는 방법은 2일차 결측치 수업에서 배운다.

### 4.5 숫자 요약: describe()

~~~python
titanic.describe()
~~~

숫자 컬럼의 개수, 평균, 표준편차, 최솟값, 사분위수, 최댓값을 간단히 보여 준다. 여기서는 결과가 어떤 표로 나오는지 확인한다. 평균·중앙값 등의 자세한 해석은 1일차 5교시 EDA에서 다룬다.

## 5. 필요한 컬럼과 행 선택하기

컬럼과 행을 선택하려면 먼저 각 행을 구분하는 인덱스를 알아야 한다.

### 5.1 인덱스란?

인덱스(Index)는 DataFrame의 **각 행에 붙은 이름표**다. 컬럼 이름이 세로 줄을 구분한다면, 인덱스는 가로 줄을 구분한다.

인덱스를 따로 정하지 않으면 Pandas가 0부터 번호를 붙인다. 이미 있는 컬럼을 인덱스로 쓰려면 set_index()를 사용한다.

~~~python
import pandas as pd

students_df = pd.DataFrame({
    "이름": ["민수", "지영", "서준", "하은"],
    "수학": [90, 85, 60, 92]
})
print(students_df)

# 이름 컬럼을 인덱스로 사용
name_df = students_df.set_index("이름")
print(name_df)
~~~

~~~text
   이름  수학
0  민수  90
1  지영  85
2  서준  60
3  하은  92

    수학
이름    
민수  90
지영  85
서준  60
하은  92
~~~

![기본 번호 인덱스 0~3을 쓰는 표를 set_index("이름")으로 학생 이름이 인덱스인 표로 바꾸는 그림](images/pandas_index.png)

이름은 이제 일반 컬럼이 아니라 인덱스다. 그래서 name_df["이름"]으로는 꺼낼 수 없다.

#### 어떤 경우에 어떤 인덱스를 사용할까?

| 상황 | 알맞은 인덱스 | 예 |
|---|---|---|
| 행을 구분하는 고유한 값으로 자주 찾는다 | 그 값을 인덱스로 지정 | 학번, 상품 코드, 사번 |
| 날짜 순서로 기록된 자료를 다룬다 | 날짜 | 일별 매출, 기온 |
| 행을 이름으로 찾을 일이 없고 조건으로 고른다 | 기본 번호 그대로 | Titanic 승객 자료 |

인덱스로 쓸 값은 **겹치지 않는 것이 좋다**. Pandas는 중복을 허용하지만, 같은 이름이 두 명이면 loc["민수"]가 두 행을 모두 돌려준다. 이 수업에서는 이해하기 쉽도록 이름을 쓰지만, 실제 자료에서는 학번처럼 고유한 값이 더 알맞다.

#### 인덱스를 사용하면 좋은 점

- **찾기 쉽다:** 몇 번째 행인지 몰라도 name_df.loc["지영"]처럼 이름으로 찾는다.
- **코드의 뜻이 분명하다:** loc[1]보다 loc["지영"]이 누구의 자료인지 알기 쉽다.
- **행을 계속 알아볼 수 있다:** 정렬하거나 일부 행만 골라도 이름표가 행을 따라간다.

### 5.2 예제에 사용할 점수표

선택하는 방법은 작은 표로 익힌다. 다음은 학생 4명의 과목 점수표다. 표를 만들 때 index에 학생 이름을 넣어 처음부터 인덱스로 지정한다.

~~~python
import pandas as pd

scores_df = pd.DataFrame(
    {
        "국어": [80, 95, 75, 88],
        "수학": [90, 85, 60, 92],
        "영어": [70, 90, 80, 78],
        "과학": [85, 100, 70, 95]
    },
    index=["민수", "지영", "서준", "하은"]
)

scores_df
~~~

| | 국어 | 수학 | 영어 | 과학 |
|---|---:|---:|---:|---:|
| **민수** | 80 | 90 | 70 | 85 |
| **지영** | 95 | 85 | 90 | 100 |
| **서준** | 75 | 60 | 80 | 70 |
| **하은** | 88 | 92 | 78 | 95 |

### 5.3 컬럼 하나 선택

모든 학생의 수학 점수를 꺼낸다.

~~~python
math_scores = scores_df["수학"]
print(math_scores)
~~~

~~~text
민수    90
지영    85
서준    60
하은    92
Name: 수학, dtype: int64
~~~

![scores_df 표에서 수학 컬럼만 골라 Series로 꺼내는 그림](images/pandas_select_one.png)

컬럼 이름은 문자열로 적는다. 따옴표 없이 수학이라고 쓰면 컬럼 이름이 아니라 Python 변수로 해석한다.

### 5.4 컬럼 여러 개 선택

모든 학생의 국어와 영어 점수를 꺼낸다.

~~~python
language_scores = scores_df[["국어", "영어"]]
print(language_scores)
~~~

~~~text
    국어  영어
민수  80  70
지영  95  90
서준  75  80
하은  88  78
~~~

![scores_df 표에서 국어와 영어 컬럼을 골라 DataFrame으로 만드는 그림](images/pandas_select_many.png)

컬럼이 여러 개면 대괄호 안에 컬럼 이름의 리스트를 넣는다.

### 5.5 loc[]와 iloc[] 선택 기준

행과 열을 선택할 때 기준이 이름인지 위치 번호인지 먼저 확인한다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["행·열 선택 기준은?"] --> B["인덱스·컬럼 이름"]
    A --> C["행·열 위치 번호"]
    B --> D["loc[] 사용"]
    C --> E["iloc[] 사용"]
~~~

### 5.6 loc[]: 인덱스 이름으로 선택

loc[]는 행의 인덱스 이름과 컬럼 이름을 이용해 선택한다.

~~~python
# 지영의 수학 점수
print(scores_df.loc["지영", "수학"])

# 민수부터 서준까지의 수학, 영어 점수
print(scores_df.loc["민수":"서준", ["수학", "영어"]])
~~~

~~~text
85
    수학  영어
민수  90  70
지영  85  90
서준  60  80
~~~

![loc["지영", "수학"]과 loc["민수":"서준", ["수학", "영어"]]로 선택되는 칸을 표시한 그림. 끝값 서준을 포함한다](images/pandas_loc.png)

loc[행, 열] 순서다. loc의 인덱스 범위는 끝값을 포함한다.

### 5.7 iloc[]: 위치 번호로 선택

iloc[]는 행과 열의 위치 번호로 선택한다. 위치 번호는 0부터 시작하며, 범위의 끝값은 포함하지 않는다.

~~~python
# 1번 행(지영), 1번 열(수학)의 값
print(scores_df.iloc[1, 1])

# 0~2번 행과 1~2번 열
print(scores_df.iloc[0:3, 1:3])
~~~

~~~text
85
    수학  영어
민수  90  70
지영  85  90
서준  60  80
~~~

![iloc[1, 1]과 iloc[0:3, 1:3]으로 선택되는 칸을 위치 번호와 함께 표시한 그림. 끝값은 포함하지 않는다](images/pandas_iloc.png)

두 예제는 loc[] 예제와 같은 칸을 선택한다. 찾는 기준만 이름에서 위치 번호로 바뀌었다.

| 구분 | 선택 기준 | 지영의 수학 점수 | 범위의 끝값 |
|---|---|---|---|
| loc[] | 인덱스 이름과 컬럼 이름 | scores_df.loc["지영", "수학"] | 포함 |
| iloc[] | 행과 열의 위치 번호 | scores_df.iloc[1, 1] | 제외 |

**Titanic 데이터에서는:** CSV를 그대로 읽으면 인덱스가 0, 1, 2처럼 번호로 붙는다. 이때 titanic.loc[0:2]는 인덱스 2를 포함해 3개 행을, titanic.iloc[0:2]는 2개 행을 선택한다. 다음 장에서도 점수표를 계속 사용하고, 7장 중간부터 다시 titanic 데이터를 다룬다.

## 6. 조건에 맞는 행 찾기

### 6.1 조건 하나로 찾기

조건을 대괄호 안에 넣으면 조건이 참인 행만 선택한다. Pandas는 각 행에서 조건을 확인하고, 참인 행을 새 결과에 남긴다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart LR
    A["전체 DataFrame"] --> B["각 행에서<br/>조건 확인"]
    B --> C["True인 행 유지"]
    B --> D["False인<br/>행 제외"]
    C --> E["조건에 맞는<br/>DataFrame"]
~~~

조건은 비교 연산자로 만든다.

| 연산자 | 뜻 | 예 |
|---|---|---|
| == | 같다 | scores_df["수학"] == 90 |
| != | 같지 않다 | scores_df["수학"] != 90 |
| >, >= | 크다, 크거나 같다 | scores_df["수학"] >= 80 |
| <, <= | 작다, 작거나 같다 | scores_df["수학"] < 80 |

=는 값을 저장하는 기호이고, ==는 두 값이 같은지 비교하는 기호다. scores_df["수학"] = 90을 실행하면 비교가 아니라 모든 학생의 수학 점수가 90으로 바뀌므로 주의한다.

5장에서 만든 점수표 scores_df를 계속 사용한다. 먼저 조건만 실행해 각 행의 결과를 확인한다.

~~~python
print(scores_df["수학"] >= 80)
~~~

~~~text
민수     True
지영     True
서준    False
하은     True
Name: 수학, dtype: bool
~~~

이 조건을 대괄호 안에 넣으면 True인 학생만 남는다.

~~~python
# 수학 점수가 80점 이상인 학생
high_math = scores_df[scores_df["수학"] >= 80]

print(high_math)
print(high_math.shape)
~~~

~~~text
    국어  수학  영어   과학
민수  80  90  70   85
지영  95  85  90  100
하은  88  92  78   95
(3, 4)
~~~

![수학이 80점 이상인지 확인해 True인 민수, 지영, 하은 행만 남기는 그림](images/pandas_filter.png)

수학이 60점인 서준만 제외되어 4개 행이 3개로 줄었다. 컬럼 4개는 그대로다.

값이 비어 있는 행은 >= 같은 비교 조건에서 False가 되어 제외된다. 나이가 비어 있는 승객이 있는 Titanic 데이터를 다룰 때 주의한다.

### 6.2 여러 조건을 함께 사용

~~~python
# 수학과 영어가 모두 80점 이상인 학생
both_high = scores_df[
    (scores_df["수학"] >= 80) &
    (scores_df["영어"] >= 80)
]

print(both_high)
~~~

~~~text
    국어  수학  영어   과학
지영  95  85  90  100
~~~

- &: 두 조건이 모두 참인 행(AND)
- |: 두 조건 중 하나라도 참인 행(OR)
- 조건마다 괄호를 쓴다.

~~~python
# 국어나 수학 중 하나라도 90점 이상인 학생
any_high = scores_df[
    (scores_df["국어"] >= 90) |
    (scores_df["수학"] >= 90)
]

print(any_high)
~~~

~~~text
    국어  수학  영어   과학
민수  80  90  70   85
지영  95  85  90  100
하은  88  92  78   95
~~~

지영은 국어가, 민수와 하은은 수학이 90점 이상이어서 선택된다.

![AND 조건은 지영만, OR 조건은 민수, 지영, 하은을 선택하는 과정을 True와 False로 비교한 그림](images/pandas_filter_and_or.png)

Pandas 조건에서는 Python의 and, or 대신 &, |를 사용한다.

### 6.3 여러 값 중 하나에 해당하는 행: isin()

~~~python
# 인덱스가 민수 또는 하은인 학생
selected_students = scores_df[
    scores_df.index.isin(["민수", "하은"])
]

print(selected_students)
~~~

~~~text
    국어  수학  영어  과학
민수  80  90  70  85
하은  88  92  78  95
~~~

isin(["민수", "하은"])은 값이 민수 또는 하은인지 확인한다. 점수표에서는 이름이 인덱스이므로 scores_df.index에 사용했다.

일반 컬럼에는 df["컬럼"].isin([...]) 형태로 쓴다. 예를 들어 titanic["pclass"].isin([1, 2])는 1등석 또는 2등석인지 확인한다.

### 6.4 행과 컬럼을 한 번에 선택

~~~python
# 수학이 80점 이상인 학생의 수학, 과학 점수
math_science = scores_df.loc[
    scores_df["수학"] >= 80,
    ["수학", "과학"]
]

print(math_science)
~~~

~~~text
    수학   과학
민수  90   85
지영  85  100
하은  92   95
~~~

loc[조건, 컬럼목록] 형태로 필요한 행과 열을 한 번에 선택한다.

## 7. DataFrame 기본 정리

이 차시에서는 컬럼과 인덱스를 다루는 기본 문법만 익힌다. 조건을 이용해 의미 있는 새 특성을 만드는 작업은 2일차 특성 공학에서 연습한다.

### 7.1 컬럼 추가하기

새 컬럼을 만들 때는 새 이름에 값을 대입한다. 점수표에 학생의 반을 추가한다. 조건에 따라 분석용 특성을 만드는 방법은 2일차 특성 공학에서 배운다.

~~~python
class_df = scores_df.copy()
class_df["반"] = ["A", "B", "A", "B"]

print(class_df)
~~~

~~~text
    국어  수학  영어   과학  반
민수  80  90  70   85  A
지영  95  85  90  100  B
서준  75  60  80   70  A
하은  88  92  78   95  B
~~~

copy()로 복사한 표에 추가했으므로 원본 scores_df는 그대로 남는다. 리스트로 넣을 때는 값의 개수가 행 수와 같아야 한다.

이제부터는 다시 titanic 데이터를 사용한다.

### 7.2 컬럼 이름 바꾸기: rename()

~~~python
titanic_renamed = titanic.rename(
    columns={"sex": "gender", "pclass": "passenger_class"}
)

print(titanic_renamed.columns)
~~~

rename()은 바꿀 컬럼 이름을 딕셔너리로 지정한다. 변경 결과를 titanic_renamed에 저장했으므로 원본 titanic은 그대로 남는다.

### 7.3 필요 없는 컬럼 정리: drop()

~~~python
titanic_small = titanic.drop(
    columns=["deck", "embark_town"]
)

print(titanic.shape)
print(titanic_small.shape)
~~~

컬럼을 삭제할 때는 columns에 컬럼 이름을 넣는다. 위 예제의 컬럼이 모든 Titanic 파일에 들어 있는 것은 아니므로, 실제로 실행할 때는 titanic.columns를 먼저 확인한다.

### 7.4 자료형 확인과 변경: dtypes, astype()

~~~python
print(titanic[["survived", "age"]].dtypes)
~~~

자료형을 바꿀 때는 astype()을 쓴다.

~~~python
sample = pd.DataFrame({"score": [80.0, 90.0, 75.0]})
sample["score"] = sample["score"].astype(int)

print(sample.dtypes)
print(sample)
~~~

결측값이 있거나 소수가 들어 있는 컬럼을 정수형으로 바꾸면 오류가 나거나 소수 부분이 사라질 수 있다. 자료형을 바꾸기 전에 값의 상태를 확인한다. 결측값 처리는 2일차에 배운다.

### 7.5 인덱스 다시 정리: reset_index()

조건으로 행을 골라도 원래 인덱스 번호는 유지된다.

~~~python
female_rows = titanic[titanic["sex"] == "female"]
print(female_rows.head())
~~~

기존 인덱스가 필요 없으면 새 번호를 매긴다.

~~~python
female_rows = female_rows.reset_index(drop=True)
print(female_rows[["sex", "age"]].head())
~~~

drop=True는 기존 인덱스를 새 컬럼으로 남기지 않는다는 뜻이다.

학생 이름처럼 의미 있는 값이 인덱스일 때는 주의한다. 5.1에서 만든 name_df로 두 결과를 비교한다.

~~~python
print(name_df.reset_index())           # 이름을 컬럼으로 되돌린다
print(name_df.reset_index(drop=True))  # 이름이 사라진다
~~~

~~~text
   이름  수학
0  민수  90
1  지영  85
2  서준  60
3  하은  92
   수학
0  90
1  85
2  60
3  92
~~~

| 코드 | 기존 인덱스 | 사용할 때 |
|---|---|---|
| reset_index() | 컬럼으로 남는다 | 이름, 학번처럼 필요한 값일 때 |
| reset_index(drop=True) | 버린다 | 의미 없는 번호일 때 |

## 8. Titanic 데이터 종합 실습

### 실습 목표

CSV를 읽고 데이터 구조를 확인한 뒤, 필요한 컬럼과 조건에 맞는 승객을 선택한다.

### 1) 데이터 읽기

~~~python
import pandas as pd

titanic = pd.read_csv("./data/titanic.csv")
~~~

### 2) 크기와 컬럼 확인

~~~python
print("데이터 크기:", titanic.shape)
print("컬럼 이름:", list(titanic.columns))
titanic.info()
~~~

### 3) 성별·나이·운임 컬럼 선택

~~~python
passenger_info = titanic[["sex", "age", "fare"]]
passenger_info.head()
~~~

### 4) 1등석 여성 승객 선택

~~~python
first_class_women = titanic.loc[
    (titanic["pclass"] == 1) & (titanic["sex"] == "female"),
    ["pclass", "sex", "age", "fare", "survived"]
]

print("선택된 행 수:", first_class_women.shape[0])
first_class_women.head()
~~~

### 5) 결과 확인

~~~python
print("처음 데이터:", titanic.shape)
print("선택 결과:", first_class_women.shape)
~~~

조건을 적용한 뒤 행 수가 줄어드는지 확인한다. 선택 결과의 구체적인 행 수는 사용하는 CSV에 따라 달라질 수 있다.

## 9. 자주 하는 실수

| 잘못된 코드 | 바른 코드 | 이유 |
|---|---|---|
| titanic[age] | titanic["age"] | 컬럼 이름은 문자열로 적는다. |
| titanic["age", "sex"] | titanic[["age", "sex"]] | 여러 컬럼은 리스트로 묶는다. |
| Pandas 조건에 and, or 입력 | AND는 &, OR는 &#124; 사용 | Pandas 여러 행 조건에는 배열 연산자를 쓴다. |
| 여러 조건에 괄호 생략 | (조건1) & (조건2) | 각 조건을 괄호로 묶는다. |
| shape() | shape | shape는 속성이다. |
| 조건에 = 입력 | == 사용 | =는 값을 저장하고, ==는 값을 비교한다. |
| 앞의 3개 행을 iloc[0:2]로 선택 | iloc[0:3] 또는 loc[0:2] | iloc는 끝값을 제외하고, loc는 포함한다(기본 번호 인덱스 기준). |
| 처리 결과를 변수에 저장하지 않음 | small = titanic.drop(...) | 기본적으로 원본은 자동 변경되지 않는다. |
| 필터 후 인덱스가 연속 번호라고 생각함 | reset_index(drop=True) | 원래 행의 인덱스가 남아 있을 수 있다. |
| 이름 인덱스에 reset_index(drop=True) 사용 | reset_index() | drop=True를 쓰면 이름이 사라진다. |

## 10. 확인 문제와 정답

### 문제

1. Series와 DataFrame의 차이를 설명하시오.
2. titanic.shape의 결과가 (891, 15)라면 행과 컬럼은 각각 몇 개인가?
3. titanic["age"]와 titanic[["age"]]의 차이는 무엇인가?
4. 1등석 승객만 선택하는 조건을 작성하시오.
5. 여성 승객이면서 생존한 행을 고를 때 두 조건을 연결하는 기호는 무엇인가?
6. 필터링한 데이터의 인덱스를 0부터 다시 붙이려면 어떤 메서드를 사용하는가?
7. 인덱스란 무엇이며, 학생 자료에서 이름보다 학번이 인덱스로 더 알맞은 이유는 무엇인가?
8. scores_df에서 서준의 영어 점수를 loc[]와 iloc[]로 각각 선택하는 코드를 작성하시오.
9. 인덱스가 0부터 시작하는 titanic에서 titanic.loc[0:4]와 titanic.iloc[0:4]는 각각 몇 개 행을 선택하는가?

### 정답 및 해설

1. Series는 컬럼 하나에 해당하는 한 줄의 자료이고, DataFrame은 여러 컬럼으로 된 표다.
2. 행 891개, 컬럼 15개다.
3. 첫 번째는 Series, 두 번째는 컬럼 하나를 가진 DataFrame을 반환한다.
4. titanic[titanic["pclass"] == 1]
5. &를 사용하고 각 조건을 괄호로 묶는다.
6. reset_index(drop=True)를 사용한다.
7. 인덱스는 각 행을 구분하는 이름표다. 이름은 같은 사람이 있을 수 있지만 학번은 겹치지 않는다.
8. scores_df.loc["서준", "영어"], scores_df.iloc[2, 2]. 결과는 모두 80이다.
9. loc는 끝값 4를 포함해 5개 행, iloc는 끝값을 제외해 4개 행을 선택한다.

## 11. 다음 차시와 연결

이번 시간은 Pandas로 표를 읽고 살펴본 뒤 필요한 행과 열을 선택했다. 다음 4교시에는 두 자동차 CSV 파일을 공통 컬럼으로 합치고, 그룹별 개수와 평균을 계산한다.
