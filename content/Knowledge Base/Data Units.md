---
title: Data Units
type: knowledge
domain: Storage
tags: [Storage, Networking, 단위]
aliases: [데이터 단위, 비트와 바이트, bit와 Byte, 이진 접두어, KiB, GiB]
parent:
status: growing
lang: ko
featured: false
created: 2026-12-16
updated: 2026-12-16
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. bit와 Byte|2. bit와 Byte]]
- [[#3. 십진 접두어와 이진 접두어|3. 십진 접두어와 이진 접두어]]
- [[#4. 분야별 사용 관행|4. 분야별 사용 관행]]
- [[#5. 크기 감각을 위한 기준값|5. 크기 감각을 위한 기준값]]
- [[#6. 원본 영상 크기의 계산 예시|6. 원본 영상 크기의 계산 예시]]
- [[#7. 관련 문서|7. 관련 문서]]
- [[#8. 출처|8. 출처]]

## 1. 개요

데이터 단위(Data Units)는 디지털 데이터의 양과 전송 속도를 나타내는 기본 단위인 bit와 Byte, 그리고 그 앞에 붙는 십진·이진 접두어의 체계이다.

같은 데이터라도 저장장치 포장, 운영체제 화면, 네트워크 회선 상품이 서로 다른 단위를 쓰기 때문에 숫자가 달라 보인다. 이 문서는 단위의 정의와 분야별 관행을 정리한다. 전송 속도 자체는 [[Bandwidth]]와 [[Throughput]]에서 다룬다.

## 2. bit와 Byte

bit(binary digit)는 0 또는 1 하나를 나타내는 가장 작은 정보 단위이다. Byte는 오늘날 8 bit를 뜻하며, 네트워크 표준에서는 8 bit임을 분명히 하려고 octet이라고도 부른다.[^iec]

현대 컴퓨터의 메모리는 Byte 단위로 주소를 매기므로 저장 크기는 Byte로 센다. 반대로 선로는 신호를 한 번에 하나씩 보내므로 전송 속도는 bit/s로 센다. 표기는 대문자 B가 Byte, 소문자 b가 bit이다. 100 MB는 100 메가바이트이고 100 Mb는 100 메가비트이므로 8배 차이가 난다.

몇 가지 크기 예시는 다음과 같다.

| 대상 | 크기 | 설명 |
| --- | --- | --- |
| 화면 픽셀 1개 | 3 Byte | 빨강·초록·파랑(RGB)을 각각 8 bit로 표현하는 24 bit 색상 기준 |
| IPv4 주소 1개 | 4 Byte (32 bit) | 패킷 헤더에는 이진수 4 Byte로 들어간다 |
| IPv4 주소를 글자로 적은 것 | 최대 15 Byte | `255.255.255.255`처럼 문자열로 저장하면 글자 하나가 1 Byte이다 |

같은 정보라도 이진 형태로 담는지, 사람이 읽는 글자로 담는지에 따라 크기가 달라진다는 점을 IPv4 예시에서 확인할 수 있다.[^rfc791] 글자 하나의 크기도 문자 부호화에 따라 다르다. UTF-8에서 영문자와 숫자는 1 Byte, 한글 음절은 3 Byte이다.[^utf8]

## 3. 십진 접두어와 이진 접두어

k, M, G, T 같은 SI 접두어는 10의 거듭제곱이다. 컴퓨터 메모리는 2의 거듭제곱 단위로 만들어지기 때문에, 예전부터 "1 KB = 1,024 Byte"처럼 SI 접두어를 이진 값으로 바꿔 쓰는 관행이 있었다. 같은 기호가 두 값을 가리키는 혼란을 없애기 위해 IEC는 1998년에 이진 접두어(Ki, Mi, Gi, Ti)를 따로 정했고, 현재는 IEC 80000-13에 포함되어 있다.[^nist][^iec]

| 십진(SI) | 값 | 이진(IEC) | 값 | 차이 |
| --- | --- | --- | --- | --- |
| kB (킬로바이트) | 10³ = 1,000 | KiB (키비바이트) | 2¹⁰ = 1,024 | 약 2.4% |
| MB (메가바이트) | 10⁶ | MiB (메비바이트) | 2²⁰ = 1,048,576 | 약 4.9% |
| GB (기가바이트) | 10⁹ | GiB (기비바이트) | 2³⁰ = 1,073,741,824 | 약 7.4% |
| TB (테라바이트) | 10¹² | TiB (테비바이트) | 2⁴⁰ = 1,099,511,627,776 | 약 10.0% |

단위가 커질수록 두 값의 차이가 벌어진다. 1 TB 디스크가 운영체제에서 약 931로 보이는 현상은 이 차이에서 나온다. 자세한 계산은 [[1 TB 디스크가 OS에서 약 931 GiB로 보이는 이유]]에서 다룬다.

## 4. 분야별 사용 관행

| 분야 | 주로 쓰는 단위 | 예 |
| --- | --- | --- |
| 메모리(RAM) | 이진 | 16 GB RAM 모듈의 실제 용량은 16 GiB이다. 제품 표기는 관행상 GB를 쓴다 |
| 파일시스템 블록·페이지 | 이진 | 4 KiB 블록, 4 KiB 메모리 페이지 |
| 디스크·SSD 제품 용량 | 십진 | 제조사는 1 TB = 10¹² Byte로 표기한다[^apple] |
| 네트워크 속도 | 십진 | 1 Gbps = 10⁹ bit/s |
| Windows 탐색기 | 이진 값을 GB로 표시 | 1 TB 디스크를 "931 GB"로 보여 준다 |
| macOS (10.6 이후), iOS (11 이후) | 십진 | 1 TB 디스크를 1 TB에 가깝게 보여 준다[^apple] |
| 클라우드 블록 볼륨 | 이진 | AWS EBS 볼륨 크기는 GiB 단위로 지정한다[^ebs] |

Linux 도구는 옵션에 따라 다르다. `df -h`와 `lsblk`는 1,024 단위로 계산하고, `df -H`는 1,000 단위로 계산한다. 표 안의 `G` 표기만 보고 어느 쪽인지 판단하지 말고 도구의 설명서를 확인한다. 디스크 용량 확인 명령은 [[Disk Capacity Check]]에 정리되어 있다.

## 5. 크기 감각을 위한 기준값

단위를 외우는 것보다 대표 대상의 크기를 기준점으로 잡아 두면 용량과 전송 시간을 빠르게 가늠할 수 있다. 아래 값은 공식 배포 페이지에서 2026-12-16에 확인한 값이거나, 공개된 규격·비율로 계산한 값이다. 판본과 설정이 바뀌면 함께 달라진다.

| 단위 | 대표 대상 | 크기 | 근거 |
| --- | --- | --- | --- |
| KB | 한글 1,000자 텍스트 | 약 3 KB | UTF-8 한글 1자 = 3 Byte로 계산[^utf8] |
| MB | 1,200만 화소 사진 | 원본 약 36 MB, JPEG 약 3.6 MB | 픽셀당 3 Byte, JPEG의 대표 압축비 약 10:1로 계산[^jpegwiki] |
| MB | 컨테이너 이미지 (amd64, 압축 전송 크기) | alpine:latest 약 3.9 MB, nginx:latest 약 66.9 MB | Docker Hub 태그 정보[^alpine][^nginx] |
| GB | Linux 설치 이미지 | Rocky Linux 9.9 minimal 약 2.95 GB, DVD 약 15.9 GB / Ubuntu 24.04.4 Desktop 약 6.2 GiB | 공식 배포 디렉터리의 파일 크기[^rocky][^ubuntu] |
| MB~GB | PC 게임 설치 공간 | Undertale 200 MB, Cyberpunk 2077 70 GB, Baldur's Gate 3 150 GB | Steam 상점의 최소 사양 저장 공간[^steam] |
| GB | 4K 스트리밍 1시간 | 약 6.75 GB | Netflix 4K 권장 속도 15 Mbps × 3,600초로 계산[^netflix] |
| GB | 1080p IP 카메라 1대 하루 | 약 10 GB | 공장 기본 설정 기준 분당 약 7.1 MB라는 제조사 안내로 계산[^raymarine] |
| TB | 서버·스토리지 | 데이터베이스, 백업 저장소, 영상 보관 서버 | 규모에 따라 다름 |

영상 저장량은 비트레이트로 바로 계산할 수 있다. 1 Mbps로 하루(86,400초) 기록하면 86,400 Mb = 10.8 GB이므로 `비트레이트(Mbps) × 10.8 ≈ GB/일`이다. 카메라 해상도, 코덱, 장면의 움직임에 따라 비트레이트가 달라지므로 실제 저장량은 설정한 비트레이트로 계산한다.

## 6. 원본 영상 크기의 계산 예시

압축하지 않은 4K 영상의 크기를 직접 계산하면 단위 감각과 압축의 효과를 함께 확인할 수 있다.

- 프레임 1장: 3,840 × 2,160 픽셀 × 3 Byte = 24,883,200 Byte, 약 25 MB
- 1초(30 프레임): 약 746 MB
- 2시간(7,200초): 약 5.4 TB

Netflix는 4K 시청에 15 Mbps 이상을 권장한다.[^netflix] 이 속도로 2시간을 받으면 15 Mbps × 7,200초 = 108,000 Mb, 약 13.5 GB이다. 원본 5.4 TB의 약 400분의 1이며, 이 차이는 영상 코덱의 손실 압축에서 나온다. 압축 방식은 [[Data Compression]]에서 다룬다.

## 7. 관련 문서

- [[Bandwidth]] · [[Throughput]] · [[Data Compression]]
- [[Disk]] · [[Disk Capacity Check]] · [[Memory]] · [[Block Storage]]
- 관련 질문: [[1 TB 디스크가 OS에서 약 931 GiB로 보이는 이유]] · [[네트워크는 bit, 저장장치는 Byte로 표기하는 이유]] · [[화면 캡처가 폰 사진보다 용량이 작은 이유]]

## 8. 출처

[^nist]: NIST, [Prefixes for binary multiples](https://physics.nist.gov/cuu/Units/binary.html), IEC가 정한 Ki·Mi·Gi·Ti 접두어와 값.
[^iec]: Wikipedia, [Binary prefix](https://en.wikipedia.org/wiki/Binary_prefix), IEC 80000-13 수록과 운영체제별 표시 관행 (2차 자료).
[^rfc791]: IETF, [RFC 791 Internet Protocol](https://www.rfc-editor.org/rfc/rfc791), §3.1 헤더의 32 bit Source·Destination Address.
[^apple]: Apple Support, [How storage capacity is measured on Apple devices](https://support.apple.com/en-us/102119), 제조사의 십진 표기와 이진 표기의 차이.
[^ebs]: AWS, [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), 볼륨 크기의 GiB·TiB 표기.
[^netflix]: Netflix Help Center, [Netflix-recommended internet speeds](https://help.netflix.com/en/node/306), 4K(UHD) 15 Mbps 이상 권장.
[^utf8]: IETF, [RFC 3629 UTF-8](https://www.rfc-editor.org/rfc/rfc3629), §3 문자 범위별 1~4 Byte 부호화 (한글 음절 U+AC00~U+D7A3은 3 Byte).
[^jpegwiki]: Wikipedia, [JPEG](https://en.wikipedia.org/wiki/JPEG), 화질 손실이 거의 보이지 않는 수준에서 약 10:1 압축 (2차 자료).
[^alpine]: Docker Hub, [alpine 태그 정보](https://hub.docker.com/_/alpine/tags), latest의 linux/amd64 압축 크기 3,873,817 Byte (2026-12-16 조회).
[^nginx]: Docker Hub, [nginx 태그 정보](https://hub.docker.com/_/nginx/tags), latest의 linux/amd64 압축 크기 66,895,553 Byte (2026-12-16 조회).
[^rocky]: Rocky Linux, [공식 배포 디렉터리 /pub/rocky/9/isos/x86_64/](https://dl.rockylinux.org/pub/rocky/9/isos/x86_64/), Rocky-9.9 minimal 2,950,234,112 Byte, dvd 15,918,825,472 Byte (2026-12-16 조회).
[^ubuntu]: Ubuntu, [Ubuntu 24.04 릴리스 디렉터리](https://releases.ubuntu.com/24.04/), ubuntu-24.04.4-desktop-amd64.iso 6.2G (2026-12-16 조회).
[^steam]: Steam 상점 최소 사양: [Undertale](https://store.steampowered.com/app/391540/), [Cyberpunk 2077](https://store.steampowered.com/app/1091500/), [Baldur's Gate 3](https://store.steampowered.com/app/1086940/) (2026-12-16 조회).
[^raymarine]: Raymarine, [Video recording storage consumption](https://docs.raymarine.com/81406/en-US/latest/ApproximateRecordingTimes-F76354B3.html), 1080p IP 카메라 기본 설정 시 분당 약 7.1 MB.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Storage 분류|Storage]] · [[Networking 분류|Networking]]
