---
title: 패킷 손실이 TCP와 UDP에 주는 영향
type: question
domain: Networking
tags:
  - 질문
  - Networking
  - TCP
  - UDP
aliases:
  - TCP와 UDP의 손실 처리
  - 실시간 통신에 UDP를 쓰는 이유
  - 재전송과 손실 은닉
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
- [[#손실이 생기는 곳|손실이 생기는 곳]]
- [[#TCP에서 손실이 생기면|TCP에서 손실이 생기면]]
- [[#UDP에서 손실이 생기면|UDP에서 손실이 생기면]]
- [[#용도에 따른 선택|용도에 따른 선택]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

패킷 손실이 생기면 TCP와 UDP는 각각 어떻게 되며, 실시간 통화나 게임은 왜 손실을 감수하는 UDP를 쓰는가?

배경은 다음과 같다. 손실이 1%만 생겨도 파일 전송은 크게 느려지는데, 화상 통화는 끊기지 않고 소리만 잠깐 이상해지는 경우가 있다. 같은 손실이 전송 방식에 따라 다르게 나타나는 이유를 알면 증상만 보고도 원인 구간과 대책을 추정할 수 있다.

## 해답

TCP는 잃어버린 패킷을 다시 보내 모든 데이터를 순서대로 전달하는 대신, 재전송을 기다리는 동안 뒤의 데이터까지 멈추고 혼잡 제어로 전송 속도를 낮춘다. 그래서 손실은 지연 증가와 처리량 감소로 나타난다. UDP는 다시 보내지 않으므로 손실된 데이터는 그대로 빠지지만 뒤의 데이터는 기다리지 않는다. 그래서 손실은 소리 끊김이나 화면 깨짐으로 나타난다. 늦게 도착한 데이터가 쓸모없는 실시간 통신은 재전송을 기다리기보다 빠진 부분을 감수하는 편이 낫기 때문에 UDP를 쓴다.

## 손실이 생기는 곳

손실은 대부분 경로 장비의 버퍼가 혼잡으로 넘칠 때 생긴다. 이 밖에 수신 호스트의 NIC 링 버퍼가 넘치는 경우, 케이블 불량으로 CRC 검사에 실패한 프레임이 버려지는 경우, 무선 간섭, 속도 제한 장비의 Policing, 방화벽 정책, 경로 MTU보다 큰 패킷이 버려지는 경우가 있다. 원인별 특징과 `ip -s link`로 확인하는 방법은 [[Packet Loss]]에서 정리한다.

## TCP에서 손실이 생기면

TCP는 보내는 데이터에 순서 번호를 붙이고, 수신 측은 어디까지 받았는지를 ACK로 알려 준다.[^rfc9293] 중간 패킷이 빠지면 다음 순서로 진행된다.

```mermaid
sequenceDiagram
    participant S as 송신 측
    participant R as 수신 측
    S->>R: 1번
    S-xR: 2번 (경로에서 손실)
    S->>R: 3번
    R->>S: ACK "2번부터 필요"
    S->>R: 4번
    R->>S: ACK "2번부터 필요" (중복)
    S->>R: 5번
    R->>S: ACK "2번부터 필요" (중복)
    Note over R: 3·4·5번은 수신 버퍼에서 대기
    S->>R: 2번 재전송
    R->>S: ACK "6번부터 필요"
    Note over R: 2~5번을 한꺼번에 애플리케이션에 전달
```

1. **재전송**: 같은 ACK가 3번 더 오면 송신 측은 2번이 손실되었다고 보고 바로 다시 보낸다(fast retransmit).[^rfc5681] 중복 ACK가 오지 않을 만큼 손실이 크면 재전송 타이머(RTO)가 끝날 때까지 기다린다.[^rfc6298]
2. **Head-of-line blocking**: TCP는 순서대로 전달하므로 3·4·5번이 먼저 도착해도 2번이 올 때까지 애플리케이션에 넘기지 않는다. 손실 하나가 뒤의 데이터 전체를 늦춘다.
3. **속도 감소**: 송신 측은 손실을 혼잡의 신호로 보고 혼잡 창을 줄인다.[^rfc5681] 손실이 반복되면 처리량이 계속 낮게 유지된다.

손실률과 처리량의 관계는 Mathis 등의 모델로 근사한다. RTT 100 ms에서 연결 하나의 처리량은 손실률 0.01%일 때 약 14 Mbps, 1%일 때 약 1.4 Mbps이다.[^mathis][^rfc3649] 손실이 늘수록, 또 RTT가 길수록 처리량이 크게 떨어진다. 원거리 전송에 주는 영향은 [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]]에서 다룬다.

## UDP에서 손실이 생기면

UDP에는 순서 번호, ACK, 재전송이 없다. 전달과 중복 방지를 보장하지 않으며, 보낸 데이터그램이 경로에서 버려지면 그대로 사라진다.[^rfc768] 대신 앞의 데이터그램이 빠져도 뒤의 데이터그램은 도착하는 대로 애플리케이션에 전달된다.

실시간 음성·영상은 보통 UDP 위에서 RTP를 쓴다. RTP 헤더의 순서 번호와 타임스탬프로 수신 측은 어떤 패킷이 빠졌는지, 순서가 바뀌었는지 알 수 있다.[^rfc3550] 빠진 구간은 다시 요청하지 않고, 코덱이 앞뒤 소리를 바탕으로 추정해 채운다. 이를 패킷 손실 은닉(PLC)이라고 한다.[^rfc6716] 그래서 손실이 적으면 사용자는 잠깐 소리가 뭉개지는 정도로만 느끼고, 손실이 많아지면 끊김으로 느낀다.

재전송을 쓰지 않는 이유는 시간 때문이다. 음성은 보통 20 ms 단위로 패킷을 만들고 [[Jitter|지터 버퍼]]에서 짧게 기다렸다가 재생한다.[^rfc3551] 재전송을 요청하고 다시 받으려면 최소 RTT 한 번이 더 걸리므로, 다시 받은 소리는 이미 재생 시점이 지나 쓸 수 없다.

## 용도에 따른 선택

| 기준 | TCP가 맞는 경우 | UDP가 맞는 경우 |
| --- | --- | --- |
| 데이터의 완전성 | 한 바이트도 빠지면 안 됨 | 일부가 빠져도 전체 의미가 유지됨 |
| 데이터의 유효 시간 | 늦게 와도 가치가 같음 | 늦게 오면 가치가 없음 |
| 손실 시 증상 | 느려짐, 멈춤 | 끊김, 깨짐 |
| 예 | 파일 전송, 웹 페이지, DB 복제, 백업 | 음성·화상 통화, 실시간 방송, 게임 상태 갱신 |

UDP를 쓰는 애플리케이션도 필요한 부분에는 신뢰성을 직접 구현한다. 예를 들어 QUIC은 UDP 위에서 재전송과 혼잡 제어를 구현하면서, 연결 안의 스트림을 서로 독립시켜 한 스트림의 손실이 다른 스트림을 막지 않게 한다.[^rfc9000]

## 흔한 오해

- **UDP는 빠르고 TCP는 느리다**: 손실이 없으면 두 방식 모두 같은 회선 대역폭을 쓴다. 차이는 손실과 순서 뒤바뀜이 생겼을 때 기다리느냐 건너뛰느냐에 있다.
- **UDP 통화는 손실이 있어도 괜찮다**: 손실 은닉은 짧은 손실만 자연스럽게 채운다. 손실이 연속되거나 많으면 통화 품질이 크게 떨어진다.
- **TCP는 손실이 있어도 결국 다 받으므로 문제가 없다**: 데이터는 모두 도착하지만 재전송 대기와 속도 감소로 전송 시간이 크게 늘어난다.
- **ping 손실이 0%이면 경로에 손실이 없다**: ping은 작은 패킷을 드물게 보내므로 혼잡할 때만 생기는 손실이나 큰 패킷만 버려지는 MTU 문제를 놓칠 수 있다.

## 관련 문서

- [[Packet Loss]] · [[Jitter]] · [[Latency]] · [[TCP Window]] · [[Throughput]]
- 관련 질문: [[회선이 1 Gbps인데 먼 거리 복제가 느린 이유]] · [[1 Gbps 회선에서 실제 처리량이 낮은 이유]] · [[연결 거부와 시간 초과의 차이]]

## 출처

[^rfc9293]: IETF, [RFC 9293 Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293), 순서 번호와 ACK.
[^rfc5681]: IETF, [RFC 5681 TCP Congestion Control](https://www.rfc-editor.org/rfc/rfc5681), 중복 ACK 3개에 의한 fast retransmit과 혼잡 창 감소.
[^rfc6298]: IETF, [RFC 6298 Computing TCP's Retransmission Timer](https://www.rfc-editor.org/rfc/rfc6298), 재전송 타이머의 계산.
[^mathis]: M. Mathis, J. Semke, J. Mahdavi, T. Ott, "The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm", ACM SIGCOMM Computer Communication Review 27(3), 1997, [DOI 10.1145/263932.264023](https://doi.org/10.1145/263932.264023).
[^rfc3649]: IETF, [RFC 3649 HighSpeed TCP for Large Congestion Windows](https://www.rfc-editor.org/rfc/rfc3649), 표준 TCP의 평균 혼잡 창 1.2/√p 세그먼트.
[^rfc768]: IETF, [RFC 768 User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768), 전달과 중복 방지를 보장하지 않는 데이터그램 전송.
[^rfc3550]: IETF, [RFC 3550 RTP: A Transport Protocol for Real-Time Applications](https://www.rfc-editor.org/rfc/rfc3550), RTP의 순서 번호와 타임스탬프.
[^rfc6716]: IETF, [RFC 6716 Definition of the Opus Audio Codec](https://www.rfc-editor.org/rfc/rfc6716), 4.4절 Packet Loss Concealment.
[^rfc3551]: IETF, [RFC 3551 RTP Profile for Audio and Video Conferences with Minimal Control](https://www.rfc-editor.org/rfc/rfc3551), 오디오의 기본 패킷 간격 20 ms.
[^rfc9000]: IETF, [RFC 9000 QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000), 스트림 단위 전달과 head-of-line blocking 회피.

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
