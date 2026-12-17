---
unique-page-id: 13795536
description: Marketo Engage의 정적 목록을 사용하여 세그먼트를 만드는 방법(정적 목록을 사용하여 세그먼트 만들기 사용)에 대해 알아봅니다. 이 안내서를 사용하여 다음 단계를 완료하십시오.
title: 정적 목록을 사용하여 세그먼트 만들기
exl-id: 6652c1e2-2f07-4395-8c8d-c630517eb1e8
feature: Web Personalization
TQID: 'https://experienceleague.adobe.com/XiW8i6vn-Io7S19hxtaQ1om1Yt6BJTsHffB6QvKyxE4'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: 664d862c-1673-5ed4-a3d6-386ac83225e4
    internal-label: Web Personalization
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fc991156654611de1bb40218eed4576fe29edd85
workflow-type: tm+mt
source-wordcount: '225'
ht-degree: 7%
---
# 정적 목록을 사용하여 세그먼트 만들기 {#create-a-segment-using-a-static-list}

알려진 웹 방문자가 Marketo [정적 목록](/help/marketo/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/understanding-static-lists.md) 중 하나에 있는지 여부에 따라 웹 사이트를 방문할 때 세그먼트화하십시오.

>[!IMPORTANT]
>
>정적 목록 구성원 동기화가 공유 리소스입니다. 동기화가 10분마다 실행되도록 예약되어 있지만 멤버십 변경 사항이 RTP에 표시되는 데 최대 12시간이 걸릴 수 있습니다. 따라서 Marketo의 정적 목록에 사용자를 추가하거나 제거하는 작업이 RTP에 즉시 표시되지 않을 수 있습니다.

1. **[!UICONTROL Segments]** 으로 이동합니다.

   ![](assets/1.jpg)

1. **[!UICONTROL Create New]**&#x200B;를 클릭합니다.

   ![](assets/two.png)

1. 세그먼트 이름을 입력합니다.

   ![](assets/three.png)

1. 알려진 잠재 고객의 **[!UICONTROL Static Lists]**&#x200B;을(를) 캔버스로 드래그합니다.

   ![](assets/four-2.png)

1. 드롭다운을 클릭하여 **[!UICONTROL is]** 또는 **[!UICONTROL is not]**&#x200B;을(를) 선택하고(원하는 항목에 따라) 정적 목록의 이름을 입력하십시오.

   ![](assets/five-2.png)

1. 여러 목록을 추가하려면 **+**&#x200B;을(를) 클릭하여 각 목록에 대해 새 줄을 만들어야 합니다. 목록이 하나만 필요하면 [8단계](#eight)로 건너뜁니다.

   ![](assets/six-1.png)

1. 여러 목록(또는 여러 &quot;is not&quot; 목록)의 경우 [5단계](#five)에서 학습한 단계를 반복합니다.

   ![](assets/seven-2.png)

   >[!NOTE]
   >
   >및/또는 드롭다운은 바로 그것입니다. **[!UICONTROL and]**, **[!UICONTROL or]** 또는 **[!UICONTROL and/or]**&#x200B;을(를) 선택하려면 클릭하세요.

1. 세그먼트를 저장하려면 **[!UICONTROL Save]**&#x200B;을 클릭하고, 저장하고 [!UICONTROL Campaigns] 페이지로 이동하려면 **[!UICONTROL Save & Define Campaign]**&#x200B;을 클릭합니다.

   ![](assets/eight-1.png)
