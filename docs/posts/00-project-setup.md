# [KNN 학습 01-00] 날씨 예측 프로젝트 기획 및 개발 환경 구성

- 작성일: 2026-12-16
- 상태: 기획 완료 / 환경 구성 진행 예정
- 관련 문서: [프로젝트 기획서](../PROJECT_PLAN.md)

## 1. 프로젝트를 시작하게 된 계기

KNN 알고리즘을 단순 예제로 학습하는 것을 넘어, 직접 기상 데이터를 확보하고 머신러닝 모델을 구성하여 일주일간의 날씨를 예측해보고자 한다. 자체 예측과 기상청 예보의 차이가 발생하는 원인도 조사한다.

## 2. 프로젝트에서 학습하고자 하는 것

공공데이터 수집, EDA, 전처리, 특성 공학, KNN의 분류와 회귀, 시계열 검증, 성능 평가를 하나의 흐름으로 학습한다. 라이브러리 사용과 알고리즘 직접 구현을 병행할 계획이다.

## 3. 개발 환경을 구성하는 이유

프로젝트마다 Python 패키지 설치 환경을 분리하고, 실험 코드와 재사용 코드를 구분하며, Markdown과 Git을 활용해 개발 과정과 의사결정의 근거를 기록하고자 한다.

## 4. 환경 구성 계획

Ubuntu/Window11 + VS Code + Python venv + Jupyter Notebook + Git/GitHub를 사용한다. 구체적인 설치 결과와 버전은 아래와 같다.

| 항목 | 실제 확인 결과 |
| --- | --- |
| OS | Ubuntu Linux 24.04 |
| Python | 3.12.3 |
| Git | [Lucy0915/knn-weather-forecast](https://github.com/Lucy0915/knn-weather-forecast.git) |
| 가상환경 및 커널 | [.venv](../../.venv) |
| 패키지 버전 | [reqiurement.lock.txt](../../requirements.lock.txt) |

## 5. 실행 과정 및 결과

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
python -m pip freeze > requirements.lock.txt
```
- 실행완료

---

- 00_environment_check.ipynb 첫번째 블럭 실행

- 실행결과 : 
```
/home/mcea/바탕화면/Lucy/프로젝트/knn-weather-forecast/.venv/bin/python
3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0]
NumPy: 2.5.5
Pandas: 3.1.2
scikit-learn: 1.10.0
Matplotlib: 3.11.2
```

## 6. 시행착오 및 새롭게 학습한 내용

```bash
python -m pip freeze > requirements.lock.txt
```
- 위 코드로 현재 설치된 모든 외부 파이썬 라이브러리들의 버전에 관련된 내용을 한번에 저장할 수 있다는 것을 알았다.

## 7. 다음 단계

- [x] 가상환경 생성 및 의존성 설치
- [x] VS Code 인터프리터 및 Jupyter 커널 확인
- [x] 로컬 Git 초기화 및 원격 저장소 연결
- [ ] 기상 데이터 출처와 제공 형식 조사 `<- 이거 진행 예정`

## 참고 자료

- [프로젝트 기획서](../PROJECT_PLAN.md)
- [GitHub CLI: gh repo create](https://cli.github.com/manual/gh_repo_create)
- [VS Code: Jupyter Notebooks](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
