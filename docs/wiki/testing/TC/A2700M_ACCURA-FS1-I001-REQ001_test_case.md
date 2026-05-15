# A2700M_ACCURA-FS1-I001-REQ001

대상: Accura 2700M 전압 RMS 계측값  
커버리지: ACCURA-FS1-I001-REQ001  
커버리지 항목명: RMS 선간전압 정밀도 보장 범위 - RMS 선간전압 최소 보장점 정밀도  

---

# A2700M_VOLTAGE_RMS-REQ001

TEST_NAME: 전압>RMS>정밀도>선간전압>최소 보장점 정밀도 확인

TC_ID: A2700M_VOLTAGE_RMS-REQ001

Lv1: A2700M
Lv2: METER
Lv3: 전압
Lv4: RMS
Lv5: 정밀도
Lv6: 선간전압
Lv7: 최소 보장점 정밀도 확인

Coverage_ID: ACCURA-FS1-I001-REQ001
Related_Coverage_ID: ACCURA-FS1-I001-UI001
Risk: High

## 근거 문서

- 공통 Wiki: `docs/wiki/common/meter/voltage-rms.md`
- 제품 Wiki: `docs/wiki/products/a2700m-d/metering.md`
- 화면 Wiki: `docs/wiki/products/a2700m-d/screen-map.md`
- 설정 Wiki: `docs/wiki/products/a2700m-d/settings-maintenance-event.md`
- Coverage: `docs/wiki/testing/fs1-voltage-rms-coverage.md`

## 사전조건

- A2700M 전압 터미널블록 `V1, V2, V3, VN`에 시험 전압을 인가할 수 있어야 한다.
- A2700M 전압 결선방식이 선간전압 RMS 검증에 맞게 설정되어 있어야 한다.
- `PT Primary Voltage(Line-Line)`와 `PT Secondary Voltage(Line-Line)`가 Direct 입력 조건에 맞게 설정되어 있어야 한다.
- `Minimum Secondary Voltage(Line-Neutral)` 설정값이 시험 입력 전압 판독을 제한하지 않아야 한다.
- A2700D 또는 통신 데이터에서 VLL RMS 계측값을 판독할 수 있어야 한다.
- 기준 전압원 또는 기준 계측기의 정확도는 A2700M 전압 정확도 검증에 충분해야 한다.

## 테스트데이터

| 항목 | 값 |
| --- | --- |
| 제품 | Accura 2700M |
| 검증 항목 | VLL RMS |
| 보장점 | 선간전압 정밀도 보장 범위의 최소 보장점 |
| 입력 전압 | AC 110 V direct L-L |
| 입력 주파수 | 42 - 69 Hz 범위 내 정격 시험 주파수 |
| 전압 정확도 기준 | IEC 61557-12 Class 0.5 |
| A2700M VLL 정밀도 보장 범위 | AC 110 - 520 V direct L-L |
| 판독 경로 | A2700D > HOME > VOLTAGE > Line-to-Line 또는 통신 데이터 |
| 단위 | V |

## 실행절차

- S1. A2700M의 Voltage 설정에서 시험 조건에 맞는 `Wiring Mode`와 PT 관련 설정을 확인한다.
- S2. A2700M 전압 입력에 AC 110 V direct L-L 조건의 안정된 삼상 전압을 인가한다.
- S3. 입력 전압과 주파수가 안정된 뒤 A2700D `HOME > VOLTAGE > Line-to-Line` 또는 통신 데이터에서 VLL RMS 값을 판독한다.
- S4. VLL RMS 각 선간값과 기준 입력값의 오차를 계산한다.
- S5. 계산된 오차가 IEC 61557-12 Class 0.5 기준 및 A2700M 제품 스펙 허용오차 이내인지 확인한다.
- S6. 판독값이 이전 입력값에 고정되지 않고 현재 입력 조건의 110 V 선간전압으로 표시되는지 확인한다.

## 예상결과

- R1. VLL RMS 계측값이 A2700D 화면 또는 통신 데이터에서 정상적으로 판독된다.
- R2. 각 선간전압 RMS 계측값이 AC 110 V direct L-L 입력 기준의 허용오차 이내이다.
- R3. 동일 입력 조건에서 선간전압 채널 간 비정상적인 편차가 발생하지 않는다.
- R4. 표시 단위는 전압 RMS 판독에 적합한 `V` 단위로 제공된다.
- R5. 시험 중 Dip/Swell 이벤트나 RMS Trend 검증은 본 TC의 판정 대상에 포함하지 않는다.

## 판정 기준

- Pass: VLL RMS 계측값이 AC 110 V direct L-L 기준에서 A2700M 전압 정확도 기준인 IEC 61557-12 Class 0.5 허용오차 이내이다.
- Fail: VLL RMS 계측값을 판독할 수 없거나, 하나 이상의 선간전압 RMS 계측값이 허용오차를 벗어난다.
- Blocked: 전압 입력 장비, 결선, A2700D 판독 경로, 통신 경로, 설정 권한 문제로 시험 조건을 구성할 수 없다.

## 비고

- 이 TC는 공통 커버리지 `ACCURA-FS1-I001-REQ001`을 A2700M 제품 스펙으로 실행하는 제품별 테스트케이스이다.
- 표시/판독 가능 여부는 `ACCURA-FS1-I001-UI001`과 함께 추적할 수 있다.
- A2700M 제품 Wiki 기준 VLL RMS 최소 보장점은 `110 V direct L-L`이다.
- A2700M 제품 Wiki 기준 VLL RMS 정밀도 보장 범위는 `110 - 520 V direct L-L`이다.
- EVENT로 발생하는 RMS Trend, Dip/Swell 이벤트 파형은 EVENT 커버리지에서 별도로 다룬다.

---

## 실행

