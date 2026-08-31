# CAN 버스 통신 프로토콜의 원리와 구조

> **과정 7 · 문제 2 답안**  
> 실습 환경: 데스크탑/임베디드 리눅스, 라즈베리파이 4 또는 동등 장비, USB2CAN, 분리된 실습용 CAN 버스  
> 안전 주의: 이 문서의 송신·부하·오류 시험은 종단과 배선이 확인된 독립 실습 버스에서만 수행한다. 주행 중인 차량이나 안전 ECU가 연결된 실차 CAN에는 임의 메시지를 송신하지 않는다.

## 1. CAN의 정의와 자동차에서 사용하는 이유

CAN(Controller Area Network)은 여러 ECU(Electronic Control Unit)가 두 가닥의 차동 버스를 공유하여 메시지를 교환하는 멀티마스터 브로드캐스트 통신 프로토콜이다. 엔진, 제동, 조향, 계기판, 바디 제어기 등 각 ECU는 같은 버스의 프레임을 볼 수 있고, 자신에게 필요한 CAN ID만 필터링해 처리한다.

CAN이 자동차 네트워크에서 오래 사용되는 이유는 다음과 같다.

- **우선순위가 있는 실시간성:** ID 기반 비파괴 중재로 중요한 메시지가 먼저 전송된다.
- **강한 오류 검출과 격리:** CRC, ACK, 비트 모니터링, bit stuffing, 프레임 형식 검사 및 오류 상태 전이가 통신 이상을 발견하고 오류 노드의 영향을 제한한다.
- **차량 환경에 대한 견고성:** CAN_H/CAN_L의 차동 신호는 공통 모드 잡음에 비교적 강하며, 꼬임쌍 배선으로 전자파 영향을 줄일 수 있다.
- **비용과 성숙도:** 컨트롤러·트랜시버·진단 도구가 널리 보급되어 있고 기존 ECU 및 정비 체계와의 호환성이 크다.

CAN은 고해상도 카메라처럼 대역폭이 큰 원시 데이터를 위한 버스는 아니다. 이런 데이터는 차량용 Ethernet으로 분리하고, CAN에는 제어·상태 메시지를 배치하는 것이 비용·지연·신뢰성의 균형에 맞다.

## 2. CAN 버스의 물리 구조와 프레임 구조

### 2.1 물리 구조와 토폴로지

CAN 버스는 일반적으로 CAN_H와 CAN_L의 꼬임쌍 선로에 ECU를 병렬로 연결하는 선형(bus) 토폴로지이다. 선로의 **양 끝**에는 종단 저항을 하나씩 둔다(고속 CAN에서는 보통 각 120 Ω). 종단이 없거나 중간 노드마다 종단을 추가하면 반사·파형 왜곡·오류 프레임이 발생할 수 있다.

버스 길이, 분기(stub) 길이, 배선 품질, 트랜시버 특성은 가능한 비트레이트와 연결되어 있다. 따라서 모든 노드는 동일한 nominal bitrate와 호환되는 bit timing을 사용해야 하며, 고속화할수록 짧은 배선과 더 엄격한 신호 무결성 관리가 필요하다.

```text
120 Ω ── ECU A ── ECU B ── USB2CAN/리눅스 장비 ── ECU C ── 120 Ω
           └──── CAN_H / CAN_L 공통 버스 ────┘
```

### 2.2 Classical CAN 데이터 프레임

Classical CAN의 데이터 프레임은 다음 필드로 구성된다. 표준(Base) 프레임은 11비트 ID를, 확장(Extended) 프레임은 29비트 ID를 사용한다. 데이터 영역은 최대 8바이트이다.

```text
SOF | Arbitration(ID, RTR) | Control(DLC) | Data(0~8 B) | CRC | ACK | EOF
```

| 필드 | 역할 |
| --- | --- |
| SOF | 프레임 시작과 동기화의 기준이 되는 시작 비트 |
| Arbitration | 메시지 ID와 전송 종류를 담는다. ID는 메시지 의미와 버스 접근 우선순위를 결정한다. |
| Control / DLC | 데이터 길이 코드(Data Length Code)를 포함한다. |
| Data | 센서값, 명령, 상태 등 응용 데이터(0~8바이트)를 담는다. |
| CRC | 전송 중 데이터가 바뀌었는지 검출한다. |
| ACK | 프레임을 정상 수신한 노드가 ACK slot에 응답한다. ACK는 수신 ECU가 응용 수준에서 처리했다는 뜻은 아니다. |
| EOF | 프레임 종료를 나타낸다. |

CAN FD는 Classical CAN의 한 프레임 데이터 영역을 최대 64바이트로 늘리고 데이터 구간의 비트레이트를 더 높일 수 있다. 단, CAN FD 컨트롤러·트랜시버·모든 참여 노드와 bit timing이 이를 지원해야 한다. Bosch는 CAN FD를 Classical CAN의 1 Mbit/s 제한과 최대 8바이트 데이터 한계를 보완하기 위해 도입된 프로토콜로 설명한다.[^bosch-fd]

## 3. 충돌 없는 데이터 전송 방식

### 3.1 멀티마스터와 비파괴 중재

버스가 idle 상태이면 어느 ECU든 송신을 시작할 수 있다. 두 ECU가 동시에 송신을 시작해도 이더넷의 과거 충돌 방식처럼 프레임 전체가 폐기되지 않는다. CAN에서는 **우성(dominant) 비트가 열성(recessive) 비트보다 우선**하며, 송신 ECU는 자신이 보낸 비트와 버스에서 읽은 비트를 계속 비교한다.

예를 들어 두 ID가 다음과 같다고 가정한다.

```text
ECU A: 0x120  → ... 0 0 0 ...
ECU B: 0x180  → ... 1 0 0 ...
                         ↑
             A가 우성 0을 송신하고 B가 열성 1을 송신한 시점
             버스에는 0이 보이므로 B는 중재 패배를 인식하고 전송을 중단한다.
```

중재에서 패배한 ECU는 현재 프레임이 끝난 뒤 재시도한다. 따라서 높은 우선순위(일반적으로 수치가 더 낮은 ID) 메시지는 지연이 작고, 패배한 메시지의 데이터도 훼손되지 않는다. Bosch CAN 2.0 명세는 ID 비트 단위 중재가 정보와 시간을 잃지 않고 버스 접근 충돌을 해소한다고 설명한다.[^bosch-can]

### 3.2 우선순위·지연·버스 부하 관리

ID 우선순위는 임의로 정하면 안 된다. 제동·조향처럼 짧은 마감시간을 가진 신호에는 높은 우선순위를 부여하고, 진단·상태 보고처럼 급하지 않은 신호는 낮은 우선순위로 배치한다. 단, 높은 우선순위 프레임을 너무 많이 배정하면 낮은 우선순위 프레임이 장기간 밀릴 수 있다.

설계 시에는 메시지별 ID, DLC, 주기, 최대 허용 지연, 송신 ECU, 수신 ECU, timeout과 안전 상태를 표로 관리한다. 프레임 오버헤드와 bit stuffing까지 고려하여 버스 부하 상한을 정하고 여유를 둔다. 이 방법이 처리량을 높이는 것과 안전 메시지의 지연을 제한하는 것을 함께 만족시키는 방법이다.

## 4. 오류 검출·오류 전파·복구

CAN 노드는 다음 기법을 조합하여 오류를 검출한다.

| 기법 | 검출 대상과 동작 |
| --- | --- |
| Bit monitoring | 송신 노드가 보낸 비트와 버스에서 관측한 비트를 비교한다. 중재 구간에서의 정상 패배와 실제 오류를 구분한다. |
| Bit stuffing 검사 | 같은 극성 비트가 연속될 때 규칙에 맞는 보완 비트가 삽입·제거되는지 검사해 동기 손실 등을 찾는다. |
| CRC 검사 | 수신 노드가 계산한 CRC와 프레임의 CRC를 비교해 전송 중 변조를 검출한다. |
| Frame check | SOF, CRC delimiter, ACK delimiter, EOF 등의 형식이 규칙에 맞는지 검사한다. |
| ACK 검사 | 송신 노드는 ACK slot에서 적어도 한 수신 노드가 지배 비트를 낸 것을 확인한다. 수신 노드가 없거나 정상 수신이 실패하면 ACK 오류가 발생할 수 있다. |

오류를 발견한 노드는 error flag를 전송하여 모든 노드가 현재 프레임을 무효로 인식하게 한다. 송신 노드는 오류가 일시적인 경우 자동 재전송한다. 노드에는 송신·수신 오류 카운터가 있으며, 오류가 누적되면 `error-active → error-passive → bus-off`로 상태가 악화된다. bus-off 노드는 더 이상 버스에 프레임을 송신하지 않으므로 고장 난 노드가 전체 통신을 계속 방해하는 것을 막는다.

그러나 CAN의 오류 검출은 우연한 전송 오류를 줄이는 기능이지, 공격자가 만든 메시지의 송신자를 인증하는 보안 기능은 아니다. 진단 포트·텔레매틱스·인포테인먼트와 안전 CAN 사이에는 ID·방향·주기를 제한하는 게이트웨이 정책과 접근 제어가 필요하다.

## 5. 센서 CAN 신호 해석 방법

CAN 프레임의 ID와 8바이트 데이터만으로 신호 의미가 자동으로 정해지지는 않는다. 신호를 올바르게 해석하려면 제조사 또는 실습용 **DBC/신호 명세**가 필요하다. 명세에는 최소한 다음 정보가 들어 있어야 한다.

| 명세 항목 | 예 |
| --- | --- |
| CAN ID와 프레임 형식 | 표준 ID `0x180`, 8바이트 |
| 신호 위치 | start bit 0, length 16 bit |
| 바이트 순서·부호 | Intel(little-endian), unsigned |
| 변환식 | 물리값 = raw × factor + offset |
| 단위·범위 | km/h, 0~250 km/h |
| 갱신 주기·타임아웃 | 10 ms, 100 ms 이상 미수신 시 invalid |

예를 들어 명세가 `VehicleSpeed = raw × 0.01 km/h`, Intel 16비트, data[0]부터라고 정의했을 때 다음과 같이 해석한다.

```text
수신 프레임: ID 0x180, DATA = 2E 16 00 00 00 00 00 00
raw = 0x162E = 5678       (little-endian: 0x2E가 하위 바이트)
속도 = 5678 × 0.01 = 56.78 km/h
```

이 예의 ID·스케일은 설명을 위한 가상 명세이다. 실차에서 임의 ID를 추정해 제어에 사용하면 안 되며, 수신 주기·범위·alive counter·CRC/E2E 보호 값도 명세에 따라 검증해야 한다. 센서 신호는 값만 변환하는 것이 아니라 timeout, 범위 초과, counter 불연속을 함께 판단하여 신뢰도를 관리한다.

## 6. 임베디드 리눅스에서 CAN 통신 구현

### 6.1 준비와 하드웨어 점검

1. USB2CAN을 연결하고 `lsusb`, `dmesg`, `ip link`로 드라이버와 CAN 장치명(보통 `can0`)을 확인한다. 사용하는 USB2CAN이 **SocketCAN 지원 드라이버**로 등록되는지 확인한다.
2. CAN_H/CAN_L 배선과 버스 양 끝의 종단을 확인한다. 중간 노드의 종단 설정 여부도 확인한다.
3. 다른 노드와 동일한 nominal bitrate, CAN/CAN FD 모드, CAN FD data bitrate를 정한다. 하나라도 다르면 error frame, ACK 오류, bus-off가 발생할 수 있다.
4. 실차와 분리된 벤치에서 가상 CAN(`vcan`)으로 응용프로그램을 먼저 검증한다.

### 6.2 SocketCAN 인터페이스 설정

SocketCAN은 CAN 컨트롤러를 리눅스 네트워크 장치로 등록하고, 사용자 공간에는 `PF_CAN` 소켓 API를 제공한다. 이를 통해 장치별 문자 장치 API가 아닌 공통 `ip` 명령, 소켓, 네트워크 통계를 이용해 CAN을 설정·관리할 수 있다.[^socketcan]

일반 CAN의 설정 예시는 다음과 같다. `500000`은 예시이므로 연결된 모든 실습 노드의 설정값과 맞춰야 한다.

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 berr-reporting on restart-ms 100
sudo ip link set can0 up

# bit timing, 상태, RX/TX/오류 통계 확인
ip -details -statistics link show can0
```

CAN FD 지원 장비라면 다음처럼 명목·데이터 비트레이트를 구분한다.

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on berr-reporting on restart-ms 100
sudo ip link set can0 up
```

`restart-ms`는 bus-off가 된 뒤 지정 시간 후 자동 재시작을 요청하는 설정이다. 이것은 물리적 고장을 고치는 기능이 아니므로, bus-off가 반복되면 재시작 횟수만 늘리지 말고 비트 타이밍, 종단, 접지, 배선 및 트랜시버를 진단해야 한다. 커널 문서는 `ip -details -statistics link show can0`에서 controller state, bus error, arbitration lost, bus-off, RX overrun 등의 상태를 확인할 수 있다고 설명한다.[^socketcan]

### 6.3 가상·실장비 송수신 시험

`vcan`은 실제 CAN 컨트롤러 없이 프로그램의 소켓·프레임·필터 동작을 확인하는 가상 CAN 인터페이스이다.[^socketcan]

```bash
# 1) 하드웨어 없이 가상 버스 생성
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up

# 2) 터미널 A에서 수신, 터미널 B에서 송신
candump -L vcan0
cansend vcan0 180#2E16000000000000
```

가상 시험이 끝난 뒤에만 `vcan0`을 `can0`으로 바꾸고 USB2CAN 실습 버스에서 같은 절차를 수행한다. `candump`, `cansend`, `cangen`은 많은 리눅스 배포판에서 `can-utils` 패키지로 제공된다.

### 6.4 C 기반 SocketCAN 수신·신호 해석 예제

다음 코드는 `can0`에서 표준 ID `0x180`만 수신하고, 앞의 가상 DBC 예시와 같은 little-endian 16비트 속도 신호를 해석한다. 실제 신호의 ID·DLC·바이트 순서·스케일은 반드시 해당 DBC로 교체해야 한다.

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/ioctl.h>
#include <sys/socket.h>
#include <net/if.h>
#include <linux/can.h>
#include <linux/can/raw.h>

int main(void) {
    int s = socket(PF_CAN, SOCK_RAW, CAN_RAW);
    struct ifreq ifr = {0};
    struct sockaddr_can addr = {0};
    struct can_filter filter = { .can_id = 0x180, .can_mask = CAN_SFF_MASK };
    struct can_frame frame;

    if (s < 0) return 1;
    if (setsockopt(s, SOL_CAN_RAW, CAN_RAW_FILTER, &filter, sizeof(filter)) < 0) return 2;
    snprintf(ifr.ifr_name, IFNAMSIZ, "%s", "can0");
    if (ioctl(s, SIOCGIFINDEX, &ifr) < 0) return 3;

    addr.can_family = AF_CAN;
    addr.can_ifindex = ifr.ifr_ifindex;
    if (bind(s, (struct sockaddr *)&addr, sizeof(addr)) < 0) return 4;

    while (read(s, &frame, sizeof(frame)) == sizeof(frame)) {
        if (frame.can_id == 0x180 && frame.len >= 2) {
            unsigned int raw = frame.data[0] | (frame.data[1] << 8);
            printf("VehicleSpeed = %.2f km/h\\n", raw * 0.01);
        }
    }
    close(s);
    return 0;
}
```

## 7. 성능·안정성 평가 및 관리

### 7.1 측정 항목

| 항목 | 측정 방법 | 평가 의미 |
| --- | --- | --- |
| 전달 지연·지터 | 송신·수신 시각을 기록하거나 하드웨어 타임스탬프로 비교 | 제어 메시지가 마감시간 안에 도착하는지 확인 |
| 처리량·버스 부하 | ID별 주기·DLC를 포함해 프레임 수와 버스 점유율을 계산 | 혼잡 및 저우선순위 메시지 지연 가능성 판단 |
| 프레임 손실·큐 오버런 | `ip -details -statistics link show can0`의 RX/TX, dropped, overrun 확인 | 드라이버·CPU·큐 처리 한계 확인 |
| 오류율 | error frame, ACK/CRC/bit error, error-passive·bus-off 횟수 기록 | 물리 계층·타이밍·하드웨어 신뢰성 판단 |
| 복구 시간 | 오류 감지부터 정상 상태 복귀까지 측정 | 안전 상태 전환과 서비스 복구 정책 검증 |

### 7.2 단계별 시험과 판정

| 단계 | 시험 내용 | 통과 조건 |
| --- | --- | --- |
| 기본 기능 | 정의된 ID/DLC/데이터를 `cansend`·`candump` 또는 시험 프로그램으로 송수신 | 수신 프레임의 ID·길이·값이 명세와 일치하고 오류 프레임이 없다. |
| 정상 부하 | 정상 주기의 센서·제어 메시지를 정해진 시간 동안 반복 전송 | 누락·overrun이 없고 각 메시지의 최대 지연이 요구값 이내이다. |
| 고부하 | 절연된 벤치에서 부하를 단계적으로 높이며 통계·지연을 기록 | 안전 메시지의 지연 한계를 넘기기 전에 부하 제한/우선순위 정책이 작동한다. |
| 오류·복구 | 절연된 벤치에서만 설정 불일치나 배선 이상 시나리오를 통제해 재현 | 오류가 로그에 남고, 원인 제거 후 정의한 복구 정책으로 정상화된다. |
| 장시간 시험 | 실제 주기와 유사한 트래픽으로 수 시간 반복 | 누적 오류·무단 bus-off·메모리/CPU 증가·프레임 누락이 없다. |

실제 장비로 측정한 결과는 아래 형식으로 기록한다. 실측하지 않은 값은 채우지 않아야 하며, 이 문서는 결과를 조작하지 않는 평가 양식으로 사용한다.

| 결과 항목 | 실습 후 기록할 값 | 판정 |
| --- | --- | --- |
| 환경 | USB2CAN 모델/드라이버, 커널 버전, bitrate, 노드 수, 종단 상태 | 재현 가능한 환경인지 확인 |
| 기본 통신 | 송신·수신 로그, ID/DLC/신호값 일치 여부 | 명세 일치 시 통과 |
| 성능 | 부하율, 평균·최대 지연, 지터, 누락률 | 프로젝트의 지연·누락 한계와 비교 |
| 안정성 | error frame, overrun, error-passive/bus-off, 복구 시간 | 원인과 재발 방지책을 함께 기록 |
| 관리 조치 | ID 우선순위 변경, 주기 조정, 종단/배선 수정, 게이트웨이 제한 | 성능을 유지하면서 안정성을 높였는지 평가 |

## 8. 결론

CAN은 ID 우선순위 기반의 비파괴 중재와 다중 오류 검출·격리로, 비용·실시간성·신뢰성이 균형 잡힌 차량 제어용 통신이다. 안전한 설계는 단순히 `can0`을 올리는 데서 끝나지 않는다. 올바른 종단과 bit timing, DBC 기반 신호 해석, SocketCAN 필터와 오류 상태 감시, 분리된 벤치의 부하·복구 시험, 그리고 결과 기록을 함께 수행해야 한다. 이 절차를 따르면 임베디드 리눅스에서 CAN 통신을 구현하고 안정적으로 관리할 수 있다.

## 참고 자료

- [Linux Kernel Documentation — SocketCAN: Controller Area Network](https://docs.kernel.org/networking/can.html)
- [Bosch — CAN FD Protocol](https://www.bosch-semiconductors.com/products/ip-modules/can-protocols/can-fd/)
- [Bosch CAN Specification 2.0](https://tech-tools.com/files/can2spec.pdf)
- [자동차 통신 CAN 통신 소개 및 동작 방법](https://weeklylife.tistory.com/26)
- [SocketCAN 테스트를 위한 Virtual CAN 환경 구성 방법](https://ola-page.tistory.com/66)

[^socketcan]: Linux Kernel Documentation, [SocketCAN — Controller Area Network](https://docs.kernel.org/networking/can.html). CAN 네트워크 장치 설정, `vcan`, 오류 상태 및 bus-off 복구 설명.
[^bosch-fd]: Bosch, [CAN FD Protocol](https://www.bosch-semiconductors.com/products/ip-modules/can-protocols/can-fd/). CAN FD의 데이터 길이와 Classical CAN 대비 목적.
[^bosch-can]: Bosch, [CAN Specification 2.0](https://tech-tools.com/files/can2spec.pdf). 멀티마스터 ID 중재 및 오류 검출의 기본 원리.
