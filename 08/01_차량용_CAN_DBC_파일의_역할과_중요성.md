# 차량용 CAN DBC 파일의 역할과 중요성

> **과정 8 · 문제 1 답안**  
> 대상 환경: 임베디드/데스크탑 리눅스, SocketCAN 지원 CAN 인터페이스, 분리된 실습용 CAN 버스  
> 안전 주의: DBC를 이용한 프레임 인코딩·송신은 `vcan` 또는 안전 ECU와 분리된 실습 버스에서만 수행한다. DBC를 가지고 있다는 사실은 실차에 임의 제어 메시지를 보내도 된다는 권한이 아니다.

## 1. DBC 파일의 정의와 역할

DBC(Database CAN)는 CAN 프레임의 원시 ID·바이트를 사람이 이해할 수 있는 물리 신호로 변환하기 위한 **CAN 데이터베이스 텍스트 파일**이다. CAN 자체는 “ID `0x180`, 데이터 `2E 16 D2 04 01 00 00 00`”을 전달할 뿐, 그 값이 차량 속도인지 엔진 회전수인지, 어떤 바이트 순서와 단위인지 알려 주지 않는다. DBC는 이 해석 규칙을 명시한다.[^css-dbc]

DBC는 보통 다음 정보를 담는다.

| DBC 정보 | 역할 |
| --- | --- |
| 노드(`BU_`) | 송신·수신 ECU 이름을 정의한다. |
| 메시지(`BO_`) | CAN ID, 메시지 이름, DLC, 송신 ECU를 정의한다. |
| 신호(`SG_`) | 데이터 안의 start bit, bit length, endian, 부호, factor, offset, 범위, 단위, 수신 ECU를 정의한다. |
| 값 표(`VAL_`) | `0/1` 같은 정수 상태를 `Released/Pressed`처럼 사람이 읽는 값으로 매핑한다. |
| 주석·속성(`CM_`, `BA_`) | 메시지 설명, 프레임 형식, 주기, 송신 방식, 버전 등의 추가 메타데이터를 담는다. |
| 다중화(multiplexing) | 같은 ID라도 multiplexer 값에 따라 서로 다른 신호 정의를 적용한다. |

따라서 DBC는 CAN 버스를 바꾸는 펌웨어나 통신 프로토콜이 아니라, CAN 데이터를 **일관되게 해석·생성·검증하기 위한 계약서**에 가깝다. ECU 개발자, 테스트 장비, 데이터 로거, HIL 시뮬레이터, 텔레매틱스 서비스가 같은 DBC 버전을 사용해야 같은 프레임을 같은 물리값으로 해석한다.

## 2. DBC 파일의 구조와 구체적 신호 표현

아래는 설명용 DBC 일부이다. 실제 차량의 ID·신호 정의가 아니며, 실차에 송신하기 위한 자료로 사용해서는 안 된다.

```dbc
VERSION "Training-1.0"

NS_ :

BS_:

BU_: ECU_Engine ECU_Cluster

BO_ 384 VehicleStatus: 8 ECU_Engine
 SG_ VehicleSpeed : 0|16@1+ (0.01,0) [0|250] "km/h" ECU_Cluster
 SG_ EngineSpeed  : 16|16@1+ (0.25,0) [0|16383.75] "rpm" ECU_Cluster
 SG_ BrakePressed : 32|1@1+ (1,0) [0|1] "" ECU_Cluster

VAL_ 384 BrakePressed 0 "Released" 1 "Pressed" ;
CM_ SG_ 384 VehicleSpeed "Training example only; little-endian 16-bit speed.";
```

### 2.1 핵심 문법 해석

```text
BO_ 384 VehicleStatus: 8 ECU_Engine
│   │   │              │  └─ 송신 ECU
│   │   │              └─ DLC(바이트)
│   │   └─ 메시지 이름
│   └─ CAN ID: DBC에서는 보통 10진수로 기록
└─ 메시지 정의

SG_ VehicleSpeed : 0|16@1+ (0.01,0) [0|250] "km/h" ECU_Cluster
│   │              │ │  │      │       │       └─ 수신 ECU
│   │              │ │  │      │       └─ 단위
│   │              │ │  │      └─ 물리값 범위
│   │              │ │  └─ factor, offset
│   │              │ └─ `+`: unsigned (`-`면 signed)
│   │              └─ `@1`: Intel/little-endian (`@0`은 Motorola/big-endian)
│   └─ start bit | bit length
└─ 신호 정의
```

물리값의 일반식은 다음과 같다.

```text
physical_value = raw_value × factor + offset
```

예를 들어 `VehicleStatus`의 data가 `2E 16 D2 04 01 00 00 00`이면, `VehicleSpeed`는 little-endian 16비트이므로 raw 값은 `0x162E = 5678`이고, `5678 × 0.01 = 56.78 km/h`이다. `EngineSpeed`는 `0x04D2 = 1234`이므로 `1234 × 0.25 = 308.5 rpm`이며, `BrakePressed`는 `1`이므로 값 표에 따라 `Pressed`로 해석된다.

### 2.2 정확한 DBC 작성에서 특히 중요한 항목

- **ID와 프레임 형식:** 표준(11비트)과 확장(29비트) ID를 혼동하면 다른 메시지로 해석할 수 있다. DBC 도구마다 확장 ID 표현 규칙도 확인해야 한다.
- **start bit·endian:** 같은 두 바이트라도 Intel/little-endian과 Motorola/big-endian의 raw 값이 다르다. 추측하지 말고 네트워크 명세를 기준으로 작성한다.
- **bit length·signedness:** 음수가 가능한 토크·온도 등은 signed 값인지 확인한다. 잘못 쓰면 음수가 큰 양수로 보일 수 있다.
- **factor·offset·unit:** `0.01 km/h`, `0.25 rpm`, `-40 °C` offset 등 물리 변환 규칙을 정확히 정의해야 한다.
- **DLC·CAN FD:** Classical CAN과 CAN FD의 허용 데이터 길이가 다르므로 메시지 DLC 및 장비 지원을 명세와 일치시킨다.
- **multiplexing:** 하나의 ID가 selector 값에 따라 다른 payload 의미를 가질 수 있다. 이 경우 selector와 각 분기 신호를 모두 정의하고 시험해야 한다.[^css-dbc]

## 3. 차량 통신 시스템에서 DBC가 중요한 이유

### 3.1 동일한 신호 의미를 공유하는 기준

차량 개발에는 ECU 공급사, 차량 제조사, 시험팀, 진단팀, 데이터 분석팀 등 여러 조직이 참여한다. DBC가 없거나 버전이 다르면 같은 바이트를 서로 다른 단위·스케일로 해석하는 통합 결함이 생긴다. DBC는 다음 대상이 공유하는 단일 기준(source of truth)이 된다.

- ECU 송신/수신 소프트웨어의 신호 인코딩·디코딩
- CAN 분석기와 데이터 로거의 신호 표시·그래프·경보
- HIL/SIL 시험에서의 프레임 생성과 기대값 검증
- 게이트웨이의 CAN–Ethernet/클라우드 신호 변환
- 진단·서비스·플릿 데이터의 단위 정규화와 분석

### 3.2 안전·품질·보안에 미치는 영향

DBC 자체가 CAN 메시지 인증이나 암호화를 제공하지는 않는다. 하지만 ID, 신호 범위, 주기, 송·수신 ECU, counter/CRC/E2E 관련 속성을 명확히 관리하면 다음과 같은 안전·품질 활동의 기반이 된다.

| 위험 | DBC 기반 완화 방법 |
| --- | --- |
| 신호 단위/스케일 불일치 | factor·offset·unit과 경계값을 DBC와 자동 시험에 고정한다. |
| 오래된 데이터 사용 | 주기·timeout·alive counter 관련 속성을 신호 요구사항과 함께 관리한다. |
| 잘못된 ID 해석 | ID·DLC·프레임 형식·송신 ECU를 검증하고 수신 필터를 적용한다. |
| 임의 메시지 주입 | 게이트웨이 allowlist를 DBC의 ID·방향·최대 빈도와 대조한다. 단, DBC만으로 보안이 완성되지는 않는다. |
| 배포 중 호환성 깨짐 | DBC 버전을 ECU 소프트웨어/시험 데이터와 함께 고정하고 변경 검토·회귀 시험을 수행한다. |

## 4. 임베디드 리눅스에서 DBC 활용하기

### 4.1 도구의 역할 분리

문제의 실습 항목에 적힌 `canutils`는 일반적으로 `can-utils`를 뜻한다. `can-utils`는 SocketCAN 인터페이스에서 원시 CAN 프레임을 송수신·기록하는 도구 모음이다. `candump`, `cansend`, `cangen` 등은 DBC를 자동 해석하지 않는다.

`caltools`라는 일반적인 CAN DBC 도구는 확인되지 않았으며, 여기서는 널리 쓰이는 Python 패키지 **`cantools`**를 활용한다. `cantools`는 DBC를 포함한 여러 CAN 데이터베이스 형식을 파싱하며, 문서에는 `candump` 출력에 DBC 디코더를 연결하는 사용 예가 있다.[^cantools]

| 도구 | 역할 |
| --- | --- |
| SocketCAN | 리눅스 커널의 CAN network device·`PF_CAN` socket 인터페이스 |
| can-utils | `candump`로 원시 프레임 수신/로그, `cansend`로 실습 프레임 송신, `cangen`으로 부하 시험 |
| python-can | Python에서 SocketCAN 버스와 CAN 메시지를 다루는 인터페이스 |
| cantools | DBC 로드, 신호 encode/decode, 명세 검증 및 테스트 지원 |

SocketCAN은 CAN 컨트롤러를 Linux network device로 구현하고 Berkeley socket 형태의 API를 제공한다.[^socketcan] 따라서 USB2CAN 등이 SocketCAN 장치로 등록되면 보통 `can0`을 대상으로 통신한다.

### 4.2 안전한 실습 절차

먼저 가상 CAN 인터페이스에서 DBC와 디코더 동작을 검증한다.

```bash
# 필요한 패키지의 예시: 배포판·권한 정책에 따라 달라질 수 있음
sudo apt install can-utils python3-pip
python3 -m pip install --user python-can cantools

# 가상 CAN 생성
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 터미널 A: 원시 프레임 수신
candump -L vcan0

# 터미널 B: 위 예제의 VehicleStatus 프레임 송신
cansend vcan0 180#2E16D20401000000
```

실장비에서는 USB2CAN을 SocketCAN 드라이버로 연결한 뒤, 모든 노드와 같은 bitrate로 `can0`을 올린다.

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 berr-reporting on restart-ms 100
sudo ip link set can0 up
ip -details -statistics link show can0
```

bitrate, 종단 저항, CAN/CAN FD 모드가 다른 노드와 일치하지 않으면 ACK 오류와 bus-off가 발생할 수 있다. `restart-ms`는 오류 원인을 고치는 기능이 아니므로, bus-off가 반복되면 배선·종단·bit timing·트랜시버를 먼저 진단해야 한다.[^socketcan]

### 4.3 DBC를 이용한 Python 디코딩·인코딩 예제

아래 코드는 앞의 교육용 `vehicle_status.dbc`를 로드하여 `vcan0`에서 수신한 프레임을 물리값으로 해석한다.

```python
import can
import cantools

db = cantools.database.load_file("vehicle_status.dbc")
bus = can.Bus(interface="socketcan", channel="vcan0")

for frame in bus:
    try:
        message = db.get_message_by_frame_id(frame.arbitration_id)
        signals = message.decode(frame.data, decode_choices=True)
        print(f"{message.name}: {signals}")
    except KeyError:
        # DBC에 정의되지 않은 ID는 정상 신호로 간주하지 않고 기록한다.
        print(f"Unknown CAN ID: 0x{frame.arbitration_id:X}")
    except Exception as error:
        print(f"Decode error: {error}")
```

역방향으로, 물리 신호값을 시험 프레임으로 만들 수도 있다. 다음 코드는 **`vcan0`에서만** 실행한다.

```python
payload = db.encode_message(
    "VehicleStatus",
    {"VehicleSpeed": 56.78, "EngineSpeed": 308.5, "BrakePressed": 1},
)
frame = can.Message(arbitration_id=0x180, data=payload, is_extended_id=False)
bus.send(frame)
```

명령행에서 `candump` 결과를 바로 해석할 때는 `cantools`가 제공하는 다음과 같은 파이프라인을 쓸 수 있다.[^cantools]

```bash
candump vcan0 | python3 -m cantools decode vehicle_status.dbc
```

## 5. 실제 차량 네트워크에서의 DBC 사용 사례 분석

### 사례 1 — 상용차 J1939 데이터 로깅과 엔진 신호 분석

상용차 CAN 네트워크에서는 J1939 메시지와 DBC를 결합해 원시 프레임을 엔진 회전수, 차량 속도, 온도처럼 물리 단위의 신호로 복원할 수 있다. CSS Electronics의 J1939 예시는 트럭에서 기록한 원시 ID/바이트를 DBC 규칙으로 해석해 EngineSpeed를 rpm 값으로 표시한다.[^css-dbc]

**분석:** 데이터 로거가 원시 프레임만 저장하면 사후 분석 때 ID별 바이트 위치·스케일을 다시 찾아야 한다. 동일 버전의 DBC를 로그와 함께 보관하면 시간에 따른 속도·회전수 추이를 그래프로 그리거나, 범위 초과·통신 timeout을 자동 탐지할 수 있다. 이 방식은 플릿 관리, 시험 주행, 고장 분석에 유용하다.

### 사례 2 — ECU 공급사와 차량 제조사 간 인터페이스 통합

차량 제조사는 “BMS가 100 ms마다 BatteryVoltage를 송신하고, cluster와 gateway가 이를 수신한다”와 같은 통신 요구를 DBC에 반영해 공급사에 배포할 수 있다. 송신 ECU는 DBC대로 raw 값을 인코딩하고, 수신 ECU·HIL 장비·시험 자동화는 같은 DBC로 디코딩해 기대값을 비교한다.

**분석:** 이 사례에서 DBC는 통합 계약서다. `BatteryVoltage`의 factor를 바꾸거나 start bit를 옮기면 동일 ID라도 하위 호환성이 깨진다. 따라서 DBC 변경은 ECU software와 별개 텍스트 수정으로 취급하지 않고, 버전·변경 사유·영향 ECU·자동 decode/encode 시험 결과를 함께 검토해야 한다.

### 사례 3 — 게이트웨이·텔레매틱스의 CAN 신호 정규화

게이트웨이는 CAN 프레임을 Ethernet/클라우드용 JSON·protobuf 등의 공통 신호로 바꿀 수 있다. 예를 들어 DBC를 이용해 `0x180`의 두 바이트를 숫자 `VehicleSpeed: 56.78, unit: km/h, receivedAt: ...`로 변환한다.

**분석:** 이 방식은 CAN ID나 endian을 모르는 상위 서비스가 일관된 단위로 데이터를 쓰게 한다. 반면 게이트웨이의 DBC가 ECU와 다르면 잘못된 값이 대규모 서비스로 전파될 수 있다. 수신 ID·DLC·주기·범위·DBC 버전을 검사하고, 허용되지 않은 ID는 전달하지 않는 정책이 필요하다.

### 사례에서 얻는 결론

실차 DBC는 대개 OEM 또는 공급사의 지적재산이며, 공개된 DBC·임의 역공학 결과를 차량 제어에 사용해서는 안 된다. 권한 있는 최신 명세를 사용하고, DBC는 로그/코드/테스트와 함께 버전 관리해야 한다. DBC는 데이터의 의미를 보장하는 도구이지 송신 권한·기능 안전 인증·보안 인증을 대신하지는 않는다.

## 6. DBC 품질 관리와 문제 해결

| 문제 | 원인 | 영향 | 해결 방법 |
| --- | --- | --- | --- |
| 값은 수신되지만 물리값이 비정상 | endian, start bit, signedness, factor/offset 오류 | 속도·온도·토크가 잘못 표시되거나 잘못 판단됨 | 원시 프레임과 명세를 대조하고, 경계값 포함 decode 단위 시험을 만든다. |
| 신호가 갑자기 다른 의미로 해석됨 | 같은 ID의 DBC 버전 불일치 | gateway·HIL·logger·ECU 간 통합 결함 | DBC version ID를 릴리스에 고정하고, 호환성 표와 변경 검토를 운영한다. |
| 일부 신호만 계속 잘못 해석됨 | multiplexor 정의 누락 또는 selector 조건 오류 | 동일 ID의 여러 payload가 뒤섞여 보임 | selector와 각 multiplexed signal을 명시하고 모든 selector 값으로 시험한다. |
| 프레임 decode 실패 또는 수신 오류 | ID/DLC/표준·확장 ID 불일치, CAN FD 정의 누락 | 데이터 손실·오탐 | 인터페이스의 CAN/CAN FD 설정과 DBC의 frame format/DLC를 대조한다. |
| DBC로 만든 프레임이 위험한 제어를 유발 | 테스트 코드가 실차에 연결되었거나 범위 검증 없음 | 안전 위험 | 송신은 vcan/격리 벤치로 제한하고, 메시지 allowlist·범위·rate limit·권한 통제를 둔다. |

### 권장 버전 관리 절차

1. DBC를 Git 등 변경 이력 관리 저장소에서 소스 코드와 함께 관리한다.
2. 변경마다 신호명, ID, start bit, factor, unit, 주기, 송수신 ECU의 변화를 검토한다.
3. 대표 raw frame ↔ 기대 physical value의 encode/decode 자동 시험을 실행한다.
4. ECU firmware, HIL 구성, gateway, 데이터 로거에 배포할 DBC 버전을 릴리스 노트에 고정한다.
5. 로그 파일에는 수집 당시 사용한 DBC 버전과 인터페이스 설정(bitrate, CAN FD 여부)을 함께 저장한다.

## 7. 결론

DBC 파일은 CAN 원시 프레임을 차량 신호의 물리값으로 바꾸고, 여러 ECU·도구·조직이 같은 통신 의미를 공유하게 만드는 핵심 데이터베이스다. 정확한 ID, 신호 위치, endian, 스케일, 범위, 단위, 다중화 정의가 있어야 리눅스 기반 수집기·게이트웨이·시험 도구가 신뢰성 있게 동작한다. 임베디드 리눅스에서는 SocketCAN과 `can-utils`로 원시 프레임을 다루고, `cantools`로 DBC를 로드해 신호를 decode/encode할 수 있다. 다만 DBC는 안전·보안·송신 권한을 대체하지 않으므로, 최신 승인 DBC의 버전 관리와 분리된 시험 환경을 반드시 함께 적용해야 한다.

## 참고 자료

- [CAN DBC File Explained — CSS Electronics](https://www.csselectronics.com/pages/can-dbc-file-database-intro)
- [cantools GitHub 저장소](https://github.com/cantools/cantools)
- [cantools 공식 문서](https://cantools.readthedocs.io/en/latest/)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [Python CAN BUS tools로 CAN 데이터 받기](https://velog.io/@juyeon048/CAN-Python-CAN-BUS-tools%EB%A1%9C-CAN-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B0%9B%EC%95%84%EC%98%A4%EA%B8%B0)
- [can-utils 명령 예시](https://m.blog.naver.com/aram_father/221734050187)

[^css-dbc]: CSS Electronics, [CAN DBC File Explained](https://www.csselectronics.com/pages/can-dbc-file-database-intro). DBC의 메시지·신호 문법, 물리값 변환, value table, multiplexing 및 J1939 예시.
[^cantools]: [cantools 공식 문서](https://cantools.readthedocs.io/en/latest/) 및 [GitHub 저장소](https://github.com/cantools/cantools). DBC 파싱과 `candump` 출력의 명령행 디코딩 예시.
[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). CAN network device, `PF_CAN`, `vcan`, bit timing 및 오류 상태 관리 근거.
