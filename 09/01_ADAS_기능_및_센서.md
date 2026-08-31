# ADAS의 주요 기능과 센서 기술

> **과정 9 · 문제 1 답안**  
> 대상 환경: 임베디드 Linux 기반 ADAS 컴퓨팅 장치, 카메라·레이더·라이다·IMU/GNSS 등 관련 센서와 CAN/Ethernet 인터페이스  
> 안전 주의: 이 문서의 처리 예시와 의사 코드는 교육·검증용이다. 실제 도로에서 차량의 조향·제동을 제어하려면 차량별 기능 안전, 사이버보안, 검증·승인 절차가 별도로 필요하다.

## 1. ADAS의 정의와 주요 기능

ADAS(Advanced Driver Assistance Systems)는 운전자를 보조하기 위해 차량 주변·차량 내부·차량 상태를 관측하고, 위험을 경고하거나 제한된 범위에서 제동·조향·가감속을 보조하는 시스템이다. ADAS는 운전자 보조 기능이지 모든 상황에서 운전을 대체하는 기능이 아니다. NHTSA도 Level 0~2 기능에서는 운전자가 계속 주의하고 운전 책임을 진다고 설명한다.[^nhtsa-adas]

| 기능 | 동작 원리 | 안전 기여 | 주요 센서·입력 |
| --- | --- | --- | --- |
| 전방 충돌 경고(FCW) | 전방 차량·보행자·장애물과의 거리·상대속도·충돌 가능성을 계산해 경고 | 운전자 제동 반응을 돕는다. | 전방 카메라, 레이더, 라이다(선택) |
| 자동 긴급 제동(AEB/PAEB) | 충돌이 임박하면 경고 후 또는 직접 제동을 보조 | 충돌 회피 또는 충돌 속도 저감에 기여 | 카메라+레이더 중심, 라이다/열화상 선택 |
| 적응형 순항 제어(ACC) | 선행 차량과 설정한 시간 간격을 유지하도록 가감속 | 추돌 위험을 낮추고 장거리 운전 부담을 줄인다. | 전방 레이더, 카메라, 차량 속도 |
| 차선 이탈 경고(LDW)·차선 유지 보조(LKA/LCA) | 차선·차로 위치를 인식하고 이탈 시 경고 또는 조향 보조 | 비의도적 차선 이탈 위험 감소 | 전방 카메라, 조향각·휠 속도·IMU |
| 사각지대 경고(BSW)·후측방 교차 경고(RCTA) | 측후방 접근 차량·보행자를 탐지해 경고 | 차선 변경·후진 시 충돌 위험 감소 | 측후방 레이더, 카메라, 초음파(근거리) |
| 주차 보조·자동 주차 | 근거리 장애물·주차 공간을 인식하고 경고/저속 조향 보조 | 저속 접촉 사고 위험 감소 | 초음파, 서라운드 카메라, 근거리 레이더 |
| 운전자 모니터링(DMS) | 운전자 시선·눈꺼풀·머리 방향 등으로 주의 상태를 추정 | 부주의·졸음 상태 경고 및 보조 기능의 안전한 인계에 기여 | 실내 IR 카메라, 차량 상태 |
| 교통 표지·자동 하이빔 보조 | 표지판·조도·전방 차량을 인식해 표시/등화 제어 | 제한속도 인지·야간 시야 보조 | 전방 카메라, 광학 센서 |

NHTSA는 FCW, LDW, AEB, ACC, LKA, BSW, RCTA 등 기능의 목적과 운전자 보조 한계를 정리하고 있다.[^nhtsa-adas] 어떤 기능도 센서 가림, 악천후, 낮은 대비, 인식 모델의 한계, 도로 표지 상태 등에서 성능이 저하될 수 있으므로 운전자에게 기능 상태와 한계를 명확히 알려야 한다.

## 2. ADAS 센서 기술과 역할 비교

| 센서 | 주로 제공하는 정보 | 장점 | 한계·주의점 | 일반적 적용 |
| --- | --- | --- | --- | --- |
| **카메라** | 색상·차선·표지판·객체 분류·형상 | 풍부한 의미 정보, 비교적 낮은 비용, 차선/표지 인식에 강점 | 조도·역광·오염·눈/비/안개·가림에 민감하며 거리 추정에는 보완이 필요 | LDW/LKA, TSR, FCW/AEB, DMS, 서라운드 뷰 |
| **밀리미터파 레이더** | 거리, 상대속도, 방위각 | 장거리·상대속도 측정에 강하고 어두운 환경 및 일부 기상 조건에서 유리 | 객체 분류·형상 해상도와 다중 경로/반사체 해석에 제약 | ACC, FCW/AEB, BSW/RCTA |
| **라이다** | 고밀도 3D 거리·형상·점군 | 정밀한 3D 기하 정보와 객체 경계 파악에 유리 | 비용·전력·장착·오염 관리와 비·눈·안개 성능 검증이 필요 | 고도화된 전방 인지, 주차/저속 3D 인지, 자동화 연구 |
| **초음파** | 매우 근거리 거리 | 저비용, 근거리 장애물 탐지에 적합 | 범위·해상도가 제한되고 재질·각도·환경 영향을 받음 | 주차 경고, 저속 주차 보조 |
| **IMU·휠 속도·조향각** | 차량 가속도·각속도·자차 운동 | 외부 환경과 무관하게 자차 상태를 빠르게 제공 | 드리프트·보정·차량 모델 의존성이 있어 GNSS/비전 등과 결합 필요 | 자세·경로 추정, 차선 유지, 센서 퓨전 |
| **GNSS·HD 지도(선택)** | 전역 위치·도로 문맥 | 경로·제한속도·차로 문맥 보강 | 도심 협곡·터널·전파 차단, 지도 최신성 문제 | 내비게이션 보조, 위치 기반 ADAS |

NHTSA는 ADAS가 차량·보행자·물체를 감지·추적하기 위해 radar, camera, lidar 등의 센서 기술을 사용한다고 설명한다.[^nhtsa-tech] 센서 하나만으로 모든 조건을 만족하기 어렵기 때문에, 안전 요구와 비용을 고려해 서로 다른 실패 양상을 가진 센서를 조합한다.

### 센서 선택·통합의 트레이드오프

| 판단 기준 | 설계 질문 | 예시 판단 |
| --- | --- | --- |
| 정확성 | 객체의 종류·거리·속도·차선 중 무엇이 핵심인가? | ACC는 레이더의 거리/상대속도, LKA는 카메라의 차선 의미 정보 비중이 크다. |
| 신뢰성 | 야간·역광·비·눈·오염·가림에서 어떤 센서가 약해지는가? | 카메라+레이더처럼 상호 보완 센서를 결합하고 센서 건강 상태를 감시한다. |
| 지연 | 센서 취득부터 제동/조향 판단까지 허용 지연은? | timestamp·큐·퓨전·추론 지연을 합산해 최악 지연을 관리한다. |
| 비용·전력 | 목표 차량 등급과 전력/열 예산은? | 모든 기능에 고가 3D 센서를 강제하지 않고 요구 위험도에 맞게 배치한다. |
| 안전·보안 | 센서 한 개가 고장/오염되면 어떻게 되는가? | 기능 축소, 경고, 안전 상태, 외부 입력 검증을 정의한다. |

## 3. 센서 데이터 처리와 데이터 퓨전

### 3.1 처리 파이프라인

```text
센서 취득
  ├─ 카메라 frame / 레이더 detection / 라이다 point cloud / IMU·GNSS·차량 CAN
  ↓
시간 동기화·보정·건강 상태 검사
  ↓
전처리·객체/차선/자차 운동 추정
  ↓
좌표 변환·데이터 연관(association)
  ↓
센서 퓨전·추적(tracking)·신뢰도 산정
  ↓
위험 판단(충돌 가능성·차선 이탈·사각지대)
  ↓
경고 또는 승인된 차량 제어 요청 + 로그·진단
```

1. **시간 동기화:** 서로 다른 취득 시각의 센서 데이터를 그대로 합치면 움직이는 객체 위치가 어긋난다. 각 메시지/frame에 가능한 한 센서에 가까운 timestamp를 붙이고, clock offset·지터를 측정한다. Ethernet 기반 센서에서는 PTP와 hardware timestamp가 동기 정확도 개선에 도움이 될 수 있다.[^linux-ts]
2. **공간 보정:** 카메라 intrinsic/extrinsic, radar/lidar의 장착 위치와 자세를 차량 좌표계 기준으로 보정한다. 장착 오차나 진동 후 재보정 절차도 관리한다.
3. **전처리와 인지:** 카메라는 왜곡 보정·노출 관리·객체/차선 추론, radar는 detection/cluster·상대속도 처리, lidar는 point cloud filter·cluster를 수행한다. IMU·휠 속도는 자차 운동 보상에 사용한다.
4. **퓨전·추적:** 동일 객체 후보를 시간·공간·속도·클래스 기준으로 연관한 뒤, Kalman filter 계열이나 확률적 추적 방법으로 상태와 신뢰도를 갱신한다.
5. **유효성 판단:** 객체 수·거리뿐 아니라 sensor stale, calibration version, frame drop, confidence, timestamp 차이를 검사해 판단 결과의 유효성을 함께 내보낸다.

### 3.2 퓨전 방식

| 방식 | 설명 | 장점 | 주의점 |
| --- | --- | --- | --- |
| Early fusion | 원시/저수준 데이터를 공통 표현으로 결합 | 정보 손실을 줄이고 세밀한 융합 가능 | 대역폭·동기화·연산량이 크고 센서별 품질 차이를 다루기 어렵다. |
| Feature fusion | 각 센서에서 추출한 feature를 결합 | 의미 정보와 기하 정보를 함께 활용 | feature 좌표계·시간 정렬·학습 데이터 관리가 중요하다. |
| Late fusion | 센서별 객체/차선 결과를 결합 | 모듈 분리·고장 격리·설명 가능성이 비교적 좋다. | 원시 정보 손실과 객체 연관 오류 가능성이 있다. |

다음은 **제어를 수행하지 않는 교육용 의사 코드**다. 센서별 결과의 timestamp·신뢰도를 확인한 뒤 객체 후보만 융합한다.

```python
def fuse_objects(camera_objects, radar_tracks, now_ns):
    # 센서 frame이 너무 오래됐거나 신뢰도가 낮으면 제어 판단에 쓰지 않는다.
    cameras = [o for o in camera_objects
               if now_ns - o.timestamp_ns < 100_000_000 and o.confidence >= 0.6]
    radars = [t for t in radar_tracks
              if now_ns - t.timestamp_ns < 50_000_000 and t.confidence >= 0.6]

    fused = []
    for track in radars:
        match = nearest_camera_object(track, cameras, max_distance_m=2.0)
        fused.append({
            "position": track.position,       # radar 거리·속도 중심
            "relative_velocity": track.velocity,
            "class": match.label if match else "unknown",
            "confidence": combine_confidence(track, match),
            "valid": match is not None or track.confidence >= 0.85,
        })
    return fused
```

실차에 적용할 퓨전은 센서 모델, 좌표 변환, object association, 불확실성 모델, 기능 안전 요구를 검증해야 하며 이 예시보다 훨씬 엄격한 설계가 필요하다.

## 4. 임베디드 Linux에서 ADAS 센서 통합

### 4.1 센서별 Linux 인터페이스

| 센서/입력 | 일반적 연결 | Linux 계층·도구 | 통합 시 확인 사항 |
| --- | --- | --- | --- |
| 카메라 | MIPI CSI-2, USB, GMSL/FPD-Link deserializer | V4L2, Media Controller, `media-ctl`, `v4l2-ctl`, vendor ISP driver | 해상도·pixel format·frame rate·DMA buffer·노출/동기 신호·camera calibration |
| 레이더 | CAN/CAN FD 또는 Ethernet | SocketCAN/`candump`, UDP/TCP socket, vendor parser | ID·DBC 또는 protocol version, object list 주기, timestamp, 좌표계 |
| 라이다 | 보통 Ethernet UDP, 일부 USB/serial | NIC driver, socket/packet capture, vendor SDK | packet loss·MTU·point-cloud timestamp·extrinsic calibration·대역폭 |
| IMU·가속도·자이로 | SPI/I²C/USB | IIO, `/dev/iio:deviceX`, buffered data, Device Tree | sampling rate·scale·bias·FIFO/interrupt·축 방향·시간 동기화 |
| GNSS | UART/USB/Ethernet, PPS | serial driver, PPS/PTP, GNSS parser | 위치 신뢰도·PPS·지도 좌표계·터널/도심 음영 처리 |
| 차량 상태 | CAN/CAN FD | SocketCAN, DBC parser | 휠 속도·조향각·요레이트의 주기·timeout·CRC/E2E·signal validity |

Linux V4L2/Media Controller는 camera sensor, bridge, ISP, capture device 같은 media pipeline entity를 모델링한다. MC-centric 카메라 장치는 사용 전에 sub-device를 식별하고 Media Controller API로 pipeline을 구성해야 할 수 있다.[^linux-v4l2] IMU 등 임베디드 센서는 IIO subsystem에서 `/sys/bus/iio/devices/`의 속성과 `/dev/iio:deviceX` buffered interface로 사용자 공간에 제공될 수 있다.[^linux-iio]

### 4.2 통합 절차

1. **하드웨어 인식:** Device Tree/PCI/USB/네트워크 드라이버가 센서를 올바르게 발견하는지 `dmesg`, `media-ctl -p`, `ip link`, `/sys/bus/iio/devices/`로 확인한다.
2. **인터페이스 설정:** 카메라 format·frame rate, CAN bitrate, Ethernet MTU/VLAN, IMU sampling rate를 명세와 맞춘다.
3. **시간 기준 통일:** sensor clock, host clock, PTP/PPS 동기 상태를 확인하고 각 측정에 단조 timestamp를 보존한다.
4. **보정 적용:** intrinsic/extrinsic calibration 파일의 버전·checksum·차량 장착 위치를 관리하고, 잘못된 보정을 탐지한다.
5. **데이터 파이프라인:** 취득 thread, 인지/퓨전 worker, 위험 판단, 비동기 로그/진단을 분리해 느린 저장·네트워크 처리가 인지 loop를 막지 않게 한다.
6. **health monitoring:** frame drop, 센서 stale, timestamp jump, 온도, calibration mismatch, CPU/GPU/메모리, 통신 오류를 감시하고 degrade/fail-safe 상태를 정의한다.

### 4.3 Linux 명령을 이용한 초기 점검 예시

```bash
# 카메라 Media Controller/V4L2 토폴로지 및 video node 확인
media-ctl -p
v4l2-ctl --list-devices

# CAN 기반 레이더/차량 신호 인터페이스 상태 및 원시 프레임 확인
ip -details -statistics link show can0
candump -L can0

# IIO 센서와 사용 가능한 sampling rate 확인
ls /sys/bus/iio/devices/
cat /sys/bus/iio/devices/iio:device0/sampling_frequency_available

# Ethernet 센서 링크·timestamp capability 확인
ethtool eth0
ethtool -T eth0
```

장치명과 지원 옵션은 보드·센서·드라이버마다 다르므로 위 명령은 예시이며, 실제 장치 설명서와 Device Tree binding을 확인해 적용한다.

### 4.4 성능 최적화 전략

- 카메라·라이다의 큰 buffer를 불필요하게 복사하지 않도록 DMA/zero-copy buffer 경로와 producer–consumer queue를 설계한다.
- 최신 frame을 우선 사용하고, 처리 지연으로 stale frame이 쌓이면 정책에 따라 오래된 frame을 폐기한다.
- 안전 관련 thread와 파일 저장·원격 전송 thread를 분리하고, CPU/GPU/메모리·열 상태를 모니터링한다.
- 센서 메시지에 hardware/software timestamp를 보존하고 PTP/PPS 등으로 clock offset을 관리한다. Linux는 PTP hardware clock과 `SO_TIMESTAMPING`을 통한 시간 동기화·timestamp 기반을 제공한다.[^linux-ts]
- 처리량을 높이려고 객체 confidence threshold나 안전 검사를 무분별하게 낮추지 않는다. 성능 최적화는 false negative/false positive·지연·안전 상태 전환과 함께 평가한다.

## 5. ADAS 성능·안정성 평가

### 5.1 평가 지표

| 평가 대상 | 대표 지표 | 확인 목적 |
| --- | --- | --- |
| 인지 정확도 | precision, recall, false positive/negative, 객체/차선 분류 정확도 | 위험 객체를 놓치거나 잘못 경고하는 비율 확인 |
| 위치·속도 추정 | 거리·방위각·상대속도 오차, tracking continuity | 제동/조향 판단에 필요한 측정 품질 확인 |
| 시간 성능 | sensor-to-decision 지연, p95/p99 지연, frame rate, 지터, timestamp offset | 메시지·frame이 safety deadline 안에 처리되는지 확인 |
| 센서 건강성 | frame drop, stale ratio, packet loss, CAN error, calibration 상태, 온도 | 센서/통신 이상을 빠르게 감지하는지 확인 |
| 퓨전 견고성 | 단일 센서 가림·저신뢰 입력에서의 valid/degraded 상태 전환 | 센서 한 개의 실패가 잘못된 확신으로 이어지지 않는지 확인 |
| 시스템 자원 | CPU/GPU 사용률, 메모리, queue depth, thermal throttling, 전력 | 장시간·고부하에서 deadline을 유지하는지 확인 |

### 5.2 시험 시나리오

| 시나리오 | 시험 내용 | 기대되는 안전 동작 |
| --- | --- | --- |
| 정상 주행·정상 조도 | 표준 객체·차선·선행 차량을 포함한 기준 데이터 | 정확도·지연 기준선 기록 |
| 야간·역광·터널 출입 | 카메라 대비 저하와 조도 급변 | 센서 신뢰도 조정, radar 등 보조 입력 활용, 기능 상태 고지 |
| 비·눈·안개·오염 | 센서 가림·반사·point cloud 감소를 포함 | detection 저하를 감시하고 기능 제한/degrade 정책 적용 |
| 센서 지연·frame drop | 입력 frame·packet을 지연 또는 누락 | stale data를 제어 판단에서 제외하고 오류 로그·안전 상태 전환 |
| calibration 오류 | 의도적으로 잘못된 extrinsic/intrinsic 설정을 벤치 데이터에 적용 | 일관성 검사·재보정 경보, 무효 보정으로 제어하지 않음 |
| 고부하·열 상태 | 최대 해상도/객체 수/로그 부하로 장시간 실행 | p99 지연, queue, thermal throttling과 degrade 동작 확인 |

실측하지 않은 정확도·지연 수치를 채우지 않는다. 아래 형식에 실제 시험 데이터셋, 장비 버전, 환경 조건, 로그를 기록해야 결과를 재현할 수 있다.

| 결과 항목 | 실습 후 기록 | 평가 |
| --- | --- | --- |
| 센서 구성 | 모델·firmware·driver·calibration version·장착 위치 | 동일 구성이 재현 가능한가 |
| 인지/퓨전 | precision/recall, 거리·속도 오차, false positive/negative | 기능 요구와 환경별 편차를 비교 |
| 시간 성능 | frame/packet rate, 평균·p95/p99 지연, timestamp offset | deadline 및 stale 기준과 비교 |
| 안정성 | drop/stale/CAN error/packet loss/온도/재시작 | degradation·recovery 정책의 효과 확인 |
| 안전 동작 | sensor failure 시 warning, disable, fallback 로그 | 실패를 안전하게 처리했는지 확인 |

## 6. ADAS가 차량 안전·효율성 및 자율주행에 미치는 영향

### 안전성과 효율성

ADAS는 충돌 위험을 경고하거나 적절한 조건에서 제동·조향을 보조해 사고 회피 또는 피해 저감에 기여할 수 있다. ACC는 선행 차량과의 거리 유지를 돕고, 교통 흐름과 운전자 조작에 따라서는 불필요한 급가감속을 줄이는 데 도움이 될 수 있다. 그러나 효율성은 도로·교통·운전 방식·제어 전략에 따라 달라지며, 안전 기능의 목표를 연비 향상으로 대체해서는 안 된다.

오경보가 많으면 운전자가 기능을 무시할 수 있고, 미검출은 직접적인 위험으로 이어질 수 있다. 따라서 ADAS 품질은 평균 정확도뿐 아니라 어려운 조건의 false negative, 경고 타이밍, 운전자 HMI, 기능 한계의 명확한 안내, 고장 시 안전한 상태 전환으로 평가해야 한다.

### 자율주행 발전과의 관계

ADAS의 센서, 정밀 timestamp, 인지·퓨전, 차량 제어 인터페이스, 데이터 기록·검증 체계는 높은 자동화 수준을 위한 기반 기술이다. 다만 ADAS 기능을 여러 개 탑재했다고 곧바로 완전 자율주행이 되는 것은 아니다. NHTSA의 분류에서도 Level 0~2 보조 기능에서는 운전자가 운전·감시 책임을 지며, Level 3부터는 system이 특정 조건에서 주행 과업을 수행하되 요청 시 운전자가 인계받을 수 있어야 한다.[^nhtsa-auto]

향후에는 센서 해상도·퓨전 AI·중앙 컴퓨팅·차량용 Ethernet/시간 동기화가 발전해 더 복잡한 환경 인지가 가능해질 전망이다. 동시에 비용, 데이터셋 편향, 악천후 성능, 기능 안전, 사이버보안, 센서 청결·고장 감시, 대규모 검증이라는 과제도 더 엄격해진다. 기술 발전은 자동화를 확대하는 방향이지만, 안전 주장을 뒷받침하는 검증 범위와 운영 조건을 함께 명확히 해야 한다.

## 7. 결론

ADAS는 카메라·레이더·라이다·초음파·IMU/GNSS·차량 CAN 정보를 목적에 맞게 결합해 충돌 회피, 차로 유지, 거리 유지, 사각지대·주차 보조 같은 기능을 제공한다. 임베디드 Linux에서는 V4L2/Media Controller, SocketCAN, Ethernet socket/시간 동기화, IIO 등의 표준 인터페이스를 이용해 센서를 통합할 수 있다. 신뢰성 있는 시스템은 단순히 객체를 검출하는 데서 끝나지 않고, timestamp·보정·센서 건강 상태·퓨전 신뢰도·지연·자원·degrade/fail-safe 상태를 함께 관리해야 한다. 센서 선택의 정확성·신뢰성·비용 균형과 환경별 실제 시험 결과가 ADAS 안전성의 핵심 근거가 된다.

## 참고 자료

- [NHTSA — Driver Assistance Technologies](https://www.nhtsa.gov/vehicle-safety/driver-assistance-technologies)
- [NHTSA — Advanced Technologies](https://www.nhtsa.gov/crash-avoidance/advanced-technologies)
- [NHTSA — Automated Vehicle Safety](https://www.nhtsa.gov/vehicle-safety/automated-vehicle-safety)
- [Linux Kernel Documentation — V4L2 userspace API](https://docs.kernel.org/userspace-api/media/v4l/open.html)
- [Linux Kernel Documentation — Industrial I/O core](https://docs.kernel.org/next/driver-api/iio/core.html)
- [Linux Kernel Documentation — Timestamping](https://docs.kernel.org/networking/timestamping.html)
- [자율주행기술과 ADAS](https://blog.naver.com/drryuhk/222802555862)
- [Linux-driven ADAS fleet computer](https://linuxgizmos.com/linux-driven-adas-fleet-computer-looks-out-and-in/)

[^nhtsa-adas]: NHTSA, [Driver Assistance Technologies](https://www.nhtsa.gov/vehicle-safety/driver-assistance-technologies). ADAS 기능의 설명과 Level 0~2의 운전자 책임.
[^nhtsa-tech]: NHTSA, [Advanced Technologies](https://www.nhtsa.gov/crash-avoidance/advanced-technologies). ADAS의 camera·radar·lidar 등 센서 사용 설명.
[^linux-v4l2]: Linux Kernel Documentation, [Opening and Closing V4L2 Devices](https://docs.kernel.org/userspace-api/media/v4l/open.html). MC-centric V4L2 device의 Media Controller pipeline 구성 설명.
[^linux-iio]: Linux Kernel Documentation, [IIO Core Elements](https://docs.kernel.org/next/driver-api/iio/core.html). IIO 센서의 sysfs와 buffered character device 인터페이스.
[^linux-ts]: Linux Kernel Documentation, [Timestamping](https://docs.kernel.org/networking/timestamping.html) 및 [PTP hardware clock infrastructure](https://docs.kernel.org/next/driver-api/ptp.html). hardware/software timestamp와 PTP clock 기반 시간 동기화.
[^nhtsa-auto]: NHTSA, [Automated Vehicle Safety](https://www.nhtsa.gov/vehicle-safety/automated-vehicle-safety). ADAS 및 driving automation level의 운전자/시스템 역할 구분.
