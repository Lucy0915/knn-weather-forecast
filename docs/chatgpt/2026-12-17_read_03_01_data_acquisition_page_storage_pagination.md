# KNN Weather Forecast — READ 03

## 0. 레포지토리 및 최신 커밋 확인

| 항목 | 확인 결과 |
|---|---|
| Repository | Lucy0915/knn-weather-forecast |
| Branch | `main` |
| 학습 기준 커밋 | [0505abc](https://github.com/Lucy0915/knn-weather-forecast/commit/0505abc0395ad99b2c77843f763200c6633dc0bb) |
| 커밋 일시 | 2026-12-17 12:55:42 KST |
| 커밋 메시지 | `[read] 01_data_acquisition.ipynb 4블럭 일부 읽기` |
| GitHub 연동 | 정상 |

### 0.1. 이전 학습 이후 변경 사항

이전 READ 02 학습 기록 저장 커밋인 `5efc5bf`와 현재 커밋을 비교하였다.

| 변경 파일 | 추가 | 삭제 |
|---|---:|---:|
| `notebooks/01_data_acquisition.ipynb` | 48줄 | 84줄 |

이전 학습에서 제안했던 개별 관측 데이터의 검증 조건이 각각 독립적인 `if`문으로 분리되어 있다.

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

기존 검증 순서를 유지하면서 오류의 발생 원인을 구체적으로 구분할 수 있도록 개선하였다.

또한 복합 식별 키에 자료형 힌트(Type Hint)가 추가되어 있다.

```python
key: tuple = (station, when)
```

이전 구현과 비교하여 실행 로직은 동일하며, 변수의 의도된 자료형을 명시한다. Python의 자료형 힌트 자체가 실행 중 자료형을 강제하는 것은 아니다.

### 0.2. 참조 파일

| 파일 | 참조 목적 |
|---|---|
| [AGENTS.md](https://github.com/Lucy0915/knn-weather-forecast/blob/0505abc0395ad99b2c77843f763200c6633dc0bb/AGENTS.md) | 개발 및 학습 지침 |
| [notebooks/01_data_acquisition.ipynb](https://github.com/Lucy0915/knn-weather-forecast/blob/0505abc0395ad99b2c77843f763200c6633dc0bb/notebooks/01_data_acquisition.ipynb) | 실제 구현 코드 |
| `docs/posts/01_data_acquisition.md` | 데이터 수집 설계 근거 |
| `docs/templates/GPT_READ_TEMPLATE.md` | READ 모드 운영 지침 |
| `docs/templates/GPT_READ_NOTE_TEMPLATE.md` | 학습 기록 보관 양식 |
| `requirements.lock.txt` | 라이브러리 버전 확인 |

현재 커밋에서는 5번 섹션의 시간자료 시험 호출 셀이 실행 번호와 출력이 없는 상태이다. 이전에 기록되어 있던 인증키 관련 오류 출력은 남아 있지 않지만, 이것만으로 실제 API 호출에 성공했다고 판단할 수는 없다.

---

## 1. 이번 학습 범위

- **작업 모드:** `read`
- **대상 함수:** `collect_period()`
- **위치:** 4. 페이지네이션 및 원본 보존
- **Start Point:** `if path is not None and not cached:`
- **End Point:** `raise APIError("페이지 수와 수집 건수 불일치")`
- **학습 주제:** 검증된 원본 데이터 저장, 레코드 누적 및 페이지네이션 종료 제어

최신 커밋에 존재하는 원본 코드는 다음과 같다.

```python
if path is not None and not cached:
    atomic_write(path, raw)

all_rows.extend(rows)

if len(all_rows) == total_expected:
    break

page += 1

if page > math.ceil(total_expected / actual_size):
    raise APIError("페이지 수와 수집 건수 불일치")
```

이 코드 블록은 `while True:` 내부의 마지막 부분에 해당한다.

이후 등장하는 `pd.DataFrame()`부터는 반복문이 종료된 이후 수집 결과를 가공하고 반환하는 과정이므로 다음 학습 범위로 분리한다.

## 2. 전체 함수에서 담당하는 역할

지금까지의 학습에서는 데이터를 요청하고, 페이지 및 개별 관측 레코드가 유효한지 검증하였다.

이번 코드에서는 **검증이 완료된 데이터를 실제로 저장하고 누적하며, 추가 페이지를 요청할 필요가 있는지 판단한다.**

```mermaid
flowchart TD
    A["API 요청 또는 기존 캐시 읽기"] --> B["페이지 단위 정합성 검증"]
    B --> C["개별 레코드 및 중복 검증"]
    C --> D{"저장 경로가 있고 신규 응답인가?"}
    D -->|Yes| E["atomic_write(): 원본 저장"]
    D -->|No| F["all_rows.extend(rows)"]
    E --> F
    F --> G{"전체 레코드 수에 도달했는가?"}
    G -->|Yes| H["break: while 반복문 종료"]
    G -->|No| I["page += 1"]
    I --> J{"최대 페이지 수를 초과했는가?"}
    J -->|Yes| K["APIError 발생"]
    J -->|No| A
    H --> L["DataFrame 및 수집 결과 생성"]
    classDef current fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    class D,E,F,G,H,I,J,K current
```

이번 학습 범위는 위 흐름에서 원본 저장 여부를 판단하는 부분부터 반복문을 종료하거나 다음 페이지로 진행하는 부분까지이다.

중요한 설계 원칙은 **검증 → 저장 → 누적 → 종료 판단**이라는 실행 순서이다.

---

## 3. 검증된 원본 데이터 저장

### 3.1. 저장 조건 분석

```python
if path is not None and not cached:
    atomic_write(path, raw)
```

현재 코드에서는 두 가지 조건을 모두 충족해야 원본 JSON 파일을 저장한다.

| 조건 | 의미 |
|---|---|
| `path is not None` | 원본 데이터를 파일로 저장하도록 설정되어 있음 |
| `not cached` | 기존에 저장된 캐시 파일을 읽은 것이 아님 |
| `and` | 두 조건이 모두 참이어야 함 |

앞서 학습한 코드에서 `path`와 `cached`는 다음과 같이 결정되었다.

```python
if folder is None:
    path = None
else:
    path = folder / f"page_{page:04d}{suffix}.json"

cached: bool = True if (path is not None) and (path.is_file()) else False
```

따라서 가능한 정상적인 변수 상태는 다음 세 가지이다.

| 실행 상황 | `path` | `cached` | 파일 저장 |
|---|---|---|---|
| 메모리에서만 수집 | `None` | `False` | 안 함 |
| 기존 캐시 재사용 | `Path` 객체 | `True` | 안 함 |
| 신규 API 응답 수집 및 파일 저장 | `Path` 객체 | `False` | 수행 |

현재 구현에서는 `path`가 `None`인데 `cached`가 `True`인 상태는 발생하지 않는다.

### 3.2. `not cached`의 의미

`not`은 객체의 참·거짓 상태를 반전하는 논리 연산자이다.

```python
cached = True
not cached       # False

cached = False
not cached       # True
```

현재 `cached`는 `bool` 자료형이므로 다음 두 표현은 동일한 결과를 가진다.

```python
not cached

cached == False
```

다만 일반적인 Python 코드에서는 Boolean 변수의 거짓 여부를 검사할 때 `not cached`라는 표현을 사용하는 것이 관례적이다.

### 3.3. `raw`와 `rows`를 구분해야 하는 이유

이 시점에는 서로 다른 형태의 기상 데이터가 존재한다.

| 변수 | 자료형 | 내용 |
|---|---|---|
| `raw` | `bytes` | API 응답 본문 전체 또는 캐시 파일의 원본 바이트 |
| `rows` | `list[dict]` | 현재 페이지에서 추출한 관측 레코드 |
| `all_rows` | `list[dict]` | 이전 페이지들에서 누적한 관측 레코드 |
| `seen` | `set` | 유효성 검사를 통과한 관측 식별 키 |

원본 저장에는 `rows`가 아닌 `raw`를 사용한다.

```python
atomic_write(path, raw)
```

그 이유는 원본 API 응답에 실제 관측 레코드 외에도 응답 코드, 페이지 번호, 전체 건수 등의 메타데이터가 포함되어 있기 때문이다.

```text
raw (bytes)
│
├── response
│   ├── header
│   │   ├── resultCode
│   │   └── resultMsg
│   │
│   └── body
│       ├── pageNo
│       ├── numOfRows
│       ├── totalCount
│       └── items
│           └── item ────────→ rows (list[dict])
│
└── 전체 응답 바이트 ────────→ page_0001.json
```

`rows`만 저장하면 데이터 추출에는 문제가 없더라도 원본 응답의 구조와 메타데이터를 잃게 된다.

현재 설계에서는 원본 JSON을 보존하여 이후 데이터에 문제가 발견되었을 때 API를 다시 호출하지 않고도 당시의 응답을 검토할 수 있도록 한다.

---

## 4. 원자적 파일 쓰기 — `atomic_write()`

### 4.1. 사용자 정의 함수의 재확인

`atomic_write()`는 Python 내장 함수가 아니라 앞선 Notebook 셀에서 정의한 사용자 정의 함수이다.

```python
def atomic_write(path, raw):
    """
    원자적 쓰기(Atomic Write) : 파일을 직접 저장하지 않고 임시 파일에 먼저 저장한 후, 최종 파일로 교체
    """
    temp = path.with_name(path.name + ".tmp")
    temp.write_bytes(raw)
    temp.replace(path)
```

함수의 매개변수는 다음과 같다.

| 매개변수 | 자료형 | 역할 |
|---|---|---|
| `path` | `pathlib.Path` | 최종적으로 저장할 파일 경로 |
| `raw` | `bytes` | 파일에 기록할 원본 데이터 |

명시적인 `return`문이 없으므로 함수가 정상적으로 실행되면 암묵적으로 `None`을 반환한다.

이 함수의 목적은 값을 반환하는 것이 아니라 파일시스템에 데이터를 기록하는 것이다.

### 4.2. 원자성(Atomicity)

**일반적인 정의**

원자성이란 특정 작업이 외부에서 관찰할 때 중간 상태 없이 하나의 단위로 수행되는 성질을 의미한다.

**현재 프로젝트의 용도**

원본 JSON 파일에 직접 데이터를 쓰는 대신 임시 파일에 모든 데이터를 기록한 후, 성공적으로 작성된 파일을 최종 파일명으로 교체한다.

```text
직접 쓰기

page_0001.json
    └─ 데이터 기록 중 프로그램 중단
       └─ 불완전한 JSON 파일이 최종 경로에 남을 수 있음


원자적 교체를 이용한 쓰기

page_0001.json.tmp
    └─ 임시 파일에 전체 데이터 기록
       └─ 성공한 경우 최종 파일로 교체
          └─ page_0001.json
```

정상적인 동일 파일시스템의 원자적 이름 변경을 전제로 하면, 최종 경로에서 쓰기 도중의 불완전한 파일이 노출되는 것을 방지할 수 있다.

다만 이것이 전원 장애까지 포함한 영구 저장의 완전한 보장을 의미하지는 않는다.

### 4.3. `path.with_name()`

```python
temp = path.with_name(path.name + ".tmp")
```

예를 들어 다음 경로가 전달되었다고 가정한다.

```python
path = Path("/project/data/raw/page_0001.json")
```

변수의 변화는 다음과 같다.

| 표현 | 결과 |
|---|---|
| `path.name` | `"page_0001.json"` |
| `path.name + ".tmp"` | `"page_0001.json.tmp"` |
| `path.with_name(...)` | `Path("/project/data/raw/page_0001.json.tmp")` |

`with_name()`은 상위 디렉터리를 유지하고 마지막 경로 구성 요소를 변경한 새로운 경로 객체를 반환한다.

이 시점에서는 실제 파일을 생성하지 않는다.

### 4.4. `write_bytes()`

```python
temp.write_bytes(raw)
```

`Path.write_bytes()`는 지정한 경로의 파일을 바이너리 쓰기 모드로 열고 데이터를 기록한 뒤 닫는다. 기록된 바이트 수를 정수형으로 반환한다.

현재 함수에서는 반환값을 별도로 사용하지 않는다.

다음 코드와 유사한 작업을 수행한다.

```python
with open(temp, "wb") as file:
    file.write(raw)
```

| 문법 | 의미 |
|---|---|
| `"w"` | 파일 쓰기 모드 |
| `"b"` | 바이너리 모드 |
| `"wb"` | 바이트 데이터를 기록하는 쓰기 모드 |
| `with` | 컨텍스트 관리자를 이용하여 파일을 자동으로 닫는 구조 |

`raw`는 이미 바이트 자료형이므로 별도의 JSON 재직렬화 또는 문자열 인코딩 과정 없이 그대로 저장할 수 있다.

### 4.5. `replace()`

```python
temp.replace(path)
```

임시 파일을 최종 경로로 이동하며, 교체 가능한 기존 대상 파일이 있다면 덮어쓴다.

| 실행 단계 | `.tmp` 파일 | 최종 JSON 파일 |
|---|---|---|
| 경로 생성 직후 | 없음 | 없거나 기존 파일 |
| `write_bytes()` 성공 | 존재 | 없거나 기존 파일 |
| `replace()` 성공 | 없음 | 신규 데이터가 기록된 파일 |

이는 복사 후 삭제하는 방식이 아니라 파일시스템의 이름 변경 및 교체 기능을 사용하는 방식이다. 관련 메서드의 동작은 Python 공식 [pathlib](https://docs.python.org/3/library/pathlib.html) 및 [os.replace()](https://docs.python.org/3/library/os.html#os.replace) 문서에서 확인할 수 있다.

### 4.6. 검증을 완료한 후 저장하는 이유

현재 `atomic_write(path, raw)`의 위치는 개별 레코드 검증 반복문인 `for row in rows:`가 정상적으로 종료된 이후이다.

따라서 신규 API 응답에 잘못된 관측소 번호, 관측 시각 또는 중복 레코드가 포함되어 있다면 예외가 먼저 발생하고 해당 페이지의 신규 원본 저장은 실행되지 않는다.

이 구조는 정상적으로 검증된 페이지를 재사용 가능한 캐시로 관리하려는 설계이다.

이미 앞선 페이지들이 정상적으로 저장되어 있다면, 이후 페이지의 수집에 실패하더라도 앞선 페이지의 캐시는 유지된다. 재실행 시 첫 페이지부터 순회하면서 기존 캐시를 읽고 다시 검증한 뒤 필요한 페이지에서 API 요청을 수행한다.

즉, **API 재호출은 줄이지만 기존 캐시에 대한 검증을 생략하지는 않는다.**

---

## 5. 관측 레코드 누적 — `all_rows.extend(rows)`

### 5.1. 코드 분석

```python
all_rows.extend(rows)
```

`all_rows`는 함수 초기 단계에서 빈 리스트로 생성하였다.

```python
all_rows = []
```

이 리스트에는 현재 함수 호출에서 정상적으로 검증되고 누적된 전체 관측 레코드를 저장한다.

반면 `rows`에는 현재 페이지의 관측 레코드만 존재한다.

### 5.2. `list.extend()`와 `list.append()`의 차이

Python 공식 문서에서 `extend()`는 반복 가능한 객체의 요소들을 기존 리스트 끝에 추가하는 메서드로 정의된다. 반면 `append()`는 전달받은 객체 하나를 추가한다. ([Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html))

다음 예시를 비교하면 차이가 명확하다.

| append() | extend() |
|---|---|
| 리스트 자체를 하나의 요소로 추가 | 리스트의 내부 요소를 개별적으로 추가 |
| `a = [1, 2]` | `a = [1, 2]` |
| `a.append([3, 4])` | `a.extend([3, 4])` |
| **`[1, 2, [3, 4]]`** | **`[1, 2, 3, 4]`** |
| len = 3 | len = 4 |

현재 프로젝트에서 `append(rows)`를 사용하면 페이지별 리스트 자체가 하나의 요소로 추가된다.

```python
all_rows = []

rows = [{"tm": "00:00"}, {"tm": "01:00"}]

all_rows.append(rows)
```

결과:

```python
[
    [
        {"tm": "00:00"},
        {"tm": "01:00"}
    ]
]
```

자료형 구조는 `list[list[dict]]`가 되며, `len(all_rows)`는 1이다.

반면 `extend(rows)`를 사용하면 다음과 같다.

```python
all_rows = []

rows = [{"tm": "00:00"}, {"tm": "01:00"}]

all_rows.extend(rows)
```

결과:

```python
[
    {"tm": "00:00"},
    {"tm": "01:00"}
]
```

자료형 구조가 `list[dict]`로 유지되며, `len(all_rows)`는 2이다.

### 5.3. 현재 구현에서 `extend()`가 필요한 이유

이후 코드에서는 다음 두 작업을 수행한다.

```python
len(all_rows)
```

```python
pd.DataFrame(all_rows, dtype=object)
```

따라서 `all_rows`는 페이지의 개수가 아닌 관측 레코드의 개수를 기준으로 관리되어야 한다.

각 딕셔너리가 하나의 행을 나타내는 평탄한 리스트 구조를 유지하기 위해 `extend()`를 사용한다.

### 5.4. In-place 연산

**일반적인 정의**

In-place 연산은 새로운 결과 객체를 만들어 반환하는 대신 기존 객체의 내부 상태를 변경하는 연산이다.

**현재 프로젝트의 용도**

`list.extend()`는 기존 `all_rows` 리스트 객체 자체를 수정한다.

```python
a = [1, 2]

result = a.extend([3, 4])

print(a)       # [1, 2, 3, 4]
print(result)  # None
```

따라서 다음처럼 작성하면 안 된다.

```python
all_rows = all_rows.extend(rows)
```

`extend()`가 반환하는 `None`이 `all_rows`에 할당되기 때문이다.

### 5.5. 객체의 참조와 복사

`extend()`는 추가되는 딕셔너리의 깊은 복사본(Deep Copy)을 생성하지 않는다.

```python
rows = [{"ta": "2.1"}]
all_rows = []

all_rows.extend(rows)

print(all_rows[0] is rows[0])
# True
```

두 리스트의 요소가 동일한 딕셔너리 객체를 참조한다는 의미이다.

현재 구현에서는 관측 레코드를 직접 수정하지 않으므로 문제가 되지 않는다. 이후 원본 레코드에 전처리를 직접 적용하려는 경우에는 이러한 참조 관계를 고려해야 한다.

---

## 6. 전체 레코드 수 검증 및 반복문 종료

### 6.1. 코드 분석

```python
if len(all_rows) == total_expected:
    break
```

각 변수의 의미는 다음과 같다.

| 변수 및 함수 | 의미 |
|---|---|
| `len(all_rows)` | 현재 페이지까지 누적한 실제 관측 레코드 수 |
| `total_expected` | 최초 API 응답의 `totalCount` |
| `==` | 두 값의 동등성 비교 |
| `break` | 가장 가까운 반복문을 즉시 종료 |

이 조건문의 목적은 API가 제공하기로 한 전체 레코드를 정상적으로 수집했는지 판단하는 것이다.

### 6.2. `break`의 실행 범위

현재 함수의 구조를 간략하게 표현하면 다음과 같다.

```python
def collect_period(...):

    while True:

        # 페이지 단위 검증

        for row in rows:
            # 개별 레코드 검증

        # 저장 및 누적
        all_rows.extend(rows)

        if len(all_rows) == total_expected:
            break

    # while 반복문 밖
    df = pd.DataFrame(all_rows, dtype=object)

    return df, summary
```

`break`는 이미 종료된 내부 `for`문이 아니라 자신을 포함하고 있는 외부 `while`문을 종료한다.

함수 자체를 종료하는 것은 아니다.

| 키워드 | 실행 결과 |
|---|---|
| `break` | 현재 반복문 종료 |
| `continue` | 현재 반복문의 다음 반복으로 이동 |
| `return` | 함수 실행 종료 및 결과 반환 |

현재 코드에서 `break`가 실행되면 이후의 `page += 1`과 최대 페이지 수 검증을 건너뛰고 `while` 외부의 DataFrame 생성 단계로 이동한다.

### 6.3. `==`를 사용하고 `>=`를 사용하지 않은 이유

현재 설계는 요청한 레코드 수 이상을 확보하는 것이 아니라 API가 알려준 레코드 수와 정확히 일치하는 것을 요구한다.

앞서 다음 검증을 이미 수행하였다.

```python
remaining = total_expected - len(all_rows)

if len(rows) != min(actual_size, remaining):
    raise APIError(...)
```

이 검증에 의해 현재 페이지의 레코드 수는 남아 있는 수집 대상 레코드 수를 초과할 수 없다.

따라서 정상적인 실행 흐름에서는 `len(all_rows)`가 `total_expected`를 초과하지 않는다.

`==`는 정확한 수집 완료 조건을 코드로 표현한 것이다.

단, 여기서 비교하는 대상은 API의 전체 건수이지, 요청 기간에 이론적으로 존재해야 하는 모든 관측 레코드 수는 아니다. 이론상 기대 건수와의 차이는 이후 수집 요약 단계에서 확인한다.

---

## 7. 다음 페이지로 이동

### 7.1. 증강 할당(Augmented Assignment)

```python
page += 1
```

이는 증강 할당 또는 복합 할당 문법으로, 현재 정수형 `page` 변수에 대해서 다음과 동일한 결과를 만든다.

```python
page = page + 1
```

Python의 정수형 객체는 변경 불가능(Immutable)하므로 기존 정수 객체 자체의 값을 수정하는 것이 아니라 계산된 정수 값을 다시 `page`에 할당한다.

예를 들어 다음과 같이 변화한다.

```python
page = 1
page += 1  # 2
page += 1  # 3
```

### 7.2. 실제 API 요청과의 관계

`page += 1` 자체가 API를 호출하는 것은 아니다.

다음 `while` 반복이 시작되면 다음 코드가 실행된다.

```python
params = build_params(
    kind,
    start,
    end,
    page,
    page_size
)
```

이때 증가한 `page` 값이 요청 파라미터인 `pageNo`에 반영된다.

```text
page = 1
    ↓
1페이지 요청·검증·저장·누적
    ↓
수집 미완료
    ↓
page += 1
    ↓
page = 2
    ↓
다음 반복에서 2페이지 요청 조건 생성
```

페이지 증가 코드를 `break` 검사 이후에 작성한 이유도 중요하다.

마지막 페이지에서 수집이 완료되었다면 페이지 번호를 증가시킬 필요가 없으며, 최종적으로 `page`에는 실제 처리한 마지막 페이지 번호가 유지된다.

이 값은 이후 `summary["pages"]`를 작성하는 데 사용된다.

---

## 8. 최대 페이지 수 검증

```python
if page > math.ceil(total_expected / actual_size):
    raise APIError("페이지 수와 수집 건수 불일치")
```

이 코드에서는 전체 레코드 수와 서버가 응답한 페이지 크기를 이용해 이론적으로 필요한 최대 페이지 수를 계산한다.

### 8.1. `/` 연산자

Python에서 `/`는 일반적인 나눗셈 연산자이다.

```python
48 / 10    # 4.8
20 / 10    # 2.0
```

두 값이 정수형이더라도 결과는 `float` 자료형이다.

그러나 페이지 개수에는 소수점이 존재할 수 없으므로 계산 결과를 정수로 변환해야 한다.

### 8.2. `math.ceil()` — 올림

`math`는 Python 표준 라이브러리의 수학 관련 모듈이다.

```python
import math
```

`math.ceil()`은 전달된 값보다 크거나 같은 정수 중 가장 작은 정수를 반환한다. ([Python math.ceil()](https://docs.python.org/3/library/math.html#math.ceil))

```python
math.ceil(4.8)   # 5
math.ceil(4.0)   # 4
math.ceil(4.1)   # 5
```

다른 정수 변환 방식과 비교하면 다음과 같다.

| 표현 | 4.8 입력 | 4.1 입력 |
|---|---:|---:|
| `int()` | 4 | 4 |
| `round()` | 5 | 4 |
| `math.floor()` | 4 | 4 |
| `math.ceil()` | 5 | 5 |

전체 레코드 수를 페이지 크기로 나누었을 때 나머지가 존재한다면 추가 페이지가 필요하므로 올림 연산이 적절하다.

### 8.3. 페이지 수 계산의 수학적 표현

$$
P_{\max}=\left\lceil\frac{T}{S}\right\rceil
$$

- $P_{\max}$: 계산된 최대 페이지 수
- $T$: API가 알려준 전체 레코드 수
- $S$: 서버 응답에 명시된 페이지 크기

예를 들어 전체 레코드가 48개이고 페이지 크기가 10개라면,

$$
P_{\max}=\left\lceil\frac{48}{10}\right\rceil=5
$$

**48개 레코드의 페이지 분할**

```text
Page 1  ■■■■■■■■■■  10개
Page 2  ■■■■■■■■■■  10개
Page 3  ■■■■■■■■■■  10개
Page 4  ■■■■■■■■■■  10개
Page 5  ■■■■■■■■□□   8개

Page 6  허용된 페이지 범위 초과
```

### 8.4. 요청한 `page_size` 대신 `actual_size`를 사용하는 이유

두 변수는 동일한 의미가 아니다.

| 변수 | 의미 |
|---|---|
| `page_size` | 클라이언트가 요청한 페이지 크기 |
| `actual_size` | 최초 서버 응답에 명시된 페이지 크기 |

예를 들어 클라이언트가 페이지당 100개를 요청했으나 서버가 페이지 크기를 30개로 제한했다고 가정한다.

전체 레코드가 250개라면 다음과 같다.

```python
math.ceil(250 / 100)  # 3
math.ceil(250 / 30)   # 9
```

요청값만을 기준으로 페이지 수를 계산하면 실제 필요한 페이지를 모두 수집하기 전에 오류로 판단할 수 있다.

현재 구현은 서버가 응답한 페이지 크기를 기준으로 계산하므로 이러한 차이를 반영할 수 있다.

### 8.5. 방어적 프로그래밍(Defensive Programming)

**일반적인 정의**

방어적 프로그래밍은 비정상적인 입력이나 예상하지 못한 실행 상태에 대비하여 안전장치를 마련하는 개발 방식이다.

**현재 프로젝트의 용도**

`while True:`는 명시적인 종료 조건이 없다면 계속 반복되는 구조이다.

현재 구현은 전체 레코드 수가 정확하게 일치하면 `break`를 수행하고, 그 외에 계산된 최대 페이지 수를 초과하려는 경우에는 예외를 발생시킨다.

다만 현재의 앞선 페이지 크기 검증이 정상적으로 유지된다면 양의 전체 건수에 대해서는 마지막 페이지에서 반드시 수집 완료 조건에 도달한다.

따라서 최대 페이지 수 검증은 정상적인 로직에서 자주 실행될 오류 처리라기보다, 불변 조건이 예상치 못하게 깨지는 상황에 대비한 추가적인 안전장치로 이해하는 것이 적절하다.

---

## 9. 페이지 수집 과정 시뮬레이션

전체 48개 레코드를 페이지당 10개씩 정상적으로 수집한다고 가정한다.

**페이지네이션 실행 시뮬레이터**

채팅 전용 인터랙티브 시뮬레이터는 아래 상태표로 변환하여 보존한다.

| 처리 완료 페이지 | page | len(all_rows) | total_expected | 조건 결과 | 진행 |
|---:|---:|---:|---:|---|---|
| 0/5 | 1 | 0 | 48 | 0 == 48 → False | 첫 페이지의 레코드를 수집할 차례이다. |
| 1/5 | 2 | 10 | 48 | 10 == 48 → False | 다음 요청 페이지는 2이다. |
| 2/5 | 3 | 20 | 48 | 20 == 48 → False | 다음 요청 페이지는 3이다. |
| 3/5 | 4 | 30 | 48 | 30 == 48 → False | 다음 요청 페이지는 4이다. |
| 4/5 | 5 | 40 | 48 | 40 == 48 → False | 다음 요청 페이지는 5이다. |
| 5/5 | 5 | 48 | 48 | 48 == 48 → True | break 실행. DataFrame 생성 단계로 이동한다. |

모든 페이지가 앞선 유효성 검사를 통과했다고 가정한 시뮬레이션이다.

### 9.1. 변수의 변화

| 처리 페이지 | `len(rows)` | 누적 전 | 누적 후 | 완료 여부 | 다음 page |
|---:|---:|---:|---:|---|---:|
| 1 | 10 | 0 | 10 | False | 2 |
| 2 | 10 | 10 | 20 | False | 3 |
| 3 | 10 | 20 | 30 | False | 4 |
| 4 | 10 | 30 | 40 | False | 5 |
| 5 | 8 | 40 | 48 | True | 증가하지 않음 |

정상적으로 수집을 완료하면 최종 변수 상태는 다음과 같다.

```python
page = 5
total_expected = 48
actual_size = 10

len(all_rows)  # 48
len(rows)      # 8
len(seen)      # 48
```

마지막 페이지의 `rows`에는 8개의 레코드가 남아 있지만, `all_rows`에는 전체 48개의 레코드가 누적되어 있다.

### 9.2. 전체 건수가 0인 경우

API가 정상 성공 코드와 함께 실제 전체 건수를 0으로 반환하고, 응답 구조 검증을 통과했다고 가정한다.

```python
total_expected = 0
rows = []

all_rows.extend(rows)

if len(all_rows) == total_expected:
    break
```

`0 == 0`이므로 첫 페이지 처리 직후 반복문을 종료한다.

이때 `math.ceil(0 / actual_size)`에 대한 페이지 수 검증까지 도달하지 않는다.

현재 코드에서는 이러한 경우 최종 `page` 값이 1로 유지된다. 조회를 위해 첫 페이지를 처리했기 때문이다.

다만 API 자체가 데이터 없음에 해당하는 오류 코드를 반환한다면 앞선 `decode_page()`에서 예외가 발생하므로 이 경우와 구분해야 한다.

---

## 10. 주요 프로그래밍 개념 정리

| 개념 | 일반적인 정의 | 현재 프로젝트에서의 용도 |
|---|---|---|
| Atomic Write | 중간 쓰기 상태의 노출을 방지하는 저장 방식 | 정상 JSON 캐시 보존 |
| Binary I/O | 바이트 단위의 파일 입출력 | API 응답 본문 그대로 저장 |
| Side Effect | 반환값 이외에 외부 상태를 변경하는 작업 | 파일 생성 및 교체 |
| In-place Operation | 기존 객체를 직접 변경하는 연산 | `all_rows.extend()` |
| Mutable | 내부 상태를 변경할 수 있는 객체의 성질 | 리스트와 딕셔너리 |
| Immutable | 생성 후 값을 변경할 수 없는 객체의 성질 | 정수와 바이트 |
| Augmented Assignment | 연산과 할당을 결합한 문법 | `page += 1` |
| Loop Termination | 반복문의 종료 조건 및 제어 | 전체 데이터 수집 완료 판단 |
| Ceiling Function | 입력값 이상인 최소 정수를 반환 | 필요한 최대 페이지 수 계산 |
| Defensive Programming | 예상하지 못한 상태에 대비하는 개발 방식 | 최대 페이지 수 초과 방지 |

---

## 11. 발견된 개선 사항 및 검토 대상

아래 내용은 현재 구현의 동작 설명과 구분한 코드 리뷰 결과이다. 기존 코드에는 직접 반영하지 않는다.

### 11.1. 원자적 저장과 영속성의 차이

현재 `atomic_write()`는 임시 파일 작성 후 이름을 교체한다.

이는 프로그램 중단으로 인해 불완전한 최종 JSON 파일이 남는 문제를 완화하지만, 전원 장애 이후에도 데이터가 물리적 저장장치에 반드시 기록되어 있음을 보장하지는 않는다.

원자성(Atomicity)과 영속성(Durability)은 서로 다른 개념이다.

영속성을 강화하려면 파일의 `flush()`, `os.fsync()` 및 운영체제에 따른 디렉터리 동기화 등을 별도로 검토해야 한다.

현재의 학습용 데이터 수집 프로젝트에서는 즉시 도입해야 할 필수 사항으로 판단하지 않는다.

### 11.2. 동시 실행 및 임시 파일 충돌

현재 임시 파일의 이름은 항상 다음과 같이 결정된다.

```python
temp = path.with_name(path.name + ".tmp")
```

동일한 파일을 대상으로 두 개의 프로그램이 동시에 저장을 시도하면 동일한 임시 파일을 공유할 가능성이 있다.

이를 방지하려면 고유한 임시 파일명 생성 및 필요한 경우 파일 잠금(File Locking)을 검토할 수 있다.

현재 Notebook은 동일한 수집 폴더에서 여러 실행을 동시에 수행하지 않는다는 운영 전제를 가지고 있으므로 우선 해당 전제를 유지하는 것이 합리적이다.

### 11.3. 최대 페이지 수 계산의 명시성

현재 구현은 다음과 같다.

```python
if page > math.ceil(total_expected / actual_size):
    raise APIError("페이지 수와 수집 건수 불일치")
```

다음과 같이 계산 결과에 별도의 변수명을 부여하면 비교 대상이 더 명확해진다.

```python
max_pages = math.ceil(total_expected / actual_size)

if page > max_pages:
    raise APIError("페이지 수와 수집 건수 불일치")
```

이는 현재 로직을 유지하면서 가독성을 높이는 방법이다.

참고로 전체 건수와 페이지 크기가 양의 정수일 때에는 다음과 같은 정수 연산으로도 올림 나눗셈을 계산할 수 있다.

```python
max_pages = (total_expected + actual_size - 1) // actual_size
```

일반 나눗셈에서 발생할 수 있는 부동소수점 정밀도 문제를 피할 수 있으나, 현재 프로젝트의 데이터 규모에서는 `math.ceil()`이 이해하기 쉬운 구현이다.

### 11.4. 전체 기간에 대한 트랜잭션 보장은 아님

페이지별 파일 저장이 정상적으로 이루어졌더라도 해당 기간의 전체 수집이 반드시 성공한 것은 아니다.

예를 들어 1~3페이지를 저장한 후 4페이지에서 오류가 발생하면 앞선 3개 페이지의 캐시는 유지된다.

이것은 오류가 아니라 중간 수집 결과를 보존하고 재실행 시 활용하기 위한 의도된 설계이다.

다만 저장된 JSON 파일이 존재한다는 사실만으로 해당 월의 전체 데이터 수집이 완료되었다고 판단해서는 안 된다.

---

## 12. 직접 실행해 볼 학습 예제

### 12.1. 원자적 파일 저장 실습

실제 기상 API 및 프로젝트 데이터 폴더를 사용하지 않고 임시 디렉터리에서 실행할 수 있다.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

def atomic_write(path, raw):

    temp = path.with_name(path.name + ".tmp")

    temp.write_bytes(raw)

    print("임시 파일 존재:", temp.is_file())
    print("최종 파일 존재:", path.is_file())

    temp.replace(path)

    print("교체 후 임시 파일:", temp.is_file())
    print("교체 후 최종 파일:", path.is_file())


with TemporaryDirectory() as directory:

    path = Path(directory) / "page_0001.json"

    raw = b'{"temperature": 12.5}'

    atomic_write(path, raw)

    print("원본과 저장 데이터 일치:", path.read_bytes() == raw)
```

예상 출력:

```text
임시 파일 존재: True
최종 파일 존재: False
교체 후 임시 파일: False
교체 후 최종 파일: True
원본과 저장 데이터 일치: True
```

`TemporaryDirectory()`는 학습용 임시 디렉터리를 생성하며, `with` 블록 종료 시 이를 정리한다.

### 12.2. 페이지네이션 종료 실습

```python
import math

total_expected = 48
actual_size = 10

all_rows = []
page = 1

while True:

    remaining = total_expected - len(all_rows)

    # 현재 페이지에 해당하는 가상 레코드 생성
    rows = [
        {"id": len(all_rows) + i}
        for i in range(min(actual_size, remaining))
    ]

    all_rows.extend(rows)

    print(
        "page:", page,
        "rows:", len(rows),
        "all_rows:", len(all_rows)
    )

    if len(all_rows) == total_expected:
        break

    page += 1

    if page > math.ceil(total_expected / actual_size):
        raise RuntimeError("페이지 수와 수집 건수 불일치")

print("수집 완료:", len(all_rows))
```

예상 출력:

```text
page: 1 rows: 10 all_rows: 10
page: 2 rows: 10 all_rows: 20
page: 3 rows: 10 all_rows: 30
page: 4 rows: 10 all_rows: 40
page: 5 rows: 8 all_rows: 48
수집 완료: 48
```

### 12.3. GPT의 독립 실행 검증 결과

별도의 Python 실행 환경에서 현재 구현의 핵심 로직을 분리하여 가상 데이터로 검증하였다.

| 검증 항목 | 결과 |
|---|---|
| 임시 파일을 통한 바이트 저장 및 교체 | 통과 |
| 저장된 원본 바이트의 일치 여부 | 통과 |
| `extend()` 이후 딕셔너리 참조의 동일성 | 통과 |
| 48개 / 페이지 크기 10 | 5페이지 정상 종료 |
| 20개 / 페이지 크기 10 | 2페이지 정상 종료 |
| 5개 / 페이지 크기 2 | 3페이지 정상 종료 |
| 0개 / 페이지 크기 10 | 첫 페이지 처리 후 정상 종료 |

이 검증은 프로젝트 코드 전체에 대한 통합 테스트가 아니다. 실제 API 호출 및 사용자의 Notebook 커널에서의 실행은 수행하지 않았다.

---

## 13. 직접 학습 내용을 정리하기 위한 연습

**학습 체크리스트**

- [ ] path와 cached가 결정하는 원본 저장 조건을 설명할 수 있다.
- [ ] raw와 rows를 별도로 관리하는 이유를 설명할 수 있다.
- [ ] atomic_write()의 세 단계와 원자성의 한계를 설명할 수 있다.
- [ ] write_bytes()와 replace()의 역할을 구분할 수 있다.
- [ ] append()와 extend()의 결과 자료구조 차이를 설명할 수 있다.
- [ ] extend()의 반환값이 None인 이유를 설명할 수 있다.
- [ ] break와 return의 실행 범위를 구분할 수 있다.
- [ ] page += 1과 실제 API 호출의 관계를 설명할 수 있다.
- [ ] 최대 페이지 수에 math.ceil()을 사용하는 이유를 설명할 수 있다.
- [ ] page_size가 아닌 actual_size를 사용하는 이유를 설명할 수 있다.

### 직접 작성할 Notebook Markdown 구조

```markdown
#### 검증된 원본 저장 및 데이터 누적

##### 1. 원본 저장 조건
- path의 의미:
- cached의 의미:
- raw와 rows의 차이:

##### 2. Atomic Write
- 원자성의 정의:
- 임시 파일을 사용하는 이유:
- with_name(), write_bytes(), replace():
- 현재 방식의 한계:

##### 3. 데이터 누적
- all_rows와 rows의 차이:
- append()와 extend():
- In-place 연산:
- 객체 참조 및 복사:

##### 4. 반복문 종료 및 페이지 증가
- break의 실행 범위:
- 전체 건수 검증:
- page += 1의 실행 위치:

##### 5. 최대 페이지 수 검증
- math.ceil()의 의미:
- 페이지 수 계산식:
- actual_size를 사용하는 이유:
- 방어적 프로그래밍:

##### 6. 직접 발견한 개선 사항
- 기존 코드:
- 개선 이유:
- 직접 작성한 코드:
```

---

## 14. 다음 학습 시작 위치

이번 학습으로 `collect_period()` 내부의 `while True:` 반복문에 대한 설명을 완료하였다.

다음 학습의 시작 위치는 다음과 같다.

```python
# CSV 추출용; 데이터 값/열 이름의 전처리를 하지 않는다.
df = pd.DataFrame(all_rows, dtype=object)

expected = ((end - start).days + 1) * (24 if kind == "hourly" else 1)
```

다음에는 Pandas DataFrame의 생성 원리, `dtype=object`, 날짜 차이 연산, 이론상 기대 레코드 수 계산 및 수집 요약 정보 생성에 대해 학습한다.

이번 학습의 핵심은 **정상적으로 검증된 원본 응답을 파일로 보존하고, 관측 레코드를 하나의 리스트에 누적하여 전체 수집 완료 여부와 페이지네이션의 종료 시점을 제어하는 것**이다.

### 참고 문서

- [Python — pathlib](https://docs.python.org/3/library/pathlib.html)
- [Python — os.replace()](https://docs.python.org/3/library/os.html#os.replace)
- [Python — Data Structures](https://docs.python.org/3/tutorial/datastructures.html)
- [Python — math.ceil()](https://docs.python.org/3/library/math.html#math.ceil)

---

보관 메모: 설명 본문, 코드, 표, 수식, 예제, 검토 사항 및 체크리스트를 축약하지 않고 보관하였다. 채팅 전용 비교 도식과 시뮬레이터는 정적 도식 및 상태표로 변환하였다. 실제 기상 API 호출 및 Notebook 전체 실행은 하지 않았으며 핵심 로직은 별도 Python 환경에서 가상 데이터로 확인하였다. 기존 파일은 수정하지 않고 신규 학습 기록만 추가한다. 요청에 따라 커밋 접두사는 [GPT-docs]로 지정한다.
