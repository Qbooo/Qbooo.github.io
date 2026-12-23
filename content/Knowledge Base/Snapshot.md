---
title: Snapshot
type: knowledge
domain: Storage
tags: [Storage, 데이터 보호]
aliases: [스냅샷, 볼륨 스냅샷, Copy-on-Write, CoW, Redirect-on-Write, RoW, 섀도 복사본]
parent: "[[Storage]]"
status: growing
lang: ko
featured: false
created: 2026-12-23
updated: 2026-12-23
---

## 목차

- [[#1. 개요|1. 개요]]
- [[#2. 블록 공유의 원리|2. 블록 공유의 원리]]
- [[#3. CoW와 RoW|3. CoW와 RoW]]
- [[#4. 스냅샷의 용량|4. 스냅샷의 용량]]
- [[#5. 스냅샷을 만드는 계층|5. 스냅샷을 만드는 계층]]
- [[#6. 스냅샷과 데이터 일관성|6. 스냅샷과 데이터 일관성]]
- [[#7. 스냅샷과 백업의 관계|7. 스냅샷과 백업의 관계]]
- [[#8. 마이그레이션에서의 쓰임|8. 마이그레이션에서의 쓰임]]
- [[#9. 관련 문서|9. 관련 문서]]
- [[#10. 출처|10. 출처]]

## 1. 개요

Snapshot(스냅샷)은 볼륨이나 파일시스템의 특정 시점 상태를 고정해서 나중에 그 시점 그대로 읽거나 되돌릴 수 있게 하는 기능이다.

사진을 찍듯이 한 시점을 남긴다는 설명이 흔히 쓰인다. 다만 사진과 달리 스냅샷은 찍는 순간 데이터 전체를 복사하지 않는다. 원본과 같은 블록을 함께 가리키다가, 이후 바뀌는 블록만 따로 보관한다. 그래서 수 TB 볼륨도 거의 즉시 스냅샷을 만들 수 있고, 만든 직후에는 추가 공간을 거의 쓰지 않는다.[^zfs][^lvmthin]

스냅샷은 시점을 고정하는 기술이고, 원본과 분리된 사본을 보관하는 [[스냅샷과 백업의 차이|백업]]과는 역할이 다르다.

## 2. 블록 공유의 원리

[[Block Storage|블록 스토리지]]는 데이터를 일정한 크기의 블록으로 나눠 저장하고, 볼륨은 "몇 번째 블록이 디스크의 어느 위치에 있는가"라는 목록(메타데이터)을 가진다. 스냅샷을 만들면 이 목록을 그 시점 그대로 하나 더 고정한다. 실제 데이터 블록은 현재 볼륨과 스냅샷이 함께 가리킨다.

이후 현재 볼륨에서 블록이 바뀌면, 스냅샷 쪽은 원래 값을 계속 보도록 원래 블록을 남겨야 한다. 바뀌지 않은 블록은 계속 공유한다. Linux LVM 문서는 thin LV와 그 스냅샷이 공통 데이터 블록을 공유하고, 어느 한쪽에 쓰기가 일어날 때 풀의 데이터 블록을 사용한다고 설명한다.[^lvmthin] OpenZFS 문서도 스냅샷은 처음에 풀에서 추가 공간을 쓰지 않고, 현재 데이터가 바뀌면서 공간을 쓰기 시작한다고 설명한다.[^zfs]

## 3. CoW와 RoW

블록이 바뀔 때 원래 값을 어디에 남기는지에 따라 두 방식으로 나뉜다. Microsoft의 VSS 문서는 섀도 복사본(스냅샷)을 만드는 방법을 전체 복사(Complete copy), Copy-on-Write, Redirect-on-Write의 세 가지로 구분한다.[^vss]

![스냅샷 직후 블록 공유와, 블록 B를 X로 바꿀 때 CoW와 RoW가 원래 값을 남기는 방식](../assets/snapshot-cow-row.png)

BOwiki 자체 제작 개념도. 블록 4개는 설명용 예시이며, 쓰기·읽기 횟수 설명은 VSS 문서의 CoW·RoW 설명을 따랐다.[^vss]

| 구분 | CoW (Copy-on-Write) | RoW (Redirect-on-Write) |
| --- | --- | --- |
| 바뀔 블록 처리 | 원래 블록을 읽어 보관 영역(diff area)에 먼저 복사한 뒤 원래 자리에 새 데이터를 쓴다 | 원래 블록은 그대로 두고 새 데이터를 다른 위치에 쓴다 |
| 현재 볼륨의 위치 | 원래 자리 그대로 | 바뀐 블록은 새 위치에 있다 |
| 부담이 커지는 경우 | 변경이 많을 때 (쓰기 1번에 읽기 1번과 쓰기 2번) | 읽기가 많을 때 |
| 예 | Windows VSS 시스템 공급자, Linux device-mapper 스냅샷 | 제품마다 다르며 제품 문서로 확인 |

Linux 커널의 device-mapper 스냅샷은 바뀐 청크만 별도의 COW 장치에 저장하고, 바뀌지 않은 데이터는 원본에서 읽는다.[^dm] VSS의 기본 시스템 공급자도 CoW 방식을 쓴다.[^vss]

## 4. 스냅샷의 용량

스냅샷의 실제 크기는 볼륨 크기나 사용량이 아니라 **스냅샷을 만든 뒤 바뀐 양**으로 정해진다. 5 TB를 쓰고 있는 볼륨의 스냅샷은 스냅샷 안에서 5 TB로 보이지만(논리 용량), 만든 직후에 풀에서 추가로 쓰는 공간(물리 용량)은 거의 0이다. 이후 기존 데이터 1 TB를 수정하면 원래 값 1 TB를 스냅샷이 붙잡으므로 그만큼 늘어난다.

현재 볼륨에서 파일을 지워도 스냅샷이 그 블록을 참조하고 있으면 풀의 공간은 늘지 않는다. 공간은 그 블록을 참조하는 스냅샷이 모두 지워져야 회수된다. LVM 문서는 블록이 스냅샷과 공유될 수 있어서 thin LV를 지우는 것이 항상 공간 확보에 효과적이지는 않다고 설명한다.[^lvmthin] AWS EBS 문서도 스냅샷을 지울 때 그 스냅샷만 참조하는 데이터만 제거되고, 다른 스냅샷이 참조하는 데이터는 유지된다고 설명한다.[^ebs]

스냅샷이 쌓이면 현재 볼륨에 보이는 사용량은 적은데 풀이 가득 차는 일이 생긴다. 서버의 `df`는 볼륨 안의 파일시스템 기준이라 이 상황을 보여 주지 않는다. 구체적인 계산 예시는 [[스냅샷이 처음에 용량을 거의 차지하지 않는 이유]]에 정리했다.

공간이 부족할 때의 동작은 구현마다 다르다.

- **LVM 일반 스냅샷(device-mapper snapshot):** 변경분을 담는 COW 장치의 크기가 정해져 있고, 가득 차면 스냅샷을 더 쓸 수 없게 되어 오류를 돌려준다. 그래서 여유 공간을 감시하고 가득 차기 전에 늘려야 한다.[^dm]
- **LVM thin pool:** 풀이 가득 차면 설정에 따라 쓰기를 바로 오류로 처리하거나(error), 공간이 늘어날 때까지 대기시킨다(queue).[^lvmthin]

## 5. 스냅샷을 만드는 계층

같은 "스냅샷"이라는 이름이라도 어느 계층에서 만드는지에 따라 범위와 동작이 다르다.

| 계층 | 예 | 스냅샷 대상 |
| --- | --- | --- |
| 스토리지 어레이 | SAN·NAS 장비, 클라우드 블록 스토리지 | 볼륨·LUN |
| 하이퍼바이저 | VM 스냅샷 | VM의 가상 디스크(설정과 메모리 포함 여부는 제품마다 다름) |
| 볼륨 관리자 | Linux LVM, Windows VSS | 논리 볼륨 |
| 파일시스템 | ZFS, Btrfs | 파일시스템·데이터셋 |

어느 계층이든 [[Linux Block Layer|블록 계층]] 아래에서 보면 "바뀐 블록을 따로 남긴다"는 원리는 같다. VSS는 스냅샷을 만드는 공급자(provider)가 소프트웨어일 수도 있고 스토리지 어레이일 수도 있다고 설명한다.[^vss]

## 6. 스냅샷과 데이터 일관성

스냅샷은 만든 순간의 디스크 상태를 고정한다. 그 순간 애플리케이션이 메모리에 들고 있던 데이터나 쓰는 도중의 데이터는 들어가지 않는다. 이렇게 갑자기 전원이 꺼진 순간과 같은 상태를 crash-consistent라고 한다. DB는 이런 상태에서도 재기동할 때 로그로 복구하도록 설계되어 있지만, 복구 과정이 필요하다.

애플리케이션이 데이터를 정리해 디스크에 쓴 뒤 만든 스냅샷은 application-consistent라고 한다. Windows의 VSS는 writer가 열린 트랜잭션을 마무리하고 캐시를 디스크에 비우도록 조율한 뒤 섀도 복사본을 만든다.[^vss] 동기화 중의 일관성 문제는 [[Delta Sync]]에도 정리되어 있다.

## 7. 스냅샷과 백업의 관계

같은 스토리지 안의 스냅샷은 원본과 블록을 공유하므로, 스토리지 자체가 고장 나면 스냅샷도 함께 잃는다. 그래서 스냅샷만으로는 백업을 대신할 수 없다. 대신 스냅샷으로 시점을 고정한 뒤 그 내용을 다른 저장소로 복사하면 백업이 된다. 실제로 AWS EBS 스냅샷이나 Zadara VPSA의 Backup to Object Storage는 스냅샷을 오브젝트 스토리지로 옮겨 보관한다.[^ebs][^b2os] 자세한 비교는 [[스냅샷과 백업의 차이]]에 정리했다.

## 8. 마이그레이션에서의 쓰임

서버를 옮기는 동안에도 소스 서버에는 쓰기가 계속된다. 복제 도구는 스냅샷으로 한 시점을 고정해 그 시점 기준으로 데이터를 읽고, 이후 바뀐 부분을 따로 추적해 증분으로 보낸다. 이때 스냅샷의 변경분을 담을 여유 공간이 소스에 필요하고, 하루 변경량이 많을수록 그 공간도 커진다. 구체적인 요구량은 제품마다 다르므로 각 제품 문서에서 확인해야 한다.

초기 복제는 스냅샷이 공유를 끊고 다른 위치로 데이터를 보내는 작업이므로, 같은 스토리지 안의 스냅샷과 달리 사용 중인 데이터 전체를 전송해야 한다. 전송 시간 계산은 [[Bandwidth]]와 [[Delta Sync]]를 함께 참고한다.

## 9. 관련 문서

- [[Block Storage]] · [[Linux Block Layer]] · [[Storage]] · [[Object Storage]]
- [[Delta Sync]] · [[Replication Levels]] · [[Cutover]]
- 관련 질문: [[스냅샷이 처음에 용량을 거의 차지하지 않는 이유]] · [[스냅샷과 백업의 차이]] · [[백업 서버의 분리와 아키텍처 표기]]

## 10. 출처

[^zfs]: OpenZFS, [zfsconcepts(7)](https://openzfs.github.io/openzfs-docs/man/master/7/zfsconcepts.7.html), Snapshots 절. 스냅샷은 처음에 풀에서 추가 공간을 쓰지 않고, 현재 데이터가 바뀌면서 공간을 쓴다.
[^lvmthin]: LVM2, [lvmthin(7)](https://man7.org/linux/man-pages/man7/lvmthin.7.html). thin LV와 스냅샷의 데이터 블록 공유, 스냅샷 삭제가 항상 공간 확보로 이어지지 않는 이유, 풀이 가득 찼을 때의 error·queue 동작.
[^dm]: Linux Kernel Documentation, [Device-mapper snapshot support](https://docs.kernel.org/admin-guide/device-mapper/snapshot.html). 바뀐 청크만 COW 장치에 저장하고, COW 장치가 가득 차면 스냅샷이 비활성화된다.
[^vss]: Microsoft Learn, [Volume Shadow Copy Service](https://learn.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service). 전체 복사·Copy-on-Write·Redirect-on-Write 방식, writer의 역할, 시스템 공급자의 CoW 사용.
[^ebs]: AWS, [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html). 증분 저장, Amazon S3 보관, 스냅샷 삭제 시 그 스냅샷만 참조하는 데이터만 제거.
[^b2os]: Zadara, [VPSA User Guide: Backup to Object Storage](https://guides.zadara.com/vpsa-guide/latest/backup-to-object-storage.html). VPSA 스냅샷을 원격 오브젝트 스토리지로 옮겨 보관하는 기능.

## 둘러보기

[[Knowledge Base/index|전체 개념 목록]] · [[Storage 분류|Storage]]
