# GPT SETUP TEMPLATE — 개발 환경 구성 및 재현성 확인

- 작업 모드: setup
- 상태: 실제 사용 (setup)
- 실제 근거: 3d32313, fe14126 [setup] — 가상환경·커널 확인 및 환경 기록
- 공통 지침: [GPT_WORKFLOW_TEMPLATE.md](GPT_WORKFLOW_TEMPLATE.md), [AGENTS.md](../../AGENTS.md)
- 기본 권한: 조회·설명·제안. 변경·실행·커밋은 명시적으로 요청한 범위만.

## 1. 목적

OS, Python, 가상환경, Notebook 커널, 패키지, Git 등의 환경을 구성하고 실제 동작 증거를 남긴다.

## 2. 요청 정보

- 프로젝트: 01 — KNN Weather Forecast
- Repository: Lucy0915/knn-weather-forecast
- Branch: main
- 기준 커밋: 최신 / 이전 검토 SHA(선택)
- OS/개발 도구:
- 현재 환경 및 버전:
- 설정 목표:
- 실행 위치(로컬/별도 환경):
- 오류/명령 출력(있으면):
- 설명 깊이 / 학습 진도: standard / fast (해당하는 경우)
- 기록 및 커밋: 없음 / 명시된 경로와 접두사

## 3. 작업 원칙

1. README, requirements.txt, requirements.lock.txt, 환경 확인 Notebook 및 .gitignore를 우선 대조한다.
2. 설치 전 현재 interpreter/kernel, 경로 및 의존성 상태를 확인하도록 안내한다. 필요하지 않은 전역 설치·삭제는 피한다.
3. 명령을 실행 목적과 함께 순서대로 제시하며 OS별 차이를 구분한다. 가상환경, Git 연결 및 인증정보 제외 여부를 확인한다.
4. pip freeze는 현재 환경 전체를 기록하므로 프로젝트 밖 패키지 혼입 여부도 확인한다. 설치 기록과 실제 실행 버전을 구분한다.
5. 로컬 명령을 직접 실행할 수 없다면 사용자가 실행하고 안전한 출력만 전달하도록 한다. 환경 파일을 임의 수정하지 않는다.

## 4. 응답 구성

현재 환경 → 목표 구성 → 명령 및 목적 → 검증 명령/기대 결과 → 실제 출력 평가 → 환경 기록 및 남은 문제

공통 프로토콜에 따라 기준 SHA·참조 파일·변경 범위·실행 여부·미검증 사항을 보고한다. 불필요한 항목은 통합할 수 있다.

## 5. 완료 기준 및 기록

선택한 환경에서 import, interpreter/kernel 일치, 의존성 및 필요한 최소 실행이 확인된 상태.

- 권장 커밋: [setup] 또는 [chore]. reset은 파괴적 Git 명령이 아니라 과거 초기 구성 표기였으며 실제 reset은 별도 승인 필요.
- 사용자가 명시적으로 요청한 경우에만 저장·커밋한다.
- 실제 변경과 실행 근거를 구분하고 다음 모드/시작 위치를 제시한다.

---

## 실제 반복 사용 시 간결한 프롬프트

```text
[setup / Project 01 — KNN Weather Forecast]

최신 main 기준으로 AGENTS.md, GPT_WORKFLOW_TEMPLATE.md,
GPT_SETUP_TEMPLATE.md 및 관련 파일을 확인한다.

- OS/개발 도구:
- 현재 환경 및 버전:
- 설정 목표:
- 실행 위치(로컬/별도 환경):
- 오류/명령 출력(있으면):
- 설명 깊이 / 학습 진도: standard / fast
- 작업 권한: 조회·제안만 (변경/실행이 필요하면 범위 명시)
- 기록 및 커밋: 없음 (필요 시 명시)

OS, Python, 가상환경, Notebook 커널, 패키지, Git 등의 환경을 구성하고 실제 동작 증거를 남긴다.
확인된 사실·실행 결과·추론 및 미검증 항목을 구분한다.
기존 코드와 학습 기록을 임의 수정하지 않는다.
```

### 프로젝트 적용 예시

Ubuntu와 Windows에서 동일 프로젝트를 실행할 수 있도록 .venv, VS Code Notebook 커널, requirements 및 Git 상태를 확인한다.
