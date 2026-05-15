# A2700M/D 화면 구조

Source: `docs/A2700/Accura_2700M_D_제품기능.docx`

## 목적

A2700M/D의 실제 화면 구성을 공통 계측 화면 구조와 연결하여 제품별 표시/판독 경로로 사용한다.

공통 화면 기준은 다음 문서를 따른다.

- `docs/wiki/common/meter/meter-screen-map.md`

## A2700M HOME 화면

```text
A2700M
  HOME
    SUMMARY
      Measurement & Alarm Reset
      Monitoring Event
    VOLTAGE
      Line-to-Line
      Phase
      Fundamental
      THD
      Unbalance
      Frequency
    CURRENT
      Phase
      Fundamental
      Demand
      THD
      TDD
      Unbalance
      Crest Factor
      K-Factor
    POWER ENERGY
      Active (P)
      Reactive (Q)
      Apparent (S)
      PF
      Demand [P]
      Energy [P]
      Energy [Q]
      Energy [S]
    ANALYSIS
      Phasor
      Voltage Symmetrical
      Current Symmetrical
      Voltage Unbalance
      Current Unbalance
      Harmonics
      Waveform
    SYSTEM
```

## A2700M SETUP 화면

```text
A2700M
  SETUP
    METER & CTRL
      Voltage
        Wiring Mode
        Ref. Primary Voltage
        PT Primary Voltage(VLL) [V]
        PT Secondary Voltage(VLL) [V]
        Min. Secondary Voltage(VLN) [V]
      Current
        CT Primary Current [A]
        CT Secondary Current [A]
        Ref. Primary Current [A]
        TDD Reference Selection
        Min. Secondary Current [mA]
        Current Direction
      Power
        Phase Power Calculation Method
        Total Power Calculation Method
        PF Sign
        PF value at No-Load
      Demand
        Demand Sub-Interval [min]
        Number of Sub-Interval
        Demand Power Selection
    COMMUNICATION
      Ethernet
        IP Address
        Subnet Mask
        Gateway
        MAC
        TCP Timeout [sec]
        Network Management Mode
      RS-485
        Device Address
        Baud rate
        Parity
        Stop Bit
    EVENT
      Dip [Sag]
        Function
        Start Threshold (VLN)
        End Threshold (VLN)
      Swell
        Function
        Start Threshold (VLN)
        End Threshold (VLN)
    USER INTERFACE
      A2700M LED
      A2700D LED
      A2700D LCD & Buzzer
      Phase Naming
      Temperature Unit Selection
    Maintenance
      Data Clear
      Energy Set
      Test Mode
    Description
    Local Time
    Summer Time
    NTP
    A2700M Redundancy
    Password
```

## A2700D 모드

| 모드 | 역할 |
| --- | --- |
| HOME | 모터 상태 및 계측값 표시, 모터 제어명령 화면 버튼 제공 |
| SETUP | 설정항목 확인 및 변경 |
| EVENT | 이벤트로그 표시 |
| USB | USB 메모리를 통한 제어로직 변경 및 이벤트 레코더 기능 |

## A2700D 버튼

| 버튼 | 동작 |
| --- | --- |
| HOME | HOME TOP 화면 또는 유닛 계측화면으로 이동 |
| SETUP | SETUP TOP 화면 또는 유닛 설정화면으로 이동 |
| EVENT | EVENT TOP 화면 또는 유닛 이벤트화면으로 이동 |
| BACK | 전 화면으로 이동 |

짧은 누름과 긴 누름은 동일하게 동작한다.

## 공통 화면 대비 A2700M/D 매핑

| 공통 영역 | A2700M/D 화면 | 비고 |
| --- | --- | --- |
| Voltage RMS | HOME > VOLTAGE > Line-to-Line / Phase | FS1 UI 판독 경로 |
| Voltage Fundamental | HOME > VOLTAGE > Fundamental | FS5/전압 기본파 계열 |
| Voltage THD | HOME > VOLTAGE > THD | FS5 고조파 계열 |
| Voltage Unbalance | HOME > VOLTAGE > Unbalance / ANALYSIS > Voltage Unbalance | FS6 불평형률 계열 |
| Frequency | HOME > VOLTAGE > Frequency | FS7 주파수 계열 |
| Current RMS | HOME > CURRENT > Phase | FS2 UI 판독 경로 |
| Current Demand | HOME > CURRENT > Demand | FS9 Demand 계열 |
| Current THD/TDD | HOME > CURRENT > THD / TDD | FS5 고조파 계열 |
| Crest Factor / K-Factor | HOME > CURRENT > Crest Factor / K-Factor | 전류 분석 계열 |
| Power | HOME > POWER ENERGY > Active / Reactive / Apparent / PF | FS3 전력 계열 |
| Energy | HOME > POWER ENERGY > Energy [P/Q/S] | FS4 전력량 계열 |
| Phasor | HOME > ANALYSIS > Phasor | 분석 화면 |
| Harmonics | HOME > ANALYSIS > Harmonics | FS5 고조파 계열 |
| Waveform | HOME > ANALYSIS > Waveform | 일반 파형 화면, EVENT 파형과 구분 |

## Coverage 연결 기준

- A2700M/D의 전압 RMS 표시/판독은 `ACCURA-FS1` 하위 UI 커버리지와 연결한다.
- A2700M/D의 전류 RMS 표시/판독은 `ACCURA-FS2` 하위 UI 커버리지와 연결한다.
- 화면 존재 여부만을 독립 커버리지로 만들지 않는다.
- 표시 화면은 관련 REQ/DATA/CALC/SETTING 커버리지의 판독 경로로 사용한다.
