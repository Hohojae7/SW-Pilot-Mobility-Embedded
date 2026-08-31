# 아두이노 GPIO와 LED 제어: NeoPixel로 S.O.S 신호 반복하기

## 1. 목표와 범위

이 실습은 Arduino UNO R3를 기준으로 GPIO의 디지털 출력 기능을 이용해 NeoPixel LED에 모스 부호 **S.O.S (`... --- ...`)**를 무한 반복해 표시하는 프로그램을 작성한다. 동시에 여러 NeoPixel을 쓸 때 Arduino GPIO나 USB 5 V 핀에서 LED 전력을 직접 공급하지 않고, 정격에 맞는 별도 5 V DC 어댑터를 선택하는 방법도 다룬다.

> 실제 보드·LED 스트립을 이 문서 작성 환경에서 연결하거나 업로드한 것은 아니다. 코드·결선·전력 산정은 실습을 위한 설계이며, 실행 결과·측정값·스크린샷은 10장의 기록표에 실제 실습 후 기입한다.

## 2. GPIO와 LED 제어의 기본

GPIO(General Purpose Input/Output)는 MCU가 필요에 따라 입력 또는 출력으로 사용할 수 있는 범용 핀이다. Arduino 스케치에서는 다음 명령어를 주로 사용한다.

| 명령어 | 기능 | 예 |
|---|---|---|
| `pinMode(pin, OUTPUT)` | 핀을 디지털 출력으로 설정 | LED·릴레이 드라이버에 제어 신호를 낼 때 |
| `pinMode(pin, INPUT / INPUT_PULLUP)` | 핀을 디지털 입력으로 설정 | 버튼·리미트 스위치 같은 입력을 읽을 때 |
| `digitalWrite(pin, HIGH / LOW)` | 출력 핀을 논리 High/Low로 설정 | 일반 LED 켜기·끄기, 외부 드라이버 Enable |
| `digitalRead(pin)` | 디지털 입력 상태를 읽음 | 버튼이 눌렸는지 확인 |
| `analogRead(pin)` | ADC로 아날로그 전압을 수치로 읽음 | 조도·가변저항·온도 센서 값 읽기 |
| `delay(ms)` | 지정 시간 동안 대기 | 단순 모스 신호의 점·선 시간 표현 |
| `millis()` | 부팅 후 경과 시간(ms)을 반환 | 다른 작업을 막지 않는 비차단 타이밍 구현 |

일반 LED는 디지털 핀과 전류 제한 저항으로 제어할 수 있다. NeoPixel(WS2812 계열 등 주소 지정 RGB LED)은 5 V, GND, DIN 세 선을 쓰며, GPIO는 `DIN`으로 데이터 신호만 보낸다. LED 전력은 GPIO가 아니라 별도 전원에서 공급한다.

## 3. 모스 부호 S.O.S 알고리즘

모스 부호에서 점(dot)의 길이를 1시간 단위로 두면 선(dash)은 점의 3배다. 같은 글자 안의 기호 사이 간격은 1단위, 글자 사이 간격은 3단위, 단어 사이 간격은 7단위다.

| 기호/간격 | 시간 단위 | 이 예제의 시간 (`DOT_MS = 200`) |
|---|---:|---:|
| 점 `.` | 1 | 200 ms 점등 |
| 선 `-` | 3 | 600 ms 점등 |
| 같은 글자 안 기호 간 OFF | 1 | 200 ms 소등 |
| 글자 사이 OFF | 3 | 600 ms 소등 |
| S.O.S 한 묶음 뒤 OFF | 7 | 1400 ms 소등 |

S는 `...`, O는 `---`이므로 전체 알고리즘은 다음과 같다.

```text
반복:
  점 3회 → 글자 간격
  선 3회 → 글자 간격
  점 3회 → 단어 간격
```

함수 `mark()`는 하나의 점 또는 선을 출력한 뒤 기본 1단위 OFF 간격을 포함한다. 따라서 S나 O의 마지막 기호 뒤에는 부족한 OFF 시간만 추가해 전체 글자 간격 3단위를 맞춘다.

## 4. 부품과 결선 원칙

### 4.1 부품 예시

| 부품 | 예시 사양/수량 | 역할 |
|---|---|---|
| Arduino UNO R3 | 1개 | GPIO 데이터 신호 생성·프로그램 실행 |
| WS2812B 호환 NeoPixel 스트립/링 | 예: 8픽셀 | S.O.S 시각 출력 |
| 5 V DC 어댑터 | 계산 결과 이상, 예: 5 V 1 A 이상 | NeoPixel 전용 전원 |
| 데이터 저항 | 300~500 Ω, 1개 | 첫 NeoPixel DIN 앞의 데이터 신호 보호·반사 완화 |
| 전해 커패시터 | 500~1000 µF, 6.3 V 이상, 1개 | LED 전원 입력의 순간 전류 변화 완화 |
| USB 데이터 케이블 | 1개 | Arduino 업로드·보드 전원 |
| 점퍼선/단자대 | 필요 수량 | 저전압 연결 |

NeoPixel 제품마다 전원·데이터 패드 순서와 입력 방향이 다르다. 반드시 스트립에 인쇄된 `5V`, `GND`, `DIN`/`DI`와 데이터 방향 화살표를 확인한다. 그림이나 다른 모델의 색상 배열만 보고 연결하지 않는다.

### 4.2 저전압 결선 개념

```text
Arduino D6 ── 300~500 Ω ── NeoPixel DIN  (데이터)
Arduino GND ───────────── NeoPixel GND ── 5 V 어댑터 (-)
5 V 어댑터 (+) ────────── NeoPixel +5V

커패시터: NeoPixel +5V와 GND 사이, LED 전원 입력 가까이에 연결
Arduino: USB로 PC에 연결해 업로드·전원 공급(별도 전원 구성은 보드 문서에 따라 검토)
```

여기서 가장 중요한 연결은 **공통 GND**다. Arduino와 NeoPixel이 서로 다른 전원을 쓰더라도 기준 전위가 공유되지 않으면 데이터 신호를 올바르게 해석하지 못할 수 있다. 반면 어댑터의 +5 V를 GPIO나 임의의 Arduino 핀에 연결하면 안 된다.

안전을 위해 다음을 지킨다.

- 어댑터를 AC 콘센트에서 분리한 상태로 저전압 배선을 먼저 점검한다.
- 큰 전원 또는 긴 스트립에서는 커패시터와 데이터 저항을 사용하고, 데이터선보다 GND를 먼저 연결한다.
- UNO R3는 5 V 로직을 사용하지만, 3.3 V 보드에서 5 V NeoPixel을 제어하면 별도의 레벨 시프터가 필요할 수 있다.
- 단락·역극성·피복 손상·과열이 없는지 확인하고, 처음에는 낮은 밝기와 적은 픽셀로 시험한다.
- 상용 AC 구간이나 고전력 전원 내부를 다루지 않는다. 전원 어댑터는 정격·인증된 완제품을 사용한다.

## 5. 외부 어댑터 전력 산정

### 5.1 왜 별도 전원이 필요한가

NeoPixel 하나는 모든 RGB 채널을 최대 밝기 흰색으로 켰을 때 최대 약 60 mA를 소비할 수 있다. 여러 픽셀을 Arduino의 5 V 핀이나 GPIO에서 공급하면 전압 강하, 보드 리셋, 과열 또는 손상이 생길 수 있다. 이 예제는 실제로 낮은 밝기의 녹색만 사용하지만, 어댑터는 소프트웨어 오류·설정 변경까지 고려한 **최대 전류 기준**으로 선정한다.

### 5.2 예: 8픽셀 NeoPixel의 보수적 계산

```text
NeoPixel 최대 전류 = 픽셀 수 × 픽셀당 최대 전류
                     = 8 × 0.060 A = 0.480 A

Arduino 및 여유 전류 = 0.100 A  (설계 여유값)
안전 여유 30% 적용   = (0.480 A + 0.100 A) × 1.30
                     = 0.754 A
```

따라서 8픽셀 구성에는 **정격 5 V, 최소 1 A 이상**의 안정화된 DC 어댑터를 선택한다. 확장·전압 강하·추가 부하를 고려하면 5 V 2 A 제품을 사용해도 되며, 전압이 반드시 5 V인지 확인해야 한다. 어댑터의 전류 정격이 더 큰 것은 문제가 아니다. 부하는 필요한 전류만 끌어가지만, 정격보다 높은 전압은 NeoPixel을 손상시킬 수 있다.

| 픽셀 수 | NeoPixel 최악 전류만 계산 | 0.1 A 보드 여유 + 30%를 포함한 최소 설계 전류 | 권장 예 |
|---:|---:|---:|---|
| 1 | 0.060 A | 약 0.21 A | 5 V 0.5 A 이상 |
| 8 | 0.480 A | 약 0.75 A | 5 V 1 A 이상 |
| 16 | 0.960 A | 약 1.38 A | 5 V 2 A 이상 |
| 30 | 1.800 A | 약 2.47 A | 5 V 3 A 이상 |

이 값은 설계 추정값이다. 실제 소비전력은 픽셀 모델, RGB 색, 밝기, 애니메이션, 배선 손실에 따라 달라진다. 장시간 설치나 많은 픽셀에서는 전원선을 여러 지점에 분배해 전압 강하도 검토한다.

### 5.3 실제 소비전력 측정 방법

1. 220 V가 아닌 **어댑터의 5 V DC 출력 구간**에서만 측정한다.
2. 멀티미터 또는 DC 전력계를 어댑터와 NeoPixel 전원 사이에 적절히 연결해 전압·전류를 확인한다.
3. 전체 소등, 이 코드의 녹색 S.O.S, 최대 밝기 흰색 시험을 구분해 기록한다.
4. 어댑터 전류와 LED·배선의 온도 상승을 관찰한다. 이상 발열·전압 저하가 있으면 즉시 전원을 끄고 설계를 점검한다.

| 시험 상태 | 전압(V) | 전류(A) | 전력(W = V×I) | 판정 |
|---|---:|---:|---:|---|
| 전체 소등 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |  |
| S.O.S 녹색, 밝기 32 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |  |
| 최대 밝기 흰색(짧은 시험) | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |  |

## 6. Arduino 스케치

아래 코드는 `Adafruit NeoPixel` 라이브러리가 필요하다. Arduino IDE에서 **Tools > Manage Libraries…**를 열어 `Adafruit NeoPixel`을 설치한 뒤, 새 스케치 `sos_neopixel`에 저장한다. `PIXEL_COUNT`는 실제 LED 개수, `PIXEL_PIN`은 실제 `DIN`에 연결한 핀 번호와 일치해야 한다.

```cpp
#include <Adafruit_NeoPixel.h>

const uint8_t PIXEL_PIN = 6;
const uint16_t PIXEL_COUNT = 8;
const uint16_t DOT_MS = 200;
const uint8_t BRIGHTNESS = 32;

Adafruit_NeoPixel pixels(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);

void showAll(uint32_t color) {
  pixels.fill(color);
  pixels.show();
}

void mark(uint16_t onTimeMs) {
  showAll(pixels.Color(0, 255, 0));  // 녹색으로 점등
  delay(onTimeMs);

  showAll(0);                        // 소등
  delay(DOT_MS);                     // 같은 글자 안 기호 간격: 1단위
}

void sendS() {
  mark(DOT_MS);
  mark(DOT_MS);
  mark(DOT_MS);
  delay(DOT_MS * 2);                 // 마지막 1단위와 합쳐 글자 간격 3단위
}

void sendO() {
  mark(DOT_MS * 3);
  mark(DOT_MS * 3);
  mark(DOT_MS * 3);
  delay(DOT_MS * 2);                 // 마지막 1단위와 합쳐 글자 간격 3단위
}

void sendSOS() {
  sendS();
  sendO();
  mark(DOT_MS);
  mark(DOT_MS);
  mark(DOT_MS);
  delay(DOT_MS * 6);                 // 마지막 1단위와 합쳐 다음 신호 전 7단위
}

void setup() {
  pixels.begin();
  pixels.setBrightness(BRIGHTNESS);
  showAll(0);
}

void loop() {
  sendSOS();                          // S.O.S를 끝없이 반복
}
```

### 6.1 코드 동작 원리

| 코드 부분 | 역할 |
|---|---|
| `#include <Adafruit_NeoPixel.h>` | 주소 지정 RGB LED를 제어하는 라이브러리를 불러온다. |
| `PIXEL_PIN`, `PIXEL_COUNT` | 데이터 핀과 실제 NeoPixel 개수를 선언한다. 결선과 다르면 수정해야 한다. |
| `pixels.begin()` | 라이브러리와 NeoPixel 제어를 초기화한다. |
| `pixels.setBrightness(32)` | 실습 중 밝기와 소비전류를 낮춘다. 어댑터 선정은 이 값과 무관하게 최악 전류 기준으로 한다. |
| `showAll()` | 모든 픽셀을 같은 색으로 채우고 실제 데이터 전송을 수행한다. |
| `mark()` | 점 또는 선의 점등 시간과 1단위 소등 간격을 처리한다. |
| `sendS()`, `sendO()` | S(`...`)와 O(`---`)의 패턴과 글자 간 간격을 만든다. |
| `sendSOS()` | S-O-S 뒤에 7단위 간격을 넣어 한 묶음을 완성한다. |
| `loop()` | Arduino의 반복 함수로, `sendSOS()`를 계속 호출한다. |

이 과제는 LED 타이밍만 다루므로 `delay()`를 사용해 읽기 쉽게 만들었다. 버튼, 통신, 센서, 안전 인터록을 동시에 처리하는 제품에서는 긴 `delay()` 때문에 입력 처리가 늦어질 수 있으므로 `millis()` 기반 상태 기계나 RTOS 태스크 구조를 검토한다.

## 7. 컴파일·업로드·동작 확인

1. Arduino IDE에서 `Adafruit NeoPixel` 라이브러리를 설치한다.
2. **Tools > Board**에서 실제 보드를 선택한다. UNO R3 예제라면 `Arduino AVR Boards > Arduino Uno`를 고른다.
3. USB 연결 후 **Tools > Port**에서 실제 COM/직렬 포트를 선택한다.
4. **Verify**를 눌러 컴파일한다. `Adafruit_NeoPixel.h: No such file or directory` 오류가 나면 라이브러리 설치와 IDE 재시작 여부를 확인한다.
5. NeoPixel의 `DIN`, GND, 외부 5 V 전원을 다시 점검하고, 어댑터 전원은 마지막에 인가한다.
6. **Upload**로 업로드한다.
7. 모든 NeoPixel이 녹색으로 `... --- ...`를 표시한 뒤 약 1.4초 쉬고 반복하는지 관찰한다.

내장 LED나 일반 LED만으로 먼저 시험하려면 `Adafruit_NeoPixel` 대신 `pinMode`, `digitalWrite`를 써서 같은 `mark()` 시간 함수를 구현할 수 있다. 다만 이 문서의 결과물은 개발환경에 명시된 NeoPixel 기준이다.

## 8. 선택 확장: 입력 신호에 반응하는 S.O.S

평가 문서에는 센서 데이터를 읽어 출력 장치를 구동하는 능력도 언급되어 있다. 원래 요구인 ‘무한 반복 S.O.S’와 구분해, 아래처럼 **조도 센서 또는 버튼 입력으로 S.O.S 출력 허용 여부를 결정하는 확장 기능**을 만들 수 있다.

| 입력 | 예시 규칙 | 주의점 |
|---|---|---|
| 조도 센서(A0) | 일정 시간 이상 어두울 때만 S.O.S 표시 | 센서 보정, 히스테리시스, 범위 검사 필요 |
| 버튼(D2, `INPUT_PULLUP`) | 버튼을 누르면 S.O.S 시작/정지 | 접점 바운스 방지와 상태 변경 기록 필요 |
| 거리/PIR 센서 | 감지 후 정해진 시간 동안 S.O.S 표시 | 센서 오류·오검출 시 기본 안전 상태 정의 필요 |

확장 구현 시에는 `sendSOS()`가 약 수 초간 블로킹하므로, 즉시 입력 반응이 필요하면 `delay()`를 없애고 `millis()` 기반의 단계별 상태 기계로 바꾼다. 입력값 하나로 고전력 장치를 직접 제어하지 말고, 연속 확인·최대 동작 시간·피드백·오류 상태를 추가한다.

## 9. 자주 발생하는 문제와 안전 점검

| 증상 | 가능한 원인 | 해결·점검 |
|---|---|---|
| 컴파일 시 라이브러리 오류 | `Adafruit NeoPixel` 미설치 또는 이름 불일치 | Library Manager에서 설치하고 보드 호환성을 확인한다. |
| 첫 픽셀만 켜지거나 색이 이상함 | `PIXEL_COUNT`, 색 순서, 데이터 방향, 전압 강하 오류 | 실제 픽셀 수·DIN 방향·라이브러리 색 순서를 확인하고 전압을 측정한다. |
| 아무 LED도 켜지지 않음 | 공통 GND 누락, DIN 오류, 전원 미인가, 잘못된 핀 선택 | 5 V·GND·DIN을 분리해 점검하고 GND 공통을 확인한다. |
| Arduino가 리셋됨 | LED 전원을 Arduino/USB에서 과다 공급, 전압 강하 | NeoPixel 전용 5 V 어댑터로 분리하고 전류 정격·배선을 재검토한다. |
| 업로드 실패 | 잘못된 Board/Port, 포트 점유, USB 케이블 불량 | 보드·포트 재선택, 시리얼 모니터 종료, 데이터 케이블 교체를 순서대로 시도한다. |
| 점·선 간격이 어색함 | 코드의 기본 OFF 시간과 추가 지연을 중복/누락 | 3장의 단위표를 기준으로 `mark()` 뒤 추가 지연을 다시 계산한다. |
| 3.3 V 보드에서 불안정 | 5 V NeoPixel DIN에 신호 레벨 부족 | 5 V 호환 로직 보드를 쓰거나 적합한 레벨 시프터를 추가한다. |

## 10. 실습 확인 및 증빙 기록

실제 수행 뒤 다음 항목을 기입하고, 필요하면 스크린샷 또는 짧은 동영상을 첨부한다. 이 문서에는 실제 수행하지 않은 사진을 넣지 않는다.

| 확인 항목 | 확인 방법 | 실제 결과 |
|---|---|---|
| 보드·포트 | IDE의 Board/Port 선택 화면 | 실습 후 기입 |
| 라이브러리 | `Adafruit NeoPixel` 설치 화면 | 실습 후 기입 |
| 컴파일 | Verify 성공 콘솔 | 실습 후 기입 |
| 업로드 | Upload 완료 콘솔 | 실습 후 기입 |
| S.O.S 출력 | `... --- ...`와 7단위 반복 간격을 영상/관찰로 확인 | 실습 후 기입 |
| 외부 어댑터 | 정격 5 V와 전류(A) 라벨 확인 | 실습 후 기입 |
| 전력 측정 | 5 V DC 구간의 전압·전류 기록 | 실습 후 기입 |
| 이상 여부 | 리셋·발열·색 이상·전압 강하 확인 | 실습 후 기입 |

권장 증빙은 다음 네 가지다.

1. IDE의 보드·포트와 라이브러리 설치 화면
2. S.O.S 코드와 컴파일 성공 메시지
3. 외부 5 V 어댑터와 NeoPixel 저전압 결선(AC 콘센트·개인정보가 보이지 않게 촬영)
4. S.O.S가 최소 두 번 반복되는 동영상 또는 연속 사진

## 11. 요구사항 충족 점검

| 문제·평가 요구 | 반영 내용 |
|---|---|
| GPIO로 LED 제어 | 2장에서 GPIO 기본 명령어를, 6장에서 D6 NeoPixel 데이터 출력 코드를 제시했다. |
| S.O.S 알고리즘 | 3장에서 점·선·글자·단어 간격과 반복 알고리즘을 정의했다. |
| 무한 반복 프로그램 | 6장의 `loop()`에서 `sendSOS()`를 계속 호출한다. |
| 코드 각 부분 설명 | 6.1장에서 상수, 함수, 초기화, 반복 흐름을 설명했다. |
| 여러 LED 외부 전원 | 4~5장에서 5 V 별도 어댑터, 공통 GND, 저항·커패시터와 8픽셀 전력 산정을 제시했다. |
| 전류·전압 제약과 안전 | GPIO 전력 분리, 최대 전류 기반 어댑터 선정, 저전압 결선·보호 원칙을 제시했다. |
| 입력 신호 처리 이해 | 2장의 `digitalRead`/`analogRead` 설명과 8장의 조도·버튼·PIR 선택 확장에 반영했다. |
| 실행 확인·오류 해결 | 7·9·10장에서 업로드, 예상 패턴, 오류 표, 실습 기록 양식을 제시했다. |

## 참고 자료

- [Arduino Education: Morse Code Project](https://www.arduino.cc/education/morse-code-project/)
- [ITU-T Recommendation F.1: 모스 부호의 점·선·간격 규칙](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-F.1-198811-S%21%21PDF-E&lang=s&type=items)
- [Adafruit NeoPixel Überguide: 기본 연결·전원](https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections)
- [Adafruit NeoPixel Überguide: 전력 요구량 산정](https://learn.adafruit.com/adafruit-neopixel-uberguide)
- [Adafruit NeoPixel Überguide: 안전한 연결 모범 사례](https://learn.adafruit.com/adafruit-neopixel-uberguide/best-practices)
- [Arduino IDE에 라이브러리 설치하기](https://support.arduino.cc/hc/en-us/articles/5145457742236-Install-libraries-in-the-Arduino-IDE)
