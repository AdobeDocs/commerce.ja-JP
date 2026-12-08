---
title: Hyvä Checkout用に[!DNL Payment Services]をインストール
description: Hyvä Checkout用のPayment Services互換モジュールをインストールして設定します。
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="PaaSのみ" type="Informative" url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Hyvä Checkout用に[!DNL Payment Services]をインストール

[!DNL Payment Services]互換モジュールをインストールして、[!DNL Payment Services]とHyvä Checkoutを[!DNL Adobe Commerce]上のクラウドまたはオンプレミス、または[!DNL Magento Open Source]で使用します。

## 要件定義

| コンポーネント | 必須バージョン |
| --- | --- |
| [!DNL Adobe Commerce]または[!DNL Magento Open Source] | 2.4.6以降 |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0以降 |
| Hyvä チェックアウト | 1.3.6以降 |
| PHP | インストールされているCommerceのバージョンでサポートされているバージョン |

互換モジュールをインストールする前に：

* [&#x200B; インストール  [!DNL Payment Services]](install.md)、完了[&#x200B; オンボーディング &#x200B;](onboard.md)、および[拡張機能の設定](configure-admin.md)。
* Hyvä チェックアウトがアクティブであることを確認します。
* MagentoおよびHyvä リポジトリへのコンポーザーのアクセス権があることを確認します。

## モジュールのインストール

Commerce プロジェクトのルートから次のコマンドを実行します。

クラウド インフラストラクチャ上の[!DNL Adobe Commerce]の場合、これらの変更をプロジェクトのビルドおよびデプロイメント ワークフローに組み込みます。 クラウドおよびオンプレミスのインストール規則については、[拡張機能 [!DNL Payment Services] のインストール &#x200B;](install.md)を参照してください。

1. パッケージをインストールします。

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. モジュールを有効にして、データベースを更新します。

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. 実稼動モードでのみ、依存関係インジェクションをコンパイルし、静的コンテンツをデプロイします。

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   `en_GB`を、デプロイメントで使用されているロケールまたはロケールに置き換えます。

1. キャッシュをクリアします。

   ```bash
   bin/magento cache:clean
   ```

## 支払い方法を設定

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**&#x200B;を展開し、**[!UICONTROL Payment Services]**&#x200B;を展開します。
1. 製品ページ、ミニカート、およびカートページで提供する支払い方法と配置を設定します。 [Apple Pay](configure-admin.md#apple-pay)、[Google Pay](configure-admin.md#google-pay)、[PayPal支払いボタン &#x200B;](configure-admin.md#paypal-payment-buttons)を参照してください。これには、Pay LaterとVenmoが含まれます。
1. **[!UICONTROL Save Config]**&#x200B;をクリックして変更を保存します。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

必要に応じて&#x200B;**[!UICONTROL Hyvä Checkout Messages]**&#x200B;を調整することもできます。 デフォルトでは、すべてのメッセージが有効になっており、メッセージの期間は5秒です。

## 可用性と制限

* FastlaneはHyvä互換モジュールではサポートされておらず、Hyvä Checkoutから自動的に非表示になります。
* ウォレットボタンは、買い物客のデバイス、ブラウザー、国、ウォレットが対象である場合にのみ表示されます。
* Apple Payでは、ボタンが使用されている各ドメインを確認する必要があります。 [Apple Pay設定](configure-admin.md#apple-pay)を参照してください。

支払い設定を検証するには、[&#x200B; テストと検証](test-validate.md)を参照してください。
