# KNN Study 01 — 대전 날씨 데이터를 머신러닝 해보기

> 부제 : 기상 관측 데이터 기반 지역별 기상 예측 및 예측 오차 분석

본 프로젝트는 직접 기상청의 과거 기상 관측 데이터를 수집 및 활용하여 K-Nearest Neighbors(KNN)의 분류, 회귀 원리를 학습하고, 대전 지역의 향후 7일간 기상 상태를 예측하는 학습형 프로젝트이다. 
예측 결과를 기상청 공식 예보 및 실제 관측값과 비교한다.

## Project Scope

| 항목 | 계획 |
| --- | --- |
| 대상 지역 | 대전 ASOS (133) |
| 초기 수집 기간 | 2015–2025년, 이후 최신 가용 자료 추가 |
| 예측 범위 | D+1 ~ D+7, 07:00 / 13:00 / 19:00 (KST) |
| 예측 요소 | 기온, 상대습도, 일별 강수 여부 |
| 모델 | KNN 직접 구현 및 scikit-learn 비교 |
| 현재 상태 | 01-01 데이터 확보 진행 중 — ASOS 시간·일자료 2일 시험 성공, 전체 수집 전 |

## Development Log

- [00. 프로젝트 기획 및 개발 환경 구성](docs/posts/00-project-setup.md)
- [01. 기상 데이터 확보 및 데이터 명세서 작성](docs/posts/01_data_acquisition.md) (진행 중: 시험 호출 완료)
- 02. 탐색적 데이터 분석 및 데이터 전처리 (예정)
- 03. 특성 공학 및 학습 데이터셋 설계 (예정)
- 04. KNN 직접 구현 및 모델 학습 (예정)
- 05. 모델 검증 및 하이퍼파라미터 실험 (예정)
- 06. 미래 예측 및 공식 예보 비교 (예정)
- 07. 오차 분석 및 회고 (예정)

## Documents

- [Project Plan](docs/PROJECT_PLAN.md)
- [Study Log — 진행 현황 및 검증 이력](docs/STUDY_LOG.md)
- [Data Dictionary](docs/DATA_DICTIONARY.md)
- [Original planning notebook](notebooks/00_project_plan.ipynb)
- [Development post template](docs/templates/POST_TEMPLATE.md)
- [GPT 작업 모드 및 프롬프트 인덱스](docs/templates/GPT_WORKFLOW_TEMPLATE.md)
- [ChatGPT 프로젝트 지침 및 개정 기록](docs/templates/GPT_PROJECT_INSTRUCTIONS.md)
- [Data policy](data/README.md)

## Environment Setup (Ubuntu Linux 24.04 기준)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

VS Code에서 `.venv/bin/python`을 Python Interpreter와 Notebook Kernel로 선택한다.

최초 설치 검증 후 `python -m pip freeze > requirements.lock.txt`로 실제 설치 버전을 기록한다. 이후 동일 환경에서는 lock 파일을 사용한다.

## Repository Layout

- `notebooks/`: 학습 및 실험
- `src/`: 검증된 Python 로직
- `docs/posts/`: 기술 블로그 형식의 학습·개발 기록
- `docs/adr/`: 기술 의사결정 기록
- `docs/assets/`: 문서에 사용하는 이미지
- `data/`: 원본·처리 데이터 (기본적으로 Git 제외)
- `experiments/`: 공유 가능한 실험 결과와 평가 기록
- `tests/`: 단위 테스트
- `models/`: 로컬 모델 산출물 (Git 제외)


## Git 커밋을 통한 개발 흐름 기록

단순히 하루에 작성한 코드를 한꺼번에 업로드하기보다는, 작업 단위에 따라 커밋을 분리한다.

### 커밋 메시지 컨벤션

| Prefix | 의미 |
| :--- | :--- |
| `read` | 기존 코드 또는 GPT생성된 코드를 해석, 보다 가독성 있기 위해 코드 수정 |
| `feat` | 새로운 기능 구현 |
| `fix` | 오류 수정 |
| `docs` | 문서 및 학습 기록 작성 |
| `refactor` | 기존 코드 구조 개선 |
| `test` | 테스트 코드 작성 |
| `chore` | 환경 설정 및 패키지 관리 |
| `data` | 데이터 구성 및 처리 관련 변경 |
| `experiment` | 머신러닝 실험 및 결과 기록 |

data, experiment는 이번 프로젝트에서 추가적으로 사용하도록 제안하는 자체 컨벤션이다.

| 추가 Prefix | 의미 |
| --- | --- |
| `[read&test]` | 동일 학습 단위의 코드 해석·가독성 개선 및 실제 시험 |
| `[GPT-docs]` | GPT 학습 설명 전문 보관 |
| `[GIT-docs]` | 중간 개발 현황, 검증 결과, 데이터 명세 등 저장소 관리 문서 정비 |

## Current Checkpoint — 2026-12-17

- 검증 기준: [`a886876`](https://github.com/Lucy0915/knn-weather-forecast/commit/a88687613b3f43e1209a341efc565805e4bf8d6d)
- 대전 ASOS 133, 2025-12-01~02: 시간자료 48행 × 38열(5페이지), 일자료 2행 × 62열(1페이지), 레코드 부족 0건.
- 시험은 메모리 기반으로 수행되었으며 원본 파일 저장·캐시 재사용·장기간 수집은 아직 검증하지 않았다.
- 다음: Notebook 6번 수집 기간 분할 및 실행 계획 → 호출 한도 확인 → 한 달 저장 및 재실행 검증 → 전체 수집.
- `RUN_FULL_COLLECTION = False` 유지. 세부 이력은 [Study Log](docs/STUDY_LOG.md) 참조.


## Results

아직 모델 학습 및 평가를 수행하지 않았다. 결과는 실험 이후 추가한다.
