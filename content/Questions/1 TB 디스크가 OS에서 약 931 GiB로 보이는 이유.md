---
title: 1 TB 디스크가 OS에서 약 931 GiB로 보이는 이유
type: question
domain: Storage
tags:
  - 질문
  - 단위
  - Disk
aliases:
  - 디스크 용량이 적게 보이는 이유
  - TB와 TiB의 차이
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
- [[#계산 과정|계산 과정]]
- [[#운영체제별 표시 방식|운영체제별 표시 방식]]
- [[#단위 차이 외에 용량이 줄어드는 요인|단위 차이 외에 용량이 줄어드는 요인]]
- [[#클라우드 볼륨에서의 표시|클라우드 볼륨에서의 표시]]
- [[#흔한 오해|흔한 오해]]
- [[#관련 문서|관련 문서]]
- [[#출처|출처]]

## 질문

1 TB라고 표기된 디스크를 Windows에 연결하면 왜 약 931 GB로 보이는가?

배경은 다음과 같다. bit와 Byte, KB·MB·GB를 정리하다 보면 1 KB가 1,000 Byte라는 설명과 1,024 Byte라는 설명이 함께 나온다. 같은 디스크인데 포장에 적힌 숫자와 운영체제가 보여 주는 숫자가 다른 이유가 이 두 기준에서 나온다는 것을 확인하려는 질문이다.

## 해답

제조사는 1 TB를 10¹² Byte(십진)로 계산하고, Windows는 같은 Byte 수를 2³⁰ Byte 단위(이진, GiB)로 나눈 값을 "GB"라는 이름으로 보여 주기 때문이다. 10¹² ÷ 2³⁰ ≈ 931.3이므로 용량이 사라진 것이 아니라 같은 양을 다른 단위로 센 결과이다.[^apple][^nist]

## 계산 과정

| 표기 용량 | Byte 수 | 이진 단위로 환산 |
| --- | --- | --- |
| 256 GB | 256 × 10⁹ | 약 238.4 GiB |
| 500 GB | 500 × 10⁹ | 약 465.7 GiB |
| 1 TB | 10¹² | 약 931.3 GiB |
| 4 TB | 4 × 10¹² | 약 3.64 TiB (약 3,725 GiB) |

계산식은 `GiB = Byte 수 ÷ 1,073,741,824`이다. 단위가 커질수록 십진과 이진의 차이가 벌어져 KB에서 약 2.4%, GB에서 약 7.4%, TB에서 약 10%가 된다. 접두어의 정의는 [[Data Units]]에 정리되어 있다.

## 운영체제별 표시 방식

| 운영체제·도구 | 1 TB 디스크 표시 | 기준 |
| --- | --- | --- |
| Windows 탐색기 | 약 931 GB | 이진 값을 GB로 표시 |
| macOS 10.6 이후 | 약 1 TB | 십진[^apple] |
| Linux `lsblk`, `df -h` | 약 931G | 이진(1,024 단위) |
| Linux `df -H` | 약 1.0T | 십진(1,000 단위) |

같은 디스크라도 어떤 도구로 보느냐에 따라 숫자가 다르다. 숫자를 비교할 때는 먼저 양쪽이 같은 기준인지 확인한다.

## 단위 차이 외에 용량이 줄어드는 요인

단위 환산 뒤에도 실제로 쓸 수 있는 공간은 조금 더 작다.

- 파티션 테이블과 정렬을 위해 남겨 두는 영역
- 복구·EFI 같은 별도 파티션
- 파일시스템이 쓰는 메타데이터(inode 표, 저널 등)와 예약 공간. 예를 들어 ext4는 기본으로 일부 블록을 root용으로 예약한다

이 부분은 [[Partition]], [[Filesystem]], [[Disk Capacity Check]]에서 다룬다.

## 클라우드 볼륨에서의 표시

클라우드 블록 볼륨은 처음부터 이진 단위로 크기를 정하는 경우가 많다. AWS EBS는 볼륨 크기를 GiB로 지정하므로 100 GiB 볼륨은 Linux `lsblk`에서 100G로 보인다.[^ebs] 온프레미스 디스크를 클라우드로 옮길 때 원본은 십진 GB, 대상은 GiB로 표기되어 있으면 숫자를 그대로 비교하지 말고 Byte 수로 환산해 대상 볼륨 크기가 충분한지 확인한다.

## 흔한 오해

- **제조사가 용량을 속였다**: Byte 수는 표기와 같다. 이진 단위로 나누어 숫자가 작아 보일 뿐이다.
- **Windows의 GB는 10⁹ Byte이다**: Windows 탐색기의 GB는 이진 값(GiB)이다. 이름만 GB로 표시한다.
- **차이는 모두 포맷 때문이다**: 대부분은 단위 차이이고 파일시스템 메타데이터는 그 뒤의 작은 부분이다.

## 관련 문서

- [[Data Units]] · [[Disk]] · [[Disk Capacity Check]] · [[Partition]] · [[Filesystem]] · [[Block Storage]]
- 관련 질문: [[네트워크는 bit, 저장장치는 Byte로 표기하는 이유]]

## 출처

[^apple]: Apple Support, [How storage capacity is measured on Apple devices](https://support.apple.com/en-us/102119), 제조사의 십진 표기와 운영체제의 이진 표기.
[^nist]: NIST, [Prefixes for binary multiples](https://physics.nist.gov/cuu/Units/binary.html).
[^ebs]: AWS, [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html), GiB 단위의 볼륨 크기.

## 둘러보기

[[Questions/index|질문과 해답]] · [[Knowledge Base/index|Knowledge Base]] · [[Projects/index|Projects]]
