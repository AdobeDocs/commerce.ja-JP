---
title: Enrichment Overview
description: '[!DNL Adobe Brand Visibility]でCommerceのオポチュニティを検索する方法、指標と推奨事項の状態を読む方法、商品カタログと商品詳細ページのエンリッチメントを比較する方法について説明します。'
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Enrichment overview

コマースカタログ [&#128279;](../connect-to-abv/overview.md)を接続すると、[!DNL Adobe Brand Visibility]は2つのCommerceの商談を提供します。

| 機会 | 機能 | 承認済みの変更の保存場所 |
| --- | --- | --- |
| [製品カタログの強化](enrich-product-catalog.md) | コピーが薄い、漠然とした、または一貫性のない明確な商品名と説明を提案。 | カタログ。 宛先は、[&#x200B; カタログ ソース &#x200B;](../overview.md#supported-sources)によって異なります。 |
| [製品詳細ページの強化](enrich-product-detail-pages.md) | AI エージェントがストアフロントでアクセスできない製品詳細を識別します。 | Edge[&#128279;](https://experienceleague.adobe.com/ja/docs/brand-visibility/using/resources/optimize-at-edge/overview)でOptimizeを通じて、CDN エッジのAI エージェントにサービスを提供しました。 顧客に接するストアフロントは変わりません。 |

## Adobe Commerceを活用して {#open-opportunities}

1. [!DNL Adobe Brand Visibility]の左側のパネルで、**[!UICONTROL Opportunities]**&#x200B;をクリックします。
1. **[!UICONTROL Commerce Opportunity]**&#x200B;をクリックします。
1. **[!UICONTROL Product Catalog Enrichment]**&#x200B;または&#x200B;**[!UICONTROL Product Detail Page Enrichment]**&#x200B;を選択してください。

![Commerceの商談フィルターと最適化の種類](../assets/abv-opportunities.png)

## オポチュニティ指標 {#metrics}

| 機会 | 一覧に表示されている内容 |
| --- | --- |
| 製品カタログの強化 | エンリッチメント品質が評価されたURL |
| 製品詳細ページの強化 | カタログデータの可視性にギャップがある商品ページ |

両方のビューには、**Agentic Traffic**&#x200B;が含まれ、AI エージェントによって開始された訪問とインタラクションをレポートします。

## 候補の状態 {#suggestion-states}

どちらの商談も、次のビューに対する提案を整理します。

| ビュー | 次を含む |
| --- | --- |
| [!UICONTROL Current Suggestions] | レビューする新規またはアクティブな項目。 |
| [!UICONTROL Fixed Suggestions] | デプロイまたは解決したアイテム。 製品カタログのエンリッチメントに&#x200B;**[!UICONTROL Applied]** ステータスが表示されます。 製品詳細ページのエンリッチメントには、**[!UICONTROL Optimized]**&#x200B;のステータスと&#x200B;**[!UICONTROL View Live]** アクションが表示されます。 |
| [!UICONTROL Ignored Suggestions] | 対処しないことを選択した項目。 |

ライブカタログの値が提案と一致しなくなった場合（例えば、管理者での読み込みや手動編集後など）に、デプロイされたカタログの提案が&#x200B;**[!UICONTROL Stale]**&#x200B;とマークされます。 [&#x200B; カタログの上書きと取り込み](enrich-product-catalog.md#overrides-ingestion)を参照してください。

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

[!DNL Adobe Brand Visibility] インターフェイスでのレビュー、デプロイメント、ロールバックの手順については、[[!DNL Adobe Brand Visibility] 商談ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog)を参照してください。
