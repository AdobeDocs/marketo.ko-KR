---
unique-page-id: 2359447
description: 보고 및 다이내믹 콘텐츠를 위해 사용자를 그룹화하는 세그멘테이션을 만드는 방법을 알아봅니다. 데이터베이스에 세그먼트를 추가하고 순서를 설정한 다음 세그먼트 규칙을 정의합니다.
title: 세분화 만들기
exl-id: a7907f1d-bc78-4b63-9875-044e96609755
feature: Segmentation
TQID: https://experienceleague.adobe.com/Xp4uo4aDMkK9Di3Dp0ufHnxgg8ci7YDD2qOO6rZwI7M
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: cdd4e0f6-e87e-453f-88ee-2ee54a7de272
    internal-label: Dynamic content
  - id: df8eb12b-4f82-491f-acbb-d74012ca5654
    internal-label: Snippets
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 2%
---
# 세분화 만들기 {#create-a-segmentation}

세그먼테이션을 사용하면 보고 및 다이내믹 콘텐츠를 위해 사용자를 개별 프로필로 그룹화할 수 있습니다. 만드는 방법은 다음과 같습니다.

1. **[!UICONTROL Database]**(으)로 이동합니다.

   ![](assets/create-a-segmentation-1.png)

1. **[!UICONTROL New]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL New Segmentation]**&#x200B;을(를) 클릭합니다.

   ![](assets/create-a-segmentation-2.png)

   >[!TIP]
   >
   >최대 20개의 세그먼트를 만들 수 있습니다.

1. **[!UICONTROL Name]**&#x200B;을(를) 입력하고 **[!UICONTROL Add Segment]**&#x200B;을(를) 클릭하여 이름을 지정하십시오.

   ![](assets/create-a-segmentation-3.png)

   >[!NOTE]
   >
   >기본값을 이동하거나 편집하거나 삭제할 수 없습니다.

1. 세그먼트를 원하는 만큼 추가합니다(최대 100개).

   ![](assets/create-a-segmentation-4.png)

   >[!CAUTION]
   >
   >세그먼테이션에서 만들 수 있는 총 세그먼트 수는 사용된 필터의 수와 유형 및 세그먼트의 로직이 얼마나 복잡한지에 따라 다릅니다. 표준 필드를 사용하여 최대 100개의 세그먼트를 만들 수 있지만 다른 유형의 필터를 사용하면 복잡성이 증가하여 세그먼테이션이 승인되지 않을 수 있습니다. 일부 예는 사용자 정의 필드, 목록 멤버, 리드 소유자 필드 및 수익 단계입니다.
   >
   >승인 중에 오류 메시지가 표시되고 세분화의 복잡성을 줄이는 데 도움이 필요한 경우 [Marketo 지원](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하십시오.

1. 세그먼트를 드래그 앤 드롭하여 순서를 변경합니다. 완료되면 **[!UICONTROL Create]**&#x200B;을(를) 클릭합니다.

   ![](assets/create-a-segmentation-5.png)

   >[!NOTE]
   >
   >정의된 [주문](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/segmentation-order-priority.md)에서 첫 번째 일치하는 세그먼트에 대한 자격이 사용자에게 부여됩니다.

   >[!NOTE]
   >
   >세그먼테이션을 사용하려면 먼저 세그먼트 규칙을 정의해야 합니다.

   축하합니다! 다이내믹 콘텐츠 사용에 한 걸음 더 가까워졌습니다.

   >[!MORELIKETHIS]
   >
   >[세그먼트 규칙 정의](/help/marketo/product-docs/personalization/segmentation-and-snippets/segmentation/define-segment-rules.md)
