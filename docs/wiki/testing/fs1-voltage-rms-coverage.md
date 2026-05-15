# FS1 전압 RMS 계측 데이터 품질 커버리지

테스트모델_ID: FS1
테스트모델명: 전압 RMS 계측 데이터 품질
대상 제품: 공통
기능영역: METER
기능: Measurement
세부기능: Voltage RMS

## 목적

전압 RMS 데이터를 결선방식, 입력범위, PT 설정 등 RMS 값에 영향을 주는 조건에 따라 올바르게 산출하고, 전 제품이 해당 데이터를 필요한 계측/표시 경로에서 올바르게 제공하는지 검증한다.

## 명세/Wiki 근거

- Raw Source: `docs/제품공통/Accura_제품_공용기능.docx`
- Wiki Source:
  - `docs/wiki/common/meter/voltage-rms.md`
- Spec Path:
  - Common > Meter > Voltage RMS
  - Common > Meter > Voltage Wiring Mode
  - Common > Meter > PT Conversion
  - Common > Meter > Minimum Measured Voltage

## Raw Source Evidence

- 공통 전압 터미널블록 정밀도 보장 범위:
  - Direct L-N: 제품 상세 스펙
  - Direct L-L: 제품 상세 스펙
- 공통 전압 최소 계측:
  - Direct L-N: 제품 상세 스펙
- 계측 기능:
  - 삼상3선 및 삼상4선 결선 지원
  - 계측범위보다 큰 전압은 외부 PT 사용
  - 전압 샘플링: 512 samples/cycle
  - 60Hz에서는 12 cycles, 50Hz에서는 10 cycles로 0.2초 frame 생성
  - 0.2초 frame 데이터 기반 aggregation 제공
  - 전압 RMS 데이터 제공

## Wiki Evidence

- `common/meter/voltage-rms.md`
  - 전압은 AAF와 ADC를 거쳐 FFT 기반 계측 데이터로 가공된다.
  - 전압 RMS 데이터는 cycle/frame/aggregation 구조를 통해 제공된다.
  - 삼상4선은 상전압/선간전압 RMS를 다루며, 삼상3선은 선간전압 RMS가 주요 데이터가 된다.
  - PT Primary/Secondary 설정은 전압 RMS 환산에 영향을 준다.
  - UI 표시/판독 경로는 제품별로 달라질 수 있으므로 관련 커버리지의 하위 항목으로 둔다.

## 커버리지 구조

- 이 문서에서 실제 관리하는 커버리지는 단일 테이블의 row 단위이다.
- 커버리지 항목명은 `상위 검증 맥락 - 세부 검증 항목` 형식으로 작성한다.
- TC는 필요한 커버리지 row와 관계형으로 연결한다.

## 커버리지

| ID | 유형 | 커버리지 항목명 | 커버리지 목적 | Risk | 관련 TC | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| ACCURA-FS1-I001-REQ001 | REQ | RMS 선간전압 정밀도 보장 범위 - RMS 선간전압 최소 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 최소 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | FS1-TC001 | Draft |
| ACCURA-FS1-I001-REQ002 | REQ | RMS 선간전압 정밀도 보장 범위 - RMS 선간전압 중간 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 대표 중간 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | TBD | Draft |
| ACCURA-FS1-I001-REQ003 | REQ | RMS 선간전압 정밀도 보장 범위 - RMS 선간전압 최대 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 최대 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | TBD | Draft |
| ACCURA-FS1-I001-UI001 | UI | RMS 선간전압 정밀도 보장 범위 - 선간전압 정밀도 검증값 판독 가능 | 제품별 정밀도 검증에 필요한 VLL RMS 계측값을 화면 또는 데이터 조회 경로에서 판독할 수 있는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I002-REQ001 | REQ | RMS 상전압 정밀도 보장 범위 - RMS 상전압 최소 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 최소 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | TBD | Draft |
| ACCURA-FS1-I002-REQ002 | REQ | RMS 상전압 정밀도 보장 범위 - RMS 상전압 중간 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 대표 중간 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | TBD | Draft |
| ACCURA-FS1-I002-REQ003 | REQ | RMS 상전압 정밀도 보장 범위 - RMS 상전압 최대 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 최대 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | TBD | Draft |
| ACCURA-FS1-I002-UI001 | UI | RMS 상전압 정밀도 보장 범위 - 상전압 정밀도 검증값 판독 가능 | 제품별 정밀도 검증에 필요한 VLN RMS 계측값을 화면 또는 데이터 조회 경로에서 판독할 수 있는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-DATA001 | DATA | 결선방식별 전압 RMS 데이터 산출 - 3P4W 선간전압 RMS 데이터 산출 | 제품별 3P4W 결선에서 VLL RMS 데이터가 산출되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-DATA002 | DATA | 결선방식별 전압 RMS 데이터 산출 - 3P4W 상전압 RMS 데이터 산출 | 제품별 3P4W 결선에서 VLN RMS 데이터가 산출되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-DATA003 | DATA | 결선방식별 전압 RMS 데이터 산출 - 3P3W 선간전압 RMS 데이터 산출 | 제품별 3P3W 결선에서 VLL RMS 데이터가 산출되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-UI001 | UI | 결선방식별 전압 RMS 데이터 산출 - 3P4W 선간전압 표시 | 제품별 표시 경로에서 3P4W VLL RMS 데이터가 표시되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-UI002 | UI | 결선방식별 전압 RMS 데이터 산출 - 3P4W 상전압 표시 | 제품별 표시 경로에서 3P4W VLN RMS 데이터가 표시되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-UI003 | UI | 결선방식별 전압 RMS 데이터 산출 - 3P3W 선간전압 표시 | 제품별 표시 경로에서 3P3W VLL RMS 데이터가 표시되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I003-UI004 | UI | 결선방식별 전압 RMS 데이터 산출 - 3P3W 상전압 표시 정책 | 제품별 표시 경로에서 3P3W VLN RMS 데이터가 표시되는지 확인 | Medium | TBD | Needs Review |
| ACCURA-FS1-I004-CALC001 | CALC | 전압 RMS 평균값 계산 - 상전압 평균값 계산 | 제품별 VLN 평균값이 개별 상전압 값 기반으로 계산되는지 확인 | Medium | TBD | Draft |
| ACCURA-FS1-I004-CALC002 | CALC | 전압 RMS 평균값 계산 - 선간전압 평균값 계산 | 제품별 VLL 평균값이 개별 선간전압 값 기반으로 계산되는지 확인 | Medium | TBD | Draft |
| ACCURA-FS1-I004-UI001 | UI | 전압 RMS 평균값 계산 - 전압 평균값 표시 | 제품별 표시 경로에서 전압 평균값이 표시되는지 확인 | Medium | TBD | Needs Review |
| ACCURA-FS1-I005-SET001 | SETTING | PT Primary/Secondary 설정 환산 - PT Primary Voltage 설정 반영 | 제품별 PT Primary 설정값이 전압 RMS 환산에 반영되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I005-SET002 | SETTING | PT Primary/Secondary 설정 환산 - PT Secondary Voltage 설정 반영 | 제품별 PT Secondary 설정값이 전압 RMS 환산에 반영되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I005-UI001 | UI | PT Primary/Secondary 설정 환산 - PT 환산 전압값 표시 | 제품별 PT 비율이 반영된 RMS 전압값이 표시되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I005-UI002 | UI | PT Primary/Secondary 설정 환산 - PT 환산 전압 단위 자동 변경 | 제품별 PT 환산 전압 크기에 따라 표시 단위가 자동 변경되는지 확인 | Medium | TBD | Draft |
| ACCURA-FS1-I005-UI003 | UI | PT Primary/Secondary 설정 환산 - PT 환산 전압 단위 변경 시 표시 영역 유지 | 제품별 PT 환산 전압 수치/단위가 표시 영역을 벗어나지 않는지 확인 | Medium | TBD | Draft |
| ACCURA-FS1-I006-SET001 | SETTING | 전압 결선방식 설정 - 3P4W 전압 결선방식 설정 | 제품별 3P4W 전압 결선방식 설정값이 저장/적용되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I006-SET002 | SETTING | 전압 결선방식 설정 - 3P3W 전압 결선방식 설정 | 제품별 3P3W 전압 결선방식 설정값이 저장/적용되는지 확인 | High | TBD | Draft |
| ACCURA-FS1-I006-SET003 | SETTING | 전압 결선방식 설정 - 전압 결선방식 변경값 유지 | 제품별 전압 결선방식 변경값이 화면 이동 또는 재진입 후에도 유지되는지 확인 | Medium | TBD | Draft |
| ACCURA-FS1-I007-SET001 | SETTING | 최소 계측 전압 설정 및 영향 - 최소 계측 전압 정상 입력 | 제품별 최소 계측 전압 설정의 정상 입력값이 저장/반영되는지 확인 | Medium | FS1-TC002 | Needs Review |
| ACCURA-FS1-I007-SET002 | SETTING | 최소 계측 전압 설정 및 영향 - 최소 계측 전압 경계 입력 | 제품별 최소 계측 전압 설정의 경계값 처리 정책이 지켜지는지 확인 | Medium | TBD | Needs Review |
| ACCURA-FS1-I007-SET003 | SETTING | 최소 계측 전압 설정 및 영향 - 최소 계측 전압 비정상 입력 | 제품별 최소 계측 전압 설정의 비정상 입력 제한/오류 처리 정책이 지켜지는지 확인 | Medium | FS1-TC003 | Needs Review |
| ACCURA-FS1-I007-TRACE001 | TRACE | 최소 계측 전압 설정 및 영향 - 최소 계측 설정의 RMS 표시 영향 | 제품별 최소 계측 전압 설정이 저전압 RMS 표시/미표시 조건에 반영되는지 확인 | High | TBD | Needs Review |
| ACCURA-FS1-I008-UPD001 | UPDATE | 전압 RMS 표시 갱신 - 전압 RMS 계측값 갱신 반영 | 제품별 입력 전압 변화가 RMS 계측/표시값에 반영되는지 확인 | Medium | TBD | Draft |

## TC 매핑 예시

| TC | 포함항목 | 설명 |
| --- | --- | --- |
| FS1-TC001 | ACCURA-FS1-I001-REQ001, ACCURA-FS1-I001-UI001 | 선간전압 최소 보장점 정밀도 및 판독 가능 여부 확인 |
| FS1-TC002 | ACCURA-FS1-I007-SET001 | 최소 계측 전압 정상 입력값 변경 확인 |
| FS1-TC003 | ACCURA-FS1-I007-SET003 | 최소 계측 전압 비정상 입력 처리 확인 |
| TBD | ACCURA-FS1-I003-DATA001, ACCURA-FS1-I003-DATA002, ACCURA-FS1-I003-UI001, ACCURA-FS1-I003-UI002 | 3P4W 전압 RMS 산출 및 표시 구조 확인 |

## 커버리지 작성 규칙

- 커버리지는 단일 테이블의 row 단위로 관리한다.
- 커버리지 항목명은 `상위 검증 맥락 - 세부 검증 항목` 형식으로 작성한다.
- 정밀도 검증과 표시 위치 검증은 분리하되, TC에서는 함께 참조할 수 있다.
- 설정값 입력 검증과 실제 계측값 영향 검증은 분리한다.
- `Needs Review` 항목은 원문 스펙, UI 표시 정책, 허용오차, 입력 제한 정책 확인 후 확정한다.

## Open Questions

- 제품별 전압 RMS 허용오차 판정 기준을 제품 스펙 기준으로 둘지, 공통 내부 시험 기준을 별도로 둘지 확인 필요.
- 제품별 VLL/VLN 표시명과 판독 경로를 제품별 Wiki에서 정의해야 한다.
- 3P3W에서 VLN 항목의 미표시/비활성/가상중점 기반 표시 정책은 제품별 확인 필요.
- 제품별 최소 계측 전압 설정값 범위, 단위, 비정상 입력 정책은 제품별 확인 필요.
- 제품별 화면 표시 갱신 주기와 내부 cycle/frame/aggregation 데이터의 반영 기준은 제품별 확인 필요.

## 정리 기준

- 순수 계측 데이터 품질에 집중
- 전압 RMS 계측 데이터 품질 로 EVENT 가 발생해서 나오는 것은 EVENT 쪽 커버리지로 이관.
- 선간, 상 구분하여 작성이 필요할 때는 선간을 먼저 작성.
- UI 표시/판독 관련 항목은 상위 커버리지 단독으로 분리하지 않는다.
- TRACE 하위 커버리지는 기존 DATA/REQ/SETTING/UI 커버리지로 충분히 검증 가능하면 별도로 추가하지 않는다.
