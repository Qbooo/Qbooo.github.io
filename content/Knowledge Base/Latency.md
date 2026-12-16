---
title: Latency
type: knowledge
domain: Networking
tags: [Networking, 성능]
aliases: [지연, 지연 시간, 레이턴시, RTT, 왕복 시간, 전파 지연, Bufferbloat]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 편도 지연과 RTT|2. 편도 지연과 RTT]]
- [[#3. 지연의 네 가지 구성 요소|3. 지연의 네 가지 구성 요소]]
- [[#4. 거리로 계산하는 최소 지연|4. 거리로 계산하는 최소 지연]]
- [[#5. ping으로 보는 RTT|5. ping으로 보는 RTT]]
- [[#6. 부하 중 지연과 Bufferbloat|6. 부하 중 지연과 Bufferbloat]]
- [[#7. 지연의 허용 기준|7. 지연의 허용 기준]]
- [[#8. 지연에 민감한 애플리케이션|8. 지연에 민감한 애플리케이션]]
- [[#9. 대역폭과 지연의 차이|9. 대역폭과 지연의 차이]]
- [[#10. 관련 문서|10. 관련 문서]]
- [[#11. 출처|11. 출처]]

## 1. 개요

Latency(지연)는 데이터가 출발 지점에서 도착 지점까지 가는 데 걸리는 시간으로, 네트워크에서는 한 방향 지연이나 왕복 시간(RTT, Round-Trip Time)으로 나타낸다.

[[Bandwidth|대역폭]]이 한 번에 얼마나 많이 보낼 수 있는지를 나타낸다면, 지연은 보낸 데이터가 얼마나 빨리 도착하는지를 나타낸다. 두 값은 서로 다른 지표이며, 지연이 작아도 대역폭이 좁을 수 있고 대역폭이 넓어도 지연이 클 수 있다. 지연이 시간에 따라 얼마나 흔들리는지는 [[Jitter]]에서, 지연이 TCP 처리량에 주는 영향은 [[TCP Window]]에서 다룬다.

## 2. 편도 지연과 RTT

편도 지연(one-way delay)은 패킷이 송신 측에서 수신 측까지 한 방향으로 가는 시간이다. RTT는 요청이 상대에게 도착하고 그 응답이 다시 돌아올 때까지의 시간으로, 가는 방향의 편도 지연, 상대가 응답을 만드는 시간, 오는 방향의 편도 지연을 더한 값이다.

편도 지연을 정확히 재려면 양쪽 장비의 시계가 맞아야 한다. RTT는 보낸 쪽 한 대의 시계로 출발과 도착 시각을 비교하므로 측정이 쉽다. 그래서 일상적인 점검에서는 주로 RTT를 쓴다. 다만 가는 경로와 오는 경로가 다를 수 있으므로 RTT를 2로 나눈 값이 실제 편도 지연과 같다고 단정할 수는 없다.

## 3. 지연의 네 가지 구성 요소

패킷 하나가 한 구간을 지날 때의 지연은 보통 네 가지로 나눈다.[^delay]

![편도 지연의 네 가지 구성 요소를 부하가 없을 때와 회선이 가득 찼을 때로 비교한 막대 그림](../assets/latency-components.png)

BOwiki 자체 제작 개념도. 막대 길이는 구성 요소의 상대적인 크기를 보여 주기 위한 가상 예시이다.

| 구성 요소 | 뜻 | 결정 요인 | 예 |
| --- | --- | --- | --- |
| 전파 지연(propagation) | 신호가 매체를 따라 이동하는 시간 | 거리 ÷ 신호 속도 | 광섬유 1,000 km 편도 약 5 ms |
| 직렬화 지연(serialization) | 패킷의 모든 bit를 선로에 내보내는 시간 | 패킷 크기 ÷ 링크 속도 | 1,500 Byte를 1 Gbps로 약 12 µs, 10 Mbps로 약 1.2 ms |
| 처리 지연(processing) | 장비가 헤더를 읽고 경로를 정하는 시간 | 장비 성능, 기능(방화벽·암호화 등) | 장비와 기능에 따라 다름 |
| 대기 지연(queuing) | 출력 포트가 바쁠 때 버퍼에서 기다리는 시간 | 혼잡 정도와 버퍼 크기 | 혼잡이 없으면 0에 가깝고, 혼잡할수록 늘어남 |

전파 지연은 거리로 정해지므로 장비를 바꿔도 줄일 수 없다. 반면 대기 지연은 같은 경로에서도 시간대와 트래픽 양에 따라 크게 달라진다. 실제 경로는 여러 구간으로 이루어지므로 종단 간 지연은 구간별 지연을 모두 더한 값이다.

## 4. 거리로 계산하는 최소 지연

신호는 구리선과 광섬유 모두 진공에서의 빛보다 느린 약 2×10⁸ m/s로 진행하므로 1 km당 약 5 µs가 걸린다.[^vf] 이 값으로 거리만 고려한 최소 지연을 계산할 수 있다.

| 광섬유 거리 | 편도 전파 지연 | 왕복(RTT) 전파 지연 |
| --- | --- | --- |
| 1 km | 약 5 µs | 약 10 µs |
| 100 km | 약 0.5 ms | 약 1 ms |
| 1,000 km | 약 5 ms | 약 10 ms |
| 10,000 km | 약 50 ms | 약 100 ms |

이 표는 광섬유가 두 지점을 직선으로 잇는다고 가정한 하한값이다. 실제 케이블은 도로·철도·해저 경로를 따라 놓이고 여러 장비를 거치므로 실제 지연은 이보다 크다. 음성망 설계 자료에서는 장비와 우회 경로를 감안한 계획값으로 1 km당 약 6 µs를 쓰기도 한다.[^cisco-delay] 쉽게 기억하면 광섬유 100 km 왕복에 약 1 ms가 걸린다.

## 5. ping으로 보는 RTT

`ping`은 ICMP Echo 요청을 보내고 상대가 돌려준 Echo Reply가 도착할 때까지의 시간을 표시한다.[^rfc792] 따라서 ping 값은 편도 지연이 아니라 RTT이며, 상대 장비가 응답을 만드는 처리 시간도 포함한다.

```text
$ ping -c 3 example.com
64 bytes from ...: icmp_seq=1 ttl=56 time=31.8 ms
64 bytes from ...: icmp_seq=2 ttl=56 time=32.1 ms
64 bytes from ...: icmp_seq=3 ttl=56 time=31.9 ms
rtt min/avg/max/mdev = 31.8/31.9/32.1/0.1 ms
```

위 출력은 형식을 보여 주기 위한 예시이다. `time`이 각 요청의 RTT이고, 마지막 줄의 `min/avg/max`는 최솟값·평균·최댓값, `mdev`는 값이 흩어진 정도이다. 최솟값은 대기 지연이 가장 적었을 때의 값이므로 경로의 기본 지연에 가깝고, 최솟값과 최댓값의 차이가 크면 대기 지연이 자주 생기고 있다는 뜻이다. ping 값이 거리로 계산한 값보다 큰 이유는 [[ping 값이 거리보다 크게 나오는 이유]]에서 정리한다.

## 6. 부하 중 지연과 Bufferbloat

회선이 한가할 때 잰 지연(unloaded latency)과 큰 파일을 내려받거나 올리는 동안 잰 지연(loaded latency)은 다를 수 있다. 회선이 가득 차면 경로 장비의 출력 버퍼에 패킷이 쌓이고, 새로 들어온 패킷은 앞에 쌓인 양만큼 기다려야 하기 때문이다. 버퍼가 지나치게 커서 이 대기 시간이 크게 늘어나는 현상을 bufferbloat라고 한다. 버퍼가 커지면 손실은 줄지만 그만큼 지연이 늘어난다.[^rfc8290]

이를 줄이는 방법으로는 대기열의 길이를 보고 일찍 패킷을 버리거나 표시해서 송신 측이 속도를 줄이게 하는 AQM(Active Queue Management)이 있다. FQ-CoDel은 흐름별로 대기열을 나누고 대기 시간이 길어진 흐름의 패킷을 버려 지연을 낮게 유지하는 대표적인 방식이다.[^rfc8290] 일부 속도 측정 서비스가 부하가 없을 때의 지연과 부하 중 지연을 따로 보여 주는 것도 이 차이를 확인하기 위해서이다.

## 7. 지연의 허용 기준

어느 정도의 지연이 문제가 되는지는 애플리케이션에 따라 다르다. 공식적으로 많이 인용하는 기준은 다음과 같다.

| 기준 | 내용 | 출처 |
| --- | --- | --- |
| 화면 반응 | 0.1초 이내는 즉시 반응한다고 느끼고, 1초 이내는 흐름이 끊기지 않으며, 10초를 넘으면 사용자의 주의가 다른 데로 옮겨 간다 | Nielsen Norman Group[^nng] |
| 음성 통화의 편도 지연 | 0~150 ms는 대부분의 애플리케이션에 허용, 150~400 ms는 영향을 알고 쓰는 경우 허용, 400 ms 초과는 일반 망 계획에 부적합 | ITU-T G.114[^g114] |

화면 반응 기준은 사용자의 체감 시간 전체에 대한 것으로 네트워크 지연만 뜻하지 않는다. 서버 처리 시간과 화면 표시 시간까지 모두 포함한다. G.114는 대화형 음성 기준이므로 파일 전송이나 웹 페이지에 그대로 적용하지 않는다.

## 8. 지연에 민감한 애플리케이션

데이터 양은 적어도 지연에 민감한 애플리케이션이 있다.

- **음성·화상 통화**: 말을 주고받는 간격이 길어지면 대화가 겹친다. 지연뿐 아니라 지연의 변동([[Jitter]])과 손실도 품질에 영향을 준다.
- **온라인 게임**: 보내는 데이터는 플레이어의 입력과 상태처럼 작은 경우가 많아 대역폭은 크게 필요하지 않다. 대신 입력이 상대에게 늦게 도착하면 반응이 늦어진다. 실시간 전략 게임 *Age of Empires*의 개발자는 각 PC가 같은 시뮬레이션을 실행하고 유닛 상태 대신 플레이어의 명령만 주고받는 방식을 설명했다. 명령을 두 통신 턴 뒤에 실행하도록 예약해 20~1,000 ms로 흔들리는 인터넷 지연을 흡수했다.[^aoe] 이처럼 모든 참가자가 같은 순서로 같은 명령을 실행하는 방식을 lockstep이라고 부른다. 이 방식은 가장 느린 참가자의 지연이 전체 진행에 영향을 준다.
- **작은 요청을 여러 번 주고받는 작업**: 웹 페이지의 여러 리소스 요청, DB 조회의 왕복, 원격 파일 시스템의 메타데이터 조회는 요청 하나하나가 RTT만큼 기다린다. 요청 수가 많으면 대역폭이 넓어도 전체 시간이 길어진다.

## 9. 대역폭과 지연의 차이

회선 속도를 올리면 직렬화 지연은 줄지만 전파 지연은 그대로이다. 그래서 작은 요청을 여러 번 주고받는 작업이나 게임은 대역폭보다 지연의 영향을 크게 받는다. 선로 위에서 비트가 차지하는 길이와 물이 찬 관의 비유로 이 차이를 설명한 그림은 [[Bandwidth]]에 있다.

큰 데이터를 TCP로 보낼 때는 지연이 처리량에도 영향을 준다. TCP는 응답(ACK)을 기다리기 전에 보낼 수 있는 양이 정해져 있어 RTT가 길수록 같은 창 크기로 낼 수 있는 처리량이 줄어든다. 자세한 계산은 [[TCP Window]]와 [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]]에 있다.

## 10. 관련 문서

- [[Bandwidth]] · [[Throughput]] · [[Jitter]] · [[Packet Loss]] · [[TCP Window]] · [[Networking]]
- 관련 질문: [[ping 값이 거리보다 크게 나오는 이유]] · [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]] · [[1 Gbps 회선에서 실제 처리량이 낮은 이유]] · [[연결 거부와 시간 초과의 차이]]

## 11. 출처

[^delay]: Wikipedia, [Network delay](https://en.wikipedia.org/wiki/Network_delay), 처리·대기·전송(직렬화)·전파 지연의 구분 (2차 자료).
[^vf]: Wikipedia, [Velocity factor](https://en.wikipedia.org/wiki/Velocity_factor), 매체별 신호 전파 속도 (2차 자료).
[^cisco-delay]: Cisco, [Understanding Delay in Packet Voice Networks](https://www.cisco.com/c/en/us/support/docs/voice/voice-quality/5125-delay-details.html), 전파 지연 추정값 6 µs/km(G.114 인용)와 G.114 편도 지연 구간 표.
[^rfc792]: IETF, [RFC 792 Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792), Echo와 Echo Reply 메시지.
[^rfc8290]: IETF, [RFC 8290 The Flow Queue CoDel Packet Scheduler and Active Queue Management Algorithm](https://www.rfc-editor.org/rfc/rfc8290), bufferbloat와 지연 감소를 위한 대기열 관리.
[^nng]: Jakob Nielsen, [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/), Nielsen Norman Group. 1993년 *Usability Engineering* 5장 발췌.
[^g114]: ITU-T, [G.114 One-way transmission time](https://www.itu.int/rec/T-REC-G.114), 일반 망 계획에서 편도 400 ms를 넘지 않도록 권고. 0~150 ms, 150~400 ms, 400 ms 초과 구간의 설명은 위 Cisco 문서의 G.114 인용 표를 따랐다.
[^aoe]: Paul Bettner, Mark Terrano, [1500 Archers on a 28.8: Network Programming in Age of Empires and Beyond](https://www.gamedeveloper.com/programming/1500-archers-on-a-28-8-network-programming-in-age-of-empires-and-beyond), Game Developer(구 Gamasutra), 2001. 같은 시뮬레이션 실행, 명령만 교환, 두 통신 턴 뒤 실행.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
