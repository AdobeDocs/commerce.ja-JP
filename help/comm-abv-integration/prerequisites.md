---
title: '[!DNL Adobe Brand Visibility]統合の前提条件'
description: コマースカタログを[!DNL Adobe Brand Visibility]に接続するためのアクセス、環境、およびストアフロントの要件を確認します。
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# [!DNL Adobe Brand Visibility]統合の前提条件

カタログを接続する前に、これらの要件を確認してください。 コマースカタログ統合へのアクセスについては、テクニカルアカウントマネージャーにお問い合わせください。

## すべてのカタログソース {#all-sources}

- **プロビジョニング：**&#x200B;組織は[!DNL Adobe Brand Visibility]用にプロビジョニングされており、ブランド接続を管理するための権限があります。
- **スコープ：** ストアフロント URLとロケールまたはパスのプレフィックスを含め、接続するブランドとストアビューを把握しています。
- **環境：** サンドボックスと実稼動環境のどちらを設定しているかがわかります。 サンドボックスプロジェクトを本番環境のCommerce データに接続しないでください。
- **役割：** [!DNL Adobe Experience Cloud]およびCommerceのユーザー役割は、両方のシステムでデプロイを承認するユーザーに必要な権限を付与します。
- **クロール可能性:** LLM指向およびエージェント型ボットは、分析するストアフロント URLをクロールできます。 ロボットルール、認証、ジオブロッキング、高度なパーソナライゼーションにより、カバー範囲を縮小することができます。 [制限と境界](boundaries-limits.md#crawling)を参照してください。

## Source固有の要件 {#source-specific}

| カタログソース | 追加要件 |
| --- | --- |
| クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、または[!DNL Adobe Commerce as a Cloud Service] | 必要なCommerce サービスとカタログ接続が有効になり、正常に動作します。 Commerce管理者は、環境ID、web サイト、ストアビューおよびストアビューのコードとAPI キーを指定できます。 |
| [!DNL Adobe Commerce Optimizer] | カタログは使用可能で、[!DNL Adobe Commerce Optimizer]に同期されています。 テナント接続を完了するには、テクニカルアカウントマネージャーを使用できます。 |
| サードパーティのコマースプラットフォーム | [!DNL Adobe Commerce Optimizer] テナント、プロジェクト [!DNL Adobe Developer Console]、必要なAPI サービス。 [&#x200B; サードパーティの前提条件](connect-to-abv/third-party/overview.md#prerequisites)を参照してください。 |

## 次のステップ {#next-step}

[接続パスを選択](connect-to-abv/overview.md)。
