---
title: Differential Signaling
type: knowledge
domain: Networking
tags: [Networking, Hardware, 신호]
aliases: [차동 신호, 차동 신호 방식, 평형 전송, balanced line]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 공통 잡음이 상쇄되는 원리|2. 공통 잡음이 상쇄되는 원리]]
- [[#3. 단일 종단 신호와의 비교|3. 단일 종단 신호와의 비교]]
- [[#4. 사용 사례|4. 사용 사례]]
- [[#5. 관련 문서|5. 관련 문서]]
- [[#6. 출처|6. 출처]]

## 1. 개요

Differential Signaling(차동 신호)은 같은 데이터를 두 선에 서로 반대 극성으로 보내고, 수신 측이 두 선의 전압 차이로 0과 1을 판단하는 전송 방식이다.

랜선의 각 쌍, USB, PCIe, SATA처럼 빠른 신호를 다루는 대부분의 연결이 이 방식을 쓴다.[^ds]

## 2. 공통 잡음이 상쇄되는 원리

![송신, 잡음 유입, 수신 측 뺄셈의 세 단계로 공통 잡음이 상쇄되는 과정](../assets/differential-signaling.png)

BOwiki 자체 제작 개념도. 파형은 원리 설명용으로 단순화했으며 실제 Ethernet 신호는 여러 전압 단계와 부호화 방식을 사용한다.

송신 측은 + 선에 원래 신호를, − 선에 반전한 신호를 보낸다. 두 선이 가까이 붙어 함께 지나가면 외부 잡음이 두 선에 거의 같은 크기로 들어간다. 수신 측이 (+ 선) − (− 선)을 계산하면 두 선에 같게 들어간 잡음(공통 모드 잡음)은 빠지고, 원래 신호는 두 배의 진폭으로 남는다.[^ds]

이 원리는 잡음이 두 선에 같게 들어간다는 전제에서 성립한다. 그래서 두 선을 가까이 두고 [[Twisted Pair|꼬아서]] 잡음원과의 거리가 평균적으로 같아지도록 한다. 잡음이 두 선에 다르게 들어가면 그 차이만큼은 상쇄되지 않는다.

## 3. 단일 종단 신호와의 비교

| 구분 | 단일 종단(single-ended) | 차동(differential) |
| --- | --- | --- |
| 선 수 | 신호선 1개 + 공통 접지 | 신호당 2개 |
| 판단 기준 | 접지 대비 전압 | 두 선의 전압 차이 |
| 잡음 내성 | 접지 전위 차이와 외부 잡음에 약함 | 공통 잡음을 상쇄 |
| 방사 | 상대적으로 큼 | 두 선의 전자기장이 서로 상쇄되어 작음 |

차동 방식은 선이 두 배로 필요하지만 신호 전압을 낮게 써도 정확히 판별할 수 있어 빠른 속도와 낮은 전력에 유리하다. 두 선의 전류가 반대 방향이므로 밖으로 나가는 전자기 방사도 줄어 다른 선에 주는 간섭([[Crosstalk]])도 작아진다.[^ds]

## 4. 사용 사례

- Ethernet 꼬임쌍선의 각 쌍
- USB, PCIe, SATA, HDMI의 고속 데이터 레인
- LVDS(Low-Voltage Differential Signaling)를 쓰는 디스플레이 내부 연결
- 산업용 RS-485 통신

같은 원리가 오디오의 평형(balanced) 케이블에도 쓰인다.

## 5. 관련 문서

- [[Twisted Pair]] · [[Crosstalk]] · [[Optical Fiber]] · [[NIC]]
- 관련 질문: [[랜선이 2가닥씩 꼬여 4쌍으로 된 이유]]

## 6. 출처

[^ds]: Wikipedia, [Differential signalling](https://en.wikipedia.org/wiki/Differential_signalling), 공통 모드 잡음 제거, 방사 감소, 사용 사례 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
