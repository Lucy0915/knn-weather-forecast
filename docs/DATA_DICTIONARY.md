# Data Dictionary

## 1. Dataset Information

| 항목 | 내용 |
| --- | --- |
| Dataset | 종관기상관측(ASOS) |
| Provider | 기상청 |
| Station | 대전 |
| Station ID | 133 |
| Temporal Resolution | 1 hour |
| Timezone | KST (UTC+09:00) |
| File Format | CSV |
| Encoding | 확인 예정 |
| Collection Date | 직접 기록 |
| Collection Period | 실제 확보 기간 기록 |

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

※ 위 컬럼명은 초기 작성 예시이며 실제 다운로드한 CSV의 헤더와 대조하여 수정한다.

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

## 5. Data Source

- 기상자료개방포털: https://data.kma.go.kr/
- 종관기상관측: https://data.kma.go.kr/data/grnd/selectAsosRltmList.do
- 대전 관측지점 정보: https://data.kma.go.kr/tmeta/stn/selectStnDetail.do?isSelectStn=Y&pgmNo=82&stdStnNo=133

## 6. Revision History

| Date | Description |
| --- | --- |
| 2026-12-16 | 데이터 명세서 초기 구조 작성 |