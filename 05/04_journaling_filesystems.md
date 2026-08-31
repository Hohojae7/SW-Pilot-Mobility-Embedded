# 데이터 무결성을 보장하기 위한 저널링 파일시스템 구성 방법

## 1. 목적과 범위

임베디드 Linux에서 파일시스템은 전원 차단, 예기치 않은 재부팅, 저장장치 오류가 있어도 디렉터리·inode·할당 정보 같은 파일시스템 metadata가 모순된 상태로 남지 않도록 해야 한다. 저널링 파일시스템은 변경 사항을 바로 최종 위치에 흩어 기록하지 않고, 먼저 저널에 transaction으로 기록한 뒤 commit 및 checkpoint하는 방식으로 이 문제를 완화한다.

이 문서는 다음을 다룬다.

1. 저널링의 원리와 보장 범위
2. ext3, ext4, XFS, JFS, UBIFS 등 Linux 파일시스템의 특징 비교
3. 제한된 자원을 가진 임베디드 시스템에서의 선택·구성·최적화 기준
4. 전용 loopback image를 이용한 안전한 포맷·마운트·무결성·성능 실습

실습 명령은 시험용 image 또는 전용 파티션에서만 사용한다. 이 문서에는 실제 장치에서 실행하지 않은 성능 결과를 기록하지 않으며, 결과표는 실습 뒤 채우도록 제공한다.

---

## 2. 저널링 파일시스템의 개념과 중요성

### 2.1 저널링이란 무엇인가

저널링은 write-ahead logging 방식으로 파일시스템 변경을 저널 영역에 transaction으로 먼저 기록하고, 해당 transaction의 commit record가 안정적으로 기록된 뒤 최종 metadata 위치에 반영하는 방식이다.

~~~text
파일 생성·rename·권한 변경 등
          ↓
변경된 data와 metadata를 하나의 transaction으로 준비
          ↓
저널(log)에 기록
          ↓
commit record를 기록하고 저장장치 cache flush 확인
          ↓
checkpoint: 최종 파일시스템 위치에 반영
          ↓
기록이 완료된 저널 공간 재사용
~~~

예상치 못한 정지 시에는 다음과 같이 복구한다.

| 종료 시점 | 저널 복구 동작 |
|---|---|
| transaction 기록 중, commit 전 | 불완전 transaction으로 보고 버린다. 해당 변경은 사라질 수 있다. |
| commit record 기록 후 checkpoint 전 | journal replay로 commit된 변경을 재적용한다. |
| checkpoint 완료 후 | 최종 위치의 정상 상태를 사용한다. |

이 때문에 저널은 파일시스템이 metadata 갱신 중간 상태에 멈추는 것을 막고, 일반적으로 긴 전체 검사보다 빠르게 일관성을 회복하게 한다.

### 2.2 저널이 보장하지 않는 것

저널링은 매우 중요하지만 “모든 파일의 최신 내용이 절대 유실되지 않는다”는 뜻은 아니다.

- metadata journal만 사용하는 모드에서는 crash 직전 파일 data가 이전 내용이거나 일부 예상치 못한 내용으로 보일 수 있다.
- 응용 프로그램이 성공 반환 전에 데이터를 영구 저장해야 한다면 적절한 시점에 fsync 또는 fdatasync를 호출해야 한다.
- 파일을 임시 이름으로 저장한 뒤 rename하는 방식은 원자적 교체에 유용하지만, 필요한 경우 파일뿐 아니라 부모 directory의 내구성도 고려해야 한다.
- 컨트롤러 cache, 전원 보호, 저장장치 firmware 오류, 미디어 물리 손상, 응용 프로그램의 잘못된 순서는 파일시스템 저널만으로 해결되지 않는다.

따라서 저널은 **파일시스템 일관성**의 핵심 도구이며, 응용 수준의 **업무 데이터 원자성·내구성**과는 함께 설계해야 한다.

### 2.3 저널의 구성 요소

| 구성 요소 | 역할 |
|---|---|
| transaction | 함께 성공하거나 함께 취소되어야 하는 metadata/data 변경 묶음 |
| journal 또는 log | 최종 위치에 쓰기 전 변경을 순서대로 기록하는 영역 |
| descriptor 및 commit record | 어떤 블록이 transaction에 포함되고, transaction이 완료되었는지 식별 |
| checkpoint | commit된 변경을 최종 파일시스템 위치에 반영하는 과정 |
| recovery 또는 replay | 부팅·마운트 시 commit된 미반영 transaction을 재적용하는 과정 |
| cache flush·write ordering | commit record가 저장장치의 비휘발성 영역에 도달하기 전에 성공으로 보이지 않도록 하는 장치 I/O 순서 제어 |

---

## 3. Linux 저널링 파일시스템 비교

### 3.1 대표 파일시스템

| 파일시스템 | 저널/일관성 방식 | 적합한 환경 | 장점 | 제약 또는 주의점 |
|---|---|---|---|---|
| **ext3** | JBD 기반 journal | 이전 배포판·호환성 유지 | 오래 검증된 전통적 저널링, ext2 계열 호환성 | 신규 설계에서는 ext4에 비해 기능·확장성 측면에서 불리하다. |
| **ext4** | JBD2 journal, transaction, replay | eMMC·SSD·SD·USB 등 block device의 일반 임베디드 Linux | 넓은 도구 지원, metadata checksum 기능, data 모드 선택, 범용성 | mode와 mount option에 따라 성능·쓰기량·crash 시 data 보장이 달라진다. |
| **XFS** | write-ahead metadata log, transaction recovery | 큰 파일, 병렬 I/O, 큰 block device | 높은 확장성, 병렬 처리, metadata logging 및 현대적 무결성 기능 | 작은 저장장치·제한된 RAM에서는 ext4보다 운영 복잡도와 자원 요구를 먼저 검토한다. 기본은 metadata journal이다. |
| **JFS** | metadata journal | 기존 시스템 호환·특정 배포판 | 저널링을 제공하는 Linux 파일시스템 | 새 제품에서는 BSP 지원, 점검 도구, 장기 유지보수 가능성을 사전에 확인한다. |
| **UBI + UBIFS** | UBIFS journal과 on-flash index, UBI wear leveling | raw NAND MTD 장치 | Flash 특성, bad block, power cut, 압축을 고려 | block device용 ext4/XFS 대체가 아니다. UBIFS는 UBI volume 위에서만 동작한다. |
| **Btrfs** | 전통적 journal 대신 copy-on-write transaction·checksum | 충분한 RAM과 용량이 있는 block device | snapshot·checksum·COW 기반 무결성 기능 | 일반적인 “저널링 파일시스템”과 구조가 다르며, 작은 임베디드 장치에서는 자원·운영 요구를 별도 검증한다. |

### 3.2 ext4 data 모드

ext4는 일반적으로 metadata를 저널에 기록하며, data mode에 따라 crash 시 파일 data의 보장 수준과 쓰기량이 달라진다.

| 모드 | 동작 | 무결성·성능 판단 |
|---|---|---|
| data=ordered | 관련 data block을 metadata commit 전에 기록하고 metadata를 journal에 기록한다. 기본 모드이다. | metadata 일관성과 일반적인 data 순서 보장의 균형이 좋다. 임베디드 일반 데이터 파티션의 기본 후보이다. |
| data=journal | data와 metadata를 모두 journal에 먼저 기록한 뒤 최종 위치에 기록한다. | crash 후 data와 metadata의 일관성이 가장 강하지만, 동일 data를 두 번 쓰는 경향 때문에 쓰기량·성능 비용이 크다. |
| data=writeback | metadata만 journal에 기록하며 data와 metadata의 기록 순서를 강하게 보장하지 않는다. | 성능상 유리할 수 있으나 crash 뒤 최근 파일 내용이 오래되었거나 예상 밖의 상태로 보일 수 있다. 무결성 우선 과제의 기본 선택으로 적합하지 않다. |

data=journal은 저널에 data까지 기록한다고 해서 응용 프로그램의 모든 업무 단위가 자동으로 원자화되는 것은 아니다. 중요 레코드의 포맷, checksum, sequence number, fsync 시점은 응용 프로그램이 결정해야 한다.

### 3.3 XFS와 UBIFS의 차이

- XFS는 block device 위에서 write-ahead logging으로 **metadata 변경을 원자적이고 복구 가능하게** 만든다. 고동시성·큰 파일·대형 저장장치에 강점이 있다.
- UBIFS는 raw Flash용 파일시스템으로 UBI volume 위에서 동작한다. UBI가 wear leveling, logical erase block과 physical erase block 매핑, Flash I/O 오류 처리를 담당한다.
- 따라서 eMMC·SD·USB처럼 FTL을 내장한 block device에는 ext4 또는 XFS를 검토하고, SoC에 직접 연결된 raw NAND에는 UBI + UBIFS를 검토한다. USB에 UBIFS를 직접 포맷·mount하는 것은 올바른 계층이 아니다.

---

## 4. 임베디드 시스템의 선택 기준

| 조건 | 우선 검토 | 이유 |
|---|---|---|
| 수백 MiB 이하 eMMC의 rootfs 또는 데이터 파티션, 폭넓은 도구 호환성 필요 | ext4 | 포맷·점검·복구 도구가 널리 제공되고, metadata journal과 data 모드를 명확히 선택할 수 있다. |
| 대용량 block storage, 대형 파일·동시 I/O가 많음 | XFS | 확장성과 병렬 transaction 처리 특성을 활용할 수 있다. |
| raw NAND, 쓰기 가능한 rootfs 또는 데이터 영역 | UBI + UBIFS | raw Flash의 wear leveling·bad block·erase block 제약을 계층적으로 다룬다. |
| 읽기 전용 firmware image와 제한된 가변 설정 | 읽기 전용 rootfs + 별도 ext4/UBIFS data 영역 | 기본 시스템의 쓰기를 줄이고, 변경 데이터와 복구 정책을 분리할 수 있다. |
| 기존 ext3 기반 제품 | ext3 유지 또는 ext4 전환 계획 | 검증된 호환성이 최우선일 수 있으나, 신규 기능·확장성은 ext4를 우선 평가한다. |

선택할 때 파일시스템 이름만 비교하지 말고 아래를 확인한다.

- 저장장치 계층: MTD인지 block device인지
- 데이터 중요도: 유실 가능 telemetry와 절대 유실되면 안 되는 설정·감사·제어 data의 분리
- 용량·RAM·CPU·boot time
- 예상 I/O: 작은 sync write, append log, DB, large sequential write, read-mostly image
- 전원 설계: super-capacitor, UPS, brownout 검출, 비정상 종료 정책
- 제품 BSP의 kernel config, fsck 도구, 장기 보안 업데이트와 운영 절차

---

## 5. 구성 실습 A — 안전한 ext4 loopback 시험 환경

### 5.1 안전 원칙

실제 시스템 파티션을 포맷하지 않고, 일반 파일을 block device처럼 연결하는 loopback image로 시험한다. 아래 명령은 Linux의 전용 실습 환경에서만 실행한다. loop device 변수는 동일 터미널 세션에서 다음 명령까지 유지한다.

~~~bash
lab_root="$HOME/journal-lab"
image_file="$lab_root/ext4-lab.img"
mount_dir=/mnt/journal-lab

mkdir -p "$lab_root"
truncate -s 512M "$image_file"

# 연결된 loop 장치 이름을 확인한다. 이 image 이외의 장치에는 mkfs를 실행하지 않는다.
loopdev=$(sudo losetup --find --show "$image_file")
echo "$loopdev"

sudo mkfs.ext4 -F -L LAB_EXT4 "$loopdev"
sudo mkdir -p "$mount_dir"
sudo mount -t ext4 -o rw,relatime,errors=remount-ro "$loopdev" "$mount_dir"

findmnt "$mount_dir"
sudo tune2fs -l "$loopdev" | grep -E 'Filesystem features|Filesystem state|Journal inode|Block size'
~~~

이 구성에서 errors=remount-ro는 심각한 ext4 오류가 감지된 경우 추가 쓰기를 계속하기보다 read-only 재마운트를 선택하는 보수적 정책이다. relatime은 atime 갱신을 줄이는 절충안이다. atime 의미가 필요한 응용 프로그램인지 확인하지 않고 noatime을 적용해서는 안 된다.

### 5.2 파일 관리와 내구성 확인

~~~bash
sudo mkdir -p /mnt/journal-lab/data

# 파일 생성, 동기 기록, 해시 확인
sudo dd if=/dev/urandom of=/mnt/journal-lab/data/payload.bin \
  bs=1M count=16 conv=fsync status=progress
sudo sha256sum /mnt/journal-lab/data/payload.bin

# 임시 파일을 완성한 뒤 이름을 교체하는 배포 패턴 예시
printf 'version=1\n' | sudo tee /mnt/journal-lab/data/config.new >/dev/null
sync
sudo mv /mnt/journal-lab/data/config.new /mnt/journal-lab/data/config.conf
sync
sudo cat /mnt/journal-lab/data/config.conf
~~~

중요한 응용 프로그램은 자체 파일 descriptor에 대해 fsync 또는 fdatasync를 호출하고, 필요하면 rename 뒤 부모 directory도 동기화해야 한다. 셸의 sync는 전체 시스템을 대상으로 하므로, 제품 코드에서 모든 쓰기마다 sync를 호출하는 방식은 지연 시간과 쓰기량을 크게 늘릴 수 있다.

### 5.3 정상 종료 후 offline 검사

~~~bash
sudo umount /mnt/journal-lab

# -n은 읽기 전용 검사이며 자동 수정하지 않는다.
sudo e2fsck -fn "$loopdev"

# 다시 mount해서 이전 해시와 비교한다.
sudo mount -t ext4 -o rw,relatime,errors=remount-ro "$loopdev" /mnt/journal-lab
sudo sha256sum /mnt/journal-lab/data/payload.bin

# 정리 단계
sudo umount /mnt/journal-lab
sudo losetup -d "$loopdev"
~~~

e2fsck의 실제 repair 옵션은 반드시 unmount된 복제본 또는 복구 절차가 확보된 대상에서만 사용한다. mounted 파일시스템에는 검사 결과도 신뢰할 수 없고, 수정 검사는 특히 위험하다.

---

## 6. 구성 실습 B — ext3·ext4·XFS 비교

동일한 크기의 별도 image를 만들고 각 파일시스템을 한 개씩 구성한다. loop device와 image를 분리해야 비교 대상이 서로 덮어쓰지 않는다.

~~~bash
lab_root="$HOME/journal-lab"
truncate -s 1G "$lab_root/ext3.img"
truncate -s 1G "$lab_root/ext4.img"
truncate -s 1G "$lab_root/xfs.img"

ext3dev=$(sudo losetup --find --show "$lab_root/ext3.img")
ext4dev=$(sudo losetup --find --show "$lab_root/ext4.img")
xfsdev=$(sudo losetup --find --show "$lab_root/xfs.img")

sudo mkfs.ext3 -F -L LAB_EXT3 "$ext3dev"
sudo mkfs.ext4 -F -L LAB_EXT4 "$ext4dev"
sudo mkfs.xfs -f -L LAB_XFS "$xfsdev"

sudo tune2fs -l "$ext3dev" | grep -E 'Filesystem features|Journal inode'
sudo tune2fs -l "$ext4dev" | grep -E 'Filesystem features|Journal inode'
sudo xfs_info "$xfsdev"

sudo losetup -d "$ext3dev"
sudo losetup -d "$ext4dev"
sudo losetup -d "$xfsdev"
~~~

XFS 도구는 배포판에서 xfsprogs 패키지로 제공될 수 있다. 도구가 없다면 임의로 설치하거나 제품 이미지를 변경하지 말고, 실습 환경에서 지원 여부를 먼저 확인한다.

### 6.1 비교 워크로드

동일한 파일시스템 여유 공간과 동일한 시험 시간으로 다음을 비교한다.

| 워크로드 | 측정 대상 | 해석 |
|---|---|---|
| 1 MiB 순차 write | 처리량, CPU, 공간 사용량 | image·미디어 파일 저장과 유사한 경향을 본다. |
| 4 KiB random write + fsync | 평균·p95·p99 지연 시간 | 설정 DB·로그처럼 작은 동기 쓰기의 영향을 본다. |
| create/rename/delete 반복 | operation/s, metadata 지연 | 저널 transaction과 directory metadata 부하를 본다. |
| unclean shutdown 뒤 재부팅 | journal replay, 파일 해시, 오류 로그 | 일관성 복구 능력을 확인한다. |

~~~bash
# mount된 각 시험 디렉터리에 같은 명령을 적용한다.
sudo fio --name=small-sync-write \
  --directory=/mnt/journal-lab/data \
  --size=128M --rw=randwrite --bs=4k --numjobs=1 \
  --fsync=1 --time_based --runtime=60 --group_reporting
~~~

실제 전원 차단 시험은 테스트 전용 VM 또는 복제 가능한 시험 보드에서만 수행한다. 쓰기 워크로드 도중 guest를 비정상 종료한 뒤 다시 부팅하고, journal replay 메시지·파일 해시·offline fsck 결과를 기록한다. 운영 중인 PC, 유일한 rootfs, 사용자 데이터를 가진 장치에서 강제 전원 차단을 시도하지 않는다.

---

## 7. 무결성 우선 최적화 전략

### 7.1 ext4 권장 기준 구성

일반적인 eMMC 기반 임베디드 데이터 파티션의 보수적 시작점은 다음과 같다.

~~~text
파일시스템: ext4
data mode: data=ordered
오류 정책: errors=remount-ro
시간 갱신: relatime
중요 레코드: 응용 프로그램에서 checksum + sequence number + fdatasync/fsync
로그: rate limit, rotation, 중요도 분리
전원 차단: 제품의 허용 유실 시간과 복구 절차를 문서화
~~~

이 설정은 성능을 최대화하는 답이 아니라, 기본적인 metadata 일관성·운영 도구·자원 사용 간 균형을 위한 출발점이다.

### 7.2 선택적으로 검토할 최적화와 trade-off

| 방법 | 기대 효과 | 반드시 평가할 위험 |
|---|---|---|
| data=journal | crash 뒤 file data 일관성을 더 강하게 유지 | data를 journal과 최종 위치에 중복 기록하여 성능·Flash 쓰기량이 증가할 수 있다. |
| commit interval 증가 | journal commit 빈도를 낮춰 write를 줄일 가능성 | 비정상 종료 때 잃을 수 있는 최근 변경의 시간 창이 커진다. |
| noatime 또는 relatime | 읽기만으로 생기는 timestamp metadata write를 줄일 수 있다. | atime 의존 프로그램의 동작이 달라질 수 있다. |
| journal 크기 조정 | burst write, recovery, 공간 사용량을 조절 | 임의로 바꾸면 사용 가능한 공간과 recovery 특성이 달라진다. 실제 workload로 검증한다. |
| read-only rootfs와 writable data 분리 | 변경되지 않는 OS 영역의 write를 제거하고 공격·오류 범위를 줄인다. | update와 rollback, overlay copy-up, data migration 절차가 필요하다. |
| log batching·rotation | 작은 write와 로그 폭주를 줄인다. | batch 내 데이터 유실, 필요한 forensic 로그의 부족 가능성을 평가한다. |
| 쓰기 순서·flush 완화 옵션 | 일부 장치에서 throughput 개선 가능 | 전원 보호 또는 non-volatile cache 보장이 없으면 crash 일관성을 훼손할 수 있다. 기본값을 해제하지 않는다. |

특히 nobarrier, data=writeback, 과도하게 긴 commit interval처럼 durability와 직접 맞바꾸는 설정은 “성능 최적화”만으로 승인하면 안 된다. 전원 보호 수준, 허용 가능한 RPO, 복구 시험 결과를 근거로 승인해야 한다.

### 7.3 Flash 장치에서의 추가 고려

- eMMC·SSD·USB는 장치 내부 FTL이 물리 마모를 관리한다. 저널 data=journal은 무결성을 강화할 수 있지만 physical write amplification을 늘릴 수 있으므로, 수명 요구와 함께 측정한다.
- raw NAND는 block 파일시스템 방식으로 해결하지 않는다. UBI의 wear leveling·I/O 오류 처리와 UBIFS의 journal/recovery 계층을 사용한다.
- 로그·cache·temporary data를 rootfs와 분리하고, 보존 기간·최대 크기·rotation을 명시한다.
- 백업·A/B update·read-only firmware image는 파일시스템 저널과 별개로 시스템 복구 가능성을 높인다.

---

## 8. 성능 및 무결성 결과 기록표

| 항목 | ext3 | ext4 ordered | ext4 journal | XFS | UBIFS(해당 시) |
|---|---:|---:|---:|---:|---:|
| 포맷·마운트 성공 여부 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| 1 MiB 순차 write 처리량 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| 4 KiB fsync p95 지연 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| create/rename/delete 시간 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| unclean reboot 뒤 journal replay | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| SHA-256 파일 무결성 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| kernel 또는 fsck 오류 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |
| 메모리·CPU 사용량 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 |

판정은 가장 빠른 파일시스템을 고르는 방식이 아니라, 다음 순서로 한다.

1. mount·파일 작업·정상 unmount가 정확히 수행되는가
2. 장애 뒤 파일시스템이 일관되게 복구되는가
3. 중요한 data가 제품 RPO와 RTO 요구를 만족하는가
4. 쓰기 지연, CPU, RAM, Flash write량이 장치 제약 안에 들어오는가
5. 선택한 mount option과 응용의 fsync 정책이 문서화되어 있는가

---

## 9. 결론

저널링 파일시스템은 crash 중간에 metadata update가 반쯤 적용된 상태를 방지하고, commit된 transaction을 replay하여 파일시스템 일관성을 회복하는 핵심 기술이다. 다만 저널만으로 업무 데이터의 최신성·원자성·물리 저장장치 오류까지 모두 보장하지는 않는다.

일반적인 block device 기반 임베디드 시스템에서는 ext4의 data=ordered와 보수적 오류 정책을 기본 후보로 삼고, 중요한 data에는 응용 수준의 checksum·sequence number·fsync 정책을 추가하는 구성이 현실적이다. raw NAND 시스템에서는 MTD 위의 UBI + UBIFS를 사용해야 한다. 모든 최적화는 성능 수치뿐 아니라 장애 복구, 파일 해시, fsck 결과, 쓰기량 및 제품의 데이터 보존 요구를 함께 평가해야 한다.

## 참고 자료

- Linux Kernel Documentation, [ext4 Journal (jbd2)](https://docs.kernel.org/6.17/filesystems/ext4/journal.html)
- Linux Kernel Documentation, [ext4 General Information — Data Mode](https://docs.kernel.org/6.18/admin-guide/ext4.html)
- Linux Kernel Documentation, [XFS Logging Design](https://docs.kernel.org/6.1/filesystems/xfs-delayed-logging-design.html)
- Linux Kernel Documentation, [UBIFS — UBI File System](https://docs.kernel.org/filesystems/ubifs.html)
- Linux manual page, [e2fsck(8)](https://man7.org/linux/man-pages/man8/e2fsck.8.html)
