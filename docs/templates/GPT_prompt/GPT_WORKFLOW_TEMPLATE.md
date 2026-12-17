# GPT 작업 모드 공통 프로토콜 및 템플릿 인덱스

- 버전: v1.0 (초안)
- 작성일: 2026-12-17
- 분석 기준: [1c996f7e7859e1f7e95b632d7f79702d16d80de5](https://github.com/Lucy0915/knn-weather-forecast/commit/1c996f7e7859e1f7e95b632d7f79702d16d80de5) / main
- 대상: Project 01 — KNN Weather Forecast. 향후 ML/DL 프로젝트에서는 repository·branch·학습 목표를 교체하여 재사용한다.

## 1. 목적 및 근거

기존 READ 방식처럼 반복적인 개발 행동을 명시적인 작업 모드로 정의한다. GPT에게 요구하는 행동과 Git에 실제 반영된 변경 유형을 구분한다. 프로젝트의 목표는 결과물 생성만이 아니라 사용자가 직접 원리·코드·데이터 흐름을 이해하고 실행·검증하며 근거를 기록하는 것이다.

기준 커밋까지 32개 커밋 이력 및 AGENTS.md, README, GPT_READ_TEMPLATE.md, GPT_READ_NOTE_TEMPLATE.md, POST_TEMPLATE.md, ADR_TEMPLATE.md, STUDY_LOG.md, 환경 구성 기록과 API ADR을 참고하였다. 최신 tidy 두 커밋은 시험 셀·출력 및 문서 표현을 변경했다. 아래 분류는 현시점의 운영 초안이며 과거 커밋을 재작성하지 않는다.

| 실제 근거 | 행동 | 대응 모드 |
|---|---|---|
| bd6890d [reset], 3d32313·fe14126 [setup] | 초기 구조·환경 구성 및 기록 | setup |
| 7fbb1cf·c6b8276 [docs], 522fcf7 [write] | 기획·API 선택·ADR·Notebook 작성 | plan → feat |
| eebd970, 0bd4c89 [read] | 코드 해석·주석 작성 | read |
| 89c7e6f [docx-fix] | Markdown 기술 내용 정정 | docs |
| df0f8c6, 6c4ca5e [refactor] | 보안·구조 개선 | refactor |
| 068b929 [read&docs] | 학습과 프롬프트 개선 | read → docs |
| a886876 [read&test] | 읽기 및 실제 API 시험 | read → test |
| 3b75cd7 [GIT-docs] | 검토·스키마·진도 기록 | review → checkpoint; data/docs |
| 8ddce8a·1c996f7 [tidy] | 표현·출력 정리 | tidy |
| PROJECT_PLAN의 모델 계획 | 모델 학습·실험 (미수행) | experiment |

## 2. 모드 선택

| 모드 | 템플릿 | 현재 근거 |
|---|---|---|
| read | [GPT_READ_TEMPLATE.md](GPT_READ_TEMPLATE.md) | 기존 운영, 변경 없음 |
| plan | [GPT_PLAN_TEMPLATE.md](GPT_PLAN_TEMPLATE.md) | 실제 사용 (기획, API 선정 및 ADR) |
| setup | [GPT_SETUP_TEMPLATE.md](GPT_SETUP_TEMPLATE.md) | 실제 사용 (setup) |
| feat | [GPT_FEAT_TEMPLATE.md](GPT_FEAT_TEMPLATE.md) | 실제 행동 확인 (과거 write; feat 표준화) |
| fix | [GPT_FIX_TEMPLATE.md](GPT_FIX_TEMPLATE.md) | 실제 진단 행동 확인 (인증 환경·문서 오류); 일반 코드 fix는 초기 규격 |
| refactor | [GPT_REFACTOR_TEMPLATE.md](GPT_REFACTOR_TEMPLATE.md) | 실제 사용 |
| tidy | [GPT_TIDY_TEMPLATE.md](GPT_TIDY_TEMPLATE.md) | 실제 사용 |
| test | [GPT_TEST_TEMPLATE.md](GPT_TEST_TEMPLATE.md) | 실제 사용 |
| data | [GPT_DATA_TEMPLATE.md](GPT_DATA_TEMPLATE.md) | 실제 행동 확인 (ASOS 수집·스키마); 전처리는 예정 |
| experiment | [GPT_EXPERIMENT_TEMPLATE.md](GPT_EXPERIMENT_TEMPLATE.md) | 향후 사용 예정 (모델 학습·실험 미수행) |
| review | [GPT_REVIEW_TEMPLATE.md](GPT_REVIEW_TEMPLATE.md) | 실제 사용 (사용자 커밋 검토) |
| docs | [GPT_DOCS_TEMPLATE.md](GPT_DOCS_TEMPLATE.md) | 실제 사용 |
| checkpoint | [GPT_CHECKPOINT_TEMPLATE.md](GPT_CHECKPOINT_TEMPLATE.md) | 실제 사용 |

- plan에는 research, ADR 기획 포함; setup은 chore 성격의 환경 설정 포함; feat는 이전 write에 대응한다.
- docs는 문서 내용 작성, review는 코드/결과 평가, checkpoint는 프로젝트 상태를 통합 관리한다.
- tidy는 의미·동작 유지의 표현 정리, refactor는 구조 변경, fix는 결함 해결이다.
- data는 데이터 자체의 수집·품질·변환 검증, test는 정의한 동작/기대값 검증, experiment는 모델 가설·성능 비교이다.
- experiment 및 아직 수행되지 않은 세부 절차는 향후 사용할 초안이다. 실행한 사실을 뜻하지 않는다.

## 3. 모든 작업의 공통 규칙

1. GitHub 연동으로 최신 main SHA, 커밋 메시지·변경 내역, AGENTS.md, 해당 모드 템플릿, 대상 코드와 관련 문서·의존 파일을 확인한다. 이전 대화보다 실제 최신 코드를 우선한다. 연결 실패 시 공개/Raw 접근을 시도하고 미조회 범위를 명시한다.
2. 기존 학습 진도는 STUDY_LOG.md 및 관련 기록을 확인한다. Notebook은 Markdown·코드·실행 결과를 함께 읽는다. 과거 내용과 새 변경을 구분하고 이미 학습한 기본 문법을 불필요하게 반복하지 않는다.
3. 작업 단위의 목표, 입력·출력, 범위·완료 기준을 정한다. End Point가 자동이면 논리적으로 완결되는 범위를 선정한다. 설명 기본값은 standard + fast이며 READ의 정의를 그대로 따른다. 다른 모드에서는 필요한 경우에만 적용한다.
4. 사용자의 직접 학습을 우선한다. 설계·수학·데이터 흐름을 먼저 설명하고 구현·검증 절차를 분리한다. 오류·필수 수정과 선택 개선을 구분한다.
5. 사실(실제 저장 출력·실행), 코드로부터의 추론, 가상 예시, 계획/미검증을 명시한다. 로컬 실행이나 외부 API를 실제 수행할 수 없다면 사용자에게 필요한 명령·안전한 출력과 판정 기준을 안내한다.
6. 기본 권한은 조회·설명·제안이다. 지정 파일 변경, Git Commit/Push/Merge, 외부 API 호출·데이터 저장, 삭제·이동·강제 reset 등은 사용자가 명시적으로 허용한 범위에서만 한다. 모드 이름만으로 쓰기 권한을 부여하지 않는다. 기존 READ 템플릿의 기록/커밋 역시 사용자가 해당 저장·커밋을 명시적으로 요청한 경우에 적용한다.
7. .env, 키·토큰, 인증정보 포함 URL, 민감한 원본 로그를 공개하지 않는다. 데이터·모델의 Git 제외 정책을 유지하고 외부 호출 승인/한도와 저장 부작용을 확인한다.
8. 작업 종료 시 참조 파일·기준 SHA, 변경 사항, 실행/검증 여부, 남은 문제, 다음 모드 및 시작 위치를 보고한다. 승인된 커밋은 원격 HEAD와 변경 파일을 다시 확인한다.

## 4. 실제 사용 방법

### 공통 요청 양식

```text
[<mode> / Project 01 — KNN Weather Forecast]
Repository: Lucy0915/knn-weather-forecast
Branch: main
기준 커밋: 최신 (이전 검토 SHA: 선택)
대상 파일 / 위치:
작업 목표:
Start Point / End Point: 필요한 경우, 종료는 자동 가능
설명 깊이 / 학습 진도: standard / fast
실행 결과 / 제약:
작업 권한: 조회·제안만 (변경·실행 허용 범위 명시)
기록 및 커밋: 없음 (원할 경우 경로/접두사 명시)

AGENTS.md, 공통 프로토콜 및 해당 GPT_<MODE>_TEMPLATE.md를 확인한다.
```

Repository/Branch가 대화에서 이미 특정되어 있고 목표가 충분하면 짧은 형태로 요청해도 된다. 모드별 개별 양식은 링크한 템플릿의 '실제 반복 사용 시 간결한 프롬프트'를 복사한다.

### 복합 모드 및 전환

| 모드 흐름 | 동작 및 전환 조건 |
|---|---|
| plan → feat | 설계·선택 근거 확정 후 지정 구현 범위로 진입 |
| feat → read → test | 구현 원리 확인 후 기대 결과와 실제 실행 비교 |
| read → test | 같은 Notebook 섹션을 학습 후 시험; 실패 시 fix |
| test → fix → test | 증상 재현·최소 수정 후 동일 조건 재검증 |
| review → tidy/refactor | 평가 후 사용자가 허용한 개선만 적용하고 회귀 확인 |
| data → experiment | 품질/분할/누수 방지 확인 후 학습 및 비교 |
| review → checkpoint | 결과 평가 후 관리 문서 정비, 코드 수정 없음 |

화살표는 작업 순서, &는 하나의 요청에서 함께 수행할 논리적 작업을 의미한다. 이전 단계의 필수 검증이 실패하면 후속 단계는 중단하거나 진단으로 전환한다. 예를 들어 read → test가 성공해도 전체 API 수집을 자동으로 활성화하지 않는다. test를 요청해도 실제 실행 권한 또는 환경이 없으면 안내와 결과 검토까지 수행한다.

## 5. Git 및 기록 체계

| 접두사 | 실제 변경 내용 |
|---|---|
| [read] / [read&test] / [read&docs] | 사용자의 코드 학습·시험·기록 단위 |
| [setup] / [chore] | 환경·의존성 구성 |
| [feat] | 신규 기능 (과거 [write]) |
| [fix] | 오류 수정 |
| [refactor] | 구조 개선 |
| [tidy] | 의미 유지의 표현 정리 |
| [test] | 테스트 코드·실행 기록 |
| [data] / [experiment] | 데이터 처리 / 모델 실험 |
| [docs] | 일반 기술 문서 |
| [GPT-docs] | GPT 학습 설명 및 기록 |
| [GPT-prompts] | GPT 작업 프롬프트 및 공통 프로토콜 정비 |
| [GIT-docs] | 개발 상태·검증·관리 문서 정비 |

위 [GPT-prompts]와 모드 분리는 이번 초안의 제안이다. 과거 [reset], [write], [docx-fix] 등을 변경하거나 강제 통일하지 않는다. 하나의 논리적 변경에 복합 접두사를 사용할 수 있지만 변경 목적이 다르면 커밋을 분리한다. 접두사는 주체·변경 목적을 표현하며 성공 여부의 증거는 실행 기록이다.

- README: 개요·현재 상태 / PROJECT_PLAN: 목표·설계 / STUDY_LOG: 체크포인트·진도·다음 작업
- DATA_DICTIONARY: 실제 관측 스키마·의미·품질 / posts: 개발 과정 / adr: 설계 결정 근거
- chatgpt: GPT 학습 설명 전문 / templates: 요청 프로토콜 및 문서 출력 양식
- GPT_READ_TEMPLATE.md 및 GPT_READ_NOTE_TEMPLATE.md는 기존 규격을 유지한다.

## 6. 적용 예시 — 현재 프로젝트

다음 작업은 STUDY_LOG의 6번 섹션 read → test이다. month_ranges의 원리와 월별 구간을 이해하고 실행 결과를 확인한 뒤, 별도 test/data 요청으로 한 달 저장·캐시 검증을 수행한다. 승인·호출 한도와 저장 검증 전에는 RUN_FULL_COLLECTION = False를 유지한다. 현재 작업은 프로토콜 작성일 뿐 해당 시험을 실행한 것이 아니다.

실제 프롬프트 사용 후 과도하거나 불필요한 항목을 발견하면 docs 모드로 개선한다. 새로운 프로젝트에서도 공통 규칙은 유지하되 분야별 검증 기준은 해당 프로젝트에서 별도로 지정한다.
