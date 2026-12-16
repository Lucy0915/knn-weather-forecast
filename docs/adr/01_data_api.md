# ADR-NNN: 의사결정 제목

- 작성일: 2026-12-16
- 상태: 채택됨

## Context / 전후 사정

> 기상 관측 데이터의 수집 방식을 [CSV 직접 다운로드, OpenAPI, 웹크롤링] 3가지 방식 중 1가지를 선정할 필요가 있었다.

## Alternatives / 대안

## Decision / 결정

> 나는 매번 기상청 홈페이지에서 큰 용량의 CSV 파일을 매 PC마다 다운받는 것은 비효율적이라고 판단, 또한 학원-집 pc로 이동하면서 작성해야함을 근거로 API방식을 채택하기로함.

## Consequences / 결과

> 이에 현재는 일단 GPT로 채택요청 후 01_data_acquisition.ipynb를 생성완료함, 코드 시도 예정임.

## Evidence / References / 검증 및 참고 문서

- [01_data_acquisition.md](../../docs/posts/01_data_acquisition.md)
- [01_data_acquisition.ipynb](../../notebooks/01_data_acquisition.ipynb)
