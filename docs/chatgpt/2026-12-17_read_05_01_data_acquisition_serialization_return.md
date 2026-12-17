# KNN Weather Forecast — READ 05

이번 학습에서는 `collect_period()`의 남은 부분을 모두 설명하여 함수 단위의 학습을 마무리한다. 또한 요청한 **READ 모드의 학습 범위 및 설명 밀도 조정**을 별도로 다루겠다.

## 0. 레포지토리 및 최신 커밋 확인

| 항목 | 확인 결과 |
|---|---|
| Repository | Lucy0915/knn-weather-forecast |
| Branch | `main` |
| 학습 기준 커밋 | [0bd4c89](https://github.com/Lucy0915/knn-weather-forecast/commit/0bd4c89a7a918c3d08d4f8cd30874ee260f73576) |
| 커밋 일시 | 2026-12-17 15:27:04 KST |
| 커밋 메시지 | `[read] 01_data_acquisition.ipynb 4블럭 일부 읽기` |
| GitHub 연동 | 정상 |

이전 학습 기록 커밋 `be176f5` 이후 Notebook에 67줄 추가, 6줄 삭제가 이루어졌다.

READ 04에서 제안했던 기대 레코드 수 계산이 다음과 같이 변경되어 있다.

```python
total_days = (end - start).days + 1

if kind == "hourly":
    observations_per_day = 24
else:
    observations_per_day = 1

expected = total_days * observations_per_day
```

또한 `summary`에 요청 페이지 크기와 실제 응답 페이지 크기가 추가되었다.

```python
"requested_page_size": page_size,
"actual_page_size": actual_size,
```

두 변경 모두 기존 수집 로직을 유지하면서 가독성 및 수집 이력의 추적 가능성을 높이는 방향이다.

참조 파일은 다음과 같다.

| 파일 | 참조 목적 |
|---|---|
| [notebooks/01_data_acquisition.ipynb](https://github.com/Lucy0915/knn-weather-forecast/blob/0bd4c89a7a918c3d08d4f8cd30874ee260f73576/notebooks/01_data_acquisition.ipynb) | 실제 코드 및 실행 상태 |
| `AGENTS.md` | 개발 지침 |
| `docs/posts/01_data_acquisition.md` | 원본 보존 및 CSV 추출 설계 |
| `docs/templates/GPT_READ_TEMPLATE.md` | 학습 요청 프롬프트 |
| `docs/templates/GPT_READ_NOTE_TEMPLATE.md` | 출력 문서 양식 |
| `requirements.lock.txt` | 라이브러리 버전 |

Notebook의 시간자료 및 일자료 시험 호출 셀은 모두 실행 결과가 없는 상태이다.

---

## 1. 이번 학습 범위

- Start Point: `if folder is not None:` — 함수 마지막의 파일 저장 조건문
- End Point: `return df, summary`
- 학습 주제: CSV·JSON 직렬화, 문자열 인코딩, 파일 저장 및 함수 반환

```python
if folder is not None:
    atomic_write(folder / "items.csv", df.to_csv(index=False).encode("utf-8"))
    atomic_write(folder / "metadata.json", json.dumps(summary, ensure_ascii=False, indent=2).encode("utf-8"))

return df, summary
```

이 부분은 앞서 생성한 `df`와 `summary`를 필요에 따라 파일에 저장한 뒤, 호출한 측에서도 사용할 수 있도록 반환하는 역할을 담당한다.

## 2. 파일 저장 및 반환 구조

```mermaid
flowchart TD
    A["df: DataFrame"] --> B{"folder is not None"}
    C["summary: dict"] --> B
    B -->|True| D["CSV 및 JSON 직렬화"]
    D --> E["UTF-8 인코딩"]
    E --> F["atomic_write()"]
    F --> G["return df, summary"]
    B -->|False| G
```

`folder`는 `collect_period()`의 선택적 매개변수이며 기본값은 `None`이다.

| 실행 방식 | 파일 저장 | 결과 반환 |
|---|---|---|
| `folder=None` | X | O |
| `folder=Path(...)` | O | O |

따라서 별도의 파일 저장 없이 메모리에서만 데이터를 수집하고 확인하는 시험 호출도 가능하다.

## 3. CSV 및 JSON 저장

### 3.1. DataFrame을 CSV로 변환

```python
atomic_write(folder / "items.csv", df.to_csv(index=False).encode("utf-8"))
```

한 줄에 여러 작업이 포함되어 있으므로 다음과 같이 분리하여 이해하면 된다.

```python
csv_path = folder / "items.csv"

csv_text = df.to_csv(index=False)

csv_bytes = csv_text.encode("utf-8")

atomic_write(csv_path, csv_bytes)
```

| 변수 | 자료형 | 역할 |
|---|---|---|
| `csv_path` | `Path` | 저장할 파일 경로 |
| `csv_text` | `str` | CSV 형식의 문자열 |
| `csv_bytes` | `bytes` | UTF-8로 인코딩된 데이터 |

**직렬화(Serialization)** 란 메모리에 존재하는 객체를 파일에 저장하거나 전송할 수 있는 형식으로 변환하는 과정이다.

현재 코드에서는 `df.to_csv()`가 DataFrame을 CSV 형식의 문자열로 직렬화한다. 파일 경로를 인자로 전달하지 않았으므로 직접 파일을 생성하지 않고 문자열을 반환한다. ([Pandas to_csv 공식 문서](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html))

가상의 DataFrame을 예로 들어보자.

| Index | stnId | tm | ta |
|---:|---|---|---|
| 0 | 133 | 2025-12-01 07:00 | 2.1 |
| 1 | 133 | 2025-12-01 08:00 | 1.8 |

**index=True** — 기본 설정, 인덱스 포함

```csv
,stnId,tm,ta
0,133,2025-12-01 07:00,2.1
1,133,2025-12-01 08:00,1.8
```

0, 1이라는 행 인덱스가 별도 필드로 저장된다.

**index=False** — 현재 프로젝트의 설정

실제 관측 데이터에 해당하는 열만 저장된다.

현재 코드의 CSV 문자열은 다음과 같다.

```csv
stnId,tm,ta
133,2025-12-01 07:00,2.1
133,2025-12-01 08:00,1.8
```

`index=False`를 사용한 이유는 DataFrame 생성 시 자동으로 부여된 `RangeIndex`가 기상청의 원본 관측 항목이 아니기 때문이다.

### 3.2. 딕셔너리를 JSON으로 변환

```python
atomic_write(
    folder / "metadata.json",
    json.dumps(summary, ensure_ascii=False, indent=2).encode("utf-8")
)
```

이 코드도 같은 방식으로 분리할 수 있다.

```python
json_path = folder / "metadata.json"

json_text = json.dumps(
    summary,
    ensure_ascii=False,
    indent=2
)

json_bytes = json_text.encode("utf-8")

atomic_write(json_path, json_bytes)
```

`json.dumps()`는 Python 객체를 JSON 형식의 문자열로 직렬화한다. ([Python json 공식 문서](https://docs.python.org/3/library/json.html))

앞서 `decode_page()`에서 사용했던 `json.loads()`와는 반대 방향의 연산이다.

| 함수 | 변환 방향 |
|---|---|
| `json.dumps()` | Python 객체 → JSON 문자열 |
| `json.loads()` | JSON 문자열 또는 바이트 → Python 객체 |
| `json.dump()` | Python 객체 → 파일 객체에 JSON 기록 |
| `json.load()` | 파일 객체의 JSON → Python 객체 |

현재 구현에서 `dump()` 대신 `dumps()`를 사용하는 이유는 JSON 문자열을 바이트로 변환한 후 기존 `atomic_write()`에 전달하기 위해서이다.

다음은 한글이 포함된 가상의 메타데이터이다.

```python
summary = {
    "station": "133",
    "name": "대전",
    "rows": 2
}
```

**JSON 직렬화 옵션 비교**

채팅의 인터랙티브 비교 도식을 독립 실행 예제로 보관한다.

```python
import json

summary = {"station": "133", "name": "대전", "rows": 2}

for ascii_option in (False, True):
    for indent_option in (None, 2, 4):
        print("ensure_ascii:", ascii_option, "indent:", indent_option)
        print(json.dumps(summary, ensure_ascii=ascii_option, indent=indent_option))
```

기본 표시 상태(ensure_ascii=False, indent=2):

```json
{
  "station": "133",
  "name": "대전",
  "rows": 2
}
```

옵션에 따라 JSON의 표현 형식은 달라지지만, 역직렬화한 데이터의 값은 동일하다. 들여쓰기 없음 상태는 간결한 표현을 보여 주기 위한 예시이다.

- `ensure_ascii=False`: 한글 등의 비ASCII 문자를 유니코드 이스케이프 형태로 바꾸지 않고 그대로 표현한다.
- `indent=2`: JSON의 계층 구조에 맞추어 줄바꿈과 두 칸의 들여쓰기를 적용한다.

두 옵션 모두 데이터의 의미보다는 저장된 문서의 가독성과 관련된다.

### 3.3. UTF-8 인코딩 및 원자적 저장

CSV와 JSON의 직렬화 과정은 서로 다르지만, 이후의 저장 과정은 동일하다.

```text
DataFrame ── to_csv() ────┐
                          ├── str ── encode("utf-8") ── bytes
dict ─────── json.dumps() ┘                              │
                                                         ▼
                                                  atomic_write()
                                                         │
                                                         ▼
                                                        파일
```

**인코딩(Encoding)** 은 문자열을 특정 문자 인코딩 규칙에 따라 바이트로 변환하는 과정이다. 디코딩(Decoding)은 그 반대이다. ([Python str.encode 공식 문서](https://docs.python.org/3/library/stdtypes.html#str.encode))

```python
text = "대전"

raw = text.encode("utf-8")

print(type(raw))
# <class 'bytes'>

print(raw.hex(" "))
# eb 8c 80 ec a0 84

print(raw.decode("utf-8"))
# 대전
```

직렬화와 인코딩은 서로 다른 개념이다. 직렬화는 객체의 구조를 표현 형식으로 변환하는 작업이고, 인코딩은 문자열을 바이트로 변환하는 작업이다.

앞서 READ 03에서 학습한 `atomic_write()`는 내부적으로 `write_bytes()`를 사용하므로 문자열을 바이트 자료형으로 변환하여 전달해야 한다.

이 함수로 최종적으로 생성되는 파일의 구조는 다음과 같다.

```text
folder/
├── page_0001.json
├── page_0002.json
├── ...
├── items.csv
└── metadata.json
```

원본 응답, 관측 데이터 추출본, 수집 메타데이터를 서로 분리하여 보관하는 구조이다.

---

## 4. 함수의 반환값

```python
return df, summary
```

Python 함수에서 쉼표로 구분된 여러 값을 반환하면 하나의 튜플로 구성된다.

```python
return (df, summary)
```

위 표현과 동일하다.

호출하는 측에서는 다음과 같이 튜플 언패킹(Tuple Unpacking)을 사용하여 각각의 객체를 받을 수 있다.

```python
hourly_sample, hourly_test = collect_period(
    "hourly",
    TEST_START,
    TEST_END,
    page_size=10
)
```

이 코드는 실제 다음 섹션인 `## 5. 시험 호출 — 과거 2일`에 존재한다.

| 함수 내부 변수 | 반환 자료형 | 호출 측 변수 |
|---|---|---|
| `df` | `DataFrame` | `hourly_sample` |
| `summary` | `dict` | `hourly_test` |

`return`이 파일 저장 조건문 외부에 있으므로 `folder=None`인 시험 호출에서도 두 객체를 반환한다. 단, 앞선 수집이나 저장 과정에서 예외가 발생했다면 정상 반환까지 도달하지 않는다.

이로써 `collect_period()` 전체의 코드 해석을 완료하였다.

## 5. 독립 실행 검증 및 개선 사항

실제 프로젝트 파일을 건드리지 않고 임시 디렉터리와 가상 관측 데이터를 사용하여 저장 로직을 실행하였다.

| 검증 항목 | 결과 |
|---|---|
| CSV 문자열 생성 및 인덱스 제외 | 통과 |
| UTF-8 문자열 인코딩 | 통과 |
| JSON 한글 보존 및 들여쓰기 | 통과 |
| `atomic_write()`를 통한 두 파일 저장 | 통과 |
| JSON 역직렬화 후 기존 딕셔너리와 비교 | 일치 |

검증 환경은 Pandas 2.2.3이며, 레포지토리의 lock 파일에 기록된 Pandas 3.1.2와 다르다. 실제 API 호출 및 Notebook 전체 실행은 수행하지 않았다.

### 별도 코드 리뷰

**① CSV는 원본을 완전히 복원할 수 있는 형식이 아니다.**

실제로 빈 문자열, `None`, 누락된 Key를 DataFrame으로 구성하고 기본 설정의 CSV로 변환했을 때 모두 빈 필드로 표현되는 것을 확인하였다. 따라서 JSON 원본을 별도로 보존하는 현재 설계가 필요하다.

**② 두 파일의 저장이 하나의 원자적 작업인 것은 아니다.**

`items.csv` 저장에 성공하더라도 `metadata.json` 저장 과정에서 오류가 발생할 수 있다. 현재 원자적 저장은 개별 파일 단위에 적용된다.

**③ 가독성을 위해 중간 변수를 사용하는 방법이 적절하다.**

직렬화, 인코딩, 파일 저장을 각각 구분하여 작성하면 디버깅과 데이터 흐름 파악이 용이하다. 앞서 제시한 분리 코드로 직접 작성해 보는 것을 권장한다. 이번 작업에서는 기존 코드를 변경하지 않는다.

## 6. 직접 학습 내용 정리

```markdown
#### CSV·JSON 저장 및 함수 반환

- Serialization과 Encoding의 차이:
- to_csv(index=False)의 의미:
- json.dumps()와 json.loads()의 차이:
- ensure_ascii 및 indent의 역할:
- atomic_write()에 bytes를 전달하는 이유:
- 원본 JSON과 CSV의 차이:
- return df, summary의 반환 구조:
```

다음 학습은 `## 5. 시험 호출 — 과거 2일`에서 시작하면 된다.

참고 문서: [Pandas to_csv](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html), [Python json](https://docs.python.org/3/library/json.html), [Python str.encode](https://docs.python.org/3/library/stdtypes.html#str.encode).

---

# READ 모드 프롬프트 개선

## 7. 현재 학습 진행 속도가 느려진 원인

기존 `GPT_READ_TEMPLATE.md`와 `GPT_READ_NOTE_TEMPLATE.md`를 모두 조회하였다.

결론적으로 **프롬프트 자체의 지시도 원인이지만, GPT가 학습 범위와 설명 깊이를 지나치게 보수적으로 결정한 것이 더 큰 문제**라고 판단한다.

특히 다음 문구들의 조합이 영향을 주었다.

| 기존 지시 | 발생한 문제 |
|---|---|
| 한 번에 함수 전체를 설명하지 않는다. | 하나의 함수조차 여러 차례에 걸쳐 학습 |
| 기능적으로 연결된 코드 단위로 진행한다. | 기능 단위를 지나치게 작게 설정 |
| 사용된 문법, 자료형, 함수, 메서드 및 변수의 변화를 설명한다. | 이미 학습한 기초 문법까지 반복 설명 |
| 새로운 개념의 일반적인 정의와 현재 용도를 구분한다. | 거의 모든 개념에 독립적인 설명 추가 |
| 설명 전문을 Markdown으로 보관한다. | 불필요하게 길어진 설명까지 중복 작성 및 저장 |

출력 문서 템플릿에도 각 기능마다 코드 분석, 문법, 자료형, 변수 변화, 설계 근거, 예제를 반복하도록 하는 구조가 존재한다.

따라서 입력 프롬프트뿐 아니라 출력 템플릿의 구조도 설명의 과도한 세분화를 유도할 수 있다.

### 7.1. 현재까지의 학습 단위 평가

| 기존 학습 범위 — READ 01~05, 총 5회 | 개선된 학습 범위 예시 — 동일 범위를 총 2회로 통합 |
|---|---|
| 응답 해석 및 페이지 검증 | READ A: 페이지 검증, 개별 관측 검증, 중복 검증 및 페이지네이션 종료 |
| 개별 관측 데이터 검증 | READ A |
| 저장·누적·반복 종료 | READ A |
| DataFrame·메타데이터 | READ B: DataFrame, 메타데이터, 파일 저장 및 반환 |
| CSV·JSON 저장 및 반환 | READ B |

현재까지 진행했던 범위라면 READ 01~03을 하나의 학습 단위로, READ 04~05를 또 하나의 학습 단위로 구성하는 것도 가능했다.

기능 단위로 설명한다는 원칙은 유지하되, **한 번의 응답에서 여러 기능 단위를 연속적으로 설명하도록 변경하는 것**이 핵심이다.

## 8. 개선된 학습 운영 방식

사용자는 Python 자체를 처음 학습하는 것이 아니라 머신러닝 및 딥러닝 지식을 복습하고, 직접 구현한 코드의 데이터 흐름과 설계 근거를 이해하는 과정에 있다.

따라서 모든 문법을 동일한 깊이로 설명할 필요가 없다.

| 설명 대상 | 권장 설명 깊이 |
|---|---|
| 변수 할당, 기본 자료형, `if`, `for`, `while` | 필요한 경우에만 한두 문장 |
| 이전에 학습한 함수 및 메서드 | 반복 설명 생략 |
| 처음 등장하는 라이브러리 함수 | 역할, 인자, 반환값 중심 |
| 복합 연산 및 새로운 프로그래밍 개념 | 데이터 변화와 실행 예제 포함 |
| 알고리즘의 수학적 원리 | 상세 설명 |
| 시스템 설계 및 데이터 파이프라인 | 상세 설명 |
| 오류 가능성 및 설계상의 한계 | 별도 코드 리뷰 |

특히 KNN 프로젝트에서는 데이터 수집에 사용되는 일반 Python 문법보다 시계열 데이터의 처리, 특성 공학, 거리 함수, 정규화, KNN의 수학적 원리 및 모델 평가에 더 많은 학습 시간을 배분하는 것이 적절하다.

## 9. 개선된 READ 모드 프롬프트

다음 프롬프트를 기존 `GPT_READ_TEMPLATE.md`의 요청 양식에 대한 대체안으로 제안한다.

기존 지침의 핵심은 유지하되, 학습 범위를 결정하는 기준과 설명의 우선순위를 명시하였다.

```markdown
## 작업 모드: read

최신 레포지토리의 코드를 기준으로 학습을 이어간다.

- 프로젝트: 01 - KNN Weather Forecast
- Repository: https://github.com/Lucy0915/knn-weather-forecast
- Branch: main
- 진행 파일:
- 위치/섹션:
- Start Point:
- End Point: 자동 결정
- 설명 깊이: standard
- 학습 진도: fast

### 1. 학습 목적

기존 코드 또는 GPT가 생성한 교재 코드를 직접 읽고 이해한다. 이해한 내용을 코드 주석 및 Markdown 셀에 직접 정리하고, 필요한 경우 가독성과 설계를 개선한다.

기초 프로그래밍 문법의 반복 학습보다는 데이터 흐름, 구현 원리, 알고리즘 및 설계 의사결정에 집중한다.

### 2. 학습 범위 결정 원칙

1. Start Point부터 논리적으로 연결되는 여러 기능 블록을 한 번의 응답에서 연속적으로 설명한다.
2. 하나의 함수 또는 Notebook 섹션을 기본 학습 단위로 설정한다.
3. 함수가 길거나 여러 복잡한 개념을 포함하는 경우에만 학습 범위를 분리한다.
4. 단순한 코드라는 이유로 별도의 학습 단위를 만들지 않는다.
5. 남은 코드가 짧다면 함수 또는 섹션의 끝까지 설명한다.
6. 연관된 호출부나 다음 Notebook 셀의 이해가 필요한 경우 해당 부분까지 포함할 수 있다.
7. 코드의 줄 수 자체보다 논리적 완결성과 전체 개발 진도를 우선한다.
8. 사용자가 End Point를 지정하지 않은 경우 GPT가 적절한 범위를 결정하며, 불필요한 확인 질문으로 학습을 중단하지 않는다.

### 3. 설명 원칙

1. 최신 커밋 및 관련 파일을 조회하고 학습 기준을 명시한다.
2. 이전 학습 이후의 주요 변경 사항만 간략하게 보고한다.
3. 대상 코드 전체의 역할과 데이터 흐름을 먼저 설명한다.
4. 연관된 코드를 기능 블록 단위로 묶어 설명한다.
5. 이미 학습한 문법, 함수 및 개념은 반복 설명하지 않는다.
6. 기본적인 Python 문법은 코드 해석에 필요한 경우에만 간략하게 설명한다.
7. 새롭게 등장하거나 이해하기 어려운 개념은 정의, 현재 코드에서의 역할, 입력과 출력, 구현 이유를 설명한다.
8. 가상 데이터와 실행 예제는 이해에 실질적인 도움이 되는 경우에만 사용한다.
9. 동일한 설명을 표, 도식, 코드 및 요약으로 불필요하게 반복하지 않는다.
10. 머신러닝·딥러닝의 수학적 원리, 알고리즘, 데이터 파이프라인 및 설계 근거는 상대적으로 상세하게 설명한다.

### 4. 응답 구성

- 최신 커밋 및 학습 범위
- 전체 코드의 역할과 데이터 흐름
- 기능 블록별 핵심 설명
- 새로운 핵심 개념
- 오류 및 개선 사항
- 직접 정리할 학습 항목
- 다음 학습 시작 위치

위 항목은 필요한 경우 통합하거나 생략할 수 있다. 각각을 반드시 독립된 제목으로 구성할 필요는 없다.

### 5. 설명 깊이 및 학습 속도

설명 깊이는 다음 기준을 적용한다.

- brief: 코드의 기능, 흐름 및 핵심 변수만 설명
- standard: 기능, 데이터 흐름, 새로운 문법, 설계 근거 및 필요한 예제 설명
- deep: 수학적 원리, 내부 구현, 복잡도, 대안 및 설계상의 한계까지 상세 설명

학습 진도는 다음 기준을 적용한다.

- fast: 하나의 함수 또는 관련 Notebook 셀 전체를 우선 설명
- normal: 주요 기능 단위로 구분하되 여러 기능을 한 번에 설명
- slow: 복잡한 개념 또는 짧은 코드 블록을 집중 분석

기본값은 standard + fast이다. 새로운 핵심 개념에 대해서만 선택적으로 deep 수준의 설명을 적용한다.

### 6. 코드 및 학습 기록 관리

1. 사용자의 명시적 요청 없이 기존 소스코드, Notebook 및 템플릿을 수정하지 않는다.
2. 오류 및 개선 제안은 기존 코드의 설명과 구분한다.
3. 실제 실행 결과와 추론 또는 가상 예제를 구분한다.
4. GPT가 작성한 학습 설명 전문을 docs/chatgpt/에 Markdown 파일로 신규 저장한다.
5. Markdown과 채팅의 설명 본문은 일치하도록 작성하며, 기록의 불필요한 중복과 별도의 장문 재구성을 피한다.
6. 기존 학습 기록은 덮어쓰지 않는다.
7. 학습 기록에 한하여 커밋을 수행하며, 커밋 메시지는 [GPT-docs] 접두사를 사용한다.
8. 저장 경로, 커밋 SHA 및 변경 사항을 간결하게 보고한다.
```

### 9.1. 실제 반복 사용 시 간결한 프롬프트

매번 위의 장문 지침을 입력하는 대신, 프로젝트 지침 또는 레포지토리의 READ 템플릿에 운영 원칙을 저장해 두고 실제 학습 요청에서는 다음 정도만 작성해도 충분하도록 구성하는 것이 좋다.

```markdown
[read / Project 01 — KNN Weather Forecast]

최신 main 커밋 기준으로 학습을 이어간다.

- 파일: notebooks/01_data_acquisition.ipynb
- 위치: 5. 시험 호출 — 과거 2일
- Start Point: TEST_START = date(2025, 12, 1)
- End Point: 자동
- 설명 깊이: standard
- 학습 진도: fast

관련된 기능 블록을 한 번에 설명하고, 가능한 한 현재 섹션을 완료한다. 이미 학습한 개념과 기초 문법은 반복하지 않으며, 새로운 개념과 데이터 흐름 및 설계 근거에 집중한다.

기존 코드는 수정하지 않는다. 학습 설명 전문은 docs/chatgpt/에 저장하고 [GPT-docs] 커밋으로 반영한다.
```

### 9.2. 출력 문서 템플릿 개선 방향

`GPT_READ_NOTE_TEMPLATE.md` 역시 기능마다 여러 하위 제목을 강제하기보다는 다음처럼 간결한 공통 구조로 변경하는 것이 적절하다.

```markdown
# [Project] — READ [NN]

## 0. 학습 기준 커밋 및 범위

## 1. 전체 역할과 데이터 흐름

## 2. 기능별 코드 해석
<!-- 관련 기능 블록을 함께 설명 -->

## 3. 새로운 핵심 개념
<!-- 필요한 경우에만 작성 -->

## 4. 오류 및 개선 사항

## 5. 직접 학습할 항목과 다음 시작 위치
```

보관 규칙과 보안 및 Git 변경 원칙은 기존대로 유지한다.

이번에는 프롬프트 개선안을 요청한 것이므로 기존 `GPT_READ_TEMPLATE.md`와 `GPT_READ_NOTE_TEMPLATE.md` 자체는 수정하지 않는다. 제안 내용은 이번 학습 기록에 함께 보관한다.

---

보관 메모: 채팅의 설명 본문, 코드, 표, 검토 사항, 학습 항목 및 프롬프트 개선안 전문을 보관한다. 채팅 전용 도식과 인터랙티브 JSON 옵션 비교는 정적 표, CSV 예시 및 독립 실행 가능한 Python 예제로 변환하고, 공식 문서 인용은 원본 링크로 유지한다. 가상 데이터 검증은 Pandas 2.2.3 환경에서 수행하였으며 실제 API 및 Notebook 전체는 실행하지 않았다. 기존 소스코드와 템플릿은 변경하지 않는다. 요청에 따라 커밋 접두사는 [GPT-docs]를 사용한다.
