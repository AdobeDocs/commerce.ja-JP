---
title: Commerce カタログを[!DNL Adobe Brand Visibility]と統合
description: Adobe Commerce、Adobe Commerce Optimizer、またはサードパーティのコマースカタログを[!DNL Adobe Brand Visibility]に接続することで、AI アシスタントが商品を検索、理解、推奨する方法について説明します。
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# コマースカタログを[!DNL Adobe Brand Visibility]と統合

[!DNL Adobe Brand Visibility]は、大規模言語モデル （LLM）とAI アシスタントからの回答で、コンテンツがどのように表示されるかを監視、分析、最適化するのに役立つエンタープライズ ソリューションです。 顧客がAI ツールを利用して、商品の調査や発見をする機会が増える中、[!DNL Adobe Brand Visibility]を活用すると、自社のブランドとカタログが正確に引用され、コンテクストに沿って表示されるようになります。

コマースカタログを接続すると、[!DNL Adobe Brand Visibility]は広範なコンテンツインサイトから&#x200B;**カタログ対応**&#x200B;のレコメンデーションに移行できます。 次の操作を実行できます。

- **タイトル、説明、構造化属性など、LLMによる製品の解釈方法に影響するカタログデータのギャップと不整合を**&#x200B;特定します。
- **レビュー**&#x200B;は、ジャスティフィケーションと前後の比較を含む、サポートコンテキストによる改善を提案しました。
- **承認済みの最適化を** カタログとストアフロントにデプロイし、必要に応じてロールバックします。

カタログは依然として信頼できる唯一の情報源です。 あらゆる提案を本番稼働前にレビューし、承認することができます。

>[!NOTE]
>
>このガイドでは、統合のCommerce側について説明します。 [!DNL Adobe Brand Visibility]に関する一般的な情報については、[[!DNL Adobe Brand Visibility]  ドキュメント &#x200B;](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home)を参照してください。

## このガイドの対象 {#who-this-is-for}

- AIが生成する回答で商品データが正確で一貫性を持つようにしたいと考えている&#x200B;**デジタルマーケターおよびマーチャンダイザー**&#x200B;は、カタログコピーを大規模に改善するための管理された方法を必要としています。
- カタログの整合性、管理プロセス、および製品属性をフィードする統合機能（API、CSV、PIM）を所有する&#x200B;**Commerce管理者**。
- サードパーティのコマースプラットフォームに必要な取り込みと同期バックの統合を構築する&#x200B;**開発者**。

## エンリッチメントタイプ {#enrichment-types}

統合では、2種類の最適化が可能です。 詳しくは、[&#x200B; エンリッチメントの概要](enrich-products/overview.md)を参照してください。

| | 製品カタログの強化 | 商品詳細ページ（PDP）の強化 |
| --- | --- | --- |
| 変更点 | 製品名と説明 | 構造化された商品データを使用した商品ページの、AI対応バージョン |
| 担当者には | 誰もが、自社のカタログを利用するあらゆるチャネルで | AI エージェントのみ。 オーディエンスがページに変更を加えても、 |
| 配信方法 | カタログに書き込む（以下の表を参照） | [&#x200B; コンテンツ配信ネットワーク （CDN） エッジのEdge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview)で最適化 |

## サポートされているカタログソース {#supported-sources}

承認済みの&#x200B;**カタログ**&#x200B;のエンリッチメントがカタログに到達する方法は、カタログの管理場所によって異なります。 PDP エンリッチメントは、あらゆるソースで同様に機能します。

| カタログソース | 承認済みカタログのエンリッチメントが必要な場所 | 接続ガイド |
| --- | --- | --- |
| クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、または[!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce] カタログの製品フィールドに適用されます。 管理者ユーザーは、エンリッチされた値を上書きできます。 | [&#x200B; カタログ  [!DNL Adobe Commerce] を接続](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] （ヘッドレスを含む） | [!DNL Adobe Brand Visibility]という名前のカタログレイヤーとして[!DNL Adobe Commerce Optimizer]に保存されます。 ベースカタログは変更されません。 | [&#x200B; カタログ  [!DNL Adobe Commerce Optimizer] を接続](connect-to-abv/optimizer.md) |
| [!DNL Salesforce B2C Commerce]や[!DNL SAP Commerce]などのサードパーティのコマースプラットフォーム | [!DNL Adobe Commerce Optimizer]にレイヤーとして保存されます。 同期バック統合では、値を取得し、プラットフォームに書き込みます。 | [&#x200B; サードパーティ統合の仕組み](connect-to-abv/third-party/overview.md) |

## データの流れ {#data-flow}

![統合の概要](./assets/abv-integration-overview.png)

| 方向 | 何が動くか |
| --- | --- |
| **外部カタログから[!DNL Adobe Brand Visibility]**&#x200B;へ | 接続されたカタログは、[!DNL Adobe Brand Visibility]が商談と提案の生成に使用する製品およびURL データを提供します。 |
| カタログとストアフロントへの&#x200B;**[!DNL Adobe Brand Visibility]** | 承認されたカタログのエンリッチメントは、[&#x200B; サポートされているカタログソース &#x200B;](#supported-sources)の説明に従って記述されます。 承認されたPDPのエンリッチメントは、EdgeのOptimizeを通じて、ストアフロントのAI担当者に配信されます。 |

## 基本を学ぶ {#get-started}

1. [の前提条件](prerequisites.md)を確認します。
1. [接続パス &#x200B;](connect-to-abv/overview.md)を選択し、カタログを接続します。
1. [&#x200B; エンリッチメントの機会のレビューとデプロイ &#x200B;](enrich-products/overview.md)。

## 関連トピック {#related-topics}

- [制限と境界](boundaries-limits.md)
- [リリースノート](release-notes.md)
