# 파일 입출력 및 파일 시스템 접근 방법과 기법

## 1. 목표와 안전 원칙

파일 입출력은 프로그램이 persistent data를 읽고 쓰는 기본 수단이며, Linux에서는 file descriptor와 파일시스템 경로·권한·mount 구조를 통해 접근한다. 이 문서는 파일 열기와 닫기, read/write, 디렉터리·파일 조작, buffering, path와 permission, removable media mount/umount를 실습 가능한 방식으로 설명한다.

실습 안전 원칙은 다음과 같다.

1. 예제 프로그램은 mkdtemp로 만든 전용 /tmp 작업 디렉터리 안에서만 파일을 생성·이동·삭제한다.
2. 기존 파일은 읽기 전용으로만 사용하거나, 명시적으로 지정한 실습 파일만 수정한다.
3. USB/SD는 먼저 lsblk로 모델·크기·파티션을 확인하고, 포맷 없이 mount/umount만 실습한다.
4. 절대 경로, 상대 경로, symbolic link, 권한, umask를 구분하고 에러 반환을 항상 검사한다.

이 문서는 실제 실행 결과를 만들지 않는다. 제공된 결과표는 실습 후 환경과 함께 채운다.

---

## 2. 파일 입출력의 기본 개념

### 2.1 file descriptor와 stream

| 구분 | low-level 파일 I/O | stdio stream I/O |
|---|---|---|
| 대표 API | open/openat, read, write, close | fopen, fread, fwrite, fclose |
| 식별자 | int file descriptor | FILE pointer |
| buffering | kernel page cache와 파일시스템·block layer | kernel cache에 더해 C library user-space buffer |
| 장점 | flags, partial I/O, poll/epoll, 정확한 제어 | formatted I/O와 buffering 사용이 편리 |
| 주의점 | partial read/write, EINTR, errno를 처리해야 함 | setvbuf는 I/O 전에 설정해야 하며 fclose/fflush 오류도 확인해야 함 |

open 또는 openat는 성공하면 file descriptor를 반환한다. 이 descriptor는 현재 file offset, access mode, status flag와 연결되며, 사용을 마친 뒤 close해야 한다. close를 누락하면 descriptor leak이 생기며 장시간 실행 프로세스는 더 이상 새 파일을 열지 못할 수 있다.

### 2.2 기본 호출과 반환값

| 작업 | API 예 | 성공 시 | 실패 시 |
|---|---|---|---|
| 열기/생성 | open(path, flags, mode) | 0 이상의 file descriptor | -1과 errno |
| 읽기 | read(fd, buffer, count) | 읽은 byte 수, EOF에서는 0 | -1과 errno |
| 쓰기 | write(fd, buffer, count) | 실제 쓴 byte 수 | -1과 errno |
| 위치 이동 | lseek(fd, offset, whence) | 새 file offset | -1과 errno |
| 동기화 | fsync 또는 fdatasync | 0 | -1과 errno |
| 닫기 | close(fd) | 0 | -1과 errno |

read와 write는 요청한 크기보다 작은 byte 수를 반환할 수 있다. 특히 write는 partial write를 처리하기 위해 남은 byte를 반복해서 써야 한다. EINTR은 signal 때문에 작업이 중단된 경우이므로 재시도 여부를 고려한다.

---

## 3. 파일과 디렉터리 조작 API

| 목적 | API/명령 | 설명 |
|---|---|---|
| directory 생성 | mkdir, mkdirat | 새 directory를 만든다. 실제 mode는 umask의 영향을 받는다. |
| file 생성·열기 | open/openat with O_CREAT | O_EXCL을 함께 사용하면 기존 파일을 덮어쓰지 않는 생성이 가능하다. |
| file 읽기·쓰기 | read/write, pread/pwrite | pread/pwrite는 shared file offset을 바꾸지 않는다. |
| 복사 | read/write loop 또는 copy_file_range | source와 destination의 partial I/O와 오류를 처리한다. |
| 이름 변경·이동 | rename/renameat | 같은 파일시스템 안에서는 일반적으로 원자적 이름 교체에 적합하다. |
| file 삭제 | unlink/unlinkat | 이름을 제거한다. 마지막 link이고 열린 descriptor가 없으면 실제 공간이 회수된다. |
| 빈 directory 삭제 | rmdir 또는 unlinkat with AT_REMOVEDIR | 비어 있지 않은 directory는 삭제하지 않는다. |
| 권한 변경 | chmod/fchmod/fchmodat | owner/group/other의 rwx mode를 변경한다. |
| metadata 확인 | stat/fstat/fstatat | type, size, mode, owner, timestamp 등을 얻는다. |
| directory 탐색 | opendir/readdir/closedir | directory entry를 열거한다. |

### 3.1 open flag 선택

| flag | 용도 | 주의점 |
|---|---|---|
| O_RDONLY, O_WRONLY, O_RDWR | 읽기·쓰기 접근 mode | 셋 중 하나를 명시한다. |
| O_CREAT | 없으면 새 file 생성 | mode 인자가 필요하며 umask가 적용된다. |
| O_EXCL | O_CREAT와 함께 기존 file이 있으면 실패 | accidental overwrite 방지에 유용하다. |
| O_TRUNC | 기존 file 길이를 0으로 만든다 | 중요한 file에 무심코 쓰면 data가 사라진다. |
| O_APPEND | 각 write를 file 끝에 추가 | 여러 writer의 레코드 경계와 fsync 요구는 별도 설계한다. |
| O_CLOEXEC | exec 시 descriptor가 닫히게 한다 | child process로의 의도치 않은 descriptor leak을 줄인다. |
| O_NOFOLLOW | 마지막 path component가 symlink면 열지 않는다 | privileged program의 symlink 공격 방어에 일부 도움이 된다. |
| O_DIRECT | page cache 영향을 최소화하려 시도 | alignment 제약이 있고 대개 성능을 떨어뜨릴 수 있으므로 benchmark 목적 외에는 신중히 쓴다. |

---

## 4. 경로와 파일 권한

### 4.1 경로

| 표현 | 의미 | 예 |
|---|---|---|
| 절대 경로 | root directory부터 시작 | /home/user/data.txt |
| 상대 경로 | current working directory 기준 | logs/data.txt |
| . | 현재 directory | ./program |
| .. | 부모 directory | ../config |
| ~ | shell이 확장하는 home directory 표기 | ~/project. C API 자체의 경로 문법은 아니다. |
| symbolic link | 다른 path를 가리키는 이름 | link가 바뀌면 의도와 다른 file을 열 수 있다. |

경로 문자열을 이어 붙일 때는 buffer 길이를 검사한다. security-sensitive program은 current working directory에 의존하는 상대 경로 대신 directory file descriptor를 기준으로 하는 openat, mkdirat, renameat, unlinkat 계열을 사용해 path race를 줄일 수 있다.

### 4.2 권한과 umask

Linux permission mode는 owner, group, other 각각의 read(4), write(2), execute/search(1) bit로 구성된다.

~~~text
0640
 ├─ owner: 6 = read + write
 ├─ group: 4 = read
 └─ other: 0 = no permission
~~~

directory의 execute bit는 해당 directory를 통과·탐색할 수 있는 권한이다. file을 읽을 수 있어도 상위 directory에 search permission이 없으면 경로로 접근하지 못할 수 있다.

O_CREAT 또는 mkdir의 mode는 최종 권한이 아니다. 기본 ACL이 없을 때 생성 결과는 대략 다음과 같다.

~~~text
actual_mode = requested_mode AND NOT process_umask
~~~

따라서 민감한 file은 0600 또는 업무상 필요한 최소 mode로 만들고, 필요하면 fchmod/chmod로 명시적으로 조정한다.

---

## 5. 안전한 파일시스템 조작 C 프로그램

다음 예제는 독립적인 /tmp/dip-fileio-XXXXXX 작업 directory를 만들고, 그 안에서 text file 생성·출력·복사·권한 변경·이동·directory search를 수행한다. 인자 --cleanup을 주었을 때만 자신이 만든 파일과 directory를 지운다.

~~~c
/* file_io_demo.c */
#define _POSIX_C_SOURCE 200809L

#include <dirent.h>
#include <errno.h>
#include <fcntl.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/stat.h>
#include <sys/types.h>
#include <unistd.h>

static int write_all(int fd, const char *buffer, size_t length)
{
    size_t written = 0;

    while (written < length) {
        ssize_t result = write(fd, buffer + written, length - written);

        if (result > 0) {
            written += (size_t)result;
            continue;
        }
        if (result == -1 && errno == EINTR)
            continue;
        return -1;
    }
    return 0;
}

static int show_file(const char *path)
{
    char buffer[256];
    int fd = open(path, O_RDONLY | O_CLOEXEC);

    if (fd == -1)
        return -1;

    for (;;) {
        ssize_t result = read(fd, buffer, sizeof(buffer));

        if (result > 0) {
            if (write_all(STDOUT_FILENO, buffer, (size_t)result) == -1) {
                close(fd);
                return -1;
            }
            continue;
        }
        if (result == 0)
            break;
        if (errno == EINTR)
            continue;
        close(fd);
        return -1;
    }
    return close(fd);
}

static int copy_file(const char *source, const char *destination)
{
    char buffer[4096];
    int input_fd;
    int output_fd;
    int status = -1;

    input_fd = open(source, O_RDONLY | O_CLOEXEC);
    if (input_fd == -1)
        return -1;

    output_fd = open(destination,
                     O_WRONLY | O_CREAT | O_EXCL | O_CLOEXEC,
                     0640);
    if (output_fd == -1) {
        close(input_fd);
        return -1;
    }

    for (;;) {
        ssize_t read_count = read(input_fd, buffer, sizeof(buffer));

        if (read_count > 0) {
            if (write_all(output_fd, buffer, (size_t)read_count) == -1)
                break;
            continue;
        }
        if (read_count == 0) {
            status = fsync(output_fd);
            break;
        }
        if (errno != EINTR)
            break;
    }

    if (close(input_fd) == -1)
        status = -1;
    if (close(output_fd) == -1)
        status = -1;
    return status;
}

static int find_entry(const char *directory, const char *wanted_name)
{
    struct dirent *entry;
    DIR *stream = opendir(directory);

    if (!stream)
        return -1;

    while ((entry = readdir(stream)) != NULL) {
        if (strcmp(entry->d_name, wanted_name) == 0) {
            printf("found: %s/%s\n", directory, entry->d_name);
            closedir(stream);
            return 0;
        }
    }

    closedir(stream);
    errno = ENOENT;
    return -1;
}

int main(int argc, char *argv[])
{
    static const char text[] =
        "DIP file I/O practice: create, read, copy, chmod, rename.\n";
    char directory_template[] = "/tmp/dip-fileio-XXXXXX";
    char source[PATH_MAX];
    char copied[PATH_MAX];
    char moved[PATH_MAX];
    char *directory;
    int copied_length;
    int fd;
    int moved_length;
    int cleanup = argc == 2 && strcmp(argv[1], "--cleanup") == 0;
    int source_length;

    directory = mkdtemp(directory_template);
    if (!directory) {
        perror("mkdtemp");
        return 1;
    }

    source_length = snprintf(source, sizeof(source), "%s/source.txt",
                             directory);
    copied_length = snprintf(copied, sizeof(copied), "%s/copy.txt",
                             directory);
    moved_length = snprintf(moved, sizeof(moved), "%s/moved.txt",
                            directory);
    if (source_length < 0 || copied_length < 0 || moved_length < 0 ||
        (size_t)source_length >= sizeof(source) ||
        (size_t)copied_length >= sizeof(copied) ||
        (size_t)moved_length >= sizeof(moved)) {
        fprintf(stderr, "path construction failed\n");
        return 1;
    }

    fd = open(source, O_WRONLY | O_CREAT | O_EXCL | O_CLOEXEC, 0640);
    if (fd == -1) {
        perror("open source");
        return 1;
    }
    if (write_all(fd, text, sizeof(text) - 1) == -1 || fsync(fd) == -1) {
        perror("write or fsync");
        close(fd);
        return 1;
    }
    if (close(fd) == -1) {
        perror("close source");
        return 1;
    }

    printf("workspace: %s\nsource content: ", directory);
    if (show_file(source) == -1) {
        perror("show_file");
        return 1;
    }

    if (copy_file(source, copied) == -1) {
        perror("copy_file");
        return 1;
    }
    if (chmod(copied, 0640) == -1) {
        perror("chmod");
        return 1;
    }
    if (rename(copied, moved) == -1) {
        perror("rename");
        return 1;
    }
    if (find_entry(directory, "moved.txt") == -1) {
        perror("find_entry");
        return 1;
    }

    if (cleanup) {
        if (unlink(source) == -1 || unlink(moved) == -1 ||
            rmdir(directory) == -1) {
            perror("cleanup");
            return 1;
        }
        puts("workspace removed");
    } else {
        puts("inspect the workspace, then run with --cleanup to remove only it");
    }
    return 0;
}
~~~

~~~bash
gcc -std=c17 -Wall -Wextra -Werror -O2 file_io_demo.c -o file_io_demo
./file_io_demo
./file_io_demo --cleanup
~~~

이 코드는 O_EXCL로 대상 file의 accidental overwrite를 방지하고, write_all로 partial write를 처리한다. rename은 같은 파일시스템의 한 directory 안에서 사용하므로 이름 교체에 적합하다. 복사본에 fsync를 호출한 것은 데이터 내구성 요청의 예시이며, 모든 telemetry write마다 fsync를 호출해야 한다는 뜻은 아니다.

---

## 6. 파일 I/O buffering과 buffer 크기 실험

### 6.1 buffering 계층

~~~text
fwrite/fread
  ↓
stdio user-space buffer: _IOFBF, _IOLBF, _IONBF
  ↓
write/read system call
  ↓
kernel page cache
  ↓
filesystem, block layer, device cache, storage media
~~~

- stdio fully buffered mode는 작은 fwrite 호출을 모아 더 적은 write 시스템 콜로 보낼 수 있다.
- line buffered mode는 줄바꿈에서 flush될 수 있어 terminal stream에 흔히 사용된다.
- unbuffered mode는 편리한 stdio buffer를 사용하지 않으며, 작은 write가 많으면 system call 수가 늘 수 있다.
- fflush는 stdio buffer를 kernel에 넘기는 작업이며, 저장장치의 비휘발 영역 기록 완료를 보장하지 않는다.
- fsync 또는 fdatasync는 더 강한 내구성 요청이지만, 장치 cache와 전원 보호 조건도 중요하다.

### 6.2 setvbuf 실험 프로그램

setvbuf는 stream을 연 다음, 첫 I/O 전에 호출해야 한다. 다음 프로그램은 fully buffered와 unbuffered 모드를 비교한다. 생성 파일은 지정한 시험 경로에만 기록한다.

~~~c
/* buffer_bench.c */
#define _POSIX_C_SOURCE 200809L

#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

static double seconds_since(const struct timespec *start,
                            const struct timespec *end)
{
    return (double)(end->tv_sec - start->tv_sec) +
           (double)(end->tv_nsec - start->tv_nsec) / 1000000000.0;
}

int main(int argc, char *argv[])
{
    char block[4096];
    char *stream_buffer = NULL;
    const char *path;
    size_t buffer_size;
    int mode;
    FILE *stream;
    struct timespec start;
    struct timespec end;

    if (argc != 4) {
        fprintf(stderr, "usage: %s PATH full|none BUFFER_SIZE\n", argv[0]);
        return 2;
    }

    path = argv[1];
    buffer_size = (size_t)strtoul(argv[3], NULL, 10);
    mode = strcmp(argv[2], "full") == 0 ? _IOFBF : _IONBF;
    if (mode == _IOFBF && buffer_size == 0) {
        fprintf(stderr, "full mode needs a nonzero buffer size\n");
        return 2;
    }

    memset(block, 'A', sizeof(block));
    stream = fopen(path, "wb");
    if (!stream) {
        perror("fopen");
        return 1;
    }

    if (mode == _IOFBF) {
        stream_buffer = malloc(buffer_size);
        if (!stream_buffer) {
            perror("malloc");
            fclose(stream);
            return 1;
        }
    }
    if (setvbuf(stream, stream_buffer, mode, buffer_size) != 0) {
        perror("setvbuf");
        free(stream_buffer);
        fclose(stream);
        return 1;
    }

    clock_gettime(CLOCK_MONOTONIC, &start);
    for (int index = 0; index < 16384; ++index) {
        if (fwrite(block, 1, sizeof(block), stream) != sizeof(block)) {
            perror("fwrite");
            free(stream_buffer);
            fclose(stream);
            return 1;
        }
    }
    if (fflush(stream) == EOF) {
        perror("fflush");
        free(stream_buffer);
        fclose(stream);
        return 1;
    }
    clock_gettime(CLOCK_MONOTONIC, &end);

    printf("mode=%s buffer=%zu bytes=67108864 elapsed=%.6f s\n",
           mode == _IOFBF ? "full" : "none",
           buffer_size, seconds_since(&start, &end));

    free(stream_buffer);
    return fclose(stream) == 0 ? 0 : 1;
}
~~~

~~~bash
gcc -std=c17 -Wall -Wextra -Werror -O2 buffer_bench.c -o buffer_bench
mkdir -p /tmp/dip-buffer-lab

./buffer_bench /tmp/dip-buffer-lab/full-4k.bin full 4096
./buffer_bench /tmp/dip-buffer-lab/full-64k.bin full 65536
./buffer_bench /tmp/dip-buffer-lab/unbuffered.bin none 0

# write 시스템 콜 수를 비교하는 예시
strace -c -e trace=write ./buffer_bench /tmp/dip-buffer-lab/full.bin full 65536
strace -c -e trace=write ./buffer_bench /tmp/dip-buffer-lab/none.bin none 0
~~~

이 실험의 elapsed time은 stdio buffer를 kernel page cache에 전달하는 시간을 중심으로 한다. storage media까지의 durable write 성능, FTL garbage collection, fsync latency를 평가하려면 별도 sync write workload와 iostat·filesystem 상태를 함께 측정해야 한다.

### 6.3 실험 결과표

| 구성 | stdio buffer | write syscall 수 | elapsed time | CPU system 비율 | 해석 |
|---|---:|---:|---:|---:|---|
| fully buffered | 4 KiB | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 작은 buffer의 기준선 |
| fully buffered | 64 KiB | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | syscall 감소와 메모리 사용의 절충 |
| unbuffered | 없음 | 실습 후 기입 | 실습 후 기입 | 실습 후 기입 | 작은 write가 많은 경우의 비용 |

결론은 “buffer가 클수록 항상 빠르다”가 아니다. 큰 buffer는 syscall 횟수를 줄일 수 있지만 memory footprint, flush 시의 burst, latency, record loss window와의 trade-off가 있다.

---

## 7. USB 또는 microSD mount/umount 실습

### 7.1 장치 식별

다음 단계에서 /dev/sdX1은 실제 장치명이 아니라 자리표시자다. 모델·크기·전송 방식이 실습용 removable media와 일치하는 파티션인지 확인하기 전에는 mount 명령을 실행하지 않는다.

~~~bash
lsblk -o NAME,MODEL,SIZE,TRAN,FSTYPE,LABEL,MOUNTPOINTS
blkid
~~~

### 7.2 마운트와 확인

~~~bash
# /dev/sdX1을 lsblk로 확인한 전용 USB/SD 파티션으로만 바꾼다.
sudo mkdir -p /mnt/dip-removable
sudo mount -o rw,nosuid,nodev,noexec /dev/sdX1 /mnt/dip-removable

findmnt /mnt/dip-removable
df -hT /mnt/dip-removable
ls -la /mnt/dip-removable
~~~

nosuid, nodev, noexec은 외부 매체를 일반 data로 다룰 때의 보수적 예시다. 매체에서 실행 파일을 실행해야 하는 특별한 실습에서는 noexec의 의미와 위험을 이해한 뒤 별도 환경에서 조정한다.

### 7.3 정상 언마운트

~~~bash
# 모든 파일 쓰기를 완료한다.
sync

# 현재 shell의 working directory가 mount point 내부가 아니어야 한다.
cd
sudo umount /mnt/dip-removable
findmnt /mnt/dip-removable
~~~

umount가 EBUSY로 실패하면 mount point 내부의 열린 file 또는 현재 directory를 사용 중인 process가 있는지 확인한다. 일반적인 removable media 실습에서 lazy unmount는 정리 방법으로 사용하지 않는다. 정상 umount가 완료되기 전에는 매체를 물리적으로 분리하지 않는다.

---

## 8. 평가 체크리스트

| 평가 항목 | 충족 내용 |
|---|---|
| 파일 열기·닫기 이해 | file descriptor, open flag, read/write 반환값, close와 errno를 설명했다. |
| 파일·directory 조작 | 생성, 읽기, 복사, chmod, rename, unlink, rmdir, directory search API를 설명하고 C 예제를 제시했다. |
| 버퍼링 이해·실험 | stdio buffer와 kernel page cache를 구분하고 setvbuf 코드·strace·결과표를 제공했다. |
| path·권한 이해 | absolute/relative path, symlink, openat, rwx, umask, 최소 권한 원칙을 설명했다. |
| mount/umount 실습 | USB/SD 장치 식별, 보수적 mount, sync, 정상 umount 절차를 제시했다. |
| 안전성 | 생성·삭제 범위를 전용 /tmp 작업 directory로 제한하고 실제 장치 포맷을 포함하지 않았다. |

---

## 9. 결론

파일 I/O에서는 open flags, partial I/O, close, errno, permissions, path resolution을 함께 다뤄야 한다. stdio buffering은 user-space write 호출을 줄이는 데 유용하지만 kernel page cache와 storage durability를 대신하지 않는다. 성능을 높이기 위해 fsync·권한·경로 검증을 무조건 제거하면 data loss와 security 문제가 생길 수 있다.

파일시스템 조작은 항상 범위를 좁히고, openat 계열·O_CLOEXEC·O_EXCL·최소 권한처럼 안전한 기본값을 사용해야 한다. removable media는 장치 식별 후 mount하고 sync 및 정상 umount를 완료한 뒤 분리한다.

## 참고 자료

- Linux manual page, [open(2) and openat(2)](https://www.man7.org/linux/man-pages/man2/openat.2.html)
- Linux manual page, [setbuf(3) and setvbuf(3)](https://man7.org/linux/man-pages/man3/setbuf.3.html)
- Linux manual page, [mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html)
- Linux manual page, [umount(8)](https://man7.org/linux/man-pages/man8/umount.8.html)
- Linux manual page, [unlink(2) and unlinkat(2)](https://www.man7.org/linux/man-pages/man2/unlinkat.2.html)
