---
unique-page-id: 42762409
description: Marketo 관리자를 위한 Sales Insight 페이지에 대해 알아봅니다. 작업 구성 및 MSI 설정에 액세스합니다.
title: Marketo 관리자용 Sales Insight 페이지
exl-id: d98bc9d8-1a72-405f-b1d7-b71ad88c8493
feature: Marketo Sales Insights
TQID: 'https://experienceleague.adobe.com/FTOgWRDvY14tovIUclyWrED5DBXcHXH8APcprG-DlK4'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: 62f69a42-2389-532a-9af6-0e08fdaa397f
    internal-label: Marketo Sales Insights
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '373'
ht-degree: 2%
---
# Marketo 관리자용 [!DNL Sales Insight] 페이지 {#sales-insight-page-for-marketo-admins}

Marketo 관리자는 [!DNL Sales Insight]에서 특정 권한을 가집니다. 아래에 있는 내용에 대해 알아보십시오.

## Soap API 구성 {#soap-api-configuration}

이러한 자격 증명은 [!DNL Salesforce]에서 MSI를 사용하기 위해 [!DNL Salesforce] 계정을 Marketo 인스턴스에 연결하는 데 사용됩니다.

![](assets/one-1.png)

## Rest API 구성 {#rest-api-configuration}

이 자격 증명은 [!DNL Salesforce]에서 MSI Insights 대시보드를 사용하기 위해 [!DNL Salesforce] 계정을 Marketo 인스턴스에 연결하는 데 사용됩니다.

![](assets/two-1.png)

## 개인 점수 설정 {#person-score-settings}

* **[!UICONTROL Stars]**: 별표는 다른 잠재 고객 대비 총 잠재 고객 점수를 나타냅니다.
* **[!UICONTROL Flames]**: 불길이 긴급도를 나타냅니다. 잠재 고객 점수가 최근 얼마나 변경되었는지 나타냅니다.

기본적으로 [!DNL Marketo Sales Insight]은(는) [리드 점수] 필드를 사용하여 별과 불꽃을 계산합니다. 그러나 다른 필드를 선택하려면 다음 방법을 사용하십시오.

1. Marketo의 **[!UICONTROL Admin]** 영역에서 **[!UICONTROL Sales Insight]**&#x200B;을(를) 클릭합니다.

   ![](assets/four.png)

1. [!UICONTROL Lead Scoring Settings]에서 **[!UICONTROL Edit]**&#x200B;을(를) 클릭합니다.

   ![](assets/five.png)

1. 별표에 사용할 필드를 선택합니다.

   ![](assets/six.png)

1. 화염에 사용할 필드를 선택합니다.

   ![](assets/seven.png)

1. **[!UICONTROL Save]**&#x200B;를 클릭합니다. 영업 insight을 다시 계산하는 데 시간이 걸릴 수 있습니다. 나중에 CRM을 확인하여 별과 불꽃을 볼 수 있습니다.

   ![](assets/eight.png)

   >[!TIP]
   >
   >사용자 정의 점수 필드가 없는 경우 [만드는 방법](/help/marketo/product-docs/administration/field-management/create-a-custom-field-in-marketo.md)을 참조하세요.

   >[!MORELIKETHIS]
   >
   >[별과 불꽃놀이](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/features/stars-and-flames/customize-stars-and-flames.md)

## 설정 {#settings}

![](assets/nine.png)

**구독 취소 설정:**

[!UICONTROL No Template], [!UICONTROL Standard Emails] 및 [!UICONTROL Operational emails]에 대한 다음 구독 취소 설정 중에서 선택할 수 있습니다.

* [!UICONTROL Respect Unsubscribe Setting]
* [!UICONTROL Respect Unsubscribe Settings when more than 1 recipient]
* [!UICONTROL Respect Unsubscribe Settings when more than 5 recipients]
* [!UICONTROL Ignore Unsubscribe Settings]

**서식 파일을 잠글 수 있는 기능 사용:**

사용하도록 설정하면 MSI 사용자가 [!DNL Salesforce]에서 전자 메일을 보내는 동안 템플릿을 편집할 수 없습니다.

**RSS 피드 사용:**

사용하도록 설정하면 MSI 사용자는 RSS 피드에서 [!DNL Salesforce]의 리드 피드를 비롯한 해당 리드 피드를 볼 수 있습니다. &quot;[!UICONTROL Token Expiration]&quot; 기능이 비활성화된 경우에만 RSS 피드가 작동할 수 있습니다.

**토큰 만료:**

토큰 만료는 기능 관리자에서 제어합니다. 활성화/비활성화하려면 [Marketo 지원](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하세요. 활성화되면 모든 Marketo 토큰이 10분 내에 만료됩니다. 비활성화하면 Marketo 토큰이 만료되지 않습니다.

토큰 만료를 활성화하기 전에 생성된 토큰은 유효성 검사에 필요한 만료 시간이 없으므로 현재 기능이 활성화되어 있더라도 만료되지 않습니다.

토큰 만료를 사용하도록 설정한 후 생성된 토큰의 만료 시간은 10분이므로 기능을 사용하지 않도록 설정한 후에도 10분 안에 만료됩니다.

토큰 동작은 생성 시점(현재 기능 상태가 아닌 토큰 만료 기능이 활성화/비활성화되었을 때)을 기반으로 합니다.
