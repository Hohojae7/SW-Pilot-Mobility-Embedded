# 커널 함수 및 일반 API 차이

> 과제: Hello, World!를 출력하고 역순 문자열을 출력하는 사용자 C 프로그램과 커널 모듈 비교  
> 대상: Linux 데스크탑/VM 또는 Raspberry Pi 4  
> 주의: 이 문서는 빌드·실행 가능한 예제와 검증 절차를 제공한다. 실제 명령을 실행한 결과는 주장하지 않으며, 결과 표는 실습 후 작성한다.

## 1. 사용자 공간과 커널 공간을 분리하는 이유

사용자 프로그램은 제한된 권한과 각 프로세스의 가상 주소 공간에서 실행된다. 운영체제 데이터·다른 프로세스 메모리·하드웨어는 시스템 호출과 권한 검사를 거쳐서만 접근할 수 있다. 따라서 일반 프로그램의 잘못된 포인터 접근은 보통 해당 프로세스의 SIGSEGV 종료로 격리되고, 커널이 파일·메모리 같은 자원을 회수한다.

커널 모듈은 커널 권한으로 실행되어 공용 커널 주소 공간, 장치 레지스터, 인터럽트와 메모리 관리 자료구조에 접근할 수 있다. 이 권한은 드라이버 구현에 필요하지만, 잘못된 포인터·use-after-free·락 순서 오류는 다른 드라이버와 커널 데이터를 손상시킬 수 있다. 결과는 단순한 모듈 초기화 실패, kernel Oops, 장치 멈춤, 파일시스템 손상, 시스템 panic/재부팅까지 범위가 넓다. 즉 “치명적 오류가 나면 항상 즉시 panic”은 아니지만, 커널 안정성을 잃을 수 있으므로 일반 앱보다 훨씬 보수적으로 설계·검증해야 한다.

~~~text
사용자 프로그램
  libc: printf, malloc, pthread_mutex_lock
       │ 시스템 호출·/dev·ioctl 등 명시적 경계
       ▼
커널/VFS/드라이버
  pr_info, kmalloc, mutex_lock, spin_lock
       │
       ▼
하드웨어·메모리·인터럽트
~~~

## 2. 커널 함수와 일반 API의 핵심 차이

| 관점 | 사용자 공간 일반 C/POSIX API | 커널 내부 함수/API |
|---|---|---|
| 실행 환경 | 프로세스별 가상 주소 공간, glibc 등 사용자 라이브러리 | 커널 공용 주소 공간, 커널 헤더·kbuild |
| 출력/로그 | printf(), fprintf(), syslog() | pr_info(), pr_err(), dev_info() 등 kernel log |
| 동적 메모리 | malloc()/free(), 실패 시 NULL·errno | kmalloc()/kfree(), GFP 플래그와 실행 문맥을 함께 선택 |
| 사용자 메모리 | 자기 프로세스 포인터를 일반 C 방식으로 사용 | __user 포인터를 직접 역참조하지 않고 copy_from_user()/copy_to_user() 사용 |
| 오류 관례 | 보통 -1/NULL과 errno, perror() | 음수 errno(-EINVAL 등), NULL 또는 ERR_PTR와 IS_ERR()/PTR_ERR() |
| 동시성 | pthread mutex/cond, C11 atomic, 프로세스 간 IPC | mutex, spinlock, atomic, RCU, completion, wait queue; IRQ/softirq 문맥 고려 |
| 대기/할당 | 블로킹 호출을 일반 스레드에서 사용 | sleep 가능한지 먼저 판단. GFP_KERNEL·mutex·user copy는 spinlock/IRQ 문맥에서 사용 불가 |
| 배포/호환 | 표준 ABI와 라이브러리 ABI를 따름 | 내부 API/ABI는 커널 버전에 따라 바뀔 수 있어 대상 kernel headers로 재빌드 필요 |
| 장애 격리 | 보통 해당 프로세스 종료 | 전체 커널·다른 프로세스·장치에 영향 가능 |

### 2.1 메모리 접근과 할당

사용자 공간에서 malloc()은 필요하면 라이브러리·커널을 거쳐 메모리를 얻고, 실패하면 NULL을 반환한다. 프로그램은 NULL 검사와 free()를 수행해야 한다. 커널의 kmalloc()도 NULL을 반환할 수 있지만, GFP_KERNEL은 메모리 회수를 위해 잠들 수 있으므로 사용자 문맥처럼 sleep 가능한 곳에서만 사용한다. 인터럽트처럼 잠들 수 없는 문맥에는 GFP_ATOMIC 같은 제약 있는 할당 방식을 쓰거나, 더 나은 설계로 미리 버퍼를 준비한다.

커널 드라이버의 read/write 콜백이 받는 사용자 포인터는 신뢰할 수 없다. 주소가 유효하지 않거나 페이지 폴트가 날 수 있으므로 buffer를 그대로 역참조하지 않는다. copy_from_user()와 copy_to_user()는 이 경계를 확인하며, copy_from_user()는 성공하면 0, 실패하면 복사하지 못한 바이트 수를 반환한다.

### 2.2 오류 처리

사용자 프로그램은 errno를 읽고 perror()로 원인을 표시할 수 있다. 커널 코드는 호출자에게 음수 오류 번호를 반환하고, pr_err() 등의 로그에는 필요한 원인만 기록한다. 오류 경로도 정상 경로와 똑같이 중요하다. 예를 들어 문자 장치 등록이 device_create()에서 실패하면 class, cdev, device number를 역순으로 정리하지 않으면 누수·이후 적재 실패가 생긴다.

### 2.3 동시성

사용자 공간의 pthread mutex는 일반 스레드 문맥을 전제로 한다. 커널에서는 같은 데이터가 프로세스 문맥, workqueue, softirq, 하드 IRQ에서 접근될 수 있다. sleep 가능한 read/write 경로의 공유 상태는 mutex로 보호할 수 있지만, IRQ에서 같은 상태를 만진다면 spinlock이나 원자 연산, workqueue 분리 등 문맥에 맞는 설계가 필요하다. user copy, kmalloc(GFP_KERNEL), mutex_lock()은 잠들 수 있으므로 spinlock을 잡은 상태나 IRQ 핸들러에서 호출하면 안 된다.

## 3. 동일 목표의 사용자 C 프로그램

다음 프로그램은 원본 문자열과 역순 문자열을 표준 출력에 보인다. 동적 메모리나 공유 상태를 사용하지 않아 이 예제 자체에는 mutex가 필요 없다. 불필요한 락을 넣는 것은 안전성이나 성능을 개선하지 않는다.

### 3.1 user_reverse.c

~~~c
#include <errno.h>
#include <stdio.h>
#include <string.h>

static int reverse_string(const char *input, char *output, size_t output_size)
{
    size_t i;
    size_t length = strlen(input);

    if (length >= output_size) {
        errno = ENOSPC;
        return -1;
    }

    for (i = 0; i < length; ++i)
        output[i] = input[length - 1 - i];
    output[length] = '\0';
    return 0;
}

int main(void)
{
    static const char hello[] = "Hello, World!";
    char reversed[sizeof(hello)];

    if (reverse_string(hello, reversed, sizeof(reversed)) != 0) {
        perror("reverse_string");
        return 1;
    }

    printf("original: %s\n", hello);
    printf("reversed: %s\n", reversed);
    return 0;
}
~~~

### 3.2 컴파일 및 확인

~~~bash
gcc -Wall -Wextra -Wpedantic -O2 -o user_reverse user_reverse.c
./user_reverse
~~~

기대 출력은 다음과 같다.

~~~text
original: Hello, World!
reversed: !dlroW ,olleH
~~~

이 프로그램이 실패해도 보통 이 프로세스만 종료된다. 예를 들어 reverse_string()은 출력 버퍼가 부족하면 errno를 ENOSPC로 설정하고 -1을 반환하며, main()은 perror()로 설명을 표시한 뒤 종료한다.

## 4. 동일 목표의 커널 모듈

이 모듈은 module_init()에서 원본과 역순 문자열을 kernel log에 출력한다. 사용자 메모리나 실제 장치를 다루지 않으므로 하드웨어를 제어하지 않는 안전한 수명주기 예제다. 문자열 배열 크기는 compile-time에 정해져 있고, strnlen() 결과를 확인해 종료 문자가 없는 입력을 방어한다.

### 4.1 kernel_reverse.c

~~~c
// SPDX-License-Identifier: GPL-2.0
#include <linux/errno.h>
#include <linux/init.h>
#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/string.h>

#define DRIVER_NAME "kernel_reverse"

static const char hello[] = "Hello, World!";
static char reversed[sizeof(hello)];

static int __init kernel_reverse_init(void)
{
    size_t i;
    size_t length;

    length = strnlen(hello, sizeof(hello));
    if (length == sizeof(hello)) {
        pr_err(DRIVER_NAME ": input has no terminating NUL\n");
        return -EINVAL;
    }

    for (i = 0; i < length; ++i)
        reversed[i] = hello[length - 1 - i];
    reversed[length] = '\0';

    pr_info(DRIVER_NAME ": original: %s\n", hello);
    pr_info(DRIVER_NAME ": reversed: %s\n", reversed);
    return 0;
}

static void __exit kernel_reverse_exit(void)
{
    pr_info(DRIVER_NAME ": unloaded\n");
}

module_init(kernel_reverse_init);
module_exit(kernel_reverse_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("DIP Mobility Track learner");
MODULE_DESCRIPTION("Kernel-space Hello World string reversal example");
~~~

### 4.2 Makefile

명령 줄의 탭 문자 손실을 피하기 위해 GNU Make의 .RECIPEPREFIX를 사용한다.

~~~make
obj-m += kernel_reverse.o
KDIR ?= /lib/modules/$(shell uname -r)/build
MODDIR := $(shell pwd)
.RECIPEPREFIX := >

.PHONY: all clean
all:
>$(MAKE) -C $(KDIR) M=$(MODDIR) modules

clean:
>$(MAKE) -C $(KDIR) M=$(MODDIR) clean
~~~

### 4.3 빌드·적재·로그 확인

~~~bash
test -e /lib/modules/"$(uname -r)"/build && echo "kernel build directory: OK"
make
modinfo ./kernel_reverse.ko
sudo insmod ./kernel_reverse.ko
sudo journalctl -k -n 30 --no-pager
sudo rmmod kernel_reverse
sudo journalctl -k -n 30 --no-pager
~~~

기대 kernel log에는 original: Hello, World!, reversed: !dlroW ,olleH, unloaded가 순서대로 남는다. vermagic과 uname -r가 다르거나 kernel headers가 없으면 적재하지 말고 현재 실행 kernel에 맞는 headers/빌드 산출물을 준비한다.

## 5. 두 코드의 관찰 결과와 해석

| 항목 | 사용자 C | 커널 모듈 |
|---|---|---|
| 동일 기능 | stdout에 두 문자열 출력 | kernel log에 두 문자열 출력 |
| 출력 함수 | printf() | pr_info() |
| 오류 보고 | -1, errno, perror(), 종료 상태 | 음수 errno 반환, pr_err(), insmod 실패/커널 로그 |
| 메모리 | 프로세스 스택, 프로세스 종료 시 OS가 회수 | 정적 커널 메모리. 동적이면 kmalloc/kfree와 GFP 문맥 필요 |
| 동시성 | 이 예제는 단일 main이므로 불필요 | init 함수는 한 번 호출되므로 락 불필요. 실제 드라이버는 접근 문맥 분석 후 락 선택 |
| 실패 영향 | 프로그램 하나가 실패 | init이 오류를 반환하면 모듈 적재 실패. 메모리/락 오류는 kernel Oops 등 시스템 영향 가능 |
| 디버그 위치 | 터미널, gdb, strace, sanitizers | journalctl -k/dmesg, dynamic debug, ftrace, lockdep, KASAN 등 |

문자열 뒤집기처럼 CPU만 쓰고 하드웨어·공유 커널 상태가 없는 기능은 사용자 공간 구현이 더 안전하고 유지보수하기 쉽다. 이 과제의 모듈 구현은 API와 오류 경계 학습 목적이며, 성능 때문에 문자열 처리 코드를 커널로 옮기는 것은 정당화되지 않는다.

## 6. 일반 프로그램을 커널 측으로 옮기는 이유와 실제 사례

일반 프로그램 전체를 무조건 커널 모듈로 바꾸는 것은 잘못된 접근이다. 커널 구현은 다음처럼 사용자 공간만으로 충족하기 어려운 근거가 있을 때만 검토한다.

- 장치 레지스터, DMA, 하드 IRQ처럼 권한 있는 하드웨어 자원을 중재해야 할 때
- 여러 프로세스가 공유하는 장치 상태·전원·메모리 대역폭을 커널이 일관되게 조정해야 할 때
- 부팅 초기 또는 매우 짧은 지연 제한 때문에 사용자 서비스 시작을 기다릴 수 없을 때
- 표준 커널 서브시스템(input, IIO, netdev, DRM 등)에 장치를 등록해야 할 때

실제 전환 사례로는 그래픽 **mode-setting 책임의 Kernel Mode Setting(KMS) 이관**이 있다. 이는 X 서버 전체를 모듈로 바꾼 사례가 아니라, 과거 사용자 공간 X 드라이버가 수행하던 화면 모드·출력 제어의 권한 있는 부분을 DRM/KMS 커널 드라이버와 공통 인터페이스로 옮긴 사례다. X.Org는 사용자 공간 mode-setting이 suspend/resume 및 커널 드라이버와의 상호작용 문제를 만들 수 있다고 설명한다. 커널 DRM의 atomic modeset은 사용자가 요청한 구성을 하드웨어 변경 전 검증(TEST_ONLY)하고, 여러 요청의 상태·락·공유 리소스를 조정한다.

옮긴 이유는 단순 속도가 아니라 하드웨어 권한, VT 전환·suspend/resume, 복수 사용자 공간 구성 요소 사이의 일관성, 오류 복구를 커널이 조정하기 위해서다. 렌더링·정책·UI는 여전히 사용자 공간에 남는다. 즉, 사용자/커널 경계를 좁히되 필요한 최소 책임만 옮긴 모범 사례다.

## 7. 안전성과 성능 점검법

| 위험 | 안전한 방법 |
|---|---|
| 사용자 포인터 직접 역참조 | copy_from_user()/copy_to_user()와 반환값 검사 |
| sleep 불가 문맥의 GFP_KERNEL/mutex | IRQ·spinlock 문맥을 식별하고 GFP_ATOMIC 또는 workqueue/사전 할당으로 재설계 |
| NULL/ERR_PTR 미검사 | kmalloc은 NULL, 포인터 반환 API는 IS_ERR()/PTR_ERR()를 각각 확인 |
| 공유 상태 경쟁 | 소유자와 접근 문맥을 문서화한 뒤 mutex/spinlock/atomic/RCU 중 알맞은 방식 선택 |
| 로그 폭주 | 고빈도 경로의 pr_info를 피하고 tracepoint·dynamic debug를 필요한 기간에만 사용 |
| kernel ABI 오해 | 대상 kernel headers로 매번 빌드·시험하고 out-of-tree 모듈의 호환성 가정을 금지 |
| 실패한 드라이버 적재 | 복구 가능한 VM/보드, 이전 kernel, serial console, 로그 수집을 준비 |

실제 문자 장치 드라이버의 read/write는 여러 프로세스가 동시에 호출할 수 있으므로, 과정 4 문제 2의 message와 message_len을 mutex로 보호했다. 반대로 이 Hello 모듈의 init은 단 한 번 실행되고 공유 인터페이스를 노출하지 않으므로 mutex를 넣지 않았다. 이는 “락을 많이 쓰는 것”이 아니라 “접근 문맥과 공유 자원을 먼저 분석하는 것”이 올바른 동시성 제어임을 보여 준다.

## 8. 실습 결과 기록과 요구사항 충족

| 검증 항목 | 실제 결과 | 증빙 |
|---|---|---|
| user_reverse 컴파일·출력 | 실습 후 기입 | GCC 출력·터미널 결과 |
| kernel_reverse.ko 빌드 | 실습 후 기입 | make, modinfo, vermagic |
| insmod 뒤 kernel log의 두 문자열 | 실습 후 기입 | journalctl -k 출력 |
| rmmod 뒤 unload log | 실습 후 기입 | journalctl -k 출력 |
| 사용자/커널 오류 처리 비교 | 실습 후 기입 | 오류 조건·반환값·로그 |
| 메모리/동시성 제약 분석 | 실습 후 기입 | 점검한 API·문맥·결론 |

| 문제·평가 요구사항 | 반영 내용 |
|---|---|
| 내부 함수와 일반 API 차이 | 1~2장에서 권한, 메모리, 오류, 동시성, 장애 격리 비교 |
| 동일 목표의 실제 예제 | 3~5장에서 Hello 문자열 역순의 user C와 kernel module 코드·예상 관찰 제시 |
| 메모리 접근·오류·동시성 | copy API, GFP, errno, negative errno, mutex/spinlock 문맥을 구분 |
| 커널 오류의 영향·공간 분리 이유 | 1장에서 process 격리와 kernel Oops/panic 가능성 설명 |
| 일반 프로그램의 커널 이관 이유 | 6장에서 KMS의 책임 이관과 최소 권한 원칙 분석 |
| 안전성과 성능 적용 | 7장에서 위험별 대응과 이전 문자 드라이버의 mutex 사례 연결 |

## 참고 자료

- [Linux Kernel Documentation — Kernel hacking: memory and user-copy APIs](https://docs.kernel.org/kernel-hacking/hacking.html)
- [Linux Kernel Documentation — Locking](https://docs.kernel.org/kernel-hacking/locking.html)
- [Linux Kernel Documentation — printk basics](https://docs.kernel.org/core-api/printk-basics.html)
- [Linux Kernel Documentation — DRM Kernel Mode Setting](https://docs.kernel.org/gpu/drm-kms.html)
- [X.Org — Mode Setting design discussion](https://www.x.org/ModeSetting/)
