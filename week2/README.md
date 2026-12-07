# 2주차 · 칼만 필터로 캠퍼스 안 내 위치 찾기

아두이노 Mega 2560에 연결한 GPS 모듈에서 위도·경도를 받아, MATLAB에서 일부러 잡음을 더한 뒤 칼만 필터로 위치를 다시 추정하고 캠퍼스 지도 위에 그립니다.

- 회색 선: 원래 GPS 위치 (기준)
- 파란 점: 원래 GPS에 잡음(표준편차 2.5 m)을 더한 센서 값
- 빨간 선과 원: 칼만 필터 추정 위치와 95% 범위

## 폴더 구조

```
week2/
├── README.md
├── src/
│   ├── GPS_LLA/
│   │   └── GPS_LLA.ino              # GPS 문장에서 [위도, 경도, 고도]만 뽑아 시리얼로 출력
│   └── GPS_KalmanFilter_HW/
│       ├── main.m                   # 실행 파일: 잡음 추가 → 칼만 필터 → 지도 표시
│       ├── ArduinoReader.m          # 시리얼 포트에서 한 줄씩 읽기
│       ├── GpsLLA.m                 # "[위도, 경도, 고도]" 문자열 → 숫자 3개
│       ├── load_campus_map.m        # campus.geojson 읽기
│       ├── draw_campus_map.m        # 건물·길 그리기
│       ├── latlon_to_xy.m           # 위도·경도 → 지도 좌표 (m)
│       ├── xy_to_latlon.m           # 지도 좌표 (m) → 위도·경도
│       └── campus.geojson           # 캠퍼스 지도 데이터
└── reports/
    ├── team27_week2_star_log.csv    # 별 궤적 기록
    └── figures/
        ├── team27_week2_run30s.mp4  # 30초 실행 영상
        └── team27_week2_star.png    # 별 궤적 캡처
```

## 준비물과 환경

- Arduino Mega 2560, M5Stack GPS/BDS Unit v1.1 (AT6668)
- Arduino IDE 2.x
- MATLAB R2019b 이상 (`serialport` 사용)
- OS: Windows 또는 Linux

## 배선

| GPS 선 | Arduino Mega 핀 |
|---|---|
| 검정 | GND |
| 빨강 | 5V |
| 노랑 | TX1 (18번) |
| 흰색 | RX1 (19번) |

## 실행 방법

### 0. 저장소 받기

```bash
git clone https://github.com/itsjiyunbro/RobotAlgorithm-GPS-Localization-team27.git
```

### 1. 아두이노에 GPS 스케치 올리기

1. Arduino IDE에서 `RobotAlgorithm-GPS-Localization-team27/week2/src/GPS_LLA/GPS_LLA.ino`를 엽니다.
2. 도구 > 보드에서 **Arduino Mega 2560**, 도구 > 포트에서 아두이노가 연결된 포트를 고릅니다.
3. 업로드한 뒤 시리얼 모니터를 **115200 baud**로 열면 `[위도, 경도, 고도]`가 나옵니다. 실내에서는 `[NaN, NaN, NaN]`이 정상입니다.
4. 확인했으면 **시리얼 모니터를 닫습니다.** 열려 있으면 MATLAB이 포트를 쓸 수 없습니다.

### 2. MATLAB에서 칼만 필터 실행

1. `week2/src/GPS_KalmanFilter_HW/main.m` 26행의 `port`를 자기 포트로 바꿉니다.
   - 예: Windows `'COM5'`, Linux `'/dev/ttyACM0'`
   - 포트 이름은 Arduino IDE의 도구 > 포트, 또는 MATLAB 명령 창의 `serialportlist("available")`로 확인합니다.
2. MATLAB의 현재 폴더를 `git clone`을 실행한 폴더로 두고, 명령 창에 입력합니다.

   ```matlab
   cd(fullfile('RobotAlgorithm-GPS-Localization-team27', 'week2', 'src', 'GPS_KalmanFilter_HW'))
   main
   ```

3. 하늘이 트인 실외에서 실행해야 위치가 잡힙니다. 지도 창을 닫으면 끝납니다.

> Linux에서 포트 권한 오류가 나면 `sudo usermod -aG dialout $USER`를 실행하고 다시 로그인합니다.

### 3. 별 궤적 기록하기

1. `main.m` 29행을 `logFile  = 'star_log.csv';`로 바꾸고 실행합니다.
2. 실행한 폴더(`week2/src/GPS_KalmanFilter_HW`)에 `star_log.csv`가 생기고, 1초마다 한 줄씩 쌓입니다. 같은 이름의 파일이 있으면 그 뒤에 이어 씁니다.
3. 열 순서: 시각, 원래 GPS 위도·경도·고도, 센서 위도·경도, 칼만 추정 위도·경도, 추정 표준편차(m)

## 결과

- 30초 실행 영상: [team27_week2_run30s.mp4](reports/figures/team27_week2_run30s.mp4)
- 별 궤적 기록: [team27_week2_star_log.csv](reports/team27_week2_star_log.csv)

![별 궤적](reports/figures/team27_week2_star.png)

## 지도 데이터

`campus.geojson`: Map data © OpenStreetMap contributors, ODbL (https://www.openstreetmap.org/copyright)
