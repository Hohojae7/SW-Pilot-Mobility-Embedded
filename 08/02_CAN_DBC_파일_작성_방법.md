# CAN 메시지와 신호 정의를 위한 DBC 파일 작성 방법

> **과정 8 · 문제 2 답안**  
> 실습 환경: 데스크탑 리눅스·라즈베리파이 4, CANable Pro v2.0 또는 SocketCAN 지원 USB2CAN 2대, 분리된 실습용 CAN 버스  
> 안전 주의: 아래 DBC·프레임·명령은 교육용이다. 프레임 송신은 `vcan` 또는 실차와 분리된 벤치에서만 수행하며, 승인되지 않은 DBC로 실차 제어 메시지를 만들거나 송신하지 않는다.

## 1. DBC 작성의 목적과 전체 절차

CAN은 ID와 원시 바이트만 전달한다. 따라서 “ID `0x180`의 bit 0~15가 차량 속도이고 0.01을 곱한 km/h 값”과 같은 의미를 DBC(Database CAN)에 정의해야 송신 ECU, 수신 ECU, 게이트웨이, 데이터 로거, HIL 도구가 같은 값을 해석한다. DBC는 CAN 프로토콜 자체를 바꾸지 않으며, 프레임과 신호의 의미를 정하는 데이터베이스다.[^css-dbc]

좋은 DBC는 코드를 쓰기 전에 통신 요구사항을 명확하게 만든다. 작성 절차는 다음과 같다.

1. **신호 요구사항 수집:** 신호명, 단위, 범위, 정확도, 주기, 최대 지연, 송신·수신 ECU, timeout/안전 상태를 정한다.
2. **메시지 설계:** CAN ID, 표준/확장 프레임, DLC, 송신 ECU, 전송 주기와 우선순위를 정한다.
3. **비트 배치:** 각 신호의 start bit, 길이, Intel/Motorola byte order, 부호, factor, offset을 결정한다.
4. **추가 설정:** 상태값 표, 주석, 메시지 주기·timeout 속성, multiplexing, 송신 방식 등의 메타데이터를 정의한다.
5. **정적 검토:** ID 중복, 비트 겹침, DLC 초과, 범위/단위 오류, 신호명·노드명 규칙을 점검한다.
6. **동적 검증:** 대표 물리값을 encode한 뒤 원시 프레임과 대조하고, 수신 프레임을 decode해 기대값으로 돌아오는지 시험한다.
7. **릴리스 관리:** DBC·ECU 소프트웨어·HIL·게이트웨이·로그의 버전을 함께 고정하고 변경 이력을 남긴다.

## 2. DBC 기본 구조와 메시지·신호 정의

### 2.1 주요 키워드

| 키워드 | 정의 대상 | 용도 |
| --- | --- | --- |
| `BU_` | 노드 | 네트워크에 참여하는 ECU 이름 |
| `BO_` | 메시지 | CAN ID, 메시지명, DLC, 송신 ECU |
| `SG_` | 신호 | bit 위치·길이·byte order·부호·변환식·범위·단위·수신 ECU |
| `VAL_` | 값 표 | 정수 상태값을 사람이 읽는 문자열로 변환 |
| `CM_` | 주석 | 메시지·신호·노드의 설명 |
| `BA_DEF_` | 속성 정의 | 메시지/신호/노드에 붙일 새 속성의 이름·형식·허용 범위 |
| `BA_DEF_DEF_` | 속성 기본값 | 속성을 생략했을 때의 기본값 |
| `BA_` | 속성 값 | 특정 메시지·신호·노드에 실제 속성값 지정 |
| `SG_MUL_VAL_` | 확장 다중화 | multiplexor 값에 따른 신호 해석 조건 |

### 2.2 교육용 DBC 예제

아래는 완전한 차량 명세가 아닌 교육용 예시다. 메시지·신호·값 표·주석·사용자 속성·다중화를 한 파일에 넣어 작성 방법을 보여 준다.

```dbc
VERSION "Training-1.0"

NS_ :
BS_:

BU_: ECU_Engine ECU_Cluster ECU_Gateway ECU_Sensor

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 65535;
BA_DEF_ SG_ "GenSigTimeout" INT 0 65535;
BA_DEF_DEF_ "GenMsgCycleTime" 0;
BA_DEF_DEF_ "GenSigTimeout" 0;

BO_ 384 VehicleStatus: 8 ECU_Engine
 SG_ VehicleSpeed : 0|16@1+ (0.01,0) [0|250] "km/h" ECU_Cluster ECU_Gateway
 SG_ EngineSpeed  : 16|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster ECU_Gateway
 SG_ BrakePressed : 32|1@1+ (1,0) [0|1] "" ECU_Cluster

VAL_ 384 BrakePressed 0 "Released" 1 "Pressed" ;
CM_ BO_ 384 "Training message: engine ECU transmits vehicle state.";
CM_ SG_ 384 VehicleSpeed "Little-endian 16-bit speed. Training only.";
BA_ "GenMsgCycleTime" BO_ 384 10;
BA_ "GenSigTimeout" SG_ 384 VehicleSpeed 100;

BO_ 512 SensorData: 8 ECU_Sensor
 SG_ Mode        M  : 0|4@1+ (1,0) [0|15] "" ECU_Gateway
 SG_ Temperature m1 : 8|16@1- (0.1,-40) [-40|215.3] "degC" ECU_Gateway
 SG_ Pressure    m2 : 8|16@1+ (0.5,0) [0|32767.5] "kPa" ECU_Gateway

VAL_ 512 Mode 1 "Temperature" 2 "Pressure" ;
BA_ "GenMsgCycleTime" BO_ 512 100;
```

### 2.3 메시지와 신호를 읽는 방법

```text
BO_ 384 VehicleStatus: 8 ECU_Engine
│   │   │              │  └─ 송신 ECU
│   │   │              └─ DLC: 8바이트
│   │   └─ 메시지 이름
│   └─ CAN ID: DBC는 보통 10진수로 기록한다.
└─ 메시지 정의

SG_ VehicleSpeed : 0|16@1+ (0.01,0) [0|250] "km/h" ECU_Cluster
│   │              │ │  │      │        │      └─ 수신 ECU
│   │              │ │  │      │        └─ 단위
│   │              │ │  │      └─ 물리값 범위
│   │              │ │  └─ factor, offset
│   │              │ └─ `+`: unsigned, `-`: signed
│   │              └─ `@1`: Intel/little-endian, `@0`: Motorola/big-endian
│   └─ start bit | bit length
└─ 신호 정의
```

물리값 변환식은 다음과 같다.

```text
physical value = raw value × factor + offset
```

예를 들어 `VehicleStatus`의 데이터가 `2E 16 D2 04 01 00 00 00`이면 다음과 같이 해석된다.

| 신호 | 원시값 계산 | 물리값 |
| --- | --- | --- |
| `VehicleSpeed` | little-endian `0x162E = 5678` | `5678 × 0.01 = 56.78 km/h` |
| `EngineSpeed` | little-endian `0x04D2 = 1234` | `1234 × 0.25 = 308.5 rpm` |
| `BrakePressed` | bit 32 = `1` | `Pressed` (`VAL_` 값 표) |

## 3. 새로운 설정 내용 지정하기

평가 질문의 “새로운 다른 설정 내용”은 단순히 새 신호를 한 줄 더 넣는 것을 넘어, DBC의 속성·값 표·주석·다중화와 같은 확장 정보를 정의하는 능력이다.

### 3.1 속성(attribute)으로 시간 요구사항 지정

`BA_DEF_`는 속성의 타입과 허용 범위를 만들고, `BA_`는 개별 객체에 값을 준다. 위 예제에서 `GenMsgCycleTime`은 메시지 주기(ms), `GenSigTimeout`은 신호 timeout(ms)을 나타내는 사용자 정의 속성이다.

```dbc
BA_DEF_ BO_ "GenMsgCycleTime" INT 0 65535;
BA_DEF_ SG_ "GenSigTimeout" INT 0 65535;
BA_ "GenMsgCycleTime" BO_ 384 10;
BA_ "GenSigTimeout" SG_ 384 VehicleSpeed 100;
```

이 정의는 “VehicleStatus는 10 ms마다 송신되어야 하며 VehicleSpeed가 100 ms 이상 오지 않으면 invalid”라는 설계 의도를 도구와 시험 코드에 전달한다. 모든 DBC 도구가 같은 속성 이름의 의미를 자동으로 해석하는 것은 아니므로, 프로젝트의 속성 사전과 도구 지원 여부를 함께 관리해야 한다.

### 3.2 값 표·주석으로 상태와 의도를 명확히 하기

```dbc
VAL_ 384 BrakePressed 0 "Released" 1 "Pressed" ;
CM_ SG_ 384 BrakePressed "Brake switch state; training definition.";
```

값 표는 `0/1/2` 같은 숫자를 사람이 읽는 상태명으로 바꾼다. 주석에는 신호의 출처, 갱신 조건, 안전상 주의, 변경 이력 등을 적을 수 있어 리뷰·인수인계 오류를 줄인다.

### 3.3 다중화로 같은 CAN ID의 여러 payload 정의

`SensorData`에서 `Mode`는 multiplexer(`M`)다. `Mode=1`일 때만 `Temperature m1`을, `Mode=2`일 때만 `Pressure m2`를 해석한다. 같은 ID의 바이트를 모든 신호로 동시에 해석하면 잘못된 값이 된다.

```text
ID 0x200, Mode=1 → bytes 1~2 = Temperature
ID 0x200, Mode=2 → bytes 1~2 = Pressure
```

간단한 multiplexing 외에 하나의 multiplexed signal이 다시 selector가 되는 확장 다중화도 존재한다. 사용하는 DBC parser와 HIL/분석기가 이를 지원하는지 확인하고, 각 selector 값의 encode/decode 회귀 시험을 만든다. `cantools`는 simple 및 extended signal multiplexing을 지원한다고 문서화한다.[^cantools]

## 4. DBC 설계 검토와 품질 관리

### 4.1 작성 시 점검표

| 점검 항목 | 확인 내용 |
| --- | --- |
| CAN ID | 중복되지 않는지, 표준/확장 ID와 우선순위가 맞는지 |
| DLC·비트 배치 | 신호가 DLC를 넘거나 서로 겹치지 않는지 |
| endian·부호 | 센서/ECU 명세와 Intel/Motorola 및 signed/unsigned 정의가 같은지 |
| 물리 변환 | factor·offset·범위·단위가 요구 정밀도와 일치하는지 |
| 시간 요구 | 메시지 주기·signal timeout·counter/E2E 요구가 정의됐는지 |
| 다중화 | selector 값별 신호가 빠짐없이 정의되고 잘못 decode되지 않는지 |
| CAN/CAN FD | 데이터 길이, 장비·드라이버·모든 노드의 CAN FD 지원 여부가 일치하는지 |
| 호환성 | 변경된 ID/bit/scale이 기존 ECU·게이트웨이·로그 도구에 주는 영향을 검토했는지 |

### 4.2 흔한 오류와 해결 방법

| 문제 | 원인 | 영향 | 해결 |
| --- | --- | --- | --- |
| 속도가 100배 크게/작게 표시됨 | factor 또는 unit 오류 | 계기·로그·제어 판단 오류 | raw frame과 물리값 쌍을 단위 시험으로 고정한다. |
| 음수 온도가 큰 양수로 표시됨 | signedness 또는 bit length 오류 | 범위 검증 실패·잘못된 경보 | `@`, `+/-`, bit length를 명세와 대조한다. |
| 특정 mode에서만 값이 이상함 | multiplexor/selector 정의 누락 | 같은 ID를 잘못 해석 | selector별 frame을 만들어 회귀 시험한다. |
| DBC decode는 맞는데 통신이 안 됨 | bitrate·종단·CAN FD mode·ID 형식 불일치 | ACK 오류·error frame·bus-off | DBC 외에도 물리 버스와 SocketCAN 설정을 점검한다. |
| 업데이트 뒤 일부 장비만 오동작 | DBC 버전과 ECU software가 불일치 | 통합 결함 | DBC 버전을 릴리스 산출물로 고정하고 변경 영향 분석을 한다. |

### 4.3 버전 관리 원칙

- DBC를 Git 등 이력 관리 저장소에 두고, ID·신호 위치·스케일·단위 변경을 코드 변경과 같은 수준으로 리뷰한다.
- 버전마다 대표 원시 프레임과 기대 물리값을 테스트 데이터로 보관한다.
- ECU firmware, HIL 설정, 게이트웨이 변환, 데이터 로거에 적용된 DBC 버전을 릴리스 노트에 기록한다.
- 로그에는 DBC 버전, bitrate, CAN FD 여부, 인터페이스 장비/드라이버 정보를 함께 저장해 사후 분석을 재현한다.

## 5. 임베디드 리눅스에서 CANable Pro와 DBC 활용

### 5.1 두 장비로 실습 버스 구성

```text
[데스크탑 Linux + CANable Pro] ── CAN_H / CAN_L ── [라즈베리파이 4 + CANable Pro]
             종단 ON/버스 한쪽 끝                    종단 ON/버스 반대쪽 끝
```

CANable Pro 두 대가 버스의 양 끝에 있을 때만 각 장비의 종단을 활성화한다. 이미 다른 두 곳에서 종단되어 있거나 장비가 중간에 연결된 경우에는 CANable의 종단을 끈다. CANable 공식 안내도 CAN 버스 양 끝의 120 Ω 종단 필요성과, 이미 종단된 버스에서는 장비의 온보드 종단을 끄도록 설명한다.[^canable]

### 5.2 펌웨어별 Linux 인터페이스 설정

CANable 계열은 펌웨어에 따라 리눅스 연결 방식이 다르다. 둘 중 **하나만** 선택한다.

| 장비 상태 | 특징 | 설정 방법 |
| --- | --- | --- |
| candleLight 펌웨어 | `gs_usb` 기반의 native SocketCAN 장치로 보통 `can0`이 생성됨 | `ip link set can0 up type can bitrate 500000` |
| 기본 SLCAN 펌웨어 | USB serial(`/dev/ttyACM0` 등)로 인식되어 `slcand`가 CAN interface를 생성 | `slcand` 실행 후 `can0`을 up |

**candleLight 방식 예시**

```bash
# 두 장비에서 동일한 bitrate로 설정한다.
ip link show
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 berr-reporting on restart-ms 100
sudo ip link set can0 up
ip -details -statistics link show can0
```

**기본 SLCAN 방식 예시**

```bash
# /dev/ttyACM0은 dmesg로 실제 장치명을 먼저 확인한다.
# -s6 = 500 kbit/s; 다른 bitrate라면 해당 코드로 변경
sudo slcand -o -c -s6 /dev/ttyACM0 can0
sudo ip link set can0 up
```

CANable의 공식 안내는 candleLight 펌웨어에서 Linux의 native `can0` 등록과 `gs_usb` 사용을, 기본 SLCAN 펌웨어에서 `slcand`를 통한 SocketCAN 인터페이스 생성을 설명한다.[^canable] CANable Pro v2.0의 실제 펌웨어·CAN FD 지원·장치명은 연결 후 `dmesg`와 `ip -details link show`로 반드시 확인한다.

### 5.3 `cantools`로 DBC 검증·수신·송신

`can-utils`는 원시 프레임을 보고 보내는 도구이며, DBC를 해석하는 도구는 아니다. Python의 `cantools`와 `python-can`을 사용하면 SocketCAN 프레임을 위 DBC 정의에 따라 signal dictionary로 decode할 수 있다.

```bash
# 패키지명과 권한은 배포판 정책에 맞게 조정
sudo apt install can-utils python3-pip
python3 -m pip install --user python-can cantools

# 첫 검증은 하드웨어 없이 vcan에서 수행
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 터미널 A
candump vcan0 | python3 -m cantools decode --single-line training.dbc

# 터미널 B
cansend vcan0 180#2E16D20401000000
```

다음 Python 예제는 `training.dbc`에서 DBC를 로드해 수신 메시지를 해석하고, DBC에 정의된 물리값을 프레임으로 만든다. 송신은 `vcan0`에서 먼저 검증한다.

```python
import can
import cantools

db = cantools.database.load_file("training.dbc")
bus = can.Bus(interface="socketcan", channel="vcan0")

# DBC가 정의한 physical value → raw CAN payload
payload = db.encode_message(
    "VehicleStatus",
    {"VehicleSpeed": 56.78, "EngineSpeed": 308.5, "BrakePressed": 1},
)
bus.send(can.Message(arbitration_id=0x180, data=payload, is_extended_id=False))

# raw CAN frame → DBC가 정의한 physical values
frame = bus.recv(timeout=1.0)
if frame is not None:
    values = db.decode_message(frame.arbitration_id, frame.data)
    print(values)
```

### 5.4 실습 확인 항목

| 항목 | 확인 방법 | 통과 조건 |
| --- | --- | --- |
| 물리 연결 | CAN_H/CAN_L·종단·두 장비의 bitrate 확인 | error frame·ACK 오류 없이 기본 프레임이 송수신된다. |
| DBC 구조 | parser로 `training.dbc` 로드, ID/DLC/신호 목록 확인 | 문법 오류·중복 ID·비트 겹침이 없다. |
| encode | 물리값 `56.78 km/h`를 encode | 예상 payload `2E 16 ...`와 일치한다. |
| decode | `2E 16 D2 04 01 ...` 프레임 수신 | 속도 56.78, 회전수 308.5, BrakePressed=Pressed로 표시된다. |
| 다중화 | Mode=1/2 프레임을 각각 송수신 | 해당 mode의 신호만 해석되고 다른 신호로 오해석되지 않는다. |
| 안정성 | 장시간 수신 시 error/drop/bus-off 통계 기록 | 설정값이 맞고 오류·누락이 요구 수준 이내이다. |

## 6. 차량 네트워크에서의 DBC 사용 사례 분석

### 사례 1 — ECU 공급사 통합 인터페이스

차량 제조사는 DBC로 메시지 ID, 송신 ECU, 수신 ECU, 신호 위치·단위·주기·timeout을 공급사와 공유한다. 예를 들어 BMS가 BatteryVoltage를 100 ms마다 보내고 Cluster·Gateway가 수신한다는 인터페이스를 DBC와 통신 요구 명세에 함께 담는다. 각 ECU의 코드와 HIL 시험기는 같은 DBC로 encode/decode하므로, 통합 시험에서 원시 바이트가 아닌 물리값으로 요구사항을 검증할 수 있다.

**적용 시 주의:** start bit·factor·ID 변경은 같은 메시지 이름을 유지해도 호환성을 깨뜨린다. DBC를 단순 문서가 아니라 릴리스 산출물로 관리하고, 변경한 버전과 ECU firmware의 조합을 시험해야 한다.

### 사례 2 — 상용차 J1939 데이터 로깅·분석

상용차 CAN 로그는 DBC 규칙을 이용해 엔진 회전수·속도·온도 같은 신호로 해석할 수 있다. CSS Electronics의 J1939 DBC 예시는 트럭의 원시 CAN 데이터에서 EngineSpeed를 rpm으로 변환하는 과정을 보여 준다.[^css-dbc]

**적용 효과:** DBC 버전을 로그와 함께 저장하면, 데이터 분석팀은 차량·장비에 다시 연결하지 않고도 속도 변화·엔진 상태·범위 초과를 재현 가능하게 분석할 수 있다.

### 사례 3 — CAN–Ethernet 게이트웨이 및 텔레매틱스

게이트웨이는 DBC를 이용해 CAN ID `0x180`을 `vehicle.speed_kmh` 같은 공통 신호로 변환해 Ethernet/클라우드로 전달한다. 반대로 외부 서비스의 입력을 CAN으로 다시 encode할 경우에는 훨씬 엄격한 권한·범위·rate limit 검사가 필요하다.

**적용 시 주의:** DBC는 신호를 해석하는 규칙이지 보안 정책이 아니다. 게이트웨이는 허용된 ID·방향·주기만 변환하고, DBC에 없는 ID나 DLC가 다른 프레임, timeout/범위 위반 신호는 invalid 처리·로그화해야 한다.

## 7. 결론

DBC 작성은 `BO_`와 `SG_` 문법을 외우는 작업이 아니라, 차량 신호의 데이터 표현·시간 요구·수신 대상·안전 조건을 명확한 인터페이스로 만드는 과정이다. 값 표, 주석, 속성, multiplexing은 DBC에 새 설정을 추가해 의미와 검증 가능성을 높이는 수단이다. 임베디드 리눅스에서는 CANable Pro를 SocketCAN으로 올리고 `can-utils`로 원시 프레임을 확인한 다음, `cantools`로 DBC 기반 encode/decode 시험을 수행할 수 있다. 최신 승인 DBC의 버전 관리, 물리 버스 설정 검증, 격리된 시험 환경을 함께 적용해야 실제 차량 네트워크에 안전하게 활용할 수 있다.

## 참고 자료

- [CANable — Getting Started](https://www.canable.io/getting-started.html)
- [cantools GitHub 저장소](https://github.com/cantools/cantools)
- [cantools 공식 문서](https://cantools.readthedocs.io/en/stable/index.html)
- [CAN DBC File Explained — CSS Electronics](https://www.csselectronics.com/pages/can-dbc-file-database-intro)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [DBC File Format Documentation](http://mcu.so/Microcontroller/Automotive/DBC_File_Format_Documentation.pdf)
- [CANable을 이용한 CAN 통신](https://ola-page.tistory.com/50)

[^canable]: CANable, [Getting Started](https://www.canable.io/getting-started.html). CANable의 종단, SLCAN/candleLight 펌웨어, SocketCAN 설정 예시.
[^cantools]: [cantools 공식 문서](https://cantools.readthedocs.io/en/stable/index.html) 및 [GitHub 저장소](https://github.com/cantools/cantools). DBC decoding 명령행 예제와 multiplexing 지원.
[^css-dbc]: CSS Electronics, [CAN DBC File Explained](https://www.csselectronics.com/pages/can-dbc-file-database-intro). DBC 메시지·신호 정의, 물리값 변환과 J1939 DBC 사용 예시.
