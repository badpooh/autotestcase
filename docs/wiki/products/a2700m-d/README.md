# Accura 2700M/D 제품 Wiki

Source: `docs/A2700/Accura_2700M_D_제품기능.docx`

## 목적

Accura 2700M/D의 제품 기능을 공통 Accura Wiki와 테스트 커버리지/테스트케이스 생성에 연결할 수 있도록 제품별 정보로 정리한다.

공통 Wiki가 계측 원리와 공통 검증 관점을 정의한다면, 이 제품 Wiki는 A2700M/D에서 실제로 적용되는 제품 역할, 계측 범위, 설정 항목, 화면 경로, 이벤트/유지보수 경로를 정의한다.

## 문서 구조

- [제품 개요](./overview.md)
- [계측 기능](./metering.md)
- [화면 구조](./screen-map.md)
- [설정/유지보수/이벤트](./settings-maintenance-event.md)

## 공통 Wiki 연결

- 전압 RMS 공통 Wiki: `docs/wiki/common/meter/voltage-rms.md`
- 전류 RMS 공통 Wiki: `docs/wiki/common/meter/current-rms.md`
- 계측 화면 공통 구조: `docs/wiki/common/meter/meter-screen-map.md`
- FS1 전압 커버리지: `docs/wiki/testing/fs1-voltage-rms-coverage.md`
- FS2 전류 커버리지: `docs/wiki/testing/fs2-current-rms-coverage.md`

## 작성 기준

- 제품별 수치와 경로는 이 문서군에 둔다.
- 공통 계측 원리와 공통 커버리지 목적은 공통 Wiki를 참조한다.
- EVENT로 발생하는 RMS Trend, 이벤트 파형, Dip/Swell 기록은 EVENT 영역으로 분리한다.
- TC 작성 시 이 Wiki의 제품별 값과 공통 Coverage ID를 함께 사용한다.
