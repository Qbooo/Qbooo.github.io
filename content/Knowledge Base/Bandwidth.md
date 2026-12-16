---
title: Bandwidth
type: knowledge
domain: Networking
tags: [Networking, 성능]
aliases: [대역폭, 회선 속도, 링크 속도, Bandwidth-Delay Product]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 대역폭·처리량·지연의 구분|2. 대역폭·처리량·지연의 구분]]
- [[#3. 전송 시간의 계산|3. 전송 시간의 계산]]
- [[#4. 신호 속도와 비트 전송률|4. 신호 속도와 비트 전송률]]
- [[#5. 선로 위의 비트와 대역폭-지연 곱|5. 선로 위의 비트와 대역폭-지연 곱]]
- [[#6. 용도별 필요 대역폭|6. 용도별 필요 대역폭]]
- [[#7. 회선 상품과 보장 여부|7. 회선 상품과 보장 여부]]
- [[#8. 관련 문서|8. 관련 문서]]
- [[#9. 출처|9. 출처]]

## 1. 개요

Bandwidth(대역폭)는 네트워크 링크나 경로가 단위 시간에 전달할 수 있는 데이터의 최대량으로, 보통 bit/s(bps) 단위로 나타낸다.

원래 대역폭은 신호가 차지하는 주파수 범위(Hz)를 뜻하는 통신 용어였다. 주파수 범위가 넓을수록 더 많은 데이터를 실을 수 있기 때문에, 네트워크에서는 "링크의 최대 전송 용량"이라는 뜻으로 넓게 쓰인다.[^bw] 이 문서는 네트워크 용량의 의미로 설명한다.

## 2. 대역폭·처리량·지연의 구분

| 용어 | 뜻 | 단위 | 예 |
| --- | --- | --- | --- |
| 대역폭(Bandwidth) | 링크가 낼 수 있는 최대 속도 | bps | 1 Gbps 회선, 10 Gbps NIC |
| 처리량(Throughput) | 실제로 일정 시간 동안 전달된 양 | bps, B/s | 파일 복사 중 측정한 약 800 Mbps |
| 지연(Latency) | 데이터가 도착하기까지 걸리는 시간 | ms, µs | ping 응답 20 ms |

대역폭은 상한이고 처리량은 실측값이다. 처리량이 대역폭보다 낮은 이유는 [[Throughput]]과 [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]에서 다룬다. 지연은 대역폭과 별개의 지표이며 [[Latency]]에서 다룬다. 대역폭을 늘려도 신호가 이동하는 속도는 빨라지지 않는다.

## 3. 전송 시간의 계산

전송 시간은 데이터 크기를 전송 속도로 나누어 구한다. 이때 크기는 Byte, 속도는 bit/s로 표기되는 경우가 많으므로 먼저 8을 곱해 bit로 맞춘다.

`전송 시간(초) = 데이터 크기(Byte) × 8 ÷ 전송 속도(bit/s)`

예를 들어 50 GB를 1 Gbps로 보내면 50 × 8 = 400 Gb이고, 400 Gb ÷ 1 Gbps = 400초, 약 6분 40초가 이론상 최소 시간이다.

자주 쓰는 환산값은 다음과 같다. 1 Mbps로 1시간(3,600초) 보내면 3,600 Mb = 450 MB = 0.45 GB이다.

| 회선 속도 | 1시간 | 하루 |
| --- | --- | --- |
| 100 Mbps | 약 45 GB | 약 1.08 TB |
| 1 Gbps | 약 450 GB | 약 10.8 TB |
| 10 Gbps | 약 4.5 TB | 약 108 TB |

즉 `Mbps × 0.45 ≈ GB/시간`으로 빠르게 가늠할 수 있다. Google Cloud의 대용량 데이터 전송 안내도 같은 방식으로 1 Gbps에서 1 GB는 이상적으로 8초, 100 TB는 약 12일이라고 계산한다.[^gcp]

이 값은 이론상 최소 시간이다. 실제 전송률을 이론값의 몇 %로 잡으라고 정한 공식 기준은 찾지 못했다. 공개된 근거로 정할 수 있는 상한은 헤더 오버헤드로, MTU 1,500 Byte의 TCP 전송은 링크 속도의 약 94.9%가 최대이다([[Throughput]]). 그 아래로 얼마나 떨어지는지는 환경마다 다르다. Google Cloud는 전송 시간 추정에 대역폭 효율과 관리 시간을 포함하고, 실제 자원을 할당한 뒤 데이터의 3~5% 정도로 성능 테스트를 해서 예상 속도에 도달하는지 확인하라고 안내한다.[^gcp] AWS도 전송 성능은 네트워크, 운영체제, 복사 방법, 프로토콜, 원본 읽기 성능, 파일 크기에 따라 달라지므로 PoC 테스트로 측정하라고 안내한다.[^aws]

## 4. 신호 속도와 비트 전송률

선로에서 실제로 바뀌는 것은 전압이나 빛 같은 신호 상태이다. 1초에 신호 상태가 몇 번 바뀌는지를 심볼 속도(symbol rate, 단위 baud)라고 하고, 한 번의 상태에 몇 bit를 싣는지가 부호화 방식에 따라 정해진다.

`비트 전송률 = 심볼 속도 × 심볼당 bit 수 × 동시에 쓰는 선로(레인) 수`

1000BASE-T는 4쌍의 선 각각에서 125 Mbaud로 신호를 보내고 심볼당 2 bit의 데이터를 실어 125 M × 2 × 4 = 1,000 Mbps를 만든다.[^gbe] 같은 원리로 링크 속도는 클록을 올리거나, 심볼당 bit를 늘리거나, 레인을 늘리는 방식으로 높인다. 선 구성은 [[Twisted Pair]]에서 다룬다.

## 5. 선로 위의 비트와 대역폭-지연 곱

![1 Gbps에서 비트 하나가 약 20 cm를 차지해 50 m 랜선 위에 약 250비트가 동시에 이동하는 모습](../assets/bits-in-flight.png)

BOwiki 자체 제작 개념도. 비트 전송률 기준으로 단순화했으며 실제 1000BASE-T의 4쌍 분할 전송은 반영하지 않았다.

신호는 구리선과 광섬유 모두에서 진공 속 빛의 속도의 약 3분의 2, 약 2×10⁸ m/s로 진행한다.[^vf] 1 Gbps에서 비트 하나의 시간은 1 ns이므로 비트 하나가 선로에서 차지하는 길이는 약 20 cm이다. 50 m 케이블에는 어느 순간이든 약 250 bit가 이동 중이다. 속도를 10 Gbps로 올리면 비트 길이는 약 2 cm로 줄고 같은 케이블에 약 2,500 bit가 실린다. 신호가 끝까지 가는 시간은 그대로이다.

비유하면 물이 가득 찬 긴 관과 비슷하다. 물이 가득 찬 빨대의 한쪽 끝을 누르면 반대쪽 끝에서 물이 거의 바로 밀려 나온다. 입구의 물이 출구까지 흘러간 것이 아니라 압력의 변화가 물을 따라 전달된 것이다. 물속에서 압력 변화는 초당 약 1,500 m로 전달된다.[^sound]

이 관의 길이가 15 km이고 입구에서 1초마다 한 번씩 누른다고 하면, 압력 변화는 1초 동안 약 1.5 km를 간다. 그래서 관 안에는 1.5 km 간격으로 압력 변화 10개가 동시에 이동하고 있다. 1 Gbps 랜선에서 비트 하나가 약 20 cm를 차지하고 50 m 안에 약 250 bit가 들어 있는 것과 같은 구조이다. 누르는 간격을 짧게 하면(대역폭을 올리면) 관 안의 간격이 촘촘해질 뿐 압력이 끝까지 가는 시간(지연)은 그대로이다.

이 비유에는 한계가 있다.

- 물속 압력파는 약 1,500 m/s이고 선로의 신호는 약 2×10⁸ m/s로, 속도가 약 10만 배 이상 다르다.
- 물에서는 물 분자가 압력을 전달하지만, 선로에서는 도체가 안내하는 전자기장의 변화가 도체 주변의 절연체를 따라 진행한다. 전달되는 것의 성질이 다르다.
- 공통점도 있다. 물 분자가 거의 제자리에 있으면서 압력이 전달되듯, 도체 속 전자의 평균 이동 속도도 초당 mm 수준으로 매우 느리다.[^drift]

경로 전체에 대해 같은 계산을 하면 대역폭-지연 곱(Bandwidth-Delay Product, BDP)이 된다. BDP는 응답을 기다리지 않고 경로에 띄워 둘 수 있는 데이터의 양으로, TCP가 회선을 끝까지 채우려면 이 크기 이상의 데이터를 응답 없이 보낼 수 있어야 한다.[^rfc6349] 예를 들어 1 Gbps에 왕복 지연 20 ms이면 10⁹ × 0.02 = 2×10⁷ bit, 약 2.5 MB이다.

## 6. 용도별 필요 대역폭

용도에 따라 필요한 것이 대역폭인지 지연인지가 다르다.

| 용도 | 필요한 대역폭 (공식 안내) | 더 중요한 지표 |
| --- | --- | --- |
| 온라인 게임 | 게임마다 다르며 공통 공식 수치는 찾지 못함 | 지연과 지연 변동 |
| 화상 회의 (Teams 1:1 영상) | 권장 1.5 Mbps, 최고 품질 4 Mbps (상·하향 각각) | 지연 |
| 4K 스트리밍 (Netflix) | 15 Mbps 이상 권장 | 대역폭 (버퍼로 지연을 흡수) |
| 대용량 파일·복제 | 클수록 좋음 | 대역폭과 BDP에 맞는 TCP 설정 |

위 값은 각 서비스의 공식 안내이다.[^teams][^netflix] 게임은 주고받는 데이터는 작지만 입력이 바로 반영되어야 하므로 대역폭보다 지연이 체감에 더 큰 영향을 준다.

## 7. 회선 상품과 보장 여부

가정용·일반 기업용 인터넷 상품의 "1 Gbps"는 보통 접속 구간의 최대 속도이다. 사업자는 여러 가입자가 동시에 최대 속도를 쓰지 않는다는 전제로 상위 구간을 공유하도록 설계하며, 이를 oversubscription이라고 한다.[^contention] 따라서 혼잡한 시간에는 실제 처리량이 낮아질 수 있다. 반면 전용회선(leased line)이나 대역폭 보장형 상품은 계약한 속도를 해당 고객에게 확보해 둔다.

속도 측정 사이트가 보여 주는 값은 측정 서버까지의 처리량이며 가입한 상품의 대역폭 자체가 아니다. 측정 서버의 위치, 동시 연결 수, 단말의 성능에 따라 결과가 달라진다. 자세한 원인은 [[1 Gbps 회선에서 실제 처리량이 낮은 이유]]에서 다룬다.

## 8. 관련 문서

- [[Throughput]] · [[Latency]] · [[Data Units]] · [[TCP Window]] · [[Duplex]]
- [[NIC]] · [[Twisted Pair]] · [[Optical Fiber]] · [[Networking]]
- [[Delta Sync]]: 복제 시간이 대역폭과 변경량에 좌우되는 사례
- 관련 질문: [[1 Gbps 회선에서 실제 처리량이 낮은 이유]] · [[네트워크는 bit, 저장장치는 Byte로 표기하는 이유]]

## 9. 출처

[^bw]: Wikipedia, [Bandwidth (computing)](https://en.wikipedia.org/wiki/Bandwidth_(computing)), 신호 처리의 대역폭과 네트워크 용량의 의미 구분 (2차 자료).
[^gbe]: Wikipedia, [Gigabit Ethernet](https://en.wikipedia.org/wiki/Gigabit_Ethernet), 1000BASE-T(IEEE 802.3ab)의 4쌍, 125 Mbaud, PAM-5 부호화 (2차 자료).
[^vf]: Wikipedia, [Velocity factor](https://en.wikipedia.org/wiki/Velocity_factor), 케이블과 광섬유의 전파 속도 비율 (2차 자료).
[^sound]: Wikipedia, [Speed of sound](https://en.wikipedia.org/wiki/Speed_of_sound), 물속 음속 약 1,481 m/s (20 °C) (2차 자료).
[^drift]: Wikipedia, [Drift velocity](https://en.wikipedia.org/wiki/Drift_velocity), 도체 속 전자의 평균 이동 속도 (2차 자료).
[^rfc6349]: IETF, [RFC 6349 Framework for TCP Throughput Testing](https://www.rfc-editor.org/rfc/rfc6349), BDP와 TCP 창 크기의 관계.
[^netflix]: Netflix Help Center, [Netflix-recommended internet speeds](https://help.netflix.com/en/node/306), 4K(UHD) 15 Mbps 이상 권장.
[^gcp]: Google Cloud, [Migration to Google Cloud: Transferring your large datasets](https://docs.cloud.google.com/architecture/migration-to-google-cloud-transferring-your-large-datasets), 전송 시간 추정 요소와 3~5% 샘플 성능 테스트.
[^aws]: AWS, [Best practices for using a Snowball Edge device](https://docs.aws.amazon.com/snowball/latest/developer-guide/BestPractices.html), 전송 성능의 변동 요인과 PoC 측정 권고.
[^teams]: Microsoft Learn, [Prepare your organization's network for Teams](https://learn.microsoft.com/en-us/microsoftteams/prepare-network), Bandwidth requirements 표.
[^contention]: Wikipedia, [Contention ratio](https://en.wikipedia.org/wiki/Contention_ratio), 공유 회선의 가입자 대비 용량 비율 (2차 자료).

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Networking 분류|Networking]]
