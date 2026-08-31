# CAN 네트워크 시뮬레이션을 위한 도구와 접근 방법

> **과정 8 · 문제 3 답안**  
> 저장 파일명은 문제 문서에 명시되지 않아, 문제 제목을 기준으로 `CAN_네트워크_시뮬레이션_도구와_접근방법.md`로 정했다.  
> 안전 주의: 이 문서의 송신·부하·오류 주입은 `vcan` 또는 안전 ECU와 분리된 실습 벤치에서만 수행한다. 실제 차량의 CAN 배선·종단·bitrate를 의도적으로 바꿔 오류를 만들지 않는다.

## 1. CAN 네트워크 시뮬레이션의 목적

CAN 시뮬레이션은 실제 차량을 위험에 노출하지 않고 ECU 메시지 흐름, 신호 timeout, 버스 부하, 오류 처리, 애플리케이션의 복구 로직을 반복 검증하는 방법이다. 시뮬레이션 결과가 의미 있으려면 단순히 프레임을 한 번 보내는 것을 넘어, 실제 설계 명세의 ID·DLC·주기·신호값·timeout·부하 조건을 입력으로 사용해야 한다.

검증 대상은 다음처럼 나눈다.

| 검증 대상 | 시뮬레이션으로 확인할 내용 |
| --- | --- |
| 기능적 데이터 흐름 | ECU별 ID, DLC, payload, DBC 신호 decode, 수신 필터가 명세와 일치하는지 |
| 시간 특성 | 주기, 수신 간격, 최대 지연, 지터, 신호 timeout이 요구사항을 만족하는지 |
| 부하·처리량 | 동시 메시지 수와 주기가 증가할 때 처리량, drop, queue/CPU 사용량이 허용 범위인지 |
| 오류 처리 | 잘못된 DLC/알 수 없는 ID/counter 불연속/메시지 중단을 감지하고 안전 상태로 전환하는지 |
| 복구·안정성 | 오류가 끝난 뒤 정상 통신으로 회복하는지, 장시간 반복에서 누락·메모리 증가가 없는지 |

## 2. 도구 선택과 적용 범위

### 2.1 Linux 기반 도구 비교

| 도구·환경 | 강점 | 적합한 시험 | 한계 |
| --- | --- | --- | --- |
| **SocketCAN `vcan`** | 커널의 가상 CAN network device. 하드웨어 없이 `PF_CAN`, `ip`, `candump` 등 실제 SocketCAN API를 시험할 수 있다. | 애플리케이션 송수신·필터·DBC decode·timeout·로그 처리의 첫 검증 | 실제 CAN 트랜시버, 배선, 종단, 전자파, ACK·bit error·중재 지연을 물리적으로 재현하지 않는다. |
| **can-utils** | `candump`, `cansend`, `cangen`, `canplayer`, `canbusload`, `canerrsim` 등 SocketCAN 사용자 공간 도구를 제공한다.[^can-utils] | 프레임 관찰·생성·기록·재생·부하 관찰 | 가상 인터페이스의 수치는 실제 버스의 전기적 성능 측정값이 아니다. |
| **python-can + cantools** | Python으로 ECU 동작·시나리오·난수 seed·fault injection을 자동화하고 DBC로 신호를 해석할 수 있다. | 반복 가능한 기능·시간·신호 유효성 시험 | Python scheduler 지터 자체가 포함되므로 마이크로초 수준의 버스 지연 증명에는 부적합하다. |
| **QEMU CAN emulation** | 가상 CAN bus에 여러 emulated CAN controller를 연결하고 host SocketCAN과 연동할 수 있다.[^qemu] | guest OS·드라이버·controller 통합, CAN FD controller 모델 시험 | ECU의 실제 전기적 특성·실시간 부하를 완전히 대변하지 않는다. |
| **USB2CAN/CANable 격리 벤치** | 실제 컨트롤러·트랜시버·종단·배선을 포함한다. | bit timing, ACK, 오류 프레임, bus-off, 실장비 지연 확인 | 장비·배선이 필요하며 안전한 벤치 통제가 필요하다. |
| **HIL/상용 시뮬레이터** | 실제 ECU I/O, 전원, 센서 모델, fault injection을 결합할 수 있다. | 시스템 통합·안전 요구·회귀 시험 | 비용과 모델 구축·유지 부담이 크다. |

### 2.2 이번 실습의 선택

기본 환경으로 **`vcan` + can-utils + Python(`python-can`, 선택적으로 `cantools`)**를 선택한다. 이유는 별도 CAN 하드웨어 없이도 리눅스에서 실제 SocketCAN 소켓 API와 동일한 방식으로 프로그램을 검증할 수 있고, 데이터 흐름·주기·timeout·애플리케이션 오류 처리를 자동화하기 쉽기 때문이다. Linux 커널 문서는 `vcan`을 실제 컨트롤러 없이 CAN 프레임을 송수신하는 가상 CAN network device로 설명한다.[^socketcan]

단, 이 선택은 **소프트웨어·논리 시뮬레이션**을 위한 것이다. `vcan`의 통과·낮은 지연·오류 없음은 실차의 배선 품질이나 CAN 프로토콜 중재 성능이 검증됐다는 뜻이 아니다. 실제 bit timing, 종단, ACK, CRC/bit error, error-passive/bus-off와 전기적 잡음은 별도 USB2CAN 벤치 또는 HIL에서 검증해야 한다.

## 3. 가상 CAN 환경 구성

### 3.1 `vcan` 생성과 기본 확인

```bash
# 필요한 도구 설치 예시: 배포판·권한 정책에 맞게 조정
sudo apt install can-utils python3-pip
python3 -m pip install --user python-can cantools

# 가상 CAN 인터페이스 생성
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 인터페이스가 올라왔는지 확인
ip -details -statistics link show vcan0
```

터미널 A에서 수신을 기록하고, 터미널 B에서 프레임을 송신해 SocketCAN 경로를 먼저 확인한다.

```bash
# 터미널 A: timestamp가 있는 원시 로그
candump -L vcan0

# 터미널 B: 교육용 프레임 송신
cansend vcan0 100#0102030405060708
```

`vcan0`은 실습용으로 안전하지만, `can0`으로 이름만 바꾸어 실제 차량에 실행하는 것은 금지한다. 실제 인터페이스에서는 통신 규격·권한·안전 영향을 별도 검토해야 한다.

### 3.2 시나리오 입력 명세

시뮬레이터는 임의 난수만 보내면 실제성을 잃는다. 다음처럼 차량 네트워크 요구사항을 표로 정한 뒤 이를 generator와 monitor의 입력으로 쓴다.

| 가상 ECU | CAN ID | DLC | 주기 | timeout | 역할 |
| --- | ---: | ---: | ---: | ---: | --- |
| BrakeECU | `0x100` | 8 | 10 ms | 30 ms | 높은 우선순위의 제동 상태·counter |
| PowertrainECU | `0x180` | 8 | 20 ms | 60 ms | 엔진/구동 상태 |
| BodyECU | `0x300` | 8 | 100 ms | 300 ms | 바디 상태 |
| DiagnosticTool | `0x700` | 8 | 이벤트 | 해당 없음 | 실습용 진단/부하 프레임 |

CAN에서는 낮은 수치 ID가 중재에서 우선하므로 위 ID 계획은 제동 메시지에 더 높은 우선순위를 주는 의도를 표현한다. 다만 `vcan`만으로 물리 CAN 컨트롤러의 bit-wise 중재 지연을 계측했다고 주장해서는 안 된다. 이 표는 애플리케이션 차원의 deadline·timeout 검증 입력이다.

## 4. 데이터 흐름 시뮬레이션

### 4.1 주기 메시지 generator

다음 Python 예제는 `vcan0`에 세 개의 주기 메시지를 보내고, 각 payload 마지막 바이트에 alive counter를 넣는다. `SKIP_BRAKE_AFTER_SEC` 구간에는 BrakeECU 메시지를 의도적으로 멈춰 receiver timeout 시나리오를 만든다.

```python
# generator.py — vcan 전용 교육용 시뮬레이터
import time
import can

CHANNEL = "vcan0"
DURATION_SEC = 30
SKIP_BRAKE_AFTER_SEC = 15
SKIP_DURATION_SEC = 0.2

MESSAGES = [
    {"id": 0x100, "period": 0.010, "dlc": 8, "name": "BrakeECU"},
    {"id": 0x180, "period": 0.020, "dlc": 8, "name": "PowertrainECU"},
    {"id": 0x300, "period": 0.100, "dlc": 8, "name": "BodyECU"},
]

bus = can.Bus(interface="socketcan", channel=CHANNEL)
counter = {item["id"]: 0 for item in MESSAGES}
next_tx = {item["id"]: time.monotonic() for item in MESSAGES}
start = time.monotonic()

while time.monotonic() - start < DURATION_SEC:
    now = time.monotonic()
    elapsed = now - start
    for item in MESSAGES:
        if now < next_tx[item["id"]]:
            continue
        next_tx[item["id"]] += item["period"]

        # 15초 뒤 BrakeECU 프레임을 200 ms 동안 누락시켜 timeout을 시험한다.
        # ECU 내부 counter는 계속 진행한다고 가정하여, 복구 뒤 counter 불연속도 만든다.
        if (item["id"] == 0x100 and
                SKIP_BRAKE_AFTER_SEC <= elapsed < SKIP_BRAKE_AFTER_SEC + SKIP_DURATION_SEC):
            counter[item["id"]] = (counter[item["id"]] + 1) & 0x0F
            continue

        counter[item["id"]] = (counter[item["id"]] + 1) & 0x0F
        payload = bytearray(item["dlc"])
        payload[0] = 0x01                 # 교육용 상태값
        payload[-1] = counter[item["id"]] # alive counter
        bus.send(can.Message(arbitration_id=item["id"], data=payload,
                             is_extended_id=False))
    time.sleep(0.001)
```

### 4.2 receiver monitor와 timeout·counter 검사

다음 receiver는 수신 ID, DLC, alive counter, timeout을 검사한다. 실제 시스템에서는 DBC와 신호별 안전 요구사항을 연결해 값 범위·CRC/E2E·유효 상태도 함께 검사한다.

```python
# monitor.py — vcan 전용 교육용 수신·평가기
import time
import can

CHANNEL = "vcan0"
EXPECTED = {
    0x100: {"dlc": 8, "timeout": 0.030, "last": None, "counter": None},
    0x180: {"dlc": 8, "timeout": 0.060, "last": None, "counter": None},
    0x300: {"dlc": 8, "timeout": 0.300, "last": None, "counter": None},
}
bus = can.Bus(interface="socketcan", channel=CHANNEL)

while True:
    frame = bus.recv(timeout=0.005)
    now = time.monotonic()

    if frame is not None and frame.arbitration_id in EXPECTED:
        rule = EXPECTED[frame.arbitration_id]
        if len(frame.data) != rule["dlc"]:
            print(f"DLC error: 0x{frame.arbitration_id:X}")
            continue
        received_counter = frame.data[-1] & 0x0F
        if rule["counter"] is not None and received_counter != (rule["counter"] + 1) & 0x0F:
            print(f"Counter discontinuity: 0x{frame.arbitration_id:X}")
        rule["counter"] = received_counter
        rule["last"] = now

    for can_id, rule in EXPECTED.items():
        if rule["last"] is not None and now - rule["last"] > rule["timeout"]:
            print(f"Timeout: 0x{can_id:X}; enter simulated safe state")
            rule["last"] = now  # 같은 timeout을 반복 출력하지 않도록 기준 시각 갱신
```

실행은 수신기를 먼저 실행한 뒤 generator를 실행한다.

```bash
python3 monitor.py
# 다른 터미널에서
python3 generator.py
```

예상 결과는 15초 부근에서 BrakeECU(`0x100`)의 timeout과 counter discontinuity가 기록되고, 송신이 재개되면 정상 주기 프레임 수신이 재개되는 것이다. 이 문서는 실제 실행 로그를 생성하지 않았으므로, 이 내용은 **예상 판정**이며 실측 결과는 별도로 기록해야 한다.

## 5. 오류 패턴 시뮬레이션과 한계

### 5.1 `vcan`에서 재현 가능한 논리 오류

| 오류 패턴 | 주입 방법 | monitor가 확인할 동작 |
| --- | --- | --- |
| 메시지 누락 | 특정 ID 송신을 timeout보다 길게 중단 | timeout 검출, safe state 전환, 복구 후 정상화 |
| counter 불연속 | alive counter를 한 값 건너뛰어 송신 | counter error 기록 및 신호 invalid 처리 |
| 잘못된 DLC | 기대 DLC보다 짧은 payload 송신 | DLC error 기록, payload decode 거부 |
| 알 수 없는 ID | DBC/명세에 없는 ID를 송신 | 정책에 따라 로그화·무시, 안전 신호로 오해석하지 않음 |
| 범위 밖 신호 | DBC 물리값 범위를 넘어서는 raw 값 송신 | decode 뒤 범위 검사·경보·invalid 처리 |
| burst 부하 | 진단 ID를 짧은 간격으로 반복 송신 | 처리량·CPU·queue·정상 메시지 timeout을 측정 |

### 5.2 `vcan`만으로는 검증할 수 없는 오류

`vcan`은 CAN 프레임을 주고받는 소프트웨어 경로를 검증하지만 다음을 정밀하게 흉내 내지 않는다.

- 종단 저항 누락·중복, CAN_H/CAN_L 배선 이상, 접지/EMC 문제
- 실제 트랜시버의 ACK, CRC, bit/stuff/form error 및 error counter 증가
- 물리 CAN controller의 bit-wise 중재와 실제 bus-off 전이
- 케이블 길이·분기·bit timing·하드웨어 timestamp에 따른 실제 지연

따라서 오류 분석은 두 계층으로 나눈다. 먼저 `vcan`에서 메시지 누락·형식 오류·timeout·counter·부하 처리 로직을 반복 시험한다. 다음으로 USB2CAN 격리 벤치에서 동일 시나리오의 bit timing·종단·오류 상태를 확인한다. controller/driver까지 가상화할 필요가 있으면 QEMU의 CAN bus emulation을 사용해 emulated controller와 host SocketCAN을 연결할 수 있다.[^qemu]

## 6. 시뮬레이션 결과 분석과 성능·안정성 평가

### 6.1 기록할 지표

| 지표 | 계산·수집 방법 | 의미 |
| --- | --- | --- |
| 전달률 | `수신한 유효 프레임 / 예상 송신 프레임 × 100` | 메시지 누락·필터·처리 문제 확인 |
| 주기 오차·지터 | 같은 ID의 수신 시각 간격에서 명세 주기를 뺀 값 | 시간 요구와 Linux scheduling 영향을 확인 |
| 최대 지연 | 송신 timestamp와 수신 timestamp 차이(동일 clock 기준일 때) | deadline 충족 여부 판단 |
| timeout 수 | ID별 timeout 발생 횟수와 지속 시간 | 안전 상태 전환·복구 정책의 효과 확인 |
| 오류 검출률 | `감지된 의도적 오류 / 주입한 오류 × 100` | monitor의 오류 처리 완전성 확인 |
| 시스템 자원 | CPU, 메모리, SocketCAN RX/TX/drop/overrun 통계 | 부하 상황의 처리 여유 확인 |

다음 명령은 SocketCAN 인터페이스 통계를 확인하는 기본 방법이다.

```bash
ip -details -statistics link show vcan0
```

`can-utils`에는 트래픽 생성·기록·재생·부하 관찰 도구가 포함되어 있어, Python 시나리오의 결과를 독립적으로 확인하거나 기록 로그를 재생하는 데 활용할 수 있다.[^can-utils]

### 6.2 평가 기준 예시

| 평가 항목 | 기준 예시 | 해석 |
| --- | --- | --- |
| 기능 정확성 | 정의된 ID/DLC/payload를 모두 수신·decode | DBC·수신 필터·기본 데이터 흐름이 맞는지 판단 |
| 시간 정확성 | 10 ms·20 ms·100 ms 메시지의 최대 주기 오차가 프로젝트 한계 이내 | `vcan` 결과는 애플리케이션 scheduling 평가로 한정 |
| 오류 대응 | 주입한 timeout/DLC/counter 오류를 모두 탐지하고 safe state 기록 | 오류를 정상 데이터로 오해하지 않는지 판단 |
| 복구성 | 송신 복구 후 유효 프레임·counter가 정상화되고 반복 timeout 없음 | 복구 로직과 상태 관리 확인 |
| 부하 내성 | burst 중에도 안전 메시지 timeout·drop이 요구 한계 이내 | 큐·CPU·우선순위 설계 개선 근거 |

실제 수치가 없는 상태에서 “지연 0 ms” 또는 “오류율 0%”라고 쓰면 안 된다. 아래 표는 실습 후 로그로 채우는 결과 양식이다.

| 시험 ID/시나리오 | 설정 | 측정값 | 판정·개선 조치 |
| --- | --- | --- | --- |
| 정상 주기 송수신 | 기간, ID별 주기, Python/OS 버전 | 전달률, 평균/최대 주기 오차 | 요구사항과 비교 |
| BrakeECU 누락 | 누락 시작 시각·기간 | timeout 시각, 검출 횟수, 복구 시각 | timeout/안전 상태 정책 확인 |
| Counter/DLC 오류 | 주입 횟수·위치 | 검출률, 오탐 수 | validator·DBC 규칙 개선 |
| burst 부하 | 프레임 수·간격·실행 시간 | CPU, drop/overrun, 정상 ID 지터 | 부하 제한·주기·큐 개선 |
| 실장비 후속 시험 | CANable/USB2CAN, bitrate, 종단, 노드 수 | error frame/bus-off/실측 지연 | 물리 계층 문제 분리 |

## 7. 시뮬레이션 정확성과 신뢰성 확보 방법

시뮬레이션이 실제 상황을 얼마나 반영하는지는 도구 이름이 아니라 입력 명세와 검증 방법에 좌우된다.

1. **실제 명세 기반 입력:** ID, DLC, 주기, signal range, timeout, DBC, ECU 수를 승인된 네트워크 명세에서 가져온다.
2. **경계 조건 포함:** 정상 조건뿐 아니라 최고 부하, 메시지 누락, 잘못된 DLC, counter 불연속, 재시작 직후를 포함한다.
3. **재현성:** 시나리오 파일, Python 버전·패키지 버전, kernel version, `vcan` 이름, 난수 seed, 실행 시각을 로그와 함께 저장한다.
4. **독립 검증:** generator의 예상 프레임 수와 monitor의 수신 수를 대조하고, `candump` 로그와 별도 parser/DBC decode 결과를 교차 검증한다.
5. **계층별 주장 제한:** `vcan`은 소프트웨어 논리, QEMU는 controller/driver 통합, USB2CAN 벤치는 물리 CAN, HIL은 ECU/시스템 통합의 근거로만 사용한다.
6. **회귀 시험:** DBC, ID, 주기, gateway, ECU software가 바뀌면 같은 시나리오와 기준으로 다시 실행해 결과를 비교한다.

## 8. 결론

CAN 네트워크 시뮬레이션의 가장 접근성 높은 시작점은 Linux SocketCAN `vcan`과 can-utils, Python 자동화다. 이 조합으로 여러 ECU의 주기 메시지, 데이터 흐름, DBC 기반 해석, timeout·counter·DLC 오류, burst 부하에 대한 애플리케이션의 반응을 반복 검증할 수 있다. 그러나 가상 인터페이스 결과를 물리 CAN의 품질 보증으로 과장해서는 안 된다. 실제성을 확보하려면 승인된 네트워크 명세를 입력으로 쓰고, `vcan → QEMU/driver → 격리 USB2CAN 벤치 → HIL`처럼 검증 범위를 단계적으로 넓히며, 각 단계의 측정 한계와 근거를 분명히 기록해야 한다.

## 참고 자료

- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [Linux-CAN can-utils](https://github.com/linux-can/can-utils)
- [python-can 설정 문서](https://github.com/hardbyte/python-can/blob/main/doc/configuration.rst)
- [python-can Virtual interface 문서](https://python-can.readthedocs.io/en/v4.2.2/interfaces/virtual.html)
- [QEMU CAN Bus Emulation Support](https://www.qemu.org/docs/master/system/devices/can.html)

[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). `vcan` virtual CAN interface와 SocketCAN network device의 근거.
[^can-utils]: [linux-can/can-utils](https://github.com/linux-can/can-utils). `candump`, `cangen`, `canplayer`, `canbusload`, `canerrsim` 등 SocketCAN 사용자 공간 도구 목록.
[^qemu]: QEMU Documentation, [CAN Bus Emulation Support](https://www.qemu.org/docs/master/system/devices/can.html). emulated CAN controller·CAN bus와 host Linux SocketCAN 연결 지원.
