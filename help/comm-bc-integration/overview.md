---
title: '[!DNL Adobe Brand Concierge]統合の概要'
description: '[!DNL Adobe Brand Concierge]がShopper MCP Serverを使用して、[!DNL Adobe Commerce] カタログを会話型製品の検索と比較に取り込む方法について説明します。'
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# [!DNL Adobe Brand Concierge]統合の概要

[!DNL Adobe Brand Concierge]は、Web サイトでブランドに即した会話体験を構築するためのAdobe アプリケーションです。 買い物客は自然言語で質問し、企業のコンテンツや商品について[!DNL Adobe Brand Concierge]件の質問に回答します。 詳しくは、[[!DNL Adobe Brand Concierge]  ドキュメント &#x200B;](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)を参照してください。

[!DNL Adobe Commerce]は[!DNL Adobe Brand Concierge]と統合して次の操作を行います：

- パーソナライズされた発見とエンゲージメントのために、大規模で複雑な製品カタログを利用できるようにします。
- 正確な価格設定と在庫データをリアルタイムで提供することで、買い物客は十分な情報にもとづいた購入決定を行うことができます。
- コンテキスト内チェックアウト （[近日リリース予定](#upcoming)）により、スムーズなコンバージョンを促進します。
- 購入後のサポートと今後のレコメンデーション（[近日リリース予定](#upcoming)）により、長期的なブランドロイヤルティを構築できます。

この統合により、買い物客は、カタログ内の商品を見つけ、ライブの商品データを使用して会話で比較することができます。

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge] コンポーザーUIは、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]に対してのみ接続を設定できます。 [!DNL Adobe Commerce as a Cloud Service]または[!DNL Adobe Commerce Optimizer]を使用している場合は、自分で接続を設定しないでください。 [!DNL Adobe Commerce] アカウント マネージャーに連絡し、Adobe実装チームが接続を設定します。

## 連携の仕組み {#how-it-works}

[!DNL Adobe Brand Concierge]は[買い物客MCP サーバー](/help/shopper-mcp/overview.md)を通じて[!DNL Adobe Commerce]に接続します。 Brand Conciergeでは、サーバーのModel Context Protocol （MCP）ツールを使用してカタログデータを取得します。 基盤となるRESTまたはGraphQL APIは直接呼び出されません。

[!DNL Adobe Brand Concierge]は、担当者が実行できる処理を&#x200B;*スキル*&#x200B;に整理します。 Commerceの各スキルでは、買い物客のMCP サーバーツールを1つ以上使用します。

![[!DNL Adobe Commerce]はShopper MCP Server](assets/comm-smcp-bc.png){width="500" zoomable="yes"}を通じて[!DNL Adobe Brand Concierge]に接続します

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## 利用可能なスキル {#skills}

| スキル | 買い物客にとっての役割 | 買い物客のMCP サーバーツール |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | キーワードや属性ごとに商品を検索し、バリエーションを検索して、商品の詳細を返します。 | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | 複数の商品を並べて比較できます。 | `product_data` |

カタログの検出には検索ツールが使用されるため、[!DNL Live Search]を設定する必要があります。 [買い物客MCP サーバーの前提条件](/help/shopper-mcp/prerequisites.md#live-search)を参照してください。

カタログ検索スキルは、検索ツールを使用してCommerce カタログ内の商品を検索します。 これらのツールは[!DNL Live Search]に依存しています。スキルを使用する前に設定する必要があります。 [買い物客MCP サーバーの前提条件](/help/shopper-mcp/prerequisites.md#live-search)を参照してください。

## 今後の機能 {#upcoming}

Adobeでは、次の機能を[!DNL Adobe Brand Concierge]のCommerce統合に追加する予定です。

- 対話型カートとチェックアウト
- 購入後のサポート
- 商品レコメンデーション

今のところ、買い物客はストアフロントで購入を完了します。 購入の準備ができたら、[!DNL Adobe Brand Concierge]様は商品ページにリンクし、カートに商品を追加してチェックアウトできます。

## 次のステップ {#next-step}

[Commerceに [!DNL Adobe Brand Concierge] 接続](connect.md)
