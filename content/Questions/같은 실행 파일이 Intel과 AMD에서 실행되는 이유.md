---
title: 같은 실행 파일이 Intel과 AMD에서 실행되는 이유
type: question
domain: Compute
tags:
  - 질문
  - CPU
  - ISA
aliases:
  - ISA와 마이크로아키텍처
  - x86과 ARM 실행 파일 호환성
parent:
status: growing
lang: ko
created: 2026-12-16
updated: 2026-12-16
resolved: true
resolved_at: 2026-12-16
---

## 목차

- [[#질문|질문]]
- [[#해답|해답]]
- [[#0과 1에서 기계어까지|0과 1에서 기계어까지]]
- [[#ISA와 마이크로아키텍처의 구분|ISA와 마이크로아키텍처의 구분]]
- [[#ARM에서 실행되지 않는 이유와 대안|ARM에서 실행되지 않는 이유와 대안]]
- [[#클라우드와 가상화로의 연결|클라우드와 가상화로의 연결]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

Intel CPU용으로 만든 Windows `.exe`는 왜 AMD CPU에서도 그대로 실행되고, Apple M 시리즈나 ARM 서버에서는 그대로 실행되지 않는가?

배경은 다음과 같다. 컴퓨터는 결국 0과 1을 처리한다는 설명에서 출발해, 그 비트가 어떻게 CPU 명령이 되고 그 위에 운영체제와 애플리케이션이 쌓이는지 따라가다 보면, 서로 다른 회사가 만든 CPU가 같은 프로그램을 실행할 수 있는 근거가 무엇인지라는 질문에 이르게 된다.

## 해답

Intel과 AMD의 x86-64 CPU는 같은 명령어 집합(ISA, Instruction Set Architecture)을 따르기 때문이다. 실행 파일 안의 기계어는 ISA가 정한 인코딩과 의미를 따르며, 각 CPU는 그 명령을 자기 내부 구조에 맞게 해석해 실행한다. ARM 계열 CPU는 ISA 자체가 다르므로 같은 바이트를 같은 명령으로 해석하지 않는다.

쉽게 설명하면 ISA는 소프트웨어와 CPU 사이의 계약이고, 그 계약을 어떻게 이행할지는 각 제조사의 설계에 맡겨져 있다.

## 0과 1에서 기계어까지

CPU 안의 연산은 논리 회로로 구현된다. 1비트 반가산기(half adder)는 두 입력의 XOR로 합(sum)을, AND로 자리올림(carry)을 만든다. 이런 회로를 이어 붙인 가산기와 레지스터, 제어 회로가 명령 실행의 기반이 된다.

실행 파일에 저장된 것은 이런 회로를 움직이는 명령의 바이트열이다. x86 예시는 다음과 같다.[^sdm2]

| 바이트 | 어셈블리 | 의미 |
| --- | --- | --- |
| `B8 01 00 00 00` | `mov eax, 1` | `B8`은 EAX에 32비트 즉시값을 넣는 opcode, 뒤 4바이트는 little-endian으로 저장한 값 1 |
| `83 C0 01` | `add eax, 1` | `83`은 8비트 즉시값 연산, ModRM `C0` = `11 000 000`(레지스터 모드, `/0`=ADD, 대상 EAX), 마지막 `01`이 더할 값 |

이 바이트의 의미를 정하는 것이 ISA이다. 같은 `B8`이라도 다른 ISA의 CPU에서는 전혀 다른 명령이거나 유효하지 않은 명령이다.

명령어 위에는 여러 계층이 쌓인다. 예를 들어 마우스 클릭이 애플리케이션에 도달하는 흐름은 다음과 같이 단순화할 수 있다.

```mermaid
flowchart LR
    M["마우스<br/>USB HID 리포트"] --> I["인터럽트"]
    I --> D["드라이버"]
    D --> OS["운영체제<br/>입력 처리"]
    OS --> W["윈도 메시지<br/>WM_LBUTTONDOWN 0x0201"]
    W --> A["애플리케이션"]
```

Windows는 왼쪽 버튼 누름·뗌·더블클릭을 각각 `WM_LBUTTONDOWN`(0x0201), `WM_LBUTTONUP`(0x0202), `WM_LBUTTONDBLCLK`(0x0203) 메시지로 전달한다.[^wm] 네트워크에서도 TCP 헤더의 플래그 비트가 SYN(0x02), ACK(0x10) 같은 값으로 연결 상태를 표현한다.[^tcp] 각 계층은 정해진 위치의 비트에 의미를 부여한 약속이라는 점에서 같다.

## ISA와 마이크로아키텍처의 구분

CPU 설계는 두 층으로 나누어 볼 수 있다.

- ISA 설계: 명령어의 인코딩, 레지스터, 동작 의미를 정의한다. x86은 Intel이 만들었고, 64비트 확장인 x86-64(AMD64)는 AMD가 설계했다.[^amd] ARM 아키텍처는 Arm이 정의한다.[^arm]
- 마이크로아키텍처 설계: 같은 ISA를 실제 회로로 구현하는 방식이다. 파이프라인, 캐시, 분기 예측, 명령을 내부 micro-op로 바꾸는 디코더가 여기에 속한다.

Intel과 AMD CPU는 마이크로아키텍처가 서로 다르지만 같은 x86-64 ISA를 구현한다. 따라서 같은 기계어를 받아 각자의 하드웨어 디코더로 내부 micro-op로 바꿔 실행하고, 결과는 ISA가 정한 대로 같게 나온다.[^sdm1] 내부 구현이 다르므로 같은 프로그램이라도 성능은 다를 수 있다. 이 구분은 [[CPU]] 문서의 ISA와 내부 구현 설명과 같다.

조건도 있다. 같은 x86-64 CPU라도 AVX-512 같은 확장 명령의 지원 여부는 제품마다 다르다. 프로그램은 CPUID 명령으로 지원 기능을 확인하고 실행 경로를 고를 수 있다.[^sdm2] 또한 `.exe`가 실행되려면 CPU뿐 아니라 운영체제(Windows의 PE 형식과 API)도 맞아야 한다.

## ARM에서 실행되지 않는 이유와 대안

Apple M 시리즈와 AWS Graviton은 Arm 아키텍처(arm64)를 구현한다. x86-64 기계어를 arm64 CPU가 직접 해석할 수 없으므로 두 가지 방법을 쓴다.

| 방법 | 동작 | 특징 |
| --- | --- | --- |
| 재컴파일 | 소스 코드를 arm64 대상으로 다시 [[Compilation|컴파일]] | 네이티브 실행. 소스와 의존성이 arm64를 지원해야 함 |
| 소프트웨어 변환 | x86-64 명령을 arm64 명령으로 번역해 실행 | 기존 바이너리를 그대로 사용. 번역 비용으로 성능이 낮아질 수 있음 |

Apple의 Rosetta는 x86_64 코드만 있는 Mac 앱을 Apple silicon에서 번역해 실행하며, Apple은 이를 네이티브 버전의 대체가 아닌 전환 기간의 수단으로 설명한다.[^rosetta] Windows on Arm은 x86·x64 명령 블록을 Arm64 명령으로 JIT 컴파일하고, 번역한 코드를 캐시해 재실행 비용을 줄인다.[^woa]

## 클라우드와 가상화로의 연결

AWS Graviton 인스턴스에서 컨테이너를 실행하려면 arm64용 이미지가 필요하다. x86_64 이미지는 arm64 호스트에서 실행되지 않으므로 의존성의 arm64 지원 여부를 먼저 확인하고, 필요하면 아키텍처별 이미지를 하나의 manifest로 묶은 multi-arch 이미지를 만든다.[^graviton]

가상화도 같은 계약의 관점에서 볼 수 있다. VM의 게스트 운영체제는 표준 x86 CPU라는 계약을 보고, [[Hypervisor|하이퍼바이저]]는 그 뒤의 실제 호스트 구성을 감춘다. 이것은 이해를 돕는 비유이며, 하드웨어 가상화에서 게스트 명령은 대부분 같은 ISA의 물리 CPU에서 직접 실행된다는 점이 소프트웨어 변환과 다르다(작성자 정리).

## 흔한 오해

- **Intel과 AMD 사이에는 운영체제나 별도 소프트웨어의 번역 계층이 있다**: 소프트웨어 번역은 필요 없다. 두 CPU가 같은 ISA를 구현하므로 기계어를 그대로 받고, 내부 micro-op로의 변환은 각 CPU의 하드웨어 디코더가 수행한다.
- **같은 ISA면 성능도 같다**: ISA는 결과의 의미만 정한다. 성능은 파이프라인, 캐시, 분기 예측 같은 마이크로아키텍처에 따라 달라진다.
- **ARM에서 x86 프로그램이 실행되면 CPU가 x86을 지원하는 것이다**: Rosetta나 Windows on Arm 같은 소프트웨어가 명령을 arm64로 번역한 결과이며, 번역 비용이 생길 수 있다.

## 관련 문서

- [[CPU]] · [[Compilation]] · [[Program and Process|프로그램과 프로세스]]
- [[Virtualization]] · [[Hypervisor]] · [[Virtual Machine]]
- 관련 질문: [[하이퍼바이저의 물리 자원 분배 원리]]

## 출처

[^sdm1]: Intel, [Software Developer Manual, Volume 1: Basic Architecture](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), Chapter 2의 명령 처리와 micro-op 설명.
[^sdm2]: Intel, [Software Developer Manual, Volume 2: Instruction Set Reference](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), MOV(`B8+rd id`), ADD(`83 /0 ib`), ModR/M 인코딩, CPUID.
[^amd]: AMD, [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/search/documentation/hub.html), Volume 1 개요의 AMD64 아키텍처 설명.
[^arm]: Arm, [Learn the architecture: Introducing the Arm architecture](https://developer.arm.com/documentation/102404/latest/).
[^wm]: Microsoft Learn, [WM_LBUTTONDOWN message](https://learn.microsoft.com/windows/win32/inputdev/wm-lbuttondown), [WM_LBUTTONUP](https://learn.microsoft.com/windows/win32/inputdev/wm-lbuttonup), [WM_LBUTTONDBLCLK](https://learn.microsoft.com/windows/win32/inputdev/wm-lbuttondblclk).
[^tcp]: IETF, [RFC 9293 Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293), §3.1 Header Format.
[^rosetta]: Apple Developer, [About the Rosetta translation environment](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment).
[^woa]: Microsoft Learn, [How emulation works on Arm](https://learn.microsoft.com/windows/arm/apps-on-arm-x86-emulation).
[^graviton]: AWS, [AWS Graviton Getting Started: Containers](https://github.com/aws/aws-graviton-getting-started/blob/main/containers.md).

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
