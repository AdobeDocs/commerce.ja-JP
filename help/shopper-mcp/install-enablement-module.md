---
title: Shopper MCP Catalog Enablement Moduleのインストール
description: クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]にShopper MCP Catalog イネーブルメントモジュールをインストールして、Shopper MCP Server用にカタログデータを書き出します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Shopper MCP Catalog イネーブルメントモジュールのインストール

Shopper MCP Catalog イネーブルメントモジュールは、クラウドインフラストラクチャまたはオンプレミスのデプロイメントで[!DNL Adobe Commerce]がカタログデータをShopper MCP Serverで利用できるようにするオプションの方法です。 Commerce インスタンスから[!DNL Adobe Commerce]個のSaaS サービスにカタログデータを書き出します。 既に[!DNL Catalog Service]を使用している場合、このモジュールは必要ありません。

このモジュールは、カタログデータのみを提供します。 [!DNL Live Search]または[!DNL Product Recommendations]は設定されません。 [必要なサービスの設定](prerequisites.md#services)を参照してください。

## 始める前に {#before-you-begin}

- AdobeのSaaS サービスを利用して、商品、属性、価格、カテゴリーなどのカタログ情報の共有を承認していることを確認します。
- cron ジョブとインデクサーが実行されていることを確認します。

## モジュールのインストール {#install}

1. モジュールを追加してインストールします。

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Commerce Services Connector API キーを設定します。

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. 最初のカタログ同期を開始します。

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

カタログのサイズと複雑さによっては、最初の同期に約30分から数時間かかる場合があります。

モジュールがカスタム製品タイプを処理する方法について詳しくは、[SaaS カタログデータ書き出しでのカスタム製品タイプのサポート &#x200B;](/help/data-export/custom-product-types.md)を参照してください。

## 次のステップ {#next-step}

[買い物客MCP サーバーへの接続](connect.md)
