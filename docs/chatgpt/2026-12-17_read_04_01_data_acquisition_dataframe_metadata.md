# KNN Weather Forecast — READ 04

## 0. 레포지토리 및 최신 커밋 확인

| 항목 | 확인 결과 |
|---|---|
| Repository | Lucy0915/knn-weather-forecast |
| Branch | `main` |
| 학습 기준 커밋 | [65441b0](https://github.com/Lucy0915/knn-weather-forecast/commit/65441b01d661bd0f8fbe3b34b10731b7002f8d42) |
| 커밋 일시 | 2026-12-17 14:16:04 KST |
| 커밋 메시지 | `[read] 01_data_acquisition.ipynb 4블럭 일부 읽기` |
| GitHub 연동 | 정상 |

### 0.1. 이전 학습 이후 변경 사항

이전 READ 03 학습 기록 저장 커밋인 `7e0ebea`와 현재 커밋을 비교하였다.

| 변경 파일 | 추가 | 삭제 |
|---|---:|---:|
| `notebooks/01_data_acquisition.ipynb` | 13줄 | 6줄 |

이전 학습에서 제안했던 최대 페이지 수 계산이 별도의 변수로 분리되어 있다.

**이전 코드**

```python
if page > math.ceil(total_expected / actual_size):
    raise APIError("페이지 수와 수집 건수 불일치")
```

**현재 코드**

```python
max_pages = math.ceil(total_expected / actual_size)

if page > max_pages:
    raise APIError("페이지 수와 수집 건수 불일치")
```

기존 실행 로직을 유지하면서 계산의 목적과 비교 대상을 명시적으로 표현하였다.

### 0.2. 참조 파일

| 파일 | 참조 목적 |
|---|---|
| [AGENTS.md](https://github.com/Lucy0915/knn-weather-forecast/blob/65441b01d661bd0f8fbe3b34b10731b7002f8d42/AGENTS.md) | 개발 및 학습 지침 |
| [notebooks/01_data_acquisition.ipynb](https://github.com/Lucy0915/knn-weather-forecast/blob/65441b01d661bd0f8fbe3b34b10731b7002f8d42/notebooks/01_data_acquisition.ipynb) | 실제 구현 코드 |
| `docs/posts/01_data_acquisition.md` | 데이터 수집 및 원본 보존 설계 |
| `docs/templates/GPT_READ_TEMPLATE.md` | READ 모드 운영 지침 |
| `docs/templates/GPT_READ_NOTE_TEMPLATE.md` | 학습 기록 보관 양식 |
| `requirements.lock.txt` | 라이브러리 버전 확인 |

현재 커밋에서도 5번 섹션의 시간자료 시험 호출 셀에는 실행 번호와 실행 결과가 없다. 따라서 실제 API 수집 성공 여부는 아직 확인되지 않았다.

---

## 1. 이번 학습 범위

- **작업 모드:** `read`
- **대상 함수:** `collect_period()`
- **위치:** 4. 페이지네이션 및 원본 보존
- **Start Point:** `df = pd.DataFrame(all_rows, dtype=object)`
- **End Point:** `summary` 딕셔너리 정의 종료
- **학습 주제:** DataFrame 생성, 이론상 기대 레코드 수 계산, 수집 메타데이터 구성

최신 커밋의 원본 코드는 다음과 같다.

```python
# CSV 추출용; 데이터 값/열 이름의 전처리를 하지 않는다.
df = pd.DataFrame(all_rows, dtype=object)

expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)

summary = {
    "kind": kind, "station": STATION_ID, "start": start.isoformat(), "end": end.isoformat(),
    "endpoint": ENDPOINTS[kind], "request": build_params(kind, start, end, page_size=page_size),
    "pages": page, "api_total": total_expected, "rows": len(df), "expected_rows": expected,
    "difference": expected - len(df), "completed_at": datetime.now(KST).isoformat(),
}
```

이번 학습에서는 `summary`까지 분석한다. 이후의 CSV 및 JSON 파일 저장, `return df, summary`는 다음 학습 범위로 분리한다.

## 2. 전체 함수에서 담당하는 역할

이전 학습에서는 페이지별 기상 관측 데이터를 검증하고, `all_rows`에 누적한 후 `while` 반복문을 종료하였다.

이번 학습에서는 수집한 데이터를 **표 형태의 자료구조로 변환하고, 수집 결과의 완전성을 평가하기 위한 정보를 구성한다.**

```mermaid
flowchart TD
    A["while 반복문 종료"] --> B["all_rows: list of dict"]
    B --> C["pd.DataFrame(): 표 형태로 변환"]
    C --> D["df: 관측 데이터"]
    E["start, end, kind"] --> F["expected: 이론상 기대 건수"]
    D --> G["len(df): 실제 수집 건수"]
    F --> H["summary: 수집 메타데이터"]
    G --> H
    I["조회 조건, 페이지 수, 완료 시각"] --> H
    D --> J["다음 단계: items.csv 저장"]
    H --> K["다음 단계: metadata.json 저장"]
    classDef current fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    class C,D,F,G,H current
```

이번 단계에서 생성되는 핵심 변수는 세 가지이다.

| 변수 | 자료형 | 역할 |
|---|---|---|
| `df` | `pandas.DataFrame` | 수집한 전체 관측 데이터를 표 형태로 표현 |
| `expected` | `int` | 조회 기간에 이론상 존재해야 하는 관측 레코드 수 |
| `summary` | `dict` | 조회 조건과 수집 결과를 기록하는 메타데이터 |

이 단계는 머신러닝을 위한 전처리(Preprocessing)가 아니라, 수집 결과를 구조화하고 점검하는 단계에 해당한다.

---

## 3. DataFrame 생성

### 3.1. 코드 분석

```python
df = pd.DataFrame(all_rows, dtype=object)
```

앞선 import 영역에는 다음 코드가 존재한다.

```python
import pandas as pd
```

`pd`는 Pandas 모듈의 별칭(Alias)이다.

`pd.DataFrame()`은 Pandas에서 제공하는 DataFrame 클래스의 생성자이다. 클래스에 인자를 전달하여 새로운 DataFrame 객체를 생성하고, 이를 `df`에 할당한다.

| 표현 | 의미 |
|---|---|
| `pd` | Pandas 모듈의 별칭 |
| `DataFrame` | 2차원 표 형식의 자료구조를 제공하는 클래스 |
| `all_rows` | 생성자에 전달하는 원본 데이터 |
| `dtype=object` | 열의 자료형을 object로 지정하는 키워드 인자 |
| `df` | 생성된 DataFrame 객체를 참조하는 변수 |

### 3.2. DataFrame의 일반적인 정의

DataFrame은 행(Row)과 열(Column)로 구성된 2차원 표 형식의 자료구조이다. 각 축에는 레이블이 존재하며, 열마다 서로 다른 자료형을 가질 수 있다.

DataFrame과 함께 학습할 필요가 있는 자료구조는 Series이다.

| 자료구조 | 차원 | 특징 |
|---|---:|---|
| Python `list` | 구조에 따라 달라짐 | 여러 객체를 순서대로 저장 |
| NumPy `ndarray` | N차원 | 일반적으로 하나의 dtype을 사용하는 배열 |
| Pandas `Series` | 1차원 | 인덱스가 존재하는 데이터 배열 |
| Pandas `DataFrame` | 2차원 | 행과 열 레이블이 존재하는 표 |

Pandas의 DataFrame은 2차원 행렬과 유사한 형태를 가지지만, 일반적인 수학적 행렬과 달리 열마다 서로 다른 자료형을 관리할 수 있다.

관련 정의는 [Pandas — DataFrame 공식 문서](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)에서 확인할 수 있다.

### 3.3. `list[dict]`에서 DataFrame으로의 변환

앞서 `all_rows.extend(rows)`를 반복적으로 수행하였으므로, `all_rows`는 다음과 같은 구조를 갖는다.

```python
all_rows = [
    {
        "stnId": "133",
        "tm": "2025-12-01 00:00",
        "ta": "2.1",
        "rn": ""
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 01:00",
        "ta": 1.8,
        "rn": None
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 02:00",
        "ta": "1.5"
    }
]
```

위 데이터는 학습을 위해 서로 다른 자료형, 빈 문자열, `None`, 누락된 Key를 의도적으로 포함한 가상 데이터이다.

이를 DataFrame 생성자에 전달한다.

```python
df = pd.DataFrame(all_rows, dtype=object)
```

**변환 결과**

| Index | stnId | tm | ta | rn |
|---:|---|---|---|---|
| 0 | 133 | 2025-12-01 00:00 | 2.1 | `""` |
| 1 | 133 | 2025-12-01 01:00 | 1.8 | `None` |
| 2 | 133 | 2025-12-01 02:00 | 1.5 | `NaN` |

변환 규칙은 다음과 같다.

- 리스트의 각 딕셔너리는 DataFrame의 한 행을 구성한다.
- 각 딕셔너리의 Key는 DataFrame의 열 이름에 대응한다.
- 각 딕셔너리의 Value는 해당 행과 열의 데이터가 된다.
- 특정 딕셔너리에 존재하지 않는 Key의 위치에는 결측값이 채워질 수 있다.
- 별도의 인덱스를 지정하지 않았으므로 기본 정수 인덱스가 생성된다.

### 3.4. 자료구조와 데이터 흐름

```text
all_rows : list[dict]

[
    {"stnId": "133", "tm": "...00:00", "ta": "2.1", "rn": ""},
    {"stnId": "133", "tm": "...01:00", "ta": 1.8, "rn": None},
    {"stnId": "133", "tm": "...02:00", "ta": "1.5"}
]

                    ↓ pd.DataFrame()

df : pandas.DataFrame

          Column 0   Column 1     Column 2   Column 3
             stnId       tm           ta         rn
Index 0       133       ...00:00      2.1         ""
Index 1       133       ...01:00      1.8         None
Index 2       133       ...02:00      1.5         NaN
```

DataFrame 생성 이후 `all_rows`가 사라지거나 DataFrame으로 자료형이 변경되는 것은 아니다.

```python
type(all_rows)
# <class 'list'>

type(df)
# <class 'pandas.core.frame.DataFrame'>
```

기존 리스트와 별도로 새로운 DataFrame 객체가 생성된다.

---

## 4. `dtype=object`의 의미

이번 코드에서 가장 중요하게 이해할 부분 중 하나이다.

### 4.1. dtype의 일반적인 정의

`dtype`은 Data Type의 약자로, 배열 또는 데이터 열이 어떤 자료형으로 관리되는지를 나타낸다.

일반적인 Pandas의 자료형 예시는 다음과 같다.

| dtype | 의미 |
|---|---|
| `int64` | 64비트 정수 |
| `float64` | 64비트 부동소수점 수 |
| `bool` | 논리값 |
| `datetime64[ns]` | 나노초 해상도의 날짜 및 시각 |
| `str`, `string` | 문자열 계열 자료형 |
| `object` | 일반 Python 객체를 담을 수 있는 자료형 |

Pandas에는 이 외에도 nullable 정수, 범주형 데이터 등 다양한 자료형이 존재한다.

### 4.2. 자료형 추론(Type Inference)

일반적으로 DataFrame을 생성할 때 `dtype`을 별도로 지정하지 않으면 Pandas가 입력 데이터를 기반으로 열의 자료형을 추론한다.

```python
data = [
    {"temperature": 2.1, "humidity": 45},
    {"temperature": 1.8, "humidity": 47}
]

df = pd.DataFrame(data)
```

이 경우 일반적으로 다음과 같이 자료형이 결정된다.

```text
temperature    float64
humidity         int64
```

이를 **자료형 추론(Type Inference)** 이라고 한다.

다만 숫자처럼 보이는 문자열을 DataFrame 생성자가 항상 정수 또는 실수로 변환하는 것은 아니다.

```python
{"temperature": "2.1"}
```

위 값은 문자열로 입력되어 있으므로, 별도의 숫자 변환을 하지 않으면 문자열 또는 object 계열로 관리될 수 있다. 구체적인 기본 dtype은 Pandas 버전과 입력값에 따라 달라진다.

### 4.3. `object` dtype

```python
df = pd.DataFrame(all_rows, dtype=object)
```

여기서 `object`는 따옴표로 감싼 문자열이 아니라 Python의 내장 클래스이다.

Pandas는 이를 dtype 지정값으로 받아 일반 Python 객체를 담는 열 자료형으로 사용한다.

`object` dtype으로 관리되는 열에는 다음과 같이 서로 다른 Python 자료형의 값이 존재할 수 있다.

```python
"2.1"   # str
1.8     # float
None    # NoneType
```

중요한 점은 **`dtype=object`가 모든 값을 문자열로 변환하는 것이 아니라는 사실**이다.

앞서 제시한 가상 데이터에서 `ta` 열을 검사하면 다음과 같다.

```python
for value in df["ta"]:
    print(repr(value), type(value).__name__)
```

출력:

```text
'2.1' str
1.8 float
'1.5' str
```

세 값은 모두 동일한 object dtype의 열에 존재하지만 개별 Python 객체의 자료형은 서로 다르다.

### 4.4. 열의 자료형과 개별 값의 자료형

다음 두 표현을 구분해야 한다.

```python
df["ta"].dtype
```

```python
type(df.loc[0, "ta"])
```

| 표현 | 검사 대상 | 결과 예시 |
|---|---|---|
| `df["ta"].dtype` | ta 열의 자료형 | `object` |
| `type(df.loc[0, "ta"])` | 첫 번째 행의 ta 값 | `str` |
| `type(df.loc[1, "ta"])` | 두 번째 행의 ta 값 | `float` |

`df["ta"]`는 ta 열을 Series로 반환하며, `df.loc[0, "ta"]`는 행 레이블 0과 열 레이블 `"ta"`에 해당하는 값을 조회한다.

Pandas의 dtype은 열 또는 배열의 저장 방식에 관한 정보이며, object dtype에서는 개별 요소가 서로 다른 자료형을 가질 수 있다.

### 4.5. 현재 프로젝트에서 `dtype=object`를 사용하는 이유

프로젝트는 현재 기상 데이터 수집 단계에 있다.

이 단계에서는 다음 작업을 의도적으로 수행하지 않는다.

- 기온이나 습도 문자열의 실수형 변환
- 관측 시각 열의 datetime 변환
- 결측값 대체
- 원본 열 이름 변경
- 스케일링 및 정규화

기상 관측값은 API에서 문자열로 반환될 수 있으며, 숫자형 변환과 결측값의 처리 기준은 이후 EDA 및 전처리 과정에서 결정할 예정이다.

따라서 `dtype=object`는 자료형 추론에 따른 의도하지 않은 변환을 줄이고, 관측값을 수집 단계의 형태에 가깝게 유지하려는 선택이다.

다만 완전한 원본 보존을 보장하는 것은 아니다. 이에 대한 한계는 뒤의 코드 리뷰 항목에서 설명한다.

### 4.6. Pandas 버전 및 실행 검증 범위

현재 저장소의 `requirements.lock.txt`에는 다음 버전이 명시되어 있다.

```text
pandas==3.1.2
numpy==2.5.5
```

이번에 열람한 Pandas 공식 문서는 3.0.5 버전으로 표시되었으며, GPT의 독립 실행 환경에는 Pandas 2.2.3이 설치되어 있다.

따라서 가상 데이터의 실행 결과는 Pandas 2.2.3에서 확인한 결과이며, 프로젝트에 기록된 3.1.2 버전에서 동일한 세부 동작을 보장한다고 판단하지 않는다.

사용자의 Notebook 환경에서는 다음 코드로 실제 버전을 확인할 수 있다.

```python
print(pd.__version__)
```

## 5. DataFrame의 기본 구조 확인

이번 코드에서는 이후 `len(df)`를 사용하므로 DataFrame의 행, 열, 인덱스 구조를 이해하고 있어야 한다.

### 5.1. 주요 속성 및 함수

앞서 생성한 3행 4열의 DataFrame을 기준으로 다음 표현을 확인한다.

| 표현 | 반환값 또는 역할 |
|---|---|
| `df.shape` | `(3, 4)` — 행 수와 열 수 |
| `df.ndim` | `2` — 차원 수 |
| `df.size` | `12` — 전체 셀 수 |
| `len(df)` | `3` — 행 수 |
| `df.index` | 행의 인덱스 객체 |
| `df.columns` | 열 이름을 포함하는 Index 객체 |
| `df.dtypes` | 각 열의 dtype을 포함하는 Series |
| `df.head()` | 처음 5행을 기본값으로 반환 |
| `df.info()` | 행, 열, 자료형 등의 요약 정보를 출력 |

`shape`, `ndim`, `size`, `index`, `columns`, `dtypes`는 속성이므로 괄호 없이 접근한다.

`head()`와 `info()`는 메서드이므로 괄호를 사용한다.

`len(df)`는 DataFrame 객체의 길이를 반환하는 Python 내장 함수이다. DataFrame에서는 행의 개수를 반환한다.

관련 기능은 [Pandas — Essential basic functionality](https://pandas.pydata.org/docs/user_guide/basics.html)에서 확인할 수 있다.

### 5.2. `len(df)`와 `df.size`의 차이

```python
len(df)       # 3
df.shape[0]   # 3
df.shape[1]   # 4
df.size       # 12
```

현재 프로젝트에서 하나의 관측 레코드는 하나의 행을 의미하므로, 전체 관측 건수를 계산하려면 `len(df)`를 사용하는 것이 적절하다.

정상적으로 DataFrame 생성까지 완료되었다면 다음 관계가 성립한다.

```python
len(all_rows) == len(df) == total_expected
```

단, 이 관계는 API가 반환하겠다고 명시한 레코드를 모두 수집했다는 의미이지, 해당 기간의 모든 관측 시각이 존재한다는 의미는 아니다.

---

## 6. 이론상 기대 레코드 수 계산

```python
expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)
```

이 코드는 사용자가 요청한 날짜 범위와 자료 유형에 따라, 누락 없이 관측되었다면 이론상 몇 개의 레코드가 존재해야 하는지를 계산한다.

### 6.1. 날짜 객체 간의 뺄셈

앞서 시험 수집에 사용한 날짜는 다음과 같다.

```python
from datetime import date

start = date(2025, 12, 1)
end = date(2025, 12, 2)
```

두 객체는 `datetime.date` 자료형이다.

Python에서는 날짜 객체끼리 뺄셈을 수행할 수 있다.

```python
delta = end - start

print(delta)
# 1 day, 0:00:00

print(type(delta))
# <class 'datetime.timedelta'>
```

`date` 객체 간의 뺄셈 결과는 `timedelta` 객체이다.

**일반적인 정의:** `timedelta`는 두 날짜 또는 시각 사이의 시간 간격(Duration)을 표현하는 Python 표준 라이브러리 자료형이다.

**현재 프로젝트의 용도:** 조회 시작일과 종료일 사이의 일수 차이를 계산한다.

### 6.2. `.days` 속성

```python
(end - start).days
```

날짜 차이를 나타내는 `timedelta` 객체의 `days` 속성에 접근하여 정수형 일수를 얻는다.

```python
delta.days
# 1
```

`.days`는 메서드가 아니라 속성이므로 `days()`와 같이 작성하지 않는다.

현재는 시간 정보가 없는 `date` 객체끼리 뺄셈을 하므로 정수 단위의 날짜 차이를 얻을 수 있다. 일반적인 `timedelta` 객체에서는 `.days`가 소수점 이하를 포함한 전체 경과 일수를 뜻하지는 않는다는 점도 구분해야 한다.

관련 자료형은 [Python — datetime 공식 문서](https://docs.python.org/3/library/datetime.html)에서 확인할 수 있다.

### 6.3. `+ 1`을 사용하는 이유

```python
(end - start).days + 1
```

현재 프로젝트의 조회 기간은 시작일과 종료일을 모두 포함한다.

```text
2025-12-01       2025-12-02
     ●────────────────●
     시작일           종료일

     날짜 간격: 1일
     포함된 날짜: 2일
```

날짜의 차이는 1일이지만 관측 대상 날짜는 총 2일이기 때문에 1을 추가한다.

| 시작일 | 종료일 | 날짜 차이 | 포함 일수 |
|---|---|---:|---:|
| 12/01 | 12/01 | 0 | 1 |
| 12/01 | 12/02 | 1 | 2 |
| 12/01 | 12/31 | 30 | 31 |

이 계산은 윤년과 월별 일수의 차이도 날짜 객체의 연산을 통해 처리한다.

### 6.4. 조건부 표현식(Conditional Expression)

```python
24 if kind == "hourly" else 1
```

Python에서 조건에 따라 서로 다른 값을 반환하는 표현식이다. 흔히 삼항 연산자(Ternary Operator)라고도 부른다.

일반적인 문법은 다음과 같다.

```python
value_if_true if condition else value_if_false
```

조건이 참이면 앞의 값을, 거짓이면 `else` 뒤의 값을 평가하여 반환한다.

현재 코드에서는 다음과 같이 동작한다.

| `kind` | 조건 결과 | 반환값 |
|---|---|---:|
| `"hourly"` | `True` | 24 |
| `"daily"` | `False` | 1 |

시간자료는 하루 24개, 일자료는 하루 1개의 레코드를 기대한다.

이 표현을 일반적인 `if-else` 문으로 풀어 쓰면 다음과 같다.

```python
if kind == "hourly":
    records_per_day = 24
else:
    records_per_day = 1
```

현재 함수는 앞선 `build_params()`에서 `kind`의 유효성을 검사하므로 허용된 자료 유형을 전제로 한다.

### 6.5. 전체 계산식

수식으로 표현하면 다음과 같다.

$$
E=(D_{\mathrm{end}}-D_{\mathrm{start}}+1)\times f
$$

- $E$: 이론상 기대 레코드 수
- $D_{\mathrm{end}}-D_{\mathrm{start}}$: 두 날짜의 일수 차이
- $f$: 하루당 기대 관측 레코드 수(시간자료 24, 일자료 1)

전체 코드는 다음과 같이 분리해서 생각할 수 있다.

```python
days = (end - start).days + 1

records_per_day = 24 if kind == "hourly" else 1

expected = days * records_per_day
```

예를 들어 2025년 12월 1일부터 2일까지의 시간자료를 수집한다면 다음과 같다.

```python
days = 2
records_per_day = 24

expected = 2 * 24
# 48
```

| 조회 기간 | 포함 일수 | 시간자료 기대 건수 | 일자료 기대 건수 |
|---|---:|---:|---:|
| 2025-12-01 ~ 12-01 | 1 | 24 | 1 |
| 2025-12-01 ~ 12-02 | 2 | 48 | 2 |
| 2025-12-01 ~ 12-31 | 31 | 744 | 31 |
| 2024-02-01 ~ 02-29 | 29 | 696 | 29 |

여기서 `expected`는 관측 레코드의 기대 개수이지, 각 레코드 내부에 기온이나 강수량 등의 모든 필드가 정상적으로 존재한다는 뜻은 아니다.

---

## 7. `total_expected`와 `expected`의 차이

두 변수의 이름이 유사하지만, 이번 학습에서 반드시 구분해야 한다.

| 이론상 기대 건수 | API 응답 전체 건수 | 실제 수집 건수 |
|---:|---:|---:|
| 48 | 46 | 46 |
| expected | total_expected | len(df) |

기대 건수 기준의 데이터 수집 상태 (가상 사례): 수집 46건 / 차이 2건.

API 페이지 수집은 완료되었지만 이론상 관측 건수에 비해 2건이 적다.

| 변수 | 값의 출처 | 의미 |
|---|---|---|
| `total_expected` | API의 `totalCount` | 서버가 반환하겠다고 명시한 전체 건수 |
| `expected` | 날짜 범위와 관측 주기 | 이론상 존재해야 하는 관측 건수 |
| `len(df)` | 실제 수집 결과 | 확보한 관측 건수 |

앞선 페이지네이션에서는 다음 조건이 수집 종료의 기준이었다.

```python
if len(all_rows) == total_expected:
    break
```

위 조건을 충족하더라도 다음 조건이 반드시 성립하는 것은 아니다.

```python
len(df) == expected
```

예를 들어 2일간 48건이 기대되지만 API가 46건만 제공한 경우, 페이지네이션 자체는 정상적으로 완료될 수 있다.

이는 **수집 작업의 완전성(Collection Completeness)** 과 **관측 데이터의 완전성(Data Completeness)** 을 구분하여 판단하기 위한 설계이다.

## 8. 수집 메타데이터 생성 — `summary`

### 8.1. 메타데이터의 정의

Metadata는 데이터를 설명하기 위한 데이터이다.

예를 들어 기온, 습도, 강수량 자체는 관측 데이터이고, 해당 데이터가 어느 관측소에서 언제부터 언제까지 수집되었는지에 대한 정보는 메타데이터에 해당한다.

현재 프로젝트에서 `summary`는 하나의 수집 작업에 대한 조회 조건, 수집 결과 및 완료 시각을 기록한다.

```python
summary = {
    "kind": kind, "station": STATION_ID, "start": start.isoformat(), "end": end.isoformat(),
    "endpoint": ENDPOINTS[kind], "request": build_params(kind, start, end, page_size=page_size),
    "pages": page, "api_total": total_expected, "rows": len(df), "expected_rows": expected,
    "difference": expected - len(df), "completed_at": datetime.now(KST).isoformat(),
}
```

총 12개의 Key-Value 쌍을 가진 딕셔너리이다.

### 8.2. 전체 필드 분석

| Key | Value의 자료형 | 의미 |
|---|---|---|
| `kind` | `str` | 시간자료 또는 일자료 구분 |
| `station` | `str` | 관측소 번호 |
| `start` | `str` | 조회 시작일 |
| `end` | `str` | 조회 종료일 |
| `endpoint` | `str` | 요청 대상 API 주소 |
| `request` | `dict` | API 요청 파라미터 |
| `pages` | `int` | 처리한 페이지 수 |
| `api_total` | `int` | API가 알려준 전체 조회 건수 |
| `rows` | `int` | 실제 수집한 레코드 수 |
| `expected_rows` | `int` | 이론상 기대 레코드 수 |
| `difference` | `int` | 기대 건수와 실제 수집 건수의 차이 |
| `completed_at` | `str` | 수집 결과 요약을 생성한 시각 |

기능에 따라 분류하면 크게 세 가지이다.

| 분류 | 해당 필드 |
|---|---|
| 조회 조건 | kind, station, start, end, endpoint, request |
| 수집 결과 | pages, api_total, rows, expected_rows, difference |
| 실행 기록 | completed_at |

### 8.3. 날짜 문자열 변환 — `isoformat()`

```python
"start": start.isoformat(),
"end": end.isoformat(),
```

`isoformat()`은 날짜 또는 시각 객체를 ISO 형식의 문자열로 변환하는 메서드이다.

```python
start = date(2025, 12, 1)

start.isoformat()
# '2025-12-01'
```

다음 두 표현은 현재 예제에서는 동일한 결과를 얻는다.

```python
start.isoformat()

start.strftime("%Y-%m-%d")
```

그러나 `isoformat()`은 별도의 형식 지정 없이 표준화된 날짜 표현을 얻을 수 있다는 장점이 있다.

앞선 `build_params()`에서는 API의 요청 형식에 맞추어 `strftime("%Y%m%d")`를 사용하였다.

| 표현 | 결과 | 사용 목적 |
|---|---|---|
| `start.strftime("%Y%m%d")` | `"20251201"` | API 요청 규격 |
| `start.isoformat()` | `"2025-12-01"` | 메타데이터 기록 |

날짜 객체를 문자열로 변환하는 이유는 이후 `summary`를 JSON으로 직렬화하기 위해서이기도 하다. Python의 기본 `json.dumps()`는 `date` 객체를 별도의 변환 없이 직접 직렬화하지 못한다.

### 8.4. 딕셔너리 조회 — `ENDPOINTS[kind]`

```python
"endpoint": ENDPOINTS[kind],
```

앞선 2번 섹션에는 자료 유형에 따른 API 주소가 정의되어 있다.

```python
ENDPOINTS = {
    "hourly": "https://apis.data.go.kr/1360000/AsosHourlyInfoService/getWthrDataList",
    "daily": "https://apis.data.go.kr/1360000/AsosDalyInfoService/getWthrDataList",
}
```

`kind`의 값에 따라 해당 API 주소를 조회하여 저장한다.

```python
kind = "hourly"

ENDPOINTS[kind]
# 시간자료 API 주소
```

이는 데이터가 어떤 API를 통해 수집되었는지 추적할 수 있도록 하는 기록이다.

### 8.5. 중첩 딕셔너리 — `request`

```python
"request": build_params(kind, start, end, page_size=page_size),
```

`build_params()`는 API 요청 조건을 담은 딕셔너리를 반환하는 사용자 정의 함수이다.

여기서는 실제 HTTP 요청을 수행하지 않고 요청 조건을 다시 구성하여 메타데이터에 포함한다.

가상의 조회 조건을 기준으로 다음과 같은 형태가 된다.

```python
"request": {
    "pageNo": 1,
    "numOfRows": 10,
    "dataType": "JSON",
    "dataCd": "ASOS",
    "dateCd": "HR",
    "startDt": "20251201",
    "endDt": "20251202",
    "stnIds": "133",
    "startHh": "00",
    "endHh": "23"
}
```

**중첩 딕셔너리(Nested Dictionary)** 란 딕셔너리의 Value로 다른 딕셔너리를 포함하는 구조이다.

```python
summary["request"]
```

위 표현의 반환값은 딕셔너리이며, 다음과 같이 그 내부 요소에 접근할 수 있다.

```python
summary["request"]["numOfRows"]
# 10
```

여기서 `pageNo`가 1이라는 점에도 주의해야 한다.

현재 호출은 다음과 같다.

```python
build_params(kind, start, end, page_size=page_size)
```

`page` 인자를 전달하지 않았기 때문에 함수의 기본값인 1이 사용된다.

따라서 `summary["request"]`는 마지막 페이지의 실제 요청을 기록하는 것이 아니라 **해당 수집 작업의 기본 조회 조건을 기록하는 값**이다.

또한 `build_params()`에는 인증키를 추가하는 로직이 없다. 인증키는 실제 요청 함수인 `request_page()`에서 별도로 결합한다.

그 결과 현재 `summary["request"]`에는 인증키가 포함되지 않는다.

### 8.6. 페이지 및 레코드 수

```python
"pages": page,
"api_total": total_expected,
"rows": len(df),
"expected_rows": expected,
```

앞선 READ 03에서 마지막 페이지의 수집이 완료되면 `page += 1`을 실행하기 전에 `break`가 수행된다는 점을 학습하였다.

따라서 48개의 레코드를 페이지 크기 10으로 수집했다면 다음과 같이 기록된다.

```python
"pages": 5,
"api_total": 48,
"rows": 48,
"expected_rows": 48,
```

`pages`는 현재 함수 호출에서 처리한 페이지 수이며, 실제 HTTP 요청 횟수와는 다를 수 있다.

기존 캐시를 재사용하면 HTTP 요청 없이 페이지를 처리할 수 있고, 일시적인 통신 오류로 재시도하면 한 페이지를 처리하기 위해 여러 HTTP 요청이 발생할 수도 있기 때문이다.

### 8.7. 기대 건수와 실제 건수의 차이

```python
"difference": expected - len(df),
```

수식은 다음과 같다.

$$
\Delta=E-N
$$

- $E$: 이론상 기대 건수
- $N$: 실제 수집 건수
- $\Delta$: 기대 건수와 수집 건수의 차이

예를 들어 다음과 같은 결과가 가능하다.

**수집 건수 및 difference 계산 실습**

채팅 전용 계산기는 아래의 입력값과 Python 예제로 변환하여 보관한다.

| 입력 | 기본값 |
|---|---|
| 자료 유형 | 시간자료 (hourly) |
| 포함 날짜 수 | 2일 |
| 실제 수집 레코드 수 (len(df)) | 46 |

```python
kind = "hourly"  # 또는 "daily"
days = 2  # 1~31
actual = 46  # 0 이상의 정수

expected = days * (24 if kind == "hourly" else 1)
difference = expected - actual

print("expected:", expected)
print("len(df):", actual)
print("difference:", difference)

if difference == 0:
    print("기대 건수와 실제 수집 건수가 일치한다.")
elif difference > 0:
    print(f"기대 건수에 비해 {difference}건 적다.")
else:
    print(f"기대 건수에 비해 {abs(difference)}건 많다. 관측 주기와 식별 기준을 확인해야 한다.")
```

기본값: $\Delta=(2\times24)-46=2$. 기대 건수에 비해 2건 적다.

수집 건수 차이만 계산하는 가상 실습이며 실제 API 응답 검증은 수행하지 않는다.

| `expected` | `len(df)` | `difference` | 해석 |
|---:|---:|---:|---|
| 48 | 48 | 0 | 기대 건수 일치 |
| 48 | 46 | 2 | 기대 건수보다 2건 적음 |
| 48 | 0 | 48 | 관측 레코드 미확보 |
| 48 | 49 | -1 | 기대 건수 초과, 추가 검토 필요 |

`difference`는 결측값이 들어 있는 셀의 개수를 계산하는 변수가 아니다. 관측 레코드의 개수 차이만 나타낸다.

### 8.8. 수집 완료 시각

```python
"completed_at": datetime.now(KST).isoformat(),
```

앞선 환경 설정 셀에는 다음 코드가 존재한다.

```python
from zoneinfo import ZoneInfo

KST = ZoneInfo("Asia/Seoul")
```

따라서 `datetime.now(KST)`는 KST 시간대 정보를 포함한 현재 날짜 및 시각 객체를 반환한다.

```python
datetime.now(KST)
```

이 객체에 `isoformat()`을 적용하여 문자열로 변환한다.

```python
datetime.now(KST).isoformat()
```

가상의 출력:

```text
2026-12-17T14:16:04+09:00
```

| 구성 요소 | 의미 |
|---|---|
| `2026-12-17` | 날짜 |
| `T` | 날짜와 시간의 구분자 |
| `14:16:04` | 시·분·초 |
| `+09:00` | UTC와의 시간 차이 |

이 표현에는 실행 시점에 따라 마이크로초도 포함될 수 있다.

앞서 READ 02에서 학습했던 관측 시각 `when`은 원본의 날짜 및 시각을 비교하기 위한 객체이고, `completed_at`은 수집 프로그램의 실행 시각을 기록하는 값이라는 차이가 있다.

---

## 9. 전체 메타데이터 생성 예시

2025년 12월 1일부터 2일까지의 시간자료를 수집하였고, API가 총 46개의 관측 레코드를 제공했다고 가정한다.

서버의 페이지 크기가 10이며 모든 페이지의 수집이 정상적으로 완료되었다면, `summary`의 내용은 다음과 같은 형태가 된다.

```python
summary = {
    "kind": "hourly",
    "station": "133",
    "start": "2025-12-01",
    "end": "2025-12-02",
    "endpoint": "https://apis.data.go.kr/1360000/AsosHourlyInfoService/getWthrDataList",
    "request": {
        "pageNo": 1,
        "numOfRows": 10,
        "dataType": "JSON",
        "dataCd": "ASOS",
        "dateCd": "HR",
        "startDt": "20251201",
        "endDt": "20251202",
        "stnIds": "133",
        "startHh": "00",
        "endHh": "23"
    },
    "pages": 5,
    "api_total": 46,
    "rows": 46,
    "expected_rows": 48,
    "difference": 2,
    "completed_at": "2026-12-17T14:16:04+09:00"
}
```

이는 실제 수집 결과가 아닌 가상의 메타데이터이다.

해당 데이터를 통해 원본 관측 레코드를 일일이 확인하지 않고도 수집 조건 및 기대 건수와의 차이를 파악할 수 있다.

실제로 Notebook의 8번 섹션에서는 각 월의 `metadata.json`을 읽어 `kind`별로 `rows`, `expected_rows`, `difference`를 합산하는 코드가 존재한다.

즉, 현재 생성하는 `summary`는 단순한 함수 실행 결과 출력용이 아니라 **전체 데이터 수집 현황을 점검하기 위한 후속 처리의 입력 데이터**이기도 하다.

## 10. 주요 프로그래밍 개념 정리

| 개념 | 일반적인 정의 | 현재 프로젝트에서의 용도 |
|---|---|---|
| Alias | 모듈 등에 부여한 별칭 | `pd` |
| DataFrame | 행·열 레이블을 가진 2차원 자료구조 | 전체 관측 레코드 구조화 |
| Series | 인덱스를 가진 1차원 자료구조 | 개별 관측 변수의 열 조회 |
| dtype | 배열 또는 열의 자료형 | 데이터 저장 방식 지정 |
| Type Inference | 입력값에서 자료형을 추론하는 과정 | 의도하지 않은 변환 방지 대상 |
| Object dtype | 일반 Python 객체를 담는 자료형 | 수집 데이터의 형태 유지 |
| timedelta | 날짜·시각 사이의 시간 간격 | 조회 기간 계산 |
| Conditional Expression | 조건에 따라 값을 선택하는 표현식 | 하루당 관측 횟수 결정 |
| Metadata | 데이터를 설명하는 정보 | 수집 조건 및 결과 기록 |
| Nested Dictionary | 다른 딕셔너리를 포함한 딕셔너리 | 요청 파라미터의 구조화 |
| ISO Format | 표준화된 날짜·시간 표현 | 메타데이터의 날짜 및 시각 저장 |
| Data Completeness | 필요한 데이터가 충분히 존재하는 정도 | 기대 관측 건수와 실제 건수 비교 |

---

## 11. 발견된 개선 사항 및 검토 대상

아래 사항은 코드의 동작 설명과 구분한 별도의 코드 리뷰 결과이다. 기존 코드에는 직접 반영하지 않는다.

### 11.1. `dtype=object`와 완전한 원본 보존의 차이

`dtype=object`를 지정해도 DataFrame은 입력된 딕셔너리를 표 형태로 재구성한다.

예를 들어 다음과 같은 세 레코드가 있다.

```python
[
    {"rn": ""},
    {"rn": None},
    {}
]
```

독립 실행 환경의 Pandas 2.2.3에서는 각각 다음과 같이 변환되는 것을 확인하였다.

| 원본 상태 | DataFrame의 값 |
|---|---|
| 빈 문자열 | `""` |
| 명시적인 null에 해당하는 값 | `None` |
| Key 자체가 누락됨 | `NaN` |

이후 CSV로 출력할 경우 이러한 차이가 동일한 빈 필드 등으로 표현될 수 있다.

따라서 DataFrame과 CSV는 원본 데이터를 이용하기 위한 파생 자료이며, 원본 API 응답의 완전한 보존은 앞서 저장한 `page_*.json`에 의존한다.

현재 `docs/posts/01_data_acquisition.md`에도 이러한 CSV의 한계가 명시되어 있으므로 프로젝트의 설계 방향과 일치한다.

### 11.2. 실제 누락 시각을 식별하지 않음

현재 코드는 다음 값만을 계산한다.

```python
difference = expected - len(df)
```

이 값이 2라면 기대 건수에 비해 2건이 적다는 사실은 알 수 있지만, 어떤 날짜와 시각의 데이터가 누락되었는지는 알 수 없다.

향후 EDA 단계에서 `pd.date_range()`로 기대 시각 목록을 생성하고 실제 관측 시각과 비교하는 방법을 검토할 수 있다.

또한 `difference == 0`이라고 하더라도 각 관측 필드의 결측 여부나 자료의 품질까지 보장하지는 않는다.

### 11.3. 일자료의 식별 기준과 완전성

앞선 중복 검증에서는 다음과 같이 식별 키를 생성한다.

```python
key = (station, when)
```

그러나 일자료는 정시 검증을 수행하지 않으므로, 동일한 날짜에 서로 다른 시각을 가진 레코드가 존재하면 현재 중복 검사에서 서로 다른 키로 판단할 수 있다.

실제 일자료가 날짜 형식으로만 제공된다는 전제가 유지된다면 문제가 없겠지만, 엄밀한 일자료 검증을 위해서는 날짜 단위의 식별 기준도 검토할 필요가 있다.

이러한 비정상 응답이 실제 ASOS API에서 발생했는지는 확인되지 않았다.

### 11.4. 메타데이터의 추적 가능성 강화

현재 `summary`에는 요청 페이지 크기가 기록되지만, 서버 응답의 실제 페이지 크기인 `actual_size`는 별도로 저장되지 않는다.

또한 캐시로 처리한 페이지와 신규 API 호출로 처리한 페이지가 구분되지 않는다.

향후 수집 이력에 대한 분석이 필요하다면 다음과 같은 정보를 추가하는 것을 검토할 수 있다.

```python
"requested_page_size": page_size,
"actual_page_size": actual_size,
```

캐시 사용 횟수나 HTTP 재시도 횟수의 기록은 별도의 카운터와 함수 간 정보 전달이 필요하다.

### 11.5. `completed_at`의 정확한 의미

현재 `completed_at`은 `summary`를 생성하는 시점에 기록된다.

이는 페이지 수집 및 DataFrame 생성이 종료된 이후이지만, 최종 `items.csv`와 `metadata.json`의 저장이 완료되기 전이다.

따라서 해당 값은 모든 파일 저장까지 성공한 시각이라기보다 수집 결과 요약을 생성한 시각에 가깝다.

현재의 기록 목적에는 사용할 수 있지만, 향후 작업 완료 시점을 엄밀하게 관리할 경우 이 의미를 명확히 정의해야 한다.

### 11.6. 가독성을 위한 코드 재구성

현재 기대 건수 계산식은 한 줄에 여러 연산이 포함되어 있다.

```python
expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)
```

학습 및 디버깅 과정에서는 중간 결과를 변수에 할당하는 방식도 적절하다.

```python
days = (end - start).days + 1

records_per_day = 24 if kind == "hourly" else 1

expected = days * records_per_day
```

이 방식은 날짜 범위 계산과 자료 유형별 관측 주기를 분리하여 각각의 값을 확인하기 쉽다는 장점이 있다.

`summary` 역시 한 줄에 하나의 Key-Value 쌍을 작성하면 개별 필드의 의미를 주석으로 정리하기 편리하다.

두 개선안 모두 이번 작업에서는 직접 적용하지 않는다.

---

## 12. 직접 실행해 볼 학습 예제

### 12.1. DataFrame 및 dtype 실습

실제 API 호출 없이 새로운 학습 셀에서 실행할 수 있다.

```python
import pandas as pd

all_rows = [
    {
        "stnId": "133",
        "tm": "2025-12-01 00:00",
        "ta": "2.1",
        "rn": ""
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 01:00",
        "ta": 1.8,
        "rn": None
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 02:00",
        "ta": "1.5"
    }
]

df = pd.DataFrame(all_rows, dtype=object)

print(df)
print(df.dtypes)

print("shape:", df.shape)
print("rows:", len(df))

for column in ["ta", "rn"]:
    print("Column:", column)

    for value in df[column]:
        print(repr(value), type(value).__name__)
```

여기서 `repr()`은 객체의 표현 문자열을 얻는 내장 함수이다.

일반적인 `print(value)`보다 빈 문자열과 문자열 자료형을 구분하여 확인하기에 유용하다.

### 12.2. 기대 건수 계산 실습

```python
from datetime import date

start = date(2025, 12, 1)
end = date(2025, 12, 2)

for kind in ["hourly", "daily"]:

    delta = end - start

    days = delta.days + 1

    records_per_day = 24 if kind == "hourly" else 1

    expected = days * records_per_day

    print("자료 유형:", kind)
    print("날짜 차이:", delta)
    print("포함 일수:", days)
    print("하루당 기대 건수:", records_per_day)
    print("전체 기대 건수:", expected)
    print("-" * 30)
```

예상되는 전체 기대 건수는 시간자료 48건, 일자료 2건이다.

### 12.3. GPT의 독립 실행 검증 결과

별도의 Python 환경에서 Pandas 2.2.3과 Python 표준 라이브러리를 사용하여 핵심 연산을 확인하였다.

| 검증 항목 | 확인 결과 |
|---|---|
| 가상 레코드 3개를 DataFrame으로 생성 | `(3, 4)` |
| `dtype=object` 지정 | 전체 4개 열의 dtype이 object |
| 문자열 및 실수 자료형 유지 | 확인 |
| 빈 문자열·None·누락 Key의 변환 | 확인 |
| `len(df)` | 3 |
| 2일간 시간자료 기대 건수 | 48 |
| 동일 시작일 및 종료일의 시간자료 기대 건수 | 24 |
| 2024년 2월의 포함 일수 | 29 |
| 빈 리스트의 DataFrame 생성 | `(0, 0)` |
| KST 시각의 ISO 형식 변환 | `+09:00` 포함 확인 |

실제 기상청 API 호출, 프로젝트의 Notebook 전체 실행 및 `requirements.lock.txt`에 기록된 버전의 설치 환경에서의 검증은 수행하지 않았다.

---

## 13. 직접 학습 내용을 정리하기 위한 연습

**학습 체크리스트**

- [ ] list[dict]가 DataFrame으로 변환되는 원리를 설명할 수 있다.
- [ ] DataFrame과 Series의 차이를 설명할 수 있다.
- [ ] dtype=object가 모든 값을 문자열로 변환하는 것은 아님을 이해했다.
- [ ] 열의 dtype과 개별 객체의 자료형을 구분할 수 있다.
- [ ] len(df), df.shape, df.size의 차이를 설명할 수 있다.
- [ ] date 객체의 뺄셈 결과가 timedelta인 것을 이해했다.
- [ ] 조회 기간 계산에서 +1을 사용하는 이유를 설명할 수 있다.
- [ ] 조건부 표현식을 if-else 문으로 풀어 작성할 수 있다.
- [ ] total_expected와 expected의 차이를 설명할 수 있다.
- [ ] summary의 각 필드가 담당하는 역할을 설명할 수 있다.
- [ ] isoformat() 및 중첩 딕셔너리의 사용 목적을 설명할 수 있다.
- [ ] difference만으로는 누락 관측 시각을 식별할 수 없는 이유를 이해했다.

### 직접 작성할 Notebook Markdown 구조

```markdown
#### 수집 데이터의 DataFrame 변환 및 메타데이터 생성

##### 1. DataFrame 생성
- DataFrame의 정의:
- list[dict]의 변환 원리:
- 행, 열, 인덱스:

##### 2. dtype=object
- dtype의 정의:
- 자료형 추론:
- object dtype의 특징:
- 원본 보존의 한계:

##### 3. 기대 레코드 수 계산
- date와 timedelta의 차이:
- days 속성:
- +1의 이유:
- 조건부 표현식:
- total_expected와 expected의 차이:

##### 4. 수집 메타데이터
- Metadata의 정의:
- 조회 조건 기록:
- 실제 수집 건수 기록:
- 중첩 딕셔너리:
- isoformat():
- completed_at의 의미:

##### 5. 직접 발견한 개선 사항
- 기존 코드:
- 개선하고자 하는 이유:
- 직접 작성한 코드:
```

---

## 14. 다음 학습 시작 위치

다음 READ 05에서는 다음 코드부터 학습한다.

```python
if folder is not None:
    atomic_write(folder / "items.csv", df.to_csv(index=False).encode("utf-8"))
    atomic_write(folder / "metadata.json", json.dumps(summary, ensure_ascii=False, indent=2).encode("utf-8"))

return df, summary
```

다음 학습에서는 CSV 직렬화, JSON 직렬화, UTF-8 인코딩, 인덱스 저장 여부, `ensure_ascii`, `indent` 및 복수 반환값에 대해 학습한다.

이번 학습의 핵심은 **수집을 완료한 관측 레코드를 표 형태로 구성하고, 이론상 기대 관측 건수와 실제 수집 건수를 비교할 수 있는 메타데이터를 생성하는 것**이다.

---

보관 메모: 채팅의 학습 설명 본문, 코드, 표, 수식, 예제, 검토 사항 및 체크리스트를 축약하지 않고 보관하였다. 채팅 전용 도식과 계산기 및 체크리스트는 Markdown 표, Python 예제 및 체크박스로 변환하였다. 공식 문서 참조는 원본 링크로 유지한다. 가상 데이터의 실행 검증은 Pandas 2.2.3에서 수행하였으며 프로젝트의 lock 파일과 동일한 버전은 아니다. 기존 Notebook 및 템플릿은 수정하지 않고 신규 학습 기록만 추가한다. 커밋 접두사는 요청대로 [GPT-docs]를 사용한다.
