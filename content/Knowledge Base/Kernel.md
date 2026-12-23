---
title: Kernel
type: knowledge
domain: Compute
tags: [OS, Linux]
aliases: [커널, 커널 모듈, Linux 커널]
status: growing
lang: ko
created: 2026-11-09
updated: 2026-12-23
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 커널과 프로세스의 차이|2. 커널과 프로세스의 차이]]
- [[#3. Linux와 Linux 커널|3. Linux와 Linux 커널]]
- [[#4. 커널 모듈|4. 커널 모듈]]
- [[#5. 커널 내부 인터페이스가 고정되지 않는 이유|5. 커널 내부 인터페이스가 고정되지 않는 이유]]
- [[#6. 커널의 개발과 배포 흐름|6. 커널의 개발과 배포 흐름]]
- [[#7. 배포판 커널과 버전 번호|7. 배포판 커널과 버전 번호]]
- [[#8. 작성 언어와 라이선스|8. 작성 언어와 라이선스]]
- [[#9. 서버 이전에서 커널을 확인하는 이유|9. 서버 이전에서 커널을 확인하는 이유]]
- [[#10. 관련 문서와 출처|10. 관련 문서와 출처]]

## 1. 개요

Kernel(커널)은 CPU·메모리·장치 같은 하드웨어 자원을 관리하고, 사용자 프로그램이 시스템 호출을 통해 그 자원을 사용하도록 중재하는 운영체제의 핵심 소프트웨어이다.

커널은 단순히 모든 프로그램 아래에 놓인 파일 하나가 아니라 실행 중인 시스템 전체의 자원 관리자이다. 어떤 프로세스에 CPU를 줄지 결정하고, 각 프로세스의 메모리 주소를 격리하며, 파일시스템·네트워크·장치 드라이버를 통해 하드웨어 접근을 통제한다.

```mermaid
flowchart TB
    U["사용자 공간<br/>셸 · 서버 · 애플리케이션"] -->|시스템 호출| K["커널"]
    K --> C["CPU 스케줄링"]
    K --> M["메모리 관리"]
    K --> F["파일시스템"]
    K --> N["네트워크"]
    K --> D["장치 드라이버"]
    D --> H["물리 하드웨어"]
```

## 2. 커널과 프로세스의 차이

프로세스는 사용자 공간에서 실행되는 프로그램의 인스턴스이고, 커널은 그 프로세스들의 생성·실행·종료와 자원 사용을 관리한다. 커널은 일반 프로세스처럼 PID를 가진 최상위 부모가 아니다. 부팅 후 커널이 시작하는 첫 사용자 공간 프로세스가 PID 1이며, 이후 프로세스 부모·자식 관계가 만들어진다.

사용자 프로그램은 보통 CPU의 사용자 모드에서 실행된다. 파일 읽기나 네트워크 송신처럼 보호된 작업이 필요하면 시스템 호출로 커널 모드에 진입하여 검사를 받고 결과를 돌려받는다. 이 경계는 실수나 공격으로 한 프로그램이 다른 프로세스와 장치를 마음대로 훼손하는 일을 줄인다.

## 3. Linux와 Linux 커널

엄밀한 의미의 Linux는 커널 프로젝트이다. 일상적으로 말하는 Linux 운영체제는 이 커널에 셸·라이브러리·명령 도구·시스템 서비스와 패키지 관리 체계를 결합한 시스템 또는 배포판이다. 자세한 전체 관계는 [[Linux]]에서 다룬다.

따라서 Ubuntu와 Rocky Linux는 둘 다 커널과 사용자 공간 프로그램을 함께 묶은 배포판이다. 두 배포판은 같은 Linux 커널 소스에서 출발하지만 어떤 커널 버전을 고를지, 어떤 패치를 더할지, 어떤 빌드 설정을 쓸지가 다르므로 실제로 설치되는 커널도 서로 다르다. 배포판 버전과 커널 버전은 다른 번호이며 각각 아래 명령으로 확인한다.

```bash
cat /etc/os-release   # 배포판 이름과 버전 (예: Ubuntu 22.04)
uname -r              # 지금 실행 중인 커널 버전 (예: 5.15.0-xx-generic)
```

## 4. 커널 모듈

커널 모듈은 실행 중인 커널에 넣고 뺄 수 있는 커널 코드 조각이며, 파일 확장자는 보통 `.ko`이다. 장치 드라이버, 파일시스템, 백업·복제 도구의 블록 변경 추적 기능이 모듈 형태로 들어가는 경우가 많다. 모듈은 사용자 공간 프로그램과 달리 커널과 같은 주소 공간에서 커널 내부 함수와 자료 구조를 직접 사용한다.

모듈에는 어떤 커널에 맞춰 빌드했는지를 적은 vermagic 문자열이 들어 있다. 이 문자열은 커널 릴리스 번호(`uname -r`의 값)와 SMP, 선점 방식, 모듈 언로드 지원 같은 빌드 조건으로 구성된다.[^vermagic] 커널은 모듈을 올릴 때 이 값을 자신의 값과 비교하고, 맞지 않으면 `version magic '…' should be '…'` 오류를 남기고 적재를 거부한다.[^module-c]

```bash
lsmod                         # 지금 올라와 있는 모듈 목록
modinfo <모듈 이름> | grep vermagic   # 그 모듈이 어떤 커널용으로 빌드됐는지
```

공개 예로 Datto의 dattobd는 실행 중인 Linux에 올리는 커널 모듈로, 블록 장치의 특정 시점 스냅샷을 만들고 이후 바뀐 블록을 추적해서 백업을 증분으로 갱신하게 한다.[^dattobd] 이 모듈은 DKMS 패키지로 설치하며, 설치 안내는 실행 중인 커널과 같은 버전의 `kernel-devel-$(uname -r)` 패키지를 함께 설치하도록 한다.[^dattobd-install] 커널마다 모듈을 따로 빌드해야 한다는 뜻이다.

## 5. 커널 내부 인터페이스가 고정되지 않는 이유

Linux는 사용자 프로그램이 쓰는 시스템 호출 인터페이스와, 커널 안의 코드끼리 쓰는 내부 인터페이스를 다르게 다룬다. 커널 문서 *The Linux Kernel Driver Interface*는 시스템 호출 인터페이스는 시간이 지나도 매우 안정적이고 깨지지 않는다고 설명하는 반면, 커널 내부에는 안정된 인터페이스도, 바이너리 인터페이스도 두지 않는다고 밝힌다.[^stable-api] 개발자가 현재 인터페이스에서 버그나 더 나은 방법을 찾으면 함수 이름, 구조체, 매개변수를 바꾸고, 그 인터페이스를 쓰는 커널 안의 코드를 같은 때에 함께 고친다. 문서는 USB 내부 인터페이스가 이런 방식으로 여러 번 바뀌었다는 예를 들고, 드라이버를 메인 커널 트리에 넣어야 인터페이스가 바뀔 때 함께 고쳐진다고 권한다.[^stable-api]

| 구분 | 사용하는 쪽 | 버전이 바뀔 때 |
| --- | --- | --- |
| 시스템 호출 인터페이스 | 셸, 웹 서버, DB 같은 사용자 공간 프로그램 | 매우 안정적이어서 오래된 프로그램도 계속 실행된다 |
| 커널 내부 인터페이스 | 커널 모듈, 드라이버 | 보장되지 않는다. 트리 밖 모듈은 커널 버전마다 다시 빌드해야 한다 |

이 차이 때문에 같은 프로그램이라도 사용자 공간에서만 동작하는 도구는 커널 버전 변화에 덜 민감하고, 커널 모듈을 설치하는 도구는 지원 커널 목록을 따로 관리하게 된다.

## 6. 커널의 개발과 배포 흐름

커널 변경은 개발자의 패치가 분야별 관리자의 검토를 거쳐 mainline에 들어가는 순서로 진행된다. mainline 저장소에 최종 반영하는 일은 Linus Torvalds가 맡는다.[^process] 커널 문서는 관리자가 100명이 넘으며, mainline 반영은 보통 Linus Torvalds가 하지만 그가 자리를 비우는 경우를 대비한 승계 절차도 따로 정해 두었다.[^conclave]

```mermaid
flowchart LR
    P[개발자 패치] --> S[분야별 관리자 검토]
    S --> M[mainline 정식 릴리스]
    M --> ST[stable 갱신판<br/>x.y.z]
    ST --> L[일부 버전은 longterm 지정]
    L --> D[배포판 커널<br/>선택·패치·빌드]
```

정식 릴리스 뒤의 유지보수는 stable 팀이 맡아 x.y.z 형식의 갱신판을 낸다. stable에 들어가는 수정은 중요한 버그 수정이어야 하고 mainline에 먼저 반영되어 있어야 한다.[^process] 일부 버전은 longterm 커널로 지정되어 더 오래 지원되는데, 어떤 버전을 longterm으로 할지는 정해진 규칙이 아니라 유지할 관리자가 있는지에 따라 정한다.[^process]

## 7. 배포판 커널과 버전 번호

배포판은 커널을 그대로 쓰지 않고 한 버전을 골라 오래 유지하면서 수정을 더한다. Ubuntu 22.04 LTS는 처음 출시될 때 5.15 커널을 기본(GA) 커널로 쓰고, 22.04.5부터는 6.8 커널을 HWE(Hardware Enablement) 커널로 함께 제공한다.[^ubuntu-kernel] 따라서 "Ubuntu 22.04"라는 배포판 버전만으로는 실제 커널을 알 수 없고 `uname -r`을 확인해야 한다.

Red Hat 계열은 새 버전으로 올리는 대신 최신 버전의 수정만 골라 기존 버전에 적용하는 백포트(backport)를 기본 방식으로 쓴다. Red Hat은 이 때문에 패키지의 버전 번호만 보고 어떤 수정이 들어 있는지 판단할 수 없다고 설명한다.[^backport] 커널도 같은 방식으로 관리되므로, 버전 번호가 낮아 보여도 새 기능이나 수정이 들어 있을 수 있다.

## 8. 작성 언어와 라이선스

Linux 커널은 C 언어로 작성되며, 보통 gcc의 GNU C11 방언(`-std=gnu11`)으로 컴파일하고 clang도 지원한다.[^lang] 커널 문서에는 커널 안에서 Rust를 사용하는 방법을 다루는 별도 문서 묶음도 있다.[^rust]

커널의 라이선스는 `GPL-2.0 WITH Linux-syscall-note`이다. GPL 버전 2만 적용되고, 시스템 호출을 통해 커널을 쓰는 사용자 프로그램은 커널의 파생물로 보지 않는다는 예외 조항이 붙어 있다.[^copying][^syscall-note] GPL은 복사본을 전달하는 행위에 요금을 받는 것을 허용하고, 바이너리를 배포할 때는 대응하는 소스 코드를 함께 제공하도록 한다.[^gpl2] GNU 프로젝트도 자유 소프트웨어의 "free"는 가격이 아니라 자유를 뜻하며 재배포자가 요금을 받는 것을 권장한다고 설명한다.[^selling] 상용 배포판이 유료로 판매되는 것과 소스 공개 의무는 서로 충돌하지 않는다.

## 9. 서버 이전에서 커널을 확인하는 이유

서버를 디스크째 복제하면 커널 파일도 디스크와 함께 옮겨진다. 그래서 커널이 중요한 이유는 "옮긴 뒤 프로그램이 실행되는지"가 아니라 아래 두 지점이다.

1. 소스 쪽 변경 추적: 블록 단위로 바뀐 영역을 추적하는 도구는 보통 커널 모듈을 소스 서버에 올린다. 모듈은 실행 중인 커널과 vermagic이 맞아야 하므로 지원하지 않는 커널이면 설치 단계에서 실패한다.
2. 타겟 쪽 부팅: 새 환경의 가상 디스크와 NIC를 다루는 드라이버(KVM 계열이면 virtio)가 커널과 initramfs에 들어 있어야 부팅 중 루트 디스크를 찾을 수 있다. initramfs는 커널이 부팅할 때 루트 파일시스템으로 풀어 쓰는 cpio 압축 파일이며,[^initramfs] dracut 같은 도구로 다시 만들 때 필요한 드라이버를 추가할 수 있다.[^dracut]

자세한 설명은 [[블록 복제 도구가 커널 버전에 민감한 이유]]에서 다룬다.

## 10. 관련 문서와 출처

- [[Linux]], [[Linux Structure|Linux 구조]], [[Program and Process|프로그램과 프로세스]], [[Bootloader|부트로더]]
- [[블록 복제 도구가 커널 버전에 민감한 이유]], [[Replication Levels|복제 계층]], [[Snapshot|스냅샷]]
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [The Linux Kernel Archives — About Linux Kernel](https://www.kernel.org/linux.html)

[^vermagic]: Linux 커널 소스, [include/linux/vermagic.h](https://github.com/torvalds/linux/blob/master/include/linux/vermagic.h). `VERMAGIC_STRING`의 구성.
[^module-c]: Linux 커널 소스, [kernel/module/main.c](https://github.com/torvalds/linux/blob/master/kernel/module/main.c). `check_modinfo()`가 vermagic이 다르면 적재를 거부하는 부분.
[^dattobd]: Datto, [dattobd README](https://github.com/datto/dattobd/blob/main/README.md). 특정 시점 스냅샷과 증분 변경 추적을 하는 오픈 소스 커널 모듈.
[^dattobd-install]: Datto, [dattobd INSTALL](https://github.com/datto/dattobd/blob/main/INSTALL.md). DKMS 패키지와 `kernel-devel-$(uname -r)` 설치 안내.
[^stable-api]: Greg Kroah-Hartman, [The Linux Kernel Driver Interface](https://docs.kernel.org/process/stable-api-nonsense.html). 커널 저장소의 `Documentation/process/stable-api-nonsense.rst` 원문으로 확인했다.
[^process]: Linux Kernel Documentation, [How the development process works](https://docs.kernel.org/process/2.Process.html). mainline, stable 팀, longterm 커널 선정. 커널 저장소의 `Documentation/process/2.Process.rst` 원문으로 확인했다.
[^conclave]: Linux Kernel Documentation, [Linux kernel project continuity](https://github.com/torvalds/linux/blob/master/Documentation/process/conclave.rst). 관리자 수, mainline 반영 담당, 승계 절차.
[^ubuntu-kernel]: Canonical, [Ubuntu kernel lifecycle and enablement stack](https://ubuntu.com/kernel/lifecycle). 22.04.0 LTS의 5.15 커널과 22.04.5 LTS(HWE)의 6.8 커널.
[^backport]: Red Hat, [Security Backporting Practice](https://access.redhat.com/security/updates/backporting). 백포트의 정의와 버전 번호로 판단할 수 없다는 설명.
[^lang]: Linux Kernel Documentation, [Programming Language](https://docs.kernel.org/process/programming-language.html). 커널 저장소의 `Documentation/process/programming-language.rst` 원문으로 확인했다.
[^rust]: Linux Kernel Documentation, [Rust](https://docs.kernel.org/rust/index.html). 커널 저장소의 `Documentation/rust/index.rst` 원문으로 확인했다.
[^copying]: Linux 커널 소스, [COPYING](https://github.com/torvalds/linux/blob/master/COPYING). `GPL-2.0 WITH Linux-syscall-note`.
[^syscall-note]: Linux 커널 소스, [LICENSES/exceptions/Linux-syscall-note](https://github.com/torvalds/linux/blob/master/LICENSES/exceptions/Linux-syscall-note). 시스템 호출로 커널을 쓰는 사용자 프로그램은 파생물이 아니라는 문구.
[^gpl2]: Linux 커널 소스, [LICENSES/preferred/GPL-2.0](https://github.com/torvalds/linux/blob/master/LICENSES/preferred/GPL-2.0). 1조의 복사 전달 요금, 3조의 소스 코드 동반 조건.
[^selling]: GNU Project, [Selling Free Software](https://www.gnu.org/philosophy/selling.html).
[^initramfs]: Linux Kernel Documentation, [Ramfs, rootfs and initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html). 커널 저장소의 원문으로 확인했다.
[^dracut]: dracut, [dracut(8)](https://github.com/dracutdevs/dracut/blob/master/man/dracut.8.asc). `--add-drivers`와 `--hostonly` 옵션.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Compute 분류|Compute]]
