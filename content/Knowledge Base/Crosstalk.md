---
title: Crosstalk
type: knowledge
domain: Networking
tags: [Networking, Hardware, 신호]
aliases: [크로스토크, 누화, NEXT, FEXT]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 발생 원리와 종류|2. 발생 원리와 종류]]
- [[#3. 줄이는 방법|3. 줄이는 방법]]
- [[#4. 남은 오류의 검출과 정정|4. 남은 오류의 검출과 정정]]
- [[#5. 관련 문서|5. 관련 문서]]
- [[#6. 출처|6. 출처]]

## 1. 개요

Crosstalk(누화)는 한 선로의 신호가 가까이 있는 다른 선로에 원하지 않는 신호로 옮겨 붙는 현상이다.

전화에서 다른 사람의 통화가 희미하게 들리는 현상이 대표적인 예이다. 랜선의 쌍 사이, 회로 기판의 배선 사이처럼 신호선이 나란히 달리는 곳이면 어디서나 생긴다.[^xt]

## 2. 발생 원리와 종류

신호가 흐르는 선 주위에는 전기장과 자기장이 생긴다. 옆 선이 가까이 있으면 이 장의 변화가 옆 선에 전압을 유도한다. 신호 변화가 빠를수록, 선이 가까울수록, 나란히 달리는 길이가 길수록 커진다. 따라서 링크 속도가 올라갈수록 crosstalk 관리가 더 중요해진다.

| 종류 | 측정 위치 | 설명 |
| --- | --- | --- |
| NEXT(Near-End Crosstalk) | 송신 측과 같은 끝 | 보낸 신호가 같은 쪽 끝에서 이웃 쌍으로 넘어온 것. 케이블 시험의 대표 항목 |
| FEXT(Far-End Crosstalk) | 반대쪽 끝 | 신호와 함께 진행하며 넘어가 반대쪽 끝에서 관측되는 것 |
| Alien Crosstalk | 다른 케이블 사이 | 다발로 묶인 이웃 케이블에서 넘어오는 것. 10GBASE-T에서 중요 |

## 3. 줄이는 방법

- **꼬임**: 쌍마다 꼬임 간격을 다르게 해 이웃 쌍과 같은 위치 관계로 오래 나란히 달리지 않게 한다. 꼬임을 푼 길이를 짧게 유지하는 이유도 같다. [[Twisted Pair]]
- **차동 신호**: 한 쌍의 두 선이 반대 전류를 흘려 밖으로 나가는 장을 줄이고, 들어오는 공통 잡음은 상쇄한다. [[Differential Signaling]]
- **간격과 차폐**: 선 사이 거리를 늘리거나 호일·편조 차폐를 둔다. 회로 기판에서는 신호선 사이 간격을 넓히고, 신호선 아래에 접지면(ground plane)을 두어 전류의 귀환 경로를 짧게 만든다.
- **디지털 신호 처리**: 1000BASE-T 이상은 이웃 쌍에서 넘어올 간섭을 계산해 빼는 NEXT·FEXT canceller를 수신기에 둔다.[^gbe]
- **광섬유 사용**: 빛은 이웃 섬유에 전기적으로 영향을 주지 않으므로 이런 전기적 누화가 없다. [[Optical Fiber]]

## 4. 남은 오류의 검출과 정정

이런 대책 뒤에도 일부 비트는 잘못 수신될 수 있다. Ethernet은 프레임 끝의 FCS(CRC-32)로 오류를 검출해 손상된 프레임을 버리고, 손실은 TCP 같은 상위 계층의 재전송으로 복구한다. 10GBASE-T처럼 빠른 링크는 LDPC 같은 순방향 오류 정정(FEC)으로 일정 수준의 오류를 수신 측에서 바로 고친다.[^ethernet][^10ge] 링크가 올라와 있어도 CRC 오류 카운터가 계속 늘면 케이블·커넥터·모듈 상태를 의심한다.

## 5. 관련 문서

- [[Twisted Pair]] · [[Differential Signaling]] · [[Optical Fiber]] · [[NIC]]
- 관련 질문: [[랜선이 2가닥씩 꼬여 4쌍으로 된 이유]]

## 6. 출처

[^xt]: Wikipedia, [Crosstalk](https://en.wikipedia.org/wiki/Crosstalk), 원리와 NEXT·FEXT·alien crosstalk (2차 자료).
[^gbe]: Wikipedia, [Gigabit Ethernet](https://en.wikipedia.org/wiki/Gigabit_Ethernet), 1000BASE-T의 echo·crosstalk 제거 (2차 자료).
[^ethernet]: Wikipedia, [Ethernet frame](https://en.wikipedia.org/wiki/Ethernet_frame), FCS(CRC-32) (2차 자료).
[^10ge]: Wikipedia, [10 Gigabit Ethernet](https://en.wikipedia.org/wiki/10_Gigabit_Ethernet), 10GBASE-T의 LDPC 부호 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
