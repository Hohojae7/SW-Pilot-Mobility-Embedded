# CAN 네트워크 데이터 교환의 시뮬레이션과 분석

> **과정 8 · 문제 4 답안**  
> 저장 파일명은 문제 문서에 명시되지 않아, 문제 제목을 기준으로 `CAN_네트워크_데이터_교환의_시뮬레이션과_분석.md`로 정했다.  
> 안전 주의: 송신·부하·오류 시험은 `vcan` 또는 실차와 분리된 CAN 벤치에서만 실시한다. 실제 차량의 제동·조향·구동 네트워크에 임의 CAN 메시지를 보내지 않는다.

## 1. CAN 네트워크의 데이터 교환 방식

CAN(Controller Area Network)은 여러 ECU가 하나의 차동 버스를 공유하는 멀티마스터 브로드캐스트 네트워크다. Ethernet처럼 수신 장치의 MAC 주소를 지정하지 않고, **CAN ID**가 메시지의 의미와 버스 접근 우선순위를 나타낸다. 모든 ECU가 프레임을 볼 수 있으며, 수신 ECU는 자신에게 필요한 ID만 하드웨어 또는 SocketCAN 필터로 골라 처리한다.

### 1.1 데이터 프레임과 교환 순서

Classical CAN 데이터 프레임의 핵심 구조는 다음과 같다.

```text
SOF | Arbitration(ID, RTR) | Control(DLC) | Data(0~8 B) | CRC | ACK | EOF
```

| 단계 | 데이터 교환 과정 |
| --- | --- |
| 1. 송신 요청 | ECU가 신호값을 raw 데이터로 pack하고 CAN ID·DLC와 함께 송신을 요청한다. |
| 2. 중재 | 여러 ECU가 동시에 송신하면 ID bit 단위의 우성/열성 비교로 높은 우선순위 ID가 버스를 차지한다. |
| 3. 브로드캐스트 | 승리한 송신 ECU가 프레임을 전송하고, 모든 ECU가 프레임을 관찰한다. |
| 4. 수신·ACK | CRC·형식 검사를 통과한 수신 노드는 ACK slot에 응답한다. ACK는 수신 ECU가 응용 로직까지 처리했다는 뜻은 아니다. |
| 5. 신호 해석 | 수신 ECU는 ID·DLC를 확인하고 DBC/신호 명세에 따라 bytes를 물리값으로 decode한다. |
| 6. 오류 처리 | 오류가 발견되면 error flag와 오류 카운터가 동작하며, 프레임은 재전송될 수 있다. 오류가 지속된 노드는 error-passive·bus-off로 전이해 버스 교란을 줄인다. |

CAN의 중재는 프레임 전체를 충돌로 폐기하지 않는 **비파괴 중재**다. 송신 노드는 자신이 보낸 비트와 버스에서 읽은 비트를 비교하다가, 열성 비트를 보냈는데 우성 비트를 읽으면 중재에서 패배한 것으로 판단해 즉시 물러난다. 따라서 높은 우선순위 ID가 지연 없이 전송되고, 패배한 메시지는 다음 기회에 다시 전송된다.[^bosch-can]

### 1.2 데이터 교환의 장점과 한계

| 관점 | 장점 | 한계·설계 대응 |
| --- | --- | --- |
| 실시간성 | ID 우선순위로 안전·제어 메시지를 먼저 보낼 수 있다. | 높은 우선순위 트래픽이 과도하면 낮은 우선순위 메시지가 지연될 수 있으므로 ID·주기·부하 분석이 필요하다. |
| 신뢰성 | CRC, ACK, bit monitoring, bit stuffing, frame check와 error confinement을 제공한다. | 오류 검출은 송신자 인증이 아니다. 게이트웨이 allowlist와 접근 제어가 별도로 필요하다. |
| 비용 | 하나의 버스에 여러 ECU를 연결해 배선을 줄이고 생태계가 성숙했다. | 대용량 센서 데이터에는 대역폭이 제한되므로 차량용 Ethernet 등으로 분리한다. |
| 확장성 | 송신 ECU와 수신 ECU를 느슨하게 결합해 새 수신기를 추가하기 쉽다. | ID·DLC·신호 정의·DBC 버전을 통제하지 않으면 의미 충돌이 생긴다. |

## 2. 데이터 교환에서 발생하는 문제와 해결 방안

| 문제 | 원인 | 영향 | 해결 방법 |
| --- | --- | --- |
| 제어 신호 timeout | 메시지 주기·ID 설계가 부적절하거나 송신 ECU/버스가 멈춤 | 오래된 데이터를 사용해 잘못 제어할 위험 | 신호별 timeout·safe state를 정의하고, 주기·우선순위를 재설계한다. |
| 저우선순위 지연 | 고우선순위 ID가 너무 많거나 진단/로그 트래픽이 과도함 | 표시·바디·비안전 메시지가 늦거나 누락 | ID별 최악 지연과 bus load를 계산하고 불필요한 프레임을 줄인다. |
| error frame·bus-off | 종단·배선·bit timing·CAN FD 설정 불일치, 트랜시버 결함 | 송수신 중단·반복 재시작 | 양 끝 종단과 모든 노드의 설정을 확인하고, 오류 원인을 고친 뒤 재시작한다. |
| 값 해석 오류 | DBC의 endian·start bit·factor·signedness·DLC 불일치 | 속도·토크·온도 등 물리값 오해석 | DBC 버전을 통제하고 raw frame ↔ physical value 단위 시험을 둔다. |
| 비인가 메시지 | 진단/외부 도메인에서 ID 주입, gateway 전방향 전달 | 안전 도메인 침해·부하 증가 | ID·방향·주기·범위 allowlist, 인증된 진단, IDS·로그를 적용한다. |

## 3. 가상 환경의 데이터 교환 시뮬레이션

### 3.1 `vcan` 기반 환경 설정

Linux의 SocketCAN `vcan`은 CAN 하드웨어 없이 CAN 프레임 송수신과 socket/filter 로직을 검증할 수 있는 가상 network device다.[^socketcan]

```bash
sudo apt install can-utils python3-pip
python3 -m pip install --user python-can

sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up
ip -details -statistics link show vcan0
```

다음 명령으로 원시 데이터 교환을 먼저 확인한다.

```bash
# 터미널 A
candump -L vcan0

# 터미널 B
cansend vcan0 120#0102030405060708
```

### 3.2 시뮬레이션 네트워크 명세

실제성을 높이기 위해 임의 프레임 대신 ECU·ID·주기·timeout을 먼저 정의한다.

| 송신 ECU | 메시지 | ID | DLC | 주기 | 수신 ECU | timeout |
| --- | --- | ---: | ---: | ---: | --- | ---: |
| BrakeECU | BrakeStatus | `0x120` | 8 | 10 ms | Cluster, Gateway | 30 ms |
| PowertrainECU | PowertrainStatus | `0x180` | 8 | 20 ms | Cluster, Gateway | 60 ms |
| BodyECU | BodyStatus | `0x320` | 8 | 100 ms | Cluster | 300 ms |
| DiagnosticTool | DiagLoad | `0x700` | 8 | 이벤트/부하 | Gateway | 해당 없음 |

낮은 수치 ID인 `0x120`을 제동 상태에 배정한 것은 우선순위 설계의 예다. `vcan`에서는 실제 CAN controller의 bit-wise 중재 지연이나 전기적 오류가 재현되지 않으므로, 이 구성으로는 수신 애플리케이션의 deadline/timeout 처리와 CPU·큐 부하를 평가한다.

### 3.3 주기 송신과 수신 분석 프로그램

다음 예제는 세 ECU의 주기 메시지를 생성한다. `0x120` 메시지는 10초 후 100 ms 동안 의도적으로 누락해 timeout 상황을 만들며, payload 마지막 바이트는 alive counter다.

```python
# sender.py — vcan 전용 교육용 CAN 데이터 교환 시뮬레이터
import time
import can

SCENARIOS = [
    {"id": 0x120, "period": 0.010, "name": "BrakeECU"},
    {"id": 0x180, "period": 0.020, "name": "PowertrainECU"},
    {"id": 0x320, "period": 0.100, "name": "BodyECU"},
]

bus = can.Bus(interface="socketcan", channel="vcan0")
counter = {scenario["id"]: 0 for scenario in SCENARIOS}
next_tx = {scenario["id"]: time.monotonic() for scenario in SCENARIOS}
start = time.monotonic()

while time.monotonic() - start < 20:
    now = time.monotonic()
    elapsed = now - start
    for scenario in SCENARIOS:
        can_id = scenario["id"]
        if now < next_tx[can_id]:
            continue
        next_tx[can_id] += scenario["period"]

        # BrakeStatus를 10.0~10.1초 동안 보내지 않아 receiver timeout을 검증한다.
        if can_id == 0x120 and 10.0 <= elapsed < 10.1:
            counter[can_id] = (counter[can_id] + 1) & 0x0F
            continue

        counter[can_id] = (counter[can_id] + 1) & 0x0F
        payload = bytearray(8)
        payload[0] = 1                    # 교육용 상태값
        payload[7] = counter[can_id]      # alive counter
        bus.send(can.Message(arbitration_id=can_id, data=payload,
                             is_extended_id=False))
    time.sleep(0.001)
```

수신기는 ID·DLC·counter·timeout을 검사하고 수신 간격을 기록한다.

```python
# receiver.py — vcan 전용 교육용 분석기
import time
import can

RULES = {
    0x120: {"dlc": 8, "timeout": 0.030, "last": None, "counter": None, "gaps": []},
    0x180: {"dlc": 8, "timeout": 0.060, "last": None, "counter": None, "gaps": []},
    0x320: {"dlc": 8, "timeout": 0.300, "last": None, "counter": None, "gaps": []},
}
bus = can.Bus(interface="socketcan", channel="vcan0")

while True:
    frame = bus.recv(timeout=0.005)
    now = time.monotonic()

    if frame is not None and frame.arbitration_id in RULES:
        rule = RULES[frame.arbitration_id]
        if len(frame.data) != rule["dlc"]:
            print(f"DLC error: 0x{frame.arbitration_id:X}")
            continue
        if rule["last"] is not None:
            rule["gaps"].append(now - rule["last"])
        counter = frame.data[-1] & 0x0F
        if rule["counter"] is not None and counter != (rule["counter"] + 1) & 0x0F:
            print(f"Counter error: 0x{frame.arbitration_id:X}")
        rule["last"], rule["counter"] = now, counter

    for can_id, rule in RULES.items():
        if rule["last"] is not None and now - rule["last"] > rule["timeout"]:
            print(f"Timeout: 0x{can_id:X}; simulated safe state")
            rule["last"] = now
```

실행 순서는 다음과 같다.

```bash
# 터미널 A
python3 receiver.py

# 터미널 B
python3 sender.py
```

### 3.4 오류·부하 시나리오

| 시나리오 | 주입 방법 | 기대 분석 결과 |
| --- | --- | --- |
| 정상 데이터 교환 | 모든 주기 메시지 송신 | ID·DLC·counter가 정상이고 수신 간격이 명세 주기 주변에 분포 |
| 메시지 누락 | `0x120` 송신을 100 ms 중단 | 30 ms timeout 검출, safe state 기록, 재개 후 counter 오류와 정상 수신 확인 |
| 잘못된 DLC | 8바이트가 아닌 frame을 별도 송신 | receiver가 decode/제어 전에 DLC error로 거부 |
| 알 수 없는 ID | 명세 밖 ID를 전송 | 허용 목록 밖 메시지를 로그화·무시 |
| burst 부하 | `0x700` 진단 프레임을 단기간 반복 생성 | CPU·수신 지터·timeout·drop을 정상 시나리오와 비교 |
| 범위 오류 | DBC 물리 범위 밖 raw value를 전송 | decode 뒤 range check·invalid 처리 |

## 4. 시뮬레이션 결과 분석과 성능·안정성 평가

### 4.1 측정 지표

| 지표 | 계산 방법 | 평가 의미 |
| --- | --- | --- |
| 전달률 | `유효 수신 frame 수 / 예상 송신 frame 수 × 100` | 애플리케이션·필터·큐에서 메시지가 누락되는지 확인 |
| 수신 주기·지터 | 같은 ID의 연속 수신 시각 차이와 명세 주기의 차이 | 주기 메시지가 deadline에 맞는지 확인 |
| timeout 검출 시간 | 마지막 정상 수신부터 timeout 경보까지의 시간 | 수신 상태 관리와 safe state 전환 검증 |
| 오류 검출률 | `검출된 의도적 오류 / 주입한 오류 × 100` | DLC/counter/범위 validator의 완전성 확인 |
| 복구 시간 | 송신 복구부터 정상 counter·주기 수신까지의 시간 | 일시 장애 뒤 복구 정책 평가 |
| 자원 사용량 | CPU, 메모리, SocketCAN RX/TX/drop/overrun | 고부하에서 처리 여유와 병목 확인 |

`vcan` 통계는 다음 명령으로 기록한다.

```bash
ip -details -statistics link show vcan0
```

CAN 버스 부하를 대략 산정할 때는 다음을 사용한다. 실제 프레임 길이는 bit stuffing·오류·재전송에 따라 달라지므로, 이 식은 설계 초기 추정값이며 실장비 분석기로 확인해야 한다.

```text
estimated_bus_load ≈ Σ(frame_bits_i / period_i) / nominal_bitrate × 100 (%)
```

### 4.2 결과 해석과 개선 판단

| 관측 결과 | 해석 | 개선 방향 |
| --- | --- | --- |
| 정상 전달률 저하·drop 증가 | receiver 처리 또는 OS queue가 부하를 못 따라감 | ID filter, 수신 처리 최적화, 불필요한 로그/프레임 감소, 큐·CPU 여유 확인 |
| 고우선순위 메시지 timeout | 주기 구현 오류 또는 부하가 설계 한계를 넘음 | 안전 메시지 주기·priority 재검토, 진단/로그 트래픽 제한, 실제 bus load 분석 |
| counter/DLC 오류 미검출 | validator 요구사항이 불완전 | DBC·신호 명세에 counter/DLC/range 규칙을 추가하고 회귀 시험화 |
| timeout 뒤에도 오래된 값 사용 | invalid·safe state 정책 부재 | 신호 valid flag·timestamp·fallback 상태를 제어 로직에 전달 |
| `vcan`에서는 통과하지만 실장비에서 오류 | 물리 계층 또는 driver/controller 차이 | 종단·배선·bit timing·트랜시버·hardware timestamp를 USB2CAN 벤치에서 점검 |

실측하지 않은 결과를 임의로 채우지 않고 다음 양식에 실행 로그를 기록한다.

| 시험 | 시뮬레이션 설정 | 실습 후 측정값 | 판정·개선 조치 |
| --- | --- | --- | --- |
| 정상 주기 | 실행 시간, ID별 주기, OS/Python 버전 | 전달률, 평균/최대 수신 간격 | 요구사항과 비교 |
| `0x120` 누락 | 누락 시작 시각·기간 | timeout 시각, counter 검출, 복구 시각 | safe state·복구 정책 검토 |
| DLC/ID/range 오류 | 오류 종류·횟수 | 검출률, 오탐·미탐 | 수신 validator 개선 |
| burst 부하 | 프레임 수·간격·기간 | CPU, drop/overrun, 정상 ID 지터 | ID·주기·큐 정책 개선 |
| 실장비 후속 시험 | USB2CAN, bitrate, 종단, 노드 수 | error frame/bus-off/실측 지연 | 물리 계층 원인 분리 |

## 5. 임베디드 리눅스에서의 CAN 데이터 교환 구현·최적화

### 5.1 SocketCAN 구현 구조

SocketCAN은 CAN controller driver를 Linux network device로 등록하고, 사용자 공간에는 `PF_CAN`/`CAN_RAW` socket API를 제공한다. 이를 사용하면 `can0`/`vcan0`을 bind한 뒤 일반적인 `read()`·`write()`·`recv()`·`send()` 방식으로 프레임을 교환할 수 있다.[^socketcan]

실장비 CAN 인터페이스의 기본 설정 예시는 다음과 같다. bit rate와 CAN FD 여부는 버스의 모든 노드와 일치해야 한다.

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 berr-reporting on restart-ms 100
sudo ip link set can0 up
ip -details -statistics link show can0
```

### 5.2 C SocketCAN 수신 필터 예제

아래 예제는 필요한 ID만 커널 SocketCAN 필터로 수신한다. 응용프로그램이 모든 프레임을 받고 사용자 공간에서 버리는 방식보다 불필요한 wake-up과 처리량을 줄이는 데 도움이 된다.

```c
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <sys/socket.h>
#include <net/if.h>
#include <linux/can.h>
#include <linux/can/raw.h>

int open_brake_receiver(void) {
    int s = socket(PF_CAN, SOCK_RAW, CAN_RAW);
    struct ifreq ifr = {0};
    struct sockaddr_can addr = {0};
    struct can_filter filter = { .can_id = 0x120,
                                 .can_mask = CAN_SFF_MASK | CAN_EFF_FLAG };

    if (s < 0) return -1;
    if (setsockopt(s, SOL_CAN_RAW, CAN_RAW_FILTER, &filter, sizeof(filter)) < 0) goto fail;
    strncpy(ifr.ifr_name, "can0", IFNAMSIZ - 1);
    if (ioctl(s, SIOCGIFINDEX, &ifr) < 0) goto fail;
    addr.can_family = AF_CAN;
    addr.can_ifindex = ifr.ifr_ifindex;
    if (bind(s, (struct sockaddr *)&addr, sizeof(addr)) < 0) goto fail;
    return s;

fail:
    close(s);
    return -1;
}
```

### 5.3 구현 최적화 원칙

- 필요한 CAN ID만 SocketCAN filter로 받고, 수신 뒤에는 DLC·counter·CRC/E2E·범위·timestamp를 바로 검사한다.
- 수신 처리와 느린 파일/네트워크 로그 전송을 분리해, 로그 지연이 제어 메시지 처리를 막지 않게 한다.
- 메시지마다 마지막 수신 시각과 valid 상태를 유지하고 timeout 시 오래된 값을 사용하지 않는다.
- 임의로 OS 우선순위를 높이기 전에 주기·부하·큐·필터를 먼저 개선한다. 실시간 스케줄링은 시스템 전체 안전성 검토 뒤 제한적으로 적용한다.
- `restart-ms`는 bus-off 뒤 자동 재시작을 도울 수 있지만 근본 원인을 해결하지 않는다. 반복 bus-off는 배선·종단·bit timing·트랜시버부터 조사한다.

## 6. 시뮬레이션 정확성과 한계

`vcan` 시뮬레이션의 장점은 안전하고 재현 가능하며 SocketCAN 애플리케이션을 빠르게 검증할 수 있다는 점이다. 그러나 다음을 실제로 재현하지 못한다.

- CAN_H/CAN_L의 배선·종단 저항·접지·EMC 문제
- 실제 CAN controller의 ACK·CRC·bit/stuff/form error 및 error counter
- 물리 버스 중재 지연, 케이블 길이·분기·bit timing의 영향
- 실제 ECU의 전원·센서 입력·우선순위 스케줄링

따라서 시뮬레이션 결과의 신뢰성은 다음처럼 확보한다.

1. 실제 네트워크 명세와 DBC의 ID·DLC·신호 범위·주기·timeout을 시나리오 입력으로 사용한다.
2. 정상·최대 부하·메시지 누락·형식 오류·복구 조건을 모두 시험한다.
3. scenario·코드·OS/kernel·Python 패키지 버전·실행 시각·난수 seed·로그를 함께 보관해 재현성을 만든다.
4. generator의 예상 frame 수, receiver의 수신 수, `candump` 로그를 교차 검증한다.
5. `vcan` 통과 뒤에는 분리된 USB2CAN 벤치에서 종단·bitrate·error frame·bus-off·hardware timestamp를 확인하고, 안전 핵심 기능은 HIL/실차 검증으로 확장한다.

## 7. 결론

CAN 데이터 교환은 ID 기반 비파괴 중재, 브로드캐스트 수신, DBC 기반 신호 해석, 오류 검출·격리를 결합한 제어 통신 방식이다. Linux `vcan` 시뮬레이션은 이 데이터 흐름과 timeout·counter·DLC·부하 처리 로직을 안전하게 검증하는 좋은 출발점이며, SocketCAN filter와 수신 상태 관리로 임베디드 리눅스 구현을 효율화할 수 있다. 다만 가상 시뮬레이션 결과만으로 실제 CAN 물리 계층의 성능과 안정성을 보증할 수는 없다. 명세 기반 시나리오, 측정 가능한 평가 지표, 재현 가능한 로그, USB2CAN/HIL 후속 검증을 결합해야 신뢰성 있는 결론을 낼 수 있다.

## 참고 자료

- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [Bosch CAN Specification 2.0](https://tech-tools.com/files/can2spec.pdf)
- [Linux-CAN can-utils](https://github.com/linux-can/can-utils)
- [python-can 문서](https://python-can.readthedocs.io/)

[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). SocketCAN socket API, `vcan`, network device 설정 및 bus-off 관리 근거.
[^bosch-can]: Bosch, [CAN Specification 2.0](https://tech-tools.com/files/can2spec.pdf). ID 기반 중재와 CAN 오류 검출의 기본 원리.
