---
title: Agentic Commerce機能
description: AIによる商品の検索、対話型ショッピング、商品データの強化、ブランドの可視性のための[!DNL Adobe Commerce]つのAgentic commerce機能をご確認ください。
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# エージェント型コマース機能

エージェンティックコマースでは、AI エージェントを利用して、買い物客が商品を発見して評価し、購入に向かうのを支援します。 買い物客は、タスクの一部を委任して、意思決定が必要なときにコントロールすることができます。 [!DNL Adobe Commerce]機能は、担当者とのつながり、対話型ショッピング、商品データの強化、ブランドの可視性など、ジャーニーのさまざまな部分をサポートします。 利用できるアクションは、製品とデプロイメントによって異なります。

## AI エージェントの接続

[!DNL Adobe Commerce]買い物客MCP サーバーは、モデルコンテキストプロトコル （MCP）に基づいて、互換性のあるAI クライアントのツールとして[!DNL Adobe Commerce]個のカタログとストアフロント関数を公開します。 担当者は、これらのツールを利用して、商品の検索、商品の詳細の取得、サポートされているカートの管理を行うことができます。 これにより、クライアントはRESTまたはGraphQL APIを直接呼び出さずに[!DNL Adobe Commerce]を使用できます。 利用できるツールは、デプロイメントとテナント設定によって異なります。

[買い物客MCP サーバー](../../shopper-mcp/overview.md)の詳細をご覧ください。

## 会話型ショッピングのサポート

[!DNL Brand Concierge]様は、商品の検索と比較にShopper MCP Server ツールを使用できます。 カタログの取り込みにより、製品情報は[!DNL Brand Concierge]で利用できるようになります。また、Shopper MCP Serverには、カタログを検索して製品の詳細を取得するツールが用意されています。 現在の[!DNL Adobe Commerce]の統合では、買い物客は引き続きストアフロントで商品をカートに追加し、チェックアウトを完了します。

Commerce[&#128279;](../../comm-bc-integration/overview.md)との[!DNL Brand Concierge] 統合について詳しく説明します。

## ブランドの可視性を改善

[!DNL AI Product Discovery]は、AIの検出のために製品情報を強化するネイティブ [!DNL Adobe Commerce]機能です。 商品詳細ページ（PDP）のエンリッチメントは、AIweb クローラー用に、属性、バリエーション、オプション、カテゴリ関係、価格設定、在庫状況などの構造化された商品情報を準備します。 買い物客向けのストアフロントを変更することなく[!DNL Optimize at Edge]を使用します。 カタログのエンリッチメントは、買い物客の意図に沿って、商品名と説明を改善します。 販売者は、[!DNL Adobe Commerce] カタログに提案を適用する前に、提案を確認および承認でき、ブランドガバナンスルールは、提案されたコピーを導くことができます。 [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/guide-overview)の詳細をご覧ください。

[!DNL Adobe Brand Visibility]は[!DNL Adobe Commerce]との統合であり、AIの検出エクスペリエンス全体でブランドと製品の可視性の機会をマーチャントがレビューするのに役立ちます。 統合はカタログアーキテクチャによって異なります。 マーチャントは[!DNL Adobe Commerce] カタログを直接接続するか、サードパーティ カタログの仲介者として[!DNL Adobe Commerce Optimizer]を使用できます。 Commerce[&#128279;](../../comm-abv-integration/overview.md)との[!DNL Adobe Brand Visibility] 統合について詳しく説明します。

## 機能の適合

これらの機能は、カスタマージャーニーのさまざまな段階をサポートします。 AIによる商品発見と[!DNL Adobe Brand Visibility]は、マーチャントがAI発見エクスペリエンスで商品情報を準備し、商品の可視性を向上させるのに役立ちます。 Shopper MCP Serverはサポートされている[!DNL Adobe Commerce]機能をエージェントに公開し、[!DNL Brand Concierge]は製品データとShopper MCP Server ツールを使用して会話型製品の発見をサポートします。 ディスカバリーとエンゲージメントをサポートすることで、顧客がストアフロントで商品を見つけて購入できるようにします。

より広範なアーキテクチャガイダンスについては、[買い物客とAI エージェント向けのコマースプラットフォームの設計](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md)を参照してください。
