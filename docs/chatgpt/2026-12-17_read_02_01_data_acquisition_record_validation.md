# KNN Weather Forecast — READ 02

## 0. 레포지토리 및 최신 커밋 확인

- Repository: Lucy0915/knn-weather-forecast
- Branch: main
- 학습 기준 커밋: [2e6c378](https://github.com/Lucy0915/knn-weather-forecast/commit/2e6c378567f66cfbc1b883f542707b0be01625a2)
- 커밋 일시: 2026-12-17 12:14:48 KST
- 커밋 메시지: `[read]  01_data_acquisition.ipynb 4블럭 일부 읽기, md지침 조금 수정`
- 조회 성공

### 0.1. 이전 학습 이후 변경 사항

이전 GPT 학습 기록 작성 커밋인 `7254a2d`와 현재 커밋을 비교하였다.

| 변경 파일 | 추가 | 삭제 |
|---|---:|---:|
| `notebooks/01_data_acquisition.ipynb` | 64줄 | 7줄 |
| `docs/templates/GPT_READ_TEMPLATE.md` | 1줄 | 1줄 |

이전 READ 01에서 설명했던 다음 코드가 직접 수정되어 있는 것을 확인했다.

**이전 코드**

```python
if total_expected is None:
    total_expected, actual_size = total, returned_size
elif (total, returned_size) != (total_expected, actual_size):
    raise APIError("페이지 사이 전체 건수 또는 페이지 크기가 변경되었습니다.")
```

**현재 코드**

```python
if (total_expected is None):
    total_expected = total
    actual_size = returned_size

elif (total != total_expected) or (returned_size != actual_size):
    raise APIError("페이지 사이 전체 건수 또는 페이지 크기가 변경되었습니다.")
```

정수형 변수의 비교 및 할당이라는 현재 문맥에서 두 구현의 동작은 동일하다. 변경된 코드에서는 각각의 변수에 대한 할당과 비교 조건이 보다 명시적으로 드러난다.

또한 `GPT_READ_TEMPLATE.md`에 GPT가 작성한 커밋을 구분하기 위한 접두사 관련 요청이 추가되었음을 확인하였다.

### 0.2. 참조 파일

| 파일 | 참조 목적 |
|---|---|
| [AGENTS.md](https://github.com/Lucy0915/knn-weather-forecast/blob/2e6c378567f66cfbc1b883f542707b0be01625a2/AGENTS.md) | 프로젝트 개발 및 학습 지침 |
| [notebooks/01_data_acquisition.ipynb](https://github.com/Lucy0915/knn-weather-forecast/blob/2e6c378567f66cfbc1b883f542707b0be01625a2/notebooks/01_data_acquisition.ipynb) | 실제 구현 코드 |
| `docs/posts/01_data_acquisition.md` | 데이터 수집 설계 근거 |
| `docs/templates/GPT_READ_TEMPLATE.md` | READ 모드 요청 지침 |
| `docs/templates/GPT_READ_NOTE_TEMPLATE.md` | 학습 기록 보관 양식 |
| `requirements.lock.txt` | 라이브러리 버전 확인 |

Notebook에는 이전 시간자료 시험 호출의 `RuntimeError` 출력이 남아 있다. 이번 학습은 최신 소스에 대한 정적 분석이며, 실제 API 호출 및 Notebook 전체 실행을 수행하지 않는다.

---

## 1. 이번 학습 범위

- **작업 모드:** `read`
- **대상 함수:** `collect_period()`
- **위치:** 4. 페이지네이션 및 원본 보존
- **Start Point:** `for row in rows:`
- **End Point:** `seen.add(key)`
- **학습 주제:** 개별 관측 레코드의 유효성 검사 및 중복 검증

현재 커밋에 존재하는 원본 코드는 다음과 같다.

```python
for row in rows:
    try:
        stamp = str(row["tm"])
        # ASOS는 KST 기준. 비교용 파싱만 하고 원본은 바꾸지 않는다.
        when = pd.Timestamp(stamp)
        station = str(row["stnId"])

    except (KeyError, ValueError, TypeError):
        raise APIError("관측 지점 또는 시각 필드 확인 필요") from None
    
    if (pd.isna(when) or station != STATION_ID or not start <= when.date() <= end
            or (kind == "hourly" and (when.minute != 0 or when.second != 0))):
        raise APIError("조회 범위, 정시 또는 관측 지점이 일치하지 않습니다.")
    
    key = (station, when)

    if key in seen:
        raise APIError("중복 관측 키 발견: 페이지 또는 원본 자료 확인 필요")
    
    seen.add(key)
```

이번에는 개별 레코드를 순회하는 `for` 반복문 내부까지만 학습한다. 이후 등장하는 `atomic_write()`, `all_rows.extend()` 및 페이지네이션 종료 조건은 다음 학습 범위로 남겨 둔다.

## 2. 전체 함수에서 담당하는 역할

이전 학습에서는 페이지 번호, 전체 레코드 수, 페이지 크기 등 **페이지 단위의 정합성**을 검사하였다.

이번에는 각 페이지 내부에 존재하는 **개별 레코드 단위의 정합성**을 검사한다.

```mermaid
flowchart TD
    A["READ 01 — 페이지 단위 검증: 페이지 번호, 전체 건수, 페이지 크기, 레코드 수"] --> B
    subgraph READ02["READ 02 — 개별 레코드 검증"]
        B["for row in rows — 레코드 순회"] --> C["pd.Timestamp() — 관측 시각 파싱"]
        C --> D["if (...) — 관측 조건 검증"]
        D --> E["key = (station, when) — 관측 식별 키 생성"]
        E --> F["key in seen — 중복 검증"]
        F --> G["seen.add(key) — 검증된 식별 키 등록"]
    end
    G --> H["다음 학습 — 원본 저장 및 누적: atomic_write(), all_rows.extend(), 반복 종료 판단"]
```

페이지의 레코드 수가 정상적이더라도 다음과 같은 문제가 존재할 수 있다.

- 대전 관측소를 요청했으나 다른 지역의 데이터가 반환됨.
- 요청한 기간에 포함되지 않는 관측 데이터가 존재함.
- 시간별 관측 데이터에 정시가 아닌 관측 시각이 존재함.
- 동일 관측소의 동일 시각 데이터가 중복하여 존재함.
- 관측 시각이나 관측소 번호에 해당하는 필드가 누락됨.

현재 코드에서는 이러한 문제를 발견하면 데이터를 자동 수정하지 않고 `APIError`를 발생시킨다.

---

## 3. 개별 레코드 순회 — `for row in rows`

### 3.1. 코드 분석

```python
for row in rows:
```

앞서 `decode_page(raw)`에서 반환받은 `rows`는 현재 페이지의 관측 레코드를 포함하는 `list[dict]` 구조이다.

가령 다음과 같은 데이터를 수신했다고 가정한다.

```python
rows = [
    {
        "stnId": "133",
        "tm": "2025-12-01 00:00",
        "ta": "2.1"
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 01:00",
        "ta": "1.8"
    },
    {
        "stnId": "133",
        "tm": "2025-12-01 02:00",
        "ta": "1.5"
    }
]
```

자료구조를 계층적으로 표현하면 다음과 같다.

```text
rows (list[dict])
├── rows[0] (dict)
│   ├── stnId: "133"
│   ├── tm: "2025-12-01 00:00"
│   └── ta: "2.1"
├── rows[1] (dict)
│   ├── stnId: "133"
│   ├── tm: "2025-12-01 01:00"
│   └── ta: "1.8"
└── rows[2] (dict)
    ├── stnId: "133"
    ├── tm: "2025-12-01 02:00"
    └── ta: "1.5"
```

하나의 리스트 내부에 3개의 딕셔너리가 존재한다.

### 3.2. 반복문에서의 변수 변화

```python
for row in rows:
    print(row)
```

예상 출력:

```text
{'stnId': '133', 'tm': '2025-12-01 00:00', 'ta': '2.1'}
{'stnId': '133', 'tm': '2025-12-01 01:00', 'ta': '1.8'}
{'stnId': '133', 'tm': '2025-12-01 02:00', 'ta': '1.5'}
```

| 반복 횟수 | `row`가 참조하는 객체 | 자료형 |
|---:|---|---|
| 1 | `rows[0]` | `dict` |
| 2 | `rows[1]` | `dict` |
| 3 | `rows[2]` | `dict` |

`row`라는 변수에는 매 반복마다 리스트의 다음 요소가 할당된다.

주의할 점은 `row`에 새로운 딕셔너리 복사본을 생성하여 할당하는 것이 아니라, 리스트에 들어 있는 기존 딕셔너리 객체를 참조한다는 것이다.

```python
row["ta"] = "10.0"
```

이처럼 딕셔너리를 직접 수정하면 `rows`에 포함된 해당 딕셔너리도 변경된다.

그러나 현재 구현은 `row["tm"]`, `row["stnId"]`를 읽기만 하고, 별도 변수에 검증용 데이터를 할당하므로 원본 레코드의 값을 변경하지 않는다.

### 3.3. 중첩 반복문(Nested Loop)

현재 `for` 반복문은 이미 존재하는 `while True:` 내부에 위치한다.

```python
while True:                # 외부 반복문
    # 페이지 요청 및 검증

    for row in rows:       # 내부 반복문
        # 개별 레코드 검증
```

**일반적인 정의:** 중첩 반복문은 하나의 반복문 내부에 다른 반복문이 존재하는 구조이다.

**현재 프로젝트의 용도:** 외부 `while`은 페이지를 단위로 반복하고, 내부 `for`는 현재 페이지에 포함된 개별 레코드를 단위로 반복한다.

따라서 정상적으로 48개의 레코드를 5페이지에 나누어 수집한다면, 외부 반복문은 5회, 내부 반복문의 본문은 전체에 걸쳐 총 48회 실행된다.

---

## 4. 관측 시각 및 관측소 정보 추출

```python
try:
    stamp = str(row["tm"])
    # ASOS는 KST 기준. 비교용 파싱만 하고 원본은 바꾸지 않는다.
    when = pd.Timestamp(stamp)
    station = str(row["stnId"])

except (KeyError, ValueError, TypeError):
    raise APIError("관측 지점 또는 시각 필드 확인 필요") from None
```

이 코드 블록에서는 현재 레코드에서 관측 시각과 관측소 번호를 추출하고, 비교 및 검증에 적절한 자료형으로 변환한다.

### 4.1. 딕셔너리 접근 및 `str()`

```python
stamp = str(row["tm"])
```

`row["tm"]`은 딕셔너리의 `"tm"`이라는 Key에 대응하는 Value를 반환한다.

가상의 레코드에서 `tm`은 관측 시각이다.

```python
row = {
    "stnId": "133",
    "tm": "2025-12-01 07:00",
    "ta": "2.1"
}
```

다음과 같이 변수의 값이 결정된다.

```python
stamp = str(row["tm"])

print(stamp)
# 2025-12-01 07:00

print(type(stamp))
# <class 'str'>
```

여기서 `str()`은 Python의 내장 문자열 자료형 생성자이며, 전달받은 값을 문자열로 표현한다.

단, `str()`이 데이터의 유효성을 보장하는 것은 아니다.

```python
str(133)   # '133'
str(None)  # 'None'
str(0)     # '0'
```

특히 `None`을 전달했을 때 예외가 발생하는 것이 아니라 `"None"`이라는 문자열이 생성된다는 점에 주의해야 한다.

### 4.2. `pd.Timestamp()`

```python
when = pd.Timestamp(stamp)
```

**일반적인 정의**

`pandas.Timestamp`는 하나의 날짜 및 시각을 표현하는 Pandas의 스칼라 자료형이다. Python 표준 라이브러리의 `datetime.datetime`과 유사하며, 시계열 데이터의 처리와 비교에 사용된다. ([Pandas Timestamp](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Timestamp.html), [Pandas arrays and scalars](https://pandas.pydata.org/pandas-docs/stable/reference/arrays.html))

프로젝트의 `requirements.lock.txt`에는 `pandas==3.1.2`가 명시되어 있다. 다만 현재 사용자의 Notebook 커널이 실제로 해당 버전을 사용 중인지는 별도의 실행 확인이 필요하다.

**현재 프로젝트의 용도**

문자열로 반환된 관측 시각을 날짜 및 시각 비교가 가능한 객체로 변환한다.

```text
stamp (str)
"2025-12-01 07:00"
         ↓ pd.Timestamp(stamp)
         ↓ 문자열 파싱 및 객체 생성
when (pandas.Timestamp)
year: 2025    month: 12    day: 01
hour: 07      minute: 00   second: 00
시간대 정보: 없음 (tz-naive)
```

문자열 상태에서도 형식이 일정하면 날짜의 대소 비교가 가능한 경우가 있지만, 날짜 연산이나 시각 요소 추출을 수행하려면 시간 자료형으로 변환하는 것이 적절하다.

### 4.3. Parsing과 Casting의 차이

| 개념 | 일반적인 정의 | 현재 코드에서의 사용 |
|---|---|---|
| Parsing | 정해진 형식의 데이터를 해석하여 구조화된 값으로 변환 | `pd.Timestamp(stamp)` |
| Type Conversion | 값을 다른 자료형으로 변환 | `str(row["stnId"])` |
| Validation | 데이터가 정해진 조건을 만족하는지 검사 | 이후의 `if` 조건문 |

`pd.Timestamp(stamp)`는 단순히 자료형만 변경하는 것이 아니라 문자열 내부의 연도, 월, 일, 시간, 분, 초 등을 해석하여 날짜·시각 객체를 생성한다.

따라서 현재 문맥에서는 **날짜 및 시각 파싱(Datetime Parsing)** 이라는 표현이 적절하다.

### 4.4. `Timestamp`의 속성과 메서드

```python
when = pd.Timestamp("2025-12-01 07:00")
```

| 표현 | 반환값 | 자료형 |
|---|---|---|
| `when.year` | `2025` | `int` |
| `when.month` | `12` | `int` |
| `when.day` | `1` | `int` |
| `when.hour` | `7` | `int` |
| `when.minute` | `0` | `int` |
| `when.second` | `0` | `int` |
| `when.date()` | `datetime.date(2025, 12, 1)` | `date` |
| `when.time()` | `datetime.time(7, 0)` | `time` |
| `when.tzinfo` | `None` | `NoneType` |

여기서 `when.minute`와 `when.date()`는 사용 문법이 다르다.

- `when.minute`는 객체가 제공하는 **속성(Attribute)** 에 접근한다.
- `when.date()`는 객체가 제공하는 **메서드(Method)** 를 호출한다.

속성에 접근할 때에는 괄호를 사용하지 않으며, 메서드를 실행할 때에는 괄호를 사용한다.

### 4.5. 관측소 번호 추출

```python
station = str(row["stnId"])
```

앞선 섹션에서 프로젝트의 관측소 번호는 다음과 같이 정의되어 있다.

```python
STATION_ID = "133"
```

따라서 API 응답의 관측소 번호도 문자열로 변환하여 동일한 자료형으로 비교한다.

```python
133 == "133"       # False
str(133) == "133"  # True
```

관측소 번호는 산술 연산의 대상이 되는 수치라기보다 특정 관측소를 식별하는 코드이다.

따라서 문자열 자료형으로 관리하는 것이 타당하다. 이러한 식별 코드에는 경우에 따라 선행 0이 포함될 수도 있으므로 무조건 정수형으로 변환하는 것은 적절하지 않을 수 있다.

### 4.6. 변수의 변화 정리

| 변수 | 자료형 | 예시 |
|---|---|---|
| `row` | `dict` | 현재 관측 레코드 |
| `row["tm"]` | 원본 응답의 자료형 | `"2025-12-01 07:00"` |
| `stamp` | `str` | `"2025-12-01 07:00"` |
| `when` | `pd.Timestamp` | `2025-12-01 07:00:00` |
| `station` | `str` | `"133"` |
| `STATION_ID` | `str` | `"133"` |

`when`은 정상적인 시각이 파싱된 경우의 자료형이며, 입력에 따라 결측 시각을 나타내는 `NaT`가 반환될 수도 있다.

---

## 5. 예외 처리

```python
except (KeyError, ValueError, TypeError):
    raise APIError("관측 지점 또는 시각 필드 확인 필요") from None
```

### 5.1. 복수 예외 처리

Python에서는 여러 예외 클래스를 튜플로 묶어서 동일한 예외 처리 코드를 적용할 수 있다.

| 예외 | 일반적인 발생 원인 | 현재 코드에서 가능한 상황 |
|---|---|---|
| `KeyError` | 존재하지 않는 딕셔너리 Key 접근 | `"tm"` 또는 `"stnId"` 누락 |
| `ValueError` | 처리할 수 없는 값 전달 | `"invalid-date"` 등의 날짜 문자열 |
| `TypeError` | 적합하지 않은 자료형 사용 | 지원하지 않는 객체로 연산 또는 변환 시도 |

예를 들어 다음 레코드에는 `"tm"` Key가 존재하지 않는다.

```python
row = {
    "stnId": "133",
    "ta": "2.1"
}

stamp = str(row["tm"])
```

이 경우 `KeyError`가 발생하지만, 현재 코드의 `try-except`에 의해 다음과 같은 프로젝트 전용 예외로 변환된다.

```text
APIError: 관측 지점 또는 시각 필드 확인 필요
```

### 5.2. `from None`

```python
raise APIError("관측 지점 또는 시각 필드 확인 필요") from None
```

예외가 처리되는 과정에서 새로운 예외가 발생하면 Python은 일반적으로 이전 예외와 새로운 예외의 연쇄 관계를 traceback에 표시한다.

`from None`은 이러한 예외 문맥이 기본 traceback에 함께 표시되는 것을 억제한다.

이는 원래 예외 객체가 완전히 삭제된다는 의미는 아니다.

현재 프로젝트에서는 API 응답이나 예외 상세에 포함될 수 있는 민감한 정보의 불필요한 노출을 줄이고, 사용자에게 통일된 오류 메시지를 제공하려는 설계로 볼 수 있다.

다만 이 방식은 개발 과정에서 구체적인 오류 원인을 즉시 구분하기 어렵게 만들 수 있다는 단점도 있다.

---

## 6. 관측 데이터 유효성 검사

```python
if (pd.isna(when) or station != STATION_ID or not start <= when.date() <= end
        or (kind == "hourly" and (when.minute != 0 or when.second != 0))):
    raise APIError("조회 범위, 정시 또는 관측 지점이 일치하지 않습니다.")
```

해당 조건문은 네 가지의 오류 조건을 `or`로 연결한 것이다.

```python
A = pd.isna(when)
B = station != STATION_ID
C = not (start <= when.date() <= end)
D = kind == "hourly" and (when.minute != 0 or when.second != 0)
```

논리적인 구조를 표현하면 다음과 같다.

$$
\text{Error}=A\lor B\lor C\lor D
$$

단, 위의 `A`, `B`, `C`, `D`는 논리 구조를 설명하기 위한 표기이다. 실제 코드에서 네 변수를 미리 계산하도록 변경하면 단락 평가의 동작이 달라질 수 있다.

### 6.1. 조건 A — `pd.isna(when)`

`pd.isna()`는 Pandas에서 결측값(Missing Value)을 검사하는 함수이다. 숫자, 객체, 날짜·시각 등 여러 자료형의 결측 상태를 검사할 수 있다. ([Pandas isna](https://pandas.pydata.org/docs/reference/api/pandas.isna.html))

```python
pd.isna(None)          # True
pd.isna(float("nan"))  # True
pd.isna(pd.NaT)        # True
pd.isna(0)             # False
```

날짜 및 시각 자료형에서 결측값을 표현할 때에는 `NaT`를 사용한다.

| 표현 | 의미 |
|---|---|
| `None` | Python에서 값의 부재를 표현하는 객체 |
| `NaN` | Not a Number, 수치형 결측값 등에 사용 |
| `NaT` | Not a Time, 날짜·시각 계열의 결측값 |
| `pd.NA` | Pandas의 nullable 자료형 등에서 사용하는 결측값 |

현재 코드에서는 다음과 같은 경우를 검출한다.

```python
when = pd.Timestamp("NaT")

pd.isna(when)
# True
```

날짜 파싱 과정에서 항상 예외가 발생하는 것은 아니므로, 파싱 성공 여부와 결측 시각 여부를 별도로 검사해야 한다.

### 6.2. 조건 B — 관측소 번호 검사

```python
station != STATION_ID
```

현재 프로젝트에서 요청하는 관측소 번호는 대전 ASOS의 `"133"`이다.

| `station` | `STATION_ID` | 조건 결과 |
|---|---|---|
| `"133"` | `"133"` | `False` — 정상 |
| `"108"` | `"133"` | `True` — 오류 |
| `"None"` | `"133"` | `True` — 오류 |

요청 파라미터에 관측소 번호를 명시했다고 해서 실제 응답의 관측소 번호까지 반드시 일치한다고 가정하지 않는 방어적 검증이다.

### 6.3. 조건 C — 조회 기간 검증

```python
not start <= when.date() <= end
```

여기에는 Python의 **연쇄 비교(Chained Comparison)** 문법이 사용되었다.

```python
start <= when.date() <= end
```

논리적으로 다음 조건과 동일하다.

```python
(start <= when.date()) and (when.date() <= end)
```

다만 연쇄 비교에서는 가운데 표현식이 한 번만 평가된다는 차이가 있다. ([Python Expressions](https://docs.python.org/3/reference/expressions.html))

앞부분에 `not`을 붙였으므로, 관측 날짜가 요청 범위에 포함되지 않을 때 `True`가 된다.

```python
start = date(2025, 12, 1)
end = date(2025, 12, 2)

when = pd.Timestamp("2025-12-01 07:00")

not (start <= when.date() <= end)
# False
```

**조회 기간의 포함 범위**

```text
11/30     12/01 ======== 12/02     12/03
 오류      정상          정상       오류
           start         end
            [조회 범위]
```

시작일과 종료일을 모두 포함하는 닫힌 날짜 구간이다.

`when.date()`를 사용하는 이유는 `start`, `end`가 날짜 단위의 `datetime.date` 객체이기 때문이다.

따라서 관측 시각에서 시·분·초를 제외한 날짜 부분만 추출하여 동일한 자료형끼리 비교한다.

### 6.4. 조건 D — 정시 관측 여부 검사

```python
(kind == "hourly" and (when.minute != 0 or when.second != 0))
```

해당 조건은 두 단계로 구성된다.

```python
kind == "hourly"
```

먼저 시간자료를 수집하는 상황인지 검사한다.

```python
when.minute != 0 or when.second != 0
```

그다음 분 또는 초가 0이 아닌지 검사한다.

| `kind` | 관측 시각 | 정시 관련 오류 조건 |
|---|---|---|
| `"hourly"` | 07:00:00 | `False` |
| `"hourly"` | 07:30:00 | `True` |
| `"hourly"` | 07:00:15 | `True` |
| `"hourly"` | 13:00:00 | `False` |
| `"daily"` | 07:30:00 | `False` |

마지막 행은 정시 관련 조건만을 평가한 결과이다. 일자료가 임의의 시각을 포함하더라도 데이터 전체가 반드시 정상이라는 의미는 아니다.

설계상 시간자료는 시간 단위의 정시 관측값을 기대하므로 분과 초가 모두 0인지 확인한다.

### 6.5. 단락 평가(Short-circuit Evaluation)

현재 조건문에서 특히 중요한 Python 개념이다.

**일반적인 정의**

`or` 연산은 앞쪽 조건이 참이면 뒤쪽 조건을 평가할 필요가 없다. 반대로 `and` 연산은 앞쪽 조건이 거짓이면 뒤쪽 조건을 평가할 필요가 없다. ([Python Expressions](https://docs.python.org/3/reference/expressions.html))

**현재 프로젝트의 용도**

```python
if pd.isna(when) or ...:
```

만약 `when`이 `NaT`라면 첫 번째 조건인 `pd.isna(when)`에서 이미 `True`가 반환된다.

그러므로 `when.date()` 등의 이후 연산을 수행하지 않고 곧바로 `APIError`를 발생시킨다.

| 조건 | 평가 결과 |
|---|---|
| A. pd.isna(when) | True |
| B. 관측소 번호 검사 | 평가하지 않음 |
| C. 조회 기간 검사 | 평가하지 않음 |
| D. 정시 관측 검사 | 평가하지 않음 |

APIError 발생

따라서 이 조건문의 순서는 단순히 가독성의 문제가 아니라 후속 연산을 안전하게 수행하기 위한 의미도 갖는다.

### 6.6. 가상 레코드별 검증 결과

기준: `kind="hourly"`, 관측소 `"133"`, 조회 기간 2025-12-01~02.

| 관측소 | 관측 시각 | 결과 | 실패 조건 |
|---|---|---|---|
| 133 | 12/01 07:00 | 정상 | 없음 |
| 108 | 12/01 07:00 | 오류 | 관측소 |
| 133 | 12/03 07:00 | 오류 | 조회 기간 |
| 133 | 12/01 07:30 | 오류 | 정시 |
| 133 | NaT | 오류 | 결측 시각 |

모든 오류 조건이 `False`일 때에만 다음 단계인 중복 검증으로 넘어간다.

---

## 7. 관측 식별 키 생성 및 중복 검증

```python
key = (station, when)

if key in seen:
    raise APIError("중복 관측 키 발견: 페이지 또는 원본 자료 확인 필요")

seen.add(key)
```

### 7.1. 복합 식별 키(Composite Key)

```python
key = (station, when)
```

두 개의 요소를 하나의 튜플로 구성한다.

```python
station = "133"
when = pd.Timestamp("2025-12-01 07:00")

key = (station, when)

print(key)
# ('133', Timestamp('2025-12-01 07:00:00'))
```

**일반적인 정의**

복합 키는 두 개 이상의 필드 값을 결합하여 하나의 레코드를 식별하는 키이다.

**현재 프로젝트의 용도**

기상 관측 데이터는 관측소 번호와 관측 시각의 조합으로 하나의 관측 레코드를 식별할 수 있다는 전제를 사용한다.

| 관측소 | 관측 시각 | 동일 관측 여부 |
|---|---|---|
| 133 | 07:00 | 기준 레코드 |
| 133 | 08:00 | 다른 관측 |
| 108 | 07:00 | 다른 관측 |
| 133 | 07:00 | 동일한 식별 키 |

현재 프로젝트는 대전 관측소 한 곳만 대상으로 하므로 관측 시각만을 키로 사용하는 방법도 가능하다.

그러나 관측소와 시각을 함께 사용하면 데이터의 식별 기준을 명확하게 표현하고, 향후 여러 관측소를 지원하도록 확장하기에도 유리하다. 다만 실제 다중 관측소 지원에는 현재 관측소 검증 조건 등도 수정해야 한다.

### 7.2. `seen = set()`

이 변수는 `while True:` 이전에 초기화되어 있다.

```python
seen = set()
```

**일반적인 정의**

`set`은 중복되지 않는 해시 가능한 요소를 저장하는 Python의 집합 자료형이다. 요소의 존재 여부를 검사하거나 중복을 제거하는 데 적합하다. ([Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html))

| 자료형 | 순서 | 중복 허용 | 변경 가능 |
|---|---|---|---|
| `list` | 있음 | 허용 | 가능 |
| `tuple` | 있음 | 허용 | 불가능 |
| `set` | 보장하지 않음 | 불허 | 가능 |
| `dict` | 삽입 순서 유지 | Key 중복 불허 | 가능 |

빈 집합을 생성할 때는 반드시 `set()`을 사용한다.

```python
a = set()  # 빈 set
b = {}     # 빈 dict
```

### 7.3. Hashable과 Hash

집합에 요소를 저장하려면 해당 요소가 해시 가능(Hashable)해야 한다.

해시(Hash)는 객체를 조회하거나 구분하는 데 활용하는 정수 값을 의미한다. 해시값 자체가 반드시 고유한 것은 아니며, 서로 다른 객체에서 같은 해시값이 나오는 해시 충돌도 가능하다.

집합은 이러한 해시값과 객체의 동등성 비교를 활용하여 요소를 관리한다.

```python
key = ("133", pd.Timestamp("2025-12-01 07:00"))
```

문자열과 정상적인 `Timestamp` 객체는 해시 가능하다. 이들로 구성된 튜플 역시 해시 가능하므로 `set`의 요소로 사용할 수 있다.

반면 일반적인 리스트와 딕셔너리는 해시 불가능하다.

```python
seen = set()

seen.add(("133", "07:00"))  # 가능
seen.add(["133", "07:00"])  # TypeError
```

튜플이라고 해서 항상 해시 가능한 것은 아니다. 내부에 리스트처럼 해시 불가능한 요소가 포함된 튜플 역시 집합에 저장할 수 없다.

### 7.4. Membership Test — `in`

```python
if key in seen:
```

`in`은 특정 객체가 컨테이너에 포함되어 있는지 검사하는 멤버십 연산자(Membership Operator)이다.

```python
seen = {"A", "B"}

"A" in seen  # True
"C" in seen  # False
```

현재 코드는 동일한 관측 식별 키가 앞서 등록된 적 있는지를 검사한다.

집합에서의 멤버십 검사는 일반적으로 평균 시간 복잡도가 $O(1)$이므로, 레코드 수가 증가해도 전체 리스트를 매번 순차 검색하는 방식보다 효율적이다. 최악의 경우에는 $O(n)$이 될 수 있다.

| 자료형 | 멤버십 검사 평균 시간 복잡도 |
|---|---|
| `list` | $O(n)$ |
| `set` | $O(1)$ |

### 7.5. `seen.add(key)`

집합에 새로운 요소를 추가하는 메서드이다.

```python
seen = set()

seen.add("A")
seen.add("B")
seen.add("A")

print(len(seen))
# 2
```

집합은 동일한 요소가 이미 존재하면 이를 다시 추가하지 않는다.

그렇다면 현재 코드는 왜 굳이 `if key in seen:`을 먼저 실행하는 것일까?

집합에 동일 키를 추가하는 행위 자체는 오류를 발생시키지 않기 때문이다.

현재 프로젝트의 목적은 중복 데이터를 조용히 제거하는 것이 아니라 **중복이 발생했다는 사실을 감지하고 수집을 중단하는 것**이다.

따라서 먼저 중복 여부를 검사하고, 중복이 없을 때에만 `add()`로 키를 등록한다.

### 7.6. 실제 변수 변화 시뮬레이션

다음 가상 데이터에서는 1페이지에 2개의 레코드가 있으며, 2페이지의 첫 번째 레코드가 이전 페이지의 마지막 관측과 중복된다고 가정한다.

**중복 검증 단계별 실행 — 관측소 133**

| Page | 시각 | ta |
|---:|---|---|
| 1 | 07:00 | 2.1 |
| 1 | 08:00 | 3.0 |
| 2 | 08:00 | 3.2 |
| 2 | 09:00 | 3.8 |

채팅의 인터랙티브 시뮬레이션은 다음 정적 상태표로 보존한다.

| 단계 | 현재 seen 집합 (시각은 2025-12-01) | 다음 검사 대상 | key in seen | 동작 |
|---:|---|---|---|---|
| 0 | set() | 07:00 | False | 중복이 없으므로 seen.add(key)를 수행한다. |
| 1 | {("133", Timestamp("2025-12-01 07:00"))} | 08:00 | False | 중복이 없으므로 seen.add(key)를 수행한다. |
| 2 | {("133", Timestamp("2025-12-01 07:00")), ("133", Timestamp("2025-12-01 08:00"))} | 08:00 | True | 중복이므로 add()를 수행하지 않는다. |
| 3 | 단계 2와 동일 | — | — | APIError: 중복 관측 키 발견 |

08:00 관측은 이미 seen에 존재한다. 09:00 레코드는 검증되지 않는다.

실행 과정을 표로 정리하면 다음과 같다.

| 실행 순서 | 페이지 | 관측 시각 | `key in seen` | `len(seen)` |
|---:|---:|---|---|---:|
| 초기 상태 | - | - | - | 0 |
| 1 | 1 | 07:00 | `False` | 1 |
| 2 | 1 | 08:00 | `False` | 2 |
| 3 | 2 | 08:00 | `True` — 예외 발생 | 2 |
| 4 | 2 | 09:00 | 실행되지 않음 | - |

두 번째 페이지의 08:00 레코드는 기온 값이 이전 레코드와 다르더라도 동일한 식별 키를 가지므로 오류로 처리된다.

`seen`에는 관측 레코드 전체가 아닌 관측소와 관측 시각의 조합만 저장한다는 점이 중요하다.

### 7.7. `seen`을 `while` 외부에 선언하는 이유

현재 코드의 구조는 다음과 같다.

```python
seen = set()

while True:
    # 페이지 요청

    for row in rows:
        # 중복 검증
        seen.add(key)
```

`seen`이 외부 반복문보다 먼저 생성되므로, 페이지가 변경되더라도 기존에 등록된 키가 유지된다.

만약 다음과 같이 작성한다면,

```python
while True:
    seen = set()

    for row in rows:
        # 중복 검증
        seen.add(key)
```

페이지마다 `seen`이 초기화되기 때문에 서로 다른 페이지에 걸쳐 발생하는 중복을 검출하지 못한다.

현재 구현의 중복 검사 범위는 `collect_period()`의 **한 번의 함수 호출에서 수집하는 전체 기간**이다.

함수를 새로 호출하면 `seen`도 새롭게 초기화되므로 서로 다른 함수 호출 사이의 중복을 검증하는 구조는 아니다.

---

## 8. 이번 학습의 주요 프로그래밍 개념

| 개념 | 일반적인 정의 | 현재 프로젝트에서의 용도 |
|---|---|---|
| Nested Loop | 반복문 내부에 다른 반복문을 구성하는 구조 | 페이지 및 레코드 순회 |
| Parsing | 형식에 맞춰 데이터를 해석하는 과정 | 관측 시각 해석 |
| Timestamp | 날짜와 시각을 표현하는 객체 | 관측 시각 비교 및 식별 |
| Attribute | 객체가 제공하는 속성 | 분, 초, 시간대 등 확인 |
| Method | 객체를 통해 호출하는 함수 | `date()`, `add()` |
| Missing Value | 값이 존재하지 않거나 누락된 상태 | `NaT` 검출 |
| Chained Comparison | 연속적인 비교 연산 | 조회 날짜 범위 검증 |
| Short-circuit Evaluation | 결과가 결정되면 나머지 조건 평가를 생략 | 결측 시각에 대한 후속 연산 방지 |
| Composite Key | 여러 필드를 결합한 식별 키 | 관측소와 관측 시각 조합 |
| Hashable | 해시값을 기반으로 집합 등의 요소로 사용할 수 있는 성질 | 관측 식별 키 저장 |
| Membership Test | 컨테이너 내 요소 존재 여부 검사 | 중복 관측 탐지 |
| Data Validation | 데이터가 정의된 조건을 만족하는지 확인 | 데이터 수집의 정합성 보장 |

---

## 9. 발견된 개선 사항 및 검토 대상

아래 사항은 기존 코드의 동작 해석과 구분한 코드 리뷰 결과이다. 이번 작업에서는 해당 코드를 직접 수정하지 않는다.

### 9.1. 복합 조건문의 가독성 개선

현재 구현은 하나의 `if`에 여러 검증 조건을 포함하고 있다.

각 검증을 독립적으로 작성하는 방법도 있다.

```python
if pd.isna(when):
    raise APIError("관측 시각이 결측값입니다.")

if station != STATION_ID:
    raise APIError("관측 지점이 일치하지 않습니다.")

if not (start <= when.date() <= end):
    raise APIError("조회 기간을 벗어났습니다.")

if kind == "hourly":
    if when.minute != 0 or when.second != 0:
        raise APIError("정시 관측 데이터가 아닙니다.")
```

이렇게 작성하면 검증 조건별로 오류 메시지를 분리할 수 있다. 기존 코드의 단락 평가 순서도 유지된다.

앞서 학습한 코드를 명시적인 조건문으로 풀어 작성했던 방식과 유사한 접근이다.

### 9.2. KST 시간대의 명시적 처리 부재

현재 코드에는 다음 주석이 존재한다.

```python
# ASOS는 KST 기준. 비교용 파싱만 하고 원본은 바꾸지 않는다.
when = pd.Timestamp(stamp)
```

하지만 입력값에 시간대 정보가 없다면 `pd.Timestamp()`는 시간대가 지정되지 않은 객체를 생성한다.

이를 **Timezone-naive**라고 한다.

| 구분 | 예시 |
|---|---|
| Timezone-naive | `2025-12-01 07:00:00` |
| Timezone-aware | `2025-12-01 07:00:00+09:00` |

따라서 위 코드는 관측 시각을 KST로 해석한다는 전제를 가지고 있을 뿐, 실제로 KST 시간대 정보를 객체에 설정하는 것은 아니다.

추후 여러 시간대의 데이터와 결합하는 단계에서는 `tz_localize()` 또는 `tz_convert()`의 사용을 검토할 필요가 있다.

두 메서드의 용도는 서로 다르다.

- `tz_localize()`: 시간대가 없는 시각에 시간대 정보를 부여한다.
- `tz_convert()`: 이미 시간대가 설정된 시각을 다른 시간대로 변환한다.

현재 수집 단계에서 이러한 변경이 반드시 필요한 것은 아니며, 실제 API의 시각 표현과 향후 데이터 처리 정책에 따라 결정해야 한다.

### 9.3. 정시 검증의 엄밀성

현재는 분과 초만 검사한다.

```python
when.minute != 0 or when.second != 0
```

따라서 다음과 같이 초 이하의 값이 존재하는 경우에는 검증을 통과할 수 있다.

```python
pd.Timestamp("2025-12-01 07:00:00.500")
```

엄밀한 정시 검증을 수행하려면 `microsecond`, `nanosecond` 속성까지 고려할 수 있다.

또한 시간자료에서 날짜만 포함한 문자열이 파싱되면 자정으로 해석될 수 있으므로, 원본 응답의 시각 형식까지 엄격하게 검사해야 하는지도 검토 대상이다.

다만 이러한 응답이 실제 ASOS API에서 발생하는지는 이번 학습에서 확인하지 않았다.

### 9.4. 전체 레코드의 순서 및 완전성

현재 코드에서는 중복 키, 요청 범위, 정시 여부를 확인하지만, 관측 시각이 반드시 오름차순으로 정렬되어 있는지 검사하지는 않는다.

또한 특정 시간의 관측 데이터가 누락되었다는 사실만으로 즉시 오류를 발생시키지는 않는다.

Notebook의 설계상 관측 시각 누락은 이후 월별 수집 요약에서 확인하도록 되어 있다. 따라서 현재 코드를 수정하기 전에 수집 단계와 전처리 단계의 책임을 어떻게 분리할 것인지 고려해야 한다.

---

## 10. 직접 학습 내용을 정리하기 위한 연습

**학습 체크리스트**

- [ ] for row in rows에서 row가 기존 딕셔너리를 참조한다는 의미를 설명할 수 있다.
- [ ] pd.Timestamp()가 수행하는 파싱과 일반 문자열 변환을 구분할 수 있다.
- [ ] 속성(Attribute)과 메서드(Method)의 차이를 설명할 수 있다.
- [ ] NaT가 예외와 다른 이유를 설명할 수 있다.
- [ ] 연쇄 비교와 not 연산자의 동작을 설명할 수 있다.
- [ ] 단락 평가가 현재 코드에서 필요한 이유를 설명할 수 있다.
- [ ] 관측소와 시각을 하나의 복합 키로 구성하는 이유를 설명할 수 있다.
- [ ] 리스트 대신 집합을 사용하는 이유를 설명할 수 있다.
- [ ] seen을 while 반복문 외부에 선언하는 이유를 설명할 수 있다.
- [ ] 현재 구현의 시간대 및 정시 검증 한계를 설명할 수 있다.

### 직접 실행해 볼 독립 학습 코드

아래 코드는 API 키나 실제 API 호출이 필요하지 않다. 기존 Notebook의 구현과 분리하여 새로운 실습 셀에서 실행할 수 있다.

```python
import pandas as pd

rows = [
    {"stnId": "133", "tm": "2025-12-01 07:00"},
    {"stnId": "133", "tm": "2025-12-01 08:00"},
    {"stnId": "133", "tm": "2025-12-01 07:00"},
]

seen = set()

for row in rows:

    stamp = str(row["tm"])
    when = pd.Timestamp(stamp)
    station = str(row["stnId"])

    key = (station, when)

    print("stamp:", stamp, type(stamp))
    print("when:", when, type(when))
    print("key:", key, type(key))
    print("hash:", hash(key))
    print("중복 여부:", key in seen)

    if key in seen:
        print("중복 발생!")
        break

    seen.add(key)

    print("seen:", seen)
    print("-" * 40)
```

이 예제에서는 학습을 목적으로 `APIError` 대신 출력 및 `break`를 사용하였다. 실제 프로젝트 코드와 달리 예외를 발생시키지 않는다.

집합의 출력 순서와 실제 해시값은 실행 환경에 따라 달라질 수 있으므로 특정 출력 순서나 해시값 자체를 학습 목표로 삼지 않는 것이 좋다.

### 직접 작성할 Markdown 셀 구조

```markdown
#### 개별 관측 레코드의 유효성 검사

##### 1. 중첩 반복문
- while의 반복 단위:
- for의 반복 단위:
- row의 자료형 및 참조 방식:

##### 2. Timestamp
- Parsing의 의미:
- stamp와 when의 차이:
- Attribute와 Method의 차이:
- NaT란:

##### 3. 관측 데이터 검증
- 관측소 번호 검사:
- 조회 기간 검사:
- 정시 여부 검사:
- Short-circuit Evaluation:

##### 4. 중복 검증
- 복합 식별 키:
- Hashable이란:
- set과 list의 차이:
- seen을 while 외부에 선언하는 이유:

##### 5. 직접 발견한 개선 사항
- 기존 코드:
- 개선하고자 하는 이유:
- 직접 수정한 코드:
```

---

## 11. 다음 학습 시작 위치

이번 학습은 다음 코드까지 진행하였다.

```python
seen.add(key)
```

다음 학습의 시작 위치는 다음과 같다.

```python
if path is not None and not cached:
    atomic_write(path, raw)

all_rows.extend(rows)
```

다음 단계에서는 검증을 완료한 원본 데이터를 저장하는 조건, 원자적 파일 쓰기, `list.extend()`와 `list.append()`의 차이 및 전체 레코드 누적 과정을 학습할 수 있다.

이번 학습의 핵심은 **원본 관측값을 변경하지 않으면서 비교용 객체를 생성하고, 각 레코드의 식별 및 유효성을 검증한 다음에만 원본 저장과 데이터 누적 단계로 진행한다는 것**이다.

### 참고 문서

- [Pandas — Time series / date functionality](https://pandas.pydata.org/docs/user_guide/timeseries)
- [Pandas — Timestamp](https://pandas.pydata.org/docs/reference/api/pandas.Timestamp.html)
- [Pandas — isna](https://pandas.pydata.org/docs/reference/api/pandas.isna.html)
- [Python — Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python — Expressions](https://docs.python.org/3/reference/expressions.html)

---

보관 메모: 채팅의 설명 본문, 코드, 표, 예제 및 학습 체크리스트를 축약하지 않고 보관하였다. 채팅 전용 도식 및 인터랙티브 시뮬레이터는 Mermaid, 텍스트 도식, 정적 상태표로 변환하였다. 예제의 출력은 예상 결과이며 실제 API 호출, Notebook 실행 또는 예제 코드 실행 검증을 수행하지 않았다. 기존 Notebook과 템플릿을 수정하지 않고 신규 문서만 추가한다. 요청한 GPT 커밋 접두사는 [GPT-docs]로 적용한다.
