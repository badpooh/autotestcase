# A2700M/D 제품 개요

Source: `docs/A2700/Accura_2700M_D_제품기능.docx`

## 제품 구성

| 모듈 | 역할 | 주요 설명 |
| --- | --- | --- |
| Accura 2700M | 인입유닛 통합모듈 | MCC 인입단 전력계측, 전압/전류 센싱, 모터유닛 데이터 수집, 외부통신 |
| Accura 2700D | 인입유닛 통합 HMI 모듈 | 시스템 전체 관리, 8.5 inch Color TFT LCD Touch Panel, A2700M 설정/표시 |

## Accura 2700M

Accura 2700M은 MCC 인입유닛에 설치되며 스마트 모터매니지먼트 시스템의 마스터 기능을 수행한다.

주요 역할은 다음과 같다.

- 인입선로의 전압/전류를 센싱하여 MCC 전체 사용전력 계측
- 전압 샘플링 데이터를 Accura 2750P[C]로 전송
- Accura 2750P[C]로부터 모터유닛별 계측, 상태, 제어, 이벤트 정보 수집
- Accura 2750LCG를 통해 LOP의 Accura 2750LC[I]와 통신
- Accura 2700D와 내부 전용 통신
- 상위시스템과 외부통신
  - Ethernet 2 ports
  - RS-485 1 port
- Active-Standby 장치이중화 지원

## Accura 2700D

Accura 2700D는 MCC 인입유닛 전면에 설치되는 HMI 모듈이다. Accura 2700M과 통신선으로 연결되며, 통신선을 통해 전원을 공급받는다.

주요 역할은 다음과 같다.

- Accura 2700M의 정보 표시
- Accura 2700M이 수집한 Accura 2750P[C], Accura 2750LC[I]의 계측/제어/상태 정보 표시
- 터치 LCD를 통한 Accura 2700M, Accura 2750P[C], Accura 2750LC[I] 설정
- Accura 2700M 2대 연결을 통한 이중화 구성 지원

## 통신 구조

| 구분 | A2700M 기준 기능 |
| --- | --- |
| 외부 Ethernet | Modbus TCP, 2 ports, Star/Daisy-chain/Ring 결선, RSTP 지원 |
| 외부 RS-485 | 상위시스템 외부통신 1 port |
| HMI DISPLAY | Accura 2700D와 내부 전용 통신 및 전원 공급 |
| Motor Unit | Accura 2750P[C] 연결, UNIT1/UNIT2 2 ports, Ring 통신이중화 |
| LOP | Accura 2750LCG 연결, A2750LCG-1/A2750LCG-2 2 ports |

## 상태 표시

### A2700M LED

| LED | 색 | 의미 |
| --- | --- | --- |
| POWER | Green | 전원 정상 시 점등 |
| DEVICE | Green | Active/Standby 동작 상태 표시 |
| ALARM | Orange | Alarm 발생 시 점등 또는 점멸 |
| FAULT | Red | Fault 발생 시 점등 또는 점멸 |

### A2700D LED

| LED | 색 | 의미 |
| --- | --- | --- |
| EVENT | Orange | Caution 발생 시 점등 또는 점멸 |
| ALARM | Orange | Alarm 발생 시 점등 또는 점멸 |
| FAULT | Red | Fault 발생 시 점등 또는 점멸 |
| ETHERNET | Green | 상위시스템 Ethernet 외부통신 상태 |
| RS-485 | Green | 상위시스템 RS-485 외부통신 상태 |
| COMM | Green | A2700M 및 A2750P[C] 통신 상태 |

## 테스트 관점

- A2700M은 계측/통신/이중화의 중심 모듈이다.
- A2700D는 표시/설정/이벤트 확인의 주요 사용자 경로이다.
- 계측 정확도 TC는 A2700M 터미널 입력과 A2700D 표시/통신 판독 경로를 함께 사용할 수 있다.
- 표시/설정 TC는 A2700D 화면 경로를 제품별 판독/조작 경로로 사용한다.
