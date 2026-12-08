---
title: '[!DNL Payment Services]の互換性'
description: お客様の国で[!DNL Payment Services]が利用できるかどうか、およびAdobe Commerce版との互換性について説明します。
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# [!DNL Payment Services]の互換性

[!DNL Payment Services]は、[!DNL Adobe Commerce as a Cloud Service]、サポートされているすべてのバージョンの[!DNL Adobe Commerce on Cloud]、オンプレミス、およびMagento Open Sourceで利用できます。 バージョン固有の情報については、[&#x200B; ライフサイクルポリシー](https://experienceleague.adobe.com/ja/docs/commerce-operations/release/planning/lifecycle-policy) ページを参照してください。

## 前提条件

[!DNL Payment Services]を使用するには、まずCommerce インスタンスを接続する必要があります。 **この接続は1回のみ実行できます**。

1. インスタンスが接続されているかどうかわからない場合は、**System** > Services > **Commerce Services Connector**&#x200B;に移動して、API キーとSaaS IDの詳細を確認します。 これらの値が存在する場合は、インスタンスが接続されます。

1. 引き続きインスタンスを接続する必要がある場合は、[Commerce Services Connector](../landing/saas.md) ページの手順を参照してください。

   >[!TIP]
   >
   > 詳しくは、[Adobe Commerce Services Connector](https://experienceleague.adobe.com/ja/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector)のチュートリアルビデオを参照してください。

1. 既にインスタンスを接続している場合は、次の手順を実行するために[&#x200B; オンボーディング &#x200B;](onboard.md) ページに移動します。

>[!IMPORTANT]
>
> [!DNL Payment Services]の資格を持つすべてのマーチャントは、**1つの実稼動データスペース**&#x200B;と&#x200B;**2つのテストデータスペース**&#x200B;を使用できます。

## Hyvä互換

Hyvä テーマとHyvä チェックアウトの互換性モジュールは、[!DNL Adobe Commerce]および[!DNL Magento Open Source]で利用できます。 サポートされているバージョンと前提条件については、[Hyvä テーマの要件](hyva-themes.md#requirements)および[Hyvä チェックアウトの要件](hyva-checkout.md#requirements)を参照してください。

## 標準および高度な[!DNL Payment Services] エクスペリエンス

[!DNL Payment Services]では、お客様が事業を展開している国に応じて、**標準** （Express Checkout）および&#x200B;**詳細** （完全サポート）の支払いオプションとオンボーディングフローを提供しています。

>[!NOTE]
>
> [!DNL Payment Services]様は、オンボーディング中に他の[&#128279;](../payment-services/production.md#complete-merchant-onboarding)利用可能な国の[Express チェックアウト機能](../payment-services/payments-options.md) （支払いオプションのサブセット）を提供しています。

### どの[!DNL Payment Services] オプションが適していますか？

>[!VIDEO](https://video.tv.adobe.com/v/3447919?captions=jpn)

[!DNL Payment Services]拡張機能の設定について詳しくは、[Connect](connect.md)を参照してください。

>[!BEGINTABS]

>[!TAB 標準（Express チェックアウト） ]

![check](assets/icon-check.png) PayPal チェックアウト

![check](assets/icon-check.png) PayPal デビットカードまたはクレジットカードのボタン

![check](assets/icon-check.png) カスタムチェックアウト設定

![check](assets/icon-check.png)標準価格

![check](assets/icon-check.png) **200以上の国で利用可能**

[![詳細情報](assets/learn-more-button.svg)](onboard.md)

>[!TAB 詳細（完全サポート） ]

![check](assets/icon-check.png) デビットカード

![check](assets/icon-check.png) PayPal クレジット

![check](assets/icon-check.png) クレジットカード情報フィールド

![check](assets/icon-check.png) Apple Pay ボタン

![check](assets/icon-check.png) Google Pay ボタン

![check](assets/icon-check.png) PayPal支払いボタン

![check](assets/icon-check.png) Venmo ボタン

![check](assets/icon-check.png) PayPal デビットカードまたはクレジットカードのボタン

![後で支払いボタンを確認](assets/icon-check.png)する

![check](assets/icon-check.png) カスタムチェックアウト設定

![check](assets/icon-check.png) カスタマイズされた価格

![check](assets/icon-check.png) （L2/L3の価格設定機能 – 米国のみ）

![check](assets/icon-check.png) オーストラリア、オーストリア、ベルギー、ブルガリア、カナダ、中国、キプロス、チェコ共和国、デンマーク、エストニア、フィンランド、フランス、ドイツ、ギリシャ、香港、アイルランド、イタリア、日本、ラトビア、リヒテンシュタイン、リトアニア、ルクセンブルグ、マルタ、メキシコ、オランダ、ノルウェー、ポーランド、ポルトガル、ルーマニア、シンガポール、スロバキア、スロベニア、スペイン、スウェーデン、英国、米国など、37か国で利用可能です。 **米国（米国）、カナダ（CA）、オーストラリア（AU）、フランス（FR）、英国（GB）、イタリア（IT）、オランダ（NL）、ドイツ（DE）で利用可能な交渉済み料金**

[![詳細情報](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

詳しいリリースおよびバージョン固有の情報については、[&#x200B; ライフサイクルポリシー](https://experienceleague.adobe.com/ja/docs/commerce-operations/release/planning/lifecycle-policy)および[[!DNL Payment Services]  リリースノート &#x200B;](release-notes.md)のページを参照してください。

完全な手順を入手し、オンボーディングプロセスを開始するには、[入門 [!DNL Payment Services]](onboard.md)を参照してください。

### 利用可能なクレジットカードと通貨

[!DNL Payment Services]は、使用可能な国の通貨を受け入れます。 通貨レートの設定について詳しくは、[通貨設定](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration)を参照してください。

PayPalの商品やサービスで利用可能な通貨や支払い方法について詳しくは、次のページを参照してください。

* [&#x200B; サポートされている通貨ドキュメント &#x200B;](https://developer.paypal.com/reports/reference/supported-currencies)。

* [支払い方法に関するドキュメント &#x200B;](https://developer.paypal.com/payment-methods)。
