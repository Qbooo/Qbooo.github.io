---
title: Twisted Pair
type: knowledge
domain: Networking
tags: [Networking, Hardware, 전송 매체]
aliases: [트위스티드 페어, 꼬임쌍선, UTP, 랜선, LAN 케이블, Cat5e, Cat6]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 케이블의 구조|2. 케이블의 구조]]
- [[#3. 선을 쌍으로 꼬는 이유|3. 선을 쌍으로 꼬는 이유]]
- [[#4. 속도 규격별 사용 쌍|4. 속도 규격별 사용 쌍]]
- [[#5. 단자 배열과 설치 기준|5. 단자 배열과 설치 기준]]
- [[#6. 차폐 방식|6. 차폐 방식]]
- [[#7. 랜선과 전원 케이블의 차이|7. 랜선과 전원 케이블의 차이]]
- [[#8. 관련 문서|8. 관련 문서]]
- [[#9. 출처|9. 출처]]

## 1. 개요

Twisted Pair(꼬임쌍선)는 절연된 구리선 두 가닥을 서로 꼬아 한 쌍으로 만든 전송 매체로, Ethernet 랜선은 이런 쌍 4개를 한 피복에 넣은 케이블이다.

전화선에서 시작된 방식이며 오늘날 사무실과 데이터센터의 서버·스위치 사이 짧은 구간(채널 최대 100 m)에 널리 쓰인다.[^tp] Cat 5e, Cat 6, Cat 6A 같은 카테고리는 케이블이 보장하는 주파수 대역과 성능 등급을 나타낸다.

## 2. 케이블의 구조

![피복을 벗겨 꼬인 선 네 쌍이 보이는 UTP 케이블](https://commons.wikimedia.org/wiki/Special:Redirect/file/UTP%20cable.jpg?width=960)

피복 안에서 색이 다른 네 쌍의 선이 각각 꼬여 있는 모습이다. 쌍마다 단색 선과 흰색 줄무늬 선이 한 쌍을 이룬다. 사진의 케이블 등급과 제조사는 확인되지 않았다. 사진: Baran Ivo, [Wikimedia Commons 원본](https://commons.wikimedia.org/wiki/File:UTP_cable.jpg), Public Domain. 추가 편집 없이 사용했다.

![랜선 단면에서 주황·초록·파랑·갈색 네 쌍이 배치된 구조와 쌍별 역할](../assets/twisted-pair-cross-section.png)

BOwiki 자체 제작 개념도. 선의 굵기와 배치는 단순화했으며 실제 케이블의 분리대(spline)나 차폐 구조는 제품마다 다르다.

## 3. 선을 쌍으로 꼬는 이유

한 쌍의 두 선에는 같은 데이터를 반대 극성으로 보내고, 수신 측은 두 선의 전압 차이만 읽는다. 이를 [[Differential Signaling|차동 신호]]라고 한다. 외부 잡음이 두 선에 같은 크기로 들어오면 차이를 구할 때 상쇄된다.

선을 꼬는 이유는 두 선이 잡음원에 대해 같은 위치에 있도록 하기 위해서이다. 꼬지 않은 두 선은 한 선이 항상 잡음원에 더 가깝지만, 꼬아 두면 짧은 간격마다 위치가 바뀌어 평균적으로 같은 잡음을 받는다. 또한 두 선이 만드는 고리의 방향이 꼬임마다 바뀌어 자기장에 의한 유도 전압이 서로 상쇄되고, 케이블이 밖으로 내보내는 전자기 방사도 줄어든다.[^tp]

한 케이블 안의 네 쌍은 꼬임 간격이 서로 다르다. 꼬임 간격이 같으면 이웃한 쌍의 선이 계속 같은 위치 관계로 나란히 달려 신호가 옮겨 붙기 쉽다. 간격을 다르게 하면 이런 간섭([[Crosstalk]])이 줄어든다.

## 4. 속도 규격별 사용 쌍

| 규격 | 사용 쌍 | 방식 |
| --- | --- | --- |
| 10BASE-T | 2쌍 | 한 쌍 송신(핀 1·2), 한 쌍 수신(핀 3·6) |
| 100BASE-TX | 2쌍 | 위와 같음. 나머지 2쌍은 사용하지 않음 |
| 1000BASE-T | 4쌍 | 네 쌍 모두에서 송신과 수신을 동시에 수행 |
| 10GBASE-T | 4쌍 | 네 쌍 양방향, Cat 6A에서 100 m |

1000BASE-T는 네 쌍 각각에서 125 Mbaud로 신호를 보내고 심볼당 2 bit의 데이터를 실어 1 Gbps를 만든다. 같은 쌍에서 양쪽이 동시에 보내기 때문에, 각 수신기는 자신이 보낸 신호의 반사와 누설을 디지털 신호 처리로 빼는 echo cancellation을 수행한다. 이웃 쌍에서 넘어오는 간섭도 같은 방식으로 제거한다.[^gbe]

케이블이 4쌍인 배경에는 전화 배선이 있다. 건물 배선 표준(TIA-568)은 음성과 데이터를 같은 배선으로 지원하도록 4쌍 케이블을 기본으로 정했고, 초기 Ethernet은 그중 2쌍만 쓰다가 1000BASE-T부터 4쌍을 모두 쓰게 되었다.[^tia]

## 5. 단자 배열과 설치 기준

![568B 배열로 만든 8P8C 커넥터와 Category 5 케이블](https://commons.wikimedia.org/wiki/Special:Redirect/file/Cat%205.jpg?width=960)

8P8C(흔히 RJ45라고 부르는) 커넥터에 8가닥이 정해진 순서로 들어간 모습이다. 사진: Fo0bar, [Wikimedia Commons 원본](https://commons.wikimedia.org/wiki/File:Cat_5.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). 추가 편집 없이 사용했다.

TIA-568은 커넥터 핀에 선을 넣는 순서로 T568A와 T568B 두 가지를 정한다. 두 배열은 주황 쌍과 초록 쌍의 위치만 서로 바뀌어 있다. 양 끝을 같은 배열로 만들면 일반(straight) 케이블이 된다.[^tia]

커넥터에 선을 끼우려면 끝부분의 꼬임을 풀어야 하는데, Cat 5e 이상에서는 꼬임을 푼 길이를 약 13 mm(0.5인치) 이하로 두도록 권고한다. 꼬임이 많이 풀리면 잡음 상쇄와 crosstalk 억제 효과가 줄어 고속 링크에서 오류가 늘 수 있다.[^cat5]

신호는 케이블 안에서 빛의 속도의 약 0.6~0.7배로 진행하며, 케이블 사양에서는 이를 NVP(Nominal Velocity of Propagation)로 표기한다.[^vf] 신호 속도와 선로 위 비트 길이의 관계는 [[Bandwidth]]에서 다룬다.

## 6. 차폐 방식

ISO/IEC 11801은 `전체 차폐/쌍별 차폐` 형식으로 차폐 구조를 표기한다.[^tp]

| 표기 | 전체 차폐 | 쌍별 차폐 | 특징 |
| --- | --- | --- | --- |
| U/UTP | 없음 | 없음 | 가장 흔한 사무실용 랜선 |
| F/UTP | 호일 | 없음 | 외부 잡음 차단 강화 |
| S/FTP | 편조(braid) | 쌍마다 호일 | 쌍 사이 간섭과 외부 잡음 모두 강하게 억제 |

차폐 케이블은 양 끝의 접지가 제대로 연결되어야 효과가 있다.

## 7. 랜선과 전원 케이블의 차이

랜선과 전원 케이블은 모두 구리선이지만 목적이 다르다. 랜선은 정보를 담은 빠른 신호의 모양을 정확히 전달해야 하므로 꼬임, 임피던스, 간섭 억제가 중요하다. 전원 케이블은 에너지를 전달하는 것이 목적이다.

전기 회로는 흔히 물 회로에 비유한다. 전압은 물을 미는 압력, 전류는 흐르는 물의 양에 해당한다.[^hydraulic] 이 비유로 보면 랜선은 압력을 짧게 끊어서 보내고 받는 쪽이 그 압력 변화를 1과 0으로 읽는 관이고, 전원 케이블은 일정한 압력으로 물을 계속 흘려 물레방아를 돌리는 관이다. 랜선에서 중요한 것은 압력 변화의 모양이고, 전원 케이블에서 중요한 것은 얼마나 많은 에너지를 손실 없이 보내는가이다. 실제 전기는 물처럼 도체 안을 흐르는 물질이 아니므로 이 비유는 전압과 전류의 관계를 이해하는 데까지만 쓴다.

 가정용 교류(AC)는 초당 60번(지역에 따라 50번) 방향이 바뀌는 느린 신호이다. 노트북 어댑터 같은 전원 장치는 이 교류를 기기가 쓰는 직류(DC)로 바꾼다. PoE(Power over Ethernet)는 랜선의 쌍에 직류 전원을 함께 실어 보내는 별도 표준이다.

## 8. 관련 문서

- [[Differential Signaling]] · [[Crosstalk]] · [[Optical Fiber]] · [[Duplex]]
- [[NIC]] · [[Switch]] · [[Bandwidth]]
- 관련 질문: [[랜선이 2가닥씩 꼬여 4쌍으로 된 이유]] · [[장거리·고속 구간에 광케이블을 쓰는 이유]]

## 9. 출처

[^tp]: Wikipedia, [Twisted pair](https://en.wikipedia.org/wiki/Twisted_pair), 꼬임의 잡음 상쇄 원리, 쌍별 꼬임 간격, ISO/IEC 11801 차폐 표기 (2차 자료).
[^gbe]: Wikipedia, [Gigabit Ethernet](https://en.wikipedia.org/wiki/Gigabit_Ethernet), 1000BASE-T(IEEE 802.3ab)의 4쌍 양방향 전송, PAM-5, echo cancellation (2차 자료).
[^tia]: Wikipedia, [ANSI/TIA-568](https://en.wikipedia.org/wiki/ANSI/TIA-568), T568A·T568B 배열과 4쌍 배선 (2차 자료).
[^cat5]: Wikipedia, [Category 5 cable](https://en.wikipedia.org/wiki/Category_5_cable), 꼬임을 푼 길이의 권고값 (2차 자료).
[^vf]: Wikipedia, [Velocity factor](https://en.wikipedia.org/wiki/Velocity_factor), 꼬임쌍선의 전파 속도 비율 (2차 자료).
[^hydraulic]: Wikipedia, [Hydraulic analogy](https://en.wikipedia.org/wiki/Hydraulic_analogy), 전압을 수압, 전류를 유량에 대응시키는 비유와 그 한계 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
