---
title: '[!DNL Payment Services] フローのオンボーディング'
description: PaaS、オンプレミス、SaaSのサンドボックスと実稼動手順を使用して、Adobe Commerce デプロイメントのオンボーディングを完了して、インスタンスを[!DNL Payment Services]に接続します。
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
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
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# [!DNL Payment Services] フローのオンボーディング

[!DNL Payment Services]の使用を開始するには、いくつかのオンボーディング手順を完了する必要があります。 ガイダンスについては、組織のインスタンスとバージョンに最も適した以下のAdobe Commerce オプションを選択してください。

このフロー図は、すべてのバージョンで[!DNL Payment Services]をオンボーディングするための一般的なプロセスを示しています。

![&#x200B; オンボーディングフロー](assets/flow-payment-services.png){width="700" zoomable="yes"}

[!DNL Payment Services]のオンボーディングに使用するAdobe Commerceのバージョンについては、以下を参照してください。

## Hyvä実装

ストアでHyväを使用している場合は、互換モジュールをインストールする前に、[!DNL Payment Services]のインストール、オンボーディング、設定を完了してください。 要件とインストール手順については、[Hyvä Themes](hyva-themes.md)および[Hyvä Checkout](hyva-checkout.md)を参照してください。

## インスタンスとバージョンの特定

### Adobe CommerceまたはMagento Open Source | v2.4.7以降

これらのフロー図は、v2.4.7より新しいAdobe CommerceまたはMagento Open Sourceを使用して[!DNL Payment Services]をオンボーディングする一般的なプロセスを示しています。

>[!BEGINTABS]

>[!TAB  サンドボックス ]

このフロー図は、[!DNL Payment Services]がAdobe Commerceに含まれている、v2.4.7より新しいAdobe CommerceまたはMagento Open Sourceを使用したオンボーディングサンドボックスプロセスを示しています。

![&#x200B; オンボーディングフロー](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

バージョン v2.4.7以降の&#x200B;**オンボーディング手順パート 1: サンドボックス**

1. [&#x200B; インスタンスを](connect.md#configure-commerce-services)Commerce サービスに接続します。 この接続は、Commerce インスタンスごとに1回のみ完了する必要があります。 [!BADGE PaaSのみ]{type=Informative tooltip="Cloud プロジェクト上のAdobe Commerce（Adobeで管理されるPaaS インフラストラクチャ）にのみ適用されます。"}
1. [サンドボックスサービスの設定](sandbox.md#sandbox-onboarding)
1. [&#x200B; サンドボックス &#x200B;](sandbox.md#test-in-sandbox-environment)環境で支払いをテストします。

[![詳細情報](assets/learn-more-button.svg)](https://helpx.adobe.com/jp/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 本番]

このフロー図は、[!DNL Payment Services]を有効にするために必要な実稼動ステップを示しています。

![&#x200B; オンボーディングフロー](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

バージョン v2.4.7以降の&#x200B;**オンボーディング手順パート 2：実稼動**

1. テスト決済の処理を開始するには、サンドボックスモードで[set [!DNL Payment Services] お支払い方法](production.md#set-payment-services-as-payment-method)を設定してください。
1. ライブオンボーディングを有効にするには、[支払い資格](production.md#request-payments-entitlement-from-adobe)をリクエストします。
1. Commerce Web サイトのライブ決済を有効にするには、[&#x200B; マーチャントのオンボーディング &#x200B;](production.md#complete-merchant-onboarding)を完了してください。
1. [加盟店ID [!DNL Payment Services] を取得し、セールス部門に提供して、適切な価格帯を設定します。](production.md#configure-pricing-tier)
1. [&#x200B; ライブモード &#x200B;](production.md#enable-live-payments)で [!DNL Payment Services] を有効にして、ライブ決済の処理を開始します。
1. [&#x200B; サンドボックス &#x200B;](sandbox.md#test-in-sandbox-environment)環境と[実稼動環境](production.md#test-in-production)環境の両方で支払いをテストします。

[![詳細情報](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe CommerceまたはMagento Open Source | v2.4.0-2.4.6 [!BADGE PaaSのみ]{type=Informative tooltip="Cloud プロジェクト上のAdobe Commerce（Adobeで管理されるPaaS インフラストラクチャ）にのみ適用されます。"}

これらのフロー図は、Adobe CommerceまたはMagento Open Source バージョン 2.4.0から2.4.6への[!DNL Payment Services]のオンボーディングの一般的なプロセスを示しています。 オンボーディングを開始するには、[!DNL Payment Services]をダウンロードしてインストールしてください。

>[!BEGINTABS]

>[!TAB  サンドボックス ]

このフロー図は、Adobe CommerceまたはMagento Open Source バージョン 2.4.0から2.4.6への[!DNL Payment Services]のオンボーディングに必要なサンドボックス手順を示しています。

![&#x200B; オンボーディングフロー](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**バージョン v2.4.0-2.4.6 パート 1：サンドボックス**&#x200B;のオンボーディング手順

1. [必要に応じて [!DNL Payment Services] 拡張機能](install.md#get-payment-services)をインストールします。
1. [API資格情報を取得](connect.md#obtain-api-credentials)。
1. [&#x200B; インスタンスを](connect.md#configure-commerce-services)Commerce サービスに接続します。 この接続は、Commerce インスタンスごとに1回のみ完了する必要があります。
1. [サンドボックスサービスの設定](sandbox.md#sandbox-onboarding)
1. [&#x200B; サンドボックス &#x200B;](sandbox.md#test-in-sandbox-environment)環境で支払いをテストします。

[![詳細情報](assets/learn-more-button.svg)](https://helpx.adobe.com/jp/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB 本番]

このフロー図は、Adobe CommerceまたはMagento Open Source バージョン 2.4.0 ～ 2.4.6を使用して実稼動環境で[!DNL Payment Services]を有効にする一般的なプロセスを示しています。

![&#x200B; オンボーディングフロー](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**バージョン v2.4.0-2.4.6 パート 2：実稼動**&#x200B;のオンボーディング手順

1. テスト決済の処理を開始するには、サンドボックスモードで[set [!DNL Payment Services] お支払い方法](production.md#set-payment-services-as-payment-method)を設定してください。
1. ライブオンボーディングを有効にするには、[支払い資格](production.md#request-payments-entitlement-from-adobe)をリクエストします。
1. Commerce Web サイトのライブ決済を有効にするには、[&#x200B; マーチャントのオンボーディング &#x200B;](production.md#complete-merchant-onboarding)を完了してください。
1. [加盟店ID [!DNL Payment Services] を取得し、セールス部門に提供して、適切な価格帯を設定します。](production.md#configure-pricing-tier)
1. [&#x200B; ライブモード &#x200B;](production.md#enable-live-payments)で [!DNL Payment Services] を有効にして、ライブ決済の処理を開始します。
1. [&#x200B; サンドボックス &#x200B;](sandbox.md#test-in-sandbox-environment)環境と[実稼動環境](production.md#test-in-production)環境の両方で支払いをテストします。

[![詳細情報](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>管理者（パート 1）でCommerce サービスを設定しない場合は、サンドボックスまたはライブ支払いを設定できません。

>[!MORELIKETHIS]
>
> * [&#x200B; トラブルシューティング  [!DNL Payment Services]  インストール &#x200B;](https://experienceleague.adobe.com/ja/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [PayPal サンドボックスアカウントが確認されていません](https://experienceleague.adobe.com/ja/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [遅延 [!DNL Payment Services]  レポートデータ &#x200B;](https://experienceleague.adobe.com/ja/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [&#x200B; サンドボックス環境で支払いを処理する際に、PayPalでクレジットカードのテストが失敗する](https://experienceleague.adobe.com/ja/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [拡張機能 [!DNL Payment Services] を無効にする](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)