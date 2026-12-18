---
title: 買い物客MCP サーバーの概要
description: Shopper MCP Serverで、AI アシスタントが[!DNL Adobe Commerce] カタログを検索し、カートを管理し、買い物客をチェックアウトする方法と、各デプロイメントでサポートされるツールについて説明します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# 買い物客MCP サーバーの概要

[!DNL Adobe Commerce]買い物客MCP サーバーでは、互換性のあるAI アシスタントが、カタログの検索、カート管理、チェックアウトにモデル コンテキスト プロトコル （MCP） ツールを使用できます。 既存のCommerce機能を[[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md)を含む互換性のあるエージェントまたはクライアントに公開するため、クライアントは基になるRESTまたはGraphQL APIを直接呼び出す必要はありません。

買い物客MCP Serverは、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、[!DNL Adobe Commerce as a Cloud Service]および[!DNL Adobe Commerce Optimizer]をサポートしています。

## 仕組み {#how-it-works}

MCP クライアントは、HTTP経由でJSON-RPC 2.0 リクエストをターゲット環境用に設定されたShopper MCP Server エンドポイントに送信します。 リクエストヘッダーは、テナントと環境を識別し、クラウドまたはオンプレミスの[!DNL Adobe Commerce]のweb サイト、ストア、ストアビュー、[!DNL Adobe Commerce as a Cloud Service with CCDM]と[!DNL Adobe Commerce Optimizer]のカタログビューのデータスコープを指定します。 買い物客MCP サーバーは、このコンテキストを使用してリクエストを処理し、次の処理を行います。

- カタログ、検索、レコメンデーションサービスなど、Commerce サービスからの商品検索リクエストに回答します。
- 買い物かごやチェックアウトリクエストをCommerceのバックエンドにルーティングします。
- [&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md)のリクエストを、登録した[!DNL Adobe App Builder] サーバーに転送します。

## ユースケース {#use-cases}

互換性のあるエージェントは、利用可能なツールを使用して、次のストアフロントのシナリオをサポートできます。

- **製品を検索します。** 買い物客のリクエストを解釈し、カタログを検索し、フィルターやカテゴリのコンテキストを使用して結果を絞り込みます。
- **製品を評価します。** 製品の詳細と設定可能なバリエーションを取得し、製品間の相違点を要約します。また、レコメンデーションが設定されている場合は、関連製品を提案します。
- **買い物かごを管理します。** 商品をゲストカートに追加し、内容と合計を表示し、数量を変更し、項目を削除します。
- **ゲストとしてチェックアウト** （[早期アクセス &#x200B;](early-access.md)）。 ゲストチェックアウトの詳細を収集し、配送および支払いオプションを提供し、買い物客が確認した後に注文します。 ゲストチェックアウト [&#128279;](tools-reference.md#guest-checkout)の通話注文を参照してください。 [!DNL Google Pay]を受け入れるには、[設定 [!DNL Google Pay]](payments-integration.md)を参照してください。
- **サインインした買い物客としてチェックアウトする** （[早期アクセス &#x200B;](early-access.md)）。 買い物客が担当者からログインしたら、カート、住所、アカウントを使用してチェックアウトし、注文を検索します。 [買い物客の認証の設定](authentication.md)を参照してください。

各シナリオの背後にあるツールと依存関係については、[&#x200B; ツールリファレンス &#x200B;](tools-reference.md)を参照してください。

次のビデオでは、Shopper MCP Serverを使用して、商品検索、カート管理、チェックアウトを1つの会話にまとめるデモショッピングアシスタントを示しています。

>[!VIDEO](https://video.tv.adobe.com/v/3492315?captions=jpn)

## デプロイメント別の可用性 {#availability}

| ツールグループ | クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [製品の検出](tools-reference.md#product-discovery) | 一般公開 | 一般公開 | 一般公開 |
| [買い物かご管理](tools-reference.md#cart-management) | 一般公開 | 一般公開 | 利用できません（[!DNL Adobe Commerce Optimizer]にはCommerce トランザクション バックエンドがありません）。 サードパーティのコマースシステムのAPI上に構築された[&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md) （予定）を使用します。 |
| [&#x200B; チェックアウト &#x200B;](tools-reference.md#checkout) | [早期アクセス &#x200B;](early-access.md) | [早期アクセス &#x200B;](early-access.md) | 利用できません（[!DNL Adobe Commerce Optimizer]にはCommerce トランザクション バックエンドがありません）。 サードパーティのコマースシステムのAPI上に構築された[&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md) （予定）を使用します。 |
| [&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md) | [早期アクセス &#x200B;](early-access.md) | [早期アクセス &#x200B;](early-access.md) | 予定 |

ツールの可用性は、機能の有効化とテナント設定によっても異なります。 接続に対するライブ `tools/list`応答は権限を持っています。 早期アクセス機能と招待をリクエストする方法については、[早期アクセス &#x200B;](early-access.md)を参照してください。

## 地域の可用性 {#regions}

| 展開 | サポートされている地域 | その他の地域 |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | 北米（NA）、欧州連合（EU）、オーストラリア（AU）、英国（UK）、シンガポール（SG）、インド（IN）、日本（JP） | 近日リリース予定 |
| [!DNL Adobe Commerce Optimizer] | 北米（NA）、欧州連合（EU）、オーストラリア（AU）、英国（UK）、シンガポール（SG）、インド（IN）、日本（JP） | 近日リリース予定 |
| クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | 北米（NA） | すべての地域が北米に路線 |

チェックアウトおよび支払いツールは、北米（NA）、欧州連合（EU）、英国（UK）、シンガポール（SG）、オーストラリア（AU）でのみ早期アクセスが可能です。 インド（IN）と日本（JP）では、早期アクセスを含め、まだ利用できません。 [早期アクセス &#x200B;](early-access.md#regions)を参照してください。

## 基本を学ぶ {#get-started}

デプロイメントのパスに従います。 各ステップの詳細については、[前提条件](prerequisites.md)を参照してください。

| 展開 | パス |
| --- | --- |
| クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | &#x200B;1. [前提条件](prerequisites.md).<br>2を完了します。 オプション、認証済みチェックアウトの場合：[買い物客MCP認証有効化モジュール &#x200B;](authentication/install-module.md)をインストールしてから、[買い物客の認証を設定](authentication.md)。<br>3 [買い物客MCP サーバー](connect.md)に接続します。 |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. [前提条件](prerequisites.md).<br>2を完了します。 オプション、認証済みチェックアウトの場合：[買い物客の認証を設定](authentication.md).<br>3. [買い物客MCP サーバー](connect.md)に接続します。 |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. [前提条件](prerequisites.md).<br>2を完了します。 [買い物客MCP サーバー](connect.md)に接続します。<br>3. オプション、チェックアウトの場合：サードパーティのコマースシステムのチェックアウト APIを呼び出す[&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md)を作成し、[&#x200B; カスタムツールの買い物客認証を設定](authentication/aco-merchant.md)および[AI エージェントを設定](authentication/aco-agent.md)します。 [!DNL Adobe Commerce Optimizer]のカスタムツールが計画されています。 |

[!DNL Adobe Commerce]上のクラウドインフラストラクチャまたはオンプレミスおよび[!DNL Adobe Commerce as a Cloud Service]で、ビジネス固有の機能を使用するためのカスタムツールを[作成](custom-tools/create-server.md)することもできます。

## 関連ドキュメント {#related}

- [&#x200B; [!DNL Adobe Brand Concierge] とCommerceの連携](/help/comm-bc-integration/overview.md)
- [Commerce サービスの設定](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [ストアフロント](/help/information-center/storefronts/overview.md)
