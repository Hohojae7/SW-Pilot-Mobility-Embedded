# CAN 네트워크 시뮬레이션

> 대상: 차량 CAN network의 메시지 흐름, 주기, ID 우선순위, 데이터 해석, 부하와 오류 조건을 안전하게 실습  
> 구현 환경: Linux SocketCAN vcan, can-utils, python-can, Cangaroo, 선택적으로 QEMU·CANable 벤치  
> 원칙: 시뮬레이션에서 생성한 frame·로그를 실제 차량 CAN에 재생하거나 송신하지 않는다. 실제 bus 시험은 별도의 승인된 two-node bench와 안전 절차에서 수행한다.

## 1. CAN 네트워크 시뮬레이션의 의미

CAN 네트워크 시뮬레이션은 실제 ECU·sensor를 모두 연결하지 않고도 가상의 CAN node, CAN ID, 주기, payload, bus 상태를 구성해 통신 동작을 관찰·분석하는 방법이다. 차량 네트워크 설계 단계에서 메시지 충돌 가능성, 주기 지터, data decoding, logging 성능, timeout 처리, 오류 대응을 반복 검증할 수 있다.

시뮬레이션의 목적은 “CAN frame이 보인다”는 것에 그치지 않는다. 다음 질문에 답할 수 있어야 한다.

- 어떤 ECU가 어떤 CAN ID를 어떤 주기로 송신하는가?
- 낮은 수치의 CAN ID가 arbitration에서 우선되는 구조가 주기·지연에 어떤 영향을 주는가?
- receiver가 message timeout, counter discontinuity, DLC 변화, checksum 오류를 감지하는가?
- DBC의 byte order, scale, offset, signedness가 raw payload과 일치하는가?
- bus load, CPU 사용량, logging queue, timestamp 지터가 허용 기준을 넘는가?
- sensor·ECU·adapter가 일부 멈추거나 늦어졌을 때 프로그램이 오래된 데이터를 사용하는가?

Linux SocketCAN은 CAN driver를 network interface로 다루고 PF_CAN socket API를 제공한다.[^socketcan] 따라서 실제 CAN adapter가 없어도 vcan(virtual CAN)과 같은 interface에서 여러 sender·receiver·logger를 연결해 application 수준의 CAN 흐름을 검증할 수 있다.

## 2. 주요 도구와 역할

| 도구 | 역할 | 강점 | 한계·주의 |
| --- | --- | --- | --- |
| Cangaroo | GUI 기반 CAN analyzer, frame 표시·송신·DBC decoding | CANable 계열과 standard/FD frame, DBC를 화면에서 확인하기 편리 | 버전·backend별 지원 범위를 확인해야 하며 Send는 실제 bus 송신 |
| SocketCAN | Linux CAN interface/PF_CAN 기반 | 통일된 CAN API, kernel filter, 실제 adapter와 vcan에 공통 적용 | hardware driver·physical bus 품질을 대신하지 않음 |
| vcan | Linux virtual local CAN interface | hardware 없이 sender·receiver·logger·filter를 안전하게 검증 | 실제 bus arbitration, ACK, wiring, termination, bit error를 재현하지 않음 |
| can-utils | candump, cansend, cangen, canplayer, canbusload, cansniffer 등 CLI 도구 | 빠른 관찰·로그·부하·생성·재생 실험 | cansend/cangen/canplayer는 실제 can0에 사용하면 실제 traffic을 주입함 |
| python-can | Python의 Bus/Message/Listener/log API | 자동화된 generator·monitor·regression test·파일 I/O | backend·queue·timestamp semantics를 실제 환경과 맞춰야 함 |
| QEMU CAN | guest OS·CAN controller·host CAN/vcan 연결을 포함한 emulation | embedded Linux image·driver·application 통합 시험 | 설정 난이도와 실행 비용이 높고 실제 transceiver·배선 문제는 대체 못 함 |
| 실제 CAN adapter(CANable 등) | physical CAN bus와 PC 연결 | 실제 adapter·driver·ACK·bus error 확인 | 차량/운영 bus에 무단 송신 금지, bench·종단·bitrate 필요 |

문제의 참조 도구인 Cangaroo는 CANable/CANable2와 CAN FD 등을 지원하는 open-source CAN analyzer로 공개돼 있다.[^cangaroo] GUI는 DBC decoding·ID filtering·주기 송신·로그 확인에 유용하지만, “시뮬레이션”의 재현성은 실제로 어떤 backend·firmware·bitrate·filter·DBC version을 선택했는지 기록할 때 확보된다.

linux-can의 can-utils는 frame 표시·filter·로그(candump), 단발 송신(cansend), traffic 생성(cangen), 로그 재생(canplayer), bus load 측정(canbusload) 등의 도구를 제공한다.[^can-utils] 각 도구가 실제 CAN interface에서 송신할 수 있음을 이해하고, 처음에는 vcan interface에서 사용한다.

## 3. 시뮬레이션 모델을 설계하는 방법

### 3.1 최소 모델 정의

시뮬레이션 전에 아래 항목을 명시한다. 정의 없이 random frame만 생성하면 결과를 차량 network 분석으로 해석할 수 없다.

| 항목 | 예시 | 설계 이유 |
| --- | --- | --- |
| node | VCU, ESC, BMS, radar, gateway, logger | frame의 송신 주체와 수신 관심사를 정의 |
| CAN ID·형식 | 0x080 standard, 0x18FF50E5 extended | arbitration 우선순위·filter·DBC message를 정의 |
| 주기·timeout | 10 ms 송신, 30 ms timeout | 정상 timing과 fault 판단 기준 |
| payload | counter, signal field, reserved byte, checksum | decoder·counter·checksum·DLC 검사 |
| bitrate | 500 kbit/s Classical CAN | bus load 계산·실제 bench 재현 |
| CAN FD 설정 | nominal/data bitrate, BRS, 최대 payload | FD 지원 matrix와 시간 계산 |
| fault | message drop, delayed frame, counter jump, DLC 변경 | health monitor·degrade 로직 검증 |
| 평가 지표 | 수신 수, inter-arrival, p95/p99 jitter, drop, CPU, bus load | 결과를 정량화하고 regression 비교 |

### 3.2 예제 차량 CAN 메시지 정의

아래 표는 가상 벤치용 synthetic 메시지다. 실제 차량의 DBC, 제어 ID, checksum 규칙과 무관하며 실제 차량 bus에 전송하면 안 된다.

| 송신 node | CAN ID | 주기 | DLC | payload 예 | receiver가 확인할 항목 |
| --- | ---: | ---: | ---: | --- | --- |
| VCU | 0x080 | 10 ms | 8 | byte0 counter, byte1~2 speed raw | 빠른 주기·counter·속도 범위 |
| ESC | 0x120 | 20 ms | 8 | yaw rate raw, status bit | timeout·signed signal·상태 변화 |
| BMS | 0x250 | 100 ms | 8 | voltage/current/SOC raw | 느린 주기·scale/offset |
| Gateway diagnostic | 0x700 | event | 8 | 진단 상태 code | event성 frame과 filter |

CAN arbitration은 CAN ID의 비트 경쟁으로 결정되며 일반적으로 더 낮은 수치의 ID가 높은 우선순위를 갖는다. 하지만 vcan은 physical bus의 bit-level arbitration·전송 지연을 그대로 재현하지 않으므로, ID priority 영향은 generator의 timestamp와 actual hardware bench에서 별도로 검증한다.

## 4. Linux vcan으로 안전한 시뮬레이션 환경 만들기

vcan은 물리 CAN controller 없이 CAN frame을 송수신할 수 있는 virtual local interface다.[^vcan] 두 개 이상의 vcan interface는 서로 다른 virtual bus를 분리하는 데 쓸 수 있다.

~~~bash
# vcan module을 준비하고 virtual CAN bus를 생성한다.
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 생성 결과 확인
ip -details -statistics link show vcan0
~~~

이미 같은 이름의 vcan0가 존재하면 add 명령은 실패한다. 기존 설정을 임의로 삭제하지 말고 ip link show로 확인한 뒤, 과제용으로 다른 명확한 이름을 사용한다.

~~~bash
# 예: 두 번째 독립 virtual bus가 필요한 경우
sudo ip link add dev vcan1 type vcan
sudo ip link set vcan1 up

# 종료 후 사용자가 명시적으로 정리할 때만 제거한다.
# sudo ip link delete vcan0
# sudo ip link delete vcan1
~~~

### 4.1 기본 수신·송신 확인

터미널을 두 개 연다.

~~~bash
# 터미널 A: 수신 log
candump -L vcan0

# 터미널 B: synthetic frame 하나 송신
cansend vcan0 123#11223344
~~~

이 단계에서 확인할 사항은 ID, DLC, data byte 순서, 수신 timestamp, interface 이름이다. 이것은 application·tool·filter의 정상 동작을 확인하는 단계이며, CANH/CANL 배선, 120 Ω 종단, ACK, bus-off, physical noise를 시험한 결과는 아니다.

### 4.2 로그·filter·부하 분석

~~~bash
# 모든 frame을 파일로 기록한다.
candump -L vcan0 > vcan0_traffic.log

# 특정 standard ID만 관찰한다.
candump vcan0,080:7FF

# vcan에서도 receive rate와 tool의 동작을 관찰할 수 있다.
canbusload -r -t -b vcan0@500000
~~~

canbusload에서 bitrate는 load 계산을 위한 입력이다. vcan에서의 load 수치는 실제 cable에서 측정한 bus utilization이 아니라 생성한 frame·bitrate 가정에 따른 추정치로 해석한다. can-utils는 bit stuffing 추정 방식에 따라 계산 결과가 달라질 수 있으며, tool 옵션·bitrate를 결과에 함께 기록해야 한다.[^canbusload]

## 5. python-can으로 주기 메시지와 fault를 모의하기

python-can은 physical 또는 virtual CAN bus를 같은 Bus API로 다루며, Listener·Notifier·Logger를 이용해 수신 처리와 파일 기록을 구성할 수 있다.[^python-can] 다음 generator는 vcan0에서만 사용하는 synthetic vehicle network 예시다.

~~~python
import time
import can

RUN_SECONDS = 5.0
DROP_ESC_AFTER_SECONDS = 3.0

def make_vcu(counter):
    speed_raw = 2500  # 학습용 raw 값; 실제 차량의 signal 정의가 아님
    data = bytearray(8)
    data[0] = counter & 0x0F
    data[1] = speed_raw & 0xFF
    data[2] = (speed_raw >> 8) & 0xFF
    return can.Message(arbitration_id=0x080, data=data,
                       is_extended_id=False)

def make_esc(counter):
    data = bytearray(8)
    data[0] = counter & 0x0F
    data[1] = 0x34
    data[2] = 0x12
    data[7] = 0x01
    return can.Message(arbitration_id=0x120, data=data,
                       is_extended_id=False)

def make_bms(counter):
    data = bytearray(8)
    data[0] = counter & 0x0F
    data[1] = 0xB8
    data[2] = 0x0B
    data[3] = 0x50
    return can.Message(arbitration_id=0x250, data=data,
                       is_extended_id=False)

with can.Bus(interface="socketcan", channel="vcan0") as bus:
    start = time.monotonic()
    next_vcu = start
    next_esc = start
    next_bms = start
    vcu_count = 0
    esc_count = 0
    bms_count = 0

    while time.monotonic() - start < RUN_SECONDS:
        now = time.monotonic()

        if now >= next_vcu:
            bus.send(make_vcu(vcu_count))
            vcu_count += 1
            next_vcu += 0.010

        # 3초 뒤 ESC message를 의도적으로 멈춰 timeout 시험을 만든다.
        if now >= next_esc:
            if now - start < DROP_ESC_AFTER_SECONDS:
                bus.send(make_esc(esc_count))
                esc_count += 1
            next_esc += 0.020

        if now >= next_bms:
            bus.send(make_bms(bms_count))
            bms_count += 1
            next_bms += 0.100

        time.sleep(0.001)
~~~

별도 terminal의 candump -L vcan0에서 다음을 확인한다.

- 0x080, 0x120, 0x250 ID가 각각 계획한 주기로 나타나는가
- VCU·ESC·BMS의 counter가 순차적으로 증가하는가
- 약 3초 이후 0x120이 사라지는가
- receiver가 ESC message timeout을 발견하고 alarm/degraded 상태를 기록하는가
- 다른 메시지의 주기와 counter는 ESC 결측 이후에도 정상인가

이 예시는 scheduling 정확도를 보장하지 않는다. host OS scheduling, Python interpreter, system load 때문에 10 ms·20 ms·100 ms 주기는 jitter를 가진다. 따라서 timestamp를 기록해 평균뿐 아니라 p95/p99 inter-arrival, 최대 gap, queue depth, CPU 사용률을 분석한다.

### 5.1 수신 분석기 의사 코드

~~~text
메시지 수신
  → ID별 마지막 timestamp, 수신 수, counter를 저장
  → 같은 ID의 이전 timestamp와 차이를 계산
  → planned period 대비 jitter·최대 gap 계산
  → counter가 예상값과 다르면 discontinuity 기록
  → 현재 시각 - 마지막 timestamp가 timeout보다 크면 missing으로 표시
  → DLC·standard/extended·DBC version·raw data도 함께 로그
~~~

신호값을 계산하는 별도 decoder와 bus health monitor를 분리하면, DBC decoding 오류와 transport timeout을 구분하기 쉽다. 예를 들어 raw frame은 정상 도착했는데 scale/offset이 잘못됐다면 network fault가 아니라 DBC/decoder fault로 분석해야 한다.

## 6. Cangaroo와 GUI 기반 실습

Cangaroo는 source/release와 선택한 backend에 따라 설치·메뉴가 달라질 수 있으므로, 다음은 일반적인 사용 흐름이다.

1. Cangaroo release와 OS·CANable firmware의 호환 여부를 확인한다.
2. Linux에서는 SocketCAN interface, Windows에서는 감지된 CANable/serial backend 등 실제 연결 방식을 선택한다.
3. bitrate와 CAN/CAN FD mode를 대상 bus와 일치시킨다.
4. 처음에는 수신 view만 열어 ID, DLC, raw data, timestamp, error 상태를 관찰한다.
5. DBC 파일을 불러와 message·signal 이름, byte order, scale·offset, multiplex 결과가 기대와 맞는지 확인한다.
6. synthetic frame을 vcan 또는 isolated bench에서 한 개씩 송신해 GUI 표시와 candump·python logger의 결과를 교차 확인한다.
7. 로그를 저장하고 도구 버전, backend, bitrate, DBC version, filter를 실험 노트에 기록한다.

Cangaroo의 강점은 GUI를 통한 신속한 관찰이며, 정확성은 동일 frame을 CLI log·Python decoder와 비교하는 방식으로 높일 수 있다. GUI가 보여 주는 “송신 성공” 표시만으로 physical bus에서 ACK·상대 ECU의 처리·안전한 기능 동작까지 확인됐다고 판단해서는 안 된다.

## 7. 실제 CAN adapter·QEMU를 포함한 확장 시뮬레이션

### 7.1 physical CAN bench

CANable 같은 adapter와 두 개 이상의 bench node를 사용하면 vcan에서 확인할 수 없는 항목을 시험할 수 있다.

| 시험 대상 | vcan | physical CAN bench |
| --- | --- | --- |
| application send/receive·filter·logger | 가능 | 가능 |
| DBC decoding·counter·timeout | 가능 | 가능 |
| bitrate/bit timing 일치 | 제한적 | 가능 |
| ACK·arbitration·bus-off | 불가 또는 제한적 | 가능 |
| CANH/CANL/GND·120 Ω 종단 | 불가 | 가능 |
| cable·EMI·transceiver 특성 | 불가 | 일부 가능 |
| USB adapter·driver·firmware 지연 | 불가 | 가능 |

physical bench에서는 CANH/CANL/GND, 전원, 종단, bitrate, ECU ID를 사전에 확인하고 수신 전용 모니터링부터 시작한다. cangen·canplayer·cansend 같은 송신 도구는 실제 bus에 사용하지 않고, 승인된 synthetic ID와 별도 receiver가 있는 경우에만 사용한다.

### 7.2 QEMU 기반 guest 통합 시험

QEMU의 CAN device emulation은 guest Linux의 SocketCAN driver와 host CAN interface 또는 vcan을 연결하는 통합 시험에 활용할 수 있다.[^qemu] 다음과 같은 경우에 유용하다.

- 임베디드 Linux image에서 CAN driver·systemd service·application 자동 시작을 검증할 때
- guest와 host의 CAN log·network namespace·gateway 동작을 분리해 확인할 때
- 실제 ECU를 연결하지 않고 여러 software component의 deployment를 시험할 때

QEMU도 물리 CAN cable, termination, transceiver error, 실제 USB-CAN adapter 문제를 대신하지 않는다. 따라서 vcan → QEMU/host 통합 → physical bench → 승인된 실차 시험의 순서로 검증 범위를 넓히는 것이 합리적이다.

## 8. 시뮬레이션 결과 분석

### 8.1 측정 지표

| 지표 | 계산·관찰 방법 | 해석 |
| --- | --- | --- |
| frame count | ID별 수신 수 | 누락·중복·filter 영향 파악 |
| inter-arrival time | 같은 ID의 연속 timestamp 차이 | 주기와 jitter·timeout 분석 |
| p50/p95/p99·최대 gap | timing 분포 | 평균에 숨은 지연 spike 확인 |
| counter discontinuity | modulo counter 예상값과 실제값 비교 | drop·reorder·sender restart 가능성 |
| DLC·ID format 오류 | 예상 DBC/message schema와 비교 | firmware·decoder·generator 오류 탐지 |
| bus load | frame 길이·bitrate·bit stuffing 가정으로 계산 | 대역폭 여유·주기 설계 검토 |
| error state | error frame, restart, bus-off, adapter 통계 | physical/driver 설정 문제 파악 |
| CPU·메모리·queue | generator/receiver/logger process 측정 | host 병목과 logging loss 파악 |

### 8.2 vcan 결과를 해석할 때의 한계

vcan은 real CAN controller hardware 없이 local frame 송수신을 제공한다.[^vcan] 따라서 vcan에서 0 drop·낮은 jitter가 나와도 실제 차량 network의 bus load, cable 반사, 종단, transceiver, USB latency, arbitration 지연, ACK, error frame이 모두 정상이라는 뜻은 아니다.

반대로 vcan에서 Python scheduler jitter가 보인다고 곧 CAN protocol이 불안정하다는 뜻도 아니다. application scheduling 문제와 CAN bus 물리 문제를 구분해야 한다. 이 한계를 결과 보고서에 명시하고, 필요한 항목만 physical bench에서 교차 검증한다.

### 8.3 결과 기록 양식

아래 표는 실제 실행 후 측정값으로 채운다. 실행하지 않은 값이나 vcan에서 관찰할 수 없는 physical 결과를 임의로 작성하지 않는다.

| 항목 | 기록 내용 |
| --- | --- |
| OS·kernel·SocketCAN/can-utils/python-can/Cangaroo 버전 | 실습 후 기입 |
| interface·backend | vcan / SocketCAN hardware / slcan / QEMU 등 |
| simulation model·ID·주기·DLC·DBC version | 실습 후 기입 |
| generator 설정·duration·host 부하 조건 | 실습 후 기입 |
| ID별 frame count·평균/p95/p99/max inter-arrival | 실습 후 기입 |
| counter/DLC/timeout 오류 수 | 실습 후 기입 |
| canbusload 입력 bitrate와 산출값 | 실습 후 기입 |
| bus state·drop·queue·CPU·메모리 | 실습 후 기입 |
| vcan 한계 또는 physical bench 교차 검증 결과 | 실습 후 기입 |
| 발견한 문제·원인 가설·개선 조치 | 실습 후 기입 |

## 9. 신뢰성 있는 시뮬레이션을 위한 원칙

- **버전 고정:** OS/kernel, tool, firmware, DBC, generator source와 parameter를 함께 기록한다.
- **입력 재현:** random traffic은 seed, frame rate, ID set, payload rule을 고정한다. 실제 log 재생은 vcan 또는 격리 bench에서만 수행한다.
- **시간 분리:** capture timestamp, application receive timestamp, logger write time을 구분한다.
- **관측 교차 검증:** Cangaroo GUI, candump log, python-can listener 등 두 경로 이상으로 같은 frame을 비교한다.
- **fault를 명시적으로 주입:** timeout·counter jump·DLC 변경·filter 오류를 의도적으로 만들고 detector가 이를 표시하는지 확인한다.
- **한계를 보고:** vcan·QEMU·physical bench 중 무엇으로 검증했는지 구분해 과도한 결론을 피한다.

## 10. 결론

CAN 네트워크 시뮬레이션은 차량 network의 메시지 구조와 통신 특성을 이해하고, 실제 ECU·차량에 영향을 주지 않으면서 software·DBC·timeout·logging·분석 로직을 반복 검증할 수 있게 한다. Linux에서는 SocketCAN의 vcan을 이용해 sender·receiver·logger·filter를 구성하고, can-utils와 python-can으로 주기·counter·결측을 만들고 분석할 수 있다. Cangaroo는 GUI 기반 DBC decoding과 frame 관찰에 유용하며, QEMU와 physical CAN bench는 더 넓은 통합·물리 검증 단계로 사용한다.

신뢰할 수 있는 결론을 얻으려면 simulation model과 version·bitrate·ID·주기·fault 조건을 명확히 기록하고, vcan이 재현하지 못하는 arbitration·ACK·배선·종단·adapter 문제는 physical bench에서 별도로 확인해야 한다.

## 참고 자료

- [normaldotcom/cangaroo](https://github.com/normaldotcom/cangaroo)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can/can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md)
- [python-can Documentation](https://python-can.readthedocs.io/en/stable/)
- [QEMU Documentation — CAN Bus Emulation](https://www.qemu.org/docs/master/system/devices/can.html)

[^cangaroo]: normaldotcom, [cangaroo](https://github.com/normaldotcom/cangaroo). CANable/CANable2, CAN FD 등의 지원을 내세우는 open-source CAN analyzer repository.
[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). Linux network interface와 PF_CAN API 구조.
[^vcan]: Linux Kernel Documentation, [Virtual CAN Driver](https://docs.kernel.org/networking/can.html#the-virtual-can-driver-vcan). real CAN controller hardware 없이 frame 송수신을 제공하는 vcan interface와 생성 방법.
[^can-utils]: linux-can, [can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md). candump, cansend, cangen, canplayer, canbusload 등 사용자 도구.
[^canbusload]: linux-can, [canbusload source](https://github.com/linux-can/can-utils/blob/master/canbusload.c). bitrate 입력과 bit stuffing 추정에 따른 bus load 계산 관련 설명.
[^python-can]: python-can, [Library API](https://python-can.readthedocs.io/en/stable/api.html). Bus·Message·Listener·Notifier·Logger API와 physical/virtual interface 활용.
[^qemu]: QEMU Documentation, [CAN Bus Emulation](https://www.qemu.org/docs/master/system/devices/can.html). QEMU CAN controller/bus emulation과 host CAN interface 연결.
