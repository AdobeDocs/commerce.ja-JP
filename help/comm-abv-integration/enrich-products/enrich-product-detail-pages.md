---
title: 製品詳細ページの強化
description: '[!DNL Adobe Brand Visibility]が接続されたカタログを使用して、AI エージェントから隠された製品の詳細を検索し、CDN エッジで強化された製品ページを提供する方法について説明します。'
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# 製品詳細ページの強化

製品詳細ページ（PDP）エンリッチメント商談では、AI エージェントが接続されたカタログで利用可能なすべての製品詳細にアクセスできない製品ページが見つかります。 AI エージェントが読み取れるストアフロントコンテンツとカタログデータを比較し、欠けている属性、バリエーション、製品特性を明らかにします。

PDP最適化をデプロイすると、CDN エッジの[Optimize at Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview)を通じて配信され、AI エージェントにのみ提供されます。 顧客はページを変更することなく閲覧し、カタログ、ストアフロントコード、コマースバックエンドも変更されません。

PDP エンリッチメントは、[個のカタログソース &#x200B;](../overview.md#supported-sources)ごとに同じように機能します。

提案を確認して展開するには、[!DNL Adobe Brand Visibility] ドキュメントの[製品詳細ページの強化](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages)を参照してください。

## デプロイ済みの最適化の検証 {#verify}

1. [!DNL Adobe Brand Visibility]で商談を開き、**[!UICONTROL Fixed Suggestions]**&#x200B;に移動します。
1. **[!UICONTROL Optimized]** ステータスのページを検索し、**[!UICONTROL View Live]**&#x200B;をクリックします。
1. 買い物客に接する商品ページを抜き取って、変更がないことを確認します。

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## 最適化をロールバック {#rollback}

[!DNL Adobe Brand Visibility]で最適化をロールバックします。 エッジが強化されたバージョンの提供を停止し、AI エージェントが元のページを受け取ります。
