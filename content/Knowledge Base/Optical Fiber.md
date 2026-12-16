---
title: Optical Fiber
type: knowledge
domain: Networking
tags: [Networking, Hardware, 전송 매체]
aliases: [광섬유, 광케이블, 광통신, SFP, DAC, WDM]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 빛이 갇혀 진행하는 원리|2. 빛이 갇혀 진행하는 원리]]
- [[#3. 싱글모드와 멀티모드|3. 싱글모드와 멀티모드]]
- [[#4. 전기와 빛의 변환|4. 전기와 빛의 변환]]
- [[#5. 광섬유를 쓰는 이유|5. 광섬유를 쓰는 이유]]
- [[#6. 한 가닥에 여러 파장을 싣는 WDM|6. 한 가닥에 여러 파장을 싣는 WDM]]
- [[#7. 관련 문서|7. 관련 문서]]
- [[#8. 출처|8. 출처]]

## 1. 개요

Optical Fiber(광섬유)는 유리나 플라스틱으로 만든 가는 섬유 속에 빛을 가두어 보내는 전송 매체이며, 광섬유를 보호 피복으로 감싼 것을 광케이블이라고 한다.

구리선이 전기 신호를 보내는 것과 달리 광섬유는 빛의 세기나 위상 변화로 데이터를 보낸다. 데이터센터의 스위치 사이, 건물 사이, 통신사 백본과 해저 케이블처럼 거리가 길거나 속도가 높은 구간에 주로 쓰인다.

![빛이 나오는 광섬유 가닥 묶음](https://commons.wikimedia.org/wiki/Special:Redirect/file/Fibreoptic.jpg?width=960)

한쪽 끝에서 넣은 빛이 섬유를 따라가 반대쪽 끝에서 나오는 모습이다. 장식용·조명용 섬유 묶음에 가까운 사진이며 통신용 광케이블의 실제 피복 구조를 보여 주지는 않는다. 사진: BigRiz, [Wikimedia Commons 원본](https://commons.wikimedia.org/wiki/File:Fibreoptic.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). 추가 편집 없이 사용했다.

## 2. 빛이 갇혀 진행하는 원리

광섬유는 가운데의 코어(core)와 이를 둘러싼 클래딩(cladding)으로 이루어진다. 코어의 굴절률이 클래딩보다 조금 높아서, 일정 각도보다 비스듬히 경계에 닿은 빛은 밖으로 나가지 못하고 모두 안쪽으로 반사된다. 이를 전반사(total internal reflection)라고 하며, 빛은 이 반사를 반복하며 섬유를 따라 진행한다.[^fiber]

광섬유 안에서 빛의 속도는 진공 속 빛의 속도를 굴절률(약 1.47)로 나눈 값, 약 2×10⁸ m/s이다. 구리선의 신호 속도와 큰 차이가 없다.[^vf] 광섬유의 장점은 속도가 아니라 거리와 용량에 있다.

## 3. 싱글모드와 멀티모드

| 구분 | 코어 지름 | 특징 | 주 용도 |
| --- | --- | --- | --- |
| 싱글모드(SMF) | 약 9 µm | 빛이 한 경로로만 진행해 신호 퍼짐이 적다 | 수 km 이상, 통신사·건물 간 |
| 멀티모드(MMF) | 50 또는 62.5 µm | 여러 경로의 빛이 도착 시간이 달라 신호가 퍼진다 | 수백 m 이내, 데이터센터 내부 |

멀티모드는 송수신 부품이 저렴하지만 거리가 짧고, 싱글모드는 부품이 비싼 대신 거리 제한이 훨씬 길다.[^fiber]

## 4. 전기와 빛의 변환

![SFP 광 모듈 앞면의 송신(TX)·수신(RX) 포트](https://commons.wikimedia.org/wiki/Special:Redirect/file/SFP-front-RX-TX.jpg?width=960)

스위치나 NIC 포트에 꽂는 SFP 광 모듈의 앞면이다. 한쪽 구멍으로 빛을 내보내고(TX) 다른 쪽으로 받는다(RX). 사진: Adamantios 원본, MichaelFrey 편집본, [Wikimedia Commons 원본](https://commons.wikimedia.org/wiki/File:SFP-front-RX-TX.jpg), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). 이 문서에서는 추가 편집 없이 사용했다.

서버와 스위치 내부는 전기 신호로 동작하므로 광섬유를 쓰려면 양 끝에서 전기와 빛을 바꿔야 한다. SFP·SFP+·QSFP 같은 광 송수신 모듈(transceiver)은 송신 측에서 레이저나 LED로 전기 신호를 빛으로 바꾸고, 수신 측에서 포토다이오드로 빛을 다시 전기 신호로 바꾼다.[^sfp]

DAC(Direct Attach Copper)는 같은 SFP 형태의 커넥터 양 끝을 구리 동축선(twinax)으로 이은 케이블이다. 빛으로 바꾸지 않으므로 저렴하고 전력이 적지만 몇 m 정도의 짧은 거리에만 쓴다. 같은 랙 안의 서버와 스위치를 연결할 때 흔히 쓴다. 모듈과 케이블은 NIC·스위치가 지원하는 조합이어야 한다는 점은 [[NIC]]에 정리되어 있다.

## 5. 광섬유를 쓰는 이유

| 항목 | 구리선(Twisted Pair) | 광섬유 |
| --- | --- | --- |
| 신호 속도 | 약 0.6~0.7c | 약 0.68c |
| 10 Gbps 최대 거리 | 약 100 m (10GBASE-T, Cat 6A) | 약 300 m (10GBASE-SR, 멀티모드 OM3), 약 10 km (10GBASE-LR, 싱글모드) |
| 전자기 간섭 | 영향을 받음 | 빛이므로 영향을 받지 않음 |
| 감쇠 | 주파수가 높을수록 커짐 | 싱글모드 1,550 nm에서 약 0.2 dB/km 수준 |

거리 값은 IEEE 802.3 규격의 대표 사례이며 케이블 등급과 모듈에 따라 다르다.[^10ge] 광섬유는 신호가 덜 약해지고 외부 전기 잡음의 영향을 받지 않아 같은 속도에서 훨씬 멀리 보낼 수 있다. 전기적으로 절연되므로 건물 사이의 접지 전위 차이 문제도 피할 수 있다. 자세한 비교는 [[장거리·고속 구간에 광케이블을 쓰는 이유]]에서 다룬다.

## 6. 한 가닥에 여러 파장을 싣는 WDM

WDM(Wavelength Division Multiplexing)은 파장(색)이 다른 빛 여러 개를 한 광섬유에 함께 보내는 방식이다. 각 파장이 별도의 채널이 되므로 섬유를 새로 깔지 않고 용량을 늘릴 수 있다. 장거리 통신망에서는 섬유 한 가닥에 수십 Tbps 수준을 싣는 시스템도 쓰인다(시스템마다 다르며 대략적인 수준).[^wdm]

이 때문에 광섬유 구간의 실제 한계는 섬유보다 양 끝의 송수신 장비에서 정해지는 경우가 많다. 같은 섬유를 두고 모듈과 장비를 교체해 속도를 올리는 방식이 흔하다.

## 7. 관련 문서

- [[Twisted Pair]] · [[Differential Signaling]] · [[Crosstalk]] · [[Duplex]]
- [[NIC]] · [[Switch]] · [[Backbone Network]] · [[Bandwidth]]
- 관련 질문: [[장거리·고속 구간에 광케이블을 쓰는 이유]]

## 8. 출처

[^fiber]: Wikipedia, [Optical fiber](https://en.wikipedia.org/wiki/Optical_fiber), 코어·클래딩, 전반사, 싱글모드와 멀티모드, 감쇠 (2차 자료).
[^vf]: Wikipedia, [Velocity factor](https://en.wikipedia.org/wiki/Velocity_factor), 광섬유와 구리선의 전파 속도 비율 (2차 자료).
[^sfp]: Wikipedia, [Small Form-factor Pluggable](https://en.wikipedia.org/wiki/Small_Form-factor_Pluggable), 광·구리 모듈과 DAC (2차 자료).
[^10ge]: Wikipedia, [10 Gigabit Ethernet](https://en.wikipedia.org/wiki/10_Gigabit_Ethernet), 10GBASE-T·SR·LR의 매체와 거리 (2차 자료).
[^wdm]: Wikipedia, [Wavelength-division multiplexing](https://en.wikipedia.org/wiki/Wavelength-division_multiplexing), DWDM의 채널과 용량 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
