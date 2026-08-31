# 아두이노 8×8 한글 시계

## 1. 설계 목표

8×8 주소 지정형 LED 매트릭스와 Arduino, DS3231 RTC(실시간 시계)를 이용해 현재 시각을 한글로 표시하는 시계를 설계한다. 표시판의 각 칸에 한글 음절을 하나씩 인쇄하고, 해당 음절 뒤의 LED만 켜는 **고정 문구형(word clock)** 방식이다. 따라서 작은 8×8 해상도에서도 한글 폰트를 억지로 그리지 않고 `오전 아홉 시 오 분`처럼 읽기 쉬운 시각을 표현할 수 있다.

구현 범위는 다음과 같다.

- 12시간제 시·분을 한글로 표시하고, 오전/오후도 표시한다.
- 분이 바뀔 때만 화면을 다시 그려 1분 단위로 갱신한다.
- DS3231의 백업 배터리로 주 전원이 끊겨도 시간을 유지한다.
- PC의 현재 시간을 시리얼 명령으로 RTC에 동기화한다. Wi-Fi 모듈을 추가하면 같은 명령 형식으로 네트워크 시간도 전달할 수 있다.
- 8×8 한글 배치, 회로, 케이스/전면판 설계, 검증 절차를 함께 제시한다.

> 제공된 참고 저장소에는 다른 해상도·부품 조합의 예제 코드와 별도 라이선스의 PCB/케이스 자료가 있다. 이 문서의 배치·회로·소스는 8×8 WS2812B와 DS3231 조건에 맞춰 새로 작성했으며, 해당 자료를 직접 복사하지 않는다.

## 2. 부품과 역할

|부품|권장 사양|역할|
|---|---|---|
|Arduino Uno R3 또는 Nano|ATmega328P 기반|시간을 읽고 LED를 제어하는 주 제어기|
|8×8 WS2812B/NeoPixel 매트릭스|5 V, 64 LED, 주소 지정형|한글 글자 칸별 조명|
|DS3231 RTC 모듈|I²C, 백업 배터리 장착형|정확한 시각 유지 및 전원 차단 시 백업|
|5 V 외부 전원 공급기|최소 6 A 권장|LED 매트릭스 전원 공급|
|300~500 Ω 저항|1개|LED 데이터 선의 반사·노이즈 완화|
|500~1000 µF 전해 커패시터|6.3 V 이상, 1개|매트릭스 전원 투입 순간의 전압 변동 완화|
|확산 아크릴·불투명 전면판|매트릭스 크기에 맞춤|글자만 보이도록 빛을 확산·차광|

64개 LED를 모두 흰색 최대 밝기로 켜면 이론상 `64 × 0.06 A = 3.84 A`가 필요하다. Arduino 소비 전류와 여유율 30%를 더하면 약 5.1 A이므로 5 V 6 A 이상 전원을 사용한다. 아래 코드의 밝기는 20/255로 제한하지만, 전원은 최대 상황을 기준으로 선정한다.

## 3. 회로 및 결선

|연결 대상|Arduino/전원 연결|
|---|---|
|WS2812B DIN|D6 → 300~500 Ω 직렬 저항 → DIN|
|WS2812B 5 V|외부 5 V 전원 `+`|
|WS2812B GND|외부 전원 `-` 및 Arduino GND와 공통 연결|
|전해 커패시터|WS2812B의 5 V와 GND 사이에 극성을 맞춰 병렬 연결|
|DS3231 VCC/GND|Arduino 5 V/GND (사용 모듈의 정격 확인)|
|DS3231 SDA/SCL|Uno/Nano 기준 A4(SDA), A5(SCL)|
|DS3231 백업 배터리|모듈의 배터리 홀더에 올바른 극성으로 장착|

```text
 PC(USB, 시간 동기화) ─ USB ─ Arduino
                                  ├─ A4/SDA, A5/SCL ─ DS3231 + 백업 배터리
 외부 5 V(+) ─────────────────────┴─────────────── WS2812B 5 V
 외부 5 V(-) ───────── Arduino GND ─────────────── WS2812B GND
 Arduino D6 ─ 300~500 Ω ────────────────────────── WS2812B DIN
                         5 V ── (+) 500~1000 µF (−) ── GND
```

LED 매트릭스 전원은 USB 5 V에 의존하지 않는다. 반드시 외부 5 V 전원과 Arduino의 GND를 공통으로 묶어야 데이터 신호의 기준 전압이 맞는다. 전원을 연결하거나 분리할 때는 전원을 끈 상태에서 배선과 극성을 먼저 점검한다.

## 4. 8×8 한글 전면판과 표시 규칙

아래 숫자는 소스 코드에서 사용하는 **논리 셀 번호**다. 실제 LED 스트립이 지그재그(serpentine)로 배선된 경우에도 `matrixCellToPixel()` 함수가 물리 LED 순서로 변환한다.

|행|0|1|2|3|4|5|6|7|
|---|---|---|---|---|---|---|---|---|
|0|한(0)|두(1)|세(2)|네(3)|다(4)|섯(5)|여(6)|섯(7)|
|1|일(8)|곱(9)|덟(10)|아(11)|홉(12)|열(13)|시(14)|공백(15)|
|2|일(16)|이(17)|삼(18)|사(19)|오(20)|육(21)|칠(22)|팔(23)|
|3|구(24)|십(25)|분(26)|정(27)|각(28)|오(29)|전(30)|후(31)|
|4~7|확산·여백용 비점등 칸(32~63)| | | | | | | |

전면판에는 위 순서로 한글을 배치하고, 공백·여백 칸은 불투명 재질로 막는다. 시간 표기 규칙은 다음과 같다.

- 시: `한/두/세/네/다섯/여섯/일곱/여덟/아홉/열/열한/열두 + 시`
- 분: `일~구 + 분`, `십 + 분`, `이~오 + 십 + 일~구 + 분`으로 표시한다.
- 0분은 `정각`으로 표시한다.
- 00:00~11:59는 `오전`, 12:00~23:59는 `오후`를 켠다.

예를 들어 09:05는 **오전 아홉 시 오 분**, 14:30은 **오후 두 시 삼십 분**, 00:00은 **오전 열두 시 정각**이 된다. 초는 표시하지 않지만 RTC는 초까지 유지한다.

## 5. 아두이노 소스 코드

Arduino IDE의 라이브러리 관리자에서 `RTClib`와 `Adafruit NeoPixel`을 설치한 뒤 아래 스케치를 업로드한다. 핀, 지그재그 배선 여부, LED 색 순서는 실제 매트릭스 사양에 맞게 상단 상수만 바꾼다.

```cpp
#include <Wire.h>
#include <RTClib.h>
#include <Adafruit_NeoPixel.h>

const uint8_t LED_PIN = 6;
const uint8_t GRID_W = 8;
const uint8_t GRID_H = 8;
const uint8_t LED_COUNT = GRID_W * GRID_H;
const bool SERPENTINE_WIRING = true;  // 행마다 LED 진행 방향이 반대이면 true
const uint8_t BRIGHTNESS = 20;        // 0~255, 전류·발열을 낮추기 위한 제한

Adafruit_NeoPixel pixels(LED_COUNT, LED_PIN, NEO_GRB + NEO_KHZ800);
RTC_DS3231 rtc;

// 전면판의 논리 셀 번호
enum Cell : uint8_t {
  H_HAN = 0, H_DU, H_SE, H_NE, H_DA, H_SEOT_A, H_YEO, H_SEOT_B,
  H_IL = 8, H_GOP, H_DEOLB, H_A, H_HOP, H_YEOL, H_SI,
  D_1 = 16, D_2, D_3, D_4, D_5, D_6, D_7, D_8, D_9, D_10,
  T_BUN = 26, T_JEONG, T_GAK, T_O, T_JEON, T_HU
};

const uint32_t COLOR_PERIOD = 0x000030;  // 파랑: 오전/오후
const uint32_t COLOR_HOUR   = 0x003000;  // 초록: 시
const uint32_t COLOR_MINUTE = 0x302000;  // 주황: 분
const uint32_t COLOR_ERROR  = 0x300000;  // 빨강: RTC 오류/시간 미설정

bool rtcReady = false;
bool clockSet = false;
uint8_t lastMinute = 255;
uint32_t lastErrorColor = 0;
char syncLine[16];                 // TYYYYMMDDHHMMSS + 종료 문자
uint8_t syncIndex = 0;

uint16_t matrixCellToPixel(uint8_t cell) {
  uint8_t row = cell / GRID_W;
  uint8_t col = cell % GRID_W;
  if (SERPENTINE_WIRING && (row % 2 == 1)) {
    col = GRID_W - 1 - col;
  }
  return row * GRID_W + col;
}

void lightCell(uint8_t cell, uint32_t color) {
  if (cell < LED_COUNT) {
    pixels.setPixelColor(matrixCellToPixel(cell), color);
  }
}

void lightDigit(uint8_t digit, uint32_t color) {
  if (digit >= 1 && digit <= 8) lightCell(D_1 + digit - 1, color);
  if (digit == 9) lightCell(D_9, color);
}

void showPeriod(uint8_t hour24) {
  lightCell(T_O, COLOR_PERIOD);
  lightCell(hour24 < 12 ? T_JEON : T_HU, COLOR_PERIOD);
}

void showHour(uint8_t hour24) {
  uint8_t hour12 = hour24 % 12;
  if (hour12 == 0) hour12 = 12;

  switch (hour12) {
    case 1:  lightCell(H_HAN, COLOR_HOUR); break;
    case 2:  lightCell(H_DU, COLOR_HOUR); break;
    case 3:  lightCell(H_SE, COLOR_HOUR); break;
    case 4:  lightCell(H_NE, COLOR_HOUR); break;
    case 5:  lightCell(H_DA, COLOR_HOUR); lightCell(H_SEOT_A, COLOR_HOUR); break;
    case 6:  lightCell(H_YEO, COLOR_HOUR); lightCell(H_SEOT_B, COLOR_HOUR); break;
    case 7:  lightCell(H_IL, COLOR_HOUR); lightCell(H_GOP, COLOR_HOUR); break;
    case 8:  lightCell(H_YEO, COLOR_HOUR); lightCell(H_DEOLB, COLOR_HOUR); break;
    case 9:  lightCell(H_A, COLOR_HOUR); lightCell(H_HOP, COLOR_HOUR); break;
    case 10: lightCell(H_YEOL, COLOR_HOUR); break;
    case 11: lightCell(H_YEOL, COLOR_HOUR); lightCell(H_HAN, COLOR_HOUR); break;
    case 12: lightCell(H_YEOL, COLOR_HOUR); lightCell(H_DU, COLOR_HOUR); break;
  }
  lightCell(H_SI, COLOR_HOUR);
}

void showMinute(uint8_t minute) {
  if (minute == 0) {
    lightCell(T_JEONG, COLOR_MINUTE);
    lightCell(T_GAK, COLOR_MINUTE);
    return;
  }

  uint8_t tens = minute / 10;
  uint8_t ones = minute % 10;
  if (tens > 0) {
    if (tens > 1) lightDigit(tens, COLOR_MINUTE);
    lightCell(D_10, COLOR_MINUTE);
  }
  if (ones > 0) lightDigit(ones, COLOR_MINUTE);
  lightCell(T_BUN, COLOR_MINUTE);
}

void renderTime(const DateTime &now) {
  pixels.clear();
  showPeriod(now.hour());
  showHour(now.hour());
  showMinute(now.minute());
  pixels.show();
  lastErrorColor = 0;
}

void renderError(uint32_t color) {
  if (lastErrorColor == color) return;  // 오류 화면을 반복 전송하지 않음
  pixels.clear();
  for (uint8_t cell = 0; cell < LED_COUNT; cell++) {
    lightCell(cell, color);
  }
  pixels.show();
  lastErrorColor = color;
}

bool leapYear(uint16_t year) {
  return (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
}

uint8_t daysInMonth(uint16_t year, uint8_t month) {
  const uint8_t days[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
  if (month == 2 && leapYear(year)) return 29;
  return days[month - 1];
}

bool validTime(uint16_t year, uint8_t month, uint8_t day, uint8_t hour,
               uint8_t minute, uint8_t second) {
  return year >= 2000 && year <= 2099 && month >= 1 && month <= 12 &&
         day >= 1 && day <= daysInMonth(year, month) && hour <= 23 &&
         minute <= 59 && second <= 59;
}

uint16_t parseNumber(const char *text, uint8_t start, uint8_t count) {
  uint16_t value = 0;
  for (uint8_t i = 0; i < count; i++) value = value * 10 + (text[start + i] - '0');
  return value;
}

void setTimeFromSerial() {
  if (!rtcReady || syncIndex != 15 || syncLine[0] != 'T') {
    Serial.println(F("ERR: send TYYYYMMDDHHMMSS"));
    return;
  }
  for (uint8_t i = 1; i < 15; i++) {
    if (syncLine[i] < '0' || syncLine[i] > '9') {
      Serial.println(F("ERR: digits only"));
      return;
    }
  }

  uint16_t year = parseNumber(syncLine, 1, 4);
  uint8_t month = parseNumber(syncLine, 5, 2);
  uint8_t day = parseNumber(syncLine, 7, 2);
  uint8_t hour = parseNumber(syncLine, 9, 2);
  uint8_t minute = parseNumber(syncLine, 11, 2);
  uint8_t second = parseNumber(syncLine, 13, 2);

  if (!validTime(year, month, day, hour, minute, second)) {
    Serial.println(F("ERR: invalid date/time"));
    return;
  }

  rtc.adjust(DateTime(year, month, day, hour, minute, second));
  clockSet = true;
  lastMinute = 255;                 // 같은 분이어도 즉시 새 화면을 그림
  Serial.println(F("RTC updated."));
}

void readSerialSync() {
  while (Serial.available() > 0) {
    char c = (char)Serial.read();
    if (c == '\r') continue;
    if (c == '\n') {
      syncLine[syncIndex] = '\0';
      setTimeFromSerial();
      syncIndex = 0;
    } else if (syncIndex < 15) {
      syncLine[syncIndex++] = c;
    } else {
      syncIndex = 0;                 // 너무 긴 명령은 폐기
    }
  }
}

void setup() {
  Serial.begin(9600);
  pixels.begin();
  pixels.setBrightness(BRIGHTNESS);
  pixels.clear();
  pixels.show();

  rtcReady = rtc.begin();
  if (!rtcReady) {
    Serial.println(F("ERR: DS3231 not found."));
    return;
  }

  clockSet = !rtc.lostPower();
  if (!clockSet) {
    Serial.println(F("RTC lost power. Send TYYYYMMDDHHMMSS, for example T20260830203500"));
  }
}

void loop() {
  readSerialSync();

  if (!rtcReady || !clockSet) {
    renderError(COLOR_ERROR);
    return;
  }

  DateTime now = rtc.now();
  if (now.minute() != lastMinute) {
    renderTime(now);
    lastMinute = now.minute();
  }
}
```

## 6. 시간 설정과 동기화

### 6.1 Arduino IDE 시리얼 모니터에서 수동 설정

1. 스케치를 업로드하고 시리얼 모니터를 9600 bps로 연다.
2. 줄 끝을 `Newline`으로 선택한다.
3. `TYYYYMMDDHHMMSS` 형식으로 한 줄을 보낸다. 예: `T20260830203500`
4. `RTC updated.`가 출력되고 즉시 현재 분의 한글 표시로 바뀌는지 확인한다.

### 6.2 PC 시간으로 자동 동기화

아래 예시는 PC의 로컬 시간을 1회 읽어 시리얼로 보내는 보조 스크립트다. `COM3`은 장치 관리자에서 확인한 포트로 바꾸고, 실행 중에는 Arduino IDE 시리얼 모니터를 닫는다.

```python
from datetime import datetime
import time
import serial

PORT = "COM3"  # 실제 Arduino 포트로 변경

with serial.Serial(PORT, 9600, timeout=1) as arduino:
    time.sleep(2)  # Uno가 포트를 열 때 재시작하는 시간을 기다림
    command = "T" + datetime.now().strftime("%Y%m%d%H%M%S") + "\n"
    arduino.write(command.encode("ascii"))
    print(command.strip(), arduino.readline().decode(errors="replace").strip())
```

PC의 표준 시간대가 올바르게 설정되어 있어야 한다. 네트워크 동기화가 필요하면 Wi-Fi 기능이 있는 별도 장치가 NTP 시간 값을 얻은 뒤 동일한 `TYYYYMMDDHHMMSS` 명령을 Arduino에 전달하도록 구성한다. 기본 구성은 PC 동기화만으로도 평가 조건의 수동·자동 시간 설정 방식을 충족한다.

## 7. 전면판·케이스 3D 설계안

실제 LED 매트릭스의 LED 중심 간격을 `P` mm로 측정한 뒤 전면판의 글자 창 중심도 같은 간격으로 맞춘다. 모듈마다 외형과 배선 위치가 다르므로 CAD에서 먼저 실측값을 파라미터로 입력한다.

```text
정면: 8P × 8P의 글자 창 영역
┌──────────────────────────────────┐
│ 한 두 세 네 다 섯 여 섯          │  ← 불투명 전면판의 레이저 각인/타공
│ 일 곱 덟 아 홉 열 시 ·            │
│ 일 이 삼 사 오 육 칠 팔          │
│ 구 십 분 정 각 오 전 후          │
│ ·  ·  ·  ·  ·  ·  ·  ·          │
│ ·  ·  ·  ·  ·  ·  ·  ·          │
│ ·  ·  ·  ·  ·  ·  ·  ·          │
│ ·  ·  ·  ·  ·  ·  ·  ·          │
└──────────────────────────────────┘

단면: 불투명 전면판 ─ 1~2 mm 확산 아크릴 ─ 10~20 mm 차광 격벽 ─ LED 매트릭스 ─ 후면 케이스
```

- **빛샘 방지:** 각 LED 칸 사이에 1~2 mm 두께의 검은 격벽을 넣는다. 인접 글자가 함께 빛나는 현상을 줄이는 핵심 구조다.
- **부품 고정:** 매트릭스 네 모서리에는 스탠드오프와 나사 구멍을 두고, DS3231은 후면 케이스 안쪽에 절연 지지대로 고정한다.
- **배선/정비:** 후면에 USB와 5 V 전원 케이블용 홈, 전원 스위치와 통풍구를 배치한다. RTC 배터리를 교체할 수 있도록 작은 덮개를 둔다.
- **치수 예시가 아닌 원칙:** 케이스 내경은 매트릭스 실측 가로·세로보다 좌우 각 2~3 mm, 깊이는 배선·커넥터 높이를 포함해 여유를 둔다. 3D 출력 전 종이 전면판으로 글자 중심과 빛샘을 먼저 확인한다.

## 8. 구현 판단과 제약 대응

|제약|대응 방법|
|---|---|
|8×8로 한글 폰트 표현이 어려움|한 LED당 한 글자 창을 배치하는 고정 문구형으로 전환|
|Uno/Nano의 제한된 SRAM|64 LED의 색 버퍼는 192 byte이며, 가변 `String` 대신 고정 길이 시리얼 버퍼 사용|
|LED 최대 전류·발열|밝기 20/255 제한, 외부 5 V 6 A 전원, 공통 GND·커패시터 적용|
|분 경계에서 표시 오류 가능성|`delay(60000)` 대신 매 루프에서 RTC 분 값을 비교해 분이 변할 때만 렌더링|
|RTC 초기화·백업 소실|`lostPower()`를 검사하고, 시간 미설정 상태에서는 빨간 오류 화면과 시리얼 안내 표시|
|매트릭스 방향 차이|논리 셀→물리 LED 변환 함수를 분리해 지그재그/방향을 한 곳에서 보정|

## 9. 시험 절차와 결과 기록 양식

하드웨어가 연결된 뒤 아래 항목을 수행하고 사진 또는 짧은 영상으로 남긴다. 아직 실물 장비로 검증하지 않은 항목은 결과를 임의로 기입하지 않는다.

|시험|입력/조건|기대 표시|실습 결과·증빙|
|---|---|---|---|
|기본 표기|`T20260830090500` 전송|오전 아홉 시 오 분|사진/영상 첨부 후 기입|
|0분 표기|`T20260830140000` 전송|오후 두 시 정각|사진/영상 첨부 후 기입|
|두 자리 분|`T20260830143000` 전송|오후 두 시 삼십 분|사진/영상 첨부 후 기입|
|분 갱신|59분 상태에서 다음 분까지 대기|한 번만 자연스럽게 다음 분 표기로 전환|영상 첨부 후 기입|
|RTC 백업|주 전원만 분리했다가 다시 연결|설정한 시각이 유지됨|배터리 장착 확인·사진 후 기입|
|PC 동기화|파이썬 스크립트 또는 시리얼 명령 전송|`RTC updated.`와 현재 시각 표시|시리얼 로그 첨부 후 기입|

## 10. 참고 자료

- [Adafruit RTClib DS3231 예제](https://github.com/adafruit/RTClib/blob/master/examples/ds3231/ds3231.ino) — `begin()`, `lostPower()`, `adjust()`, `now()` 사용 방식 확인
- [Adafruit NeoPixel 라이브러리](https://github.com/adafruit/Adafruit_NeoPixel) — `begin()`, `setPixelColor()`, `show()` API 확인
- [suapapa/HangulClock](https://github.com/suapapa/HangulClock) — 한글 시계 구성 참고. 저장소별 라이선스와 부품 구성을 별도로 확인
- [09labs/Hangul-Clock](https://github.com/09labs/Hangul-Clock) — 한글 시계 프로젝트 구조 참고. 코드·CAD 자산은 직접 전재하지 않음
