# A2700M/D 설정, 유지보수, 이벤트

Source: `docs/A2700/Accura_2700M_D_제품기능.docx`

## 목적

A2700M/D의 계측값에 영향을 주는 설정, 유지보수 명령, 전압감시 이벤트, 테스트모드를 테스트케이스 생성에 사용할 수 있도록 정리한다.

## Meter 설정

### Voltage

| 설정항목 | 범위 | 디폴트 | 영향 |
| --- | --- | --- | --- |
| Wiring Mode | 0: 3P3W, 1: 3P4W | 0: 3P3W | VLN/VLL 산출 및 표시 정책 |
| PT Primary Voltage(Line-Line) | 1.0 - 99999.9 V | 380.0 V | Primary 환산 전압 |
| PT Secondary Voltage(Line-Line) | 1.0 - 999.9 V | 380.0 V | Secondary 기준 전압 |
| Reference Primary Voltage(Line-Line) | 1.0 - 99999.9 V | 380.0 V | Dip/Swell 기준 전압 |
| Minimum Secondary Voltage(Line-Neutral) | 1 - 20 V | 5 V | 저전압 RMS 표시/계측 조건 |

### Current

| 설정항목 | 범위 | 디폴트 | 영향 |
| --- | --- | --- | --- |
| CT Primary Current | 1.0 - 9999.9 A | 5.0 A @ CT 5A / 1.0 A @ CT 1A | Primary 환산 전류 |
| CT Secondary Current | 1.0 - 5.0 A | 5.0 A @ CT 5A / 1.0 A @ CT 1A | Secondary 기준 전류 |
| Current Direction | 0: Normal, 1: Reverse | 0: Normal | 전류 방향 및 전력 부호 |
| Reference Primary Current | 1.0 - 9999.9 A | 5.0 A @ CT 5A / 1.0 A @ CT 1A | TDD/참조 전류 |
| Minimum Secondary Current | 1 - 100 mA | 20 mA @ CT 5A / 5 mA @ CT 1A | 저전류 RMS 표시/계측 조건 |
| TDD Reference Selection | 0: Reference Current, 1: Peak Demand Current | 0: Reference Current | TDD 기준 전류 |

### Power / Demand

| 설정항목 | 범위 | 디폴트 | 영향 |
| --- | --- | --- | --- |
| Phase Power Calculation Method | 0: Fundamental, 1: Harmonics | 0: Fundamental | 상별 전력 계산 |
| Total Power Calculation Method | 0: Vector-sum, 1: Arithmetic-sum | 0: Vector-sum | Total 전력 계산 |
| PF Sign | 0: Unsigned PF, 1: Signed PF | 1: Signed PF | 역률 부호 표시 |
| PF Value at No-Load | 0: PF 1.0, 1: PF 0.0 | 0: PF 1.0 | 무부하 역률 표시 |
| Demand Power Selection | 0: Received Power, 1: Net Power | 0: Received Power | 디맨드 전력 산출 기준 |
| Demand Subinterval | 1 - 60 min | 15 min | 디맨드 구간 |
| Number of Subintervals | 1 - 12 | 1 | 디맨드 계산 윈도우 |

## 유지보수 명령

| 항목 | 경로 | 설명 |
| --- | --- | --- |
| Max/Min Clear | A2700D > SETUP > Incoming-Unit > Maintenance > Data Clear > Max/Min Clear | 최대/최소값 초기화 |
| Energy Clear | A2700D > SETUP > Incoming-Unit > Maintenance > Data Clear > Energy Clear | 전력량 초기화 |
| Energy Set | A2700D > SETUP > Incoming-Unit > Maintenance > Energy Set | 전력량 특정값 설정 |
| MCC Demand Clear | A2700D > SETUP > Incoming-Unit > Maintenance > Data Clear > MCC Demand Clear | 인입유닛 및 모든 모터유닛 디맨드 초기화 |
| Fault/Alarm Counter Clear | A2700D > SETUP > Incoming-Unit > Maintenance > Data Clear > Fault/Alarm Counter Clear | Fault/Alarm Counter 초기화 |

## 전력량 설정

A2700M 교체 시 기존 모듈의 전력량을 읽어 새 모듈의 전력량으로 설정할 수 있다.

| 항목 | 범위 | 단위 |
| --- | --- | --- |
| 수전 유효전력량 | 0 - 4,611,686,018,427,387,903 | kWh |
| 송전 유효전력량 | 0 - 4,611,686,018,427,387,903 | kWh |
| 수전 무효전력량 | 0 - 4,611,686,018,427,387,903 | kVARh |
| 송전 무효전력량 | 0 - 4,611,686,018,427,387,903 | kVARh |
| 피상전력량 | 0 - 4,611,686,018,427,387,903 | kVAh |

DISPLAY 모드 계측값은 하위 9자리만 표시된다.

## Dip/Swell 전압감시

A2700M은 전압을 매 cycle마다 512 samples/cycle로 계측하여 Dip(Sag)과 Swell 감시를 수행한다. Dip/Swell 이벤트는 Alarm 이벤트로 제공되며 발생횟수를 카운트한다.

### Dip(Sag)

| 설정항목 | 설명 | 범위 | 디폴트 |
| --- | --- | --- | --- |
| Alarm Function | Dip 감시 Alarm 기능 | Disable / Enable | Disable |
| Start Threshold | Dip 시작 전압 레벨 | 1.0 - 98.0 % Vref | 90.0 % Vref |
| End Threshold | Dip 종료 전압 레벨 | 2.0 - 99.0 % Vref | 92.0 % Vref |

### Swell

| 설정항목 | 설명 | 범위 | 디폴트 |
| --- | --- | --- | --- |
| Alarm Function | Swell 감시 Alarm 기능 | Disable / Enable | Disable |
| Start Threshold | Swell 시작 전압 레벨 | 102.0 - 999.0 % Vref | 110.0 % Vref |
| End Threshold | Swell 종료 전압 레벨 | 101.0 - 998.0 % Vref | 108.0 % Vref |

### Alarm / Counter 확인 경로

| 항목 | 경로 |
| --- | --- |
| Alarm 설정, 상태, Counter 확인 | A2700D > HOME > Incoming-Unit > Summary > Monitoring Event |
| Alarm 해소 | A2700M Reset 버튼 또는 A2700D > HOME > Incoming-Unit > Summary > Measurement & Alarm Reset > RESET |
| Alarm Counter 초기화 | A2700D > SETUP > Incoming-Unit > Maintenance > Data Clear > Fault/Alarm Counter Clear |

## 테스트모드

| 설정항목 | 범위 | 초기값 |
| --- | --- | --- |
| Test Exit Timeout | 1 - 10000 min | 1 min |
| Test Mode | Test Off / Normal Test / Dip Test / Swell Test | Off |

| 테스트모드 | 설명 |
| --- | --- |
| Normal Test | 가상의 삼상 평형 전압 및 전류 생성 |
| Dip Test | Normal Test 상태에서 A상 Dip Alarm 1회 발생 |
| Swell Test | Normal Test 상태에서 A상 Swell Alarm 1회 발생 |

Dip Test 조건은 Vref 15-cycle 이후 Vref 70% 크기의 Dip 5-cycle 발생 후 Vref로 복귀하는 흐름이다. Swell Test 조건은 Vref 15-cycle 이후 Vref 130% 크기의 Swell 5-cycle 발생 후 Vref로 복귀하는 흐름이다.

## 테스트 관점

- FS1/FS2 계측 TC는 Meter 설정값이 RMS 산출과 표시값에 영향을 주는지 확인할 때 이 문서를 참조한다.
- Dip/Swell, RMS Trend, 이벤트 파형은 EVENT 커버리지에서 다룬다.
- 유지보수 명령은 Max/Min, Energy, Demand, Counter 초기화 커버리지에서 다룬다.
