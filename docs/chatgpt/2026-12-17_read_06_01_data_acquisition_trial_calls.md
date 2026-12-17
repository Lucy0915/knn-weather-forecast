# Project 01 — KNN Weather Forecast
## READ 06 · TEST 01 — 시간자료 및 일자료 시험 호출

- 작업 모드: READ → TEST
- 설명 깊이 / 학습 진도: standard / fast
- GitHub 연동 및 최신 커밋 조회, AGENTS.md 및 READ 템플릿 확인, Notebook 코드·Markdown·저장된 실행 결과 확인 완료.
- 실제 API 시험 호출 및 결과 검증 대기.
- 전체 데이터 수집 비활성화 유지.

## 0. 최신 커밋 및 학습 기준

| 구분 | 확인 결과 |
|---|---|
| Repository | Lucy0915/knn-weather-forecast |
| Branch | `main` |
| 최신 커밋 | [6c4ca5ed5915f1cbe3efc8509e5cd6d6155b6254](https://github.com/Lucy0915/knn-weather-forecast/commit/6c4ca5ed5915f1cbe3efc8509e5cd6d6155b6254) |
| 커밋 일시 | 2026-12-17 15:59:43 KST |
| 커밋 메시지 | `[refactor] 일부 수정...` |
| 이전 학습 이후 변경 | 없음 |
| 조회 방식 | GitHub Connector |

이전 학습 검토 기준 커밋과 현재 원격 저장소의 최신 커밋이 일치한다. 따라서 이전에 학습한 `collect_period()` 함수의 구현을 다시 검토할 필요 없이 바로 5번 섹션으로 진행한다.

**참조 파일**

| 파일 | 참조 목적 |
|---|---|
| AGENTS.md | 프로젝트 개발 및 보안 지침 |
| docs/templates/GPT_READ_TEMPLATE.md | 학습 범위 및 설명 방식 |
| docs/templates/GPT_READ_NOTE_TEMPLATE.md | 학습 기록 보관 규격 |
| notebooks/01_data_acquisition.ipynb | 실제 구현 및 실행 결과 |
| docs/posts/01_data_acquisition.md | 데이터 수집 설계 근거 |
| requirements.lock.txt | 기록된 라이브러리 버전 |

현재 커밋의 Notebook에는 인증키 설정 여부를 확인한 Boolean 출력이 존재하지만, 5번 섹션의 시간자료 및 일자료 시험 호출 셀은 모두 `execution_count = null`이고 실행 결과가 비어 있다.

즉, **인증키 환경 변수의 존재는 확인되었지만 실제 API 통신 성공 여부는 아직 검증되지 않았다.**

## 1. 이번 학습 범위

- 작업 모드: `read → test`
- 대상 파일: `notebooks/01_data_acquisition.ipynb`
- 위치: `## 5. 시험 호출 — 과거 2일`
- Start Point: `TEST_START = date(2025, 12, 1)`
- End Point: `daily_sample.info()`

시간자료 및 일자료 시험 호출을 하나의 학습 단위로 설정한다.

### 원본 코드 — 시간자료

```python
TEST_START = date(2025, 12, 1)
TEST_END = date(2025, 12, 2)

hourly_sample, hourly_test = collect_period("hourly", TEST_START, TEST_END, page_size=10)
print("시간자료:", hourly_test)
display(hourly_sample.head())
print("shape:", hourly_sample.shape)
hourly_sample.info()
```

### 원본 코드 — 일자료

```python
daily_sample, daily_test = collect_period("daily", TEST_START, TEST_END, page_size=10)
print("일자료:", daily_test)
display(daily_sample.head())
print("shape:", daily_sample.shape)
daily_sample.info()
```

## 2. 전체 데이터 파이프라인에서의 역할

앞서 1~4번 섹션에서는 데이터 수집에 필요한 환경과 함수들을 정의하였다. 5번 섹션은 정의한 함수들을 실제 외부 API와 연결하여 검증하는 단계이다.

```mermaid
flowchart TD
    A["01 환경 및 경로 설정"] --> B["02 API 요청 파라미터 생성"]
    B --> C["03 HTTP 통신 및 JSON 해석"]
    C --> D["04 페이지네이션 및 원본 보존"]
    D --> E["05 시험 호출: 시간자료 기대 48행 / 일자료 기대 2행"]
    E --> F["API 통신 · 페이지네이션 · 데이터 구조 검증"]
    F --> G["06 수집 기간 분할 및 실행 계획"]
    G --> H["07 전체 데이터 수집: RUN_FULL_COLLECTION = False"]
```

소규모 데이터를 먼저 요청하는 이유는 장기간 데이터를 수집하기 전에 인증, 통신, 응답 구조, 페이지네이션 및 레코드 검증 로직이 실제 API와 호환되는지 확인하기 위해서이다.

소프트웨어 테스트 관점에서는 일종의 **Smoke Test(기본 동작 시험)**이자 실제 외부 시스템과 연계하는 **Integration Test(통합 테스트)** 성격의 검증이다. 다만 모든 예외 처리 분기를 검증하는 정식 통합 테스트 스위트는 아니다.

## 3. 시험 호출 조건 및 페이지네이션

```python
TEST_START = date(2025, 12, 1)
TEST_END = date(2025, 12, 2)
```

시험 날짜는 고정된 과거 2일이다. 현재 날짜에 의존하지 않으므로 동일한 조건에서 반복 시험할 수 있다.

| 요청 조건 | 시간자료 | 일자료 |
|---|---|---|
| `kind` | hourly | daily |
| `dateCd` | HR | DAY |
| `stnIds` | 133 | 133 |
| `startDt` | 20251201 | 20251201 |
| `endDt` | 20251202 | 20251202 |
| `startHh` | 00 | 미사용 |
| `endHh` | 23 | 미사용 |
| `page_size` | 10 | 10 |
| 기대 레코드 수 | 48 | 2 |

### 3.1. page_size=10으로 설정한 이유

기존 기본값은 `PAGE_SIZE = 999`이다. 그러나 시험 호출에서는 이를 의도적으로 10으로 지정한다.

48개의 시간자료를 999행 단위로 요청하면 한 번의 요청만으로 종료될 가능성이 높으므로 페이지 이동 로직을 충분히 검증할 수 없다.

서버가 요청한 페이지 크기 10을 그대로 적용하고 48행이 모두 존재한다고 가정하면 다음과 같다.

| 조회 페이지 | 현재 페이지 행 수 | 누적 수집량 | 남은 레코드 |
|---|---:|---:|---:|
| 1 | 10 | 10 | 38 |
| 2 | 10 | 20 | 28 |
| 3 | 10 | 30 | 18 |
| 4 | 10 | 40 | 8 |
| 5 | 8 | 48 | 0 |

48행 수집 완료 → 반복문 종료. 실제 API 실행 결과가 아닌 가상 시뮬레이션이다.

시간자료 예상 페이지 수: ceil(48 / 10) = 5.
일자료 예상 페이지 수: ceil(2 / 10) = 1.

따라서 정상적인 응답과 요청 크기 준수를 전제로 두 서비스를 합쳐 **총 6회의 HTTP 요청**이 예상된다. 재시도가 발생하거나 서버가 다른 페이지 크기를 적용하면 실제 요청 횟수는 달라질 수 있다.

## 4. 반환 데이터와 시험 호출의 결과 해석

### 4.1. 시간자료와 일자료의 반환 구조

```python
hourly_sample, hourly_test = collect_period(
    "hourly", TEST_START, TEST_END, page_size=10
)
```

이미 학습한 `collect_period()`의 마지막 반환문과 연결하면 다음과 같다.

```python
return df, summary
```

| 함수 내부 반환값 | 시간자료 변수 | 일자료 변수 | 자료형 |
|---|---|---|---|
| `df` | `hourly_sample` | `daily_sample` | `pd.DataFrame` |
| `summary` | `hourly_test` | `daily_test` | `dict` |

여기서 중요한 점은 이번 호출에서는 `folder` 인자를 전달하지 않았다는 것이다.

따라서 기본 인자인 `folder=None`이 적용된다.

| 처리 항목 | 이번 시험 호출 |
|---|---|
| 실제 API 요청 | 수행 |
| 기존 JSON 캐시 사용 | 미사용 |
| 페이지 및 레코드 검증 | 수행 |
| DataFrame 생성 | 수행 |
| 수집 메타데이터 생성 | 수행 |
| `page_*.json` 저장 | 미수행 |
| `items.csv` 저장 | 미수행 |
| `metadata.json` 저장 | 미수행 |

시험 결과는 Notebook 커널의 메모리에서 확인한다. 단, Notebook 자체를 저장하면 화면에 출력된 DataFrame 및 메타데이터는 Notebook 실행 결과로 저장될 수 있다.

이 방식은 전체 수집 데이터와 시험 데이터를 분리하고, 기존 캐시가 아닌 실제 API 요청을 검증한다는 점에서 적절하다.

### 4.2. 수집 메타데이터 확인

```python
print("시간자료:", hourly_test)
```

`collect_period()`에서 생성했던 `summary` 딕셔너리를 출력한다.

이번 실행에서 중점적으로 확인할 항목은 다음과 같다.

| Key | 시간자료 기대값 | 일자료 기대값 |
|---|---:|---:|
| `pages` | 5 | 1 |
| `requested_page_size` | 10 | 10 |
| `actual_page_size` | 10 | 10 |
| `api_total` | 48 | 2 |
| `rows` | 48 | 2 |
| `expected_rows` | 48 | 2 |
| `difference` | 0 | 0 |

*서버가 페이지 크기 10을 적용하고 모든 관측 레코드를 제공한다는 가정하의 기대값이다.*

여기서 `api_total`과 `expected_rows`를 구분하는 것이 중요하다.

- `api_total`: API 서버가 제공할 수 있다고 응답한 전체 데이터 수
- `expected_rows`: 요청 기간을 기준으로 프로그램이 계산한 이론상 관측 데이터 수
- `rows`: 실제로 수집한 데이터 수

예를 들어 시간자료의 결과가 아래와 같다고 가정한다.

```python
{
    "api_total": 46,
    "rows": 46,
    "expected_rows": 48,
    "difference": 2
}
```

이는 API가 제공한 46행을 모두 수집했지만, 이론상 기대했던 48행 중 2행이 부족하다는 의미이다.

따라서 **API 데이터 수집의 성공과 관측 데이터의 완전성은 서로 다른 검증 대상**이다. 이 경우 호출 자체는 성공할 수 있지만, 누락 시각과 원인은 추가로 확인해야 한다.

## 5. Pandas를 이용한 데이터 구조 확인

이번 섹션에서 새롭게 집중할 부분은 다음 세 가지이다.

### 5.1. `DataFrame.head()`

```python
display(hourly_sample.head())
```

DataFrame의 처음 5개 행을 반환하고 Notebook에서 표 형태로 출력한다.

가상 시간자료 DataFrame — 실제 기상 데이터 아님:

| index | stnId | tm | ta | hm |
|---|---|---|---|---|
| 0 | 133 | 2025-12-01 00:00 | 2.1 | 75 |
| 1 | 133 | 2025-12-01 01:00 | 1.8 | 77 |
| 2 | 133 | 2025-12-01 02:00 | 1.5 | 78 |
| 3 | 133 | 2025-12-01 03:00 | 1.2 | 80 |
| 4 | 133 | 2025-12-01 04:00 | 0.9 | 82 |

전체 DataFrame 중 처음 5행만 표시한 예시. 위 표는 데이터 구조 설명을 위한 가상 예시이며 실제 필드 수, 값 및 행 순서는 API 응답에서 확인해야 한다.

`head()`는 데이터를 삭제하거나 기존 DataFrame을 수정하는 함수가 아니다. 전체 데이터의 일부를 확인하기 위한 함수이다.

| 코드 | 의미 |
|---|---|
| `df.head()` | 처음 5행 |
| `df.head(10)` | 처음 10행 |
| `df.tail()` | 마지막 5행 |
| `display(df)` | Notebook에서 DataFrame 표시 |

일자료는 기대 데이터가 2행뿐이므로 `daily_sample.head()`로 모든 행을 확인할 수 있을 것으로 예상된다.

### 5.2. `DataFrame.shape`

```python
print("shape:", hourly_sample.shape)
```

DataFrame의 차원 구조를 나타내는 속성(Attribute)이다.

```python
(행의 개수, 열의 개수)
```

예를 들어 다음 결과가 출력되었다고 가정한다.

```text
shape: (48, 38)
```

48개의 관측 레코드 × 38개의 데이터 필드라는 가상 예시이다.

`shape`는 함수가 아닌 속성이므로 괄호를 붙이지 않는다.

```python
hourly_sample.shape     # 올바른 접근
hourly_sample.shape()   # 잘못된 접근
```

머신러닝 단계에서는 행과 열을 각각 샘플(Sample)과 특성(Feature)에 대응시키는 경우가 많다. 그러나 현재 단계의 DataFrame에는 관측소 번호, 관측 시각, QC Flag 등 모델에 직접 입력하지 않을 수도 있는 열이 포함되므로 **전체 열 수를 곧바로 모델의 입력 특성 수로 해석해서는 안 된다.**

### 5.3. `DataFrame.info()`

```python
hourly_sample.info()
```

DataFrame의 구조적 요약 정보를 출력한다.

주요 확인 항목은 다음과 같다.

| 출력 항목 | 의미 |
|---|---|
| `RangeIndex` | 행 인덱스 범위 |
| `Data columns` | 전체 열 개수 |
| `Column` | 열 이름 |
| `Non-Null Count` | Pandas 기준 결측값이 아닌 데이터 수 |
| `Dtype` | 열의 자료형 |
| `memory usage` | 추정 메모리 사용량 |

이번 프로젝트에서는 DataFrame 생성 시 다음과 같이 자료형을 명시했다.

```python
df = pd.DataFrame(all_rows, dtype=object)
```

따라서 이번 시험에서 수집된 열들의 `Dtype`은 `object`로 나타날 것으로 예상된다.

이는 현 단계에서 데이터의 숫자형 변환이나 정제를 의도적으로 수행하지 않았기 때문이다.

**특히 주의해야 할 부분은 `Non-Null Count`이다.**

가상의 강수량 열 — 총 5개 데이터:

| Index | 원본 값 | Pandas 결측 판정 |
|---|---|---|
| 0 | `"0.0"` | Non-Null |
| 1 | `""` | Non-Null |
| 2 | `None` | 결측 |
| 3 | `"0.2"` | Non-Null |
| 4 | `""` | Non-Null |

Non-Null Count: 4/5. 숫자로 변환 가능한 관측값: 2/5.

빈 문자열 `""`은 일반적으로 `None`이나 `NaN`과 달리 Pandas의 결측값으로 판정되지 않는다.

따라서 `info()`에서 모든 열의 Non-Null Count가 48이라고 출력되더라도 48개의 유효한 기상 관측값이 존재한다고 단정할 수 없다.

특히 강수량의 빈 문자열을 무강수(0mm)로 간주해서는 안 된다. 원본 데이터의 결측 표기와 관측 주기, QC Flag를 이후 전처리 단계에서 검토해야 한다.

# TEST 01 — 실제 시험 호출

## 6. Notebook 커널 재시작 및 순차 실행

현재 단계에서는 기존 코드를 변경하지 않고 실제 실행을 진행한다.

### Step 1. 로컬 저장소 상태 확인

프로젝트 루트에서 터미널을 실행한다.

```bash
git status --short
git log -1 --oneline
```

로컬 코드가 학습 기준 커밋 `6c4ca5e`와 일치하는지 확인한다. 아직 커밋하지 않은 학습 내용이 있다면 이를 덮어쓰거나 강제로 초기화하지 않는다.

인증키 파일이 Git에서 제외되는지도 확인한다.

```bash
git check-ignore .env
```

정상적으로 제외되고 있다면 `.env`라는 경로가 출력된다.

### Step 2. Notebook 커널 재시작

VS Code에서 `notebooks/01_data_acquisition.ipynb`를 열고 상단의 **Restart Kernel**을 실행한다.

커널을 재시작하는 이유는 이전 실행 과정에서 남아 있던 변수, 함수 정의, HTTP 세션 등의 영향을 제거하기 위해서이다.

다만 커널 재시작이 운영체제나 VS Code 프로세스에서 상속된 환경 변수까지 반드시 초기화하는 것은 아니다.

### Step 3. 1~4번 섹션 순차 실행

Notebook의 처음부터 `Shift + Enter`로 순차 실행한다. 이번에는 `Run All`을 사용하지 않는다.

- [ ] 1. 환경과 경로 설정 — import, PROJECT_ROOT, get_key()
- [ ] 2. API 요청 조건 정의 — build_params()
- [ ] 3. HTTP 요청 및 JSON 응답 확인 — decode_page(), request_page()
- [ ] 4. 페이지네이션 및 원본 보존 — atomic_write(), collect_period()
- [ ] 5-1. 시간자료 시험 호출
- [ ] 5-2. 일자료 시험 호출

7. 전체 데이터 수집: RUN_FULL_COLLECTION = False 유지.

1번 섹션의 기존 출력에서는 공용 `KMA_API_KEY`가 설정되었고, 시간자료 및 일자료의 인증키 설정 여부도 모두 `True`였다.

커널 재시작 후 동일한 결과가 나타나는지 확인한다. 서비스별 개별 키가 `False`여도 공용 키가 정상적으로 사용 가능하면 문제가 없다.

다만 `True`는 인증키 설정 여부만 나타내며 인증키의 유효성이나 서비스 활용 승인을 증명하지 않는다.

### Step 4. 시간자료 시험 호출

다음 코드 셀을 기존 상태 그대로 실행한다.

```python
TEST_START = date(2025, 12, 1)
TEST_END = date(2025, 12, 2)

hourly_sample, hourly_test = collect_period("hourly", TEST_START, TEST_END, page_size=10)
print("시간자료:", hourly_test)
display(hourly_sample.head())
print("shape:", hourly_sample.shape)
hourly_sample.info()
```

오류 없이 실행되었다면 `hourly_test`, `shape`, `info()`의 결과를 확인한다.

### Step 5. 일자료 시험 호출

시간자료 셀이 정상 종료되었다면 다음 셀을 실행한다.

```python
daily_sample, daily_test = collect_period("daily", TEST_START, TEST_END, page_size=10)
print("일자료:", daily_test)
display(daily_sample.head())
print("shape:", daily_sample.shape)
daily_sample.info()
```

시간자료의 성공 여부가 일자료의 성공까지 보장하지는 않는다. 서로 다른 API 서비스이므로 개별적으로 검증해야 한다.

여기까지 실행하고 중단한다. 6~9번 섹션은 이번 시험 범위에 포함하지 않는다.

## 7. 시험 결과 판정 기준

| 검증 항목 | 정상 기대 결과 | 이상 발생 시 |
|---|---|---|
| 인증 및 HTTP 통신 | 예외 없이 종료 | 인증·네트워크 확인 |
| API 응답 구조 | 정상 JSON | 응답 명세 확인 |
| 페이지 수 | 시간 5 / 일 1 | 실제 페이지 크기 확인 |
| 수집 레코드 수 | 시간 48 / 일 2 | 누락 여부 확인 |
| `api_total == rows` | True | 수집 로직 검토 |
| `difference` | 0 | 관측 시각 확인 |
| 관측소 번호 | 133 | 요청 조건 검토 |
| 관측 기간 | 12월 1~2일 | 요청 조건 검토 |
| 중복 관측 키 | 없음 | 페이지 중복 검토 |
| DataFrame 구조 | 열 및 자료형 확인 가능 | 응답 필드 확인 |

오류가 발생할 경우에는 아래 기준으로 대응한다.

| 오류 | 우선 확인할 대상 |
|---|---|
| 인증키 설정 관련 `RuntimeError` | `.env`, 환경 변수 이름 |
| `HTTP 401`, `403` | 인증키 및 활용 승인 |
| `HTTP 429` | 호출 제한 |
| JSON 응답이 아니라는 `APIError` | XML 오류 응답, 인증, 서버 상태 |
| `API resultCode=03` | 해당 기간의 자료 제공 여부 |
| 페이지 수 불일치 | 요청 및 응답 페이지 크기 |
| 중복 관측 키 발견 | 서버 응답 및 페이지네이션 |

인증정보가 포함될 가능성이 있는 전체 요청 URL, 환경 변수 원문, HTTP 요청 객체는 출력하거나 공유하지 않는다.

## 8. 이번 학습의 직접 정리 항목 및 다음 단계

이번 학습에서 Notebook의 Markdown이나 주석에 직접 정리할 핵심 내용은 다음 다섯 가지이다.

- [ ] 시험 호출에서 `page_size=10`을 사용하는 이유
- [ ] `folder=None`일 때의 데이터 수집 및 저장 방식
- [ ] `api_total`, `rows`, `expected_rows`의 차이
- [ ] `head()`, `shape`, `info()`의 용도 및 차이
- [ ] Non-Null Count와 실제 유효 관측값 개수의 차이

### 검토 사항

현재 코드에서 시험 호출을 위해 반드시 수정해야 할 사항은 정적 검토상 발견되지 않았다. 다만 이는 실제 API 실행을 통한 검증 결과가 아니다.

또한 `requirements.lock.txt`에는 Pandas 3.1.2, Requests 2.34.2, python-dotenv 1.2.4가 기록되어 있다. 현재 로컬 커널에서 동일한 버전이 실행 중인지는 별도로 확인되지 않았다.

### 다음 학습 시작 위치

두 API의 시험 결과를 검토하고 수집 상태에 문제가 없는 것으로 판단된 이후 다음 섹션으로 이동한다.

```python
# 6. 수집 기간 분할 및 실행 계획

START_DATE = date(2015, 1, 1)
END_DATE = date(2026, 12, 15)
```

다음 학습의 핵심은 월별 데이터 수집 구간의 생성, `calendar.monthrange()`, `yield`를 활용한 제너레이터 함수 및 전체 데이터 수집 계획이다.

그전까지는 `RUN_FULL_COLLECTION = False`를 유지한다.

---

보관 참고: 채팅의 도식 및 인터랙티브 시뮬레이션과 체크리스트는 Markdown에서 표현 가능한 Mermaid, 표 및 체크박스로 변환하였다. 실제 실행 결과는 아직 제공되지 않았으며, 이 문서는 READ 설명 및 TEST 실행 안내를 보존한다.
