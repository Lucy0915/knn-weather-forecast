# Study Log — 개발 진도 및 검증 기록

> 기획서([PROJECT_PLAN.md](PROJECT_PLAN.md))는 목표·방법을, 기술 블로그([posts/](posts/))는 학습·개발 과정을, [DATA_DICTIONARY.md](DATA_DICTIONARY.md)는 데이터 구조를 관리한다. 이 문서는 현재 체크포인트, 증거, 미검증 항목, 다음 작업을 관리한다. 학습 설명 전문은 [chatgpt/](chatgpt/)에 보관한다.

## 현재 체크포인트 — 2026-12-17

- Repository: Lucy0915/knn-weather-forecast / main
- 검토 기준: [a88687613b3f43e1209a341efc565805e4bf8d6d](https://github.com/Lucy0915/knn-weather-forecast/commit/a88687613b3f43e1209a341efc565805e4bf8d6d)
- 사용자 커밋: `[read&test] 5섹션 읽고 실행해봄` (16:13:28 KST)
- 직전 GPT 기록: [ac67fe8](https://github.com/Lucy0915/knn-weather-forecast/commit/ac67fe8f98836891e32943c2ebc43986f9d527ed)
- 현재 단계: 01-01 데이터 확보, Notebook 5번 섹션 READ/TEST 성공. 전체 수집 미실행.

| 단계 | READ | TEST/실행 | 근거 및 상태 |
| --- | --- | --- | --- |
| 1. 환경 및 경로 설정 | 완료 | 시험의 선행 셀 정상 실행 기록 | 실행 49~55 |
| 2. API 요청 조건 | 완료 | 시험 경로 통과 | 실행 56 |
| 3. HTTP 및 JSON | 완료 | 정상 경로 통과, 실패 경로 미검증 | 실행 57~58, 62~63 |
| 4. 페이지네이션·원본 보존 | 완료 | 페이지네이션 통과, 저장·캐시 미시험 | 실행 59~60, 62~63 |
| 5. 2일 시험 호출 | 완료 | 시간·일자료 성공 | 실행 61~63 |
| 6. 수집 기간 분할 | 대기 | 미실행 | 다음 시작 위치 |
| 7. 전체 수집 | 대기 | 비활성화 | RUN_FULL_COLLECTION = False |
| 8. 저장 결과 확인 | 대기 | 미실행 | inventory 검증 예정 |
| 9. 학습 기록 및 다음 단계 | 진행 중 | 시험 기록만 반영 | 전체 수집·명세 확정 후 종료 |

## 2026-12-17 — READ 06 / TEST 01 검토

증거: [Notebook 고정 링크](https://github.com/Lucy0915/knn-weather-forecast/blob/a88687613b3f43e1209a341efc565805e4bf8d6d/notebooks/01_data_acquisition.ipynb), 섹션 5. [READ 06 설명](chatgpt/2026-12-17_read_06_01_data_acquisition_trial_calls.md). 사용자의 저장된 실행 결과를 검토했으며 GPT가 API를 재호출한 것은 아니다.

| 검증 항목 | 시간자료 | 일자료 |
| --- | ---: | ---: |
| 관측소 | 133 | 133 |
| 조회 기간 | 2025-12-01~02 | 2025-12-01~02 |
| 실행 번호 | 62 | 63 |
| 완료 시각 KST | 16:10:54.893429 | 16:10:55.231962 |
| requested_page_size / actual_page_size | 10 / 10 | 10 / 10 |
| pages | 5 | 1 |
| api_total / rows / expected_rows | 48 / 48 / 48 | 2 / 2 / 2 |
| difference | 0 | 0 |
| shape | (48, 38) | (2, 62) |
| dtype | object(38) | object(62) |
| Non-Null Count | 각 열 48/48 | 각 열 2/2 |

**판정:** 두 서비스의 2일 메모리 기반 정상 경로 시험 성공. 정상 반환 코드상 HTTP 200, resultCode=00, 페이지 번호·크기·건수 검증, 관측소·기간·중복 검증을 통과한 것으로 판단한다. 시간자료의 정시 검증도 통과하였다. 페이지별 행 수 10+10+10+10+8, 일자료 2는 검증 로직에서 재구성한 값이다. HTTP·JSON 원문 및 개별 페이지 로그는 보존되지 않았다. 재시도 실제 횟수는 알 수 없다.

**READ 평가:** 1~4번 섹션의 소스 변경 없음. 5번 섹션의 날짜 조건과 두 시험 셀을 분리하고 인자·주석·출력 가독성을 개선하였다. READ와 TEST를 하나의 논리적 커밋으로 관리한 방식은 적절하다. 다만 page_size=10 주석은 '페이지당 10행 요청'이 정확하며, 문자열 split 기반 summary 출력은 중첩 구조를 흐릴 수 있어 pprint 또는 json.dumps(indent=2, ensure_ascii=False)를 선택적으로 제안한다. 실행 번호 49~63은 순차 실행과 일치하나 커널 재시작 여부를 입증하지 않는다.

**데이터 품질 관찰:** 모든 열이 non-null이어도 미리보기에 공란이 존재한다. 실제 QC 필드명은 taQcflg 등이며, 시간자료 38개·일자료 62개 필드를 Data Dictionary에 등록했다. 일자료 minTaHrmt=2400, n99Rn 공란과 0.0, iscs 현상 문자열을 관찰하였다. 의미·단위·결측 규칙은 원본 및 공식 명세에서 추가 검증한다. 일별 집계값의 예측 시점 가용성에 유의한다.

## 다음 작업 및 완료 기준

- [x] 시간자료·일자료 2일 API 시험 성공 확인
- [x] 시험 DataFrame 스키마 초안 및 증거 기록
- [ ] 6번 섹션 READ/TEST: month_ranges(), yield, 월별 구간 연속성 및 첫·마지막 구간, 이론상 레코드/호출 수 확인
- [ ] 공공데이터포털 서비스별 승인 상태 및 호출 한도 확인 (실제 API 접근 성공과 별개)
- [ ] 한 달만 folder 지정하여 두 서비스의 JSON, CSV, metadata 생성 및 행 수 검증
- [ ] 같은 조건 재실행으로 캐시 재사용 확인; 필요시 오프라인 fetch 주입 테스트로 실패 경로 확인
- [ ] 승인 한도와 저장 검증을 확인한 뒤에만 전체 수집 활성화
- [ ] 전체 수집 inventory: 완료 월/서비스 수, 실제 범위, 누락 시각·행 수 차이, 파일 크기, 장기 스키마 확인
- [ ] 데이터 명세와 개발 기록 확정 후 01-02 EDA 및 전처리 진입

다음 Start Point: `START_DATE = date(2015, 1, 1)` (notebooks/01_data_acquisition.ipynb, 섹션 6). 전체 수집 활성화 및 기존 Notebook 수정은 이번 문서 커밋의 범위에 포함하지 않는다.

## 기록 관리

- 체크포인트마다 검토한 코드 커밋 SHA, 확인된 실제 출력, 미검증 사항, 다음 시작 위치를 갱신한다.
- 과거 체크포인트는 삭제하지 않고 날짜별 이력으로 유지한다.
- 학습 설명은 [GPT-docs], 개발 현황·검증 결과·메타 문서 정비는 [GIT-docs]로 구분한다.
- 인증키·원본 요청 URL 등 민감정보는 기록하지 않는다. 실제 시험 접근 성공과 계정별 승인·호출 한도 확인을 구분한다.
