---
title: レベル 2およびレベル 3の処理
description: '[!DNL Payment Services]件のトランザクション内のカード決済処理レベル。'
role: Admin
feature: Payments, Paas, Saas
exl-id: db8993fe-dd6f-48b5-9e7b-69a0f2e08552
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '363'
ht-degree: 0%
---
# レベル 2およびレベル 3の処理

[!DNL Payment Services]は、加盟店が支払い取引を最適化し、交換手数料を下げるのを支援する高度なカード処理機能を提供しています。 利用可能なカード処理には3つのレベルがあり、それぞれに異なるトランザクションデータ要件があります。

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button)注文には、レベル 2/レベル 3 データ、行項目、金額の内訳は含まれません。

## 処理レベルごとのデータ要件

![&#x200B; トランザクションレポート &#x200B;](assets/level-processing-details.png){width="500" zoomable="yes"}

[!DNL Payment Services]はこのデータを収集し、支払いトランザクションの詳細レポートを提供します。

## 利用可能な処理レベル （カードネットワーク別）

![&#x200B; カードの詳細](assets/cards-details-level-processing.png){width="500" zoomable="yes"}

詳しくは、PayPal デベロッパーのドキュメントの[決済処理](https://developer.paypal.com/expanded/level2-level3-processing){target=_blank}を参照してください。

### レベル 1

レベル 1は最も一般的で、必要な情報が少ないため、一般的に、レベル 2またはレベル 3のデータで処理された取引と比較して、交換手数料が高くなります。これは、通常、企業と購入のクレジットカードに関連しています。

### レベル 2とレベル 3

インターチェンジプラス プラス （IC++）の[!DNL Payment Services]人の販売者は、追加の取引詳細をカードネットワークに提供し、特定の適格化条件を満たす場合、レベル 2/レベル 3の処理の対象となる場合があります。 これらのレベルは、多額の購入や法人カードの量を扱うマーチャントにとって特に有益であり、大幅なコスト削減につながります。 詳細なレベル 2またはレベル 3のデータを提供すると、次のことが可能になります。

* 処理費の低減と全体的なコストの最適化
* 不正行為を防止し、プロセッサーのリスクを低減
* トランザクションセキュリティの強化

[ICとは++?](https://www.paypal.com/us/brc/article/what-is-interchange-plus-plus){target=_blank}を参照 詳しくは、PayPal開発者ドキュメントを参照してください。

## [!DNL Payment Services]のレベル 2およびレベル 3のカード支払いトランザクション

レベル 2またはレベル 3の処理の対象となるには、以前の情報を送信する必要がありますが、トランザクションを処理する際に最終的に対象となるレベルを決定するのはカードネットワークです。

詳しくは、PayPal開発者ドキュメントの[決済処理に関するFAQ](https://www.paypal.com/us/cshelp/article/ts2278?_ga=1.131773126.875104296.1712843492){target=_blank}を参照してください。

レベル 2およびレベル 3の処理は、店舗レベルの[!DNL Payment Services]人のマーチャントに対して、デフォルトで無効になっています。

IC++の価格を既に使用している場合は、レベル 2およびレベル 3の処理を利用できます。 この機能を有効にするには、[&#x200B; コマンドラインインターフェイス（CLI](configure-cli.md)を使用します。

>[!IMPORTANT]
>
>ご不明な点がある場合は、[!DNL Payment Services] アカウントマネージャーにお問い合わせください。
