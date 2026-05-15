# FS2 전류 RMS 계측 데이터 품질 커버리지

테스트모델_ID: FS2
테스트모델명: 전류 RMS 계측 데이터 품질
대상 제품: 공통
기능영역: METER
기능: Measurement
세부기능: Current RMS

## 목적

전류 RMS 데이터를 입력범위, CT 설정, 전류 방향 등 RMS 값에 영향을 주는 조건에 따라 올바르게 산출하고, 전 제품이 해당 데이터를 필요한 계측/표시 경로에서 올바르게 제공하는지 검증한다.

## 명세/Wiki 근거

- Raw Source: `docs/제품공통/Accura_제품_공용기능.docx`
- Wiki Source:
  - `docs/wiki/common/meter/current-rms.md`
  - `docs/wiki/common/meter/meter-screen-map.md`
- Spec Path:
  - Common > Meter > Current RMS
  - Common > Meter > CT Conversion
  - Common > Meter > Current Direction
  - Common > Meter > Minimum Measured Current

## Raw Source Evidence

- 전류 신호 처리:
  - CT를 통해 변환
  - AAF 저역통과필터와 ADC 변환
  - FFT 기반 DC 및 1~50차 고조파 계측
- 계측 기능:
  - 전류 샘플링: 256 samples/cycle
  - 60Hz에서는 12 cycles, 50Hz에서는 10 cycles로 0.2초 frame 생성
  - 0.2초 frame 데이터 기반 aggregation 제공
  - 전류 RMS 데이터 제공
- 계측항목:
  - 전류 RMS
  - 전류 기본파
  - THD/TDD
  - 불평형률
  - 대칭좌표 성분
  - Crest Factor
  - K-Factor
  - 잔류전류 RMS/기본파

## Wiki Evidence

- `common/meter/current-rms.md`
  - 전류는 CT, AAF, ADC를 거쳐 FFT 기반 계측 데이터로 가공된다.
  - 전류 RMS 데이터는 cycle/frame/aggregation 구조를 통해 제공된다.
  - 전류 RMS는 상별 값과 평균 값을 제공하며, 리셋 이후 최대/최소값도 제공 대상이다.
  - CT 설정, 전류 방향, 최소 계측 전류 등은 전류 RMS 값에 영향을 줄 수 있다.
  - UI 표시/판독 경로는 제품별로 달라질 수 있으므로 관련 커버리지의 하위 항목으로 둔다.
- `common/meter/meter-screen-map.md`
  - CURRENT 화면 후보에는 RMS, Fundamental, Demand, THD, TDD, Crest Factor, K-Factor, Residual 등이 포함된다.

## 커버리지 구조

- 상위 커버리지 `ACCURA-FS2-I###`는 기능적으로 검증해야 하는 공통 데이터/명세/설정 요구를 정의한다.
- 하위 커버리지 `ACCURA-FS2-I###-TYPE###`는 상위 커버리지를 더 작은 검증 관점으로 나눈다.
- TC는 상위 커버리지와 하위 커버리지를 함께 참조할 수 있다.

## 상위 커버리지

| ID | 유형 | 커버리지 항목명 | 커버리지 목적 | Risk | 관련 하위 항목 | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| ACCURA-FS2-I001 | REQ | RMS 상전류 정밀도 보장 범위 | 제품별 상전류 RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS2-I001-REQ001~003, ACCURA-FS2-I001-UI001 | Draft |
| ACCURA-FS2-I002 | DATA | 상별 전류 RMS 데이터 산출 | 제품별 상별 전류 RMS 데이터가 산출되는지 확인 | High | ACCURA-FS2-I002-DATA001~003, ACCURA-FS2-I002-UI001 | Draft |
| ACCURA-FS2-I003 | CALC | 전류 RMS 평균값 계산 | 제품별 평균값이 개별 상전류 값 기반으로 계산되는지 확인 | Medium | ACCURA-FS2-I003-CALC001, ACCURA-FS2-I003-UI001 | Draft |
| ACCURA-FS2-I004 | SETTING | CT Primary/Secondary 설정 환산 | 제품별 Secondary 입력 전류가 CT 비율에 따라 Primary 값으로 환산되는지 확인 | High | ACCURA-FS2-I004-SET001~002, ACCURA-FS2-I004-UI001~003 | Draft |
| ACCURA-FS2-I005 | SETTING | 전류 방향 설정 | 제품별 전류 방향 설정값이 저장/적용되는지 확인 | Medium | ACCURA-FS2-I005-SET001~003 | Draft |
| ACCURA-FS2-I006 | SETTING | 최소 계측 전류 설정 및 영향 | 제품별 설정값 입력 정책과 저전류 표시/미표시 조건 반영 여부 확인 | Medium | ACCURA-FS2-I006-SET001~003, ACCURA-FS2-I006-TRACE001 | Needs Review |
| ACCURA-FS2-I007 | UPDATE | 전류 RMS 계측값 갱신 | 제품별 입력 전류 변화가 RMS 계측/표시값에 반영되는지 확인 | Medium | ACCURA-FS2-I007-UPD001 | Draft |

## 하위 커버리지

| ID | 유형 | 커버리지 항목명 | 커버리지 목적 | Risk | Parent | 관련 TC | 상태 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACCURA-FS2-I001-REQ001 | REQ | RMS 상전류 최소 보장점 정밀도 | 제품별 전류 정밀도 보장 범위의 최소 보장점에서 상전류 RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS2-I001 | TBD | Draft |
| ACCURA-FS2-I001-REQ002 | REQ | RMS 상전류 중간 보장점 정밀도 | 제품별 전류 정밀도 보장 범위의 대표 중간 보장점에서 상전류 RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS2-I001 | TBD | Draft |
| ACCURA-FS2-I001-REQ003 | REQ | RMS 상전류 최대 보장점 정밀도 | 제품별 전류 정밀도 보장 범위의 최대 보장점에서 상전류 RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS2-I001 | TBD | Draft |
| ACCURA-FS2-I001-UI001 | UI | 상전류 정밀도 검증값 판독 가능 | 제품별 정밀도 검증에 필요한 상전류 RMS 계측값을 화면 또는 데이터 조회 경로에서 판독할 수 있는지 확인 | High | ACCURA-FS2-I001 | TBD | Draft |
| ACCURA-FS2-I002-DATA001 | DATA | A상 전류 RMS 데이터 산출 | 제품별 A상 전류 RMS 데이터가 산출되는지 확인 | High | ACCURA-FS2-I002 | TBD | Draft |
| ACCURA-FS2-I002-DATA002 | DATA | B상 전류 RMS 데이터 산출 | 제품별 B상 전류 RMS 데이터가 산출되는지 확인 | High | ACCURA-FS2-I002 | TBD | Draft |
| ACCURA-FS2-I002-DATA003 | DATA | C상 전류 RMS 데이터 산출 | 제품별 C상 전류 RMS 데이터가 산출되는지 확인 | High | ACCURA-FS2-I002 | TBD | Draft |
| ACCURA-FS2-I002-UI001 | UI | 상별 전류 RMS 표시 | 제품별 표시 경로에서 상별 전류 RMS 데이터가 표시되는지 확인 | High | ACCURA-FS2-I002 | TBD | Draft |
| ACCURA-FS2-I003-CALC001 | CALC | 전류 RMS 평균값 계산 | 제품별 전류 평균값이 개별 상전류 값 기반으로 계산되는지 확인 | Medium | ACCURA-FS2-I003 | TBD | Draft |
| ACCURA-FS2-I003-UI001 | UI | 전류 RMS 평균값 표시 | 제품별 표시 경로에서 전류 RMS 평균값이 표시되는지 확인 | Medium | ACCURA-FS2-I003 | TBD | Draft |
| ACCURA-FS2-I004-SET001 | SETTING | CT Primary Current 설정 반영 | 제품별 CT Primary 설정값이 전류 RMS 환산에 반영되는지 확인 | High | ACCURA-FS2-I004 | TBD | Draft |
| ACCURA-FS2-I004-SET002 | SETTING | CT Secondary Current 설정 반영 | 제품별 CT Secondary 설정값이 전류 RMS 환산에 반영되는지 확인 | High | ACCURA-FS2-I004 | TBD | Draft |
| ACCURA-FS2-I004-UI001 | UI | CT 환산 전류값 표시 | 제품별 CT 비율이 반영된 RMS 전류값이 표시되는지 확인 | High | ACCURA-FS2-I004 | TBD | Draft |
| ACCURA-FS2-I004-UI002 | UI | CT 환산 전류 단위 자동 변경 | 제품별 CT 환산 전류 크기에 따라 표시 단위가 자동 변경되는지 확인 | Medium | ACCURA-FS2-I004 | TBD | Draft |
| ACCURA-FS2-I004-UI003 | UI | CT 환산 전류 단위 변경 시 표시 영역 유지 | 제품별 CT 환산 전류 수치/단위가 표시 영역을 벗어나지 않는지 확인 | Medium | ACCURA-FS2-I004 | TBD | Draft |
| ACCURA-FS2-I005-SET001 | SETTING | Normal 전류 방향 설정 | 제품별 Normal 전류 방향 설정값이 저장/적용되는지 확인 | Medium | ACCURA-FS2-I005 | TBD | Draft |
| ACCURA-FS2-I005-SET002 | SETTING | Reverse 전류 방향 설정 | 제품별 Reverse 전류 방향 설정값이 저장/적용되는지 확인 | Medium | ACCURA-FS2-I005 | TBD | Draft |
| ACCURA-FS2-I005-SET003 | SETTING | 전류 방향 변경값 유지 | 제품별 전류 방향 변경값이 화면 이동 또는 재진입 후에도 유지되는지 확인 | Medium | ACCURA-FS2-I005 | TBD | Draft |
| ACCURA-FS2-I006-SET001 | SETTING | 최소 계측 전류 정상 입력 | 제품별 최소 계측 전류 설정의 정상 입력값이 저장/반영되는지 확인 | Medium | ACCURA-FS2-I006 | TBD | Needs Review |
| ACCURA-FS2-I006-SET002 | SETTING | 최소 계측 전류 경계 입력 | 제품별 최소 계측 전류 설정의 경계값 처리 정책이 지켜지는지 확인 | Medium | ACCURA-FS2-I006 | TBD | Needs Review |
| ACCURA-FS2-I006-SET003 | SETTING | 최소 계측 전류 비정상 입력 | 제품별 최소 계측 전류 설정의 비정상 입력 제한/오류 처리 정책이 지켜지는지 확인 | Medium | ACCURA-FS2-I006 | TBD | Needs Review |
| ACCURA-FS2-I006-TRACE001 | TRACE | 최소 계측 설정의 RMS 표시 영향 | 제품별 최소 계측 전류 설정이 저전류 RMS 표시/미표시 조건에 반영되는지 확인 | High | ACCURA-FS2-I006 | TBD | Needs Review |
| ACCURA-FS2-I007-UPD001 | UPDATE | 입력 전류 변경 시 계측값 갱신 | 제품별 입력 전류 변화가 RMS 계측/표시값에 반영되는지 확인 | Medium | ACCURA-FS2-I007 | TBD | Draft |

## TC 매핑 예시

| TC | 포함항목 | 설명 |
| --- | --- | --- |
| TBD | ACCURA-FS2-I001, ACCURA-FS2-I001-REQ001, ACCURA-FS2-I001-UI001 | 상전류 최소 보장점 정밀도 및 판독 가능 여부 확인 |
| TBD | ACCURA-FS2-I002, ACCURA-FS2-I002-DATA001~003, ACCURA-FS2-I002-UI001 | 상별 전류 RMS 데이터 산출 및 표시 확인 |
| TBD | ACCURA-FS2-I004, ACCURA-FS2-I004-SET001, ACCURA-FS2-I004-SET002 | CT 설정 환산 확인 |

## 커버리지 작성 규칙

- 순수 계측 데이터 품질에 집중한다.
- 전류 RMS 계측 데이터 품질로 EVENT가 발생해서 나오는 것은 EVENT 쪽 커버리지로 이관한다.
- 상별 구분이 필요한 경우 A상, B상, C상 순서로 작성한다.
- UI 표시/판독 관련 항목은 상위 커버리지 단독으로 분리하지 않는다.
- TRACE 하위 커버리지는 기존 DATA/REQ/SETTING/UI 커버리지로 충분히 검증 가능하면 별도로 추가하지 않는다.

## Open Questions

- 제품별 전류 RMS 허용오차 판정 기준을 제품 스펙 기준으로 둘지, 공통 내부 시험 기준을 별도로 둘지 확인 필요.
- 제품별 전류 입력 범위, CT Primary/Secondary 범위, 최소 계측 전류 기준을 제품별 Wiki에서 정의해야 한다.
- 전류 방향 설정이 RMS 계측값 자체에 영향을 주는지, 전력 방향/부호에만 영향을 주는지는 제품별 확인 필요.
- 제품별 전류 RMS 표시명과 판독 경로를 제품별 Wiki에서 정의해야 한다.
- 제품별 화면 표시 갱신 주기와 내부 cycle/frame/aggregation 데이터의 반영 기준은 제품별 확인 필요.

