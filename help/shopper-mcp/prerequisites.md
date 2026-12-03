---
title: 買い物客のMCP サーバーの前提条件
description: '[!DNL Adobe Commerce] デプロイメントをShopper MCP Serverに接続するためのCommerce サービス、カタログデータ、アクセス要件を確認します。'
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# 前提条件

買い物客MCP サーバーは、カタログ、検索、レコメンデーションサービスなど、Commerceサービスを使用してリクエストに回答します。 設定するサービスとその方法は、デプロイメントによって異なります。 各デプロイメントでは、ユースケースに必要なサービスを設定して使用する必要があります。 サービスをインストールまたは含めるだけでは不十分です。

次の手順を順番に実行します。

## 手順1：デプロイメントタイプの特定 {#deployment}

| 展開 | Commerce services | 設定するもの |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 含まれる | [手順2](#catalog-data)をスキップします。 [&#x200B; ユースケースに必要なサービス &#x200B;](#services)を構成します。 |
| [!DNL Adobe Commerce Optimizer] | 含まれる | [手順2](#catalog-data)をスキップします。 [&#x200B; ユースケースに必要なサービス &#x200B;](#services)を構成します。 |
| クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | 個別にインストール | [&#x200B; カタログデータを使用可能にし](#catalog-data)、次に[&#x200B; ユースケースに必要なサービス &#x200B;](#services)を設定します。 |

## 手順2：カタログデータを使用可能にする {#catalog-data}

この手順は、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]にのみ適用されます。 次の1つのオプションを選択します。

| オプション | 利用するタイミング |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | [!DNL Catalog Service]を既に使用しているか、または今後使用する予定です。 |
| [買い物客MCP カタログの有効化モジュール &#x200B;](install-enablement-module.md) | [!DNL Catalog Service]を設定せずに、カタログデータを[!DNL Adobe Commerce]個のSaaS サービスにエクスポートする場合。 |

>[!IMPORTANT]
>
>買い物客のMCP カタログイネーブルメントモジュールは、AdobeのSaaS サービスを使用して、商品、属性、価格、カテゴリーなどのカタログ情報を共有します。 インストールする前に、組織がこのデータ共有を承認していることを確認してください。

## 手順3：必要なサービスの設定 {#services}

Commerce管理者に、ユースケースに必要な各サービスの設定を依頼します。

| サービス | データの活用方法 | 使用者 |
| --- | --- | --- |
| カタログデータ：[[!DNL Catalog Service]](/help/catalog-service/overview.md)または[買い物客MCP カタログイネーブルメントモジュール &#x200B;](#catalog-data) （[!DNL Adobe Commerce] クラウドインフラストラクチャまたはオンプレミス）。 [!DNL Adobe Commerce as a Cloud Service]と[!DNL Adobe Commerce Optimizer]に含まれています。 | 製品、カテゴリー、バリエーションのデータ | すべての製品発見ツール |
| [[!DNL Live Search]](/help/live-search/overview.md) （[!DNL Adobe Commerce]）または[製品の検出](/help/optimizer/merchandising/rules/overview.md) （[!DNL Adobe Commerce Optimizer]） | 商品検索、検索ファセット、カテゴリー検索 | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. [手順4](#live-search)を参照してください。 |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) （[!DNL Adobe Commerce]）または[おすすめ](/help/optimizer/merchandising/recommendations/overview.md) （[!DNL Adobe Commerce Optimizer]） | 商品レコメンデーション | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) （[!DNL Adobe Commerce] オンプレミスまたはクラウドインフラストラクチャ上，[!DNL Adobe Commerce as a Cloud Service]） | [!DNL Google Pay]などのウォレット支払い | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. [設定 [!DNL Google Pay]](payments-integration.md)を参照してください。 |

## 手順4：検索の設定 {#live-search}

検索ツールの動作は、検索設定によって異なります。

| 検索設定 | 結果 |
| --- | --- |
| [!DNL Live Search]または製品の検出が構成されています | 買い物客MCP サーバーは、ファセット、ランキング、マーチャンダイジングルールなど、検索設定を使用します。 AI エージェントは、買い物客がストアフロントで見たのと同じ結果を返します。 |
| 検索サービスが設定されていません | 買い物客のMCP サーバーは、基本的な検索にフォールバックします。 ストアフロントと比較して結果が異なる場合があります。 |
| [!DNL Algolia]などの別の検索プロバイダーを使用しています | [!DNL Live Search]を設定する必要はありません。 プロバイダーのAPIを[&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md)でShopper MCP Serverに取り込みます。このツールは[早期アクセス &#x200B;](early-access.md)にあります。 |

一貫した結果を得るには、ストアフロントで使用していない場合でも、Commerce管理者で[!DNL Live Search]を設定します。

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## 手順5 （オプション）：買い物客MCP認証イネーブルメントモジュールのインストール {#authentication}

このモジュールは、エージェントがサインインしている買い物客に対してアクションを実行する必要がある場合（認証済みチェックアウトなど）、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]でのみ実行する場合にのみインストールします。 モジュールはカタログデータを提供しません。 [このモジュールが必要な場合](authentication/install-module.md#when-needed)を参照してください。

- [!DNL Adobe Commerce as a Cloud Service]には、モジュールの機能が含まれています。 [買い物客認証の設定](authentication.md)に移動します。
- [!DNL Adobe Commerce Optimizer]はモジュールを使用していません。 「[Adobe Commerce Optimizerに買い物客の認証を設定する](authentication/aco-merchant.md)」を参照してください。

## 体験する {#request-access}

商品の検索とカートの管理は一般的に利用可能です。 チェックアウトおよびカスタムツールは、早期アクセスプログラムに参加しているお客様が利用できます。 参加するには、[早期アクセス &#x200B;](early-access.md)を参照してください。

Adobeは、テナントと環境のエンドポイントと接続の詳細を割り当てます。 これらの情報を入手するには、[!DNL Adobe Commerce]担当者にお問い合わせください。 本番環境を使用する前に、非本番環境でテストを行います。

## 次のステップ {#next-step}

| 展開 | 次のステップ |
| --- | --- |
| クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | 手順2でモジュールを選択した場合は、[Shopper MCP Catalog イネーブルメントモジュールをインストールします](install-enablement-module.md)。 サインインしている買い物客の場合は、[買い物客MCP認証有効化モジュール &#x200B;](authentication/install-module.md)をインストールします。 次に、[買い物客MCP サーバー](connect.md)に接続します。 |
| [!DNL Adobe Commerce as a Cloud Service] | サインインしている買い物客の場合、[買い物客の認証を設定](authentication.md)します。 次に、[買い物客MCP サーバー](connect.md)に接続します。 |
| [!DNL Adobe Commerce Optimizer] | [買い物客MCP サーバー](connect.md)に接続します。 |
