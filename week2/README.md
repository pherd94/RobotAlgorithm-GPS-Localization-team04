# Week 2 — GPS 데이터 획득과 칼만 필터 위치 추정

Arduino Mega에 GPS 모듈을 연결해 위도, 경도, 고도를 읽고, MATLAB에서 칼만 필터로 위치를 추정해 캠퍼스 지도 위에 그립니다.

## 준비물

Arduino Mega 2560, M5Stack GPS 모듈(AT6668), USB 케이블이 필요합니다. 배선은 검정 GND, 빨강 5V, 노랑 TX1(18), 흰색 RX1(19)입니다.

## 실행 방법

```bash
git clone https://github.com/pherd94/RobotAlgorithm-GPS-Localization-team04.git
cd RobotAlgorithm-GPS-Localization-team04/week2/src
```

1. Arduino IDE에서 `GPS_LLA/GPS_LLA.ino`를 열고 보드를 Arduino Mega 2560으로 고른 뒤 업로드합니다. 시리얼 모니터(115200 baud)에 `[위도, 경도, 고도]`가 1초마다 나옵니다. 실내에서는 `[NaN, NaN, NaN]`이 나옵니다.
2. 시리얼 모니터를 닫습니다. MATLAB과 포트를 같이 쓸 수 없습니다.
3. `GPS_KalmanFilter_HW/main.m`의 `port`를 Arduino IDE의 도구 > 포트에 보이는 이름으로 바꿉니다. Windows는 `'COM14'`, macOS는 `'/dev/cu.usbmodem1101'` 같은 형태입니다.
4. MATLAB에서 `GPS_KalmanFilter_HW/main.m`을 열고 실행(F5)합니다. 현재 폴더가 다르다고 물으면 "폴더 변경"을 누릅니다. 명령 창에서 실행하려면 clone한 폴더에서 아래처럼 입력합니다.

```matlab
cd RobotAlgorithm-GPS-Localization-team04/week2/src/GPS_KalmanFilter_HW
main
```

하늘이 트인 실외에서 실행해야 위치가 잡힙니다. 별 궤적을 기록하려면 실행 전에 `main.m`의 `logFile`을 `'star_log.csv'`로 바꿉니다.

지도 창에 회색 선(원래 GPS), 파란 점(잡음을 더한 센서 값), 빨간 선과 원(칼만 필터 추정과 95% 범위)이 그려집니다. 창을 닫으면 끝납니다.

## 개발 환경

| 항목 | 버전 |
| --- | --- |
| OS | macOS / Windows / Linux |
| Arduino | Arduino IDE 2.x |
| MATLAB | R2019b 이상 (R2025b에서 확인) |

## 하이퍼 파라미터

모두 `main.m`에 있고 과제에서 받은 값 그대로입니다.

| 변수 | 값 | 뜻 |
| --- | --- | --- |
| `sampleTime` | 1 | 데이터 획득 주기(초) |
| `noiseStd` | 2.5 | GPS 값에 일부러 더하는 잡음의 표준편차(m) |
| `sensor_Std` | 3.0 | 센서 노이즈 표준편차(m). R = sensor_Std² · I |
| `system_Std` | 0.5 | 시스템 노이즈 표준편차(m/s²). Q = G Gᵀ · system_Std² |
| `viewSize` | 200 | 지도 화면 한 변의 길이(m) |

상태는 `[x; y; vx; vy]`이고 등속 모델을 씁니다. 초기값은 첫 센서 값과 속도 0, 초기 공분산은 `diag([sensor_Std², sensor_Std², 1, 1])`입니다.

## 파일

| 경로 | 내용 |
| --- | --- |
| `src/GPS_LLA/GPS_LLA.ino` | GPS의 NMEA(GGA) 문장을 읽어 `[위도, 경도, 고도]`로 출력하는 스케치 |
| `src/GPS_KalmanFilter_HW/main.m` | GPS 읽기, 잡음 추가, 칼만 필터, 지도 그리기 |
| `src/GPS_KalmanFilter_HW/campus.geojson` | 캠퍼스 지도 데이터 |
