---
description: 실패한 데이터 로깅에 대한 Salesforce 진단 및 오류 메시지를 이해합니다. 진단 페이지에 액세스하여 오류 치트 시트 를 사용하여 문제를 해결합니다.
title: Salesforce 진단
exl-id: c449f938-9615-47cb-b232-613ec29068a3
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/FMRaCIwUGnTuyrIEi%2D%2D%2D7I4Tir-uwrZnzYWZxrOkwWg'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 0%
---
# [!DNL Salesforce] 진단 {#salesforce-diagnostics}

[!DNL Salesforce] 통합의 일부에는 웹 응용 프로그램 내의 [!DNL Salesforce] 진단 페이지가 포함되어 있습니다. 이 페이지는 [!DNL Salesforce]&#x200B;(으)로 실패한 데이터 로깅에서 오류를 캡처합니다. 이 오류는 도움이 될 수 있지만 항상 읽을 수는 없습니다. 따라서 오류 메시지를 설명하는 데 도움이 되는 치트 시트를 구성합니다.

## Access 진단 {#access-diagnostics}

1. 톱니바퀴 아이콘을 클릭하고 **[!UICONTROL Settings]**&#x200B;을(를) 선택합니다.

   ![](assets/salesforce-diagnostics-1.png)

1. [!UICONTROL Integrations]에서 **[!UICONTROL Diagnostics]**&#x200B;을(를) 클릭합니다.

   ![](assets/salesforce-diagnostics-2.png)

## 오류 치트 시트 {#error-cheat-sheet}

**오류:** API_CURRENT_DISABLED
**범주:** 액세스/유효성 검사
이 사용자에 대해 **메시지:** API를 사용할 수 없습니다.
**진행 상황:** 사용자에게 API 액세스 권한이 없습니다.
**문제 해결 단계:** [!DNL Salesforce] 관리자가 사용자 API 액세스 권한을 부여해야 합니다.

**오류:** AUTHENTICATION_FAILURE
**범주:** 인증
**메시지:** 잘못된 권한 부여: 인증 실패
**진행 상황:** 인증 실패
**문제 해결 단계:** [!DNL Salesforce]에서 연결을 끊은 다음 다시 연결합니다.

**오류:** CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY
**범주:** 액세스/유효성 검사
**메시지:** {&quot;errorCode&quot;:&quot;INVALID_SESSION_ID&quot;,&quot;message&quot;:&quot;세션이 만료되었거나 잘못됨&quot;}
**진행 상황:**

1 - 트리거 코드로 인해 업데이트가 실패합니다.
2 - 사용자에게 지정된 개체에 대한 개체 수준의 쓰기 권한이 없습니다.

**문제 해결 단계:**

1 - 실패한 트리거를 검토합니다.
2 - 객체에 대해 사용자에게 쓰기 액세스 권한을 부여하거나 객체에 쓰려는 기능을 비활성화합니다.

**오류:** CANNOT_UPDATE_CONVERTED_LEAD
**범주:** 기타
**메시지:**&#x200B;에서 전환된 잠재 고객을 참조할 수 없습니다.
**진행 상황:** 연락처 및 잠재 고객에 대한 가장 최근 활동 로깅 중에 전환된 잠재 고객에 로그인하려고 합니다. 투구용으로도 이런 게 몇 개 보였어요.
**문제 해결 단계:** 이와 관련된 인스턴스를 [지원 팀](https://experienceleague.adobe.com/support/v2/?lang=ko)에 보고하십시오.

**오류:** ENTITY_IS_LOCKED
**범주:** 액세스/유효성 검사
**메시지:** 편집할 엔터티가 잠겨 있습니다.
**진행 중인 작업:** 승인 진행 중인 레코드에서 승인을 가진 사용자가 승인하거나 거부할 때까지 추가 편집 내용이 잠깁니다.
**문제 해결 단계:** 위의 내용을 참조하십시오.

**오류:** EXPIRED_ACCESS
**범주:** 인증
**메시지:** 잘못된 부여: 만료된 액세스/새로 고침 토큰
**진행 상황:** 액세스 또는 새로 고침 토큰이 만료되었습니다. 토큰은  [!DNL Salesforce]&#x200B;[&#128279;](https://salesforce.stackexchange.com/questions/10759/invalid-grant-expired-access-refresh-token-error-when-authenticating-access-via)의 세션 설정에 따라 만료됩니다.
**문제 해결 단계:** 다시 인증해야 합니다. [!DNL Salesforce] 연결을 끊고 다시 연결합니다.

**오류:** FAILED_WRITE
**범주:** 간헐적
**메시지:** 파일의 끝에 도달했습니다.
**현재 상황:** [!DNL Salesforce]의 성능 문제는 고객측의 최적 조건이 아닌 트리거로 인해 발생할 수 있습니다.
**문제 해결 단계:** 다시 시도 논리에서 이 작업을 처리해야 합니다. 아직 작동하지 않는 경우 [!DNL Salesforce] 관리자와 협력하여 문제가 있는 트리거를 해결하십시오.

**오류:** FIELD_CUSTOM_VALIDATION_EXCEPTION
**범주:** 액세스/유효성 검사
**메시지:**&#x200B;은(는) 고객마다 다릅니다.
**진행 상황:** 개체에 대한 사용자 지정 유효성 검사 규칙이 실패했습니다.
**문제 해결 단계:** 이 오류의 원인이 되는 사용자 지정 유효성 검사 규칙을 확인하십시오. 이 규칙은 사용자 정의 규칙이므로 일회성으로 오류를 처리해야 합니다.

**오류:** FIELD_FILTER_VALIDATION_EXCEPTION
**범주:** 액세스/유효성 검사
**메시지:** 값이 없거나 필터 조건과 일치하지 않습니다.
**진행 상황:** 업데이트 시 [!DNL Salesforce]의 기존 잘못된 데이터가 적용됩니다.
**문제 해결 단계:** 위의 내용을 참조하십시오.

**오류:** FIELD_INTEGRITY_EXCEPTION
**범주:** 액세스/유효성 검사
**메시지:** 기존 국가/지역이 필드: 시/도 코드에 대한 상태 값을 인식하지 않습니다.
**진행 상황:** 업데이트 시 [!DNL Salesforce]의 기존 잘못된 데이터가 적용됩니다.
**문제 해결 단계:** 위의 내용을 참조하십시오.

**오류:** 비활성 조직
**범주:** 인증
**메시지:** 잘못된 부여: 비활성 조직
**진행 상황:** [!DNL Salesforce] 조직이 더 이상 활성화되지 않습니다.
**문제 해결 단계:** 연결을 끊은 다음 [!DNL Salesforce]에서 다시 연결합니다.

**오류:** 비활성 사용자
**범주:** 인증
**메시지:** 잘못된 부여: 비활성 사용자
**진행 상황:** [!DNL Salesforce] 사용자가 더 이상 활성 상태가 아닙니다.
**문제 해결 단계:** 연결을 끊은 다음 [!DNL Salesforce]에서 다시 연결합니다.

**오류:** INSERT_UPDATE_DELETE_NOT_ALLOWED_DURING_MAINTENANCE
**범주:** 간헐적
**메시지:**(추가 메시지 없음)
**진행 상황:** [!DNL Salesforce] 인스턴스가 유지 관리 모드에 있습니다.
**문제 해결 단계:** 시스템 유지 관리가 완료될 때까지 기다린 후 로깅을 다시 시도하십시오.

**오류:** INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY
**범주:** 액세스/유효성 검사
**메시지:** 개체 ID에 대한 액세스 권한이 부족합니다.
**진행 상황:** 작업의 상위 레코드에 대한 액세스 권한이 없습니다.
**문제 해결 단계:** 위의 내용을 참조하십시오.

**오류:** INSUFFICIENT_ACCESS_OR_READONLY
**범주:** 액세스/유효성 검사
**메시지:** 개체 ID에 대한 액세스 권한이 부족합니다.
**진행 상황:** 사용자에게 쓰기 권한이 없으므로 가장 최근 활동 로깅에서 특정 레코드를 편집할 수 없습니다.
**문제 해결 단계:** [!DNL Salesforce]에서 사용자에게 액세스 권한을 부여하거나 해당 사용자에 대해 해당 개체에 대한 가장 최근 활동 로깅을 사용하지 않도록 설정하십시오.

**오류:** 잘못된 필드
**범주:** 간헐적
**메시지:** Net::ReadTimeout
**진행 상황:** 요청이 시간 초과되었습니다. 이는 너무 많은 느린 트랜잭션의 결과일 수 있습니다.
**문제 해결 단계:** 대기 시간 문제에 대한 잠재적 범인에 대한 기존 사용자 지정을 검토하거나 하나 또는 모든 개체에 대해 최근 활동 로깅을 사용하지 않도록 설정하여 로드를 줄이십시오.

**오류:** INVALID_FIELD_FOR_INSERT_UPDATE
**범주:** 액세스/유효성 검사
**메시지:** 필드를 만들거나 업데이트할 수 없습니다. MSE_Replaced__c. 이 필드의 보안 설정을 확인하십시오.
**현재 상황:** 사용자가 가장 최근 활동 로깅 트랜잭션을 수행하는 데 필요한 Sales Insight 작업 사용자 지정 필드에 대한 쓰기 액세스 권한이 없습니다. 팀이 패키지를 설치했지만 사용자에 대한 올바른 필드를 활성화하지 않았습니다.
**문제 해결 단계:** [!DNL Salesforce] 관리자는 사용자 지정 필드에 대한 액세스 권한을 부여하거나 가장 최근 활동 로깅을 해제해야 합니다.

**오류:** INVALID_GRANT
**범주:** 인증
**메시지:** 잘못된 권한 부여: ip 제한
**문제 발생:** [!DNL Salesforce]에 액세스하려고 하지만 IP 제한 사항이 있어 액세스할 수 없습니다.
**문제 해결 단계:** [!DNL Salesforce] 관리자가 IP를 관리해야 합니다. 사용자는 지원 팀에 연락하여 IP 주소를 받아야 합니다.

**오류:** 잘못된 유형
**범주:** 액세스/유효성 검사
**메시지:** CreatedDate, (작업에서 ID 선택) Email=&#39;emailid&#39;^ERROR(`Row:1:Column:53sObject` 유형 &#39;Lead&#39;)가 지원되지 않는 잠재 고객의 ID입니다. 사용자 지정 개체를 사용하려는 경우 엔티티 이름 뒤에 &#39;__c&#39;를 추가해야 합니다. 적절한 이름에 대해 WSDL 또는 설명 호출을 참조하십시오.
**진행 상황:** 사용자가 액세스할 수 없는 Salesforce의 개체 형식을 쿼리하려고 합니다. 이는 사용자가 잠재 고객 객체에 대한 올바른 액세스 권한을 가지고 있지 않은 것과 관련이 있을 수 있습니다.
**문제 해결 단계:** Salesforce의 잠재 고객 개체에 대한 읽기 및 업데이트 액세스 권한을 부여하거나 잠재 고객 레코드에 대한 전자 메일 로깅 및 가장 최근 활동 로깅을 끕니다.

**오류:** QUERY_TIMEOUT
**범주:** 간헐적
**메시지:** 쿼리 요청이 너무 오래 실행되고 있습니다.
**진행 상황:** 위의 내용을 참조하십시오.
**문제 해결 단계:** 다시 시도 논리에서 이 작업을 처리해야 합니다. 아직 작동하지 않는 경우 [!DNL Salesforce] 관리자와 협력하여 문제가 있는 트리거를 해결하십시오.

**오류:** REQUEST_LIMIT_EXCEEDED
**범주:** 간헐적
**메시지:**
1 - ConcurrentPerOrgLongTxn 제한 초과
2 - TotalRequests 제한 초과
3 - ConcurrentRequest
**진행 중:**
1 - 비효율적인 트리거 코드로 인해 동시 요청 제한이 초과되었습니다.
2 - 통합이 너무 많으면 조직이 24시간 순환 기간을 넘깁니다.
**문제 해결 단계:**
1 - 영향을 받는 객체의 기존 트리거를 검토합니다. 하나 이상의 객체에 대한 롤업 로깅을 비활성화할 수 있습니다.
2 - [!DNL Salesforce]에서 API 호출을 더 구입합니다. 하나 이상의 객체에 대한 롤업 로깅을 비활성화할 수 있습니다.

**오류:** REQUIRED_FIELD_MISSING
**범주:** 액세스/유효성 검사
**메시지:** 필수 필드가 누락되었습니다. `[Amount_Committed_Private_Capital__c]`
**진행 상황:** 일반적으로 가장 최근 활동 로깅에 대해 발생합니다. 사용자 정의 필드가 필수로 설정되었지만 필드에 빈 값이 있습니다. 이 문제는 레코드가 사용자 정의 필드의 빈 값으로 만들어진 다음 필수 항목으로 만들어진 경우에 발생할 수 있습니다. 사용자 정의 필드를 터치하지 않더라도 레코드를 업데이트하려고 하면 요구 사항이 적용됩니다.
**문제 해결 단계:** 누락된 필드의 값을 수동으로 업데이트합니다. 그런 다음 Sales Insight 작업에서 메시지를 다시 시도할 수 있습니다.

**오류:** 서버를 사용할 수 없음
**범주:** 간헐적
**메시지:** 서버 사용 중
**현재 상황:** [!DNL Salesforce]에 성능 문제가 발생했습니다. 이는 고객의 최적 상태가 아닌 트리거로 인해 발생할 수 있습니다.
**문제 해결 단계:** 다시 시도 논리에서 이 작업을 처리해야 합니다. 아직 작동하지 않는 경우 [!DNL Salesforce] 관리자와 협력하여 문제가 있는 트리거를 해결하십시오.

**오류:** TXN_SECURITY_NO_ACCESS
**범주:** 액세스/유효성 검사
**메시지:** 조직의 보안 정책으로 인해 요청한 작업이 허용되지 않습니다. 관리자에게 문의하십시오.
**진행 상황:** 보안 제한이 설정되어 있습니다. <https://developer.salesforce.com/forums/?id="record> ID를 참조하세요.&quot;
**문제 해결 단계:** [!DNL Salesforce] 관리자에게 문의하여 특정 제한 사항을 확인하십시오.

**오류:** UNABLE_TO_LOCK_ROW
**범주:** 간헐적
**메시지:**&#x200B;이(가) 이 레코드 또는 1개의 레코드 &quot;레코드 ID&quot;에 대한 단독 액세스 권한을 얻을 수 없습니다.
**진행 중:** 동일한 레코드에 액세스하려고 여러 번 시도하는 트리거가 있을 수 있습니다(그룹 전자 메일의 경우).
**문제 해결 단계:** 다시 시도 논리에서 이 작업을 처리해야 합니다. 아직 작동하지 않는 경우 [!DNL Salesforce] 관리자와 협력하여 문제가 있는 트리거를 해결하십시오.

**오류:** 알 수 없는 예외
**범주:** 기타
**메시지:** 알 수 없는 예외가 발생했습니다.
**진행 중인 작업:** [!DNL Salesforce]에서 처리되지 않은 예외.
**문제 해결 단계:** [!DNL Salesforce]&#x200B;(으)로 대소문자를 만들고 오류 메시지의 숫자 값을 복사합니다. 오류를 제대로 처리하지 않는 [!DNL Salesforce] 코드입니다.
