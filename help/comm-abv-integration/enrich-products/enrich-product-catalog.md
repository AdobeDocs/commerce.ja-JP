---
title: 製品カタログの強化
description: 製品名と説明を[!DNL Adobe Brand Visibility]がどのように強化するか、カタログの更新を検証する方法、および他の取り込みプロセスがそれらとどのように相互作用するかを説明します。
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# 製品カタログの強化

製品カタログのエンリッチメント商談では、商品名と説明が一般的すぎたり、技術的すぎたり、あいまいすぎたりして、大規模言語モデル（LLM）で解釈できない製品が見つかります。 [!DNL Adobe Brand Visibility]は、接続されたカタログ データを使用して、より明確で意図に富んだ提案を生成します。

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

提案を確認してデプロイするには、[!DNL Adobe Brand Visibility] ドキュメントの[製品カタログの拡充](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)を参照してください。 このページでは、デプロイ後にカタログで何が起こるかを説明します。

## エンリッチメントの展開場所 {#where-enrichment-goes}

| カタログソース | 結果 |
| --- | --- |
| クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、または[!DNL Adobe Commerce as a Cloud Service] | 強化された名前と説明は、[!DNL Adobe Commerce] カタログの製品に適用されます。 |
| [!DNL Adobe Commerce Optimizer] | エンリッチされた値は[!DNL Adobe Brand Visibility] レイヤーに保存されます。 ベースカタログは変更されません。 |
| サードパーティのコマースプラットフォーム | エンリッチされた値は、[!DNL Adobe Commerce Optimizer]の[!DNL Adobe Brand Visibility] レイヤーに保存されます。 [同期バック統合](../connect-to-abv/third-party/sync-back.md)は、それらをプラットフォームに書き込みます。 |

## カタログの更新を確認 {#verify-catalog-updates}

エンリッチメントを[!DNL Adobe Brand Visibility]にデプロイしたら、カタログ内の製品を確認します。

### [!DNL Adobe Commerce] カタログ {#verify-commerce}

これらの手順は、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]と[!DNL Adobe Commerce as a Cloud Service]に適用されます。

1. [!DNL Adobe Commerce]管理者にログインします。
1. **[!UICONTROL Catalog]** > **[!UICONTROL Products]**&#x200B;に移動します。
1. 必要に応じて、フィルターとストアビューセレクターを使用してSKUを検索します。
1. 製品を編集モードで開きます。

   製品フォームには、強化された製品名が表示されます。

   [!DNL Adobe Brand Visibility]のエンリッチメント ![&#128279;](../assets/abv-admin-name.png)の後の製品名フィールド

1. **[!UICONTROL Content]**&#x200B;を展開し、説明フィールドを見つけます。

   説明が変更された場合、強化された説明が表示されます。

   [!DNL Adobe Brand Visibility]のエンリッチメント ![&#128279;](../assets/abv-admin-description.png)後の説明フィールド

エンリッチメントの代わりに手動で入力した値を保持するには、**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]**&#x200B;または&#x200B;**[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**&#x200B;を選択します。

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

[!DNL Adobe Brand Visibility] レイヤーを含むカタログビューで製品を読み取ります。 応答は、エンリッチされた名前と説明が結合されたベースカタログを返します。 クエリの例については、[&#x200B; エンリッチメントされた製品の読み取り](../connect-to-abv/third-party/sync-back.md#build-sync-back-app)を参照してください。

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### サードパーティのコマースプラットフォーム {#verify-third-party}

1. 前の節で説明したように、[!DNL Adobe Commerce Optimizer]でエンリッチされた値を確認します。
1. 同期バック統合がカタログイベントを受信し、プラットフォームで選択したフィールドにエンリッチ値を書き込んだことを確認します。

### ストアフロント {#verify-storefront}

ストアフロントでSKUを検索し、商品詳細ページを開きます。 名前と説明が承認済みエンリッチメントと一致することを確認します。 同じカタログフィールドを使用するダウンストリームチャネルも確認します。

## エンリッチメントをロールバックする {#rollback}

[!DNL Adobe Brand Visibility]でエンリッチメントをロールバックします。

- **[!DNL Adobe Commerce Optimizer]とサードパーティ：** [!DNL Adobe Commerce Optimizer]はレイヤー値を削除するので、カタログ ビューは元のベース値を返します。 サードパーティプラットフォームの場合、同期バック統合は元の値を書き戻します。 [&#x200B; ハンドルロールバック &#x200B;](../connect-to-abv/third-party/sync-back.md#handle-rollback)を参照してください。
- クラウド インフラストラクチャまたはオンプレミスの&#x200B;**[!DNL Adobe Commerce]、または[!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## カタログの上書きおよび取り込み {#overrides-ingestion}

[!DNL Adobe Commerce] カタログの場合、REST API呼び出し、CSV読み込み、PIM フィード、管理者の手動編集など、その他のプロセスは、[!DNL Adobe Brand Visibility]と同じ製品フィールドを更新できます。

| 何が起こるか | 結果 |
| --- | --- |
| 外部プロセスは、デプロイメントの&#x200B;**前**&#x200B;に存在していた値を送信します | [!DNL Adobe Brand Visibility]を通じてデプロイされた値は有効なままです。 オポチュニティは自動的には元に戻されません。 |
| 外部プロセスが&#x200B;**new**&#x200B;値を送信します | [!DNL Adobe Commerce]は新しい値を受け入れます。 [!DNL Adobe Brand Visibility]は通常、商談を&#x200B;**[!UICONTROL Stale]**&#x200B;としてマークします。 |
| 誰かがAdminで手動で値を編集します | Adminの値が優先されます。 [!DNL Adobe Brand Visibility]は商談を&#x200B;**[!UICONTROL Stale]**&#x200B;としてマークします。 分析が再度実行されると、商談を再ベースライン化したり、新しい提案を受け入れたりできます。 |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## ベストプラクティス {#best-practices}

- PIMまたはフィード ジョブとの競合を防ぐために、製品名と説明を所有するシステムを文書化します。
- SEO チームとブランドチームで一括展開を調整します。
- 主要なカタログをインポートした後、再同期または再分析して、現在のカタログを反映する機会を増やします。

## デモでやってみましょう {#demo}

[Frescopa デモ環境](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)の製品カタログのエンリッチメントの機会を参照してください。

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
