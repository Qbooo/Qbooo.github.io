---
title: 회선이 1 Gbps인데 먼 거리 복제가 느린 이유
type: question
domain: Networking
tags:
  - 질문
  - Networking
  - TCP
  - 성능
aliases:
  - 원거리 전송이 느린 이유
  - Long Fat Network
  - 대역폭-지연 곱과 복제 속도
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
- [[#창 크기와 RTT가 정하는 상한|창 크기와 RTT가 정하는 상한]]
- [[#회선을 채우는 데 필요한 양, BDP|회선을 채우는 데 필요한 양, BDP]]
- [[#손실이 원거리에서 더 큰 영향을 주는 이유|손실이 원거리에서 더 큰 영향을 주는 이유]]
- [[#원인을 나누어 확인하는 방법|원인을 나누어 확인하는 방법]]
- [[#개선 방법|개선 방법]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

같은 1 Gbps 회선인데 가까운 서버로 복제하면 빠르고, 수천 km 떨어진 서버로 복제하면 훨씬 느린 이유는 무엇인가?

배경은 다음과 같다. 서버 마이그레이션이나 DR 복제의 일정을 세울 때 `데이터 크기 × 8 ÷ 회선 속도`로 전송 시간을 계산하면 거리와 상관없이 같은 값이 나온다. 그런데 실제로는 원거리 구간에서 TCP 연결 하나의 속도가 회선 속도에 한참 못 미치는 경우가 많다. 회선 대역폭 외에 거리에 따라 달라지는 요소가 무엇인지 알아야 일정과 구성을 올바르게 잡을 수 있다.

## 해답

TCP 연결 하나의 처리량은 회선 대역폭이 아니라 `창 크기 ÷ RTT`와 손실률로 제한된다. 거리가 멀면 RTT가 길어지므로, 창 크기가 [[TCP Window|대역폭-지연 곱(BDP)]]보다 작거나 경로에 손실이 조금이라도 있으면 연결 하나의 처리량이 회선 속도보다 크게 낮아진다. 같은 1 Gbps 회선이라도 RTT 1 ms에서는 창 125 KB로 회선을 채울 수 있지만, RTT 150 ms에서는 약 18.75 MB의 창이 필요하다.

![창 크기가 BDP보다 작을 때, 같을 때, 클 때 선로와 라우터 버퍼의 상태를 비교한 그림](../assets/tcp-window-bdp.png)

BOwiki 자체 제작 개념도. 패킷 수와 버퍼 크기는 개념을 보여 주기 위한 것이며 실제 값이 아니다.

## 창 크기와 RTT가 정하는 상한

TCP 송신 측은 ACK를 받기 전에 창 크기만큼만 보낼 수 있다. RTT 한 번에 창 하나만큼 보내므로 연결 하나의 처리량은 대략 `창 크기 ÷ RTT`를 넘지 못한다.[^rfc6349]

| 구간(가상 예시) | RTT | 창 4 MB일 때 처리량 상한 |
| --- | --- | --- |
| 같은 데이터센터 | 1 ms | 회선 속도(1 Gbps)에 도달 |
| 국내 원거리 | 10 ms | 회선 속도(1 Gbps)에 도달 |
| 대륙 간 | 150 ms | 약 213 Mbps |

RTT는 [[Latency|전파 지연]]에 따라 거리에 비례해 늘어난다. 광섬유는 100 km 왕복에 약 1 ms가 걸리므로, 대륙 간처럼 수천 km 떨어진 구간은 경로 장비를 거치는 시간까지 더해 RTT가 100 ms를 넘기 쉽다. 위 표의 구간 이름과 RTT는 이해를 돕기 위한 가상 예시이다.

## 회선을 채우는 데 필요한 양, BDP

회선을 끝까지 쓰려면 RTT 동안 보낼 수 있는 양, 즉 `대역폭 × RTT`만큼을 ACK 없이 보내 두어야 한다. 이 값이 BDP이다.[^rfc7323]

- 1 Gbps × 1 ms = 1,000,000 bit ≈ 125 KB
- 1 Gbps × 150 ms = 150,000,000 bit ≈ 18.75 MB

창이 BDP보다 작으면 ACK를 기다리는 동안 선로가 빈다. TCP 헤더의 Window 필드는 16 bit라 Window Scale 옵션 없이는 64 KiB가 최대이고, 운영체제의 자동 조정 상한이 BDP보다 작아도 같은 문제가 생긴다.[^rfc7323][^sysctl]

이 관계는 빨대로 물을 보내는 상황에 비유할 수 있다. A가 물을 한 모금씩 불어 보내고, B는 물을 받을 때마다 신호를 돌려보낸다. 빨대 길이가 거리(RTT), 1초에 부는 모금 수가 대역폭, 신호를 받기 전에 불어도 되는 모금 수가 창, 빨대를 가득 채우는 물의 양이 BDP이다. 빨대가 길어지면 같은 약속(창)으로는 빨대의 일부만 채우고 신호를 기다리게 된다. 이 비유는 데이터와 ACK가 실제로는 반대 방향의 전송로로 따로 간다는 점, 패킷은 연속된 물이 아니라 따로따로 이동한다는 점을 나타내지 못한다. 자세한 설명은 [[TCP Window]]에 있다.

## 손실이 원거리에서 더 큰 영향을 주는 이유

창을 충분히 키워도 경로에서 손실이 생기면 혼잡 제어가 혼잡 창을 줄인다. Mathis 등의 모델에 따르면 손실이 가벼운 정상 상태에서 연결 하나의 처리량은 대략 다음과 같다.[^mathis][^rfc3649]

```text
처리량 ≈ (MSS ÷ RTT) × (1.2 ÷ √p)
```

MSS 1,460 Byte, RTT 100 ms로 계산하면 손실률 0.01%에서 약 14 Mbps, 1%에서 약 1.4 Mbps이다. RTT 1 ms라면 같은 손실률에서 처리량이 100배 높다. 즉 처리량이 RTT에 반비례하므로, 가까운 구간에서는 거의 드러나지 않던 작은 손실이 원거리 구간에서는 처리량을 크게 낮춘다. 회선 대역폭은 이 식에 들어 있지 않으므로 회선을 늘려도 연결 하나의 처리량은 거의 변하지 않는다. 이 모델은 최신 혼잡 제어 알고리즘의 동작을 그대로 나타내지 않는 근사이다. 손실 원인은 [[Packet Loss]]에서 다룬다.

## 원인을 나누어 확인하는 방법

병목이 연결 단위의 한계인지, 회선이나 종단 장비의 한계인지 구분해야 대책이 정해진다.

1. **RTT 측정**: `ping`으로 최소 RTT를 재고 `대역폭 × RTT`로 BDP를 계산한다.
2. **창 설정 확인**: 송수신 호스트의 Window Scaling 사용 여부와 자동 조정 상한(Linux의 `net.ipv4.tcp_rmem`, `tcp_wmem` 세 번째 값)이 BDP 이상인지 확인한다.[^sysctl]
3. **연결 수에 따른 비교**: `iperf3 -P 1`과 `iperf3 -P 8`의 결과를 비교한다. 병렬 연결의 합계가 크게 높으면 창이나 손실 같은 연결 단위의 한계이다.[^iperf3]
4. **손실 확인**: 재전송 통계와 인터페이스 카운터(`ip -s link`)로 손실이 어디서 생기는지 좁힌다.
5. **종단 장비 확인**: 디스크 읽기·쓰기, 암호화에 쓰는 CPU가 병목이 아닌지 확인한다. iperf3처럼 디스크를 쓰지 않는 측정과 실제 복제 속도를 비교하면 구분할 수 있다.

## 개선 방법

| 원인 | 방법 | 고려할 점 |
| --- | --- | --- |
| 창이 BDP보다 작음 | Window Scaling을 켜고 자동 조정 상한을 BDP 이상으로 올림 | 연결 수가 많으면 메모리 사용량이 늘어난다 |
| 연결 하나의 한계 | 복제 도구의 병렬 스트림 수를 늘림 | 공유 회선에서는 다른 트래픽의 몫이 줄어든다 |
| 경로의 손실 | 손실 구간을 찾아 해결하고, 손실에 덜 민감한 혼잡 제어 알고리즘을 검토 | 혼잡 제어 변경은 양쪽 운영체제와 정책을 확인한다 |
| 보낼 데이터 양 | 압축, 중복 제거, 변경분만 보내는 증분 동기화 | CPU를 더 쓰고, 이미 압축된 데이터는 줄지 않는다 |

증분 동기화로 보낼 양을 줄이는 방식은 [[Delta Sync]]에서, 이미 압축된 데이터가 더 줄지 않는 이유는 [[Data Compression]]에서 다룬다.

## 흔한 오해

- **회선을 늘리면 원거리 복제도 빨라진다**: 연결 하나의 처리량은 창과 RTT, 손실률로 제한되므로 회선만 늘리면 효과가 거의 없을 수 있다.
- **창을 크게 할수록 항상 좋다**: BDP를 넘는 창은 처리량을 더 올리지 못하고 경로 버퍼에 쌓여 지연과 손실을 늘린다.
- **ping이 잘 되면 전송도 빠르다**: ping은 RTT와 도달 여부만 보여 준다. 작은 손실률이나 창 설정 문제는 ping으로 드러나지 않는다.
- **속도 측정 사이트 결과로 복제 속도를 추정할 수 있다**: 속도 측정은 가까운 서버와 여러 연결을 쓰는 경우가 많아 원거리 연결 하나의 처리량과 다르다.

## 관련 문서

- [[TCP Window]] · [[Latency]] · [[Packet Loss]] · [[Bandwidth]] · [[Throughput]] · [[Delta Sync]]
- 관련 질문: [[1 Gbps 회선에서 실제 처리량이 낮은 이유]] · [[ping 값이 거리보다 크게 나오는 이유]] · [[패킷 손실이 TCP와 UDP에 주는 영향]] · [[서버 마이그레이션의 네트워크 준비와 전환 시점]]

## 출처

[^rfc6349]: IETF, [RFC 6349 Framework for TCP Throughput Testing](https://www.rfc-editor.org/rfc/rfc6349), 창 크기·RTT·BDP와 TCP 처리량.
[^rfc7323]: IETF, [RFC 7323 TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323), BDP가 64 KiB를 넘는 경로의 수신 창 한계와 Window Scale 옵션.
[^sysctl]: Linux Kernel Documentation, [IP Sysctl](https://docs.kernel.org/networking/ip-sysctl.html), `tcp_rmem`·`tcp_moderate_rcvbuf`·`tcp_window_scaling`.
[^mathis]: M. Mathis, J. Semke, J. Mahdavi, T. Ott, "The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm", ACM SIGCOMM Computer Communication Review 27(3), 1997, [DOI 10.1145/263932.264023](https://doi.org/10.1145/263932.264023).
[^rfc3649]: IETF, [RFC 3649 HighSpeed TCP for Large Congestion Windows](https://www.rfc-editor.org/rfc/rfc3649), 표준 TCP의 평균 혼잡 창 1.2/√p 세그먼트.
[^iperf3]: ESnet, [iperf3 Invoking](https://software.es.net/iperf/invoking.html), `-P` 병렬 스트림 옵션.

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
