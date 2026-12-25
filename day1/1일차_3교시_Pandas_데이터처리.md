# 1일차 3교시. Pandas 데이터 처리

## 1. 학습 흐름과 목표

### 학습 흐름

~~~mermaid
flowchart TD
    A[Series와 DataFrame 이해] --> B[CSV 파일 읽기]
    B --> C[데이터 구조 살펴보기]
    C --> D[행과 열 선택하기]
    D --> E[조건에 맞는 행 찾기]
    E --> F[필요한 기본 정리와 실습]
~~~

### 학습 목표

수업을 마치면 다음을 할 수 있다.

- Pandas의 Series와 DataFrame을 구분한다.
- CSV 파일을 읽어 DataFrame으로 만든다.
- 행과 열의 수, 컬럼 이름, 자료형을 확인한다.
- 원하는 컬럼과 행을 선택한다.
- 하나 또는 여러 조건에 맞는 행을 찾는다.
- 컬럼을 추가하고, 이름과 자료형을 바꾸며, 필요 없는 컬럼을 정리한다.
- 조건에 맞춰 선택한 뒤 인덱스를 다시 정리한다.

### 수업 순서

1. Pandas, Series, DataFrame 이해하기
2. CSV 파일 읽기
3. 데이터 구조 살펴보기
4. 컬럼과 행 선택하기
5. 조건에 맞는 데이터 찾기
6. 컬럼 이름·자료형·인덱스 정리하기
7. Titanic 데이터로 종합 실습하기

## 2. Pandas와 표 형태의 데이터

### 2.1 Pandas란?

Pandas는 Python에서 표 형태의 데이터를 읽고 정리하는 도구다. CSV 파일을 읽거나 필요한 행과 열을 골라낼 때 사용한다.

NumPy 배열은 숫자 계산에 편하고, Pandas DataFrame은 컬럼 이름이 있는 표를 다루기 편하다.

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

| 용어 | 표에서의 뜻 | 예 |
|---|---|---|
| Series | 컬럼 하나에 해당하는 한 줄의 자료 | student_df["score"] |
| DataFrame | 여러 컬럼으로 이루어진 표 | student_df |
| 컬럼(Column) | 표의 세로 항목 | name, score |
| 인덱스(Index) | 각 행을 구분하는 번호 또는 이름 | 0, 1, 2 |

한 컬럼을 꺼내면 DataFrame 전체 표에서 Series 하나가 나온다.

~~~mermaid
flowchart LR
    A["DataFrame: 여러 컬럼의 표"] --> B["name 컬럼"]
    A --> C["score 컬럼"]
    C --> D["Series: 컬럼 하나"]
~~~

### 한 컬럼 선택 결과 비교

~~~python
print(type(student_df["score"]))
print(type(student_df[["score"]]))
~~~

- student_df["score"]는 Series를 반환한다.
- student_df[["score"]]는 컬럼 하나인 DataFrame을 반환한다.

대괄호 한 개와 두 개는 결과의 모양이 다르다. 머신러닝 입력 자료처럼 표 형태가 필요할 때는 선택 결과의 모양을 확인한다.

## 3. CSV 파일 읽기

### 실습 환경과 데이터 준비

노트북에서 사용할 가상환경을 켠 뒤 Pandas를 설치한다.

~~~powershell
python -m pip install pandas
~~~

실습 파일은 ./data/titanic.csv 위치에 둔다. 교사가 미리 CSV를 제공하면 아래 데이터 생성 코드는 실행하지 않는다.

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

### 3.1 CSV 파일과 위치

CSV는 행과 열의 값을 쉼표 등으로 구분해 저장하는 파일이다. 수업 폴더의 data 폴더에 Titanic CSV 파일을 둔다.

~~~text
aice-associate/
├─ day1_period3.ipynb
└─ data/
   └─ titanic.csv
~~~

위와 같은 폴더 구조라면 노트북에서 파일을 읽을 경로는 ./data/titanic.csv다. 경로는 노트북이 실행되는 폴더를 기준으로 찾는다.

### 3.2 pd.read_csv()로 읽기

파일을 읽는 순서는 다음과 같다.

~~~mermaid
flowchart LR
    A["titanic.csv 파일"] --> B["pd.read_csv()"]
    B --> C["DataFrame"]
    C --> D["head(), info()로 확인"]
~~~

~~~python
import pandas as pd

titanic = pd.read_csv("./data/titanic.csv")

titanic.head()
~~~

- pd.read_csv(): CSV 파일을 읽어 DataFrame으로 만든다.
- 파일 경로: 읽을 파일의 위치와 이름을 적는다.
- titanic: 읽은 표를 저장한 변수 이름이다.

### 파일 경로를 찾지 못하는 경우

FileNotFoundError가 나오면 현재 폴더, data 폴더, 파일 이름과 확장자를 확인한다.

~~~python
from pathlib import Path

print(Path.cwd())
print(Path("./data/titanic.csv").exists())
~~~

두 번째 결과가 True이면 현재 위치에서 파일을 찾은 것이다.

### CSV 읽기에서 자주 쓰는 설정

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
titanic.head()       # 처음 5개 행
titanic.head(3)      # 처음 3개 행
titanic.tail(3)      # 마지막 3개 행
~~~

head()와 tail()은 원본 데이터를 바꾸지 않고 일부 행을 보여 준다.

### 4.2 표의 크기: shape

~~~python
print(titanic.shape)
~~~

결과가 (891, 15)처럼 나오면 행이 891개, 컬럼이 15개라는 뜻이다. 실제 결과는 사용하는 CSV 파일에 따라 다를 수 있다.

~~~mermaid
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

### 5.1 컬럼 하나 선택

~~~python
age = titanic["age"]
print(age.head())
~~~

컬럼 이름은 문자열로 적는다. 따옴표 없이 age라고 쓰면 컬럼 이름이 아니라 Python 변수로 해석한다.

### 5.2 컬럼 여러 개 선택

~~~python
passenger_info = titanic[["sex", "age", "fare"]]
passenger_info.head()
~~~

컬럼이 여러 개면 대괄호 안에 컬럼 이름의 리스트를 넣는다.

### loc[]와 iloc[] 선택 기준

행과 열을 선택할 때 기준이 이름인지 위치 번호인지 먼저 확인한다.

~~~mermaid
flowchart TD
    A["행·열 선택 기준은?"] --> B["인덱스·컬럼 이름"]
    A --> C["행·열 위치 번호"]
    B --> D["loc[] 사용"]
    C --> E["iloc[] 사용"]
~~~

#### loc[]: 인덱스 이름으로 선택

loc[]는 행의 인덱스 이름과 컬럼 이름을 이용해 선택한다.

~~~python
# 인덱스 0인 행에서 sex와 age 컬럼 선택
print(titanic.loc[0, ["sex", "age"]])

# 인덱스 0부터 2까지에서 sex와 age 컬럼 선택
print(titanic.loc[0:2, ["sex", "age"]])
~~~

loc[행, 열] 순서다. loc의 인덱스 범위는 끝값을 포함한다.

#### iloc[]: 위치 번호로 선택

iloc[]는 행과 열의 위치 번호로 선택한다. 위치 번호는 0부터 시작하며, 범위의 끝값은 포함하지 않는다.

~~~python
# 첫 번째 행의 두 번째 값
print(titanic.iloc[0, 1])

# 처음 3개 행의 처음 2개 컬럼
print(titanic.iloc[0:3, 0:2])
~~~

| 구분 | 선택 기준 | 예 |
|---|---|---|
| loc[] | 인덱스 이름과 컬럼 이름 | titanic.loc[0, "age"] |
| iloc[] | 행과 열의 위치 번호 | titanic.iloc[0, 3] |

## 6. 조건에 맞는 행 찾기

### 6.1 조건 하나로 찾기

조건을 대괄호 안에 넣으면 조건이 참인 행만 선택한다. Pandas는 각 행에서 조건을 확인하고, 참인 행을 새 결과에 남긴다.

~~~mermaid
flowchart LR
    A["전체 DataFrame"] --> B["각 행에서 조건 확인"]
    B --> C["True인 행 유지"]
    B --> D["False인 행 제외"]
    C --> E["조건에 맞는 DataFrame"]
~~~

~~~python
adult_passengers = titanic[titanic["age"] >= 18]

print(adult_passengers.shape)
adult_passengers[["sex", "age"]].head()
~~~

age >= 18은 각 행의 나이가 18 이상인지 확인한다. 나이가 비어 있는 행은 이 조건에 해당하지 않는다.

### 6.2 여러 조건을 함께 사용

~~~python
female_survivors = titanic[
    (titanic["sex"] == "female") &
    (titanic["survived"] == 1)
]

female_survivors[["sex", "age", "survived"]].head()
~~~

- &: 두 조건이 모두 참인 행(AND)
- |: 두 조건 중 하나라도 참인 행(OR)
- 조건마다 괄호를 쓴다.

~~~python
first_or_second_class = titanic[
    (titanic["pclass"] == 1) |
    (titanic["pclass"] == 2)
]
~~~

Pandas 조건에서는 Python의 and, or 대신 &, |를 사용한다.

### 6.3 여러 값 중 하나에 해당하는 행: isin()

~~~python
selected_classes = titanic[
    titanic["pclass"].isin([1, 2])
]

selected_classes[["pclass", "sex", "age"]].head()
~~~

isin([1, 2])는 해당 컬럼의 값이 1 또는 2인지 확인한다. 같은 컬럼에서 여러 값을 찾을 때 쓴다.

### 6.4 행과 컬럼을 한 번에 선택

~~~python
female_info = titanic.loc[
    titanic["sex"] == "female",
    ["sex", "age", "fare", "survived"]
]

female_info.head()
~~~

loc[조건, 컬럼목록] 형태로 필요한 행과 열을 한 번에 선택한다.

## 7. DataFrame 기본 정리

이 차시에서는 컬럼과 인덱스를 다루는 기본 문법만 익힌다. 조건을 이용해 의미 있는 새 특성을 만드는 작업은 2일차 특성 공학에서 연습한다.

### 7.1 컬럼 추가하기

새 컬럼을 만들 때는 새 이름에 값을 대입한다. 아래 예시는 간단한 학생 표에 반 이름을 추가한다. 조건에 따라 분석용 특성을 만드는 방법은 2일차 특성 공학에서 배운다.

~~~python
sample = pd.DataFrame({
    "name": ["민수", "지영"],
    "score": [80, 90]
})

sample["class"] = ["A", "B"]
sample
~~~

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
| 처리 결과를 변수에 저장하지 않음 | small = titanic.drop(...) | 기본적으로 원본은 자동 변경되지 않는다. |
| 필터 후 인덱스가 연속 번호라고 생각함 | reset_index(drop=True) | 원래 행의 인덱스가 남아 있을 수 있다. |

## 10. 확인 문제와 정답

### 문제

1. Series와 DataFrame의 차이를 설명하시오.
2. titanic.shape의 결과가 (891, 15)라면 행과 컬럼은 각각 몇 개인가?
3. titanic["age"]와 titanic[["age"]]의 차이는 무엇인가?
4. 1등석 승객만 선택하는 조건을 작성하시오.
5. 여성 승객이면서 생존한 행을 고를 때 두 조건을 연결하는 기호는 무엇인가?
6. 필터링한 데이터의 인덱스를 0부터 다시 붙이려면 어떤 메서드를 사용하는가?

### 정답 및 해설

1. Series는 컬럼 하나에 해당하는 한 줄의 자료이고, DataFrame은 여러 컬럼으로 된 표다.
2. 행 891개, 컬럼 15개다.
3. 첫 번째는 Series, 두 번째는 컬럼 하나를 가진 DataFrame을 반환한다.
4. titanic[titanic["pclass"] == 1]
5. &를 사용하고 각 조건을 괄호로 묶는다.
6. reset_index(drop=True)를 사용한다.

## 11. 다음 차시와 연결

오늘은 Pandas로 표를 읽고 살펴본 뒤 필요한 행과 열을 선택했다. 다음 4교시에는 두 자동차 CSV 파일을 공통 컬럼으로 합치고, 그룹별 개수와 평균을 계산한다.
