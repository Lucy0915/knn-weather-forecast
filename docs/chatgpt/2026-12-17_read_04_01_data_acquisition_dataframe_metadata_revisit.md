# KNN Weather Forecast — READ 04 (복습 및 보충)

## 0. 레포지토리 및 최신 커밋 확인

| 항목 | 확인 결과 |
|---|---|
| Repository | Lucy0915/knn-weather-forecast |
| Branch | `main` |
| 학습 기준 커밋 | [6edf549](https://github.com/Lucy0915/knn-weather-forecast/commit/6edf5494eb3714a2b4b3a99e35b8556864764b83) |
| 커밋 일시 | 2026-12-17 14:24:32 KST |
| 커밋 메시지 | `[GPT-docs] READ 04 DataFrame 및 수집 메타데이터 학습 기록 추가` |
| GitHub 연동 | 정상 |

### 0.1. 이전 학습 이후 변경 사항

이전 READ 03 기록 저장 커밋인 `7e0ebea`와 현재 커밋을 비교하였다.

| 변경 파일 | 추가 | 삭제 |
|---|---:|---:|
| `notebooks/01_data_acquisition.ipynb` | 13줄 | 6줄 |
| `docs/chatgpt/2026-12-17_read_04_01_data_acquisition_dataframe_metadata.md` | 1,279줄 | 0줄 |

앞서 READ 03에서 제안했던 최대 페이지 수 계산을 별도의 변수로 분리한 것을 확인하였다.

```python
max_pages = math.ceil(total_expected / actual_size)

if page > max_pages:
    raise APIError("페이지 수와 수집 건수 불일치")
```

기존 실행 로직을 유지하면서 계산 목적과 비교 대상을 보다 명확하게 표현하였다.

이미 동일한 학습 시작 위치를 다룬 READ 04 문서가 원격 저장소에 존재한다. 따라서 기존 문서를 덮어쓰지 않고 이번 설명은 **READ 04 복습 및 보충 학습 기록**으로 별도 보관한다.

### 0.2. 참조 파일

| 파일 | 참조 목적 |
|---|---|
| [AGENTS.md](https://github.com/Lucy0915/knn-weather-forecast/blob/6edf5494eb3714a2b4b3a99e35b8556864764b83/AGENTS.md) | 개발 및 학습 지침 |
| [notebooks/01_data_acquisition.ipynb](https://github.com/Lucy0915/knn-weather-forecast/blob/6edf5494eb3714a2b4b3a99e35b8556864764b83/notebooks/01_data_acquisition.ipynb) | 실제 구현 코드 |
| `docs/posts/01_data_acquisition.md` | 수집 및 원본 보존 설계 |
| `docs/templates/GPT_READ_TEMPLATE.md` | READ 모드 지침 |
| `docs/templates/GPT_READ_NOTE_TEMPLATE.md` | 학습 기록 양식 |
| `requirements.lock.txt` | 라이브러리 버전 |

현재 Notebook의 5번 섹션 시험 호출 셀에는 실행 번호와 출력 결과가 없다. 실제 기상 API 수집 성공 여부는 아직 확인되지 않았다.

---

## 1. 이번 학습 범위

- **작업 모드:** `read`
- **대상 함수:** `collect_period()`
- **Start Point:** `df = pd.DataFrame(all_rows, dtype=object)`
- **End Point:** `summary` 딕셔너리 정의 종료
- **학습 주제:** DataFrame 생성, 이론상 기대 레코드 수 계산 및 수집 메타데이터 구성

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

이번에는 `summary` 생성까지만 학습한다. 실제 CSV 및 JSON 저장과 함수 반환은 다음 학습 범위로 분리한다.

## 2. 전체 함수에서 담당하는 역할

이전까지 학습한 부분에서는 기상 데이터를 페이지 단위로 수집하고 검증하여 `all_rows`에 누적하였다.

이번에는 반복문 외부에서 수집한 데이터를 **표 형태의 자료구조로 변환하고, 데이터의 수집 조건과 수집 결과를 기록한다.**

```mermaid
flowchart TD
    A["while 반복문 종료"] --> B["all_rows: list of dict"]
    B --> C["DataFrame 생성"]
    D["start, end, kind"] --> E["이론상 기대 레코드 수 계산"]
    C --> F["summary 생성"]
    E --> F
    G["API 전체 건수, 페이지 수, 요청 조건"] --> F
    C --> H["다음 학습: CSV 저장"]
    F --> I["다음 학습: metadata.json 저장"]
    H --> J["df, summary 반환"]
    I --> J
    classDef study fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    class C,E,F study
```

여기서 생성되는 두 객체는 목적이 다르다.

| 객체 | 자료형 | 역할 |
|---|---|---|
| `df` | `pandas.DataFrame` | 실제 기상 관측 데이터 |
| `summary` | `dict` | 데이터의 출처, 조회 조건, 수집 결과 및 건수 차이 기록 |

즉, 관측 데이터와 관측 데이터를 설명하는 정보를 분리하는 구조이다.

---

## 3. DataFrame 생성

### 3.1. 코드 분석

```python
df = pd.DataFrame(all_rows, dtype=object)
```

`pd`는 앞서 Pandas 라이브러리를 불러오면서 지정한 별칭(Alias)이다.

```python
import pandas as pd
```

`pd.DataFrame()`은 DataFrame 객체를 생성하는 클래스 생성자 호출이다.

| 구성 요소 | 의미 |
|---|---|
| `pd` | Pandas 모듈의 별칭 |
| `DataFrame` | 2차원 표 형태의 자료구조를 제공하는 클래스 |
| `all_rows` | DataFrame을 구성할 입력 데이터 |
| `dtype=object` | 생성할 데이터의 자료형 지정 |
| `df` | 생성된 DataFrame 객체를 참조하는 변수 |

DataFrame은 행과 열에 각각 식별자가 존재하는 2차원 자료구조이며, 서로 다른 자료형의 열을 포함할 수 있다. [Pandas 공식 문서](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)

### 3.2. `list[dict]`에서 DataFrame으로 변환

앞서 `all_rows.extend(rows)`를 통해 다음과 같은 형태의 데이터가 만들어졌다.

```python
all_rows = [
    {
        "stnId": "133",
        "tm": "2025-12-01 07:00",
        "ta": "2.1",
        "hm": "65"
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 08:00",
        "ta": "1.8",
        "hm": "63"
    }
]
```

이를 DataFrame에 전달하면 각각의 딕셔너리는 하나의 행(Row)이 되고, 딕셔너리의 Key는 열(Column)의 이름이 된다.

```text
all_rows (list[dict])

Index 0 ── {"stnId": "133", "tm": "...07:00", "ta": "2.1", "hm": "65"}
Index 1 ── {"stnId": "133", "tm": "...08:00", "ta": "1.8", "hm": "63"}
                            │
                            ▼
                  pd.DataFrame(all_rows)
                            │
                            ▼
df (DataFrame)

       stnId     tm                  ta     hm
       ────────────────────────────────────────
  0    133       2025-12-01 07:00     2.1    65
  1    133       2025-12-01 08:00     1.8    63
  ↑      ↑
Index   Column
```

DataFrame의 기본 구조를 정리하면 다음과 같다.

| Index | stnId | tm | ta | hm |
|---:|---|---|---|---|
| 0 | 133 | 2025-12-01 07:00 | 2.1 | 65 |
| 1 | 133 | 2025-12-01 08:00 | 1.8 | 63 |

별도의 인덱스를 지정하지 않았으므로 Pandas가 0부터 시작하는 기본 `RangeIndex`를 생성한다.

### 3.3. 기존 리스트와 DataFrame의 관계

```python
df = pd.DataFrame(all_rows, dtype=object)
```

위 코드가 실행되어도 `all_rows` 자체가 DataFrame으로 변경되는 것은 아니다.

```python
type(all_rows)
# list

type(df)
# pandas.core.frame.DataFrame
```

`all_rows`는 기존 리스트로 유지되며, `df`는 새로 생성한 DataFrame 객체를 참조한다.

다만 DataFrame에 중첩 리스트나 딕셔너리처럼 변경 가능한 객체를 저장하는 경우까지 모든 내부 객체가 깊은 복사된다고 가정해서는 안 된다.

### 3.4. DataFrame과 NumPy 배열의 차이

이전에 학습했던 NumPy의 `ndarray`와 비교하면 다음과 같다.

| 구분 | NumPy ndarray | Pandas DataFrame |
|---|---|---|
| 차원 | 1차원 이상 | 2차원 |
| 자료형 | 배열 전체에 하나의 dtype | 열마다 다른 dtype 가능 |
| 행 식별 | 정수 위치 | Index |
| 열 식별 | 정수 위치 | Column 이름 |
| 주요 용도 | 수치·행렬 연산 | 표 형태 데이터 분석 및 관리 |

현재 프로젝트에서는 각 관측값의 이름과 자료형을 관리해야 하므로 DataFrame을 사용하는 것이 적절하다.

이후 KNN 모델의 입력 데이터를 구성할 때는 필요한 열을 선택하고 수치형으로 변환하여 NumPy 배열 등의 형태로 사용할 수 있다.

---

## 4. `dtype=object`의 의미

### 4.1. dtype(Data Type)

`dtype`은 배열이나 DataFrame의 열이 어떤 방식으로 값을 저장하고 처리하는지 나타내는 자료형 정보이다.

```python
df = pd.DataFrame(all_rows, dtype=object)
```

여기서 `object`는 `"object"`라는 문자열이 아니라 Python의 내장 객체 클래스이다. Pandas는 이를 NumPy의 `object` dtype으로 해석한다.

다음 두 표현 모두 사용할 수 있다.

```python
pd.DataFrame(all_rows, dtype=object)

pd.DataFrame(all_rows, dtype="object")
```

### 4.2. 자료형 추론(Type Inference)

**일반적인 정의**

자료형 추론은 프로그램이 전달된 데이터를 바탕으로 적절한 자료형을 자동으로 결정하는 과정이다.

예를 들어 다음 데이터가 있다고 가정한다.

```python
records = [
    {"temperature": 2.1, "humidity": 65},
    {"temperature": 1.8, "humidity": 63}
]

df_auto = pd.DataFrame(records)
df_object = pd.DataFrame(records, dtype=object)
```

일반적인 자료형 추론 결과를 비교하면 다음과 같다.

| 열 | `df_auto` | `df_object` |
|---|---|---|
| temperature | `float64` | `object` |
| humidity | `int64` | `object` |

`dtype=object`를 지정하면 생성되는 열의 dtype을 `object`로 설정하여 서로 다른 종류의 Python 객체를 담을 수 있도록 한다.

### 4.3. object dtype과 개별 값의 자료형

특히 구분해야 할 개념이다.

**열의 dtype이 object라는 것이 해당 열의 모든 값이 문자열이라는 의미는 아니다.**

```python
df = pd.DataFrame(
    [{"value": "2.1"},
     {"value": 2.1},
     {"value": 65},
     {"value": None}],
    dtype=object
)
```

| Index | 실제 값 | 개별 Python 자료형 | 열의 dtype |
|---:|---|---|---|
| 0 | `"2.1"` | `str` | object |
| 1 | `2.1` | `float` | object |
| 2 | `65` | `int` | object |
| 3 | `None` | `NoneType` | object |

동일한 열에 문자열, 실수, 정수, `None`이 존재할 수 있다.

따라서 다음 두 표현도 의미가 다르다.

```python
df["value"].dtype
```

```python
type(df.at[0, "value"])
```

첫 번째는 열의 저장 자료형을 확인하며, 두 번째는 특정 셀에 존재하는 Python 객체의 자료형을 확인한다.

### 4.4. 현재 프로젝트에서 object를 사용하는 이유

현재 프로젝트의 데이터 수집 단계에서는 기상청에서 제공한 관측값을 가능한 한 그대로 보존하고자 한다.

예를 들어 강수량 `rn`의 원본 값이 다음과 같이 제공될 수 있다.

| 원본 표현 | Python 자료형 | 의미 |
|---|---|---|
| `"0.0"` | str | 문자열로 표현된 수치 |
| `0.0` | float | 실수형 수치 |
| `""` | str | 빈 문자열 |
| `None` | NoneType | JSON null이 역직렬화된 값 |
| 해당 Key 없음 | - | 필드 자체가 존재하지 않음 |

현재 단계에서 이 값들을 모두 숫자 0으로 변환하면 서로 다른 상태를 구분할 수 없게 된다.

그러므로 `dtype=object`를 사용하여 자료형의 강제적인 수치 변환을 피하고, 실제 결측값 처리와 수치형 변환은 이후 전처리 단계에서 수행하려는 설계이다.

### 4.5. object dtype의 한계

DataFrame은 원본 JSON과 완전히 동일한 구조를 보존하지는 않는다.

다음 가상 데이터를 사용한다.

```python
all_rows = [
    {"ta": "2.1", "rn": "", "hm": None},
    {"ta": "1.8", "hm": 65}
]

df = pd.DataFrame(all_rows, dtype=object)
```

| Index | ta | rn | hm |
|---:|---|---|---|
| 0 | `"2.1"` | `""` | `None` |
| 1 | `"1.8"` | `NaN` | `65` |

두 번째 딕셔너리에는 `rn` Key 자체가 없지만, DataFrame에서는 모든 행이 동일한 열 구조를 가져야 하므로 누락된 위치에 결측값이 만들어진다.

따라서 다음 두 자료를 구분해야 한다.

```text
page_0001.json
    └─ 원본 API 응답 구조 및 값 보존

DataFrame → items.csv
    └─ 분석에 편리하도록 표 형태로 변환한 파생 데이터
```

**`dtype=object`는 원본 자료형의 보존을 돕는 설정이지, JSON 원본의 완전한 보존을 보장하는 설정은 아니다.**

이것이 이전 학습에서 CSV와 별도로 JSON 응답 바이트를 저장한 이유이기도 하다.

---

## 5. DataFrame의 기본 구조 확인

DataFrame을 생성한 후에는 다음 속성과 메서드를 통해 구조를 확인할 수 있다.

앞선 2행 4열 예시를 기준으로 한다.

| 표현 | 종류 | 결과 또는 용도 |
|---|---|---|
| `df.shape` | 속성 | `(2, 4)` |
| `df.ndim` | 속성 | `2` |
| `df.size` | 속성 | `8` |
| `df.columns` | 속성 | 열 이름을 포함하는 Index |
| `df.index` | 속성 | 행의 Index |
| `df.dtypes` | 속성 | 각 열의 dtype을 나타내는 Series |
| `df.head()` | 메서드 | 기본적으로 처음 5행 |
| `df.info()` | 메서드 | 열, 자료형, non-null 건수 등의 정보 출력 |
| `len(df)` | Python 내장 함수 | `2` |

특히 현재 프로젝트에서는 다음 차이가 중요하다.

```python
len(df)    # 행 개수
df.size    # 전체 셀 개수
```

수집한 관측 데이터가 48행이고 기상 요소를 포함한 열이 20개라면 다음과 같다.

```python
df.shape  # (48, 20)
len(df)   # 48
df.size   # 960
```

수집 메타데이터에는 관측 레코드의 개수를 기록해야 하므로 `len(df)`를 사용한다.

---

## 6. 이론상 기대 레코드 수 계산

```python
expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)
```

이 코드는 요청한 기간 동안 이론적으로 존재해야 하는 관측 레코드의 수를 계산한다.

기능 단위로 분리하면 다음과 같다.

```python
(end - start).days
```

```python
(end - start).days + 1
```

```python
24 if kind == "hourly" else 1
```

마지막으로 두 계산 결과를 곱한다.

### 6.1. 날짜 객체 간의 뺄셈

`start`와 `end`는 `datetime.date` 객체이다.

```python
from datetime import date

start = date(2025, 12, 1)
end = date(2025, 12, 2)

period = end - start
```

`date` 객체끼리 뺄셈을 수행하면 `datetime.timedelta` 객체가 반환된다. [Python datetime 공식 문서](https://docs.python.org/3/library/datetime.html)

| 변수 | 자료형 | 값 |
|---|---|---|
| start | `date` | 2025-12-01 |
| end | `date` | 2025-12-02 |
| period | `timedelta` | 1일 |
| period.days | `int` | 1 |

`timedelta`는 두 날짜 또는 시각 사이의 시간 간격을 표현하는 자료형이다.

```python
print(period)
# 1 day, 0:00:00

print(period.days)
# 1
```

`.days`는 메서드가 아니라 속성이므로 괄호를 붙이지 않는다.

### 6.2. `+ 1`을 사용하는 이유

날짜 간격과 조회 대상 날짜의 개수는 서로 다르다.

```text
start                       end
12월 1일 ───── 1일 간격 ───── 12월 2일
   ●                           ●

날짜 사이의 간격 : 1일
조회 대상 날짜   : 2일
```

현재 API 요청은 시작일과 종료일을 모두 포함하므로 1을 더해야 한다.

| 시작일 | 종료일 | 날짜 차이 | 포함 날짜 수 |
|---|---|---:|---:|
| 12/01 | 12/01 | 0 | 1 |
| 12/01 | 12/02 | 1 | 2 |
| 12/01 | 12/07 | 6 | 7 |
| 12/01 | 12/31 | 30 | 31 |

수식으로 표현하면 다음과 같다.

$$
D=(\text{end}-\text{start}).\text{days}+1
$$

### 6.3. 조건부 표현식(Conditional Expression)

```python
24 if kind == "hourly" else 1
```

Python에서 조건에 따라 하나의 값을 선택하는 표현식이다.

다음과 같은 형태로 구성된다.

```python
value_if_true if condition else value_if_false
```

현재 코드에서는 다음과 같이 동작한다.

```python
if kind == "hourly":
    observations_per_day = 24
else:
    observations_per_day = 1
```

시간별 관측 자료는 하루에 24개, 일별 관측 자료는 하루에 1개의 레코드를 기대한다.

`build_params()`에서 `kind`가 `"hourly"` 또는 `"daily"`인지 이미 검증하므로 현재 문맥에서 `else`는 일자료에 해당한다.

### 6.4. 전체 계산식

$$
E=D\times F
$$

- $E$: 이론상 기대 레코드 수
- $D$: 조회 대상 날짜 수
- $F$: 하루당 기대 관측 횟수

시간자료라면 24, 일자료라면 1을 곱한다.

| 조회 기간 | 날짜 수 | 시간자료 | 일자료 |
|---|---:|---:|---:|
| 하루 | 1 | 24 | 1 |
| 이틀 | 2 | 48 | 2 |
| 1주일 | 7 | 168 | 7 |
| 28일 | 28 | 672 | 28 |
| 30일 | 30 | 720 | 30 |
| 31일 | 31 | 744 | 31 |

현재 프로젝트는 대전 단일 관측소의 KST 관측자료를 대상으로 하며, 모든 시간에 하나씩 관측 레코드가 존재한다는 이상적인 기준으로 기대 건수를 계산한다.

---

## 7. `total_expected`와 `expected`의 차이

이 부분은 변수명이 유사하므로 특히 주의해야 한다.

| 변수 | 값의 출처 | 의미 |
|---|---|---|
| `total_expected` | API 응답의 `totalCount` | API가 제공한다고 알려준 전체 건수 |
| `expected` | 조회 기간 및 관측 빈도 계산 | 이론적으로 존재해야 하는 전체 건수 |
| `len(all_rows)` | Python 리스트 | 실제 누적한 레코드 수 |
| `len(df)` | DataFrame | 실제 표 형태로 구성한 레코드 수 |

예를 들어 이틀간의 시간자료를 조회했으나 API에 관측 데이터가 46개만 존재한다고 가정한다.

| 항목 | 건수 |
|---|---:|
| 이론상 기대 건수 | 48 |
| API 제공 건수 | 46 |
| 실제 수집 건수 | 46 |
| API 제공분 수집 | 완료 (46/46) |
| 이론상 관측 건수와의 차이 | 2건 |

이 경우 `collect_period()`의 페이지네이션은 정상적으로 종료된다.

```python
len(all_rows) == total_expected
# 46 == 46 → True
```

하지만 이론상 기대 건수와 실제 건수에는 차이가 존재한다.

```python
expected - len(df)
# 48 - 46 → 2
```

즉, **API가 제공하는 데이터를 모두 수집했다는 사실과 관측 데이터가 시간적으로 완전하다는 사실은 별개의 문제이다.**

이 구분은 이후 시계열 데이터 전처리 과정에서 매우 중요하다.

---

## 8. 수집 메타데이터 생성 — `summary`

### 8.1. 메타데이터(Metadata)의 정의

메타데이터란 데이터의 출처, 구조, 생성 조건, 수집 시점 등 해당 데이터를 설명하는 정보를 의미한다.

현재 프로젝트에서 실제 기온, 습도, 강수량 등은 `df`에 존재하고, 이러한 데이터가 어떤 조건에서 얼마나 수집되었는지는 `summary`에 존재한다.

```python
summary = {
    "kind": kind, "station": STATION_ID, "start": start.isoformat(), "end": end.isoformat(),
    "endpoint": ENDPOINTS[kind], "request": build_params(kind, start, end, page_size=page_size),
    "pages": page, "api_total": total_expected, "rows": len(df), "expected_rows": expected,
    "difference": expected - len(df), "completed_at": datetime.now(KST).isoformat(),
}
```

전체 필드를 기능별로 분류하면 다음과 같다.

| 분류 | Key | 자료형 | 역할 |
|---|---|---|---|
| 조회 조건 | `kind` | str | 시간자료 또는 일자료 |
| 조회 조건 | `station` | str | 관측소 식별 번호 |
| 조회 조건 | `start` | str | 조회 시작일 |
| 조회 조건 | `end` | str | 조회 종료일 |
| 출처 | `endpoint` | str | API 주소 |
| 출처 | `request` | dict | 조회 요청 파라미터 |
| 수집 결과 | `pages` | int | 처리한 페이지 수 |
| 수집 결과 | `api_total` | int | API가 알려준 전체 건수 |
| 수집 결과 | `rows` | int | 실제 수집한 레코드 수 |
| 품질 지표 | `expected_rows` | int | 이론상 기대 레코드 수 |
| 품질 지표 | `difference` | int | 기대 건수와 실제 건수의 차이 |
| 실행 정보 | `completed_at` | str | 메타데이터 생성 시각 |

### 8.2. 날짜 문자열 변환 — `isoformat()`

```python
"start": start.isoformat(),
"end": end.isoformat(),
```

앞서 `start`와 `end`는 `date` 자료형으로 관리하였다.

그러나 메타데이터를 JSON 파일에 저장할 때에는 날짜 객체를 문자열로 변환하는 것이 필요하다. Python의 기본 `json.dumps()`는 `date` 객체를 별도의 처리 없이 직렬화하지 못하기 때문이다.

```python
start = date(2025, 12, 1)

print(start.isoformat())
# 2025-12-01

print(type(start.isoformat()))
# <class 'str'>
```

`isoformat()`은 ISO 8601 형식에 맞춘 날짜 또는 날짜·시각 문자열을 반환하는 메서드이다.

앞서 등장한 `strftime()`과 비교해 보자.

```python
start.isoformat()
# '2025-12-01'

start.strftime("%Y%m%d")
# '20251201'

start.strftime("%Y-%m-%d")
# '2025-12-01'
```

| 메서드 | 사용 목적 |
|---|---|
| `isoformat()` | 표준적인 날짜·시각 문자열 생성 |
| `strftime()` | 개발자가 지정한 형식의 날짜·시각 문자열 생성 |

현재 `build_params()`에서는 API가 요구하는 날짜 형식을 만들기 위해 `strftime("%Y%m%d")`를 사용하고, `summary`에서는 사람이 읽기 쉽고 표준화된 형태로 기록하기 위해 `isoformat()`을 사용한다.

### 8.3. API 주소 기록 — 딕셔너리 조회

```python
"endpoint": ENDPOINTS[kind],
```

앞서 정의한 `ENDPOINTS`는 조회 유형에 따른 API 주소를 저장하는 딕셔너리이다.

```python
ENDPOINTS = {
    "hourly": "https://apis.data.go.kr/1360000/AsosHourlyInfoService/getWthrDataList",
    "daily": "https://apis.data.go.kr/1360000/AsosDalyInfoService/getWthrDataList",
}
```

`kind`가 `"hourly"`라면 해당 Key에 대응하는 시간자료 API 주소를 반환한다.

`summary`에 이를 기록함으로써 향후 데이터의 출처를 확인할 수 있다.

### 8.4. 요청 파라미터 기록 — 중첩 딕셔너리

```python
"request": build_params(kind, start, end, page_size=page_size),
```

`build_params()`는 새로운 API 요청을 실행하는 함수가 아니다. API 요청에 필요한 파라미터를 담은 딕셔너리를 생성하는 함수이다.

현재 함수의 선언부는 다음과 같다.

```python
def build_params(
    kind,
    start,
    end,
    page=1,
    page_size=PAGE_SIZE
):
```

따라서 다음 호출에서는 `page` 인자가 생략되었으므로 기본값 1이 적용된다.

```python
build_params(kind, start, end, page_size=page_size)
```

예를 들어 `kind="hourly"`, `page_size=10`이라면 다음과 같은 딕셔너리가 생성된다.

```python
{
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

이 딕셔너리는 `summary`의 `"request"`라는 Key에 대응하는 Value로 저장된다.

**중첩 딕셔너리(Nested Dictionary)** 란 딕셔너리의 값으로 또 다른 딕셔너리를 포함하는 자료구조이다.

```python
summary["request"]["numOfRows"]
# 10
```

현재 `request`는 전체 수집 과정의 모든 HTTP 요청 기록이 아니라, 해당 조회 조건을 재구성하기 위한 첫 페이지 기준의 기본 파라미터이다.

또한 현재 `build_params()`에는 API 인증키가 포함되지 않으므로 인증키를 기록하지 않는 구조이다.

### 8.5. 페이지 수 및 수집 결과 기록

```python
"pages": page,
"api_total": total_expected,
"rows": len(df),
"expected_rows": expected,
```

이전 학습에서 `break`가 실행되기 전에 페이지 번호가 증가하지 않는다는 것을 확인하였다.

따라서 정상적으로 수집이 종료되면 `page`에는 마지막으로 처리한 페이지 번호가 남아 있다.

가상의 전체 건수가 46개이며 페이지 크기가 10이라면 다음과 같다.

| 페이지 | 수집 건수 | 누적 건수 |
|---:|---:|---:|
| 1 | 10 | 10 |
| 2 | 10 | 20 |
| 3 | 10 | 30 |
| 4 | 10 | 40 |
| 5 | 6 | 46 |

최종 메타데이터에는 다음 값들이 저장된다.

```python
{
    "pages": 5,
    "api_total": 46,
    "rows": 46,
    "expected_rows": 48
}
```

현재 `pages`는 신규 HTTP 호출 횟수가 아니라 캐시에서 읽은 페이지까지 포함한 처리 페이지 수이다.

### 8.6. 수집 건수 차이 기록

```python
"difference": expected - len(df),
```

수식으로 표현하면 다음과 같다.

$$
\Delta=E-N
$$

- $E$: 이론상 기대 레코드 수
- $N$: 실제 수집한 레코드 수
- $\Delta$: 두 값의 차이

**기대 건수 및 수집 차이 계산 실습**

채팅 계산기의 입력과 로직을 Markdown 보관용 독립 Python 예제로 변환한다.

```python
days = 2              # 조회 대상 날짜 수: 1~31
kind = "hourly"       # hourly 또는 daily
actual = 46           # 실제 수집 레코드 수: 0 이상의 정수

expected = days * (24 if kind == "hourly" else 1)
difference = expected - actual

print("expected:", expected)
print("len(df):", actual)
print("difference:", difference)

if difference == 0:
    print("기대 건수와 실제 건수가 일치한다.")
elif difference > 0:
    print("이론상 기대 건수보다 실제 수집 건수가 적다.")
else:
    print("실제 수집 건수가 이론상 기대 건수보다 많다. 관측 식별 기준과 자료의 구조를 검토해야 한다.")
```

기본값: expected = 48, len(df) = 46, difference = 2. 계산식: 48 - 46 = 2.

건수 비교만으로 실제 누락된 시각이나 개별 기상 변수의 결측 여부를 확인할 수는 없다.

| difference | 해석 |
|---:|---|
| 양수 | 실제 건수가 이론상 기대 건수보다 적음 |
| 0 | 두 건수가 일치함 |
| 음수 | 실제 건수가 이론상 기대 건수보다 많음 |

정상적인 단일 관측소 정시 관측 모델에서는 음수가 예상되지 않지만, 현재 구현에는 초 이하 시각이나 일자료의 날짜별 유일성 등에 대한 검증 한계가 존재하므로 이를 무조건 불가능하다고 단정해서는 안 된다.

### 8.7. 수집 완료 시각 기록

```python
"completed_at": datetime.now(KST).isoformat(),
```

앞서 Notebook에는 다음과 같이 시간대가 정의되어 있다.

```python
from zoneinfo import ZoneInfo

KST = ZoneInfo("Asia/Seoul")
```

`datetime.now(KST)`는 한국 표준시 시간대 정보가 포함된 현재 날짜·시각 객체를 생성한다.

이후 `isoformat()`을 호출하여 문자열로 변환한다.

```python
completed = datetime.now(KST)

completed.isoformat()
# 예시: '2026-12-17T14:20:35.123456+09:00'
```

문자열의 구성을 살펴보면 다음과 같다.

| 문자열 구성 | 의미 |
|---|---|
| 2026-12-17 | 날짜 |
| T | 날짜와 시각 구분 |
| 14:20:35.123456 | 시·분·초·마이크로초 |
| +09:00 | UTC 오프셋 |

ISO 8601 날짜·시각 문자열의 구성

여기서 `completed_at`은 관측 데이터 자체의 관측 시각이 아니다.

관측 시각은 각 레코드의 `tm`에 존재하고, `completed_at`은 현재 프로그램이 수집 요약을 생성한 시각이다.

---

## 9. 전체 메타데이터 생성 예시

다음은 가상의 수집 조건 및 수집 결과이다. 실제 API 응답이 아니다.

| 변수 | 값 |
|---|---|
| kind | hourly |
| STATION_ID | 133 |
| start | 2025-12-01 |
| end | 2025-12-02 |
| page_size | 10 |
| page | 5 |
| total_expected | 46 |
| len(df) | 46 |
| expected | 48 |

이 경우 생성되는 `summary` 딕셔너리는 다음과 같다.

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

    "completed_at": "2026-12-17T14:20:35.123456+09:00"
}
```

`summary`만 확인하더라도 해당 데이터의 조회 조건, 출처, 수집 범위 및 건수 차이를 파악할 수 있다.

이러한 정보를 함께 기록하는 이유는 향후 데이터 수집 과정을 추적하고 재현할 수 있도록 하기 위해서이다.

---

## 10. 주요 프로그래밍 개념 정리

| 개념 | 일반적인 정의 | 현재 프로젝트에서의 용도 |
|---|---|---|
| DataFrame | 행과 열에 식별자가 있는 2차원 자료구조 | 기상 관측 레코드를 표 형태로 구성 |
| dtype | 데이터의 저장 및 처리 자료형 | 관측값의 자료형 관리 |
| Type Inference | 입력값을 기반으로 자료형을 추론하는 과정 | 자동 자료형 변환 이해 |
| object dtype | 다양한 Python 객체를 저장할 수 있는 dtype | 수집 단계의 자료형 보존 |
| RangeIndex | 정수 범위를 기반으로 구성된 인덱스 | 기본 행 식별자 |
| timedelta | 날짜 또는 시각의 간격을 표현하는 객체 | 조회 기간 계산 |
| Conditional Expression | 조건에 따라 값을 선택하는 표현식 | 시간자료와 일자료의 관측 빈도 결정 |
| Metadata | 데이터를 설명하는 정보 | 출처, 요청 조건, 수집 결과 기록 |
| Nested Dictionary | 딕셔너리 내부에 딕셔너리를 포함한 구조 | `summary["request"]` |
| ISO 8601 | 날짜와 시각의 표준적인 표현 형식 | 조회 날짜 및 실행 시각 저장 |
| Data Completeness | 필요한 데이터가 얼마나 완전하게 존재하는지 나타내는 성질 | 기대 건수와 실제 수집 건수 비교 |
| Reproducibility | 동일 조건에서 결과를 재현할 수 있는 성질 | 데이터 출처와 수집 조건 기록 |

---

## 11. 발견된 개선 사항 및 검토 대상

아래 내용은 현재 구현의 동작 설명과 구분한 코드 리뷰 결과이다. 기존 코드를 직접 수정하지 않는다.

### 11.1. 기대 건수 계산의 가독성

현재 구현:

```python
expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)
```

다음처럼 기능 단위의 변수로 분리하면 각 연산의 목적을 보다 명확하게 표현할 수 있다.

```python
total_days = (end - start).days + 1

observations_per_day = 24 if kind == "hourly" else 1

expected = total_days * observations_per_day
```

현재 학습 단계에서 직접 풀어 작성해 보기 적절한 부분이다.

### 11.2. `dtype=object`는 머신러닝 입력에 적합한 최종 자료형이 아님

현재는 데이터 수집 단계이므로 object dtype을 사용하는 것이 설계 목적에 부합한다.

그러나 KNN에서는 일반적으로 수치형 특성 벡터 사이의 거리를 계산해야 한다.

예를 들어 문자열 `"2.1"`과 `"1.8"`은 그대로 유클리드 거리의 입력값으로 사용할 수 없다.

이후 전처리에서는 데이터별 의미에 따라 다음 기능 등을 검토하게 된다.

```python
pd.to_numeric()
pd.to_datetime()
df.astype()
df.isna()
```

현재 단계에서 이를 적용하면 원본 데이터의 표현을 잃을 수 있으므로 수집과 전처리를 분리하는 것이 타당하다.

### 11.3. 실제 누락된 관측 시각을 식별하지 않음

```python
"difference": expected - len(df)
```

이 값은 건수 차이만 알려준다.

예를 들어 48개의 기대 관측 중 2개가 누락되었더라도 어느 날짜의 몇 시 데이터가 누락되었는지는 확인할 수 없다.

이후 전처리 단계에서는 다음과 같은 접근을 고려할 수 있다.

```python
expected_index = pd.date_range(
    start="2025-12-01 00:00",
    end="2025-12-02 23:00",
    freq="h"
)

observed_index = pd.DatetimeIndex(pd.to_datetime(df["tm"]))

missing_times = expected_index.difference(observed_index)
```

위 예제는 시간자료가 KST 기준의 일관된 정시 문자열이며, 비교하는 인덱스의 시간대 설정이 동일하다는 전제하에 사용할 수 있다.

이러한 검증은 향후 시차 특성(Lag Feature)이나 이동평균 특성을 생성할 때 특히 중요하다.

### 11.4. 실제 페이지 크기가 메타데이터에 기록되지 않음

현재 `summary["request"]["numOfRows"]`에는 요청한 페이지 크기가 기록된다.

그러나 실제 페이지 크기인 `actual_size`는 별도로 기록하지 않는다.

추적 가능성을 높이려면 다음 필드를 검토할 수 있다.

```python
"requested_page_size": page_size,
"actual_page_size": actual_size,
```

추가로 캐시에서 읽은 페이지 수와 새로 요청한 페이지 수를 분리해서 기록하는 방법도 있다.

이는 현재 기능의 오류라기보다 향후 데이터 수집 이력을 상세하게 관리하기 위한 개선 사항이다.

### 11.5. `completed_at`의 의미와 실제 실행 완료 시점

현재 코드에서 `completed_at`은 CSV 및 메타데이터 파일 저장보다 먼저 생성된다.

따라서 엄밀하게는 전체 파일 저장까지 성공한 시각이 아니라 **수집 및 DataFrame 생성 이후 요약 정보를 구성한 시각**이다.

또한 저장된 캐시만으로 재실행하는 경우에도 현재 시각으로 갱신되므로 최초 API 호출 시각을 나타내지는 않는다.

필요하다면 수집 시각, 파생 파일 생성 시각, 파일 저장 완료 시각을 구분하는 설계를 고려할 수 있다.

### 11.6. 정상 0건 응답의 DataFrame 구조

API가 정상적으로 전체 건수 0을 반환했다면 다음 코드가 실행될 수 있다.

```python
df = pd.DataFrame([], dtype=object)
```

이 경우 DataFrame에는 행뿐만 아니라 열도 존재하지 않는다.

```python
df.shape
# (0, 0)
```

향후 빈 CSV를 읽거나 특정 열에 접근하는 과정에서 문제가 발생할 수 있다.

정상 0건을 허용할 것인지, 고정된 열 구조를 가진 빈 DataFrame을 생성할 것인지에 대한 정책을 검토할 필요가 있다.

---

## 12. 직접 실행해 볼 학습 예제

### 12.1. DataFrame 및 object dtype 실습

실제 API와 무관한 가상 데이터를 사용한다.

```python
import pandas as pd

all_rows = [
    {
        "stnId": "133",
        "tm": "2025-12-01 07:00",
        "ta": "2.1",
        "rn": "",
        "hm": None
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 08:00",
        "ta": "1.8",
        "hm": 65
    }
]

df = pd.DataFrame(all_rows, dtype=object)

display(df)

print("DataFrame 자료형:", type(df))
print("행과 열:", df.shape)
print("전체 셀 수:", df.size)
print("관측 레코드 수:", len(df))

print(df.dtypes)

print(type(df.at[0, "ta"]))
print(repr(df.at[0, "rn"]))
print(repr(df.at[0, "hm"]))
print(repr(df.at[1, "rn"]))
```

이번 응답을 작성하면서 별도 Python 환경에서 해당 가상 데이터의 변환 결과를 실제로 확인하였다.

| 검증 항목 | 실제 결과 |
|---|---|
| `df.shape` | `(2, 5)` |
| `len(df)` | `2` |
| `df.size` | `10` |
| 모든 열의 dtype | object |
| 첫 번째 `ta`의 자료형 | str |
| 첫 번째 `rn` | 빈 문자열 |
| 첫 번째 `hm` | None |
| 두 번째 `rn` | NaN |
| 빈 리스트로 생성한 DataFrame | `(0, 0)` |

**실행 환경의 차이:** 레포지토리의 `requirements.lock.txt`에는 `pandas==3.1.2`가 기록되어 있지만, 이번 독립 검증에 사용한 환경은 Pandas 2.2.3이다. 사용자 Notebook의 실제 Pandas 버전과 실행 결과는 별도로 확인해야 한다.

```python
print(pd.__version__)
```

참고한 온라인 공식 DataFrame 문서는 3.0.5 버전으로 표시되었다. 따라서 이번 독립 실습을 프로젝트의 lock 버전과 완전히 동일한 환경에서의 검증으로 판단하지 않는다.

### 12.2. 기대 건수 계산 실습

```python
from datetime import date

start = date(2025, 12, 1)
end = date(2025, 12, 2)

for kind in ("hourly", "daily"):

    total_days = (end - start).days + 1

    observations_per_day = 24 if kind == "hourly" else 1

    expected = total_days * observations_per_day

    print("kind:", kind)
    print("total_days:", total_days)
    print("observations_per_day:", observations_per_day)
    print("expected:", expected)
    print("-" * 30)
```

예상 출력:

```text
kind: hourly
total_days: 2
observations_per_day: 24
expected: 48
------------------------------
kind: daily
total_days: 2
observations_per_day: 1
expected: 2
------------------------------
```

날짜 차이에 1을 더한 값이 2일이라는 점은 독립 실행으로 확인하였다. 전체 Notebook과 실제 기상 API 호출은 실행하지 않았다.

---

## 13. 직접 학습 내용을 정리하기 위한 연습

**학습 체크리스트**

- [ ] list[dict]가 DataFrame으로 변환되는 과정을 설명할 수 있다.
- [ ] DataFrame과 NumPy ndarray의 차이를 설명할 수 있다.
- [ ] dtype=object와 개별 값의 Python 자료형을 구분할 수 있다.
- [ ] object dtype이 원본 JSON의 완전한 보존을 의미하지 않는 이유를 설명할 수 있다.
- [ ] df.shape, df.size, len(df)의 차이를 설명할 수 있다.
- [ ] date 객체와 timedelta 객체의 관계를 설명할 수 있다.
- [ ] 기대 건수 계산에서 +1을 사용하는 이유를 설명할 수 있다.
- [ ] 조건부 표현식을 일반 if-else문으로 변환할 수 있다.
- [ ] total_expected와 expected의 차이를 설명할 수 있다.
- [ ] summary와 중첩 딕셔너리의 구조를 설명할 수 있다.
- [ ] isoformat()과 strftime()을 구분할 수 있다.
- [ ] 관측 시각과 completed_at의 차이를 설명할 수 있다.

### 직접 작성할 Notebook Markdown 구조

```markdown
#### DataFrame 및 수집 메타데이터 생성

##### 1. DataFrame
- 일반적인 정의:
- list[dict]에서 DataFrame으로 변환되는 원리:
- NumPy ndarray와의 차이:
- Index와 Column:

##### 2. dtype=object
- dtype의 의미:
- Type Inference:
- 열의 dtype과 개별 셀의 자료형:
- 원본 JSON 보존과의 차이:

##### 3. 기대 관측 건수 계산
- date와 timedelta:
- days 속성:
- +1의 사용 이유:
- 조건부 표현식:
- total_expected와 expected의 차이:

##### 4. 수집 메타데이터
- Metadata의 정의:
- Nested Dictionary:
- isoformat()과 strftime():
- request의 의미:
- difference의 의미:
- completed_at의 의미:

##### 5. 직접 발견한 개선 사항
- 기존 코드:
- 개선하고자 하는 이유:
- 직접 작성한 코드:
```

---

## 14. 다음 학습 시작 위치

이번 학습에서는 `summary` 딕셔너리 생성까지 설명하였다.

다음 READ 05에서는 `collect_period()`의 마지막 부분인 다음 코드부터 학습한다.

```python
if folder is not None:
    atomic_write(folder / "items.csv", df.to_csv(index=False).encode("utf-8"))
    atomic_write(folder / "metadata.json", json.dumps(summary, ensure_ascii=False, indent=2).encode("utf-8"))

return df, summary
```

다음 학습의 주요 개념은 CSV 및 JSON 직렬화, UTF-8 인코딩, `index=False`, `ensure_ascii=False`, `indent=2` 및 함수의 복수 반환값이다.

이번 학습의 핵심은 **수집된 관측 레코드를 DataFrame으로 구성하고, API가 제공하는 데이터의 수집 완료 여부와 이론적인 관측 데이터의 완전성을 구분할 수 있도록 메타데이터를 생성하는 것**이다.

### 참고 문서

- [Pandas — DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)
- [Pandas — Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
- [Python — datetime](https://docs.python.org/3/library/datetime.html)
- [Python — Expressions](https://docs.python.org/3/reference/expressions.html)

---

보관 메모: 설명 본문, 코드, 표, 수식, 예제, 검토 사항 및 체크리스트를 축약하지 않고 기록하였다. 채팅 전용 도식과 계산기는 Markdown 표, 독립 Python 예제 및 체크박스로 변환하였다. 기존 READ 04 문서가 이미 존재하므로 별도의 revisit 문서로 저장한다. 실제 API 및 Notebook 전체 실행은 하지 않았고 가상 데이터 변환 및 날짜 차이만 Pandas 2.2.3 환경에서 독립 실행 검증하였다. 기존 Notebook 및 템플릿을 수정하지 않는다. 커밋 접두사는 [GPT-docs]로 지정한다.
