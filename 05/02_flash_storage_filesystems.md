# Flash 저장 장치에 맞는 파일시스템 선택 기준

## 1. 작성 목적과 범위

이 문서는 Flash 저장장치의 물리적 특성을 바탕으로 파일시스템을 선택하고, Linux에서 Flash를 다루는 계층(MTD, UBI, block device)을 구분하여 설명한다. USB 메모리를 이용한 F2FS 기반의 저장·마운트·성능 측정 실습 절차와, raw NAND/NOR 환경에서 JFFS2·UBIFS를 검토하는 절차를 함께 제시한다.

가장 중요한 전제는 USB 메모리·SD 카드·eMMC·SSD와 SoC에 직접 연결된 raw NAND/NOR Flash가 같은 방식으로 보이지 않는다는 점이다. 전자는 대개 장치 내부 FTL(Flash Translation Layer) 때문에 Linux에 블록 장치로 나타나며, 후자는 MTD 장치로 나타난다. 그러므로 USB 메모리에 JFFS2나 UBIFS를 그대로 포맷하여 시험하는 것은 올바른 방법이 아니다.

---

## 2. Flash 메모리의 기원과 물리 특성

### 2.1 Flash 메모리의 원조 저장장치

Flash 메모리는 전기적으로 지우고 다시 기록할 수 있는 비휘발성 메모리인 **EEPROM(Electrically Erasable Programmable Read-Only Memory)** 계열에서 발전한 저장장치이다. 일반 EEPROM이 비교적 작은 단위의 전기적 삭제를 지향한 것과 달리, Flash는 많은 셀을 블록 단위로 한꺼번에 지워 대용량·저비용 저장에 적합하도록 발전했다.

### 2.2 NAND와 NOR 비교

| 구분 | NOR Flash | NAND Flash |
|---|---|---|
| 접근 특성 | 임의 읽기와 코드 실행(XIP)에 유리 | 페이지 단위 I/O와 고밀도 저장에 유리 |
| 일반 용도 | 부트로더, 소형 펌웨어, 설정 영역 | eMMC, SSD, SD, USB 메모리, 대용량 루트 파일시스템 |
| 관리 이슈 | 용량 대비 비용, 삭제 블록 | ECC, bad block, 페이지 프로그램, 마모 관리가 특히 중요 |
| 대표 선택 | JFFS2 또는 읽기 전용 image | raw NAND면 UBIFS/UBI 또는 JFFS2, 관리형 장치면 F2FS/ext4 |

### 2.3 파일시스템 설계에 영향을 주는 특성

1. **덮어쓰기 전에 삭제가 필요하다.**  
   NAND Flash는 보통 페이지 단위로 읽고 프로그램하지만, 이미 기록한 영역을 다시 쓰려면 해당 페이지가 들어 있는 erase block 전체를 지워야 한다. 따라서 디스크처럼 임의 위치를 계속 덮어쓰는 방식은 쓰기 증폭과 성능 저하를 만든다.

2. **삭제 단위가 크다.**  
   파일의 작은 수정이라도 내부적으로는 큰 erase block의 정리·복사가 동반될 수 있다. 로그 구조 또는 copy-on-write 방식, garbage collection, hot/cold data 분리가 중요한 이유이다.

3. **프로그램/삭제(P/E) 횟수에 한계가 있다.**  
   특정 블록만 반복해서 쓰면 빨리 마모된다. 따라서 wear leveling이 필요하다. raw Flash에서는 UBI나 파일시스템이 이를 고려하고, USB·eMMC·SSD에서는 대체로 장치 내부 FTL이 담당한다.

4. **bad block·ECC·전원 차단을 고려해야 한다.**  
   NAND는 출고 시 bad block이 존재할 수 있고 사용 중에도 불량 블록과 bit error가 늘 수 있다. 컨트롤러 또는 NAND 드라이버의 ECC 처리가 필요하며, 메타데이터 갱신 중 전원이 꺼져도 일관성을 유지할 수 있도록 저널·체크포인트·원자적 갱신 정책을 고려해야 한다.

5. **FTL이 있는 장치와 없는 장치를 구분해야 한다.**  
   FTL은 논리 블록 주소(LBA)를 물리 Flash 위치에 매핑하고 garbage collection, wear leveling, bad-block 회피, ECC 같은 동작을 수행한다. Linux는 이를 보통 /dev/sdX, /dev/mmcblkX 같은 블록 장치로 본다.

---

## 3. Linux의 Flash 저장 계층과 MTD 드라이버

### 3.1 계층 구조

~~~text
[관리형 Flash: USB / SD / eMMC / SSD]
응용 프로그램
      ↓
F2FS, ext4, XFS, Btrfs 등
      ↓
Linux block layer
      ↓
장치 내부 FTL(매핑, GC, wear leveling, ECC, bad-block 관리)
      ↓
NAND Flash

[raw NOR/NAND Flash가 SoC에 직접 연결된 경우]
응용 프로그램
      ↓                         ┌──────────────────┐
JFFS2 ─────────────────────────→│ MTD              │→ raw Flash
                                └──────────────────┘
UBIFS → UBI(LEB↔PEB 매핑, wear leveling, I/O 오류 처리) → MTD → raw NAND
~~~

### 3.2 MTD가 필요한 이유

MTD(Memory Technology Device)는 raw Flash, ROM, RAM과 같은 메모리형 저장장치의 특성을 Linux에 제공하는 하위 시스템이다. 일반 블록 장치는 작은 논리 섹터를 독립적으로 읽고 쓸 수 있다고 가정하지만, raw Flash는 erase block 삭제, 페이지 프로그램, OOB 영역, bad block, ECC처럼 다른 제약을 가진다.

MTD는 상위 계층이 다음 Flash 특성을 인식할 수 있게 한다.

- read·write·erase 연산을 구분한다.
- erase block 크기와 쓰기 단위 같은 지오메트리를 전달한다.
- NAND의 OOB 영역과 bad-block 관련 처리를 지원한다.
- NAND 컨트롤러 드라이버와 ECC 엔진이 오류 정정 정보를 처리할 수 있는 경로를 제공한다.
- MTD 파티션을 만들고 JFFS2, UBI/UBIFS 같은 raw-Flash용 계층에 연결한다.

Linux 커널 소스에서는 주로 drivers/mtd, drivers/mtd/nand, drivers/mtd/ubi, include/linux/mtd에서 관련 구조와 드라이버를 확인할 수 있다. 커널 설정에서는 제품과 버전에 따라 다르지만 일반적으로 CONFIG_MTD, CONFIG_MTD_UBI, CONFIG_JFFS2_FS, CONFIG_UBIFS_FS를 확인한다. FTL 장치의 F2FS는 CONFIG_F2FS_FS를 확인한다.

### 3.3 Flash 기반 저장장치에 펌웨어가 존재하는가?

존재한다. USB 메모리, SSD, eMMC, SD 카드 같은 관리형 Flash 저장장치에는 대체로 컨트롤러 펌웨어가 있으며, 이 펌웨어와 FTL이 논리 주소를 물리 NAND에 매핑하고 마모 평준화·garbage collection·bad-block 회피·ECC 같은 동작을 수행한다. 이 때문에 호스트 OS는 해당 장치를 보통 단순 블록 장치로 사용한다.

반면 보드의 raw NAND/NOR를 SoC가 직접 제어하는 구조에서는 장치 내부 FTL이 없을 수 있다. 이 경우 보드 지원 패키지(BSP)의 NAND 컨트롤러 드라이버, MTD, UBI 및 파일시스템 구성의 책임이 훨씬 커진다.

---

## 4. 파일시스템별 특징과 적합한 선택

파일시스템을 나열하는 것보다 먼저 장치가 블록 장치인지 raw MTD인지 확인해야 한다. 지원되는 파일시스템은 커널 설정과 배포판 구성에 따라 달라지므로, 아래 표는 임베디드 Linux에서 실무적으로 많이 검토하는 대표 선택지이다.

| 파일시스템/계층 | 대상 장치 | 특징 | 적합한 경우 | 주의점 |
|---|---|---|---|---|
| **JFFS2** | raw NOR, 소·중간 용량 raw NAND의 MTD 파티션 | 로그 구조·압축·wear leveling을 고려하는 raw-Flash 파일시스템 | 작은 설정 영역, 비교적 작은 raw Flash | 매체 전체를 스캔하는 특성 때문에 용량이 커질수록 mount 시간·메모리 비용이 불리할 수 있다. USB 블록 장치에 직접 사용하지 않는다. |
| **UBI + UBIFS** | 대용량 raw NAND MTD | UBI가 물리 erase block을 논리 erase block으로 매핑하고 wear leveling·I/O 오류 처리를 담당, UBIFS는 on-media index·journal·압축을 사용 | raw NAND 기반의 쓰기 가능한 루트 파일시스템·데이터 파티션 | 먼저 UBI volume을 구성해야 하며 NAND 지오메트리를 정확히 사용해야 한다. |
| **F2FS** | FTL이 있는 NAND 블록 장치: eMMC, SD, USB, SSD | NAND Flash에 맞춘 로그 구조 설계, active log·segment cleaning·hot/cold data 분리를 사용 | 빈번한 쓰기·삭제가 있는 eMMC/SD/USB 기반 데이터 파티션 | FTL과 파일시스템의 GC가 겹칠 수 있으므로 실제 워크로드로 검증한다. raw NAND용 MTD 파일시스템이 아니다. |
| **ext4** | FTL이 있는 블록 장치 | 저널링·도구·운영 경험이 풍부한 범용 파일시스템 | 이식성, 복구 절차, 기존 운영 표준을 중시하는 관리형 Flash 장치 | Flash 물리 관리는 FTL에 맡기며 마운트 옵션을 무분별하게 완화해서는 안 된다. |
| **SquashFS 등 읽기 전용 image** | raw Flash 또는 블록 장치의 읽기 전용 펌웨어 파티션 | 압축된 읽기 전용 루트 파일시스템 | 변경되지 않는 펌웨어/루트 파일시스템, 공간 절감·무결성 중시 | 런타임 쓰기 영역은 별도의 UBIFS/F2FS/ext4 데이터 파티션 또는 overlay 구조로 분리한다. |
| **YAFFS2** | raw NAND | raw NAND를 목표로 한 전통적인 파일시스템 | 해당 BSP가 YAFFS2를 포함하고 유지보수 정책이 정해진 경우 | 주 메인라인 커널 구성에 항상 포함되는 선택지는 아니므로 라이선스·BSP 지원·장기 유지보수를 먼저 확인한다. |

### 4.1 JFFS2와 UBIFS의 차이

~~~text
JFFS2 → MTD → raw Flash

UBIFS → UBI → MTD → raw Flash
~~~

- JFFS2는 MTD 위에서 동작하며 매체를 스캔해 파일시스템 상태를 구성하는 특성이 있다. 작은 영역에는 간단하고 유용하지만 매체가 커질수록 mount 지연과 메모리 사용량이 문제가 될 수 있다.
- UBIFS는 UBI volume 위에서 동작한다. UBI는 wear leveling, 논리 erase block(LEB)과 물리 erase block(PEB) 매핑, I/O 오류 처리 등을 담당한다. UBIFS는 on-media index와 write-back 방식을 사용하므로 대용량 raw NAND에서 일반적으로 더 적합하다.

### 4.2 F2FS의 Flash 친화성

F2FS는 SSD, eMMC, SD 카드처럼 장치 내부 FTL이 존재하는 NAND 기반 블록 저장장치를 대상으로 설계되었다. 로그 구조 기반으로 기록을 모으고 활성 로그와 segment cleaning을 통해 작은 무작위 쓰기의 부담을 완화하려 한다. 다만 F2FS가 장치 내부 FTL을 대체하는 것은 아니다. 파일시스템과 FTL 각각의 garbage collection이 성능 변동을 만들 수 있으므로 실제 데이터 크기·동시성·fsync 빈도를 반영해 측정해야 한다.

### 4.3 선택 절차

~~~text
1. 장치가 /dev/sdX·/dev/mmcblkX인가?
   └─ 예: FTL이 있는 block device
       ├─ 잦은 쓰기/삭제, Flash 중심 워크로드 → F2FS 검토
       ├─ 범용성·운영 표준·복구 절차 중시 → ext4 검토
       └─ 변경되지 않는 펌웨어 → 읽기 전용 image + 별도 writable partition

2. 장치가 /proc/mtd에 보이는 raw NOR/NAND인가?
   └─ 예: MTD device
       ├─ 작은 영역 → JFFS2 검토
       ├─ 대용량 raw NAND → UBI + UBIFS 우선 검토
       └─ 읽기 전용 rootfs → 읽기 전용 image, 데이터는 별도 MTD/UBI volume
~~~

선정 시에는 다음 항목을 함께 기록한다.

| 확인 항목 | 선택에 미치는 영향 |
|---|---|
| 저장장치 표시 방식 | /dev/sdX·/dev/mmcblkX면 블록 장치, /proc/mtd면 raw MTD일 가능성이 높다. |
| 읽기 전용/쓰기 가능 여부 | 읽기 전용 펌웨어는 압축 image, 변경 데이터는 별도 쓰기 파티션으로 분리할 수 있다. |
| 용량·erase block·최소 I/O 크기 | raw NAND UBIFS image 및 UBI volume 생성 파라미터의 근거가 된다. |
| 쓰기 빈도와 동기화 요구 | 로그, DB, 센서 수집처럼 fsync가 잦은 경우 실제 지연 시간과 tail latency를 측정한다. |
| 전원 차단·복구 요구 | 저널/체크포인트, 읽기 전용 rootfs, 원자적 업데이트(A/B 파티션) 전략을 검토한다. |
| BSP·커널 지원 | 필요한 MTD·UBI·파일시스템 드라이버와 도구가 제품 커널에 포함되는지 확인한다. |

---

## 5. 실습 A — USB 메모리에서 F2FS와 ext4 비교

### 5.1 실습 원칙

USB 메모리는 내부 컨트롤러와 FTL을 통해 블록 장치로 노출되는 경우가 일반적이다. 따라서 이 실습에서는 **F2FS와 ext4를 비교**한다. JFFS2/UBIFS는 아래 raw MTD 실습에서 별도로 다룬다.

아래 명령은 파티션을 포맷하므로 반드시 백업이 끝난 **전용 실습 USB**만 사용한다. /dev/sdX1, /dev/sdX2는 실제 장치명이 아니라 예시이며 시스템 디스크에는 절대 적용하지 않는다.

### 5.2 장치 확인 및 포맷

~~~bash
# 모델, 크기, 파일시스템을 확인하여 전용 USB의 파티션만 식별한다.
lsblk -o NAME,MODEL,SIZE,TRAN,FSTYPE,LABEL,MOUNTPOINTS

# 예시: 같은 USB의 서로 다른 실습 파티션을 F2FS와 ext4로 준비한다.
sudo mkfs.f2fs -l FLASH_F2FS /dev/sdX1
sudo mkfs.ext4 -L FLASH_EXT4 /dev/sdX2

sudo mkdir -p /mnt/flash-f2fs /mnt/flash-ext4

# 외부 매체의 일반적인 보안 마운트 예시이다.
# 이 파티션에서 실행 파일을 실행해야 한다면 noexec은 요구사항에 맞게 제외한다.
sudo mount -t f2fs -o rw,nosuid,nodev,noexec,background_gc=on /dev/sdX1 /mnt/flash-f2fs
sudo mount -t ext4 -o rw,nosuid,nodev,noexec /dev/sdX2 /mnt/flash-ext4

findmnt /mnt/flash-f2fs /mnt/flash-ext4
df -hT /mnt/flash-f2fs /mnt/flash-ext4
~~~

background_gc=on은 F2FS의 background garbage collection을 사용하는 예이다. 반면 쓰기 순서를 보장하는 장치 flush/barrier를 단지 성능 때문에 해제하거나, 지속성을 바꾸는 옵션을 무조건 적용해서는 안 된다. 데이터 중요도와 전원 보호 설계를 먼저 확인한다.

### 5.3 파일 생성·읽기·삭제 기능 확인

~~~bash
for mount_dir in /mnt/flash-f2fs /mnt/flash-ext4; do
  mkdir -p "$mount_dir"/course5
  printf 'Flash filesystem practice\n' > "$mount_dir"/course5/note.txt
  cp /etc/hosts "$mount_dir"/course5/hosts-copy.txt
  sync
  sha256sum "$mount_dir"/course5/hosts-copy.txt
  cat "$mount_dir"/course5/note.txt
  rm "$mount_dir"/course5/note.txt
  sync
done
~~~

### 5.4 대용량 복사와 빈번한 쓰기·삭제 측정

동일한 USB·동일한 여유 공간·가능한 한 비슷한 온도 조건에서 F2FS와 ext4를 각각 시험한다. 파일 캐시, USB 컨트롤러의 SLC cache, FTL garbage collection 때문에 한 번의 결과만으로 결론을 내리지 않는다. 각 작업을 3회 이상 반복하고 중앙값과 최악값을 함께 기록한다.

~~~bash
# fio가 설치된 환경에서 파일시스템 경로를 대상으로 실행한다.
# F2FS와 ext4에 같은 명령을 각각 적용한다.
sudo fio --name=seqwrite \
  --directory=/mnt/flash-f2fs/course5 \
  --size=256M --rw=write --bs=1M --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting

sudo fio --name=randwrite \
  --directory=/mnt/flash-f2fs/course5 \
  --size=128M --rw=randwrite --bs=4k --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting

# 불필요한 마모를 만들지 않도록 create/delete 반복 수를 제한한다.
for number in $(seq 1 100); do
  dd if=/dev/zero of=/mnt/flash-f2fs/course5/tmp-"$number".bin bs=4k count=1 conv=fsync status=none
  rm -f /mnt/flash-f2fs/course5/tmp-"$number".bin
done
sync
~~~

대상 경로만 /mnt/flash-ext4/course5로 바꾸어 동일하게 실행한다. 벤치마크 중에는 별도 터미널에서 다음을 관찰한다.

~~~bash
watch -n 1 'iostat -dx 1 1; echo; df -hT /mnt/flash-f2fs /mnt/flash-ext4'

# 커널이 보고한 I/O, USB, 파일시스템 오류를 확인한다.
dmesg -T | tail -n 100
~~~

### 5.5 결과 기록 양식

| 항목 | F2FS | ext4 | 해석 |
|---|---:|---:|---|
| 256 MiB 순차 쓰기 BW | 실습 후 기입 | 실습 후 기입 | 초기 구간과 반복 구간을 분리해 기록 |
| 4 KiB random write IOPS/지연시간 | 실습 후 기입 | 실습 후 기입 | 평균뿐 아니라 최대 지연시간도 기록 |
| 100회 create/delete 시간 | 실습 후 기입 | 실습 후 기입 | metadata churn 처리 비교 |
| dmesg 오류/경고 | 실습 후 기입 | 실습 후 기입 | USB reset, I/O error, filesystem warning 확인 |
| 마운트/언마운트 후 파일 무결성 | 실습 후 기입 | 실습 후 기입 | sha256sum 재확인 |

### 5.6 안정성 평가 방법

실습 중 USB를 갑자기 뽑아 전원 차단을 재현하는 것은 파일시스템 손상과 데이터 유실을 일으킬 수 있으므로 일반 USB 실습에서는 하지 않는다. 대신 다음을 수행한다.

1. 각 쓰기 작업 뒤 sync를 호출하고 정상적으로 umount한다.
2. 다시 마운트해 파일 목록·크기·SHA-256 해시를 확인한다.
3. dmesg에서 I/O error, reset, filesystem warning을 확인한다.
4. 실제 제품의 전원 차단 내성이 필요하면 별도 전원 제어 장비와 폐기 가능한 시험 매체, 사전 정의된 복구 기준을 갖춘 검증 환경에서만 수행한다.

---

## 6. 실습 B — raw NAND/NOR에서 JFFS2와 UBIFS 검토

이 절은 실제 MTD 장치 또는 NAND 에뮬레이터가 있는 보드에서만 적용한다. USB 메모리에는 적용하지 않는다. erase·format·attach 작업은 대상 파티션의 모든 데이터를 지우므로 제품 부트 영역이나 유일한 복구 image에 실행해서는 안 된다.

### 6.1 MTD/UBI 정보 확인

~~~bash
cat /proc/mtd
sudo mtdinfo /dev/mtdX
sudo ubinfo -a

# 파일시스템 지원 여부 확인 예시
grep -E 'jffs2|ubifs|f2fs' /proc/filesystems
~~~

mtdinfo에서 확인한 최소 I/O 크기, erase block 크기, 전체 용량, bad block 관련 정보는 UBIFS image와 UBI volume 구성의 입력값이다. 임의의 숫자를 복사해 사용하지 않는다.

### 6.2 JFFS2 image 생성 예시

~~~bash
# <eraseblock-size>는 대상 Flash의 mtdinfo 결과로 대체한다.
# -n은 NAND에 clean marker를 쓰지 않는 image를 만들 때 쓰는 선택지이며,
# 실제 부트로더/Flash 유형과 BSP 절차를 먼저 확인해야 한다.
mkfs.jffs2 -r rootfs-dir -o rootfs.jffs2 \
  -e <eraseblock-size> -n
~~~

JFFS2 image를 Flash에 기록하는 구체 명령은 보드의 Flash 종류(NOR/NAND), 부트로더, ECC/OOB 방식에 의존한다. 따라서 제품 BSP의 flash_erase, nandwrite 또는 부트로더 업데이트 절차를 우선하며, 이 문서의 예시는 대상 지오메트리와 검증된 복구 경로가 확보된 뒤에만 사용한다.

### 6.3 UBIFS/UBI 구성 개념

~~~text
raw NAND MTD partition
   ↓
UBI attach / volume management
   - bad-block 회피
   - wear leveling
   - PEB를 LEB로 매핑
   ↓
UBIFS volume
   - journal, index, compression
   ↓
mount -t ubifs ubi0:rootfs
~~~

UBIFS image는 최소 I/O 단위, LEB 크기, 최대 LEB 수를 대상 장치에 맞추어 mkfs.ubifs로 만든다. 그다음 UBI 설정 파일을 이용해 ubinize로 UBI image를 구성하거나, 현장 장치의 검증된 절차에 따라 UBI partition을 초기화하고 volume을 생성한다.

~~~bash
# 모든 <...> 값은 mtdinfo와 제품 BSP에서 확인한 실제 값으로만 대체한다.
mkfs.ubifs -r rootfs-dir -o root.ubifs \
  -m <minimum-io-size> -e <logical-eraseblock-size> \
  -c <maximum-leb-count>

# UBI volume이 이미 준비된 경우의 mount 예시
sudo mount -t ubifs ubi0:rootfs /mnt/rootfs
~~~

UBIFS는 UBI volume 위에서만 동작한다. 즉, mount -t ubifs /dev/mtdX 처럼 raw MTD를 직접 UBIFS로 마운트하는 것은 올바른 계층 구성이 아니다.

---

## 7. 파일시스템별 최종 선정 예시

| 제품 시나리오 | 권장 구성 | 선정 근거 |
|---|---|---|
| 16 MiB NOR의 부트 관련 설정과 작은 쓰기 영역 | MTD + JFFS2 또는 읽기 전용 image + 별도 작은 데이터 영역 | 단순한 raw Flash 구성에 맞고 작은 용량의 설정 데이터를 다루기 쉽다. |
| 수백 MiB 이상 raw NAND의 쓰기 가능한 Linux rootfs | MTD + UBI + UBIFS | UBI가 raw NAND의 wear leveling·bad-block/I/O 오류 처리를 맡고 UBIFS가 대용량 mount 성능과 파일시스템 기능을 제공한다. |
| eMMC 기반 차량 ECU의 로그·설정 데이터 | F2FS 또는 운영 표준 ext4 | 장치 내부 FTL이 물리 Flash를 관리한다. 쓰기/삭제가 매우 잦다면 F2FS를 실제 워크로드로 비교하고, 복구·호환성 우선이면 ext4를 검토한다. |
| 변경되지 않는 firmware rootfs와 별도 가변 데이터 | 읽기 전용 compressed rootfs + F2FS/ext4 또는 UBIFS 데이터 파티션 | 시스템 image를 보호하고 가변 데이터의 마모·복구 정책을 분리할 수 있다. |
| USB 기반 개발·데모 환경 | F2FS/ext4 | USB는 대개 FTL 블록 장치이므로 MTD 파일시스템이 아니라 블록 파일시스템을 사용한다. |

---

## 8. 결론

Flash용 파일시스템 선택의 출발점은 “Flash인가?”가 아니라 **Linux에 block device로 보이는 관리형 Flash인가, raw MTD Flash인가?**이다.

- raw NOR/NAND는 erase block, bad block, ECC, wear leveling을 고려해야 하므로 MTD를 사용하며, 작은 영역은 JFFS2, 대용량 raw NAND는 UBI 위의 UBIFS를 우선 검토한다.
- USB/eMMC/SD/SSD처럼 FTL이 내장된 장치는 블록 장치로 다루며, F2FS와 ext4 같은 블록 파일시스템을 워크로드 기준으로 비교한다.
- 파일시스템 마운트 옵션으로 내구성과 전원 차단 안전성을 임의로 희생하지 말고, 쓰기량·복구 요구·BSP 지원·실측 성능을 함께 평가해야 한다.

## 참고 자료

- Linux Kernel Documentation, [Flash-Friendly File System (F2FS)](https://docs.kernel.org/filesystems/f2fs.html)
- Linux Kernel Documentation, [UBIFS — UBI File System](https://docs.kernel.org/filesystems/ubifs.html)
- Linux Kernel Documentation, [UBIFS authentication design](https://docs.kernel.org/6.2/filesystems/ubifs-authentication.html) — MTD → UBI → UBIFS 계층과 UBI의 역할
- Linux Kernel Documentation, [MTD NAND driver programming interface](https://docs.kernel.org/4.20/driver-api/mtdnand.html)
- Linux Kernel Documentation, [JFFS2](https://docs.kernel.org/filesystems/jffs2.html)
