---
description: 테스트를 위해 Sales Insight Actions 샌드박스를 설정하는 방법을 알아봅니다. 프로비저닝을 요청하고 인스턴스를 활성화한 다음 Salesforce 샌드박스에 연결합니다.
title: Sales Insight Actions 샌드박스 설정
exl-id: 8bc3a8a6-7fbc-4cbe-99a7-21b066ec4f96
TQID: https://experienceleague.adobe.com/ZHly-bUFbbQwoOD-rheE4vfLCihBCplRjT0SNibBCc4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '690'
ht-degree: 2%
---
# Sales Insight Actions 샌드박스 설정 {#set-up-a-sales-insight-actions-sandbox}

>[!NOTE]
>
>Marketo Sales Insight Actions는 [Marketo Sales Insight 패키지](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}를 통해 Salesforce CRM과만 통합되는 웹 기반 애플리케이션입니다. 이를 때로 &quot;Marketo 영업&quot; 또는 간단히 &quot;작업&quot;이라고 합니다.

Marketo 샌드박스가 있는 경우 테스트 목적으로 샌드박스와 함께 사용할 작업 인스턴스를 활성화할 수 있습니다.

작업 인스턴스를 설정할 때 Salesforce 샌드박스 또는 Salesforce 프로덕션에서 작동하도록 구성할지 여부를 결정해야 합니다. 이는 Salesforce에서는 각 종단점에 대해 서로 다른 끝점을 사용하고, 작업에서는 Salesforce에 대한 연결을 사용하여 사용자를 활성화하고 인증하기 때문입니다.

Salesforce 샌드박스 인스턴스에서 작동하도록 작업 인스턴스를 설정하려면 아래 단계를 따르십시오.

>[!NOTE]
>
>사용자가 [작업 시트를 활성화](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-checklist.md){target="_blank"}하는 방법에 대해 자세히 알아볼 수 있습니다. 사용자가 [Salesforce을 통해 인증](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}하는 방법에 대해서도 배울 수 있습니다. 또한 사용자가 전자 메일 및 암호를 인증하도록 하려는 경우 [로그인 관리 설정 문서](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}에서 이에 대해 자세히 알아볼 수 있습니다.

## Marketo 샌드박스에 프로비저닝할 작업 인스턴스 요청 {#request=an-actions-instance}

요청하지 않는 한 Marketo 샌드박스 인스턴스에 대해 Sales Insight 작업이 활성화되지 않습니다. Adobe 계정 팀(계정 관리자)에 문의하여 요청을 제출하십시오.

## Marketo 샌드박스에 대한 작업 계정 프로비저닝 {#provision-your-actions-account}

Marketo 샌드박스에 대해 작업 이 활성화되면 아래 단계에 따라 새 인스턴스를 활성화해야 합니다.

1. Marketo 샌드박스 인스턴스에 로그인합니다.

1. **관리자**(으)로 이동합니다.

1. **판매 Insight**&#x200B;을(를) 선택합니다.

1. **작업 구성**&#x200B;을 선택합니다.

   >[!IMPORTANT]
   >
   >이메일 주소는 샌드박스와 프로덕션 인스턴스 모두에서 하나의 작업 인스턴스에만 사용할 수 있습니다. 프로덕션 및 샌드박스 간에 여러 인스턴스에 액세스해야 하는 관리자의 경우 각각에 대해 다른 이메일 주소를 사용해야 합니다.

1. 프로비저닝 카드에서 Sales Insight 작업 인스턴스에 초대할 사용자를 선택합니다.

## 작업 인스턴스 활성화 {#activate-your-actions-instance}

Salesforce 프로덕션 계정으로 작업 인스턴스를 활성화해야 합니다. 활성화되면 Salesforce 샌드박스 계정으로 전환할 수 있습니다.

1. 보낸 초대를 찾습니다.

1. **시작하기** 링크를 클릭합니다.

1. Salesforce 프로덕션 인스턴스로 를 활성화합니다.

1. 화면의 지침에 따라 계정을 설정합니다. 자세한 개요는 [사용자 온보딩 문서](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-guide.md){target="_blank"}를 확인하십시오.

## Salesforce 샌드박스 인스턴스와 호환되도록 작업 인스턴스 준비 {#prepare-your-actions-instance}

작업을 수행하려면 먼저 Salesforce 프로덕션 사용자로 새 인스턴스를 활성화해야 합니다. 활성화하면 다음 단계를 사용하여 인스턴스가 Salesforce Sandbox와 호환되도록 준비할 수 있습니다.

1. 필요한 경우 사용자 이름과 암호로 로그인할 수 있도록 로그인 설정을 &quot;모든 로그인 방법&quot;으로 업데이트합니다. 원하는 경우 모든 것이 구성된 후 &quot;Salesforce만&quot;으로 다시 전환할 수 있습니다. [여기에서 이 작업을 수행하는 방법 보기](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}.

1. Salesforce 프로덕션에서 연결을 끊고 Salesforce 샌드박스에 연결합니다. [여기에서 연결 방법 보기](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-integration/connect-your-sales-insight-actions-account-to-salesforce.md){target="_blank"}. 3단계의 경우 &quot;Salesforce&quot; 대신 &quot;샌드박스&quot;를 선택합니다. 이미 연결되어 있는 경우 Salesforce 연결 및 사용자 지정 탭에 연결을 끊는 옵션이 표시됩니다.

>[!NOTE]
>
>Salesforce 인스턴스에 대한 사용자 지정 도메인이 있는 경우 Salesforce에 연결하거나 작업에 로그인하기 전에 Salesforce 인스턴스에 로그인하는 것이 좋습니다.

## 작업 인스턴스가 Salesforce 샌드박스와 호환되도록 변환되도록 요청 {#request-your-actions-instance-be-converted}

1. 새 Sales Insight 작업 인스턴스가 Salesforce 샌드박스와 호환되도록 구성되도록 요청하려면 [Marketo Engage 지원](https://experienceleague.adobe.com/support/v2/?lang=ko){target="_blank"}에 문의하십시오.

1. toutapp.com/login 페이지의 &quot;Salesforce으로 로그인&quot; 단추를 사용하여 로그인하여 모든 것이 올바르게 구성되어 있는지 테스트합니다.

   ![](assets/set-up-a-sales-insight-actions-sandbox-1.png)

   >[!TIP]
   >
   >이때 문제가 발생하면 암호 재설정을 요청하고 암호를 사용하여 계정에 다시 액세스할 수 있습니다.

이제 인스턴스를 Salesforce 샌드박스 인스턴스와 함께 사용할 수 있습니다. Salesforce에서 [Salesforce 자동 로그인](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}을 사용하려면 [로그인 관리 설정](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}에서 &quot;Salesforce 전용&quot;으로 다시 전환할 수 있습니다.

>[!NOTE]
>
>* [판매 Insight 작업 계정을 Salesforce에 연결](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-integration/connect-your-sales-insight-actions-account-to-salesforce.md){target="_blank"}
>* [영업 Insight 작업 사용자 온보딩 안내서](/help/marketo/product-docs/marketo-sales-insight/actions/getting-started/sales-insight-actions-user-onboarding-guide.md){target="_blank"}
>* [Salesforce에서 자동 로그인](/help/marketo/product-docs/marketo-sales-insight/actions/admin/auto-login-from-salesforce.md){target="_blank"}
>* [로그인 관리 설정](/help/marketo/product-docs/marketo-sales-insight/actions/admin/login-management-settings.md){target="_blank"}
