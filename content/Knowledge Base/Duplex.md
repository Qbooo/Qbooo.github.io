---
title: Duplex
type: knowledge
domain: Networking
tags: [Networking, Hardware, 전송 매체]
aliases: [전이중, 반이중, Full Duplex, Half Duplex, 이중 통신, BiDi, Duplex Mismatch]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 단방향·반이중·전이중|2. 단방향·반이중·전이중]]
- [[#3. 전이중을 만드는 방법|3. 전이중을 만드는 방법]]
- [[#4. 광섬유의 송수신 분리|4. 광섬유의 송수신 분리]]
- [[#5. 구리선의 송수신 분리|5. 구리선의 송수신 분리]]
- [[#6. 반이중이 남아 있는 곳|6. 반이중이 남아 있는 곳]]
- [[#7. Duplex 불일치|7. Duplex 불일치]]
- [[#8. 관련 문서|8. 관련 문서]]
- [[#9. 출처|9. 출처]]

## 1. 개요

Duplex(이중 통신)는 두 장치가 하나의 링크로 데이터를 주고받을 때 두 방향의 전송을 동시에 할 수 있는지를 나타내는 통신 방식이다.

두 방향을 동시에 쓸 수 있으면 전이중(full duplex), 한 번에 한쪽만 보낼 수 있으면 반이중(half duplex)이라고 한다. 오늘날 서버와 스위치 사이의 Ethernet 링크는 대부분 전이중이므로 1 Gbps 링크는 보내는 방향과 받는 방향에서 각각 1 Gbps를 동시에 낼 수 있다.

## 2. 단방향·반이중·전이중

| 방식 | 동작 | 예 |
| --- | --- | --- |
| 단방향(simplex) | 한쪽은 보내기만, 다른 쪽은 받기만 한다 | 방송 송출 |
| 반이중(half duplex) | 양쪽 모두 보낼 수 있지만 같은 시간에는 한쪽만 보낸다 | 무전기, 허브로 연결한 초기 Ethernet, 하나의 채널을 나눠 쓰는 Wi-Fi |
| 전이중(full duplex) | 양쪽이 같은 시간에 보내고 받는다 | 스위치에 연결한 Ethernet, 전화 통화 |

반이중에서는 두 장치가 동시에 보내면 신호가 섞여 충돌이 생기므로 누가 보낼 차례인지 정하는 규칙이 필요하다. 초기 Ethernet은 CSMA/CD로 충돌을 감지하고 잠시 기다렸다가 다시 보냈다.[^ethernet] 전이중 링크에서는 두 방향의 신호가 섞이지 않으므로 충돌이 생기지 않고 CSMA/CD도 쓰지 않는다.

## 3. 전이중을 만드는 방법

같은 링크에서 두 방향의 신호가 섞이지 않게 나누는 방법은 매체에 따라 다르다.

![광섬유 2가닥, BiDi 광섬유 1가닥, 1000BASE-T 구리 1쌍에서 두 방향 신호를 나누는 방식을 비교한 그림](../assets/full-duplex-media.png)

BOwiki 자체 제작 개념도. 파장과 규격은 IEEE 802.3의 대표 예이며 모든 제품을 대표하지 않는다.

| 방법 | 나누는 기준 | 예 |
| --- | --- | --- |
| 전송로를 방향마다 따로 둠 | 가닥·선 쌍 | 광섬유 2가닥(Duplex LC), 100BASE-TX의 송신 쌍과 수신 쌍 |
| 방향마다 파장을 다르게 씀 | 빛의 파장 | BiDi 광 모듈(1000BASE-BX10 등) |
| 같은 선에 겹쳐 보내고 수신 측에서 분리 | 자기가 보낸 신호를 빼는 회로 | 1000BASE-T의 4쌍 |

## 4. 광섬유의 송수신 분리

일반적인 광 모듈은 송신(TX) 포트와 수신(RX) 포트가 따로 있고, 광섬유 두 가닥을 묶은 Duplex LC 커넥터로 연결한다. 한쪽 장비의 TX는 상대 장비의 RX에 연결되어야 하므로 케이블 양 끝에서 두 가닥의 위치가 엇갈려 있다. 한 가닥은 A에서 B로, 다른 가닥은 B에서 A로 빛을 보내므로 두 방향이 완전히 분리된다.

![SFP 광 모듈 앞면의 송신(TX)·수신(RX) 포트](https://commons.wikimedia.org/wiki/Special:Redirect/file/SFP-front-RX-TX.jpg?width=960)

스위치나 NIC 포트에 꽂는 SFP 광 모듈의 앞면이다. 한쪽 구멍으로 빛을 내보내고(TX) 다른 쪽으로 받는다(RX). 특정 제품의 사진이며 모든 광 모듈의 모양을 대표하지 않는다. 사진: Adamantios 원본, MichaelFrey 편집본, [Wikimedia Commons 원본](https://commons.wikimedia.org/wiki/File:SFP-front-RX-TX.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). 추가 편집 없이 사용했다.

광섬유가 부족한 구간에서는 한 가닥으로 양방향을 보내는 BiDi(Bidirectional) 모듈을 쓴다. 1000BASE-BX10은 단일 모드 광섬유 한 가닥에서 한쪽은 1310 nm, 다른 쪽은 1490 nm 파장으로 보내며 최대 10 km를 지원한다. 그래서 양 끝에는 송신 파장이 서로 반대인 U(upstream)와 D(downstream) 모듈을 짝으로 꽂아야 한다.[^bx10][^cisco-bx] 파장으로 신호를 나누는 원리는 [[Optical Fiber]]의 WDM과 같다.

## 5. 구리선의 송수신 분리

Ethernet 구리 케이블은 8가닥이 2가닥씩 꼬인 4쌍으로 되어 있다([[Twisted Pair]]). 100BASE-TX는 4쌍 중 2쌍만 쓰며 한 쌍은 송신, 한 쌍은 수신 전용이다. 이 경우 광섬유 2가닥과 마찬가지로 방향마다 전송로가 나뉜다.

1000BASE-T는 4쌍을 모두 쓰고, 각 쌍에서 두 방향의 신호를 동시에 보낸다.[^8023ab] 그래서 한 쌍의 선 위에는 내가 보내는 신호와 상대가 보내는 신호가 겹쳐 있다. 각 포트는 하이브리드 회로와 DSP 기반 에코 제거기로 수신한 전체 신호에서 자기가 보낸 신호와 그 반사 성분을 빼고, 남은 성분을 상대의 신호로 읽는다. 자기가 무엇을 보냈는지 정확히 알고 있으므로 이 계산이 가능하다. 같은 방식으로 이웃 쌍에서 넘어온 누화도 줄인다([[Crosstalk]]).

| 규격 | 사용하는 쌍 | 쌍마다의 방향 | 두 방향을 나누는 방법 |
| --- | --- | --- | --- |
| 100BASE-TX | 2쌍 | 한 방향 전용 | 쌍을 방향마다 따로 둠 |
| 1000BASE-T | 4쌍 | 양방향 동시 | 하이브리드와 에코 제거로 분리 |

비유하면 1000BASE-T의 한 쌍은 두 사람이 같은 관에 동시에 압력 신호를 보내는 상황과 비슷하다. 관 안에는 두 신호가 겹쳐 있지만, 각자 자기가 보낸 압력 변화를 알고 있으므로 측정값에서 그것을 빼면 상대가 보낸 변화만 남는다. 실제 회로는 선로의 반사와 이웃 쌍의 누화까지 함께 추정해서 빼야 하므로 이 비유보다 훨씬 복잡한 신호 처리가 필요하다.

## 6. 반이중이 남아 있는 곳

- **Wi-Fi**: 같은 채널을 쓰는 단말과 AP는 한 번에 하나만 송신한다. 그래서 무선 구간에 표시된 연결 속도는 업로드와 다운로드가 함께 나눠 쓰는 값이다.
- **허브와 공유 매체**: 허브는 받은 신호를 모든 포트로 내보내므로 연결된 장비가 매체를 나눠 쓴다. 현재 데이터센터에서는 쓰지 않는다.
- **Duplex 불일치 상태의 링크**: 7장의 경우처럼 설정 오류로 한쪽이 반이중으로 동작하는 경우이다.

## 7. Duplex 불일치

링크 양 끝의 Duplex 설정이 다르면 링크는 연결되지만 성능이 크게 떨어진다. 예를 들어 한쪽은 속도와 Duplex를 고정으로 설정하고 다른 쪽은 자동 협상(auto-negotiation)으로 두면, 자동 협상 쪽이 상대의 설정을 알아내지 못해 반이중으로 동작할 수 있다. 전이중 쪽은 아무 때나 보내고, 반이중 쪽은 그것을 충돌로 판단해 전송을 멈추고 다시 보낸다. 이 결과 오류와 재전송이 늘고, 트래픽이 많을수록 처리량이 낮아진다.[^mismatch]

인터페이스 카운터에서 충돌, late collision, CRC 오류가 늘고 대용량 전송에서만 처리량이 크게 떨어지면 Duplex 불일치를 의심한다. 양 끝을 모두 자동 협상으로 두거나 모두 같은 값으로 고정하면 해결된다. Linux에서는 `ethtool <인터페이스>`로 현재 속도와 Duplex를 확인할 수 있다.

## 8. 관련 문서

- [[Twisted Pair]] · [[Optical Fiber]] · [[Differential Signaling]] · [[Crosstalk]] · [[NIC]] · [[Switch]] · [[Bandwidth]]
- 관련 질문: [[랜선과 광케이블이 동시에 주고받는 방법]] · [[랜선이 2가닥씩 꼬여 4쌍으로 된 이유]] · [[장거리·고속 구간에 광케이블을 쓰는 이유]]

## 9. 출처

[^ethernet]: Wikipedia, [Carrier-sense multiple access with collision detection](https://en.wikipedia.org/wiki/Carrier-sense_multiple_access_with_collision_detection), 반이중 Ethernet의 충돌 감지와 전이중에서의 미사용 (2차 자료).
[^bx10]: IEEE 802.3ah Task Force, [Clause 59 PICS](https://www.ieee802.org/3/efm/public/comments/d3_0/pdfs/PICS-59.pdf), 1000BASE-LX10·1000BASE-BX10이 Clause 59에 정의됨.
[^cisco-bx]: Cisco, [Gigabit Ethernet SFP Modules Data Sheet](https://www.cisco.com/c/en_in/products/collateral/interfaces-modules/gigabit-ethernet-gbic-sfp-modules/product_data_sheet0900aecd8033f885.pdf), 1000BASE-BX10-D는 1490 nm 송신·1310 nm 수신, BX10-U는 반대이며 항상 짝으로 연결.
[^8023ab]: IEEE 802.3ab Task Force, [1000BASE-T 발표 자료](https://www.ieee802.org/3/ab/public/nov97/geoff1.pdf), 4쌍 모두에서 쌍마다 전이중 전송, 하이브리드와 적응형 DSP 필터에 의한 에코·누화 제거. 규격 본문은 IEEE 802.3 Clause 40.
[^mismatch]: Wikipedia, [Duplex mismatch](https://en.wikipedia.org/wiki/Duplex_mismatch), 자동 협상과 고정 설정이 섞일 때의 반이중 동작과 증상 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
