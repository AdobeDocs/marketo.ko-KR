---
unique-page-id: 11378713
description: Marketo 사용자 지정 개체에 대한 스마트 캠페인 스마트 목록에서 트리거를 추가 또는 변경하고, 트리거를 추가하고 제한을 설정하는 단계와 함께 사용자 지정 개체를 사용하는 방법입니다.
title: 사용자 정의 오브젝트 변경 사항 트리거
exl-id: a2a3d82f-33ae-4191-b114-dbbf944a66c8
feature: Custom Objects
TQID: 'https://experienceleague.adobe.com/KjZuM-gPLIFa1umPF4pzN2OTak51i9I5TUcC7SacmZ8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '196'
ht-degree: 6%
---
# 사용자 정의 오브젝트 변경 사항 트리거 {#trigger-off-custom-object-changes}

>[!NOTE]
>
>이 기능은 다음 경우에만 사용할 수 있습니다.
>
>* 기본 [!DNL Salesforce] 또는 [!DNL Microsoft Dynamics] 통합을 통해 동기화된 사용자 지정 개체가 아닌 Marketo 사용자 지정 개체에서만 사용됩니다.
>
>* 트리거로, 필터가 아님
>
>사용자 지정 개체 변경 트리거를 사용하려면 [Marketo 지원](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하십시오.

스마트 캠페인의 스마트 목록에서 사용자 지정 개체가 개인 또는 회사에 추가될 때 흐름 작업을 트리거할 수 있습니다. 사용자 지정 개체의 _변경_&#x200B;을 트리거로 사용하는 스마트 목록을 만들 수도 있습니다. 예를 들어 과정 이름이 업데이트되면 이메일을 보내는 데 사용합니다.

>[!NOTE]
>
>사용자 지정 개체 레코드를 변경할 때 활동 로그 항목이 만들어지지 않습니다.

1. Marketo Engage에서 **[!UICONTROL Marketing Activities]**(으)로 이동합니다.

   ![](assets/trigger-off-custom-object-changes-1.png)

1. 기존 스마트 캠페인을 만들거나 열고 스마트 목록을 선택합니다.

   ![](assets/trigger-off-custom-object-changes-2.png)

1. 필요한 트리거를 검색하여 캔버스로 드래그합니다.

   ![](assets/trigger-off-custom-object-changes-3.png)

1. [!UICONTROL trigger attribute]을(를) 선택합니다.

   ![](assets/trigger-off-custom-object-changes-4.png)

1. 필요한 경우 제한을 설정합니다.

   ![](assets/trigger-off-custom-object-changes-5.png)

1. 변경 사항이 자동으로 저장됩니다.

   ![](assets/trigger-off-custom-object-changes-6.png)

   >[!NOTE]
   >
   >* [스마트 목록 만들기](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/creating-a-smart-list/create-a-smart-list.md)
   >* [Marketo 사용자 지정 개체 이해](/help/marketo/product-docs/administration/marketo-custom-objects/understanding-marketo-custom-objects.md)
