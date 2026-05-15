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

- Raw Source: `Accura_2700M_D_UserGuide_test.docx`
- Wiki Source:
  - `docs/wiki/a2700m/overview.md` > 계측 기능
  - `docs/wiki/a2700d/ui-guide.md` > HOME 상세화면
  - `docs/wiki/integration/a2700m-a2700d.md` > A2700D에서 설정 가능한 A2700M 항목
- Spec Path:
  - A2700M > Metering > Voltage RMS
  - A2700D > HOME > Incoming Unit Display > VOLTAGE
  - A2700D > SETUP > Incoming Unit Setup > Meter > Voltage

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
  - 계측 주파수 범위: 42-69Hz
  - 계측방법: True RMS
  - 전압 RMS 데이터 제공

## Wiki Evidence

- `a2700m/overview.md`
  - A2700M은 인입단 전압/전류 계측, A2700D로 상태/계측/설정 데이터 전달을 담당한다.
  - 계측 기능은 삼상3선/삼상4선, 42-69Hz, 전압 512 samples/cycle, 데이터 갱신 1 cycle, True RMS를 포함한다.
  - 테스트 관점으로 3P3W/3P4W 설정에 따른 전압 표시 및 감시 기준, CT/PT 설정 변경 후 계측값 환산, Dip/Swell threshold 반영이 명시되어 있다.
- `a2700d/ui-guide.md`
  - HOME 상세화면의 Voltage는 선간전압, 상전압, 기본파 전압, 불평형률, 주파수를 표시한다.
  - SETUP 인입유닛 설정의 Meter 메뉴는 Voltage 설정을 포함한다.
- `integration/a2700m-a2700d.md`
  - A2700D는 A2700M 정보 표시 및 인입유닛 설정 변경을 수행한다.
  - A2700D에서 설정 가능한 A2700M 항목에 Meter > Voltage Wiring Mode, PT/CT가 포함된다.

## 커버리지 구조

- 상위 커버리지 `ACCURA-FS1-I###`는 기능적으로 검증해야 하는 공통 데이터/명세/설정/이벤트 요구를 정의한다.
- 하위 커버리지 `ACCURA-FS1-I###-TYPE###`는 상위 커버리지를 더 작은 검증 관점으로 나눈다.
- TC는 상위 커버리지와 하위 커버리지를 함께 참조할 수 있다.

## 상위 커버리지

| ID | 유형 | 커버리지 항목명 | 커버리지 목적 | Risk | 관련 하위 항목 | 상태 |
| --- | --- | --- | --- | --- | --- | --- |
| ACCURA-FS1-I001 | REQ | RMS 선간전압 정밀도 보장 범위 | 제품별 VLL RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I001-REQ001~003, ACCURA-FS1-I001-UI001 | Draft |
| ACCURA-FS1-I002 | REQ | RMS 상전압 정밀도 보장 범위 | 제품별 VLN RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I002-REQ001~003, ACCURA-FS1-I002-UI001 | Draft |
| ACCURA-FS1-I003 | DATA | 결선방식별 전압 RMS 데이터 산출 | 제품별 결선방식에 맞는 VLN/VLL RMS 데이터가 산출되는지 확인 | High | ACCURA-FS1-I003-DATA001~003, ACCURA-FS1-I003-UI001~004 | Draft |
| ACCURA-FS1-I004 | CALC | 전압 RMS 평균값 계산 | 제품별 평균값이 개별 상/선간 값 기반으로 계산되는지 확인 | Medium | ACCURA-FS1-I004-CALC001~002, ACCURA-FS1-I004-UI001 | Draft |
| ACCURA-FS1-I005 | SETTING | PT Primary/Secondary 설정 환산 | 제품별 Secondary 입력 전압이 PT 비율에 따라 Primary 값으로 환산되는지 확인 | High | ACCURA-FS1-I005-SET001~002, ACCURA-FS1-I005-UI001~003 | Draft |
| ACCURA-FS1-I006 | SETTING | 전압 결선방식 설정 | 제품별 전압 결선방식 설정값이 저장/적용되는지 확인 | High | ACCURA-FS1-I006-SET001~003 | Draft |
| ACCURA-FS1-I007 | SETTING | 최소 계측 전압 설정 및 영향 | 제품별 설정값 입력 정책과 저전압 표시/미표시 조건 반영 여부 확인 | Medium | ACCURA-FS1-I007-SET001~003, ACCURA-FS1-I007-TRACE001 | Needs Review |
| ACCURA-FS1-I008 | UPDATE | 전압 RMS 표시 갱신 | 제품별 표시/계측값이 입력 변화에 따라 갱신되는지 확인 | Medium | ACCURA-FS1-I008-UPD001~002 | Draft |

## 하위 커버리지

| ID | 유형 | 커버리지 항목명 | 커버리지 목적 | Risk | Parent | 관련 TC | 상태 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACCURA-FS1-I001-REQ001 | REQ | RMS 선간전압 최소 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 최소 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I001 | FS1-TC001 | Draft |
| ACCURA-FS1-I001-REQ002 | REQ | RMS 선간전압 중간 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 대표 중간 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I001 | TBD | Draft |
| ACCURA-FS1-I001-REQ003 | REQ | RMS 선간전압 최대 보장점 정밀도 | 제품별 선간전압 정밀도 보장 범위의 최대 보장점에서 VLL RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I001 | TBD | Draft |
| ACCURA-FS1-I001-UI001 | UI | 선간전압 정밀도 검증값 판독 가능 | 제품별 정밀도 검증에 필요한 VLL RMS 계측값을 화면 또는 데이터 조회 경로에서 판독할 수 있는지 확인 | High | ACCURA-FS1-I001 | TBD | Draft |
| ACCURA-FS1-I002-REQ001 | REQ | RMS 상전압 최소 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 최소 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I002 | TBD | Draft |
| ACCURA-FS1-I002-REQ002 | REQ | RMS 상전압 중간 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 대표 중간 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I002 | TBD | Draft |
| ACCURA-FS1-I002-REQ003 | REQ | RMS 상전압 최대 보장점 정밀도 | 제품별 상전압 정밀도 보장 범위의 최대 보장점에서 VLN RMS 계측값이 허용오차 이내인지 확인 | High | ACCURA-FS1-I002 | TBD | Draft |
| ACCURA-FS1-I002-UI001 | UI | 상전압 정밀도 검증값 판독 가능 | 제품별 정밀도 검증에 필요한 VLN RMS 계측값을 화면 또는 데이터 조회 경로에서 판독할 수 있는지 확인 | High | ACCURA-FS1-I002 | TBD | Draft |
| ACCURA-FS1-I003-DATA001 | DATA | 3P4W 선간전압 RMS 데이터 산출 | 제품별 3P4W 결선에서 VLL RMS 데이터가 산출되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-DATA002 | DATA | 3P4W 상전압 RMS 데이터 산출 | 제품별 3P4W 결선에서 VLN RMS 데이터가 산출되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-DATA003 | DATA | 3P3W 선간전압 RMS 데이터 산출 | 제품별 3P3W 결선에서 VLL RMS 데이터가 산출되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-UI001 | UI | 3P4W 선간전압 표시 | 제품별 표시 경로에서 3P4W VLL RMS 데이터가 표시되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-UI002 | UI | 3P4W 상전압 표시 | 제품별 표시 경로에서 3P4W VLN RMS 데이터가 표시되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-UI003 | UI | 3P3W 선간전압 표시 | 제품별 표시 경로에서 3P3W VLL RMS 데이터가 표시되는지 확인 | High | ACCURA-FS1-I003 | TBD | Draft |
| ACCURA-FS1-I003-UI004 | UI | 3P3W 상전압 표시 정책 | 제품별 표시 경로에서 3P3W VLN RMS 데이터가 표시되는지 확인 | Medium | ACCURA-FS1-I003 | TBD | Needs Review |
| ACCURA-FS1-I004-CALC001 | CALC | 상전압 평균값 계산 | 제품별 VLN 평균값이 개별 상전압 값 기반으로 계산되는지 확인 | Medium | ACCURA-FS1-I004 | TBD | Draft |
| ACCURA-FS1-I004-CALC002 | CALC | 선간전압 평균값 계산 | 제품별 VLL 평균값이 개별 선간전압 값 기반으로 계산되는지 확인 | Medium | ACCURA-FS1-I004 | TBD | Draft |
| ACCURA-FS1-I004-UI001 | UI | 전압 평균값 표시 | 제품별 표시 경로에서 전압 평균값이 표시되는지 확인 | Medium | ACCURA-FS1-I004 | TBD | Needs Review |
| ACCURA-FS1-I005-SET001 | SETTING | PT Primary Voltage 설정 반영 | 제품별 PT Primary 설정값이 전압 RMS 환산에 반영되는지 확인 | High | ACCURA-FS1-I005 | TBD | Draft |
| ACCURA-FS1-I005-SET002 | SETTING | PT Secondary Voltage 설정 반영 | 제품별 PT Secondary 설정값이 전압 RMS 환산에 반영되는지 확인 | High | ACCURA-FS1-I005 | TBD | Draft |
| ACCURA-FS1-I005-UI001 | UI | PT 환산 전압값 표시 | 제품별 PT 비율이 반영된 RMS 전압값이 표시되는지 확인 | High | ACCURA-FS1-I005 | TBD | Draft |
| ACCURA-FS1-I005-UI002 | UI | PT 환산 전압 단위 자동 변경 | 제품별 PT 환산 전압 크기에 따라 표시 단위가 자동 변경되는지 확인 | Medium | ACCURA-FS1-I005 | TBD | Draft |
| ACCURA-FS1-I005-UI003 | UI | PT 환산 전압 단위 변경 시 표시 영역 유지 | 제품별 PT 환산 전압 수치/단위가 표시 영역을 벗어나지 않는지 확인 | Medium | ACCURA-FS1-I005 | TBD | Draft |
| ACCURA-FS1-I006-SET001 | SETTING | 3P4W 전압 결선방식 설정 | 제품별 3P4W 전압 결선방식 설정값이 저장/적용되는지 확인 | High | ACCURA-FS1-I006 | TBD | Draft |
| ACCURA-FS1-I006-SET002 | SETTING | 3P3W 전압 결선방식 설정 | 제품별 3P3W 전압 결선방식 설정값이 저장/적용되는지 확인 | High | ACCURA-FS1-I006 | TBD | Draft |
| ACCURA-FS1-I006-SET003 | SETTING | 전압 결선방식 변경값 유지 | 제품별 전압 결선방식 변경값이 화면 이동 또는 재진입 후에도 유지되는지 확인 | Medium | ACCURA-FS1-I006 | TBD | Draft |
| ACCURA-FS1-I007-SET001 | SETTING | 최소 계측 전압 정상 입력 | 제품별 최소 계측 전압 설정의 정상 입력값이 저장/반영되는지 확인 | Medium | ACCURA-FS1-I007 | FS1-TC002 | Needs Review |
| ACCURA-FS1-I007-SET002 | SETTING | 최소 계측 전압 경계 입력 | 제품별 최소 계측 전압 설정의 경계값 처리 정책이 지켜지는지 확인 | Medium | ACCURA-FS1-I007 | TBD | Needs Review |
| ACCURA-FS1-I007-SET003 | SETTING | 최소 계측 전압 비정상 입력 | 제품별 최소 계측 전압 설정의 비정상 입력 제한/오류 처리 정책이 지켜지는지 확인 | Medium | ACCURA-FS1-I007 | FS1-TC003 | Needs Review |
| ACCURA-FS1-I007-TRACE001 | TRACE | 최소 계측 설정의 RMS 표시 영향 | 제품별 최소 계측 전압 설정이 저전압 RMS 표시/미표시 조건에 반영되는지 확인 | High | ACCURA-FS1-I007 | TBD | Needs Review |
| ACCURA-FS1-I008-UPD001 | UPDATE | 입력 전압 변경 시 표시 갱신 | 제품별 입력 전압 변화가 RMS 표시값에 반영되는지 확인 | Medium | ACCURA-FS1-I008 | TBD | Draft |
| ACCURA-FS1-I008-UPD002 | UPDATE | 계측 데이터 갱신 반영 | 제품별 전압 RMS 계측값이 이전 입력값에 고정되지 않고 갱신되는지 확인 | Medium | ACCURA-FS1-I008 | TBD | Needs Review |

## TC 매핑 예시

| TC | 포함항목 | 설명 |
| --- | --- | --- |
| FS1-TC001 | ACCURA-FS1-I001, ACCURA-FS1-I001-REQ001, ACCURA-FS1-I001-UI001 | 선간전압 최소 보장점 정밀도 및 판독 가능 여부 확인 |
| FS1-TC002 | ACCURA-FS1-I007, ACCURA-FS1-I007-SET001 | 최소 계측 전압 정상 입력값 변경 확인 |
| FS1-TC003 | ACCURA-FS1-I007, ACCURA-FS1-I007-SET003 | 최소 계측 전압 비정상 입력 처리 확인 |
| TBD | ACCURA-FS1-I003, ACCURA-FS1-I003-UI001, ACCURA-FS1-I003-UI002 | 3P4W 전압 RMS 표시 구조 확인 |

## 커버리지 작성 규칙

- 상위 커버리지는 “검증해야 하는 기능/데이터/명세 단위”로 작성한다.
- 하위 커버리지는 “어느 위치에서 어떤 조건으로 확인할지”까지 포함한다.
- 정밀도 검증과 표시 위치 검증은 분리하되, TC에서는 함께 참조할 수 있다.
- 설정값 입력 검증과 실제 계측값 영향 검증은 분리한다.
- `Needs Review` 항목은 원문 스펙, UI 표시 정책, 허용오차, 입력 제한 정책 확인 후 확정한다.

## Open Questions

- A2700M 전압 RMS 허용오차 판정 기준을 IEC Class 0.5 기준으로 직접 사용할지, 내부 시험 기준을 별도로 둘지 확인 필요.
- A2700D VOLTAGE 화면의 실제 표시명(Va/Vb/Vc, VLN, Vab/Vbc/Vca, VLL 등) 확인 필요.
- 3P3W에서 상전압 항목이 미표시인지, 비활성인지, 선간 기준으로 대체 표시되는지 확인 필요.
- Min. Meas. Secondary L-N Volt. 설정값 범위, 단위, 난수/문자 입력 정책 확인 필요.
- A2700D HOME 표시 갱신 주기와 A2700M 1 cycle 데이터 갱신의 사용자 화면 반영 기준 확인 필요.

## 정리 기준

- 순수 계측 데이터 품질에 집중
- 전압 RMS 계측 데이터 품질 로 EVENT 가 발생해서 나오는 것은 EVENT 쪽 커버리지로 이관.
- 선간, 상 구분하여 작성이 필요할 때는 선간을 먼저 작성.
- UI 표시/판독 관련 항목은 상위 커버리지 단독으로 분리하지 않는다.
- TRACE 하위 커버리지는 기존 DATA/REQ/SETTING/UI 커버리지로 충분히 검증 가능하면 별도로 추가하지 않는다.
