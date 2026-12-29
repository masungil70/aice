# 1일차 1교시. AICE Associate 과정 안내와 실습 환경 준비

> **오늘 할 일:** AICE Associate 취득을 위한 수업 전체 흐름을 알고, Python과 Jupyter Notebook을 설치해 첫 셀을 실행한다.

## 1. 전체 교육 흐름

이번 교육은 **데이터 분석과 전처리 기초, 머신러닝, 딥러닝을 차례로 배우고 실습한 뒤 모의고사 두 회를 푸는 5일 과정**이다. 1~2일차에는 데이터 분석과 전처리를 배우고, 2일차 6교시에는 자동차 데이터로 전처리 전체 과정을 연습한다. 3일차에는 머신러닝을 배우고 회귀·분류 실습을 하며, 4일차에는 딥러닝을 배운 뒤 회귀와 이진·다중 분류 모델을 실습한다. 5일차에는 회귀 모의고사와 다중 분류 모의고사를 차례로 푼다.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["1일차 현재:<br/>AICE와 Python 환경"] --> B["1~2일차:<br/>데이터 분석과 전처리"]
    B --> C["3일차:<br/>머신러닝 개념과 실습"]
    C --> D["4일차:<br/>딥러닝 개념과 실습"]
    D --> E["5일차:<br/>모의고사 2회와<br/>시험 준비"]
```

| 일자 | 차시별 학습 내용 |
|---|---|
| 1일차 | 1교시 AICE·환경 준비 → 2교시 Python·NumPy → 3교시 Pandas → 4교시 병합·그룹 분석 → 5교시 탐색적 데이터 분석(EDA) → 6교시 시각화 |
| 2일차 | 1교시 결측치·중복 → 2교시 이상치 → 3교시 특성 만들기 → 4교시 인코딩 → 5교시 분할·스케일링 → 6교시 자동차 데이터 전처리 통합 실습 |
| 3일차 | 1~5교시 머신러닝 교육 → 6교시 머신러닝 실습 |
| 4일차 | 1~4교시 딥러닝 교육 → 5교시 회귀 실습 → 6교시 이진 분류와 다중 분류 실습 |
| 5일차 | 모의고사 1차 회귀 → 모의고사 2차 다중 분류 |

## 2. 학습 흐름과 목표

수업이 끝나면 다음을 할 수 있다.

- AICE Associate를 준비하는 이유와 이번 교육의 목표를 말할 수 있다.
- Python 가상환경을 만들고 켤 수 있다.
- Jupyter Notebook(코드와 설명을 셀 단위로 작성·실행하는 도구)을 실행하고 Code 셀과 Markdown 셀을 구분할 수 있다.
- 노트북 파일을 저장하고 다음 수업에 다시 열 수 있다.

### 학습 흐름

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["AICE Associate와<br/>교육 목표 확인"] --> B["Python 설치와<br/>가상환경 준비"]
    B --> C["Jupyter Notebook<br/>설치와 실행"]
    C --> D["Code·Markdown<br/>셀 실행"]
    D --> E["노트북 저장과<br/>다음 수업 확인"]
```

이번 시간에는 시험과 도구를 준비한다. Python 문법은 2교시, Pandas와 데이터 분석은 3교시부터 배운다.

## 3. AICE Associate란?

AICE는 인공지능을 이해하고 실제 문제에 활용하는 능력을 확인하는 자격시험이다. Associate 샘플에는 데이터를 이용한 **예측 문제**가 소개되어 있다. 이번 교육은 AICE Associate 자격 취득을 목표로, 데이터를 살펴보고 정리한 뒤 머신러닝과 딥러닝 모델을 만들고 결과를 확인하는 연습을 한다.

시험의 세부 일정과 응시 환경은 바뀔 수 있으므로, 수업에서는 공식 사이트의 최신 안내와 샘플 문항을 확인한다.

- 공식 샘플 문항: [AICE Associate 샘플 문항](https://aice.study/certi/practice/examRoom)
- 샘플 문항은 문제 유형과 실습 환경을 익히는 데 사용한다. 문항·데이터·코드를 허가 없이 복사하거나 다시 배포하지 않는다.

### 시험 기본 정보

| 항목 | 내용 |
|---|---|
| 문항 수 | 14문항 |
| 시험 시간 | 90분 |
| 합격 기준 | 80점 이상 |

### 오픈북 공식 문서와 API 주소

| 라이브러리 | 공식 문서 | API |
|---|---|---|
| NumPy | <https://numpy.org/doc/stable/> | <https://numpy.org/doc/stable/reference/index.html> |
| Pandas | <https://pandas.pydata.org/docs/> | <https://pandas.pydata.org/docs/reference/index.html> |
| Matplotlib | <https://matplotlib.org/stable/> | <https://matplotlib.org/stable/api/index.html> |
| Seaborn | <https://seaborn.pydata.org/> | <https://seaborn.pydata.org/api.html> |
| scikit-learn | <https://scikit-learn.org/stable/> | <https://scikit-learn.org/stable/api/index.html> |
| TensorFlow | <https://www.tensorflow.org/guide> | <https://www.tensorflow.org/api_docs/python/tf> |
| XGBoost | <https://xgboost.readthedocs.io/en/stable/> | <https://xgboost.readthedocs.io/en/stable/python/python_api.html> |

### 기억할 말

| 용어 | 쉬운 뜻 |
|---|---|
| 인공지능(AI) | 컴퓨터가 사람의 판단이나 작업을 하도록 만드는 기술 분야 |
| 머신러닝(ML) | 데이터를 보고 규칙을 배우게 하는 방법 |
| 딥러닝(DL) | 여러 층의 신경망을 이용해 규칙을 배우는 머신러닝 방법 |

이번 시간은 용어의 관계만 확인한다. 머신러닝은 3일차, 딥러닝은 4일차에 자세히 다룬다.

## 4. Python과 가상환경 준비

### 4.1 Python 설치 확인

이 수업에서는 Windows 10/11을 기준으로 설명한다. PowerShell은 Windows에서 명령을 입력해 프로그램을 실행하는 도구다. 이미 Python 3.12가 설치되어 있으면 설치를 건너뛰고 버전만 확인한다.

1. [Python 공식 다운로드 페이지](https://www.python.org/downloads/)에서 Python Install Manager(Windows용 Python 설치·버전 관리 도구)를 설치한다.
2. Windows PowerShell을 열고 Python 3.12를 설치한다.

```powershell
py install 3.12
```

3. 버전을 확인한다.

```powershell
py -3.12 --version
```

`Python 3.12.x`처럼 버전이 나오면 설치된 것이다. Python 버전은 수강생 모두 같은 기준으로 맞춘다.

### 4.2 수업 폴더 만들기

수업 파일을 한 폴더에 모아 두면 찾기 쉽다. PowerShell에서 다음을 한 줄씩 실행한다.

```powershell
mkdir aice
cd aice
mkdir data
```

`aice`는 노트북과 실습 코드를 저장할 폴더이고, `data`는 나중에 CSV 파일을 넣을 폴더다. CSV는 표의 값을 쉼표로 구분해 저장하는 파일 형식이다. 오늘은 데이터 파일을 다루지 않는다.

### 4.3 가상환경 만들고 켜기

가상환경은 이 수업에서 쓸 Python과 설치 파일을 따로 모아 두는 공간이다. 컴퓨터의 다른 Python 작업과 라이브러리가 섞이는 일을 줄여 준다. `venv`는 Python에서 가상환경을 만드는 모듈이고, `.venv`는 아래 명령으로 만들 폴더 이름이다.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

명령줄 앞에 `(.venv)`가 나타나면 켜진 것이다. 사용 중인 Python과 패키지 설치 도구를 확인한다. `pip`은 Python에 라이브러리 같은 패키지를 설치하고 관리하는 도구다.

```powershell
python --version
python -m pip --version
```

PowerShell에서 활성화가 막히면 명령 프롬프트(cmd)를 열어 수업 폴더로 이동한 뒤 다음을 실행한다.

```bat
.venv\Scripts\activate.bat
```

> `py`를 실행했을 때 예전 Python Launcher(`py` 명령을 Python과 연결하는 도구) 관련 경고가 나오면 Python Install Manager와 기존 Launcher가 함께 설치되어 있을 수 있다. 기존 Launcher를 제거한 뒤 새 터미널에서 다시 확인한다. 설치 방법은 [Python 공식 Windows 안내](https://docs.python.org/3/using/windows.html)를 참고한다.

## 5. Jupyter Notebook 설치와 실행

### 5.1 설치

가상환경이 켜져 있는 상태에서 Jupyter Notebook을 설치한다.

```powershell
python -m pip install --upgrade pip
python -m pip install notebook
```

이번 시간은 노트북 사용만 준비한다. NumPy, Pandas, 그래프·머신러닝·딥러닝 라이브러리는 해당 내용을 배우는 차시에 설치하거나 확인한다.

### 5.2 실행

현재 PowerShell 위치가 `aice`인지 확인하고 실행한다.

```powershell
jupyter notebook
```

브라우저에 파일 목록이 열리면 준비된 것이다. 자동으로 열리지 않으면 PowerShell에 표시된 `http://localhost:...` 주소를 브라우저에 붙여 넣는다. `localhost`는 현재 사용 중인 컴퓨터를 가리키는 주소다.

새 노트북을 만들고 파일 이름을 `day1_1.ipynb`로 바꾼다.

### 5.3 노트북에서 쓰는 세 가지 말

| 말 | 쉬운 뜻 |
|---|---|
| 노트북(Notebook) | 코드, 설명, 실행 결과를 함께 저장하는 파일 |
| 셀(Cell) | 코드나 설명을 입력하는 한 칸 |
| 커널(Kernel) | 셀의 Python 코드를 실행하는 프로그램 |

노트북 파일의 확장자는 `.ipynb`다. 셀은 실행한 순서대로 결과가 쌓인다. 오류가 나면 셀을 위에서부터 차례로 다시 실행한다.

## 6. Code 셀과 Markdown 셀 실습

### 실습 1. Code 셀 실행

Code 셀에 아래 내용을 입력하고 `Shift + Enter`를 누른다.

```python
print("AICE Associate 준비를 시작합니다.")
print(10 + 5)
```

첫 줄은 문장을 보여 주고, 둘째 줄은 계산한 결과 `15`를 보여 준다. 이번 시간은 Python 문법을 배우는 시간이 아니므로 코드가 실행되는지만 확인한다.

### 실습 2. Markdown 셀 작성

새 셀을 만들고 셀 종류를 **Markdown**으로 바꾼 다음 아래 내용을 입력한다. `Shift + Enter`를 누르면 제목과 목록으로 보인다.

```markdown
# 1일차 1교시
- Python과 Jupyter를 준비했다.
- 다음 시간에는 Python과 NumPy를 배운다.
```

### 저장과 종료

- 저장: `Ctrl + S`
- 노트북 종료: 브라우저 탭을 닫은 뒤 PowerShell에서 `Ctrl + C`를 누르고, 종료 질문에 `y` 입력
- 가상환경 끄기: `deactivate`

이번 시간 만든 노트북은 지우지 않는다. 다음 수업부터는 같은 수업 폴더와 가상환경을 사용한다.

## 7. 오늘 배운 내용 확인

1. Python 코드를 실행하는 노트북의 한 칸을 무엇이라고 하는가?
2. 노트북에 설명을 제목이나 목록으로 작성할 때 사용하는 셀 종류는 무엇인가?
3. 가상환경을 만드는 이유를 한 문장으로 말해 보자.
4. 다음 시간에는 무엇을 배우는가?

### 정답 및 해설

1. **셀(Cell)** — 코드나 설명을 입력하는 한 칸이다.
2. **Markdown 셀** — 설명을 제목, 문단, 목록 형태로 적는다.
3. **수업에서 쓰는 Python과 라이브러리를 다른 작업과 분리하기 위해서다.**
4. **Python과 NumPy 핵심 내용** — 변수·자료형, 조건문·반복문, 배열을 다룬다.

## 8. 수업 마무리

오늘은 AICE Associate 취득이라는 교육 목표를 확인하고, Python 가상환경과 Jupyter Notebook을 준비했다. 노트북에 Code 셀과 Markdown 셀을 하나씩 만들어 저장했으면 오늘 목표를 달성한 것이다.

오늘은 자격과 학습 환경을 확인하고, Python 가상환경과 Jupyter Notebook을 준비했다.

~~~mermaid
%%{init: {"flowchart": {"nodeSpacing": 25, "rankSpacing": 35, "padding": 8}, "themeCSS": ".nodeLabel p {padding: 0 8px} foreignObject {overflow: visible}"}}%%
flowchart TD
    A["AICE 과정과<br/>목표 확인"] --> B["Python 설치와<br/>가상환경 준비"]
    B --> C["Jupyter<br/>Notebook 실행"]
    C --> D["Code·Markdown<br/>셀 사용"]
    D --> E["노트북 저장과 종료"]
~~~

다음 시간에는 Python 기초 문법과 NumPy 배열을 배운다. 데이터 분석에 필요한 라이브러리는 각 내용을 배우는 시간에 차례로 준비한다.

## 참고 자료

- [AICE 공식 샘플 문항](https://aice.study/certi/practice/examRoom)
- [Python 공식 Windows 설치 안내](https://docs.python.org/3/using/windows.html)
- [Python 가상환경 안내](https://docs.python.org/3/library/venv.html)
- [Jupyter Notebook](https://jupyter.org/)
