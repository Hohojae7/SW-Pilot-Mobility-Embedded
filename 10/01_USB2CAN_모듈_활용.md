# USB2CAN 모듈 활용

> 대상: USB2CAN을 이용한 CAN 네트워크 모니터링, 시험용 프레임 송신, 드라이버·소프트웨어 설정  
> 기준 자료: 제공된 LinKerS USB2CAN 사용자 자료와 CAN_Access API 문서  
> 주의: “USB2CAN”이라는 이름은 제조사·펌웨어가 다른 여러 장비에 쓰인다. 아래의 LinKerS API 절차와 SocketCAN 절차를 혼용하지 말고, 실제 장비의 모델명·VID/PID·펌웨어·공식 드라이버 문서를 먼저 확인한다.

## 1. USB2CAN 모듈의 역할과 주요 기능

USB2CAN은 PC 또는 노트북의 USB 포트와 CAN 버스 사이를 연결하는 어댑터다. PC에서 받은 CAN frame을 버스로 송신하고, 버스의 frame을 PC 프로그램으로 전달하므로 다음과 같은 업무에 사용할 수 있다.

- CAN traffic의 실시간 모니터링·기록·재생
- ECU, 센서, 게이트웨이의 ID·주기·payload 변화 분석
- DBC가 있는 경우 신호값 decoding 및 로그 저장
- 시험용 벤치에서 frame 송신, loopback, 통신 지연·오류 진단
- SocketCAN 또는 제조사 API를 이용한 자체 응용 프로그램 개발

제공된 LinKerS API 문서는 USB2CAN을 USB로 Host PC가 CAN bus에 접근하도록 하는 USB-to-CAN adapter로 설명한다.[^linkers-api] 이 문서에서 Classical CAN frame은 표준 ID와 확장 ID를 구분하며 payload 길이는 0~8 byte로 정의된다. 따라서 이 자료만으로 CAN FD 지원, 64 byte payload, BRS 지원을 가정하면 안 된다.

### 1.1 CAN bus에서의 위치

~~~text
PC / 노트북 ── USB ── USB2CAN ── CANH·CANL ── CAN 버스 ── ECU/센서/다른 CAN node
                                      │
                                    기준 GND
~~~

CAN은 모든 node가 같은 버스를 공유하는 broadcast 방식이다. CAN ID는 버스의 arbitration과 메시지 의미를 나타내며, IP 주소처럼 장치 하나에 고정된 수신 주소가 아니다. 모니터링 PC도 버스에 연결된 하나의 node이므로, 송신 기능을 쓰면 실제 시스템의 통신·동작에 영향을 줄 수 있다.

### 1.2 제공 API 기준의 USB2CAN 계열 구분

| 구분 | 접속 방식 | 문서상 식별 방법 | PC 측 준비 |
| --- | --- | --- | --- |
| USB2CAN-UART | FTDI FT232 기반 VCP | Windows COM port | VCP driver, COM 이름, 921600 bps로 open |
| USB2CAN-FIFO | FTDI FT245 기반 FIFO | 장치 serial number | USB driver와 해당 serial number로 open |
| 일반적인 USB2CAN 표기 장치 | 제조사마다 다름 | 모델·VID/PID·펌웨어·driver 확인 | 제조사 SDK, SocketCAN, SLCAN 등 실제 지원 방식 사용 |

LinKerS API는 UART형에 CAN_OpenVcp, FIFO형에 CAN_OpenUsb를 제시하며, 각각 COM port와 장치 serial number를 사용한다.[^linkers-open] 장치가 여러 개인 PC에서는 채널·serial number가 뒤바뀌지 않도록 장비 라벨과 시험 기록을 함께 관리한다.

## 2. 연결 전 안전·물리 계층 점검

CAN 분석 장비는 단순 USB 주변기기가 아니라 차량 또는 산업 제어망에 직접 연결된다. 가장 먼저 송신 없는 관찰 환경부터 만들고, 실제 차량의 구동·조향·제동·에어백·진단망에는 승인된 절차 없이 frame을 보내지 않는다.

### 2.1 안전 점검표

1. **대상 식별:** 차종/ECU 또는 벤치 장비, CAN 채널, 예상 bitrate, 표준/확장 ID, CAN FD 여부, DBC 버전을 기록한다.
2. **격리된 벤치 우선:** 첫 시험은 전원 공급된 시험용 CAN node 두 개 또는 loopback 환경에서 수행한다. 운행 중인 차량·안전 관련 CAN에는 무단 송신하지 않는다.
3. **배선 확인:** 실제 제품의 핀맵과 cable 문서를 따라 CANH, CANL, CAN GND를 연결한다. DB-9 모양이 같아도 제조사마다 pinout이 같다고 가정하지 않는다.
4. **종단 확인:** 고속 CAN twisted pair는 물리 버스의 양 끝에만 보통 120 Ω 종단을 둔다. 중간 node에 종단을 중복으로 넣거나, 끝단 종단을 빠뜨리면 반사·오류 frame·bus-off가 발생할 수 있다.
5. **전원·접지 확인:** USB2CAN이 CAN bus 전원을 공급한다고 가정하지 않는다. 장비의 절연 여부와 허용 common-mode·접지 조건을 제품 사양으로 확인한다.
6. **수신 전용으로 시작:** 제품이 별도의 listen-only/silent mode를 지원하는지 매뉴얼에서 확인하고, 지원하지 않으면 응용 프로그램에서 송신 기능을 호출하지 않는 방식으로 먼저 관찰한다.
7. **송신 전 승인:** 송신 ID, 데이터, 주기, 영향, 중단 방법을 시험 계획에 명시하고, 허가된 벤치에서만 single frame부터 확인한다.

USB2CAN 관련 사용자 안내도 CAN 기반 분산 시스템에 부적절하게 동작하면 장비 손상·정보 손실·신체 위험으로 이어질 수 있다고 경고한다.[^safety-warning] 이 경고는 모니터링 단계와 송신 시험 단계를 분리해야 하는 이유다.

### 2.2 bitrate와 ACK의 의미

모든 active CAN node는 같은 nominal bitrate와 bit timing을 사용해야 정상 통신한다. 예를 들어 버스가 500 kbit/s인데 USB2CAN을 250 kbit/s로 설정하면 frame을 올바르게 해석하지 못하고 오류가 발생한다. 제공 API는 10, 25, 50, 125, 250, 500, 800, 1000 kbit/s 설정을 제시한다.[^linkers-config]

또한 CAN 송신은 정상 수신 node의 ACK가 필요한 구조다. 단독 장비 하나만 연결된 bus에서 송신 시험을 하면 ACK 부재로 전송 오류·error counter 증가가 발생할 수 있다. 따라서 송신 검증에는 bitrate가 같은 두 번째 CAN node 또는 장비가 명시적으로 제공하는 loopback 기능을 사용한다.

## 3. Windows에서의 설치와 초기 설정

### 3.1 제공 LinKerS 자료 기준 절차

제공 API 문서는 Windows용 LinKerS USB2CAN Library 압축 파일에 CAN_Access.dll, CAN_Access.lib, CAN_Access.h, CAN_Test.exe가 포함된다고 설명한다.[^linkers-api] 다음 순서로 진행한다.

1. 장치 모델과 운영체제 architecture에 맞는 공식 driver·library를 제조사 배포처에서 받는다. 출처가 불명확한 DLL은 설치하지 않는다.
2. USB2CAN을 PC에 연결하고 Windows 장치 관리자에서 정상 열거 여부, 장치 이름, COM port 또는 USB serial number를 확인한다.
3. UART형은 VCP driver가 만든 COM port를 확인한다. FIFO형은 제조사 UI 또는 도구로 serial number를 확인한다.
4. CAN_Test.exe 또는 제조사 UI에서 올바른 장치를 선택하고, 실제 bus와 같은 bitrate·ID filter를 설정한다.
5. 처음에는 송신하지 말고 수신 frame, error 상태, timestamp, frame rate가 정상인지 확인한다.
6. 벤치 환경에서만 승인된 단일 test frame을 송신하고, 다른 node 또는 로거에서 수신을 교차 확인한다.
7. 종료 시 monitor/logging을 중지하고 handle을 닫은 뒤 USB cable을 분리한다.

### 3.2 제품별 지원 차이

LinKerS API 문서의 특정 버전은 Windows library를 안내하면서 Mac OS X·Linux·Windows CE에서는 사용할 수 없다고 적고 있다.[^linkers-api]. 반면 일부 다른 USB2CAN 제품·펌웨어는 Linux SocketCAN driver를 제공한다. 따라서 “USB2CAN이므로 Linux에서 자동 인식된다” 또는 “반드시 Windows만 된다”처럼 일반화하지 않는다.

다음 항목을 실제 장비의 최신 매뉴얼에서 대조한다.

| 확인 항목 | 확인 이유 |
| --- | --- |
| 정확한 제조사·제품명·revision·펌웨어 | USB2CAN이라는 명칭만으로 API·driver를 확정할 수 없음 |
| USB VID/PID와 장치 관리자 이름 | 적절한 driver와 device node 식별 |
| Classical CAN / CAN FD 지원 | frame 길이·bitrate·tool 옵션이 달라짐 |
| VCP, FIFO, native SocketCAN, SLCAN, 전용 DLL 여부 | OS와 응용 API가 달라짐 |
| 절연·핀맵·내장 종단 유무 | 안전한 물리 연결과 종단 설계 |
| filter·silent·loopback·error reporting 지원 | 비침습 모니터링과 시험 범위 결정 |

### 3.3 제조사 DLL을 사용하는 C API 흐름

아래는 제공 API의 open → configure → receive → close 흐름을 요약한 교육용 예시다. COM port, serial number, filter mask의 의미와 실제 bitrate는 현장 구성에 맞게 확인해야 한다. 활성 차량망에서 frame 송신을 수행하는 코드가 아니다.

~~~c
#include "CAN_Access.h"

int monitor_uart_usb2can(void)
{
    CAN_HANDLE bus;
    long id;
    int length, ext, rtr;
    char data[8];

    /* 예: 장치 관리자에서 확인한 COM port를 사용한다. */
    bus = CAN_OpenVcp("<확인한 COM port>", 921600);
    if (bus < 0) {
        return -1;
    }

    /* 실제 CAN bus의 bitrate와 filter 정책을 확인한 뒤 설정한다.
       이 API의 SetConfig는 설정을 장치 flash에 유지시킬 수 있다. */
    if (!CAN_SetConfig(bus, 500, 0x00000000, 0x00000000)) {
        CAN_Close(bus);
        return -2;
    }

    if (!CAN_SetTransferMode(bus, 1)) {
        CAN_Close(bus);
        return -3;
    }

    /* 수신만 수행한다. timeout과 종료 조건은 실제 프로그램에 추가한다. */
    if (CAN_Recv(bus, &id, &length, data, &ext, &rtr)) {
        /* id, length, data[0..length-1], ext, rtr를 로그에 기록 */
    }

    CAN_Close(bus);
    return 0;
}
~~~

문서의 CAN_SetConfig는 bitrate와 filter 값을 장치 flash에 저장해 재시작 후에도 유지할 수 있다고 설명한다.[^linkers-config] 따라서 기존 네트워크에 연결된 장비에서는 현재 설정을 CAN_GetConfig로 확인·기록하고, 무심코 bitrate·filter를 덮어쓰지 않는다. CAN_SetTransferMode의 0은 PC와 CAN port 간 CAN message 패킷 송수신을 비활성화하는 설정이며, 이를 일반적인 CAN controller의 silent/listen-only mode와 동일시하지 않는다.[^linkers-transfer]

## 4. Linux에서의 설정과 SocketCAN 활용

실제 장비가 native SocketCAN driver로 인식되는 제품·펌웨어라면 Linux에서는 CAN adapter가 can0 같은 network interface로 나타날 수 있다. SocketCAN은 CAN device driver를 Linux network interface로 등록하고 user space에는 PF_CAN socket API를 제공한다.[^socketcan]

### 4.1 장치 인식과 interface 설정

다음 명령은 SocketCAN 지원 장비에서의 예시다. can0이라는 이름, 모듈명, bitrate는 실제 장비에 맞게 바꾼다.

~~~bash
# USB 연결 직후 인식·driver 메시지 확인
dmesg --follow

# CAN network interface와 지원 bitrate 확인
ip -details link show
ip -details link show can0

# 설정 변경 전 interface를 내리고, 실제 bus bitrate로 설정
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 restart-ms 100
sudo ip link set can0 up

# error counter·bus state·통계를 포함해 재확인
ip -details -statistics link show can0
~~~

SocketCAN은 CAN interface를 통해 여러 응용 프로그램이 filter를 사용하며 frame을 주고받을 수 있게 한다.[^socketcan] 명령 실행에 실패하면 무작정 driver를 바꾸지 말고, 먼저 USB VID/PID, kernel log, 제품의 Linux 지원 여부, CAN/CAN FD 호환, 사용자 권한을 확인한다.

### 4.2 can-utils를 이용한 모니터링·송신

Linux-CAN의 can-utils에는 candump(표시·filter·로그), cansend(단일 frame 송신), canplayer(로그 재생), canbusload(버스 부하 측정) 등이 포함된다.[^can-utils] Debian/Ubuntu 계열에서는 package name이 보통 can-utils이지만 배포판에 따라 설치 방법이 다를 수 있다.

~~~bash
# 수신 로그를 표시한다. 실제 bus에 송신하지 않는다.
candump -L can0

# 특정 표준 ID 0x123만 보고 싶을 때의 예시 filter
candump can0,123:7FF

# 승인된 벤치에서만: 표준 ID 0x123, 4 byte data frame 하나를 송신한다.
cansend can0 123#11223344

# CAN interface 상태와 traffic load를 함께 관찰한다.
ip -details -statistics link show can0
canbusload can0
~~~

cansend 명령은 실제 bus에 frame을 주입한다. 차량·운영 중 설비가 아닌, 두 node가 연결되고 bitrate·ID 영향이 확인된 시험 환경에서만 사용한다.

### 4.3 virtual CAN으로 먼저 연습하기

하드웨어가 없어도 SocketCAN의 vcan interface로 log·filter·응용 프로그램 흐름을 검증할 수 있다. vcan은 실제 CAN transceiver로 신호를 보내지 않으므로, 형식·필터·로그 처리 연습에 적합하다. 다만 물리 배선, ACK, 종단, 실제 USB driver와 bus error는 검증하지 못한다.

~~~bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 터미널 A: 수신
candump -L vcan0

# 터미널 B: 시험 frame
cansend vcan0 321#A1B2C3D4
~~~

## 5. Python으로 CAN 데이터 모니터링하기

python-can은 하드웨어별 차이를 Bus와 Message API로 추상화하며, 사용 전 실제 interface의 문서를 확인하도록 안내한다.[^python-can] Linux에서 SocketCAN 장비를 사용하는 경우에는 다음과 같이 작성할 수 있다.

~~~python
import can
from datetime import datetime, timezone

bus = can.Bus(interface="socketcan", channel="can0")

try:
    while True:
        message = bus.recv(timeout=1.0)
        if message is None:
            print("1초 동안 수신 frame 없음 또는 timeout")
            continue

        received_at = datetime.now(timezone.utc).isoformat()
        print({
            "received_at": received_at,
            "arbitration_id": f"0x{message.arbitration_id:X}",
            "extended": message.is_extended_id,
            "dlc": message.dlc,
            "data_hex": message.data.hex(" "),
            "is_remote_frame": message.is_remote_frame,
            "is_error_frame": message.is_error_frame,
        })
finally:
    bus.shutdown()
~~~

이 예시는 수신 전용이다. 송신 기능을 추가하기 전에 다음을 확인한다.

- 실장비가 Linux SocketCAN로 노출되는지, 아니면 제조사 전용 DLL/VCP API만 지원하는지
- python-can의 interface 이름이 socketcan, usb2can, slcan 등 무엇인지
- CAN FD 지원 여부와 bitrate·data bitrate 설정
- ID의 표준/확장 형식, payload 길이, DBC의 byte order·scale·offset
- 테스트 대상이 안전하게 격리된 벤치인지

python-can의 현재 USB2CAN backend는 Windows 전용으로 설명하며, Linux에서는 SocketCAN을 사용하라고 안내한다.[^python-usb2can] 이 역시 특정 API·driver 조합의 설명이므로, LinKerS의 CAN_Access.dll과 다른 제조사의 usb2can.dll을 호환된다고 가정해서는 안 된다.

## 6. CAN 데이터 해석·기록 절차

### 6.1 frame에서 신호로 가는 과정

~~~text
CAN frame 수신
  → timestamp·interface·ID·DLC·data·표준/확장 여부 기록
  → ID별 주기·counter·checksum·timeout 점검
  → DBC의 message/signal 정의로 bit 추출
  → endian·signedness·scale·offset 적용
  → 물리값과 quality 상태를 로그·그래프에 표시
~~~

예를 들어 data 바이트가 보인다고 해서 그 값이 곧 속도나 온도라고 단정할 수 없다. 동일 ID에서도 bit 위치, Intel/Motorola byte order, signedness, scale, offset, multiplex 조건은 DBC 또는 ECU 명세로 해석해야 한다. DBC가 없으면 payload 변화와 실험 조건의 상관관계를 관찰할 수는 있지만, 안전·제어 신호의 의미를 추측해 송신하는 행위는 금지한다.

### 6.2 권장 로그 필드

| 필드 | 목적 |
| --- | --- |
| 수신 timestamp와 clock source | 지연·주기·다른 센서와의 시간 정합 분석 |
| PC·USB2CAN serial number와 interface | 여러 adapter 사용 시 출처 추적 |
| CAN ID, standard/extended, RTR/error, DLC | frame 형식의 정확한 재현 |
| data hex | 원시 데이터 보존 |
| 버스 bitrate, CAN/CAN FD mode, filter | 재현 가능한 수집 조건 |
| bus state, error counter, drop·overflow | 통신 품질·장비 문제 진단 |
| DBC·소프트웨어·firmware 버전 | decoding 재현성과 변경 이력 |

## 7. 문제 해결 가이드

| 증상 | 가능한 원인 | 점검·조치 |
| --- | --- | --- |
| Windows에서 장치가 보이지 않음 | USB cable/port, driver, 권한, 장비 불량 | 다른 USB port·cable 확인, 장치 관리자 error code와 공식 driver 확인 |
| COM port가 예상과 다름 | VCP 재열거, 다중 FTDI 장치 | 장치 관리자와 serial number를 확인하고 기록 |
| can0가 생기지 않음 | 제품이 SocketCAN 미지원, driver 누락, 다른 API 장비 | dmesg·VID/PID·공식 Linux 지원 여부 확인; Windows 전용 DLL 절차와 혼용하지 않음 |
| 수신 frame이 없음 | bitrate 불일치, CANH/CANL 연결 오류, bus 무전송, filter 과도 | bitrate·배선·전원·filter를 순서대로 확인, filter 없이 벤치에서 관찰 |
| error frame·bus-off 증가 | bitrate/bit timing 불일치, 종단·배선·접지 문제, bus fault | interface를 내리고 물리 구성 점검; 원인 확인 전 반복 재시작·송신 금지 |
| 송신이 실패함 | ACK node 부재, bus-off, ID 충돌, 송신 금지 상태 | 두 번째 active node·loopback·승인된 ID 확인, error state 기록 |
| data 해석이 이상함 | DBC 불일치, endian·scale·offset·multiplex 오류 | 원시 hex와 DBC version·테스트 조건을 함께 재확인 |
| latency가 커짐 | USB FIFO timeout, polling, host 부하, logging 병목 | timestamp 측정, queue·drop 확인, 제조사 timeout/latency 설정을 단계적으로 조정 |

제공 API의 CAN_SetTimeout은 read/write timeout과 UART/FIFO별 latency 관련 값을 제공하며, FIFO latency를 낮추면 응답은 빨라질 수 있지만 CPU 부하가 커질 수 있다고 설명한다.[^linkers-timeout] 그러므로 “최소 latency” 설정을 고정하기보다, 실제 frame rate와 CPU 사용률·drop·p95 지연을 함께 측정해 결정한다.

## 8. 실습·검증 계획과 결과 기록

### 8.1 단계별 실습 계획

1. **장치 확인:** USB 연결, driver 설치, COM port 또는 serial number, LED/status를 확인한다.
2. **물리 연결:** 격리된 two-node CAN bench에서 CANH·CANL·GND·종단·bitrate를 확인한다.
3. **수신 시험:** USB2CAN 프로그램, candump 또는 Python 수신기로 기존 traffic을 기록한다.
4. **frame 분석:** ID별 주기·DLC·payload 변화·error를 표로 정리하고, DBC가 있으면 signal로 decode한다.
5. **송신 시험:** 승인된 bench에서 한 개의 test ID·payload를 단발 송신하고 다른 node에서 수신을 확인한다.
6. **오류 시험:** bitrate 불일치, cable 분리, filter 적용, sender 중지 등 안전한 fault를 하나씩 주입해 error·recovery를 관찰한다.
7. **정리:** 사용 driver·firmware·bitrate·filter·명령·원시 로그·결과를 보관하고, interface/handle을 정상 종료한다.

### 8.2 결과 기록 양식

아래 값은 실제 장비·벤치에서 측정한 뒤 기록한다. 실습하지 않은 결과를 임의로 채우지 않는다.

| 항목 | 측정·기록 내용 |
| --- | --- |
| USB2CAN 모델·serial·firmware | 실습 후 기입 |
| OS·kernel/Windows 버전·driver/API 버전 | 실습 후 기입 |
| 연결 방식 | UART VCP / FIFO / native SocketCAN / 기타 |
| CAN bitrate·CAN/CAN FD 여부 | 실습 후 기입 |
| 물리 구성 | CANH/CANL/GND, 종단 위치, bench node 수 |
| 모니터링 도구 | CAN_Test / candump / Python / 기타 |
| 관찰 ID·주기·DLC·오류 상태 | 실습 후 기입 |
| 송신 시험 조건·상대 수신 확인 | 실습 후 기입 |
| 발견 문제와 해결 | 실습 후 기입 |

## 9. 결론

USB2CAN은 PC 기반 CAN 모니터링·로그 분석·시험 frame 송신을 가능하게 하는 유용한 adapter지만, 장치명만으로 driver·API·OS 지원을 판단하면 안 된다. 제공 LinKerS 자료 기준으로는 Windows DLL, CAN_Test, VCP/FIFO 개방 방식, Classical CAN 0~8 byte frame, bitrate·filter·timeout 설정을 확인할 수 있다. Linux에서는 실제 장비가 SocketCAN을 지원할 때만 can0 같은 network interface와 can-utils·python-can을 이용할 수 있다.

안전한 활용의 핵심은 올바른 CAN bitrate·배선·종단을 먼저 검증하고, 수신 전용 모니터링에서 시작하며, 송신은 격리된 bench와 승인된 ID·payload에서만 수행하는 것이다. 원시 frame뿐 아니라 adapter·driver·firmware·DBC·filter·오류 상태를 함께 기록해야 재현 가능한 CAN 분석 결과가 된다.

## 참고 자료

- [LinKerS USB2CAN API Reference Manual](https://www.devicemart.co.kr/data/collect_img/kind_0/mart7/upload/fd_html_img/1111711/USB2CAN_AP_Reference_Manual.pdf)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [linux-can/can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md)
- [python-can — Hardware Interfaces](https://python-can.readthedocs.io/en/main/interfaces.html)
- [python-can — USB2CAN Interface](https://python-can.readthedocs.io/en/v4.6.0/interfaces/usb2can.html)

[^linkers-api]: LinKerS, [USB2CAN API Reference Manual](https://www.devicemart.co.kr/data/collect_img/kind_0/mart7/upload/fd_html_img/1111711/USB2CAN_AP_Reference_Manual.pdf). Windows library 구성, USB2CAN 계열, Classical CAN API를 설명.
[^linkers-open]: 같은 문서의 CAN_OpenVcp/CAN_OpenUsb 항목. FT232 VCP는 COM port, FT245 FIFO는 장치 serial number로 여는 방식.
[^linkers-config]: 같은 문서의 CAN_GetConfig/CAN_SetConfig 항목. 지원 bitrate, filter ID/mask, flash에 저장되는 설정을 설명.
[^linkers-transfer]: 같은 문서의 CAN_SetTransferMode 항목. PC와 CAN port 간 message packet의 disable·binary·text transfer mode를 설명.
[^linkers-timeout]: 같은 문서의 CAN_SetTimeout 항목. read/write timeout과 UART/FIFO latency 설정 및 CPU·응답성 trade-off를 설명.
[^safety-warning]: [USB2CAN User Guide](https://www.8devices.com/media/products/usb2can/downloads/usb2can_user_guide.pdf). CAN 기반 분산 시스템에 대한 부적절한 사용의 위험과 주의사항을 설명. 제조사가 다른 제품의 문서이므로 안전 원칙 참고로만 사용하고, 핀맵·사양에는 LinKerS의 실제 자료를 우선 적용한다.
[^socketcan]: Linux Kernel Documentation, [SocketCAN](https://docs.kernel.org/networking/can.html). CAN device를 Linux network interface로 노출하는 구조와 PF_CAN socket API 설명.
[^can-utils]: linux-can, [can-utils README](https://github.com/linux-can/can-utils/blob/master/README.md). candump, cansend, canplayer, canbusload 등의 용도.
[^python-can]: python-can, [Hardware Interfaces](https://python-can.readthedocs.io/en/main/interfaces.html). adapter별 interface와 제품 문서 확인 필요성.
[^python-usb2can]: python-can, [USB2CAN Interface](https://python-can.readthedocs.io/en/v4.6.0/interfaces/usb2can.html). 해당 backend의 Windows 전용 및 Linux SocketCAN 사용 안내.
