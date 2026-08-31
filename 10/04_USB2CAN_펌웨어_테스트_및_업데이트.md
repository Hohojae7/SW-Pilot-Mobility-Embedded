# USB2CAN 모듈을 활용한 펌웨어 테스트 및 업데이트

> 대상: USB2CAN/CANable Pro 계열 adapter를 통한 승인된 ECU·센서 bootloader의 firmware update 시험과 사후 검증  
> 범위: 격리된 벤치·가상 CAN에서의 update workflow, 이미지 무결성, 전송 신뢰성, 복구·회귀 시험  
> 주의: USB2CAN은 CAN 통신 adapter일 뿐이며 임의 ECU를 갱신하는 권한·보안 해제·bootloader를 제공하지 않는다. 실제 차량의 ECU update는 OEM/부품사 승인 도구, 서명된 release image, 안정 전원, 복구 절차, 안전 책임자 승인 범위에서만 수행한다.

## 1. 개요와 핵심 원칙

차량 ECU·센서의 firmware update는 버그 수정, 성능 개선, 보안 취약점 대응, 기능 변경을 가능하게 하지만, 잘못된 대상·이미지·전원·전송·활성화 절차는 ECU를 부팅 불가 상태로 만들거나 차량 기능에 위험을 줄 수 있다. USB2CAN 또는 CANable Pro는 PC와 CAN network를 연결해 update tool과 대상 bootloader가 통신하도록 돕는 물리·data link adapter다.

그러나 다음을 구분해야 한다.

~~~text
USB2CAN/CANable
  = PC ↔ CAN bus frame 전달

ISO-TP
  = CAN payload보다 큰 diagnostic data를 분할·흐름 제어하는 transport

UDS 또는 OEM bootloader protocol
  = 대상 식별, 권한 확인, download, data transfer, verify, activation의 application protocol

ECU secure boot / bootloader
  = image 서명·hash·target·version 검증, flash write, rollback·recovery를 실제로 수행
~~~

따라서 USB2CAN을 연결했다는 사실만으로 firmware update가 가능한 것은 아니다. 대상 ECU가 해당 update protocol과 bootloader를 제공하고, 올바른 CAN addressing·bitrate·진단 권한·image manifest·복구 방법이 준비돼야 한다.

NIST의 firmware resiliency 지침은 무단 변경 방지, 변조 탐지, 안전한 복구를 firmware 신뢰성의 핵심으로 제시한다.[^nist] 차량 software update 관리도 UN Regulation No.156과 같은 체계에서 update management system과 vehicle type 관련 요구를 다룬다.[^r156] 이 문서에서는 그 원칙을 학습용 벤치 절차에 적용한다.

## 2. 업데이트 대상과 사전 조건

### 2.1 업데이트 대상 확인

업데이트 시작 전에 아래 정보를 release manifest, ECU 진단 정보, 부품사 문서에서 확인한다.

| 확인 항목 | 예시 | 확인 이유 |
| --- | --- | --- |
| 대상 ECU/sensor 식별자 | SIM_ULTRASONIC_ECU_A 또는 승인된 ECU part number | 다른 ECU에 image가 쓰이는 사고 방지 |
| hardware revision·bootloader version | board revision, 최소 bootloader version | image·flash layout 호환성 확인 |
| 현재 application version | 1.2.3 | update 필요성·사후 version 확인 |
| image version·크기·hash | 1.2.4, byte size, SHA-256 | 전달 파일의 완전성 확인 |
| signature·certificate·key ID | release signature metadata | 승인된 release인지 검증 |
| CAN/diagnostic addressing | physical/functional, RX/TX mapping | 대상 통신 경로 분리 |
| transport·protocol | ISO-TP + UDS 또는 OEM bootloader | frame 분할·flow control·응답 처리 방식 결정 |
| 전원·차량 상태 조건 | bench supply, ignition/service mode 등 | write 중 전원 상실·상태 전이 방지 |
| rollback·recovery | A/B slot, golden image, service recovery | 실패 후 안전한 복구 |

원본 firmware를 보호된 ECU에서 무단으로 읽어 “백업”하려고 해서는 안 된다. 복구에는 OEM/부품사가 제공한 승인된 recovery image와 문서화된 절차를 사용한다.

### 2.2 안전한 시험 환경

실습의 기본 환경은 다음과 같다.

~~~text
PC/노트북 ─ USB ─ USB2CAN/CANable ─ CANH/CANL/GND ─ 시험용 ECU 또는 bootloader emulator
                                       │
                               양 끝단 120 Ω 종단, 안정된 bench power
                                       │
                              별도 logger/receiver로 traffic 교차 확인
~~~

- 운행 중 차량, 안전 관련 ECU, production CAN network에서는 실습하지 않는다.
- CAN bus는 양 끝에만 120 Ω 종단을 적용하고, CANH/CANL/GND·bitrate·CAN/CAN FD 설정을 문서와 대조한다.
- update 중에는 안정된 bench power, 전류 제한, 재부팅·중단 시나리오, 비상 중지 방법을 준비한다.
- updater PC의 절전·자동 재부팅·USB 절전·네트워크 자동 업데이트를 막고, 전송 중 cable을 만지지 않는다.
- 실제 image·key·진단 권한은 승인된 사용자만 취급하며, log에는 비밀키·seed/key material·개인정보를 남기지 않는다.

CANable은 slcan firmware에서는 serial 기반으로, candleLight firmware에서는 Linux native SocketCAN interface로 사용할 수 있다.[^canable] 어떤 firmware를 쓰는지에 따라 host 설정이 달라지므로, update tool이 기대하는 backend와 실제 adapter mode를 일치시킨다.

## 3. 일반적인 firmware update workflow

### 3.1 준비와 승인

1. **변경 승인:** release note, 영향 분석, 대상 ECU 목록, 시험 범위, rollback 기준을 검토한다.
2. **artifact 수령:** 신뢰할 수 있는 release repository에서 image, manifest, signature, public certificate, checksum을 수령한다.
3. **로컬 무결성 확인:** 다운로드한 file의 hash와 signature를 검증하고, target·hardware revision·최소 bootloader·version이 맞는지 확인한다.
4. **시험 환경 확인:** adapter firmware, driver, CAN bitrate, addressing, termination, bench power, logger를 확인한다.
5. **사전 상태 기록:** ECU current version, diagnostic status, bus error state, tool version, image hash, 작업자·시각을 기록한다.

### 3.2 전송·검증·활성화

실제 UDS/OEM service name·순서·timeout·security access 방식은 대상 ECU 문서에 따라야 한다. 일반화한 state 흐름은 다음과 같다.

~~~text
ID 확인·precondition 검사
    ↓
승인된 diagnostic/update session 진입
    ↓
권한·policy 확인 (우회 금지)
    ↓
대상·image size·version·flash 공간 예약
    ↓
chunk 단위 data transfer + sequence·timeout·flow control 확인
    ↓
transfer 종료
    ↓
ECU 내부 hash/signature·size·target 검증
    ↓
atomic activation 또는 inactive slot mark
    ↓
controlled reset → secure boot 검증 → 새 version 보고
    ↓
post-update functional test / 실패 시 승인된 rollback·recovery
~~~

ISO 15765-2(ISO-TP)는 CAN에서 diagnostic communication에 쓰이는 transport protocol이며, 큰 payload를 First Frame, Flow Control, Consecutive Frame으로 분할·흐름 제어한다.[^isotp] Linux SocketCAN은 ISO-TP socket을 지원하지만, 이 transport 기능만으로 ECU image의 진위·권한·flash 안전성을 보장하지는 않는다.

### 3.3 중단·실패 시 정책

| 상황 | updater의 기대 동작 | ECU/bootloader에 필요한 동작 |
| --- | --- | --- |
| image hash/signature 불일치 | 전송 시작 전 실패 처리·audit log | image write를 시작하지 않음 |
| target 또는 hardware revision 불일치 | 명확히 거부·다른 ECU로 재시도 금지 | target binding 검사 |
| diagnostic 권한 부족 | 우회하지 않고 권한 절차로 종료 | secure access policy 유지 |
| transfer timeout·sequence 오류 | 정해진 retry/abort policy 적용·원인 기록 | partial image를 활성화하지 않음 |
| CAN bus-off·adapter 분리 | 전송 중단·bus 상태 확인·재개 조건 검토 | incomplete image boot 금지 |
| 전원 중단 | 실패로 기록·임의 재시도 금지 | A/B slot·recovery bootloader·golden image로 복구 |
| reset 후 version 불일치 | functional use 금지·rollback/recovery 절차 개시 | secure boot error·diagnostic code 제공 |

“마지막 packet을 보냈다”는 update 성공이 아니다. 대상 ECU가 image hash·signature·target·version을 검증하고, 재시작 후 새 application이 secure boot를 통과하며, 기능 시험과 fault monitoring을 만족해야 성공으로 판정한다.

## 4. USB2CAN/CANable adapter 설정

### 4.1 adapter의 역할

CANable/CANable Pro는 update tool의 CAN frame을 시험 bus에 전달하고 ECU 응답을 받는다. Linux에서는 출고 slcan firmware를 slcand로 SocketCAN interface에 연결하거나, candleLight/gs_usb firmware에서 native can0 interface를 사용할 수 있다.[^canable]

~~~bash
# 예: candleLight/gs_usb 방식에서 실제 bench bitrate를 설정한다.
# 이 명령은 실제 can0에 영향을 주므로 승인된 bench에서만 사용한다.
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 500000 restart-ms 100
sudo ip link set can0 up
ip -details -statistics link show can0
~~~

실제 update 수행 전에는 raw traffic을 기록할 logger를 별도로 준비한다. updater와 logger가 동일 PC에 있어도, log file·clock·interface·filter를 분리해 update failure 때 원인을 추적할 수 있게 한다.

~~~bash
# 수신 log 예시: update 전·중·후에 별도 파일로 저장한다.
candump -L can0 > update_session_YYYYMMDD.log
~~~

위 예시는 CAN transport 상태를 관찰하는 용도다. candump/cansend 같은 raw tool로 실제 ECU의 update service를 수동 조립하거나 재현하지 않는다. ECU update는 대상 OEM bootloader와 승인된 updater가 제공하는 protocol·authentication·error handling을 사용한다.

### 4.2 가상 CAN에서의 사전 검증

실제 adapter나 ECU를 연결하기 전에 vcan에서 application state machine, log, timeout, manifest 검증, failure report를 시험한다.

~~~bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up
ip -details link show vcan0
~~~

vcan은 실제 CAN controller hardware 없이 local CAN frame 송수신을 제공한다.[^vcan] 따라서 software workflow에는 유용하지만 CANH/CANL wiring, ACK, termination, transceiver error, ECU flash write, power interruption을 검증하지 못한다.

## 5. firmware artifact 무결성 검사 예시

업데이트 tool은 image를 전송하기 전에 file size·hash·signature·manifest의 target binding을 검사해야 한다. 아래 예시는 이미 수령한 SHA-256 값과 local binary의 hash를 비교하는 파일 검사 전용 code다. CAN adapter·ECU·network에 연결하거나 data를 전송하지 않는다.

~~~python
from hashlib import sha256
from pathlib import Path

def sha256_file(path):
    digest = sha256()
    with Path(path).open("rb") as image:
        for block in iter(lambda: image.read(1024 * 1024), b""):
            digest.update(block)
    return digest.hexdigest()

image_path = Path("approved_sim_ecu_1.2.4.bin")
expected_sha256 = "<release-manifest에서 승인된 SHA-256 값>"

actual_sha256 = sha256_file(image_path)
print("image:", image_path.name)
print("sha256:", actual_sha256)

if actual_sha256.lower() != expected_sha256.lower():
    raise SystemExit("무결성 실패: image를 전송·활성화하지 말 것")

print("hash 일치: 다음 단계에서 별도 signature·target·version 검증 필요")
~~~

SHA-256 일치만으로 release의 출처가 보장되지는 않는다. manifest signature를 신뢰할 수 있는 public key/certificate와 검증하고, ECU bootloader도 독립적으로 image signature와 hardware target을 확인해야 한다. NIST는 firmware에 대한 무단 변경 방지·탐지·안전한 recovery를 함께 고려할 것을 권고한다.[^nist]

### 5.1 release manifest의 권장 필드

~~~text
release_id
target_ecu_part_number
hardware_revision_range
minimum_bootloader_version
application_version
image_file_name
image_size_bytes
sha256
signature_algorithm
signature_or_signature_file
key_id/certificate_id
update_protocol_profile
rollback_policy
release_notes
~~~

manifest와 image, signature, release note는 한 번의 승인된 release 단위로 보관한다. version 번호만 보고 update하지 않으며, “현재보다 숫자가 크다”는 이유만으로 hardware compatibility·security policy·rollback 조건을 생략하지 않는다.

## 6. 사후 시스템 시험과 성능 평가

### 6.1 성공 판정 기준

| 단계 | 확인 항목 | 성공 기준 예시 |
| --- | --- | --- |
| 전송 전 | hash·signature·target·version·precondition | 하나라도 불일치하면 전송을 시작하지 않음 |
| 전송 중 | ISO-TP/bootloader sequence, timeout, CAN error, retry | protocol error가 정책대로 기록·중단되고 partial image가 활성화되지 않음 |
| 전송 후 | ECU 내부 verification 결과 | image 검증 성공 상태와 audit event 수신 |
| reset/boot | secure boot, application version, diagnostic status | 새 version이 보고되고 boot failure/critical DTC 없음 |
| 기능 | sensor input·CAN publish·actuator-free logical output | 요구사항 기반 test case 통과 |
| 성능 | boot time, response time, CPU/memory, CAN message period | baseline과 허용범위 비교 |
| 안정성 | 반복 reset, long-run, timeout, bus load | memory leak·message drop·unexpected reset 없음 |
| 복구 | corruption·전원중단 simulator | 안전한 rollback/recovery·audit log 확인 |

### 6.2 필수 시험 케이스

| ID | 시험 조건 | 예상 결과 |
| --- | --- | --- |
| FW-01 | 승인된 image·정상 bench power·정상 CAN | 검증·활성화·재부팅·version 확인 성공 |
| FW-02 | 잘못된 SHA-256 또는 signature | 전송/활성화 거부, 원인 audit log |
| FW-03 | 다른 ECU/hardware revision용 image | target mismatch로 거부, flash 변경 없음 |
| FW-04 | 권한 없는 update 요청 | security policy가 요청 거부, 우회 없음 |
| FW-05 | chunk 누락·sequence 오류·timeout emulator | abort/retry policy 실행, incomplete image 비활성 |
| FW-06 | CAN error/bus-off 또는 USB adapter 분리 | update 중단·상태 기록·안전한 재개 조건 확인 |
| FW-07 | activation 직전 power-loss simulator | bootloader recovery/rollback, 마지막 정상 image 유지 |
| FW-08 | update 후 반복 boot·장시간 통신 | version·DTC·message period·resource 안정성 확인 |
| FW-09 | 이전 승인 image rollback | policy가 허용할 때만 rollback, version/audit 기록 |
| FW-10 | CAN traffic load 증가 | update timeout·flow control·다른 critical traffic 영향 평가 |

전원 중단, bus-off, frame corruption 같은 시험은 실제 차량에서 의도적으로 만들지 않는다. bootloader emulator, HIL, protected bench supply, vcan/QEMU 등 통제된 시험 환경에서 수행한다.

### 6.3 기능 검증 예시

초음파 sensor ECU를 가정한 벤치에서는 다음 순서로 확인할 수 있다.

1. update 전 application version과 sensor CAN publish 주기·DLC·raw signal 범위를 baseline log로 저장한다.
2. 승인된 update를 수행한 뒤 ECU가 새 version과 정상 diagnostic status를 보고하는지 확인한다.
3. 기준 거리 target 또는 simulator input을 사용해 update 전후 sensor measurement의 range·timeout·status bit·message period를 비교한다.
4. 센서 cable 분리, out-of-range input, ECU reset 같은 안전한 fault를 하나씩 주입해 새 firmware의 error state·recovery가 요구사항과 맞는지 확인한다.
5. 기능 차이가 의도된 release note와 일치하는지 검토한다. 같은 결과가 아닌 경우 image·parameter·DBC·test fixture·tool version을 분리해 원인을 추적한다.

카메라·레이더·다른 ECU도 동일한 원칙을 사용하되, 해당 장비의 calibration·model·configuration과 firmware image를 혼동하지 않는다. update 후 algorithm 성능을 평가할 때는 source image version뿐 아니라 모델·parameter·calibration version과 dataset·환경 조건도 함께 기록한다.

## 7. 로그·감사·복구 기록

### 7.1 session log에 남길 항목

| 항목 | 기록 목적 |
| --- | --- |
| update session ID·시작/종료 시각·작업자 권한 | 추적성과 책임성 |
| 대상 ECU ID·hardware revision·현재/새 version | 잘못된 대상 방지·사후 확인 |
| image hash·signature key ID·manifest version | artifact provenance·무결성 |
| adapter 모델·serial·firmware·driver·OS/kernel | 재현성과 통신 문제 분석 |
| CAN bitrate·addressing·transport profile | protocol 조건 재현 |
| precondition·security·download·verify·reset 결과 | 상태 전이와 실패 원인 |
| CAN error·bus state·timeout·retry 수 | transport·물리 계층 진단 |
| rollback/recovery 여부·최종 version | 실패 후 안전 상태 확인 |
| raw CAN log 위치·보존 정책 | forensic·regression 분석 |

비밀키, 고객 식별 정보, security access material, 보호된 firmware 내용은 일반 log에 저장하지 않는다. log는 접근 권한·보존 기간·무결성 보호 정책을 적용한다.

### 7.2 결과 기록 양식

실습 후 아래 표에 실제 측정값을 기입한다. 수행하지 않은 update·recovery 결과를 성공으로 작성하지 않는다.

| 항목 | 결과 |
| --- | --- |
| 시험 환경과 대상 | 실습 후 기입 |
| USB2CAN/CANable 모델·serial·firmware | 실습 후 기입 |
| OS·driver·update tool·bootloader version | 실습 후 기입 |
| CAN/CAN FD 설정·addressing·transport profile | 실습 후 기입 |
| image·manifest·SHA-256·signature 검증 결과 | 실습 후 기입 |
| current/target/final firmware version | 실습 후 기입 |
| 전송 시간·retry·timeout·CAN error·bus state | 실습 후 기입 |
| post-boot·diagnostic·기능·성능 test 결과 | 실습 후 기입 |
| fault injection·rollback/recovery 결과 | 실습 후 기입 |
| 발견한 문제·원인·조치·재시험 결과 | 실습 후 기입 |

## 8. 흔한 문제와 대응

| 문제 | 가능 원인 | 대응 |
| --- | --- | --- |
| target가 응답하지 않음 | bitrate/addressing/termination/전원/boot mode 불일치 | 송신을 반복하지 말고 physical connection·bus state·대상 문서 확인 |
| ISO-TP timeout·sequence 오류 | ID pairing, flow control, block size, bus load, target reset | approved profile과 log를 대조하고 incomplete image를 활성화하지 않음 |
| image verification 실패 | file 손상, 잘못된 manifest, signature·target mismatch | artifact를 재수령·재검증하고 원인을 기록 |
| update 후 boot 불가 | activation·flash layout·power failure·bootloader bug | 승인된 recovery/rollback 절차 사용; 임의 raw flash write 금지 |
| update tool이 adapter를 인식 못 함 | slcan/candleLight mode·driver·USB cable·permissions | dmesg/device manager, adapter firmware, backend 설정 확인 |
| CAN bus-off | bitrate·bit timing·종단·배선·traffic 문제 | bus를 중지하고 원인 수정 후 정해진 restart policy 사용 |
| 사후 기능이 baseline과 다름 | release 변경, calibration/parameter/DBC mismatch, test fixture 차이 | version·configuration·input 조건을 분리해 비교 |

## 9. 결론

USB2CAN과 CANable Pro는 PC의 update tool을 CAN network에 연결하는 수단이며, 안전한 firmware update의 전체 해답은 아니다. 성공적인 update는 승인된 artifact의 hash·signature·target 검증, ECU bootloader의 권한·flash·secure boot 검사, ISO-TP/diagnostic transport의 오류 처리, 안정된 전원, 사후 기능·성능·안정성 시험, rollback/recovery 준비가 함께 갖춰질 때 성립한다.

가장 안전한 실습 순서는 local image 검증 → vcan/bootloader emulator → 격리된 physical CAN bench → 승인된 ECU 시험이다. 이 순서를 따르면 실제 차량 network에 위험을 주지 않으면서 update workflow와 failure case를 체계적으로 학습·평가할 수 있다.

## 참고 자료

- [Linux Kernel Documentation — ISO 15765-2 (ISO-TP)](https://docs.kernel.org/networking/iso15765-2.html)
- [Linux Kernel Documentation — SocketCAN](https://docs.kernel.org/networking/can.html)
- [CANable — Getting Started](https://www.canable.io/getting-started.html)
- [NIST SP 800-193 — Platform Firmware Resiliency Guidelines](https://csrc.nist.gov/pubs/sp/800/193/final)
- [UNECE — UN Regulation No.156](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)

[^nist]: NIST, [SP 800-193](https://csrc.nist.gov/pubs/sp/800/193/final). firmware의 무단 변경 방지, 변조 탐지, 안전한 복구 원칙.
[^r156]: UNECE, [UN Regulation No.156](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update). vehicle software update 및 software update management system 관련 규정.
[^isotp]: Linux Kernel Documentation, [ISO 15765-2 (ISO-TP)](https://docs.kernel.org/networking/iso15765-2.html). diagnostic communication을 위한 transport protocol, multi-frame·flow control, SocketCAN ISO-TP socket 설명.
[^canable]: CANable, [Getting Started](https://www.canable.io/getting-started.html). slcan/candleLight firmware와 Linux SocketCAN·Cangaroo·python-can 연결 방식.
[^vcan]: Linux Kernel Documentation, [Virtual CAN Driver](https://docs.kernel.org/networking/can.html#the-virtual-can-driver-vcan). real CAN controller hardware 없이 local CAN frame을 송수신하는 vcan interface.
