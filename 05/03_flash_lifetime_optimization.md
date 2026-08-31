# Flash 수명 관리: 마모 평준화와 쓰기 최소화 파일시스템 설계

## 1. 목표와 설계 원칙

Flash 저장장치는 제한된 프로그램/삭제(P/E) 횟수, erase block 단위 삭제, bad block, ECC, 전원 차단 중 갱신 문제를 가진다. 따라서 수명 관리는 단순히 빠른 파일시스템을 고르는 문제가 아니라 다음 네 가지를 함께 설계하는 문제이다.

1. 장치가 raw Flash(MTD)인지, 내부 FTL이 있는 eMMC·SSD·SD·USB 같은 block device인지 구분한다.
2. 특정 물리 블록에 쓰기가 몰리지 않도록 마모를 평준화한다.
3. 필요하지 않은 쓰기를 없애거나, 안전성을 해치지 않는 범위에서 묶어 기록한다.
4. 호스트가 줄인 논리 쓰기량과 장치가 실제로 소모한 Flash 수명을 구분해 측정한다.

이 문서는 재현 가능한 구성과 측정 방법을 제시한다. 하드웨어에서 실제로 실행하지 않은 성능 수치나 “몇 년 수명이 연장되었다”는 값은 기입하지 않는다.

---

## 2. Flash 수명에 영향을 주는 원인

### 2.1 왜 Flash가 마모되는가

NAND/NOR Flash는 이미 기록한 데이터를 제자리에서 덮어쓸 수 없다. 먼저 큰 erase block 전체를 지운 뒤 다시 기록해야 한다. 각 erase block은 P/E 횟수에 한계가 있으므로 특정 블록에 로그·상태 파일·작은 DB의 갱신이 집중되면 해당 블록부터 먼저 수명이 다한다.

수명을 결정하는 요소는 P/E 한계만이 아니다.

| 요소 | 수명 또는 안정성에 미치는 영향 |
|---|---|
| 쓰기 패턴 | 작은 동기 쓰기, 잦은 rename, create/delete는 metadata와 garbage collection을 증가시킬 수 있다. |
| 데이터 온도 | 자주 바뀌는 hot data와 거의 바뀌지 않는 cold data가 섞이면 valid data 이동량이 커질 수 있다. |
| 쓰기 증폭(WAF) | 호스트가 1 MiB를 써도 파일시스템 metadata, garbage collection, FTL 내부 이동으로 실제 NAND 쓰기량은 더 커질 수 있다. |
| 여유 공간 | 파일시스템이나 FTL의 free space가 부족하면 garbage collection이 자주 발생하고 지연 시간도 커진다. |
| 온도·보존 기간·오류 정정 | 높은 온도, retention, read disturb, ECC 여유도는 오류율과 수명에 영향을 준다. |
| 전원 차단 | 쓰기 중 전원 차단은 metadata·데이터 일관성 문제를 만들 수 있으므로 durability를 버리는 최적화는 위험하다. |

### 2.2 raw Flash와 관리형 Flash의 책임 분리

~~~text
[raw NAND/NOR]
응용 → JFFS2 또는 UBIFS → UBI → MTD → NAND controller/ECC → raw Flash

[관리형 eMMC/SSD/SD/USB]
응용 → F2FS 또는 ext4 → Linux block layer → 장치 FTL → NAND Flash
~~~

- raw NAND/NOR에서는 MTD·UBI·파일시스템이 erase block, bad block, wear leveling을 직접 고려한다.
- eMMC·SSD·USB에서는 컨트롤러 firmware와 FTL이 논리 블록 주소를 물리 NAND 위치에 매핑하고, wear leveling·garbage collection·bad-block 회피·ECC를 수행한다. Linux 파일시스템은 FTL을 대체하지 않지만, 불필요한 논리 쓰기를 줄이고 FTL에 더 친화적인 I/O 패턴을 만들 수 있다.

---

## 3. 마모 평준화 알고리즘의 원리

마모 평준화(wear leveling)의 목표는 erase block들의 erase count 분포가 한쪽으로 치우치지 않게 하여 가장 먼저 닳는 블록을 늦추는 것이다. 단순히 다음 빈 블록을 선택하는 것이 아니라, 블록의 erase count, 유효 데이터량, 데이터의 변경 빈도, bad-block 상태를 함께 고려한다.

### 3.1 동적 마모 평준화

동적 wear leveling은 새로 쓰는 데이터가 들어갈 위치를 고를 때 erase count가 낮거나 적절한 후보를 선택하는 방식이다. 자주 갱신되는 hot data가 다양한 물리 블록에 순환 배치되게 하여, 쓰기 중인 블록들의 마모를 분산한다.

~~~text
쓰기 요청
   ↓
후보 erase block의 erase count·여유 공간·유효 데이터량 확인
   ↓
낮은 erase count 또는 GC 비용이 적은 후보 선택
   ↓
새 위치에 out-of-place write
   ↓
이전 위치는 obsolete로 표시하고, GC 시 erase 후 재사용
~~~

### 3.2 정적 마모 평준화

정적 wear leveling은 거의 바뀌지 않는 cold data가 낮은 erase count의 블록을 오래 점유하는 문제를 해결한다. 필요할 때 cold data를 상대적으로 많이 닳은 블록으로 이동시키고, 덜 닳은 블록을 hot data용으로 돌려 마모 분포를 좁힌다.

이 과정은 추가 복사를 발생시키므로, erase count 차이가 충분히 클 때만 수행해야 한다. 너무 공격적인 정적 wear leveling은 오히려 write amplification을 늘릴 수 있다.

### 3.3 garbage collection과 데이터 온도 분리

out-of-place write를 쓰는 파일시스템은 이전 버전의 데이터를 즉시 덮어쓰지 않고 obsolete 상태로 남긴다. free segment가 부족하면 garbage collector가 유효 데이터만 새 위치로 옮기고 기존 erase block을 지운다. 이때 유효 데이터가 많은 블록을 고르면 이동량이 커진다.

따라서 hot data와 cold data를 분리하면 자주 바뀌는 데이터끼리 obsolete 공간을 회수하기 쉬워지고, 거의 변하지 않는 대형 파일은 불필요한 복사에 덜 휘말린다. 결과적으로 garbage collection의 쓰기 증폭과 긴 지연 시간 가능성을 줄일 수 있다.

F2FS는 multi-head log, hot/warm/cold 데이터 분리, victim 선택 정책과 background cleaning을 제공한다. UBI는 raw Flash에서 volume management와 wear leveling을 담당하며, UBIFS는 UBI 위에서 index·journal·복구 기능을 담당한다.

---

## 4. 쓰기 최소화 전략과 효과

### 4.1 우선순위: 쓰기를 없애고, 묶고, 분리한다

| 전략 | 적용 예 | 기대 효과 | 주의점 |
|---|---|---|---|
| 휘발성 데이터는 RAM에 둔다 | 임시 파일, 재생성 가능한 cache, 단기 telemetry | non-volatile Flash에 쓰지 않으므로 직접적인 쓰기 감소 | 재부팅 시 사라진다. 반드시 보존해야 하는 데이터에는 사용하면 안 된다. |
| 로그를 등급화·rate-limit·rotate 한다 | debug 로그, 반복 오류 메시지 | 중복·폭주 로그를 줄이고 로그 파일의 무한 증가를 막는다 | 장애 분석에 필요한 로그까지 제거하지 않도록 보존 기간과 원격 전송을 설계한다. |
| 상태 변경 시에만 영속화한다 | 설정값, 마지막 상태, 카운터 | 값이 변하지 않았을 때의 중복 기록을 제거한다 | 전원 차단 시 복구해야 하는 상태에는 원자적 갱신과 무결성 검사가 필요하다. |
| 작은 쓰기를 묶어 처리한다 | telemetry batch, SQLite transaction, append queue | metadata 갱신과 flush 호출 횟수를 줄일 수 있다 | batch 간격만큼 데이터 유실 창이 생길 수 있다. |
| 읽기 전용 rootfs와 writable data를 분리한다 | SquashFS rootfs + overlay/data partition | 기본 OS 파일의 런타임 쓰기를 막고 변경 영역을 제한한다 | 업데이트·설정 변경의 위치와 rollback 경로를 명확히 해야 한다. |
| 압축을 사용한다 | 텍스트 로그, 반복 데이터, 읽기 전용 image | 실제 기록 바이트를 줄일 수 있다 | 이미 압축된 media에는 이득이 작고 CPU·지연 시간 비용이 있다. |
| atime 갱신 정책을 검토한다 | 읽기 많은 데이터 파티션 | 단순 읽기로 인한 metadata 쓰기를 줄일 수 있다 | noatime은 atime 의미를 바꾸므로, atime이 필요한 프로그램에는 사용하지 않는다. |

### 4.2 휘발성 로그 설정 예시

재부팅 뒤에도 보존할 필요가 없는 디버그 로그라면 systemd-journald를 RAM 저장으로 설정할 수 있다. 이는 Flash 쓰기를 줄이는 대신 전원 차단이나 재부팅 뒤 해당 로그를 잃는 명백한 trade-off가 있다. 제품 정책상 보존해야 하는 오류 로그는 원격 수집, rate limit, rotation, 제한된 영속 파티션을 조합한다.

~~~ini
# /etc/systemd/journald.conf.d/10-volatile-logs.conf
[Journal]
Storage=volatile
RuntimeMaxUse=32M
RateLimitIntervalSec=30s
RateLimitBurst=1000
~~~

적용 전후에는 다음처럼 설정과 저장 위치를 확인한다.

~~~bash
systemd-analyze cat-config systemd/journald.conf
journalctl --disk-usage
findmnt /run
~~~

Storage=volatile은 journal을 메모리의 /run/log/journal에 둔다. 이 예시는 디버그 중심의 제품 정책일 때만 적합하며, 사고 분석·법규·안전 요구가 있는 로그를 무조건 휘발성으로 바꾸라는 의미가 아니다.

### 4.3 파일시스템별 최적화 방향

| 장치와 목적 | 권장 방향 | 피해야 할 단순화 |
|---|---|---|
| raw NAND, 대용량 쓰기 가능 영역 | UBI + UBIFS, 적절한 UBI reserve, 실제 NAND 지오메트리에 맞는 image 생성 | UBIFS를 raw MTD에 직접 mount하거나 USB에 적용하는 것 |
| raw NOR/작은 Flash 설정 영역 | MTD + JFFS2 또는 읽기 전용 image와 별도 쓰기 영역 | 큰 매체에 JFFS2만 사용하고 mount 시간·메모리 비용을 무시하는 것 |
| eMMC/SD/USB 데이터 파티션 | F2FS 또는 운영 표준 ext4, 실제 I/O로 비교 | F2FS가 FTL의 wear leveling을 대체한다고 생각하는 것 |
| F2FS | 기본 background GC, hot/cold 분리 기능, 적절한 여유 공간과 성능 관측 | nobarrier, checkpoint 비활성화처럼 지속성을 희생하는 옵션을 성능 때문에 일괄 적용하는 것 |
| 모든 파일시스템 | tmpfs, log rotation, write batching, 데이터 분리 | 안전·복구 요구가 다른 데이터를 동일한 완화 정책으로 처리하는 것 |

F2FS의 background GC는 기본적으로 켜져 있으며, F2FS는 Flash/FTL 단위 정렬, cleaning 정책, hot/warm/cold data 분리를 고려한다. 그러나 GC를 피하려고 checkpoint나 flush 의미를 약화하면 예기치 않은 종료에서 데이터가 이전 시점으로 보일 수 있으므로, 검증 없이 적용해서는 안 된다.

---

## 5. 실제 임베디드 사례: OpenWrt의 읽기 전용 rootfs와 overlay

OpenWrt는 raw NOR Flash 기반 장치에서 읽기 전용 SquashFS rootfs와 쓰기 가능한 JFFS2 overlay를 OverlayFS로 결합하는 구성을 사용해 왔다.

~~~text
읽기 전용 /rom (SquashFS)
            +
쓰기 가능 /overlay (JFFS2)
            ↓
사용자에게 보이는 통합 /
~~~

기본 OS 파일은 SquashFS에 유지되고, 설정 변경·패키지 설치처럼 변경된 항목만 overlay에 기록된다. 따라서 변하지 않는 rootfs 전체에 대한 런타임 쓰기를 없애고, 가변 데이터 영역을 명확히 제한하는 실제 임베디드 Linux의 설계 사례이다. 이는 Flash 쓰기량을 줄이는 방향이라는 설계적 추론은 가능하지만, 특정 장치에서 몇 배 수명이 연장된다고 일반화할 수는 없다. Flash 종류, overlay 사용량, 로그 정책, 온도, P/E 등급에 따라 실제 효과가 달라진다.

| 장점 | 한계 및 대응 |
|---|---|
| 기본 rootfs가 읽기 전용이어서 원본 시스템 image가 쉽게 바뀌지 않는다. | 변경된 파일은 overlay에 복사되므로, 큰 파일을 자주 수정하면 overlay 공간과 쓰기가 늘어난다. |
| 압축된 SquashFS로 공간을 절약할 수 있다. | raw NAND에서는 bad-block 처리 계층을 고려해야 하므로 UBI/UBIFS 등 장치 특성에 맞는 구성이 필요하다. |
| writable 영역만 reset/backup 대상으로 분리하기 쉽다. | 로그·cache·패키지 업데이트 정책을 별도로 설계하지 않으면 overlay가 빠르게 소모될 수 있다. |

---

## 6. 구현 예시 A — FTL 기반 eMMC에서 F2FS 데이터 파티션 운영

이 예시는 eMMC가 Linux에 block device로 보이는 일반적인 임베디드 Linux 구성이다. 포맷 명령은 대상 파티션을 완전히 지우므로, 반드시 보드의 전용 시험 파티션만 사용한다. 아래의 /dev/mmcblk0pN은 자리표시자이며 실제 부트·rootfs 파티션으로 바꾸면 안 된다.

### 6.1 준비와 마운트

~~~bash
# 장치·파티션·마운트 지점을 먼저 식별한다.
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINTS

# 전용 시험 파티션에서만 수행한다.
sudo mkfs.f2fs -l ECU_DATA /dev/mmcblk0pN
sudo mkdir -p /mnt/ecu-data
sudo mount -t f2fs -o rw,relatime,background_gc=on /dev/mmcblk0pN /mnt/ecu-data

findmnt /mnt/ecu-data
df -hT /mnt/ecu-data
~~~

relatime은 atime 갱신을 줄이는 일반적인 절충안이다. 제품 요구가 atime을 필요로 하지 않는지 확인한 뒤에만 noatime을 검토한다. F2FS 문서에서 background GC의 기본값은 on이므로, 위 옵션은 의도를 명시하는 예시이지 성능을 보장하는 설정이 아니다.

### 6.2 응용 프로그램 쓰기 정책

센서 값을 매 샘플마다 파일에 동기 기록하는 대신, 재전송 가능한 telemetry는 메모리 queue에 모아 제한된 간격으로 append하고, 중요한 fault event는 즉시 내구성 있는 경로에 기록한다.

~~~text
if event.is_safety_critical:
    append_durable_record(event)
    fsync_after_required_state_transition()
else:
    ram_queue.append(event)
    if elapsed_time >= batch_interval or ram_queue.size >= batch_limit:
        append_batch_to_persistent_log(ram_queue)
        rotate_if_needed()
        ram_queue.clear()
~~~

batch interval과 batch limit은 수명만으로 정하지 않는다. 허용 가능한 데이터 유실 시간, 복구 절차, RAM 용량, 네트워크 전송 가능 여부를 기준으로 정한다.

### 6.3 eMMC 상태 확인

eMMC를 지원하는 환경에서는 mmc-utils의 EXT_CSD 정보를 읽어 장치가 제공하는 수명 추정치를 확인할 수 있다.

~~~bash
sudo mmc extcsd read /dev/mmcblk0 | grep -E 'PRE_EOL|DEVICE_LIFE_TIME'

# 블록 I/O 관측. 이 값은 호스트 관점의 I/O이며 NAND의 실제 P/E 횟수는 아니다.
iostat -dx 1 /dev/mmcblk0
~~~

EXT_CSD 값은 장치 vendor가 제공하는 구간형 추정치이며, 정확한 NAND erase count 전체를 대신하지 않는다. USB 장치는 이런 telemetry를 제공하지 않는 경우가 많다.

---

## 7. 구현 예시 B — raw NAND에서 UBI + UBIFS 운영

raw NAND는 MTD와 UBI 계층을 사용한다. UBI는 논리 erase block(LEB)을 물리 erase block(PEB)에 매핑하고 wear leveling 및 투명한 I/O 오류 처리를 맡는다. UBIFS는 UBI volume 위에서 동작하며 journal을 이용해 파일시스템 변경을 기록하고 필요한 시점에 index를 commit한다.

~~~bash
# 읽기 전용 확인 명령: 실제 mtd 번호와 volume 이름을 식별한다.
cat /proc/mtd
sudo mtdinfo /dev/mtdX
sudo ubinfo -a

# UBI volume이 이미 구성된 경우에만 mount한다.
sudo mount -t ubifs ubi0:rootfs /mnt/rootfs
~~~

UBIFS image를 만들 때의 minimum I/O size, logical erase block size, 최대 LEB 수는 반드시 해당 보드에서 mtdinfo로 확인한 값과 BSP의 bad-block reserve 정책을 사용한다. 임의의 파라미터를 복사하거나 작동 중인 UBI partition에 format·attach·erase 명령을 실행하는 것은 데이터 손실 위험이 있다.

UBIFS의 journal은 매 변경마다 전체 index를 즉시 갱신하지 않고 변경을 기록해 두었다가 조건이 충족될 때 commit한다. 이는 Flash 마모를 줄이는 설계 요소이지만, fsync를 요구하는 데이터의 지속성을 응용 프로그램이 임의로 낮춰도 된다는 뜻은 아니다.

---

## 8. 검증 실습: 쓰기 감소와 안정성 평가

### 8.1 검증 가설

| 비교 | 가설 | 반드시 함께 확인할 항목 |
|---|---|---|
| persistent journal 대 volatile journal | 휘발성 로그는 persistent data partition에 쓰는 로그량을 줄인다. | 재부팅 뒤 로그 유실이 허용되는지, 원격 로그/핵심 event 저장이 보장되는지 |
| 매 이벤트 fsync 대 batch append | 비안전 telemetry의 동기 쓰기 횟수와 p95 지연이 줄 수 있다. | batch 사이의 최대 유실 창, 전원 차단 뒤 복구, 핵심 event의 즉시 기록 |
| 변경 가능한 rootfs 대 read-only rootfs + overlay | 기본 파일의 런타임 쓰기가 overlay 영역으로 제한된다. | overlay 공간, 큰 파일 수정 시 copy-up, 업데이트·rollback 절차 |
| 한 파일에 hot/cold 혼합 대 데이터 분리 | GC 때 유효 데이터 이동량과 tail latency가 달라질 수 있다. | 실사용 데이터 크기, 여유 공간, 파일시스템/FTL GC 동시 발생 |

### 8.2 안전한 파일 워크로드 예시

다음 명령은 mount된 시험 디렉터리 내부에만 파일을 생성한다. 반복 횟수와 파일 크기는 시험 매체의 수명·용량에 맞게 작게 시작하고, 매체를 실사용 데이터와 분리한다.

~~~bash
test_dir=/mnt/ecu-data/wear-test
mkdir -p "$test_dir"

# 큰 순차 append와 작은 파일 create/delete를 분리해 관찰한다.
dd if=/dev/zero of="$test_dir"/sequential.bin bs=1M count=128 conv=fsync status=progress

for number in $(seq 1 100); do
  printf 'sample=%s\n' "$number" > "$test_dir"/event-"$number".log
  rm -f "$test_dir"/event-"$number".log
done
sync

sha256sum "$test_dir"/sequential.bin
df -hT "$test_dir"
dmesg -T | tail -n 100
~~~

더 정량적인 비교는 fio로 같은 디렉터리·동일한 크기·동일한 runtime을 사용해 수행한다.

~~~bash
sudo fio --name=small-sync-write \
  --directory=/mnt/ecu-data/wear-test \
  --size=128M --rw=randwrite --bs=4k --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting
~~~

각 조건은 최소 3회 반복한다. 초기 SLC cache나 warm cache의 영향을 분리하기 위해 첫 실행과 반복 실행을 구분해 기록하고, 파일시스템이 거의 찬 상태에서만 결론을 내리지 않는다.

### 8.3 결과 기록표

| 측정 항목 | 기준 구성 | 최적화 구성 | 판정 기준 |
|---|---:|---:|---|
| 호스트 관점 쓰기량 또는 I/O 요청 수 | 실습 후 기입 | 실습 후 기입 | 같은 업무량에서 감소했는지 |
| 4 KiB sync write 평균·p95 지연 | 실습 후 기입 | 실습 후 기입 | 평균뿐 아니라 긴 멈춤 구간 확인 |
| 로그 보존량·유실 여부 | 실습 후 기입 | 실습 후 기입 | 제품의 보존 요구를 충족하는지 |
| 재마운트 후 SHA-256 무결성 | 실습 후 기입 | 실습 후 기입 | 파일과 metadata의 일관성 확인 |
| dmesg I/O·파일시스템 오류 | 실습 후 기입 | 실습 후 기입 | warning, reset, I/O error가 없는지 |
| eMMC PRE_EOL/DEVICE_LIFE_TIME 또는 UBI 상태 | 실습 후 기입 | 실습 후 기입 | 장치 telemetry의 악화 징후가 없는지 |

### 8.4 해석의 한계

fio·iostat·/proc/diskstats로 확인할 수 있는 값은 대체로 호스트가 block device에 요청한 I/O이다. 이는 최적화 전후를 비교하는 좋은 지표이지만, FTL 내부 garbage collection과 실제 NAND P/E 횟수까지 직접 보여 주지는 않는다. 정확한 수명 평가는 다음을 결합해야 한다.

- 장치 vendor의 endurance/TBW·P/E 특성 및 보증 조건
- eMMC EXT_CSD 또는 SSD SMART와 같은 장치 telemetry
- raw NAND의 UBI erase-count·bad-block 정보와 장기 soak test
- 온도·전원 차단·full-disk 상태를 포함한 실제 워크로드 시험

---

## 9. 결론

Flash 수명 관리에서 가장 효과적인 순서는 다음과 같다.

1. 안전에 필요하지 않은 쓰기를 RAM, 원격 수집 또는 rate-limited 로그로 전환해 불필요한 쓰기를 제거한다.
2. 남은 쓰기는 데이터 중요도에 따라 batch·rotate·분리하고, 전원 차단 시 보존해야 하는 데이터만 명시적으로 durability를 요구한다.
3. raw Flash에는 MTD 및 UBI/UBIFS·JFFS2처럼 Flash 특성을 다루는 계층을, FTL 내장 eMMC/SSD/USB에는 F2FS 또는 ext4 같은 block 파일시스템을 사용한다.
4. 성능 평균만 보지 말고 GC로 인한 tail latency, 재마운트 무결성, 오류 로그, 장치 수명 telemetry까지 측정한다.

파일시스템 최적화는 Flash 수명에 긍정적인 효과를 낼 수 있지만, durability를 희생하는 옵션을 기계적으로 적용해서는 안 된다. 수명 연장 효과는 쓰기량·데이터 온도·FTL·여유 공간·온도·전원 정책의 결과이므로, 제품 워크로드와 검증 결과를 근거로 판단해야 한다.

## 참고 자료

- Linux Kernel Documentation, [Flash-Friendly File System (F2FS)](https://docs.kernel.org/filesystems/f2fs.html)
- Linux Kernel Documentation, [UBIFS — UBI File System](https://docs.kernel.org/filesystems/ubifs.html)
- Linux Kernel Documentation, [UBIFS Authentication Support](https://docs.kernel.org/6.2/filesystems/ubifs-authentication.html) — MTD, UBI, wear leveling, UBIFS journal 구조
- systemd, [journald.conf](https://www.freedesktop.org/software/systemd/man/252/journald.conf.html) — Storage, log rate limit, size limit
- OpenWrt Wiki, [Filesystems](https://openwrt.org/docs/techref/filesystems) — SquashFS, JFFS2, OverlayFS 사례
