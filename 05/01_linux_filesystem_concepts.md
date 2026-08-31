# Linux 파일시스템의 기본 개념과 관리

> 범위: 파일 추상화, VFS, ext4·XFS·Btrfs 비교, USB 파티션·포맷·마운트·파일 관리·복구 실습  
> 실습 대상: 백업해도 되는 전용 USB 또는 가상 디스크. 운영체제 디스크에는 적용하지 않는다.  
> 주의: 이 문서는 실습 절차와 검증표를 제공하며, 실제 USB에서 실행·복구가 완료됐다고 주장하지 않는다.

## 1. 파일시스템의 의미와 Linux에서의 역할

파일시스템은 블록 장치의 저장 공간을 파일·디렉터리·권한·이름·메타데이터로 조직하고, 프로그램이 경로 이름을 사용해 데이터를 안전하고 일관되게 읽고 쓰도록 하는 계층이다. Linux의 VFS(Virtual File System)는 ext4, XFS, Btrfs, tmpfs, NFS 등 서로 다른 파일시스템을 공통 시스템 호출(open, read, write, close, stat 등)로 다루게 한다.

~~~text
프로그램
  │  open("/data/report.txt"), read(), write()
  ▼
VFS: 경로 탐색·권한 검사·파일 객체·캐시
  ▼
ext4 / XFS / Btrfs / tmpfs / NFS 드라이버
  ▼
블록 계층 → SSD, eMMC, SD 카드, USB, 네트워크 저장소
~~~

### 1.1 파일 추상화

파일은 “이름이 있는 바이트 배열”만이 아니라 데이터, 크기, 소유자, 권한, 시간 정보, 확장 속성, 위치 정보 등을 묶는 추상화다. 프로그램은 저장장치의 물리 섹터 위치를 알 필요 없이 파일 디스크립터와 경로를 통해 데이터를 다룬다. 이 추상화 덕분에 같은 read/write API로 로컬 디스크, RAM 기반 tmpfs, 네트워크 파일시스템을 사용할 수 있다.

### 1.2 “유닉스에서는 모든 것이 파일이다”의 의미

이 표현은 다양한 자원을 파일 또는 파일과 유사한 인터페이스로 노출해 공통 도구와 권한 모델을 적용한다는 뜻이다. 예를 들어 일반 파일, 디렉터리, 문자 장치(/dev/tty), 블록 장치(/dev/sdX), 파이프, 소켓, procfs(/proc), sysfs(/sys)는 경로 또는 파일 디스크립터로 접근할 수 있다.

단, 문자 그대로 모든 대상이 디스크에 저장된 일반 파일이라는 뜻은 아니다. /proc과 /sys는 커널 상태를 동적으로 보여 주는 의사 파일시스템이고, 소켓·파이프는 데이터 스트림이며, 일부 작업은 ioctl·netlink처럼 read/write만으로 충분하지 않은 인터페이스를 사용한다.

### 1.3 파일시스템이 중요한 이유

- **영속성**: 전원 종료 뒤에도 프로그램·설정·로그·사용자 데이터를 유지한다.
- **격리와 보안**: UID/GID, mode bit, ACL, 확장 속성, mount option으로 접근을 제어한다.
- **일관성**: 저널·copy-on-write·검사합 등의 설계가 비정상 종료·데이터 손상 위험을 줄인다.
- **성능**: 페이지 캐시, readahead, 쓰기 지연, 블록 할당, 디렉터리 인덱싱이 I/O 지연과 처리량에 영향을 준다.
- **운영성**: mount, quota, snapshot, backup, fsck/repair, 모니터링으로 시스템을 유지한다.

## 2. 파일시스템의 구조와 데이터 관리

### 2.1 경로·mount·VFS

Linux에는 C:나 D:처럼 드라이브 문자마다 독립된 최상위가 없다. 하나의 디렉터리 트리 / 아래에 파일시스템을 mount point로 붙인다. 예를 들어 /USB_1ST에 ext4 USB 파티션을 mount하면 /USB_1ST 아래 경로는 그 파티션의 루트에서 탐색된다.

~~~text
/
├── home/           ── root filesystem
├── proc/           ── procfs
├── sys/            ── sysfs
├── run/            ── tmpfs가 흔함
├── USB_1ST/        ── ext4 USB 파티션 mount point
└── USB_2ND/        ── XFS USB 파티션 mount point
~~~

mount는 장치·파일시스템·디렉터리를 연결하지만, 이미 mount point 디렉터리에 있던 파일을 삭제하지는 않는다. 다만 mount된 동안 가려져 보이지 않을 뿐이다. 따라서 mount 전후에 findmnt와 df -hT로 실제 연결 상태를 확인한다.

### 2.2 inode, 디렉터리, 데이터 블록

전통적인 Unix 계열 파일시스템에서는 inode가 파일의 소유자, 권한, 크기, 시간, 데이터 블록/extent 위치, 확장 속성 같은 메타데이터를 가진다. 디렉터리는 파일 이름을 inode 번호에 매핑하는 특수 파일이다. 하나의 inode를 여러 이름이 참조하면 hard link가 된다.

ext4의 경우 파일시스템은 block group으로 나뉘며, 각 그룹에는 superblock 관련 정보, block/inode bitmap, inode table, 데이터 블록 등이 배치된다. 파일과 inode를 같은 block group 근처에 두려는 할당 정책은 탐색 비용과 단편화를 줄이는 데 도움이 된다.

### 2.3 캐시·저널·동기화

쓰기 요청은 대개 먼저 페이지 캐시에 반영되고 나중에 저장장치로 flush된다. sync 또는 fsync()는 내구성 경계를 더 명확히 하지만 I/O 지연이 늘 수 있다. ext4 저널은 시스템 충돌 중 메타데이터 갱신이 중간에 멈춰 파일시스템 구조가 불일치하는 위험을 줄인다. 그러나 기본 저널 정책은 모든 파일 데이터의 최신 상태까지 보장하는 백업 기능이 아니다.

## 3. 주요 Linux 파일시스템 비교

| 파일시스템 | 핵심 특성 | 장점 | 고려사항·적합한 상황 |
|---|---|---|---|
| ext4 | 저널링, inode·extent·block group 기반의 범용 Linux 파일시스템 | 성숙한 도구·호환성, 일반 서버·PC·임베디드 rootfs에 폭넓게 사용 | snapshot/내장 RAID가 핵심 요구면 별도 계층 또는 다른 FS 검토 |
| XFS | 저널링, allocation group 기반의 확장성 있는 파일시스템 | 큰 파일·병렬 I/O·대용량 파일시스템에 적합한 경우가 많음 | xfs_repair는 구조 손상 복구 도구이며 삭제 파일 복구 도구가 아님 |
| Btrfs | copy-on-write, 데이터·메타데이터 검사합, subvolume, snapshot, send/receive | snapshot·압축·reflink·통합 볼륨 관리·일부 RAID profile | free space·metadata 관리와 운영 도구 숙련이 필요하며 snapshot 자체는 별도 백업이 아님 |
| F2FS | 플래시 저장장치 특성을 고려한 로그 구조 계열 파일시스템 | eMMC/SD/flash 환경에서 고려할 선택지 | 보드·커널·배포판 지원과 실제 workload로 측정 필요 |
| tmpfs | RAM과 swap을 사용하는 메모리 기반 파일시스템 | 매우 빠른 임시 데이터, /run 등 | 재부팅 뒤 데이터가 남지 않으며 RAM 압박을 유발할 수 있음 |
| vfat/exFAT | 다양한 OS와 이동식 미디어 호환성 중심 | Windows/macOS와 USB 교환에 편리 | Unix 권한·소유자·심볼릭 링크 등 POSIX 기능이 제한적 |

### 3.1 ext4

ext4는 block group, inode table, bitmap, extent, JBD2 저널로 구성되는 범용 파일시스템이다. 디렉터리는 이름을 inode에 매핑하며 inode에는 파일 메타데이터와 데이터 위치 정보가 있다. 저널은 crash 중 메타데이터 갱신의 원자성을 돕지만, “저널이 있으니 삭제한 파일은 복구된다”는 뜻은 아니다.

### 3.2 XFS

XFS는 확장성·병렬 작업 부하를 고려한 설계를 갖고, 대용량 파일·높은 I/O 병렬성이 중요한 환경에서 흔히 선택된다. 일상적인 파일 삭제는 정상적인 unlink 작업이지 구조 손상이 아니다. 따라서 xfs_repair는 손상된 XFS 메타데이터를 검사·수정하는 도구이고, rm으로 삭제한 일반 파일을 되살리는 보장된 undelete 도구가 아니다.

### 3.3 Btrfs

Btrfs는 copy-on-write 방식, data·metadata checksum, subvolume과 snapshot을 제공한다. snapshot은 파일 전체를 즉시 복사하지 않고 변경 전 extent를 공유하므로 빠르게 과거 상태를 보존할 수 있다. 하지만 같은 저장장치의 snapshot과 원본은 물리 손상·잘못된 dd·장치 분실에 함께 영향을 받을 수 있으므로, snapshot은 외부 또는 별도 매체 backup의 대체물이 아니다.

## 4. 파일시스템 선택과 성능 관리

파일시스템은 “가장 빠른 것” 하나를 고르는 문제가 아니다. 데이터 크기·파일 수·동시 접근·전력 장애·저장 매체·복구 목표·운영 역량을 기준으로 선택한다.

| 요구사항 | 우선 검토 | 판단 기준 |
|---|---|---|
| 범용 Linux rootfs·일반 데이터 | ext4 | 도구 지원, 저널링, 안정성, 배포판 기본값 |
| 큰 파일·병렬 I/O | XFS | 실제 파일 크기·동시 스트림·복구·운영 정책 |
| 빠른 rollback·snapshot·전송 | Btrfs | snapshot/backup 정책, free space, checksum·RAID profile 이해 |
| 이동식 USB의 타 OS 교환 | exFAT/vfat | 호환성 우선, POSIX 권한 기능 제한 수용 |
| eMMC·SD 기반 임베디드 | ext4 또는 F2FS 등 | write pattern, 수명, 전력 차단, BSP·커널 지원 측정 |

성능과 안정성에 영향을 주는 요소는 block/cluster 크기, inode 수, 저널 정책, mount option, 페이지 캐시, 파일 크기 분포, 디렉터리 크기, SSD/eMMC의 쓰기 증폭, 동시 I/O, 여유 공간, 하드웨어 전원 차단 특성이다. mount option을 임의로 바꿔 성능만 높이면 내구성·보안·복구 특성이 달라질 수 있으므로, benchmark와 장애 시나리오를 함께 시험한다.

## 5. USB 실습 전 안전 점검

이 실습의 fdisk, mkfs, repair 명령은 대상 파티션의 데이터를 삭제하거나 수정할 수 있다. 반드시 운영체제 디스크가 아닌 전용 USB 또는 가상 디스크에서만 한다.

1. USB의 모든 데이터를 별도 저장소에 백업한다.
2. USB를 연결한 뒤 모델·크기·전송 방식·마운트 상태를 확인한다.
3. /dev/sdX의 X를 실제 장치명으로 한 번만 치환하고, 이후에는 같은 장치인지 재확인한다.
4. /dev/sda, /dev/nvme0n1, root filesystem, 현재 mount된 파티션은 대상으로 사용하지 않는다.
5. 실습 중인 파티션은 검사·repair·포맷 전에 반드시 unmount한다.

~~~bash
lsblk -o NAME,PATH,TRAN,SIZE,MODEL,SERIAL,FSTYPE,LABEL,MOUNTPOINTS
findmnt -no SOURCE /
sudo fdisk -l
~~~

아래 문서에서 /dev/sdX, /dev/sdX1, /dev/sdX2는 **확인 완료한 전용 USB의 예시 표기**다. 복사 후 무심코 실행하지 않는다. 더 안전한 대안은 VM의 빈 가상 디스크를 붙여 같은 절차를 수행하는 것이다.

## 6. 실습 1 — 두 파티션 생성과 포맷

### 6.1 기존 mount 해제와 파티션 테이블 작성

먼저 대상 USB의 기존 파티션이 mount되어 있으면 해제한다. 다음 fdisk 예시는 GPT를 새로 만들고 첫 파티션을 1 GiB, 두 번째 파티션을 나머지 공간으로 만드는 예다. w를 누르는 순간 파티션 테이블이 기록된다.

~~~bash
sudo umount /dev/sdX1 2>/dev/null || true
sudo umount /dev/sdX2 2>/dev/null || true
sudo fdisk /dev/sdX
~~~

fdisk 안에서 수행할 입력 순서:

~~~text
p                 # 현재 대상과 크기를 마지막으로 확인
g                 # 새 GPT 파티션 테이블 생성: 기존 파티션 정보는 w 시점에 교체됨
n                 # 파티션 1 생성
<Enter>           # 파티션 번호 기본값 1
<Enter>           # 시작 섹터 기본값
+1G               # 크기 1 GiB
n                 # 파티션 2 생성
<Enter>           # 파티션 번호 기본값 2
<Enter>           # 시작 섹터 기본값
<Enter>           # 나머지 공간
p                 # /dev/sdX1, /dev/sdX2와 크기 재확인
w                 # 정확할 때만 실제 기록
~~~

기록 뒤 커널이 새 테이블을 인식했는지 확인한다.

~~~bash
sudo partprobe /dev/sdX
sudo udevadm settle
lsblk -o NAME,PATH,SIZE,FSTYPE,LABEL,MOUNTPOINTS /dev/sdX
~~~

### 6.2 Ext4와 XFS 포맷

포맷 명령은 해당 파티션의 데이터를 지운다. 파티션 번호와 파일시스템이 반대가 아닌지 다시 확인한 뒤에만 실행한다.

~~~bash
sudo mkfs.ext4 -L USB_1ST /dev/sdX1
sudo mkfs.xfs -f -L USB_2ND /dev/sdX2
sudo blkid /dev/sdX1 /dev/sdX2
lsblk -f /dev/sdX
~~~

여기서 XFS의 -f는 기존 시그니처가 있더라도 새 파일시스템 생성을 강제한다. 비어 있는 새 파티션이 아닌데 이 명령을 실행하면 데이터가 사라질 수 있으므로, 위의 장치 확인 단계를 건너뛰지 않는다.

## 7. 실습 2 — 수동 mount와 파일 관리

### 7.1 /USB_1ST와 /USB_2ND에 mount

이동식 실습 미디어에서는 실행 파일·setuid·device 파일의 사용을 제한하는 nosuid,nodev,noexec 옵션이 안전한 기본값이 될 수 있다. 실행이 필요한 별도 실습이라면 보안 영향을 이해한 뒤 mount option을 조정한다.

~~~bash
sudo install -d -m 0755 /USB_1ST /USB_2ND
sudo mount -t ext4 -o rw,nosuid,nodev,noexec \
  /dev/disk/by-label/USB_1ST /USB_1ST
sudo mount -t xfs -o rw,nosuid,nodev,noexec \
  /dev/disk/by-label/USB_2ND /USB_2ND

findmnt /USB_1ST /USB_2ND
df -hT /USB_1ST /USB_2ND
~~~

label은 실습 전용으로 유일해야 한다. 실제 운영 환경의 /etc/fstab에는 /dev/sdX1 같은 변경 가능한 장치 이름보다 UUID를 사용하며, removable media는 nofail 등 부팅 영향을 고려한다.

### 7.2 생성·복사·수정·이동·삭제

~~~bash
# 생성과 내용 확인
sudo sh -c 'printf "ext4 initial\n" > /USB_1ST/notes.txt'
sudo sh -c 'printf "xfs initial\n" > /USB_2ND/notes.txt'
sudo mkdir /USB_1ST/labdir
sudo cp /USB_1ST/notes.txt /USB_1ST/labdir/copy.txt

# 수정·이동·메타데이터 확인
sudo sh -c 'printf "second line\n" >> /USB_1ST/labdir/copy.txt'
sudo mv /USB_1ST/labdir/copy.txt /USB_2ND/from_ext4.txt
sudo stat /USB_1ST/notes.txt /USB_2ND/from_ext4.txt
sudo sha256sum /USB_1ST/notes.txt /USB_2ND/from_ext4.txt

# 삭제: 다음 복구 실험 전에는 test 파일 이름과 checksum을 기록한다.
sudo rm /USB_2ND/from_ext4.txt
sudo find /USB_1ST /USB_2ND -maxdepth 2 -ls
sync
~~~

권한이 필요한 리다이렉션은 sudo echo ... > file처럼 쓰면 안 된다. 셸의 >가 sudo 이전에 실행되기 때문이다. 위처럼 sudo sh -c 또는 sudo tee를 사용한다.

### 7.3 정상 종료

쓰기 캐시를 반영하고 mount 상태를 해제한 뒤 USB를 분리한다.

~~~bash
sync
sudo umount /USB_1ST
sudo umount /USB_2ND
findmnt /USB_1ST /USB_2ND
~~~

umount가 busy로 실패하면 lsof 또는 fuser로 해당 mount point를 사용 중인 프로세스를 확인하고 정상 종료한다. 강제·lazy unmount는 복구 실습의 첫 선택지가 아니다.

## 8. 실습 3 — 삭제 복구와 파일시스템 복구의 구분

### 8.1 rm은 보통 파일시스템 오류가 아니다

rm은 디렉터리 엔트리의 이름 연결을 끊는 정상적인 파일시스템 작업이다. 따라서 “파일 하나를 rm으로 지웠으니 fsck/xfs_repair를 실행하면 돌아온다”는 설명은 정확하지 않다.

- **구조 복구**: e2fsck, xfs_repair는 superblock, inode, 디렉터리, allocation metadata 같은 파일시스템 구조의 일관성을 검사·수정한다.
- **삭제 파일 복구**: 삭제 뒤 데이터 블록·메타데이터가 재사용되지 않았을 때 일부 forensic/undelete 도구로 시도할 수 있으나 성공이 보장되지 않는다.
- **확실한 복구**: 별도 저장소의 backup, 버전 관리, Btrfs 등의 사전 snapshot, 애플리케이션 레벨 복제에서 복원한다.

특히 SSD/flash의 TRIM/discard, 이후의 쓰기, 저널 동작은 삭제 데이터 복구 가능성을 빠르게 낮춘다. 삭제를 발견하면 해당 파일시스템에 더 쓰지 말고 즉시 unmount한 후 작업용 이미지를 만든다.

### 8.2 Ext4 삭제 파일 복구 실험의 안전한 순서

1. 실습용 파일을 만들고 이름·SHA-256·시간을 기록한다.
2. rm 직후 해당 파티션에 추가 파일을 쓰지 않고 unmount한다.
3. 원본을 수정하지 않기 위해 충분한 공간의 다른 저장소에 block image를 만든다.
4. image에 대해 read-only 검사와 복구 시도를 수행한다.

~~~bash
# /dev/sdX1은 이미 unmount되어 있어야 하며, 출력 경로는 다른 충분한 저장소여야 한다.
sudo dd if=/dev/sdX1 of=/safe-path/USB_1ST.ext4.img \
  bs=4M conv=noerror,sync status=progress
sha256sum /safe-path/USB_1ST.ext4.img

# 구조 검사만 수행: -n은 수정하지 않는다.
sudo e2fsck -fn /safe-path/USB_1ST.ext4.img

# 설치된 경우에만 image를 대상으로 복구를 시도한다. 성공은 보장되지 않는다.
sudo extundelete --restore-file recovery-demo.txt \
  --output-dir /safe-path/recovered /safe-path/USB_1ST.ext4.img
~~~

extundelete는 모든 Ext4 기능·삭제 시점·덮어쓰기 상황에서 성공을 보장하지 않으며 배포판에 없을 수 있다. 이 명령의 목적은 “복구 시도와 한계를 기록”하는 것이지 원본 USB에 대한 성공을 꾸며 내는 것이 아니다. 실제 중요한 데이터는 먼저 전문 복구 절차와 읽기 전용 원본 보존을 우선한다.

### 8.3 XFS의 검사·복구 한계

XFS에서도 삭제 뒤에는 즉시 unmount하고 image를 먼저 보존한다. xfs_repair -n은 구조 검사만 하며 삭제한 파일을 undelete하지 않는다. XFS에서 확실한 삭제 파일 복구 전략은 사전에 준비한 backup·snapshot·애플리케이션 복제다.

~~~bash
# /dev/sdX2는 unmount 상태에서만 검사한다.
sudo xfs_repair -n /dev/sdX2
~~~

실제 손상이 확인되어 repair가 필요할 때만, 원본 image와 로그를 보존한 뒤 담당자가 e2fsck 또는 xfs_repair의 수정 모드를 판단한다. XFS의 -L 옵션은 로그를 0으로 만들어 복구 가능한 변경을 잃을 수 있으므로, 원인 분석 없이 사용하지 않는다.

## 9. 관리 명령과 운영 점검

| 목적 | 명령 예 | 확인 사항 |
|---|---|---|
| 장치·파티션 식별 | lsblk -f, blkid, fdisk -l | 모델·크기·UUID·label·mount point |
| mount 상태 | findmnt, mount, df -hT | source, type, 옵션, 사용량 |
| inode 사용량 | df -i | 작은 파일이 많을 때 inode 고갈 여부 |
| 파일 메타데이터 | stat, ls -l, getfacl | owner·mode·시간·ACL |
| Ext4 정보 | tune2fs -l /dev/sdX1 | UUID·feature·mount count |
| XFS 정보 | xfs_info /USB_2ND | geometry·block·allocation group 정보 |
| Btrfs 상태 | btrfs filesystem usage, btrfs scrub status | data/metadata space·checksum 오류 |
| 읽기 전용 검사 | e2fsck -fn, xfs_repair -n | 반드시 unmount/이미지 우선 원칙 |

정기 backup은 복구 도구보다 우선한다. 백업은 실제로 다른 저장소에 존재하는지, 복원 가능한지, 권한·메타데이터·암호화 키까지 포함하는지 주기적으로 시험한다.

## 10. 실습 결과 기록과 요구사항 충족

| 검증 항목 | 실제 결과 | 증빙 |
|---|---|---|
| 대상 USB의 모델·크기·장치 경로 검증 | 실습 후 기입 | lsblk, fdisk -l 출력 |
| GPT와 두 파티션 생성 | 실습 후 기입 | fdisk p, lsblk |
| sdX1 Ext4 / sdX2 XFS 포맷 | 실습 후 기입 | blkid, lsblk -f |
| /USB_1ST·/USB_2ND mount | 실습 후 기입 | findmnt, df -hT |
| 생성·복사·수정·이동·삭제 | 실습 후 기입 | find, stat, sha256sum |
| Ext4 read-only 검사와 image 보존 | 실습 후 기입 | e2fsck -fn, image hash |
| XFS read-only 검사와 삭제 복구 한계 이해 | 실습 후 기입 | xfs_repair -n, 분석 기록 |
| 안전한 unmount와 분리 | 실습 후 기입 | findmnt 결과 |

| 문제·평가 요구사항 | 반영 내용 |
|---|---|
| 파일시스템 기본 개념·파일 추상화 | 1장에서 VFS, 파일, “모든 것이 파일”의 의미와 한계 설명 |
| Ext4·XFS·Btrfs 비교 | 3~4장에서 기능·장점·운영상 고려사항 비교 |
| Linux 내 역할과 구조 | 1~2장에서 mount·inode·directory·block·cache·journal 설명 |
| 파티션·포맷·mount·파일 관리 | 5~7장에서 USB 안전 확인부터 명령·검증 순서 제시 |
| 파일시스템 복구 | 8장에서 구조 복구와 삭제 파일 복구를 구분하고 Ext4/XFS 안전 절차·한계 제시 |
| 성능·리소스 고려 | 4장과 9장에서 파일 크기·I/O·cache·mount option·inode·여유 공간·flash 특성 제시 |

## 참고 자료

- [Linux Kernel Documentation — ext4 data structures and algorithms](https://docs.kernel.org/filesystems/ext4/)
- [Linux Kernel Documentation — ext4 journal](https://docs.kernel.org/filesystems/ext4/journal.html)
- [BTRFS Documentation — Introduction](https://btrfs.readthedocs.io/en/stable/Introduction.html)
- [e2fsck(8) manual](https://man7.org/linux/man-pages/man8/e2fsck.8.html)
- [xfs_repair(8) manual](https://www.man7.org/linux/man-pages/man8/xfs_repair.8.html)
