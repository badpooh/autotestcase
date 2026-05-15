# Coverage Model Index

이 문서는 Accura 제품공통 커버리지의 모델 ID를 관리한다.  
모델 ID는 Notion/DB/Markdown에서 중복되지 않도록 유지한다.

## ID 규칙

```text
ACCURA-FS{모델번호}-I{항목번호}
```

예:

```text
ACCURA-FS1-I001
ACCURA-FS2-I001
```

## 확정 모델

| Model ID | 모델명 | 범위 | Coverage 문서 | 상태 |
| --- | --- | --- | --- | --- |
| FS1 | 전압 | 전압 RMS, 기본파, THD, 불평형률, 대칭좌표, 전압 결선, PT 환산, 전압 갱신 | `testing/fs1-voltage-rms-coverage.md` | Active |
| FS2 | 전류 | 전류 RMS, 기본파, THD/TDD, 불평형률, 대칭좌표, CT 환산, 전류 갱신 | `testing/fs2-current-rms-coverage.md` | Active |
| FS3 | 전력 | 유효전력, 무효전력, 피상전력, 역률, 전력 계산 설정 | TBD | Active |
| FS4 | 전력량 | 유효전력량, 무효전력량, 피상전력량, 수전/송전/합산/Net | TBD | Active |
| FS5 | 고조파 | 전압/전류 고조파, THD, TDD, 고조파 표시/통신 | TBD | Active |
| FS6 | 불평형률 | 전압/전류 불평형률, NEMA MG1, 대칭좌표 불평형률 | TBD | Active |
| FS7 | 주파수 | 주파수 계측값, 리셋 이후 최대/최소, 갱신 | TBD | Active |
| FS8 | Residual | 잔류전압, 잔류전류 RMS/기본파 | TBD | Active |
| FS9 | Demand | 전류 디맨드, 전력 디맨드, 디맨드 설정 영향 | TBD | Active |
| FS10 | Aggregation | 0.2초/1초/5초/1분/5분/1시간/6시간 aggregation, 최대/최소/평균 | TBD | Active |

## 후보 모델

| Model ID | 후보 모델명 | 예상 범위 | 상태 |
| --- | --- | --- | --- |
| EVT1 | 이벤트 | 계측 이벤트, 전력품질 이벤트, 시스템 이벤트, RMS Trend, Waveform | Candidate |
| UI1 | 공통 UI/표시 | 화면 표시 정책, 단위 표시, 표시 영역, 접근성 | Candidate |


## 작성 규칙

- 새 커버리지 문서를 만들기 전에 이 인덱스에서 Model ID를 먼저 예약한다.
- 이미 사용 중인 Model ID를 다른 기능에 재사용하지 않는다.
- 제품별 TC는 공통 Coverage Model ID를 참조하되, 제품명/스펙값/실행방법은 TC에서 정의한다.
- EVENT에서 발생하는 RMS Trend, Waveform, 이벤트 분석은 별도 EVENT 계열 모델로 분리한다.
