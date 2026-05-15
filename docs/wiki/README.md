# Accura 제품공통 LLM Wiki

이 위키는 Accura 제품군에 공통으로 적용되는 기능/계측 개념을 테스트 커버리지와 테스트케이스 생성에 사용할 수 있도록 정리한다.

현재 기준 문서는 다음이다.

- `docs/제품공통/Accura_제품_공용기능.docx`

## 범위

현재 공통 Wiki의 우선 범위는 계측 기능이다.

- 전압/전류 샘플링
- Cycle / Frame / Aggregation 계측 구조
- 전압 RMS 계측 데이터
- 전압 결선방식에 따른 RMS 데이터 산출
- PT 환산과 RMS 값 영향
- 표시/통신 제공 여부

제품별 수치, 화면명, 설정명, 허용오차, 상세 스펙은 제품별 Wiki 또는 제품별 TC에서 정의한다.

## 문서 구조

- [전압 RMS 공통 Wiki](./common/meter/voltage-rms.md)
- [전류 RMS 공통 Wiki](./common/meter/current-rms.md)
- [계측 화면 공통 구조](./common/meter/meter-screen-map.md)
- [Accura 2700M/D 제품 Wiki](./products/a2700m-d/README.md)
- [Coverage Model Index](./testing/coverage-model-index.md)
- [FS1 전압 RMS 커버리지](./testing/fs1-voltage-rms-coverage.md)
- [FS2 전류 RMS 커버리지](./testing/fs2-current-rms-coverage.md)

## 작성 원칙

- 공통 Wiki에는 제품명에 묶인 화면 경로와 수치를 넣지 않는다.
- 제품별 스펙값은 `제품 상세 스펙` 또는 제품별 Wiki에서 관리한다.
- Coverage는 “무엇을 검증해야 하는가”를 정의한다.
- TC는 특정 제품, 장비, 입력값, 절차, 판정 기준을 정의한다.
- EVENT로 인해 생성되는 RMS Trend/파형/이벤트 분석은 EVENT 커버리지로 분리한다.
