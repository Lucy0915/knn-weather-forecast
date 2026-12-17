# Data Dictionary

## 1. Dataset Information

| 항목 | 내용 |
| --- | --- |
| Dataset | 종관기상관측(ASOS) |
| Provider | 기상청 |
| Station | 대전 |
| Station ID | 133 |
| Temporal Resolution | 시간자료 1 hour / 일자료 1 day |
| Timezone | KST (UTC+09:00) |
| File Format | API JSON → DataFrame → CSV 추출본 (저장 시험 전) |
| Encoding | CSV UTF-8 (코드 설정, 실파일 검증 전) |
| Collection Date | 시험 완료 2026-12-17 16:10 KST |
| Collection Period | 시험 2025-12-01~02; 전체 예정 2015-01-01~2026-12-15 |

## 2. Column Definitions

| 원본 컬럼명 | 영문 변수명 후보 | 의미 | 단위 | 자료형 | 비고 |
| --- | --- | --- | --- | --- | --- |
| 지점 | station_id | 관측소 식별 번호 | - | 확인 예정 | 133 |
| 일시 | datetime | 관측 시각 | KST | 확인 예정 | 시간 단위 |
| 기온(°C) | temperature | 대기의 온도 | °C | 확인 예정 | 주요 예측 대상 |
| 강수량(mm) | precipitation | 관측 구간의 강수량 | mm | 확인 예정 | 겨울철 제공 주기 확인 필요 |
| 습도(%) | humidity | 상대습도 | % | 확인 예정 | 주요 예측 대상 |
| 풍속(m/s) | wind_speed | 바람의 속도 | m/s | 확인 예정 | |
| 풍향(16방위) | wind_direction | 바람이 불어오는 방향 | 원본 명세 확인 | 확인 예정 | 인코딩 방식 검토 필요 |

※ 위 컬럼명은 초기 작성 예시로 보존한다. 실제 API 필드와의 대응은 아래 2.1을 참고한다. 전체 기간의 원본 JSON·CSV는 아직 검증하지 않았다.

### 2.1. 실제 시험 응답 스키마 (잠정)

근거: [Notebook 실행 결과](https://github.com/Lucy0915/knn-weather-forecast/blob/a88687613b3f43e1209a341efc565805e4bf8d6d/notebooks/01_data_acquisition.ipynb), 섹션 5, 실행 번호 62·63. 시간자료 `(48, 38)`, 일자료 `(2, 62)`이며 모든 열의 DataFrame dtype은 `object`이다. 아래 의미와 단위는 기존 프로젝트 명세 기반의 주요 후보 매핑이며 상세 공식 명세와 장기 자료에 대해 추가 확인한다.

| 자료 | 실제 API 키 | 후보 의미 / 단위 | 비고 |
| --- | --- | --- | --- |
| 공통 | `stnId`, `stnNm`, `tm` | 관측소 번호·명칭·관측시각/일자 | 식별자·시간축; 원본 유지 |
| 시간 | `ta`, `hm`, `rn` | 기온(°C), 상대습도(%), 강수량(mm) | `rn` 공란 관찰 |
| 시간 | `ws`, `wd`, `pa`, `ps` | 풍속(m/s), 풍향(원본 부호 확인), 현지·해면기압(hPa) | 풍향의 순환성 및 QC 검토 |
| 시간 | `td`, `pv`, `ss`, `icsr`, `dc10Tca` | 이슬점, 수증기압, 일조, 일사, 전운량 | 단위·제공 주기 검토 |
| 시간 | `taQcflg`, `rnQcflg`, `hmQcflg` 등 | 관측 요소별 QC | 실제 대소문자 유지; 공란 의미 확인 |
| 시간 | `rnum` | 반환 순번 | 모델 특성으로 사용하지 않는 방향 검토 |
| 일 | `avgTa`, `minTa`, `maxTa`, `avgRhm` | 일평균·최저·최고기온(°C), 평균습도(%) | 집계 시점 고려 |
| 일 | `sumRn`, `n99Rn` | 일강수량, 9~9시 강수량 후보(mm) | 집계 구간·공란·0.0 구분 확인 |
| 일 | `minTaHrmt`, `maxTaHrmt` 등 | 극값 발생 시각 | 실제 `2400` 확인, 공식 시각 규칙 검토 |
| 일 | `iscs` | 기상현상 기록 | 문자열 기호 의미 확인 |

### 2.2. 관측된 전체 필드 목록 (info 출력 순서)

**시간자료 — 38개**

```text
tm, rnum, stnId, stnNm, ta, taQcflg, rn, rnQcflg, ws, wsQcflg,
wd, wdQcflg, hm, hmQcflg, pv, td, pa, paQcflg, ps, psQcflg,
ss, ssQcflg, icsr, dsnw, hr3Fhsc, dc10Tca, dc10LmcsCa, clfmAbbrCd,
lcsCh, vs, gndSttCd, dmstMtphNo, ts, tsQcflg, m005Te, m01Te, m02Te, m03Te
```

**일자료 — 62개**

```text
stnId, stnNm, tm, avgTa, minTa, minTaHrmt, maxTa, maxTaHrmt,
mi10MaxRn, mi10MaxRnHrmt, hr1MaxRn, hr1MaxRnHrmt, sumRnDur, sumRn,
maxInsWs, maxInsWsWd, maxInsWsHrmt, maxWs, maxWsWd, maxWsHrmt,
avgWs, hr24SumRws, maxWd, avgTd, minRhm, minRhmHrmt, avgRhm, avgPv,
avgPa, maxPs, maxPsHrmt, minPs, minPsHrmt, avgPs, ssDur, sumSsHr,
hr1MaxIcsrHrmt, hr1MaxIcsr, sumGsr, ddMefs, ddMefsHrmt, ddMes,
ddMesHrmt, sumDpthFhsc, avgTca, avgLmac, avgTs, minTg, avgCm5Te,
avgCm10Te, avgCm20Te, avgCm30Te, avgM05Te, avgM10Te, avgM15Te,
avgM30Te, avgM50Te, sumLrgEv, sumSmlEv, n99Rn, iscs, sumFogDur
```

두 목록은 2일 시험에서 관측된 스키마이며 장기간 모든 페이지의 스키마가 동일하다는 보장은 없다. `object`는 DataFrame dtype이지 모든 원본 값의 Python 자료형이 문자열이라는 증거는 아니다.

## 3. Quality Control Flags

| Flag | Meaning |
| --- | --- |
| 0 | 정상 |
| 1 | 오류 |
| 9 | 결측 |

## 4. Known Data Constraints

- 겨울철 강수량 제공 주기 차이
- 기상 요소별 관측 및 제공 주기 차이
- 관측 누락 및 결측값 발생 가능성
- 데이터별 자료형과 문자 인코딩 확인 필요
- 관측소 이전 및 관측 환경 변화 여부 조사 필요
- 시험 `info()`의 Non-Null Count는 모든 열에서 100%이나 표시상 공란 존재. 빈 문자열·공백·null 및 QC 표기를 원본에서 구분해야 한다.
- 일자료 집계값은 예측 시점에 가용했던 값만 입력에 사용하여 시간 누수를 방지한다.
- `2400` 시각, 강수량의 0.0과 공란을 임의 변환하지 않는다.

## 5. Data Source

- 기상자료개방포털: https://data.kma.go.kr/
- 종관기상관측: https://data.kma.go.kr/data/grnd/selectAsosRltmList.do
- 대전 관측지점 정보: https://data.kma.go.kr/tmeta/stn/selectStnDetail.do?isSelectStn=Y&pgmNo=82&stdStnNo=133

## 6. Revision History

| Date | Description |
| --- | --- |
| 2026-12-16 | 데이터 명세서 초기 구조 작성 |
| 2026-12-17 | ASOS 2일 시험 관측 스키마 38/62개, dtype 및 주요 제약 추가 (잠정) |