---
unique-page-id: 1900587
description: Marketo에서 이메일 전송에 전용 IP 주소를 사용하는 방법을 알아봅니다. 전달성 컨설턴트로부터 IP 준비 및 DNS 설정에 대한 코칭을 받습니다.
title: 전용 IP 주소를 사용하여 이메일 보내기
exl-id: cc83cf43-8b6d-4869-9c4f-7f3d2cd82dfa
feature: Deliverability
TQID: 'https://experienceleague.adobe.com/eZdDKPbVZJ5CCk9J73Wn934Bachb-y-rzyKBCznhlPw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
subfeature_v2:
  - id: be80ef53-082b-4612-a88f-dfce57d36b02
    internal-label: Deliverability
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '449'
ht-degree: 5%
---
# 전용 IP 주소를 사용하여 이메일 보내기 {#use-your-dedicated-ip-addresses-to-send-emails}

하나 이상의 전용 IP에서 보내면 전송 평판을 완전히 제어할 수 있습니다.

>[!AVAILABILITY]
>
>전용 IP는 추가 기능 제품입니다. 모든 사용자가 프로그램에 전용 IP를 추가할 수 있는 것은 아닙니다. 전용 IP를 유지하려면 매월 100,000개 이상의 이메일을 보내야 하며 안정적인 캠페인 케이던스를 보유하고 있어야 합니다. Marketo 프로그램에 전용 IP를 추가하는 방법에 대한 자세한 내용은 계정 팀에 문의하십시오.
>
>매월 100,000개 미만의 이메일을 보내거나 캠페인 볼륨이 변동되거나 계절에 따라 발송하는 경우 전용 IP를 유지 관리할 수 없습니다. Marketo은 엄격한 모범 사례를 준수하는 고객을 위해 별도의 신뢰할 수 있는 IP 공유 풀을 유지 관리합니다. Marketo의 신뢰할 수 있는 IP 프로그램에 적용하려면 [이 설문지](https://na-sjg.marketo.com/lp/marketoprivacydemo/Trusted-IP-Sending-Range-Program.html)를 작성하십시오.

모든 Marketo 계정은 공유 IP에서 시작하므로 즉시 메일링을 시작할 수 있습니다. 전용 IP를 추가하는 경우 게재 가능성 컨설턴트와 협력하여 IP의 프로비저닝을 예약합니다.

전용 게재 컨설턴트는 다음을 제공합니다.

* IP 준비 코칭 및 컨설팅
* 새 전용 IP를 브랜딩하는 데 필요한 DNS 항목
* 전용 IP 설정 및 활성화
* 성공을 지원하기 위한 준비 단계 중 체크인

## 전용 IP 램프 업 {#dedicated-ip-ramp-up}

장기적인 전달성을 극대화하기 위해 전달성 컨설턴트는 전용 IP에서 이메일 캠페인 볼륨을 천천히 늘리기 위한 맞춤형 권장 사항을 제공합니다. 이 프로세스를 &quot;IP 준비 중&quot;이라고 합니다. 날씨가 추워지기 시작하는데, 우편물을 보내면 따뜻해진다. 대량의 이메일을 보내는 콜드 IP는 종종 전송 속도가 느려지고 일반적으로 스팸으로 분류됩니다.

**중요**: 일반적으로 매월 일관된 수의 전자 메일을 유지합니다. 이렇게 하면 신뢰도 및 전달성에 대한 패턴을 설정하는 데 도움이 됩니다. &quot;웜&quot; IP에서도 이메일 볼륨이 크게 증가 또는 감소하면 이메일 공급자가 이메일을 의심스럽게 볼 수 있습니다.

>[!TIP]
>
>데이터베이스를 깔끔하게 유지하여 전달성을 높이십시오. [Adobe을 사용하려면](https://www.adobe.com/kr/legal/terms/aup.html) 고객은 전자 메일 수신을 옵트인/요청한 사람에게만 마케팅 커뮤니케이션을 전송해야 합니다. 요청하지 않은 이메일을 보내지 마십시오.

>[!CAUTION]
>
>바운스 수가 많거나 다른 문제가 있으면 [Marketo 지원](https://experienceleague.adobe.com/support/v2/?lang=ko)에 문의하세요. 깔끔한 데이터베이스를 유지하고 프로그램에 대한 참여도를 높이는 방법에 대한 집중 지원을 위해 Marketo의 이메일 전달성 컨설턴트는 맞춤형 서비스 패키지에 참여할 수 있습니다.
