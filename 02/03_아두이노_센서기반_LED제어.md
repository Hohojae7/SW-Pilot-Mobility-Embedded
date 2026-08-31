# 아두이노 센서 기반 LED 제어

## 1. 실습 목표와 설계 개요

이 실습은 Arduino UNO R3에 온도·조도·거리 센서를 연결하고, 세 입력값을 읽어 NeoPixel LED의 **색상과 밝기**를 다르게 제어하는 통합 프로그램을 설계한다. 단순히 값을 읽어 LED를 켜는 데 그치지 않고, 평균·중앙값 필터, 범위 검사, 타임아웃, 히스테리시스, 센서 오류 상태를 포함한다.

| 입력/출력 | 예시 부품 | 역할 |
|---|---|---|
| 온도 | DHT22 온습도 센서 | 주변 온도를 읽어 저온·정상·고온 색상을 결정 |
| 조도 | LDR(광의존 저항) + 10 kΩ 저항 | 밝은/어두운 정도를 읽어 NeoPixel 밝기를 조절 |
| 거리 | HC-SR04 초음파 거리 센서 | 가까운 물체를 감지하면 경고 색상을 우선 표시 |
| 출력 | 8픽셀 NeoPixel(WS2812 계열) | 색상·밝기로 시스템 상태를 표시 |

> 실제 장비를 이 문서 작성 환경에서 연결·업로드·측정하지 않았다. 아래 코드와 연결도는 UNO R3 기준 설계이며, 실행 영상·측정값·스크린샷은 실제 실습 후 10장의 기록표에 작성한다.

## 2. 센서 원리와 연결 방법

### 2.1 UNO R3 핀 배치

| 기능 | UNO R3 핀 | 센서/장치 측 연결 | 비고 |
|---|---|---|---|
| DHT22 데이터 | D2 | DATA | 원시 DHT22는 DATA–5 V 사이 풀업 저항이 필요할 수 있다. 모듈은 내장 여부를 확인한다. |
| 조도 입력 | A0 | LDR 전압 분배 중간점 | 아날로그 입력. LDR과 10 kΩ 저항의 방향에 따라 값의 증가 방향이 달라진다. |
| 거리 Trigger | D9 | TRIG | 제어기가 짧은 초음파 발사 펄스를 보낸다. |
| 거리 Echo | D10 | ECHO | 반사파 시간 펄스를 읽는다. UNO R3은 5 V 로직 기준이다. |
| NeoPixel 데이터 | D6 | DIN/DI | 300~500 Ω 저항을 거쳐 첫 LED의 데이터 입력으로 연결한다. |
| 공통 기준 | GND | 모든 센서 GND·NeoPixel 전원 (-) | 별도 LED 전원 사용 시에도 반드시 공통 GND가 필요하다. |
| 센서 전원 | 5 V, GND | 각 센서 VCC/GND | 실제 센서 모듈 데이터시트의 허용 전압과 핀 순서를 우선한다. |

```text
5V ── LDR ──┬── A0
            │
          10 kΩ
            │
           GND

D2  ── DHT22 DATA        D9  ── HC-SR04 TRIG
D10 ── HC-SR04 ECHO      D6  ── 300~500 Ω ── NeoPixel DIN

외부 5 V (+) ─────────────────────── NeoPixel +5V
외부 5 V (-) ── NeoPixel GND ── Arduino GND
```

LDR를 위와 같이 연결하면 보통 밝을수록 A0 값이 커진다. 하지만 모듈·저항 배치가 반대이면 밝을수록 값이 작아진다. 이 문서의 코드는 `LDR_HIGH_MEANS_BRIGHT` 상수로 두 경우를 모두 다룬다. 배선을 바꾼 뒤에는 반드시 실제 밝음·어두움에서 시리얼 값을 보고 방향을 교정한다.

### 2.2 센서별 데이터 해석

| 센서 | 데이터 형식 | 읽기 방법 | 오차·응답시간 고려 |
|---|---|---|---|
| DHT22 | 디지털 온도 값(°C) | 라이브러리의 `readTemperature()` | 빠르게 반복해서 읽기보다 최소 약 2초 간격으로 읽고, `NaN` 오류를 검사한다. |
| LDR | 연속 전압 → ADC 수치 | `analogRead(A0)` | 주변광, 전원 기준, 설치 방향, 노이즈에 따라 달라진다. 8회 평균과 현장 보정을 사용한다. |
| HC-SR04 | ECHO 펄스 시간 | `pulseIn()`으로 시간 측정 후 거리 환산 | 부드러운 표면·각도·흡음 재질·범위 밖 대상에서 반사가 약할 수 있다. 타임아웃과 여러 샘플 중앙값을 사용한다. |

HC-SR04 거리의 간단한 환산식은 다음과 같다. 소리의 속도는 온도·습도에 따라 달라지므로, 이 값은 근사식이다.

```text
거리(cm) ≈ Echo 펄스 시간(µs) × 0.0343 ÷ 2
```

## 3. LED 제어 알고리즘

### 3.1 우선순위와 색상

여러 센서가 동시에 조건을 만족할 수 있으므로, 우선순위를 명확히 정의한다. 아래 설계에서는 센서 오류를 가장 먼저 표시하고, 그다음 가까운 물체 경고, 고온, 저온, 정상 순서로 처리한다.

| 우선순위 | 조건 | NeoPixel 색상 | 의미 |
|---:|---|---|---|
| 1 | DHT22 또는 거리 센서 읽기 실패 | 보라색 | 센서·배선·측정 범위를 확인해야 함 |
| 2 | 거리 ≤ 30 cm | 빨간색 | 가까운 물체 감지 경고 |
| 3 | 온도 ≥ 30°C | 주황색 | 고온 상태 |
| 4 | 온도 ≤ 10°C | 파란색 | 저온 상태 |
| 5 | 그 외 | 녹색 | 정상 범위 |

조도는 색상보다 **밝기**에 적용한다. 주변이 밝을 때는 낮은 밝기로, 어두울 때는 높은 밝기로 설정해 가시성을 높인다. 실제 설치 환경에서는 너무 밝아 눈부심이 생기지 않도록 최저·최고 밝기와 색상을 조정한다.

### 3.2 히스테리시스

온도가 30°C 주변에서 29.9°C와 30.1°C를 반복하면 LED가 녹색과 주황색을 자주 오갈 수 있다. 이를 막기 위해 상태 진입과 해제의 기준을 다르게 둔다.

| 상태 | 진입 조건 | 기존 상태 유지 조건 | 해제 조건 |
|---|---|---|---|
| 가까움 | 거리 ≤ 30 cm | 거리 ≤ 35 cm | 35 cm 초과 |
| 고온 | 온도 ≥ 30°C | 온도 ≥ 28°C | 28°C 미만 |
| 저온 | 온도 ≤ 10°C | 온도 ≤ 12°C | 12°C 초과 |

이 규칙은 센서 노이즈로 인한 화면 깜빡임을 줄이지만, 안전 임계값을 대신하지는 않는다. 실제 안전 장치에는 별도 차단 로직, 독립 보호장치, 검증된 기준이 필요하다.

## 4. 라이브러리 설치와 개발 환경

Arduino IDE의 **Tools > Manage Libraries…**에서 다음 라이브러리를 설치한다.

| 라이브러리 | 용도 | 추가 의존성 |
|---|---|---|
| `DHT sensor library` by Adafruit | DHT11/DHT22 온습도 센서 읽기 | `Adafruit Unified Sensor`도 설치 |
| `Adafruit NeoPixel` | NeoPixel의 색상·밝기·데이터 전송 | 없음 |

보드는 **Arduino AVR Boards > Arduino Uno**로, 포트는 실제 연결된 UNO R3의 COM/직렬 포트로 선택한다. 라이브러리가 누락되면 `DHT.h: No such file or directory` 또는 `Adafruit_NeoPixel.h: No such file or directory`와 같은 컴파일 오류가 난다.

## 5. 통합 Arduino 스케치

다음 코드를 `sensor_led_controller.ino`로 저장한다. `PIXEL_COUNT`와 핀 번호는 실제 배선과 일치해야 한다. 코드가 사용하는 고정 크기 배열은 거리 샘플 3개뿐이며, `String` 객체와 동적 메모리 할당을 피한다.

```cpp
#include <DHT.h>
#include <Adafruit_NeoPixel.h>

const uint8_t DHT_PIN = 2;
const uint8_t DHT_TYPE = DHT22;
const uint8_t LDR_PIN = A0;
const uint8_t TRIG_PIN = 9;
const uint8_t ECHO_PIN = 10;
const uint8_t PIXEL_PIN = 6;
const uint16_t PIXEL_COUNT = 8;

const bool LDR_HIGH_MEANS_BRIGHT = true;
const uint32_t SAMPLE_INTERVAL_MS = 2000;
const uint32_t ECHO_TIMEOUT_US = 25000;
const uint8_t LED_MIN_BRIGHTNESS = 10;
const uint8_t LED_MAX_BRIGHTNESS = 80;

const float NEAR_ENTER_CM = 30.0;
const float NEAR_EXIT_CM = 35.0;
const float HOT_ENTER_C = 30.0;
const float HOT_EXIT_C = 28.0;
const float COLD_ENTER_C = 10.0;
const float COLD_EXIT_C = 12.0;

DHT dht(DHT_PIN, DHT_TYPE);
Adafruit_NeoPixel pixels(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);

enum LedState {
  SENSOR_ERROR,
  OBJECT_NEAR,
  TEMPERATURE_HOT,
  TEMPERATURE_COLD,
  NORMAL
};

LedState currentState = NORMAL;
uint32_t previousSampleMs = 0;

int readLightAverage() {
  const uint8_t sampleCount = 8;
  uint32_t sum = 0;

  for (uint8_t i = 0; i < sampleCount; ++i) {
    sum += analogRead(LDR_PIN);
  }

  return sum / sampleCount;
}

float readDistanceOnceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  const uint32_t echoUs = pulseIn(ECHO_PIN, HIGH, ECHO_TIMEOUT_US);
  if (echoUs == 0) {
    return NAN;  // 타임아웃: 반사파를 받지 못함
  }

  const float distanceCm = echoUs * 0.0343f / 2.0f;
  if (distanceCm < 2.0f || distanceCm > 400.0f) {
    return NAN;  // 이 예제에서 사용하는 HC-SR04의 유효 범위 밖
  }

  return distanceCm;
}

bool readDistanceMedianCm(float &distanceCm) {
  float values[3];
  uint8_t validCount = 0;

  for (uint8_t i = 0; i < 3; ++i) {
    const float value = readDistanceOnceCm();
    if (!isnan(value)) {
      values[validCount++] = value;
    }
  }

  if (validCount < 2) {
    return false;
  }

  for (uint8_t i = 0; i + 1 < validCount; ++i) {
    for (uint8_t j = i + 1; j < validCount; ++j) {
      if (values[j] < values[i]) {
        const float temp = values[i];
        values[i] = values[j];
        values[j] = temp;
      }
    }
  }

  distanceCm = (validCount == 3) ? values[1] : (values[0] + values[1]) / 2.0f;
  return true;
}

LedState decideState(float temperatureC, float distanceCm, bool sensorsValid) {
  if (!sensorsValid) {
    return SENSOR_ERROR;
  }

  if (currentState == OBJECT_NEAR && distanceCm <= NEAR_EXIT_CM) {
    return OBJECT_NEAR;
  }
  if (currentState == TEMPERATURE_HOT && temperatureC >= HOT_EXIT_C) {
    return TEMPERATURE_HOT;
  }
  if (currentState == TEMPERATURE_COLD && temperatureC <= COLD_EXIT_C) {
    return TEMPERATURE_COLD;
  }

  if (distanceCm <= NEAR_ENTER_CM) {
    return OBJECT_NEAR;
  }
  if (temperatureC >= HOT_ENTER_C) {
    return TEMPERATURE_HOT;
  }
  if (temperatureC <= COLD_ENTER_C) {
    return TEMPERATURE_COLD;
  }
  return NORMAL;
}

uint32_t colorForState(LedState state) {
  switch (state) {
    case SENSOR_ERROR:     return pixels.Color(180, 0, 180);  // 보라색
    case OBJECT_NEAR:      return pixels.Color(255, 0, 0);    // 빨간색
    case TEMPERATURE_HOT:  return pixels.Color(255, 80, 0);   // 주황색
    case TEMPERATURE_COLD: return pixels.Color(0, 0, 255);    // 파란색
    default:               return pixels.Color(0, 255, 0);    // 녹색
  }
}

void updatePixels(int lightRaw, LedState state) {
  int darkness = LDR_HIGH_MEANS_BRIGHT ? 1023 - lightRaw : lightRaw;
  darkness = constrain(darkness, 0, 1023);

  const uint8_t brightness = map(darkness, 0, 1023,
                                 LED_MIN_BRIGHTNESS, LED_MAX_BRIGHTNESS);
  pixels.setBrightness(brightness);
  pixels.fill(colorForState(state));
  pixels.show();
}

void printMeasurements(float temperatureC, int lightRaw, float distanceCm,
                       bool temperatureOk, bool distanceOk, LedState state) {
  Serial.print(F("temp="));
  if (temperatureOk) Serial.print(temperatureC, 1); else Serial.print(F("ERR"));

  Serial.print(F(" C, light="));
  Serial.print(lightRaw);

  Serial.print(F(", distance="));
  if (distanceOk) Serial.print(distanceCm, 1); else Serial.print(F("ERR"));

  Serial.print(F(" cm, state="));
  Serial.println(static_cast<uint8_t>(state));
}

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  digitalWrite(TRIG_PIN, LOW);

  Serial.begin(9600);
  dht.begin();
  pixels.begin();
  pixels.clear();
  pixels.show();
}

void loop() {
  const uint32_t now = millis();
  if (now - previousSampleMs < SAMPLE_INTERVAL_MS) {
    return;
  }
  previousSampleMs = now;

  const float temperatureC = dht.readTemperature();
  const bool temperatureOk = !isnan(temperatureC) &&
                             temperatureC >= -20.0f && temperatureC <= 60.0f;

  const int lightRaw = readLightAverage();

  float distanceCm = NAN;
  const bool distanceOk = readDistanceMedianCm(distanceCm);

  const bool sensorsValid = temperatureOk && distanceOk;
  currentState = decideState(temperatureC, distanceCm, sensorsValid);
  updatePixels(lightRaw, currentState);
  printMeasurements(temperatureC, lightRaw, distanceCm,
                    temperatureOk, distanceOk, currentState);
}
```

## 6. 코드 흐름과 각 부분의 역할

```text
2초 주기 도달?
  └─ 아니오: 즉시 loop() 반환
  └─ 예:
       1) DHT22 온도 읽기 → NaN/범위 검사
       2) LDR 8회 읽기 → 평균
       3) 거리 3회 읽기 → 타임아웃·범위 검사 → 중앙값/평균
       4) 오류 여부와 이전 상태를 반영해 새 상태 결정
       5) 조도값으로 NeoPixel 밝기 계산
       6) 상태 색상·밝기 출력, 시리얼 모니터에 로그 출력
```

| 함수/구성 | 역할 | 리소스·신뢰성 측면 |
|---|---|---|
| `SAMPLE_INTERVAL_MS` | DHT22를 포함한 전체 센서 갱신 주기를 2초로 제한 | 불필요한 반복 측정과 시리얼 출력으로 인한 부하를 줄인다. |
| `readLightAverage()` | ADC 값을 8회 합산해 평균 | 단발성 조도 노이즈를 완화하며 배열을 쓰지 않는다. |
| `readDistanceOnceCm()` | Trigger/Echo로 거리 1회 측정 | `pulseIn()` 타임아웃으로 반사파가 없을 때 무한 대기를 막는다. |
| `readDistanceMedianCm()` | 최대 3회 측정의 중앙값 또는 2회 평균 | 튀는 초음파 값을 줄이고, 유효값이 2개 미만이면 오류로 처리한다. |
| `decideState()` | 오류·거리·온도 우선순위와 히스테리시스 적용 | 임계값 근처의 색상 깜빡임을 줄인다. |
| `updatePixels()` | 조도를 밝기, 상태를 색상으로 변환 | `constrain()`으로 밝기 계산 범위를 보호한다. |
| `printMeasurements()` | 시리얼 모니터에 센서값·오류·상태를 출력 | 실제 보정과 오류 분석을 쉽게 한다. |

상태 번호는 `0=오류`, `1=가까움`, `2=고온`, `3=저온`, `4=정상`이다. 시리얼 모니터 속도는 `Serial.begin(9600)`과 같은 **9600 baud**로 설정한다.

## 7. 센서 오류를 걸러내는 방법

센서값은 항상 참이라고 가정하면 안 된다. 다음은 코드에 반영된 처리와 실제 제품에서 추가할 수 있는 방법이다.

| 오류 유형 | 코드의 처리 | 추가 검토 |
|---|---|---|
| DHT22 통신 실패 | `isnan()`이면 오류 상태 | 배선·풀업 저항·전원·라이브러리·읽기 주기 확인 |
| 비현실적 온도 | 예제 범위 `-20~60°C` 밖이면 오류 | 실제 설치 환경의 정격 범위를 기준으로 다시 설정 |
| 초음파 미수신 | `pulseIn()` 25 ms 타임아웃이면 무효 | 센서 방향, 대상 재질·각도, 케이블, 범위 확인 |
| 초음파 튐 | 3회 중 유효값의 중앙값/평균 | 더 긴 관측 창, 이전값과 변화율 비교, 다른 거리 센서와 교차 확인 |
| 조도 노이즈 | 8회 평균 | 차광·설치 위치 개선, 저역통과 필터, 기준전압 점검 |
| LDR 단선/단락 의심 | 0 또는 1023이 오래 지속되는지 로그로 관찰 | 극단값 자체는 실제 어두움/밝음일 수도 있으므로, 별도 진단 조건과 현장 시험이 필요 |

오류를 ‘마지막 정상값으로 조용히 대체’하면 실제 고장을 숨길 수 있다. 이 예제는 DHT22·거리 오류일 때 보라색으로 명확히 표시한다. 실제 안전 기능에서는 오류 시 어떤 출력이 안전한지(정지, 제한 운전, 경보)를 시스템별로 별도 정의해야 한다.

## 8. 정확도·응답시간·리소스 제약 고려

### 8.1 정확도와 보정

- DHT22의 값은 센서 위치·열원·바람·결로의 영향을 받는다. 보드나 NeoPixel의 발열원과 떨어뜨리고, 기준 온도계와 비교해 설치 오차를 확인한다.
- LDR은 절대 조도(lux)를 직접 보장하는 장치가 아니다. 이 프로그램은 ‘밝음/어두움의 상대적 변화’에 쓰며, 목표 환경에서 `lightRaw`의 실제 범위를 시리얼 로그로 측정한 뒤 밝기 매핑을 조정한다.
- HC-SR04는 반사 조건에 민감하다. 거리 측정이 핵심 안전 기능이면 다른 원리의 센서, 이중화, 정기 진단을 검토한다.

### 8.2 응답시간

전체 갱신 주기는 2초이고 초음파 샘플 3회는 각 최대 25 ms까지만 기다린다. 즉 평소에는 2초마다 LED 상태가 갱신된다. 더 빠른 경고가 필요하면 거리 센서만 짧은 주기로 읽고 DHT22는 느린 주기로 분리할 수 있다. 단, 주기를 무조건 줄이면 노이즈, 전력 소비, CPU 점유, 센서 자체의 최대 측정 빈도를 함께 검토해야 한다.

### 8.3 메모리와 처리 효율

UNO R3처럼 RAM이 작은 MCU에서는 큰 `String` 객체, 대형 로그 버퍼, 많은 동적 할당을 피하는 편이 안전하다. 이 코드는 고정 길이의 3개 거리 샘플과 정수 합산만 사용하며, `millis()`로 주기를 관리해 `delay(2000)` 동안 제어기 전체가 멈추지 않게 한다. 다만 `pulseIn()`은 설정한 타임아웃만큼 블로킹될 수 있으므로, 더 엄격한 실시간 요구에는 인터럽트·비차단 측정 또는 적합한 센서를 검토한다.

## 9. NeoPixel 전원과 안전

8픽셀 NeoPixel이 모두 최대 밝기 흰색이면 픽셀당 최대 60 mA를 기준으로 약 `8 × 0.060 A = 0.48 A`가 필요할 수 있다. 여러 픽셀을 Arduino GPIO나 USB 5 V 핀에서 직접 공급하지 말고, 충분한 전류 정격의 별도 안정화 5 V DC 어댑터를 사용한다. 이 예제의 8픽셀 구성은 보수적으로 5 V 1 A 이상을 최소로 보고, 확장·배선 손실 여유를 고려하면 5 V 2 A를 선택할 수 있다.

- 별도 어댑터의 +5 V는 NeoPixel 전원 입력에, 어댑터 GND는 NeoPixel GND와 Arduino GND에 연결한다.
- Arduino D6는 NeoPixel DIN으로 **데이터만** 보낸다. 데이터 저항(300~500 Ω), 전원 입력 근처의 커패시터(500~1000 µF, 6.3 V 이상)를 사용한다.
- 3.3 V MCU를 사용할 경우 5 V NeoPixel에는 적절한 로직 레벨 변환이 필요할 수 있다.
- 전원을 연결·분리할 때는 GND 기준을 먼저 연결하고, 통전 중 배선을 바꾸지 않는다.

## 10. 컴파일·업로드·실습 확인

1. DHT·NeoPixel 라이브러리를 설치하고 실제 보드·포트를 선택한다.
2. 코드를 저장한 뒤 **Verify**로 먼저 컴파일한다.
3. 모든 저전압 배선과 외부 5 V 전원의 극성·공통 GND를 점검한다.
4. **Upload**로 스케치를 업로드한다.
5. 시리얼 모니터를 9600 baud로 열어 온도·조도·거리·상태 번호가 약 2초마다 출력되는지 확인한다.
6. 손을 거리 센서 가까이에 두고 빨간색, 온도/거리 조건 변화에 따른 색상, 조도 변화에 따른 밝기를 관찰한다.
7. DHT22 또는 Echo 선을 임시로 분리하는 오류 시험은 전원을 끈 뒤 배선을 변경하고, 보라색 오류 표시와 `ERR` 로그가 나오는지 확인한다.

| 시험 항목 | 기대 결과 | 실제 결과 |
|---|---|---|
| 정상 온도·원거리 | 녹색, 조도에 따른 밝기 변화 | 실습 후 기입 |
| 거리 30 cm 이하 | 빨간색 | 실습 후 기입 |
| 고온/저온 조건 | 주황색/파란색 | 실습 후 기입 |
| 조도 변화 | 색상은 유지, 밝기만 변화 | 실습 후 기입 |
| DHT22 읽기 실패 | 보라색, `temp=ERR` | 실습 후 기입 |
| 거리 Echo 타임아웃 | 보라색, `distance=ERR` | 실습 후 기입 |
| 임계값 근처 변화 | 히스테리시스로 과도한 색상 깜빡임 감소 | 실습 후 기입 |

## 11. 요구사항 충족 점검

| 문제·평가 요구 | 반영 내용 |
|---|---|
| 온도·조도·거리 센서 연결 | 2장에서 UNO R3 핀 표와 전압 분배·거리 신호 연결 개념을 제시했다. |
| 각 센서 데이터 읽기 코드 | 5장의 `dht.readTemperature`, `analogRead`, `pulseIn` 기반 함수를 구현했다. |
| 데이터에 따른 LED 색상·밝기 | 3장 알고리즘과 `updatePixels`, `colorForState`에서 색상·밝기를 분리해 제어했다. |
| 조건별 LED 제어 통합 | `loop()`의 측정→검증→판단→출력→로그 흐름으로 통합했다. |
| 센서 에러 처리 | 7장에서 NaN·범위·타임아웃·중앙값·평균·명확한 오류 표시를 제시했다. |
| 정확도·응답시간·리소스 제한 | 8장에서 보정·2초 주기·블로킹 한계·RAM 절약을 설명했다. |
| 안전한 LED 구동 | 9장에서 GPIO 데이터와 NeoPixel 외부 전원을 분리하고 공통 GND·보호 부품을 제시했다. |
| 동작 확인 | 10장에서 컴파일·업로드·시리얼 로그·조건별·오류 시험 기록표를 제공했다. |

## 참고 자료

- [Arduino 언어 참고: `analogRead`, `digitalRead`, `digitalWrite` 등](https://docs.arduino.cc/language-reference/)
- [Arduino UNO R3 데이터시트: 디지털·아날로그 핀](https://docs.arduino.cc/resources/datasheets/A000066-datasheet.pdf)
- [Adafruit DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)
- [Adafruit NeoPixel Überguide: 기본 연결](https://learn.adafruit.com/adafruit-neopixel-uberguide/basic-connections)
- [Adafruit NeoPixel Überguide: 전원·보호 권장 사항](https://learn.adafruit.com/adafruit-neopixel-uberguide/powering-neopixels)
