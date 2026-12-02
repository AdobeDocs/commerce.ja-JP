---
title: 制限と境界
description: 各カタログ ソースの[!DNL Adobe Brand Visibility]統合で自動化される機能、チームが責任を負う場所、およびカバー範囲の制限について説明します。
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# 制限と境界

このページを使用して、[!DNL Adobe Brand Visibility]統合が何を自動化し、チームが引き続き責任を負う場所を理解します。

## Adobeの機能と機能 {#responsibilities}

| カタログソース | Adobe ハンドル名 | あなたのチームが対応します |
| --- | --- | --- |
| クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、または[!DNL Adobe Commerce as a Cloud Service] | 承認済みカタログエンリッチメントを製品フィールドに適用します。 | 他の取り込みプロセスとの競合の解決： [&#x200B; カタログの上書きと取り込み](enrich-products/enrich-product-catalog.md#overrides-ingestion)を参照してください。 |
| [!DNL Adobe Commerce Optimizer] | 承認済みのカタログエンリッチメントをレイヤーとして保存します。 ベースカタログは変更されません。 | [!DNL Adobe Brand Visibility] レイヤーを含むカタログ ビューを構成しています。 |
| サードパーティのコマースプラットフォーム | 承認済みのカタログ エンリッチメントを[!DNL Adobe Commerce Optimizer]に保存し、更新イベントを発生させます。 Adobeは、プラットフォームに直接書き込むことはありません。 | カタログを[!DNL Adobe Commerce Optimizer]に取り込み、どのフィールドに何を、いつ、どのフィールドに書き込むかを決定する同期バック統合を構築します。 |

PDP エンリッチメントは、ソースごとにCDN エッジのAI エージェントにのみ提供され、カタログ、ストアフロントコード、コマースバックエンドは変更されません。

## クロールとボットの読みやすさ {#crawling}

カタログとPDPのインサイトでは、LLM関連ボットが重要なURLにアクセスでき、ページは構造化されているため、自動分析の信頼性が高いと仮定しています。 そうした要因により、カバーできる範囲を減らすことができます。

- AIweb クローラーをブロックするロボットルール
- 認証またはログインウォール
- 位置情報のブロック
- ヘビーパーソナライゼーション

## 拡大・縮小 {#scale-limits}

カタログが大きくURL数が多い場合、クロール、分析、エッジのデプロイメントに負荷がかかる可能性があります。

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## 関連トピック {#related-topics}

- [統合の概要](overview.md)
- [前提条件](prerequisites.md)
- [Enrichment overview](enrich-products/overview.md)
