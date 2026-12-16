---
title: 네트워크는 bit, 저장장치는 Byte로 표기하는 이유
type: question
domain: Networking
tags:
  - 질문
  - 단위
  - Networking
aliases:
  - Mbps와 MB/s의 차이
  - bps와 Byte의 환산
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
- [[#전송은 bit 단위로 일어난다|전송은 bit 단위로 일어난다]]
- [[#저장은 Byte 단위로 주소를 매긴다|저장은 Byte 단위로 주소를 매긴다]]
- [[#저장장치 인터페이스의 표기|저장장치 인터페이스의 표기]]
- [[#환산 방법|환산 방법]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

인터넷 회선은 1 Gbps처럼 bit로, 파일과 디스크는 1 GB처럼 Byte로 표기하는 이유는 무엇인가?

배경은 다음과 같다. 1 Gbps 회선이면 1 GB 파일이 1초에 받아질 것 같지만 실제로는 8초 이상 걸린다. 두 분야가 서로 다른 단위를 쓰는 이유를 알면 이런 착각을 피할 수 있다.

## 해답

선로는 신호를 한 번에 하나씩 순서대로 보내므로 전송 속도를 bit/s로 세는 것이 자연스럽고, 메모리와 저장장치는 Byte 단위로 주소를 매기고 읽고 쓰므로 크기를 Byte로 센다. 즉 "선로의 속도는 bit, 저장된 양은 Byte"라는 관행이다. 둘 사이를 오갈 때는 8배 차이를 환산해야 한다.

## 전송은 bit 단위로 일어난다

직렬(serial) 통신은 한 선로에서 신호 상태를 시간 순서대로 바꿔 데이터를 보낸다. 선로가 얼마나 빨리 상태를 바꾸고 한 번에 몇 bit를 싣는지가 성능을 정하므로, 통신 분야는 처음부터 bit/s와 baud를 기준으로 썼다.[^bitrate] 또한 선로에서 오가는 것은 사용자 데이터만이 아니다. 동기화 신호, 부호화를 위한 추가 bit, 프레임 간격처럼 Byte 경계와 맞지 않는 요소가 함께 실리므로 bit 단위가 더 정확하다.

## 저장은 Byte 단위로 주소를 매긴다

현대 컴퓨터는 메모리의 각 Byte에 주소를 붙인다. 저장장치도 512 Byte나 4,096 Byte 섹터 단위로 읽고 쓰며, 파일 크기도 Byte로 센다. 글자 하나, 픽셀 색 성분 하나처럼 데이터의 기본 단위가 Byte에 맞춰져 있어 크기를 Byte로 표시한다. IPv4 주소도 패킷 안에서는 4 Byte로 다룬다.[^rfc791]

## 저장장치 인터페이스의 표기

저장장치라도 "선로" 부분은 bit로 표기한다. SATA 3의 6 Gb/s, PCIe 레인의 GT/s가 그 예이다. 반대로 같은 장치의 읽기 성능은 MB/s로 표기한다. 단위를 보면 그 숫자가 연결 선로의 속도인지, 실제로 옮긴 데이터 양인지 구분할 수 있다.[^sata]

## 환산 방법

`Byte/s = bit/s ÷ 8`

| 회선 속도 | 단순 환산 | 실제 기대 (TCP, MTU 1,500 기준 대략) |
| --- | --- | --- |
| 100 Mbps | 12.5 MB/s | 약 11.8 MB/s |
| 1 Gbps | 125 MB/s | 약 118 MB/s |
| 10 Gbps | 1,250 MB/s | 약 1,180 MB/s |

실제 기대값은 Ethernet·IP·TCP 헤더와 프레임 간격을 뺀 약 94.9% 효율로 계산한 상한이다. 계산 근거는 [[Throughput]]에 있다. 여기에 종단 장비 성능과 혼잡이 더해지면 더 낮아질 수 있으며, 그 요인은 [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]에서 다룬다. 시간 단위 환산(`Mbps × 0.45 ≈ GB/시간`)은 [[Bandwidth]]에 있다.

## 흔한 오해

- **1 Gbps면 1 GB 파일을 1초에 받는다**: 1 GB = 8 Gb이므로 이론상 최소 8초이고 실제로는 그보다 길다.
- **Mbps와 MB/s는 표기만 다르다**: 소문자 b는 bit, 대문자 B는 Byte로 8배 차이이다.
- **네트워크 속도의 G는 1,024 기준이다**: 네트워크 속도는 십진이므로 1 Gbps = 10⁹ bit/s이다. 이진 접두어는 [[Data Units]]에서 다룬다.

## 관련 문서

- [[Data Units]] · [[Bandwidth]] · [[Throughput]] · [[NIC]] · [[Disk]]
- 관련 질문: [[1 TB 디스크가 OS에서 약 931 GiB로 보이는 이유]] · [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]

## 출처

[^bitrate]: Wikipedia, [Bit rate](https://en.wikipedia.org/wiki/Bit_rate), 비트 전송률과 심볼 속도의 관계 (2차 자료).
[^rfc791]: IETF, [RFC 791 Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), §3.1 헤더 형식.
[^sata]: Wikipedia, [SATA](https://en.wikipedia.org/wiki/SATA), SATA 리비전별 6 Gb/s 링크 속도 (2차 자료).

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
