# CANable Pro V2.0 활용

> 대상: CANable Pro V2.0을 이용한 차량 CAN 네트워크 연결, 모니터링, 벤치 기반 frame 송신·분석  
> 범위: PC/노트북 및 임베디드 Linux에서의 slcan·candleLight/SocketCAN 설정, Cangaroo·can-utils·python-can 활용  
> 주의: 이 문서는 학습·벤치 시험용이다. 실제 운행 차량, 구동·조향·제동·안전 CAN, 공공 도로에서 승인 없이 CAN frame을 송신하지 않는다.

## 1. 제품 식별과 사양 확인

문제의 “CANable pro V2.0”은 일반 CANable, 구형 CANable Pro, MKS CANable V2.0, MKS CANable 2.0 PRO처럼 비슷한 이름의 장비와 혼동되기 쉽다. 먼저 PCB 실크 인쇄, 판매처의 정확한 모델명, USB VID/PID, firmware 이름, CAN connector·pinout, 절연 여부를 확인한다. 아래 내용은 MKS CANable V2.0/Pro 계열과 CANable 호환 firmware를 중심으로 정리했으며, 실제 보드의 회로도·제조사 매뉴얼이 최우선이다.

MKS 공개 자료의 V2.0 항목은 CAN 2.0A/2.0B, 최대 1 Mbit/s, candleLight·slcan firmware, termination jumper, USB Type-C, DFU firmware update, STM32G431C8T6 기반을 제시한다.[^mks] 별도 커뮤니티 자료는 “2.0 PRO”를 USB와 CAN 사이가 절연된 모델로 설명하지만, 구매한 제품의 revision과 절연 사양은 실제 회로도·판매 사양으로 재확인해야 한다.[^mks-pro]

### 1.1 주요 기능과 특성

| 항목 | 활용 의미 | 확인 사항 |
| --- | --- | --- |
| USB-to-CAN adapter | PC/임베디드 보드와 CAN bus 사이의 frame 송수신 | USB data cable, host OS 인식, firmware mode |
| CAN 2.0A/2.0B | 11-bit standard ID와 29-bit extended ID 처리 | 대상 network의 ID format과 bitrate |
| CAN FD 가능 하드웨어/firmware 조합 | data phase가 있는 FD frame 분석·송신 가능성 | controller, transceiver, firmware, gs_usb/slcan, host tool 모두 지원해야 함 |
| slcan firmware | USB serial device를 ASCII SLCAN 프로토콜로 제공 | Linux에서는 slcand로 SocketCAN interface 생성 |
| candleLight/gs_usb firmware | Linux에서 native SocketCAN interface로 enumerate | gs_usb driver 인식, firmware-보드 호환성 |
| termination jumper/cap | 장비가 물리 버스 종단점일 때 120 Ω 종단 선택 | bus 양 끝만 종단; 기존 bus에 중복 종단하지 않음 |
| BOOT/DFU | firmware 복구·교체 | firmware image와 보드 target을 정확히 일치시킴 |
| 절연 Pro 모델 | USB host와 CAN 측 ground loop·노이즈 위험 완화 | 절연은 안전 절차·올바른 배선을 대체하지 않음 |

CANable 공식 안내는 CANable 2.0의 standard CAN, CAN FD 지원과 slcan/candleLight firmware 선택을 설명한다.[^canable] 다만 같은 안내는 CANable 2.0용 candleLight firmware에서 CAN FD를 지원하지 않는다고도 명시한다. 그러므로 “V2.0 hardware가 CAN FD를 지원한다”와 “현재 설치된 candleLight firmware에서 CAN FD를 쓸 수 있다”는 서로 다른 주장이다.

## 2. 연결 전 안전과 물리 계층

### 2.1 안전 원칙

1. **대상 network를 식별한다.** 차량/벤치 장비, 채널, nominal bitrate, CAN 또는 CAN FD, 예상 ID, DBC version, 전원 상태를 기록한다.
2. **수신 전용부터 시작한다.** 최초에는 frame 송신 기능을 호출하지 않고, 안전하게 격리된 CAN bench 또는 승인된 read-only 절차로 traffic만 관찰한다.
3. **실차 위험 network를 피한다.** 운행 중 차량과 구동·제동·조향·에어백·보안 gateway 관련 bus에는 무단 접속·송신하지 않는다.
4. **실제 보드 pinout을 따른다.** CANH, CANL, CAN GND의 위치는 제품 회로도·connector 표기로 확인한다. 커넥터 모양이 같다고 다른 제품의 pinout을 적용하지 않는다.
5. **5 V를 임의로 연결하지 않는다.** 제품에 존재하는 5 V pin이 output인지 input인지, 혹은 연결하면 안 되는지 매뉴얼로 확인한다.
6. **종단을 중복하지 않는다.** CAN bus의 양 끝에만 120 Ω 종단을 둔다. 기존 bus가 이미 양 끝에서 종단됐다면 CANable의 termination jumper/cap을 끈다.
7. **송신은 벤치에서만 한다.** 같은 bitrate의 두 번째 active CAN node 또는 검증된 loopback 환경을 준비하고, 승인된 test ID를 단발로 보낸 뒤 별도 수신기에서 확인한다.

### 2.2 물리 연결 구조

~~~text
PC 또는 Raspberry Pi ── USB-C ── CANable Pro V2.0 ── CANH/CANL/GND ── CAN bus
                                                        │                 │
                                                 종단은 bus의 양 끝에만 120 Ω
~~~

CANH·CANL만 연결하고 기준 GND를 빼면 common-mode 조건 때문에 통신이 불안정해질 수 있다. 반대로 CANable을 bus 중간에 꽂으면서 onboard 120 Ω termination을 켜면 전체 종단 저항이 달라져 오류가 생길 수 있다. 전원 인가 전 multimeter로 배선과 종단 위치를 검토하고, CAN connector 핀을 추정으로 연결하지 않는다.

### 2.3 bitrate·ACK·CAN FD 점검

- 모든 active node는 동일한 CAN nominal bitrate와 bit timing을 사용해야 한다.
- CAN FD에서는 nominal bitrate 외에 data bitrate와 BRS 사용 여부가 추가로 일치해야 한다.
- 정상 CAN 송신에는 다른 active node의 ACK가 필요하다. CANable 하나만 물리 버스에 연결하면 ACK 부재로 error counter가 증가하거나 bus-off가 날 수 있다.
- bitrate·종단·CANH/CANL polarity가 불확실하면 frame 송신을 중지하고 오류 상태부터 진단한다.

## 3. firmware 모드 선택

CANable 계열은 같은 하드웨어라도 firmware에 따라 host에서 보이는 방식이 달라진다. firmware 변경은 장치를 일시적으로 사용할 수 없게 하거나 잘못된 target image로 부팅 불가 상태를 만들 수 있으므로, 현재 firmware·serial·복구 절차를 기록한 뒤 수행한다.

| firmware/접속 모드 | host에서 보이는 형태 | 장점 | 제약·확인 사항 |
| --- | --- | --- | --- |
| 출고 slcan | USB CDC/virtual serial port, 예: /dev/ttyACM0 또는 COM port | Windows·Linux에서 serial 기반 도구와 호환성이 좋음 | Linux에서는 slcand가 필요; CAN FD 지원은 firmware·tool 조합 확인 |
| candleLight/gs_usb | Linux native CAN network interface, 예: can0 | slcand 없이 SocketCAN·can-utils·PF_CAN 사용, 높은 bus load에서 유리 | 보드 target·firmware 지원 범위 확인; CANable 2.0 공식 candleLight 안내는 FD 미지원 |
| 제조사 전용/대체 firmware | firmware별 custom interface | 특정 CAN FD·CRC·기능 지원 가능 | 소스·binary 출처, 보드 호환, host application 지원을 별도로 검증 |

CANable 공식 안내는 candleLight firmware가 Linux에서 gs_usb driver를 통해 native CAN interface로 동작하며, stock slcan firmware와 서로 호환되지 않는다고 설명한다.[^canable-start] 즉, slcan용 명령과 gs_usb용 명령을 같은 firmware에 섞어 쓰지 않는다.

### 3.1 firmware를 바꾸기 전 확인할 항목

- 현재 firmware와 동작 상태, USB VID/PID, serial number
- 정확한 보드 target: 일반 CANable 2.0, MKS CANable V2.0, Pro 등
- 필요한 기능: Classical CAN만 필요한지, CAN FD가 필요한지
- 사용할 OS·tool: slcand, SocketCAN, Cangaroo, python-can, 제조사 도구
- BOOT/DFU 진입 방식과 정상 firmware 복구 방법
- firmware image의 출처·checksum·release note

MKS V2.0 공개 자료에는 online firmware update와 DFU update가 언급돼 있다.[^mks] 보드·firmware 조합이 확인되지 않았거나 현재 통신이 정상이라면, 과제 수행만을 위해 불필요하게 firmware를 교체하지 않는 것이 안전하다.

## 4. PC·노트북 연결과 driver 확인

### 4.1 공통 절차

1. CAN bus termination jumper/cap을 현재 장비가 bus 끝단인지에 따라 설정한다.
2. BOOT 상태가 아닌지 확인하고 USB-C data cable로 PC에 연결한다. 충전 전용 cable은 사용하지 않는다.
3. Linux에서는 dmesg, lsusb, /dev/ttyACM* 또는 ip link를 확인한다. Windows에서는 장치 관리자와 COM port/USB device를 확인한다.
4. 현재 firmware가 slcan인지 candleLight인지에 맞는 software path를 선택한다.
5. 실제 CAN bus와 동일한 bitrate를 지정한 후 수신만으로 정상 traffic·error 상태를 확인한다.
6. 필요할 때만 격리 벤치에서 단발 test frame을 송신하고, 다른 node에서 수신을 확인한다.

### 4.2 Linux 장치 확인

~~~bash
# USB 연결 직후 kernel log 확인
dmesg --follow

# USB device와 serial port 확인: slcan firmware에서 주로 사용
lsusb
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null

# native SocketCAN interface 확인: candleLight/gs_usb에서 주로 사용
ip -details link show
ip -details link show can0
~~~

같은 PC에 여러 CANable을 연결하면 can0, can1 같은 이름이 연결 순서에 따라 바뀔 수 있다. candleLight firmware를 사용할 때는 serial number에 기반한 udev/systemd link 규칙으로 고정 이름을 부여하는 방식을 검토한다.[^canable-start]

### 4.3 Windows 사용

CANable 공식 안내에 따르면 최신 Windows는 USB CDC 장치를 보통 별도 driver 없이 열거하며, 구형 환경에서는 제공된 INF 설치가 필요할 수 있다.[^canable-start] 실제로는 device manager에서 장치가 정상 열거됐는지 확인하고, slcan firmware라면 COM port를, candleLight firmware라면 지원되는 host software를 확인한다.

Cangaroo는 CANable의 slcan·candleLight firmware를 지원하고, standard/FD frame 송수신과 DBC decoding 기능을 제공하는 도구로 안내된다.[^canable-start] 그러나 tool 화면에서 “Send”를 누르는 행위는 실제 버스 송신이므로, 정상 vehicle network가 아니라 승인된 bench에서만 사용한다.

## 5. Linux에서 CAN network 연결

### 5.1 slcan firmware 경로

slcan은 serial-line CAN protocol을 Linux SocketCAN interface로 연결하는 방식이다. CANable 공식 예시는 slcand의 speed index와 serial port를 지정해 can0 interface를 만들고, 이후 interface를 올려 can-utils를 사용하는 흐름을 제시한다.[^canable-start]

~~~bash
# 배포판에 따라 slcan 도구와 can-utils 패키지를 설치한다.
# 예: Debian/Ubuntu 계열
sudo apt install can-utils

# 예: -s6은 500 kbit/s이다. 실제 bus bitrate에 맞게 index를 선택한다.
sudo slcand -o -c -s6 /dev/ttyACM0 can0
sudo ip link set can0 up
sudo ip link set can0 txqueuelen 1000

# 수신·상태 확인
ip -details -statistics link show can0
candump -L can0
~~~

공식 안내의 slcand speed index는 -s0=10 k, -s1=20 k, -s2=50 k, -s3=100 k, -s4=125 k, -s5=250 k, -s6=500 k, -s7=750 k, -s8=1 M이다.[^canable-start] 이 index는 interface의 실제 bitrate를 맞추기 위한 것이며, 알 수 없는 차량 bus에서 속도를 추측해 반복 송신하는 용도가 아니다.

### 5.2 candleLight/gs_usb 경로

candleLight firmware가 gs_usb로 정상 인식되면 CANable은 can0 같은 native SocketCAN device로 나타날 수 있다. 이 경우 slcand는 사용하지 않는다.

~~~bash
# interface를 내린 뒤 실제 bus bitrate로 설정하고 활성화
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 restart-ms 100
sudo ip link set can0 up

# 상태·수신 traffic 확인
ip -details -statistics link show can0
candump -L can0
~~~

SocketCAN은 CAN driver를 Linux network interface로 노출하고 PF_CAN socket API와 kernel filter를 제공한다.[^socketcan] interface가 생기지 않으면 dmesg에서 gs_usb binding, 실제 firmware, kernel 지원, USB cable·hub, device permissions을 차례대로 확인한다.

### 5.3 CAN FD 설정 시 주의

CAN FD를 시험하려면 장비와 firmware가 실제로 지원하는지 먼저 확인한 뒤, nominal bitrate와 data bitrate를 모두 프로젝트 요구사항으로 설정한다. 다음은 지원되는 SocketCAN 장비에서만 사용할 수 있는 형식 예시다.

~~~bash
# 예시일 뿐이며, bit timing은 실제 network와 device capability에 맞춰야 한다.
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on
sudo ip link set can0 up
ip -details link show can0
~~~

명령이 실패하거나 FD frame이 보이지 않으면 firmware·host driver의 FD 미지원 가능성이 있다. 특히 CANable 공식 페이지는 CANable 2.0 candleLight firmware의 FD 미지원을 적고 있으므로, 하드웨어 사양만 보고 FD 명령을 강행하지 않는다.[^canable]

## 6. 모니터링·데이터 처리·벤치 송신

### 6.1 can-utils로 수신과 분석

linux-can의 can-utils는 candump(표시·filter·logging), cansend(단일 frame 송신), canplayer(로그 재생), canbusload(부하 측정), cansniffer(내용 변화 표시)를 제공한다.[^can-utils]

~~~bash
# 모든 수신 frame을 timestamp와 함께 표시
candump -L can0

# 예: 표준 ID 0x123만 관찰
candump can0,123:7FF

# bus 상태·부하 확인
ip -details -statistics link show can0
canbusload can0
~~~

수신 log에는 timestamp, interface, CAN ID, standard/extended, DLC, raw data, error/RTR flag, bus state, bitrate, firmware, DBC version을 함께 보관한다. DBC가 있다면 raw payload에 endian, signedness, scale, offset, multiplex 정의를 적용해 signal로 해석한다.

### 6.2 승인된 벤치에서의 단발 송신

~~~bash
# 실제 차량이 아닌 격리된 CAN bench에서만 실행
# 표준 ID 0x123, payload 11 22 33 44의 Classical CAN data frame 한 개
cansend can0 123#11223344
~~~

송신 전에는 다음을 확인한다.

- test ID가 기존 ECU·sensor의 제어 ID와 충돌하지 않는가
- receiver가 존재해 ACK를 제공하는가
- CAN ID 형식과 DLC·payload가 시험 계획과 일치하는가
- 송신 frame을 다른 logger/node에서 실제로 수신했는가
- error counter, bus-off, 예상치 못한 traffic 변화가 없는가

하드웨어 없이 command 형식·로그·filter를 연습하려면 vcan interface를 사용한다. vcan은 실제 transceiver와 배선·ACK·종단을 검증하지는 못하지만, 응용 소프트웨어의 수신·송신 흐름을 안전하게 확인하는 데 유용하다.

~~~bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 터미널 A
candump -L vcan0

# 터미널 B
cansend vcan0 321#A1B2C3D4
~~~

### 6.3 Python 수신 예시

python-can은 slcan serial port 또는 Linux SocketCAN interface로 CANable에 연결할 수 있다.[^canable-start] 아래는 candleLight/SocketCAN 환경에서 frame을 수신·기록하는 예시다.

~~~python
import can
from datetime import datetime, timezone

bus = can.Bus(interface="socketcan", channel="can0")

try:
    while True:
        msg = bus.recv(timeout=1.0)
        if msg is None:
            print("timeout: 새 CAN frame 없음")
            continue

        record = {
            "timestamp_utc": datetime.now(timezone.utc).isoformat(),
            "arbitration_id": "0x{:X}".format(msg.arbitration_id),
            "is_extended_id": msg.is_extended_id,
            "dlc": msg.dlc,
            "data_hex": msg.data.hex(" "),
            "is_fd": msg.is_fd,
            "is_error_frame": msg.is_error_frame,
        }
        print(record)
finally:
    bus.shutdown()
~~~

출고 slcan firmware를 사용할 때는 interface를 slcan으로 바꾸고 channel에는 실제 serial device path 또는 COM port를 사용한다. Python code에서 send method를 추가하기 전에, 동일한 frame을 can-utils와 별도 수신 node에서 검증하고, 대상이 격리된 bench인지 다시 확인한다.

## 7. driver·software 선택표

| 환경/목적 | 권장 경로 | 장점 | 주의점 |
| --- | --- | --- | --- |
| Linux, 출고 slcan | serial port + slcand + SocketCAN + can-utils | 널리 쓰이는 Linux CAN 도구 활용 | slcand를 실행해야 함; FD 지원은 별도 확인 |
| Linux, candleLight | gs_usb + native SocketCAN + can-utils/python-can | slcand 없이 native can interface, filter·logging 활용 | firmware가 보드·FD 요구와 맞는지 확인 |
| Windows, visual monitoring | Cangaroo 또는 제조사 호환 도구 | frame 표시·DBC decode·periodic send | 실제 송신 버튼의 영향을 이해하고 bench에서만 사용 |
| Windows/Linux, Python | python-can의 slcan 또는 socketcan backend | 수집·분석·로그 자동화 | interface 이름·serial channel·firmware mode 일치 필요 |
| firmware update | 공식 updater/DFU 또는 검증된 source build | 기능·호환성 변경 가능 | 잘못된 image·중단·boot mode 복구 위험 |

CANable 공식 안내는 Windows·Mac용 cantact-app, Windows·Linux용 Cangaroo, Linux SocketCAN, python-can의 여러 사용 경로를 제시한다.[^canable-start] 도구가 여러 개여도 동시에 같은 bus에 test sender를 여러 개 띄우지 말고, 수신자·송신자·logger의 역할을 분리한다.

## 8. 문제 해결

| 증상 | 가능한 원인 | 점검·대응 |
| --- | --- | --- |
| USB device/COM port가 보이지 않음 | charge-only cable, hub·port 문제, BOOT mode, driver/permission | data cable·직결 USB port·장치 관리자·dmesg·lsusb 확인 |
| /dev/ttyACM0는 보이나 can0가 없음 | slcan firmware에서 slcand 미실행 | 실제 TTY 확인 후 slcand 실행, bitrate index 확인 |
| candleLight인데 can0가 없음 | gs_usb 미binding, firmware/보드 불일치, kernel 문제 | dmesg, lsmod, VID/PID, firmware target·kernel 지원 확인 |
| candump에 traffic이 없음 | bitrate 불일치, CANH/CANL/GND 배선 오류, sender 부재, filter 과도 | filter 제거 후 bench에서 배선·종단·bitrate·전원 순서로 점검 |
| error frame·bus-off | bitrate/bit timing 불일치, 종단 중복·누락, cable·ground 문제 | 송신 중지, interface down, 물리 bus 상태를 측정·수정 |
| 송신이 실패함 | ACK node 부재, bus-off, test ID 충돌, 송신 금지 환경 | 두 node bench·loopback·bus state·test plan 확인 |
| CAN FD가 동작하지 않음 | firmware·driver·tool·transceiver 중 하나가 FD 미지원 | hardware와 firmware matrix 재확인; Classical CAN 설정으로 되돌려 분리 진단 |
| frame 내용이 이상함 | DBC mismatch, endian·scale·multiplex 오류 | raw log와 DBC version·message definition·test condition 재검토 |
| 재연결 직후 부팅이 불안정함 | 특정 board revision의 reset/boot 이슈 가능성 | model/revision issue 확인, 충분한 power-off interval을 두고 임의 hardware modification은 피함 |

MKS CANable 2.0 PRO에 관한 공개 자료는 빠른 reset·reboot 시 firmware boot 문제가 생길 수 있는 특정 hardware issue를 언급한다.[^mks-pro] 이는 모든 CANable에 일반화할 사항은 아니며, 자신의 board revision과 제조사 issue를 확인한 뒤 대응한다.

## 9. 실습과 성능·안정성 평가

### 9.1 단계별 실습

1. **식별·연결:** 모델, firmware, USB enumeration, CAN pinout, termination setting을 기록한다.
2. **수신 시험:** 동일 bitrate의 two-node bench에서 candump/Cangaroo/Python으로 traffic을 수신한다.
3. **분석 시험:** ID별 주기, DLC, payload 변화, error state, bus load를 기록하고 DBC가 있으면 signal로 decode한다.
4. **송신 시험:** 격리된 bench에서 승인된 단발 test frame을 송신하고 독립 receiver에서 ACK·수신 결과를 확인한다.
5. **오류 주입:** 안전한 bench에서 sender 중지, filter 변경, logging 부하, cable 분리 등 하나의 조건만 변경해 fault detection을 확인한다.
6. **firmware 시험:** 필요할 때만 별도 장비에서 firmware mode 변경 전후의 enumeration·can-utils·FD capability를 비교한다.

### 9.2 결과 기록 양식

실습을 수행한 뒤 실제 측정값을 아래에 기록한다. 수행하지 않은 결과나 CAN FD 동작 여부를 추정으로 채우지 않는다.

| 항목 | 기록값 |
| --- | --- |
| 보드 모델·PCB revision·serial | 실습 후 기입 |
| Pro 절연 여부·termination setting | 실습 후 기입 |
| firmware 이름·version·접속 모드 | slcan / candleLight / 기타 |
| OS·kernel/Windows version·driver | 실습 후 기입 |
| USB device·TTY 또는 can interface | 실습 후 기입 |
| CAN/CAN FD, nominal/data bitrate | 실습 후 기입 |
| bench 물리 구성·종단·receiver 수 | 실습 후 기입 |
| monitoring tool·filter·DBC version | 실습 후 기입 |
| 수신 ID·주기·drop/error/bus load | 실습 후 기입 |
| 단발 송신 조건·상대 수신 확인 | 실습 후 기입 |
| 발견한 문제·원인·조치 | 실습 후 기입 |

## 10. 결론

CANable Pro V2.0은 PC 또는 임베디드 Linux를 CAN network에 연결해 traffic을 모니터링하고, 격리된 bench에서 통신 시험을 수행할 수 있게 하는 USB-to-CAN adapter다. 실무적으로 중요한 것은 장비 이름보다 현재 firmware mode와 실제 board revision을 정확히 식별하는 일이다. slcan firmware에서는 serial port와 slcand를 사용하고, candleLight/gs_usb firmware에서는 native SocketCAN interface를 사용한다.

CAN FD 지원 여부는 보드만으로 결정되지 않는다. transceiver·firmware·Linux driver·host application·bus 전체 bit timing이 함께 맞아야 한다. 따라서 수신 전용 관찰, 올바른 CANH/CANL/GND·종단·bitrate 확인, 승인된 bench에서의 단발 송신, error·bus state·raw log 기록 순서로 접근해야 안전하고 재현 가능한 차량 네트워크 실습이 된다.

## 참고 자료

- [MKS CANable-MKS — 공식 공개 firmware·hardware 저장소](https://github.com/makerbase-mks/CANable-MKS)
- [CANable — Getting Started](https://www.canable.io/getting-started.html)
- [CANable — 제품 개요](https://www.canable.io/)
- [candle-usb/candleLight_fw](https://github.com/candle-usb/candleLight_fw)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can/can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md)

[^mks]: Makerbase, [CANable-MKS README](https://github.com/makerbase-mks/CANable-MKS). V2.0의 CAN 2.0, slcan/candleLight, termination, Type-C, DFU 및 MCU 정보를 제시.
[^mks-pro]: SebKuzminsky, [Information about the MKS CANable 2.0 PRO](https://github.com/SebKuzminsky/mks-canable-2.0-pro). 2.0 PRO의 USB-CAN 절연·CAN FD·candleLight/SocketCAN 활용과 특정 reset 관련 issue를 설명하는 community 자료. 실제 제품 사양은 제조사 자료로 재확인해야 한다.
[^canable]: CANable, [An Open-Source USB to CAN Adapter](https://www.canable.io/). CANable 2.0의 standard CAN·CAN FD·firmware·SocketCAN 개요와 candleLight FD 제한을 설명.
[^canable-start]: CANable, [Getting Started](https://www.canable.io/getting-started.html). termination, CANH/CANL/GND 연결, slcand speed index, can-utils, Cangaroo, python-can, candleLight/gs_usb 사용 방법.
[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). CAN interface와 PF_CAN socket API 구조.
[^can-utils]: linux-can, [can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md). candump, cansend, canplayer, canbusload 등의 용도.
