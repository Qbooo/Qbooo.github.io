---
title: Throughput
type: knowledge
domain: Networking
tags: [Networking, 성능]
aliases: [처리량, 실효 속도, Goodput]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 처리량과 Goodput|2. 처리량과 Goodput]]
- [[#3. 처리량을 정하는 요인|3. 처리량을 정하는 요인]]
- [[#4. 병목 구간|4. 병목 구간]]
- [[#5. 처리량의 측정|5. 처리량의 측정]]
- [[#6. 관련 문서|6. 관련 문서]]
- [[#7. 출처|7. 출처]]

## 1. 개요

Throughput(처리량)은 일정 시간 동안 실제로 전달이 완료된 데이터의 양으로, 링크의 최대 속도인 [[Bandwidth|대역폭]]과 달리 실제 측정값이다.

네트워크뿐 아니라 저장장치에서도 같은 말을 쓴다. 저장장치에서는 초당 읽고 쓴 데이터 양을 뜻하며 IOPS·지연과 함께 성능 지표로 쓰인다. 이 문서는 네트워크 전송의 처리량을 중심으로 설명하고, 저장장치 쪽은 [[Disk]]와 [[Block Storage]]를 참고한다.

## 2. 처리량과 Goodput

어느 계층에서 세는지에 따라 같은 전송도 값이 다르다. 헤더까지 포함해 선로에 실린 양을 세면 처리량이고, 헤더와 재전송을 빼고 애플리케이션이 실제로 받은 데이터만 세면 goodput이다.[^rfc6349]

Ethernet에서 MTU 1,500 Byte로 TCP 데이터를 보내는 경우를 계산하면 다음과 같다.

| 항목 | 크기 |
| --- | --- |
| 선로에서 프레임 1개가 차지하는 길이 | 1,538 Byte (preamble 8 + 헤더 14 + 페이로드 1,500 + FCS 4 + 프레임 간격 12) |
| 그중 IP·TCP 헤더 | 40 Byte (옵션 없는 경우) |
| 애플리케이션 데이터 | 1,460 Byte |
| 효율 | 1,460 ÷ 1,538 ≈ 94.9% |

따라서 1 Gbps 링크의 goodput 상한은 약 949 Mbps, 약 119 MB/s이다. TCP 타임스탬프 옵션 등을 쓰면 조금 더 낮아진다.[^ethernet]

## 3. 처리량을 정하는 요인

처리량은 회선 속도만으로 정해지지 않는다. 주요 요인은 다음과 같다.

- **프로토콜 오버헤드**: 위 계산처럼 헤더와 프레임 간격이 일부를 차지한다.
- **TCP 창과 왕복 지연**: TCP는 응답(ACK)을 받기 전에 보낼 수 있는 양이 정해져 있어, 처리량은 대략 `창 크기 ÷ RTT`를 넘지 못한다.[^rfc6349] 창이 64 KiB이고 RTT가 50 ms이면 약 10.5 Mbps가 상한이다. 큰 창을 쓰려면 window scaling이 필요하다.[^rfc7323]
- **혼잡과 손실**: 경로의 장비 버퍼가 차서 패킷이 버려지면 TCP는 손실을 혼잡 신호로 보고 전송 속도를 줄인다.[^rfc5681]
- **종단 장비**: 디스크 읽기·쓰기, CPU의 암호화와 패킷 처리, 단일 스레드 애플리케이션이 회선보다 느릴 수 있다. [[NIC]]의 큐와 offload 설정도 영향을 준다.
- **공유와 정책**: 같은 회선을 쓰는 다른 트래픽, 사업자의 속도 제한과 oversubscription이 처리량을 낮춘다.

## 4. 병목 구간

![송신 디스크부터 수신 디스크까지 여러 구간 중 가장 좁은 혼잡 구간이 종단 간 처리량을 정하는 예시](../assets/throughput-bottleneck.png)

BOwiki 자체 제작 개념도. 수치는 가상의 예시이며 실제 환경의 값이 아니다.

데이터는 송신 디스크에서 수신 디스크까지 여러 구간을 차례로 지난다. 종단 간 처리량은 이 가운데 가장 좁은 구간, 즉 병목(bottleneck)을 넘지 못한다. 병목은 고정되어 있지 않다. 시간대에 따라 혼잡한 구간이 바뀌고, 회선을 늘리면 다음으로 좁은 디스크나 CPU가 병목이 된다. 성능을 높이려면 먼저 현재 병목이 어디인지 측정으로 찾는다.

## 5. 처리량의 측정

iperf3 같은 도구는 메모리에서 데이터를 만들어 보내므로 디스크 영향을 빼고 네트워크 경로의 처리량을 잴 수 있다. 실제 파일 복사 속도는 여기에 디스크와 애플리케이션 영향이 더해진다. 두 값을 비교하면 병목이 네트워크인지 종단 장비인지 구분할 수 있다.

측정값을 읽을 때는 단위(bit/s와 Byte/s), 측정 계층(선로 기준인지 애플리케이션 기준인지), 측정 구간(평균인지 순간값인지), 동시 연결 수를 함께 확인한다. 연결 하나로 잰 값과 여러 연결로 잰 값은 크게 다를 수 있다.

## 6. 관련 문서

- [[Bandwidth]] · [[Latency]] · [[Data Units]] · [[TCP Window]] · [[Packet Loss]]
- [[NIC]] · [[Disk]] · [[Delta Sync]]
- 관련 질문: [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]

## 7. 출처

[^rfc6349]: IETF, [RFC 6349 Framework for TCP Throughput Testing](https://www.rfc-editor.org/rfc/rfc6349), TCP 처리량, BDP, 창 크기와 RTT의 관계.
[^ethernet]: Wikipedia, [Ethernet frame](https://en.wikipedia.org/wiki/Ethernet_frame), preamble·SFD·FCS·interpacket gap과 효율 계산 (2차 자료).
[^rfc7323]: IETF, [RFC 7323 TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323), Window Scale 옵션.
[^rfc5681]: IETF, [RFC 5681 TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681), 손실 감지 후 혼잡 창 감소.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
