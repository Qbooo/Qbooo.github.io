---
title: 1 Gbps 회선에서 실제 처리량이 낮은 이유
type: question
domain: Networking
tags:
  - 질문
  - Networking
  - 성능
aliases:
  - 회선 속도와 실제 속도의 차이
  - 속도 측정 결과가 낮은 이유
  - Traffic Shaping과 Policing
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
- [[#프로토콜 오버헤드|프로토콜 오버헤드]]
- [[#TCP의 왕복 대기|TCP의 왕복 대기]]
- [[#혼잡과 버퍼, 손실|혼잡과 버퍼, 손실]]
- [[#종단 장비와 공유 구간|종단 장비와 공유 구간]]
- [[#사업자의 속도 제한과 Oversubscription|사업자의 속도 제한과 Oversubscription]]
- [[#Shaping과 Policing|Shaping과 Policing]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

1 Gbps 회선을 쓰는데 실제 파일 전송이나 속도 측정 결과가 1 Gbps보다 낮게 나오는 이유는 무엇인가?

배경은 다음과 같다. 대역폭으로 전송 시간을 계산하면 `크기 × 8 ÷ 속도`로 바로 나오지만, 실제 전송은 그 시간보다 오래 걸린다. 서버 복제나 마이그레이션처럼 큰 데이터를 옮기는 일정을 세울 때 이 차이를 설명할 수 있어야 한다.

## 해답

1 Gbps는 링크가 낼 수 있는 최대 속도([[Bandwidth|대역폭]])이고, 실제로 전달되는 양([[Throughput|처리량]])은 헤더 같은 오버헤드, TCP가 응답을 기다리는 시간, 경로의 혼잡과 손실, 종단 장비의 성능, 다른 사용자와의 공유, 사업자의 속도 정책에 따라 그보다 낮아진다. 종단 간 처리량은 경로에서 가장 좁은 구간을 넘지 못한다.

![송신 디스크부터 수신 디스크까지 여러 구간 중 가장 좁은 혼잡 구간이 종단 간 처리량을 정하는 예시](../assets/throughput-bottleneck.png)

BOwiki 자체 제작 개념도. 수치는 가상의 예시이며 실제 환경의 값이 아니다.

## 프로토콜 오버헤드

선로에는 사용자 데이터뿐 아니라 Ethernet 프레임의 preamble·헤더·FCS·프레임 간격과 IP·TCP 헤더가 함께 실린다. MTU 1,500 Byte 기준으로 선로의 1,538 Byte 중 애플리케이션 데이터는 1,460 Byte이므로 효율은 약 94.9%이다. 따라서 아무 문제가 없어도 1 Gbps 회선의 애플리케이션 처리량 상한은 약 949 Mbps, 약 118 MB/s이다.[^ethernet] 계산 과정은 [[Throughput]]에 있다.

## TCP의 왕복 대기

TCP는 보낸 데이터에 대한 응답(ACK)을 받기 전에 보낼 수 있는 양(창 크기)이 정해져 있다. 그래서 처리량은 대략 `창 크기 ÷ 왕복 시간(RTT)`을 넘지 못한다.[^rfc6349]

| 창 크기 | RTT | 처리량 상한 (대략) |
| --- | --- | --- |
| 64 KiB | 1 ms (같은 데이터센터) | 약 524 Mbps |
| 64 KiB | 50 ms (원거리) | 약 10.5 Mbps |
| 4 MiB | 50 ms | 약 671 Mbps |

같은 회선이라도 거리가 멀어 RTT가 길면 처리량이 크게 떨어진다. 회선을 끝까지 쓰려면 창 크기가 대역폭-지연 곱(BDP) 이상이어야 하며, 64 KiB보다 큰 창을 쓰려면 TCP window scaling이 필요하다.[^rfc7323] 여러 TCP 연결을 동시에 쓰는 도구가 빠른 이유도 연결마다 창이 따로 있기 때문이다. 창과 BDP의 관계는 [[TCP Window]]에서, 원거리 구간에 적용한 계산은 [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]]에서 다룬다.

## 혼잡과 버퍼, 손실

경로의 스위치·라우터는 들어오는 양이 나가는 링크 속도보다 많으면 패킷을 버퍼에 잠시 쌓는다. 버퍼가 차면 새 패킷은 버려진다. TCP는 손실을 혼잡의 신호로 보고 혼잡 창을 줄여 전송 속도를 낮춘 뒤 다시 천천히 늘린다.[^rfc5681] 그래서 혼잡이 생기면 처리량이 오르내리고 평균이 낮아진다.

비유하면 빨대 10개로 들어온 물이 물탱크 하나에 모였다가 빨대 1개로만 빠져나가는 상황이다. 들어오는 양이 나가는 양보다 많으면 물탱크(버퍼)에 물이 차오르고, 다 차면 넘친 물(패킷)은 버려진다. 물탱크가 클수록 넘치는 일은 줄지만 물이 탱크에서 기다리는 시간(대기 지연)은 길어진다. 실제 장비는 버려지는 패킷을 보고 보내는 쪽 TCP가 스스로 속도를 줄인다는 점이 물과 다르다. 버퍼가 크게 쌓이면 대기 지연도 함께 늘어난다. 지연의 구성 요소는 [[Latency]]에서 다룬다.

## 종단 장비와 공유 구간

- **종단 장비**: 송신 측 디스크 읽기, 수신 측 디스크 쓰기, 암호화(TLS·SSH)와 압축에 쓰는 CPU, 단일 스레드로 동작하는 전송 프로그램이 회선보다 느리면 그것이 병목이 된다.
- **같은 회선의 다른 트래픽**: 다른 사용자나 백업 작업이 같은 회선을 쓰면 그만큼 나눠 쓴다.
- **중간 장비**: 방화벽, VPN 게이트웨이, NAT 장비, 가상 라우터의 처리 성능이 회선 속도보다 낮을 수 있다.
- **상대 서버**: 측정 서버나 다운로드 서버가 연결 하나에 주는 속도를 제한하기도 한다.

네트워크 경로만 재려면 디스크를 쓰지 않는 iperf3 같은 도구로 측정하고, 실제 파일 복사 속도와 비교해 병목 위치를 좁힌다.

## 사업자의 속도 제한과 Oversubscription

인터넷 사업자의 회선 속도 상한은 세 가지가 겹쳐 정해진다(작성자 정리).

1. **장비와 구간의 물리 용량**: 가입자 접속 장비와 상위 링크가 낼 수 있는 최대치
2. **Oversubscription**: 모든 가입자가 동시에 최대 속도를 쓰지 않는다는 전제로 상위 구간을 가입자 합계보다 작게 설계한다. 혼잡한 시간에는 실제 몫이 줄어든다.[^contention]
3. **상품 등급**: 같은 장비에서도 요금제에 따라 장비 설정으로 속도를 제한한다

전용회선이나 대역폭 보장형 상품은 계약 속도를 해당 고객에게 확보해 두므로 공유로 인한 감소가 없다. 대신 비용이 크다.

## Shaping과 Policing

사업자나 기업 장비가 속도를 제한하는 방식은 두 가지가 있다.[^rfc3290]

| 구분 | Shaping | Policing |
| --- | --- | --- |
| 초과 트래픽 처리 | 버퍼에 쌓았다가 정해진 속도로 내보냄 | 즉시 버리거나 낮은 우선순위로 표시 |
| 결과 | 지연이 늘지만 손실은 적음 | 지연은 늘지 않지만 손실이 생김 |
| TCP에 주는 영향 | 비교적 부드럽게 속도가 맞춰짐 | 손실 때문에 TCP가 속도를 크게 줄였다 다시 올리는 일이 반복될 수 있음 |

Policing이 걸린 구간에서는 제한 속도보다도 평균 처리량이 낮게 나올 수 있다.

## 흔한 오해

- **속도 측정 결과가 가입 속도이다**: 측정 결과는 측정 서버까지의 처리량이다. 서버 위치, 시간대, 단말 성능에 따라 달라진다.
- **회선을 늘리면 전송이 그만큼 빨라진다**: 병목이 디스크, CPU, 원거리 RTT에 있으면 회선을 늘려도 처리량은 거의 늘지 않는다.
- **처리량이 낮으면 회선 장애이다**: 혼잡, TCP 창, 종단 장비 같은 정상 동작 범위의 원인이 더 흔하다. 원인을 구간별로 나눠 측정한다.

## 관련 문서

- [[Bandwidth]] · [[Throughput]] · [[Latency]] · [[Data Units]] · [[TCP Window]] · [[Packet Loss]]
- [[NIC]] · [[Router]] · [[Firewall]] · [[Delta Sync]]
- 관련 질문: [[네트워크는 bit, 저장장치는 Byte로 표기하는 이유]] · [[서버 마이그레이션의 네트워크 준비와 전환 시점]]

## 출처

[^ethernet]: Wikipedia, [Ethernet frame](https://en.wikipedia.org/wiki/Ethernet_frame), 프레임 구성과 효율 (2차 자료).
[^rfc6349]: IETF, [RFC 6349 Framework for TCP Throughput Testing](https://www.rfc-editor.org/rfc/rfc6349), 창 크기·RTT·BDP와 TCP 처리량.
[^rfc7323]: IETF, [RFC 7323 TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323), Window Scale 옵션.
[^rfc5681]: IETF, [RFC 5681 TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681), 손실 후 혼잡 창 감소와 증가.
[^rfc3290]: IETF, [RFC 3290 An Informal Management Model for Diffserv Routers](https://www.rfc-editor.org/rfc/rfc3290), shaper와 dropper·meter의 역할 구분.
[^contention]: Wikipedia, [Contention ratio](https://en.wikipedia.org/wiki/Contention_ratio), 공유 회선의 oversubscription (2차 자료).

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
