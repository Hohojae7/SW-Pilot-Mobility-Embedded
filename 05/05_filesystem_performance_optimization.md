# 시스템 성능 분석과 파일시스템 관련 성능 최적화 전략

## 1. 목적과 분석 원칙

임베디드 시스템의 체감 성능은 CPU 사용률 하나나 파일시스템 종류 하나로 결정되지 않는다. 응용 프로그램의 I/O 패턴, Linux page cache와 writeback, 메모리 압박, block I/O queue, 저장장치 controller/FTL, 파일시스템의 metadata 및 garbage collection이 서로 영향을 준다.

따라서 최적화는 다음 원칙을 따라야 한다.

1. 실제 업무를 대표하는 workload와 기준선(baseline)을 먼저 정의한다.
2. CPU·메모리·I/O·파일시스템·응용 지연 시간을 같은 시간축에서 측정한다.
3. 파일시스템, mount option, log 정책 등 **한 번에 한 변수만** 바꾼다.
4. 결과는 평균뿐 아니라 p95/p99 지연 시간, 오류, 전원 차단 복구, Flash 쓰기량을 함께 본다.
5. 데이터 무결성과 제품의 허용 유실 범위를 성능보다 우선한다.

이 문서는 실습 절차와 결과 기록 양식을 제공한다. 실제 장치에서 실행하지 않은 처리량·개선율은 작성하지 않는다.

---

## 2. 핵심 시스템 성능 지표

| 영역 | 주요 지표 | 의미 | 파일시스템과의 관계 |
|---|---|---|---|
| CPU | user, system, iowait, softirq, run queue | user는 응용 계산, system은 kernel 작업, iowait는 I/O 완료를 기다리는 시간의 한 단서이다. | 압축·암호화·checksum·filesystem GC·IRQ 처리가 CPU를 사용할 수 있다. 높은 iowait만으로 저장장치 병목을 단정하지는 않는다. |
| 메모리 | MemAvailable, page fault, swap in/out, reclaim, PSI memory | 실제 사용 가능 메모리와 memory pressure를 본다. | page cache가 작아지면 재읽기가 늘고, reclaim과 writeback이 응용 지연을 만들 수 있다. |
| block I/O | IOPS, read/write BW, await, queue size, flush, I/O error | 요청 수·전송량·평균 지연·queue·오류를 본다. | 작은 sync write, journal commit, metadata update가 I/O queue와 flush를 증가시킬 수 있다. |
| 파일시스템 | 사용률, inode 여유, mount option, journal/GC 상태, fsck 결과 | 공간·metadata·복구 상태를 본다. | 파일시스템이 거의 차면 allocation과 GC 비용, 긴 지연 시간이 커질 수 있다. |
| 응용 프로그램 | 요청 처리시간, p95/p99, fsync 시간, 오류율, dropped message | 사용자·상위 제어가 실제로 경험하는 지표이다. | IOPS/BW가 높아도 tail latency나 data loss가 크면 제품 성능은 좋다고 볼 수 없다. |

### 2.1 CPU 지표 해석

- CPU 사용률이 높고 I/O 지표가 낮다면 압축, 암호화, checksum, parsing, busy loop 같은 CPU 병목을 먼저 찾는다.
- iowait가 높거나 I/O PSI가 높으면 작업이 I/O 완료를 기다릴 가능성이 있다. 이때 queue, await, filesystem free space, device error를 함께 확인한다.
- load average는 runnable task와 uninterruptible I/O wait task를 함께 반영할 수 있으므로 CPU 사용률과 같은 뜻이 아니다.

### 2.2 메모리·page cache·buffer

Linux는 사용하지 않는 RAM을 page cache와 buffer에 활용한다. 따라서 free 메모리만 작다는 이유로 memory 부족으로 판단하면 안 된다. MemAvailable, swap activity, major page fault, memory PSI, OOM 로그를 함께 확인한다.

| 관찰 | 가능한 원인 | 우선 대응 |
|---|---|---|
| MemAvailable 감소 + swap in/out 증가 | 실제 memory pressure, 과도한 cache, 누수, 동시 작업 과다 | 프로세스별 메모리 확인, workload 동시성 제한, 불필요한 cache·로그 감소 |
| memory PSI some/full 증가 | reclaim 때문에 작업이 멈춤 | RAM 요구량, cache 정책, cgroup limit, I/O writeback을 함께 점검 |
| 파일 재읽기가 계속 느림 | cache에 유지할 RAM 부족 또는 working set가 큼 | read pattern, readahead, 데이터 배치, RAM 용량을 workload 기준으로 검토 |
| writeback 급증 | dirty page가 한꺼번에 저장장치로 내려감 | sync write·로그 폭주·flush 정책·스토리지 지연을 함께 분석 |

### 2.3 I/O 지표 해석

I/O 처리량은 초당 바이트 수만으로 충분하지 않다. 4 KiB random sync write와 1 MiB sequential write는 같은 BW라도 전혀 다른 부하를 만든다.

| 지표 | 의미 | 해석 시 주의점 |
|---|---|---|
| r/s, w/s | 초당 read/write 요청 수(IOPS) | 요청 크기와 동시성이 다르면 직접 비교할 수 없다. |
| rkB/s, wkB/s | 초당 읽기/쓰기 전송량 | page cache가 있으면 응용 I/O와 장치 I/O가 다를 수 있다. |
| await | 요청의 평균 대기+서비스 시간 | 평균값이므로 짧은 GC stall 같은 p99 문제를 숨길 수 있다. |
| aqu-sz | 평균 I/O queue 길이 | queue가 길고 await도 높으면 포화 가능성을 의심한다. |
| %util | 장치가 바쁜 시간의 비율 | 병렬 처리 가능한 NVMe·고성능 장치에서 포화도를 단독으로 판단하는 지표가 아니다. |
| flush 통계 | cache flush 완료와 시간 | journal·fsync workload에서 긴 flush 지연이 응용 tail latency가 될 수 있다. |

Linux는 /proc/diskstats와 /sys/block/장치명/stat에 block I/O 통계를 제공한다. iostat와 sar 같은 도구는 이 통계를 읽어 표시한다.

---

## 3. 성능 측정 도구와 iostat 실습

### 3.1 기본 도구

| 목적 | 명령 예 | 장점 | 한계 |
|---|---|---|---|
| 전체 부하·load | uptime, top, htop | 빠르게 전체 상태를 본다. | workload별 원인을 직접 분리하지 못한다. |
| CPU per-core | mpstat -P ALL 1, pidstat -u 1 | core 불균형·프로세스 CPU를 확인한다. | I/O latency나 data integrity는 보이지 않는다. |
| 메모리 | free -h, vmstat 1, pidstat -r 1 | swap·reclaim·프로세스 메모리를 함께 본다. | page cache와 실제 application working set를 별도 해석해야 한다. |
| I/O | iostat -xz 1, pidstat -d 1 | 장치별 IOPS/BW/queue/평균 지연을 시간별로 본다. | process별 I/O와 physical NAND write를 완전히 연결해 주지 않는다. |
| pressure | cat /proc/pressure/cpu, memory, io | CPU·memory·I/O 때문에 실제 작업이 멈춘 시간을 확인한다. | 원인 프로세스를 직접 지목하지는 않는다. |
| filesystem | df -hT, df -ih, findmnt, dmesg | 공간·inode·mount·오류를 확인한다. | workload별 latency는 별도 도구가 필요하다. |
| workload | fio, application benchmark | I/O pattern을 명시적으로 재현한다. | 실제 제품 workload와 다르면 결론도 달라진다. |

### 3.2 iostat 설치와 실행

iostat는 보통 sysstat 패키지에 포함된다. 패키지 관리자는 배포판에 맞는 것을 사용한다.

~~~bash
# Debian/Ubuntu 계열 예시
sudo apt install sysstat

# Fedora/RHEL 계열 예시
sudo dnf install sysstat

# 확장 통계를 1초 간격으로 표시한다.
iostat -xz 1

# 특정 block device만 관찰하는 예시
iostat -xz mmcblk0 1
~~~

iostat의 장점은 kernel block 통계를 낮은 부담으로 시간별 비교할 수 있다는 점이다. 반면 다음 한계가 있다.

- process별 I/O 원인, 파일 이름, 응용의 p99 지연을 직접 보여주지 않는다.
- page cache에서 처리된 읽기/쓰기는 장치 I/O와 시점·크기가 다를 수 있다.
- USB·eMMC 내부 FTL의 실제 erase count와 garbage collection은 일반 iostat에서 보이지 않는다.
- 평균 await만 보고 결론을 내리면 드문 긴 멈춤을 놓칠 수 있다.

### 3.3 기준선 수집 스크립트 예시

다음 명령은 읽기 전용 상태 확인과 관측만 수행한다. 실제 장치명은 lsblk로 확인한 뒤 바꾼다.

~~~bash
date
uname -a
lsblk -o NAME,MODEL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt
free -h
vmstat 1 10
mpstat -P ALL 1 10
iostat -xz 1 10
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
df -hT
df -ih
dmesg -T | tail -n 100
~~~

기준선은 idle 상태뿐 아니라 실제 서비스·로그·통신·센서 처리 workload가 실행되는 동안에도 수집해야 한다. 최적화 전과 후에는 동일 firmware, 동일 입력, 동일 데이터 크기, 동일 측정 시간, 가능한 한 같은 온도 조건을 사용한다.

---

## 4. 파일시스템 성능에 영향을 주는 요소

### 4.1 응용 I/O 패턴

| 패턴 | 파일시스템에 주는 부하 | 최적화 방향 |
|---|---|---|
| 작은 파일을 자주 생성·삭제 | inode·directory metadata와 journal transaction이 많아진다. | 파일 수를 줄이고, batch·rotation·directory sharding을 workload로 검증한다. |
| 작은 sync write를 반복 | flush와 journal commit 때문에 latency가 커질 수 있다. | 안전 요구가 없는 data만 batch 처리하고, 핵심 event는 durability를 유지한다. |
| 큰 순차 write | throughput과 여유 공간·writeback 정책이 중요하다. | 충분한 free space, 적절한 write size, background flush 관찰 |
| random read/write | FTL mapping, cache miss, queue, GC의 영향을 받는다. | data locality, cache hit, filesystem·device 선택을 함께 검토 |
| read-mostly rootfs | 반복 읽기와 metadata 접근이 중심이다. | 읽기 전용 압축 image와 page cache 효율을 검토하고, writable data를 분리 |

### 4.2 공간·inode·fragmentation·writeback

- 파일시스템 사용률이 높으면 free extent가 부족해지고, 파일시스템 GC 또는 FTL GC가 자주 실행될 수 있다.
- 작은 파일이 많은 시스템은 byte 사용량보다 inode 고갈이 먼저 문제가 될 수 있으므로 df -ih로 함께 확인한다.
- dirty page가 과도하게 쌓이면 나중에 writeback이 한꺼번에 실행되어 latency spike를 만들 수 있다.
- 파일시스템의 journal·checkpoint·GC는 평균 성능보다 tail latency에 영향을 주기 쉬우므로 p95/p99를 기록한다.

### 4.3 Flash 기반 저장장치의 성능 영향

Flash 저장장치는 seek가 없고 random read가 빠르며 작고 전력 효율적인 장점이 있다. 반면 erase-before-write, 유한한 P/E 횟수, bad block, ECC, FTL garbage collection 때문에 다음 한계를 가진다.

| 한계 | 임베디드 장비에서의 영향 | 악화시키는 패턴 | 완화 방향 |
|---|---|---|---|
| 유한한 P/E 수명 | 로그·설정·DB가 특정 영역을 반복 갱신하면 조기 마모 가능 | 반복 fsync, 무제한 debug log, 작은 random write | 로그 등급화·rotation·batch·데이터 분리 |
| erase block 단위 삭제 | 작은 변경이 큰 내부 이동·삭제로 이어질 수 있음 | hot/cold data 혼합, 거의 찬 파일시스템 | 여유 공간 확보, hot/cold 분리, 적합한 filesystem 검토 |
| FTL garbage collection | 순간적인 write latency가 길어질 수 있음 | SLC cache 소진, full disk, 지속 write | sustained workload로 p99 측정, 장치 여유 확보 |
| controller의 불투명성 | OS 지표만으로 physical NAND 상태를 알기 어려움 | host write만으로 수명을 단정 | eMMC EXT_CSD, SSD SMART, vendor telemetry를 함께 사용 |
| 전원 차단 중 write | metadata와 최근 data의 손실 위험 | barrier/flush 완화, 검증 없는 성능 옵션 | 저널, fsync 정책, 전원 보호, 복구 시험 |

Flash 수명을 줄일 수 있는 대표적인 방안은 불필요한 persistent write를 계속 발생시키고, 장치를 거의 가득 채우며, durability 요구를 확인하지 않은 채 과도한 journal·sync write를 수행하는 것이다. 반대로 수명 관리의 목적은 이러한 패턴을 없애거나 중요도별로 분리하는 데 있다.

---

## 5. 파일시스템 최적화 전략

### 5.1 장치 계층에 맞는 선택

~~~text
USB / SD / eMMC / SSD처럼 FTL이 있는 block device
  → ext4 또는 F2FS를 workload·운영 도구·복구 요구로 비교

SoC에 직접 연결된 raw NAND/NOR MTD
  → JFFS2 또는 UBI + UBIFS 검토
~~~

F2FS는 eMMC·SD·SSD 같은 NAND 기반 block storage를 대상으로 하며, log-structured 설계, cleaning, hot/warm/cold data 분리를 제공한다. F2FS가 내부 FTL의 wear leveling을 대신하는 것은 아니며, filesystem GC와 FTL GC가 동시에 일어날 수 있으므로 real workload 측정이 필요하다.

### 5.2 무결성을 보존하는 ext4 시작점

~~~bash
# 전용 data partition의 예시이다. 실제 rootfs나 부트 파티션에는 적용하지 않는다.
sudo mount -t ext4 -o rw,relatime,errors=remount-ro \
  /dev/<test-partition> /mnt/data
~~~

- relatime은 읽기만으로 생기는 atime metadata write를 줄이는 절충안이다.
- errors=remount-ro는 심각한 오류가 감지됐을 때 추가 손상 가능성을 줄이는 보수적 선택이다.
- data=ordered는 일반적인 ext4 기본 모드로 metadata journal과 data ordering의 균형을 제공한다.
- data=journal은 더 강한 data 일관성을 줄 수 있으나 기록량과 latency를 늘릴 수 있다.
- nobarrier, data=writeback, 과도한 commit interval처럼 durability를 약화하는 옵션은 전원 보호·RPO·복구 시험 근거 없이는 적용하지 않는다.

### 5.3 F2FS 시작점과 관측

~~~bash
# 전용 F2FS 시험 파티션만 사용한다.
sudo mkfs.f2fs -l TEST_F2FS /dev/<test-partition>
sudo mount -t f2fs -o rw,relatime,background_gc=on \
  /dev/<test-partition> /mnt/data

# kernel config와 filesystem 상태를 확인한다.
grep f2fs /proc/filesystems
find /sys/fs/f2fs -maxdepth 2 -type f 2>/dev/null | head
~~~

F2FS의 background GC 기본값은 on이다. 이를 끄거나 checkpoint·flush 동작을 약화해 순간적인 benchmark 수치를 높이는 방법은 데이터 보존 요구와 충돌할 수 있다. F2FS와 ext4의 선택은 “어느 것이 항상 빠른가”가 아니라 small sync write, large sequential write, create/delete, 장기 sustained write에서 각각 측정해 결정한다.

### 5.4 쓰기량을 줄이는 응용·운영 전략

| 전략 | 기대 효과 | 안전성 조건 |
|---|---|---|
| temporary file, cache, 재생성 가능한 telemetry를 tmpfs에 배치 | Flash write와 device I/O를 직접 줄인다. | 재부팅 시 사라져도 되는 data만 배치한다. |
| debug log의 rate limit·rotation·크기 제한 | 로그 폭주·작은 write를 줄인다. | 필수 audit/fault 기록은 별도 보존·전송 정책을 둔다. |
| 상태 값이 바뀔 때만 기록 | 동일 값의 중복 write를 제거한다. | sequence number·checksum·원자적 갱신을 사용한다. |
| 안전하지 않은 telemetry를 batch append | journal·flush 호출 수를 줄일 수 있다. | batch 간격만큼의 data loss가 허용되어야 한다. |
| read-only rootfs와 writable data 분리 | OS image의 런타임 write를 제거하고 오류 범위를 줄인다. | update, migration, rollback 경로를 설계한다. |
| free space reserve | GC·allocation 압박과 tail latency를 줄일 수 있다. | usable capacity와 장기 write workload를 함께 산정한다. |

---

## 6. 성능 최적화 적용·비교 실습

### 6.1 실험 설계

| 단계 | 기준 구성 | 최적화 구성 | 고정할 조건 |
|---|---|---|---|
| 1 | 기본 mount option, 현재 log 정책 | 예: relatime 또는 log rotation 하나만 적용 | kernel, firmware, device, input data, runtime |
| 2 | 기본 filesystem | F2FS 또는 ext4 중 한 가지 변경 | 동일 partition 크기, 동일 free space, 동일 workload |
| 3 | 작은 sync write 방식 | batch 가능 telemetry만 batch 처리 | 핵심 event의 fsync·복구 요구는 동일 |
| 4 | 초기 실행 | repeated sustained 실행 | warm cache와 SLC cache 영향을 분리해 기록 |

최적화 전후에 여러 옵션을 동시에 바꾸면 개선·악화 원인을 구분할 수 없다. 각 조건은 최소 3회 반복하고 평균뿐 아니라 중앙값과 최악 지연을 기록한다.

### 6.2 fio 워크로드 예시

다음은 mount된 시험 디렉터리에서만 수행한다. 128 MiB는 예시이므로 장치 용량과 수명을 고려해 조절한다.

~~~bash
test_dir=/mnt/data/perf-lab
sudo mkdir -p "$test_dir"

# 순차 write: 대형 log 또는 image 생성과 유사한 패턴
sudo fio --name=seq-write \
  --directory="$test_dir" --size=128M \
  --rw=write --bs=1M --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting

# 작은 동기 random write: 설정 DB·작은 event log와 유사한 패턴
sudo fio --name=small-sync-write \
  --directory="$test_dir" --size=128M \
  --rw=randwrite --bs=4k --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting
~~~

별도 터미널에서 다음을 동시에 기록한다.

~~~bash
iostat -xz 1
vmstat 1
pidstat -dru 1
cat /proc/pressure/io
dmesg -Tw
~~~

캐시의 영향을 알고 싶다면 buffered I/O와 direct I/O workload를 별도 시험한다. 운영 중인 시스템에서 단지 benchmark를 위해 page cache를 강제로 비우는 방식은 서비스에 영향을 줄 수 있으므로 피한다.

### 6.3 결과 기록표

| 항목 | 기준 구성 | 최적화 구성 | 판정 |
|---|---:|---:|---|
| CPU user/system/iowait | 실습 후 기입 | 실습 후 기입 | CPU 병목이 이전되거나 악화되지 않았는가 |
| MemAvailable, swap, memory PSI | 실습 후 기입 | 실습 후 기입 | reclaim·swap pressure가 증가하지 않았는가 |
| read/write BW, IOPS | 실습 후 기입 | 실습 후 기입 | workload 목적에 맞게 개선됐는가 |
| await, aqu-sz, p95/p99 latency | 실습 후 기입 | 실습 후 기입 | 평균 향상 때문에 tail latency가 악화되지 않았는가 |
| filesystem free space/inode | 실습 후 기입 | 실습 후 기입 | capacity와 inode 여유가 충분한가 |
| dmesg I/O·filesystem error | 실습 후 기입 | 실습 후 기입 | timeout, reset, I/O error가 없는가 |
| 파일 SHA-256과 재마운트 결과 | 실습 후 기입 | 실습 후 기입 | data integrity가 유지되는가 |
| eMMC EXT_CSD 또는 vendor telemetry | 실습 후 기입 | 실습 후 기입 | 장기 수명 경고가 없는가 |

### 6.4 결과 해석 예시

| 관찰 결과 | 가능한 해석 | 다음 확인 |
|---|---|---|
| BW는 높지만 p99 write latency가 큼 | FTL/파일시스템 GC, flush, queue burst 가능성 | sustained write, free space, iostat flush·await, F2FS/FTL GC 상태 |
| CPU system 비율이 높고 I/O가 보통 | checksum·암호화·압축·filesystem metadata 처리 가능성 | perf 또는 pidstat, workload의 data size·압축률 |
| memory PSI와 swap이 증가 | page cache/reclaim가 작업을 멈추게 함 | working set, RAM, concurrent job, dirty writeback |
| iostat await는 낮지만 app latency가 큼 | lock, scheduler, network, application queue 가능성 | request tracing, process latency, CPU PSI |
| 최적화 뒤 host write는 감소했지만 중요 로그가 사라짐 | 수명 관점의 개선이 데이터 요구를 위반 | 로그 등급 재정의, 핵심 event의 durable path 분리 |

---

## 7. 결론

파일시스템 성능 최적화는 CPU·메모리·I/O·응용 지연을 함께 관찰하는 분석 과정이다. iostat는 block device의 IOPS, BW, 평균 지연과 queue를 파악하는 유용한 출발점이지만, page cache, application tail latency, FTL 내부 P/E와 GC까지 단독으로 설명하지는 못한다.

Flash 기반 임베디드 장치에서는 작은 random sync write, 무제한 로그, 높은 사용률, FTL GC가 성능과 수명에 모두 불리할 수 있다. 적합한 파일시스템 계층 선택, 데이터 중요도별 쓰기 분리, 충분한 여유 공간, 안정성을 보존하는 mount option, 반복 가능한 전후 측정을 함께 적용해야 한다. 빠른 benchmark 결과보다 무결성·복구·장기 쓰기량·tail latency를 만족하는 구성이 최적화의 성공 기준이다.

## 참고 자료

- Linux Kernel Documentation, [PSI — Pressure Stall Information](https://docs.kernel.org/6.3/accounting/psi.html)
- Linux Kernel Documentation, [I/O statistics fields](https://docs.kernel.org/6.15/admin-guide/iostats.html)
- Linux Kernel Documentation, [Flash-Friendly File System (F2FS)](https://docs.kernel.org/filesystems/f2fs.html)
- Linux Kernel Documentation, [ext4 General Information — Data Mode](https://docs.kernel.org/6.18/admin-guide/ext4.html)
- sysstat, [iostat manual](https://sysstat.github.io/man/iostat.html)
