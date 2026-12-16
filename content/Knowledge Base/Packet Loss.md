---
title: Packet Loss
type: knowledge
domain: Networking
tags: [Networking, 성능, TCP, UDP]
aliases: [패킷 손실, 패킷 유실, 손실률, 재전송, Head-of-line Blocking]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 손실이 생기는 위치와 원인|2. 손실이 생기는 위치와 원인]]
- [[#3. 손실의 확인|3. 손실의 확인]]
- [[#4. TCP의 손실 복구|4. TCP의 손실 복구]]
- [[#5. UDP와 실시간 애플리케이션의 손실 처리|5. UDP와 실시간 애플리케이션의 손실 처리]]
- [[#6. 손실률과 TCP 처리량|6. 손실률과 TCP 처리량]]
- [[#7. 관련 문서|7. 관련 문서]]
- [[#8. 출처|8. 출처]]

## 1. 개요

Packet Loss(패킷 손실)는 송신 측이 보낸 패킷이 수신 측 애플리케이션에 전달되지 못하고 경로 중간이나 종단 장비에서 버려지는 현상이다.

손실은 보낸 패킷 수 대비 잃어버린 패킷 수의 비율(손실률)로 나타낸다. 손실률이 같아도 영향은 전송 방식에 따라 다르다. TCP는 잃어버린 데이터를 다시 보내 결국 모두 전달하지만 그 과정에서 속도가 떨어지고, UDP는 다시 보내지 않으므로 애플리케이션이 빠진 데이터를 감수하거나 직접 보완한다.

## 2. 손실이 생기는 위치와 원인

| 위치 | 원인 | 특징 |
| --- | --- | --- |
| 경로 장비의 출력 버퍼 | 혼잡으로 버퍼가 가득 차서 새 패킷을 버림 | 가장 흔한 원인이다. 트래픽이 몰리는 시간에 늘어난다 |
| 수신 NIC와 호스트 | NIC의 수신 링 버퍼가 넘치거나 CPU가 패킷을 제때 가져가지 못함 | 회선에는 문제가 없어도 호스트에서 버려진다 |
| 물리 계층 | 케이블 불량, 커넥터 오염, 전자기 간섭으로 비트가 깨짐 | Ethernet은 FCS(CRC) 검사에 실패한 프레임을 버린다 |
| 무선 구간 | 간섭, 신호 약화, 여러 단말의 동시 송신 | 무선 구간 안에서 재전송한 뒤에도 실패하면 손실이 된다 |
| 속도 제한 장비 | Policing이 계약 속도를 넘은 패킷을 버림 | 버퍼에 쌓지 않으므로 순간적으로 손실이 몰린다 |
| 방화벽·보안 장비 | 정책에 맞지 않거나 상태 테이블에 없는 패킷을 버림 | 특정 포트나 방향에서만 손실이 생긴다 |
| MTU가 작은 구간 | 경로 MTU보다 큰 패킷을 단편화할 수 없어 버림 | 작은 패킷은 통과하고 큰 패킷만 사라진다 |

마지막 경우는 송신 측이 IP 헤더에 Don't Fragment를 표시하고 경로 MTU를 찾는 과정에서 생긴다. 중간 장비가 보내야 할 ICMP 오류 메시지가 방화벽에서 막히면 송신 측은 패킷이 왜 사라지는지 알 수 없다. 이런 구간을 black hole이라고 부른다.[^rfc1191][^rfc8899] 접속과 작은 응답은 되는데 큰 파일 전송이나 큰 응답만 멈춘다면 이 원인을 의심한다.

## 3. 손실의 확인

손실이 어느 구간에서 생기는지 좁히려면 종단 간 측정과 장비별 카운터를 함께 본다.

- **종단 간 손실률**: `ping`을 여러 번 보내 응답이 오지 않은 비율을 본다. 다만 일부 장비는 ICMP를 낮은 우선순위로 처리하므로 ping 손실이 곧 서비스 트래픽 손실이라고 단정하지 않는다.
- **호스트 인터페이스 카운터**: Linux에서는 `ip -s link`로 인터페이스의 송수신 통계를 본다.[^kstats]

```text
$ ip -s link show dev eth0
    RX:  bytes packets errors dropped  missed   mcast
    ...
    TX:  bytes packets errors dropped carrier collsns
    ...
```

`errors`가 늘면 CRC 오류처럼 프레임이 깨져 들어온 경우이므로 케이블과 포트를 의심한다. `dropped`나 `missed`, 커널 버전에 따라 표시되는 `overrun`이 늘면 프레임은 정상으로 도착했지만 수신 버퍼가 넘쳤거나 호스트가 제때 가져가지 못한 경우이다. 이때는 회선이 아니라 수신 호스트의 처리 성능, NIC 링 버퍼 크기, 인터럽트 분산을 점검한다. 위 출력은 열 이름을 보여 주기 위한 예시이며 도구 버전에 따라 열 구성이 다르다.

- **TCP 재전송 통계**: `ss -ti`나 `netstat -s`의 재전송 수가 늘면 경로 어딘가에서 손실이 생기고 있다는 뜻이다.

## 4. TCP의 손실 복구

TCP는 보내는 데이터에 순서 번호(sequence number)를 붙이고, 수신 측은 어디까지 순서대로 받았는지를 ACK로 알려 준다.[^rfc9293] 송신 측은 두 가지 방법으로 손실을 알아차린다.

1. **중복 ACK**: 중간 패킷 하나가 빠지면 수신 측은 그 뒤 패킷을 받을 때마다 같은 번호의 ACK를 반복해서 보낸다. 송신 측은 같은 ACK가 3번 더 오면 해당 패킷이 손실되었다고 보고 즉시 다시 보낸다(fast retransmit).[^rfc5681]
2. **재전송 타이머(RTO)**: 일정 시간 동안 ACK가 오지 않으면 다시 보낸다. RTO는 측정한 RTT로 계산하며, RTT를 아직 모를 때 초깃값은 1초이다.[^rfc6298]

손실을 알아챈 송신 측은 혼잡 창을 줄여 전송 속도를 낮춘다.[^rfc5681] 그래서 손실은 다시 보내는 시간만큼이 아니라 이후 전송 속도 전체에 영향을 준다.

TCP는 데이터를 보낸 순서대로 애플리케이션에 전달한다. 중간 패킷 하나가 빠지면 그 뒤에 도착한 패킷은 수신 버퍼에서 기다리고, 빠진 패킷이 재전송되어 도착한 뒤에야 한꺼번에 애플리케이션에 전달된다. 이렇게 앞의 데이터 하나 때문에 뒤의 데이터가 모두 기다리는 현상을 head-of-line blocking이라고 한다. 한 연결 위에서 여러 요청을 함께 보내는 프로토콜에서는 한 요청의 손실이 다른 요청까지 늦춘다. QUIC은 연결 안에 독립된 스트림을 두어 이 영향을 스트림 단위로 줄인다.[^rfc9000]

## 5. UDP와 실시간 애플리케이션의 손실 처리

UDP는 순서 번호, ACK, 재전송이 없으며 전달과 중복 방지를 보장하지 않는다.[^rfc768] 손실이 생기면 해당 데이터는 그대로 빠진다. 그 대신 앞의 데이터가 빠져도 뒤의 데이터는 기다리지 않고 바로 애플리케이션에 전달된다.

음성·영상 통화는 보통 UDP 위에서 RTP를 쓴다. RTP 헤더에는 순서 번호와 타임스탬프가 있어 수신 측이 손실과 순서 뒤바뀜을 알아낼 수 있다.[^rfc3550] 다시 보내 달라고 하지 않는 이유는 재전송된 음성이 도착할 즈음에는 이미 재생 시점이 지났기 때문이다. 대신 코덱이 빠진 구간을 앞뒤 소리로 추정해 채우는 패킷 손실 은닉(PLC, Packet Loss Concealment)을 쓴다.[^rfc6716]

| 구분 | TCP | UDP(+RTP 등) |
| --- | --- | --- |
| 손실 감지 | 중복 ACK, 재전송 타이머 | 애플리케이션이 순서 번호로 감지 |
| 손실 처리 | 다시 보내 모두 전달 | 다시 보내지 않음. 코덱이 은닉하거나 감수 |
| 손실의 결과 | 지연 증가, 전송 속도 감소 | 소리 끊김, 화면 깨짐 |
| 맞는 용도 | 파일 전송, 웹, DB 복제처럼 모든 데이터가 필요한 경우 | 통화, 실시간 방송, 게임 상태처럼 늦게 온 데이터가 쓸모없는 경우 |

정리하면 데이터를 하나도 빠짐없이 받아야 하면 TCP, 늦게 받느니 빠지는 편이 나으면 UDP를 쓴다.

## 6. 손실률과 TCP 처리량

손실이 혼잡 제어를 거쳐 TCP 처리량에 주는 영향은 Mathis 등이 1997년에 제시한 모델로 근사한다.[^mathis] 손실이 가볍고 재전송 타이머가 거의 발생하지 않는다는 가정에서, 연결 하나의 평균 혼잡 창은 약 1.2/√p개 세그먼트이다.[^rfc3649]

```text
처리량 ≈ (MSS ÷ RTT) × (1.2 ÷ √p)
```

MSS 1,460 Byte, RTT 100 ms로 계산하면 다음과 같다.

| 손실률 p | 연결 1개의 처리량 상한 (대략) |
| --- | --- |
| 0.01% (10,000개 중 1개) | 약 14 Mbps |
| 0.1% | 약 4.4 Mbps |
| 1% | 약 1.4 Mbps |

이 식에서 처리량은 RTT에 반비례하고 √p에 반비례한다. 손실률이 100배 늘면 처리량은 약 1/10로 줄고, 같은 손실률이라도 RTT가 긴 원거리 연결이 더 크게 영향을 받는다. 회선 대역폭은 식에 들어 있지 않다. 즉 손실이 있는 원거리 경로에서는 회선을 늘려도 연결 하나의 처리량이 거의 늘지 않는다. 이 모델은 CUBIC·BBR 같은 최신 혼잡 제어 알고리즘의 동작을 그대로 나타내지 않으므로 경향을 이해하는 근사로만 쓴다. 원거리 복제에 적용한 예는 [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]]에 있다.

## 7. 관련 문서

- [[Latency]] · [[Jitter]] · [[TCP Window]] · [[Throughput]] · [[NIC]] · [[Crosstalk]] · [[Firewall]]
- 관련 질문: [[패킷 손실이 TCP와 UDP에 주는 영향]] · [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]] · [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]

## 8. 출처

[^rfc1191]: IETF, [RFC 1191 Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191), Don't Fragment 비트와 ICMP를 이용한 경로 MTU 탐색.
[^rfc8899]: IETF, [RFC 8899 Packetization Layer Path MTU Discovery for Datagram Transports](https://www.rfc-editor.org/rfc/rfc8899), ICMP black hole과 packet black hole의 정의.
[^kstats]: Linux Kernel Documentation, [Interface statistics](https://docs.kernel.org/networking/statistics.html), `ip -s link` 출력과 rx_crc_errors·rx_over_errors·rx_missed_errors 등 카운터의 의미.
[^rfc9293]: IETF, [RFC 9293 Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293), 순서 번호, ACK, 재전송 타임아웃.
[^rfc5681]: IETF, [RFC 5681 TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681), 중복 ACK 3개에 의한 fast retransmit과 혼잡 창 감소.
[^rfc6298]: IETF, [RFC 6298 Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298), RTO 계산과 초깃값 1초.
[^rfc9000]: IETF, [RFC 9000 QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000), 스트림 단위 전달을 통한 head-of-line blocking 회피.
[^rfc768]: IETF, [RFC 768 User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768), 전달과 중복 방지를 보장하지 않는 데이터그램 전송.
[^rfc3550]: IETF, [RFC 3550 RTP: A Transport Protocol for Real-Time Applications](https://www.rfc-editor.org/rfc/rfc3550), RTP 헤더의 순서 번호와 타임스탬프.
[^rfc6716]: IETF, [RFC 6716 Definition of the Opus Audio Codec](https://www.rfc-editor.org/rfc/rfc6716), 4.4절 Packet Loss Concealment.
[^mathis]: M. Mathis, J. Semke, J. Mahdavi, T. Ott, "The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm", ACM SIGCOMM Computer Communication Review 27(3), 1997, [DOI 10.1145/263932.264023](https://doi.org/10.1145/263932.264023).
[^rfc3649]: IETF, [RFC 3649 HighSpeed TCP for Large Congestion Windows](https://www.rfc-editor.org/rfc/rfc3649), 표준 TCP의 응답 함수 w = 1.2/√p 세그먼트.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
