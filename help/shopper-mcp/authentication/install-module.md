---
title: Shopper MCP Authentication Enablement Moduleのインストール
description: クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]にShopper MCP認証イネーブルメントモジュールをインストールして、OAuth 2.0 サーバーを追加し、ストアをShopper MCP Serverに登録します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Shopper MCP認証イネーブルメントモジュールのインストール

[!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}

買い物客MCP認証有効化モジュールは、買い物客がAI エージェントからサインインできる[!DNL Adobe Commerce] OAuth 2.0 サーバーを追加し、買い物客MCP サーバーにストアを登録できるようにします。 これは、[買い物客の認証の設定](../authentication.md)の最初の手順です。

## このモジュールが必要な場合 {#when-needed}

| エージェントに次の操作を行わせます | モジュールが必要ですか？ |
| --- | --- |
| 商品の検索、閲覧、比較 | いいえ |
| ゲストカートの管理 | いいえ |
| サインインしている買い物客のカート、注文、住所、プロファイル、または欲しいものリストを読み取るか更新する | はい、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]で |

モジュールはカタログデータを提供しません。 [前提条件](../prerequisites.md#catalog-data)を参照してください。

[!DNL Adobe Commerce as a Cloud Service]にはこれらの機能が含まれているため、そこにモジュールをインストールする必要はありません。

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## 始める前に {#before-you-begin}

- [前提条件](../prerequisites.md)を完了します。
- 接続する実稼動環境またはサンドボックス環境のCommerce Services Connector API キーを設定します。 [Commerce Services Connector](https://experienceleague.adobe.com/ja/docs/commerce/user-guides/integration-services/saas)を参照してください。

## モジュールのインストール {#install}

1. モジュールを追加します。 また、[!DNL Adobe Commerce] OAuth 2.0 サーバー（`adobe-commerce/module-oauth2-server`）もインストールします。

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. 実稼動モードで、コードをコンパイルして静的コンテンツをデプロイします。

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

モジュールがインストールされると、OAuth 2.0 サーバーがアクティブになります。

## 次のステップ {#next-step}

[買い物客認証の設定](../authentication.md)
