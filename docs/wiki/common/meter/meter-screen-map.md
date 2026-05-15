# 계측 화면 공통 구조

Source: `docs/제품공통/Accura_제품_공용기능.docx`

## 목적

Accura 제품군의 계측 화면을 공통 테스트 커버리지와 제품별 TC 생성에 사용할 수 있도록 최대 화면 구성 후보로 정리한다. 제품별 실제 화면명, 표시 여부, 탭 구성은 제품별 Wiki에서 조정한다.

## 정리 기준

- 공통 화면 구조는 제품군 내 최대 기능/최대 화면 구성을 기준으로 둔다.
- 제품별 미지원 화면/항목은 제품별 Wiki 또는 TC 매핑에서 `N/A` 처리한다.
- 공통 유저가이드의 계측항목 표를 기준으로 표시 가능한 계측 항목을 우선 배치한다.
- EVENT로 발생하는 RMS Trend, Waveform, 이벤트 상세 분석 화면은 EVENT 커버리지로 분리한다.
- UI 표시/판독 항목은 관련 계측/데이터 커버리지의 하위 항목으로 연결한다.

## 공통 화면 트리 후보

```text
제품공통
  HOME
    VOLTAGE
      RMS
      Fundamental
      THD
      Frequency
      Residual
      Sliding Ref.
    CURRENT
      RMS
      Fundamental
      Demand
      THD
      TDD
      Crest Factor
      K-Factor
      Residual
    POWER
      Active (P)
      Reactive (Q)
      Apparent (S)
      Power Factor
      PF
      Demand
      Energy
    ANALYSIS
      Phasor
      Harmonics
      Waveform
      Voltage Symmetrical
      Voltage Unbalance
      Current Symmetrical
      Current Unbalance
    SYSTEM
      Description
      Local Time
  SETUP
    MEASUREMENT
      Voltage
      Current
      Demand
      Power
      Phase
    EVENT
      Dip
      Swell
      PQ Curve
      Voltage Connection
    NETWORK
      Ethernet
      RS-485
      Advanced
    CONTROL
      Data Reset
      Demand Sync
      Test Mode
    SYSTEM
      Description
      Locale
      Local Time
      Summer Time
      NTP
      LED
      LCD & Buzzer
```

## VOLTAGE 화면 후보

공통 유저가이드의 전압 계측 항목을 기준으로 한다.

| 화면 항목 | 공통 계측 항목 | 제공/판독 관점 | 단위 | 비고 |
| --- | --- | --- | --- | --- |
| Line-to-Line | 선간전압 RMS | 표시/통신 제공 후보 | V | 3P3W/3P4W 결선 정책 확인 필요 |
| Phase | 상전압 RMS | 표시/통신 제공 후보 | V | 3P4W 중심, 3P3W는 제품별 정책 확인 |
| Fundamental | 상전압/선간전압 기본파 | 표시/통신 제공 후보 | V | 기본파 전압 |
| THD | 상전압/선간전압 THD | 표시/통신 제공 후보 | % | 일부 데이터는 통신 전용일 수 있음 |
| Unbalance | 상전압/선간전압 불평형률(NEMA MG1) | 표시/통신 제공 후보 | % | 평균/대표값 중심 |
| Symmetrical Components | 정상/역상/영상분 전압, 역상분/영상분 불평형률 | 표시/통신 제공 후보 | V, % | 제품별 화면 위치 확인 필요 |
| Residual Voltage | 잔류전압 RMS/기본파 | 표시/통신 제공 후보 | V | 지원 결선 조건 확인 필요 |
| Frequency | 주파수 | 표시/통신 제공 후보 | Hz | 리셋 이후 최대/최소 제공 후보 |

## CURRENT 화면 후보

| 화면 항목 | 공통 계측 항목 | 제공/판독 관점 | 단위 | 비고 |
| --- | --- | --- | --- | --- |
| Phase | 전류 RMS | 표시/통신 제공 후보 | A | 상별/평균 제공 후보 |
| Fundamental | 전류 기본파 | 표시/통신 제공 후보 | A | 기본파 전류 |
| Demand | 디맨드 전류 | 표시/통신 제공 후보 | A | 제품별 표시 위치 확인 필요 |
| THD | 전류 THD | 표시/통신 제공 후보 | % | THD/TDD 구분 필요 |
| TDD | 전류 TDD | 표시/통신 제공 후보 | % | THD/TDD 구분 필요 |
| Unbalance | 전류 불평형률(NEMA MG1) | 표시/통신 제공 후보 | % | 평균/대표값 중심 |
| Symmetrical Components | 정상/역상/영상분 전류, 역상분/영상분 불평형률 | 표시/통신 제공 후보 | A, % | 제품별 화면 위치 확인 필요 |
| Crest Factor | Crest Factor | 표시/통신 제공 후보 | - | 상별 제공 후보 |
| K-Factor | K-Factor | 표시/통신 제공 후보 | - | 상별 제공 후보 |
| Residual Current | 잔류전류 RMS/기본파 | 표시/통신 제공 후보 | A | 지원 조건 확인 필요 |

## POWER ENERGY 화면 후보

| 화면 항목 | 공통 계측 항목 | 제공/판독 관점 | 단위 | 비고 |
| --- | --- | --- | --- | --- |
| Active Power (P) | 유효전력 | 표시/통신 제공 후보 | kW | 상별/합산 제공 후보 |
| Reactive Power (Q) | 무효전력 | 표시/통신 제공 후보 | kVAR | 상별/합산 제공 후보 |
| Apparent Power (S) | 피상전력 | 표시/통신 제공 후보 | kVA | 상별/합산 제공 후보 |
| Power Factor | 역률 | 표시/통신 제공 후보 | - | 상별/평균 제공 후보 |
| PF Phase Angle Lead/Lag | 역률 위상각 Lead/Lag | 표시/통신 제공 후보 | - | 제품별 표시 위치 확인 필요 |
| Demand [P] | 디맨드 전력 | 표시/통신 제공 후보 | kW | 디맨드 설정 영향 확인 필요 |
| Active Energy [P] | 유효전력량 | 표시/통신 제공 후보 | kWh | 수전/송전/합산/Net |
| Reactive Energy [Q] | 무효전력량 | 표시/통신 제공 후보 | kVARh | Quadrant 또는 양/음/합산/Net |
| Apparent Energy [S] | 피상전력량 | 표시/통신 제공 후보 | kVAh | 제품별 제공 정책 확인 |

## ANALYSIS 화면 후보

| 화면 항목 | 관련 공통 데이터 | 제공/판독 관점 | 비고 |
| --- | --- | --- | --- |
| Phasor | 전압/전류 기본파, 위상 | 표시 후보 | 제품별 그래프 구현 확인 |
| Voltage Symmetrical | 전압 대칭좌표 성분 | 표시 후보 | 정상/역상/영상분 |
| Current Symmetrical | 전류 대칭좌표 성분 | 표시 후보 | 정상/역상/영상분 |
| Voltage Unbalance | 전압 불평형률 | 표시 후보 | NEMA MG1 및 대칭좌표 불평형률 |
| Current Unbalance | 전류 불평형률 | 표시 후보 | NEMA MG1 및 대칭좌표 불평형률 |
| Harmonics | 1~50차 고조파 | 표시 후보 | 전압/전류 FFT 결과 기반 |
| Waveform | IFFT 파형 | 표시 후보 | EVENT 파형과는 커버리지 분리 |

## SUMMARY / SYSTEM

`SUMMARY`와 `SYSTEM`은 공통 유저가이드의 계측항목 표만으로는 상세 항목을 확정하기 어렵다. 제품별 UI 문서에서 다음 항목을 보완한다.

- SUMMARY: 측정값 요약, Alarm Reset, Monitoring Event
- SYSTEM: 장치 정보, 모듈 정보, 시간, 통신, 진단, 온도 등 제품별 시스템 항목

## Coverage 연결 기준

- 전압 RMS 관련 표시/판독은 `ACCURA-FS1` 하위 UI 커버리지로 연결한다.
- 전류 RMS, 전력, 전력량, 고조파, 불평형률 등은 별도 FS 모델을 만들 때 이 화면 구조를 재사용한다.
- 화면 존재 여부 자체를 별도 상위 커버리지로 만들지 않는다.
- 제품별 화면이 공통 트리보다 작으면 해당 항목을 `N/A`로 둔다.

## 예외

- 제품별 실제 화면 구성은 공통 화면 트리와 다를 수 있다.
- 공통 트리에 있으나 특정 제품에 없는 화면은 제품별 Wiki 또는 Coverage에서 `N/A`로 표시한다.
- 공통 트리에 없는 제품 고유 화면은 제품별 Wiki에 별도 항목으로 추가한다.

