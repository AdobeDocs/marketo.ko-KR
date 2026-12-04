---
unique-page-id: 2360309
description: 작업 영역에서 마케팅 자산을 구성하는 방법과 개인 파티션이 별도의 데이터베이스로 작동하는 방법에 대해 알아봅니다.
title: 작업 영역 및 개인 파티션 이해
exl-id: 27d00a0d-ebf1-4dff-b41e-1644ec9dbd28
feature: Partitions, Workspaces
TQID: 'https://experienceleague.adobe.com/Ex-WBSNYTFvevcwryuO4CzUsg79nOmjkVx4WMUx9nqA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: b4e49ca2-9149-5443-90e6-11978bb87c2f
    internal-label: Partitions
  - id: fffc2f21-ba05-5d98-924c-16da987a5b69
    internal-label: Workspaces
subfeature_v2:
  - id: d0251300-e25f-466f-9856-7e11ce8fa7aa
    internal-label: Smart lists
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 74%
---
# 작업 영역 및 개인 파티션 이해 {#understanding-workspaces-and-person-partitions}

## 작업 영역 {#workspaces}

>[!CAUTION]
>
>작업 영역은 설정하기 복잡할 수 있습니다. [Marketo 지원 센터](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하여 올바른 지원인지 확인하십시오.

작업 영역은 프로그램, 랜딩 페이지, 이메일 등과 같은 마케팅 에셋을 보유한 Marketo의 개별 영역입니다. 작업 영역은 여러 사람이 사용할 수 있습니다. 각 사용자는 하나 이상의 작업 영역에 액세스할 수 있습니다.

>[!NOTE]
>
>**예**
>
>작업 영역을 사용하게 되는 몇 가지 이유:
>
>* 지역: 유럽, 아시아 및 북미 마케팅 부서는 각각 작업 영역을 가집니다.
>* 비즈니스 단위: [!DNL Quicken], [!DNL Quickbooks] 및 [!DNL TurboTax]는 각각 작업 영역을 가집니다.
>
>작업 영역이 서로 다른 이유는 마케팅 에셋이 완전히 다르기 때문입니다. 마케팅 에셋을 공유하는 경우에는 작업 공간이 사용자에게 적합한 도구가 아닐 수 있습니다.

>[!NOTE]
>
>[새 작업 영역을 만드는 방법](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-new-workspace.md)을 알아보세요.

## 작업 영역 전체 공유 {#sharing-across-workspaces}

다음 단계에서는 작업 공간 간에 에셋을 공유하는 방법을 설명합니다. 공유하고자 하는 모든 것에 대해 동일하게 작동합니다. 이 예제는 세분화를 보여줍니다.

>[!NOTE]
>
>에셋을 포함하는 상위 폴더는 하위 폴더가 아니라 공유할 수 있는 유일한 폴더입니다.

1. **[!UICONTROL Database]**&#x200B;를 클릭합니다.

   ![](assets/understanding-workspaces-and-person-partitions-1.png)

1. 세분화 폴더를 마우스 오른쪽 버튼으로 클릭하고 **[!UICONTROL New Folder]**&#x200B;를 클릭합니다.

   ![](assets/understanding-workspaces-and-person-partitions-2.png)

1. 폴더 이름을 지정하고 **[!UICONTROL Create]**&#x200B;를 클릭합니다.

   ![](assets/understanding-workspaces-and-person-partitions-3.png)

1. 공유하려는 에셋을 폴더로 이동합니다.

   ![](assets/understanding-workspaces-and-person-partitions-4.png)

1. 폴더를 마우스 오른쪽 버튼으로 클릭하고 **[!UICONTROL Share Folder]**&#x200B;를 선택합니다.

   ![](assets/understanding-workspaces-and-person-partitions-5.png)

1. 폴더를 공유할 작업 영역을 선택하고 **[!UICONTROL Save]**&#x200B;을 클릭합니다. 폴더 공유 대화 상자에는 보기 권한이 있는 작업 영역만 표시됩니다.

   ![](assets/understanding-workspaces-and-person-partitions-6.png)

   >[!NOTE]
   >
   >이제 원래 폴더에는 공유되었음을 나타내는 작은 녹색 화살표가 있습니다. 공유된 작업 영역에서는 폴더에 읽기 전용을 뜻하는 자물쇠가 표시됩니다.

이러한 항목은 여러 작업 영역에서 공유할 수 있습니다.

* 이메일 템플릿
* 랜딩 페이지 템플릿
* 모델
* 스마트 캠페인
* [스마트 목록](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/using-smart-lists/reference-a-list-or-smart-list-across-workspaces.md)
* [세분화](/help/marketo/product-docs/administration/workspaces-and-person-partitions/share-segmentations-across-workspaces-and-partitions.md)
* 스니펫

## 작업 영역 간 복제 {#cloning-across-workspaces}

템플릿이 아닌 에셋의 경우 프로그램 내에서 로컬 에셋으로 복제하는 것이 좋습니다. 적절한 액세스 수준을 사용하여 다음 에셋을 다른 작업 영역으로 끌어다 놓을 수 있습니다.

* 프로그램
* 이메일
* 랜딩 페이지
* 양식

>[!IMPORTANT]
>
>위에 나열된 모든 항목은 작업 영역 전반에서 복제할 수 있지만, 전자 메일, 양식 및 랜딩 페이지는 복제 시 _프로그램 내에 있어야 합니다_.

>[!NOTE]
>
>템플릿이 있는 에셋을 복제할 때는 해당 템플릿을 대상 작업 영역과 공유해야 합니다.

## 에셋을 다른 작업 영역으로 이동 {#moving-assets-to-other-workspaces}

에셋을 새 작업 영역으로 이동하려면 해당 에셋을 폴더에 넣고 그 폴더를 다른 작업 영역으로 드래그합니다.

>[!NOTE]
>
>구성원이 포함된 프로그램은 한 작업 영역에서 다른 작업 영역으로 이동할 수 없습니다.

## 개인 파티션 {#person-partitions}

사용자 파티션은 별도의 데이터베이스처럼 작동합니다. 각 파티션에는 다른 파티션과 중복 제거되거나 섞이지 않는 고유한 사용자가 있습니다. 비즈니스 사용 사례에 동일한 전자 메일 주소를 가진 중복 레코드가 필요한 경우 [Marketo 지원](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하십시오.

다음 구성에서는 [작업 영역](create-a-new-workspace.md)에 개인 파티션을 할당할 수 있습니다.

* 1개의 작업 영역과 1개의 개인 파티션(1:1)
* 한 작업 영역을 여러 개인 파티션에 할당(1:x)
* 한 사람에 대한 많은 작업 공간 파티션(x:1)

>[!NOTE]
>
>개인 파티션을 사용해야 하는 이유:
>
>* 작업 공간에는 다른 자산이 있을 뿐만 아니라 다른 사람도 공유하지 않습니다.
>* 다른 비즈니스 상의 이유로 중복 항목을 원하는 경우

>[!CAUTION]
>
>개인 파티션은 서로 상호 작용하지 않으므로 설정할 때 주의해야 합니다.

>[!NOTE]
>
>[개인 파티션 만들기](/help/marketo/product-docs/administration/workspaces-and-person-partitions/create-a-person-partition.md)에 대해 자세히 알아보십시오.
