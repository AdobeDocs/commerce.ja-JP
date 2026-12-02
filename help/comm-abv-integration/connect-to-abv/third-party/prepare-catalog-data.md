---
title: カタログデータの準備
description: サードパーティ製品データを[!DNL Adobe Commerce Optimizer] カタログにマッピングして、[!DNL Adobe Brand Visibility]が高品質なエンリッチメントを生成できるようにする方法を計画します。
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# カタログデータの準備

[!DNL Adobe Brand Visibility]は、送信したデータのみを使用できます。 [!DNL Adobe Commerce Optimizer]の完全なカタログは、より優れたエンリッチメントを生み出し、AI エージェントが買い物客のリクエストに商品を一致させるのに役立ちます。 必須フィールドだけでなく、できるだけ多くの商品データを送信しましょう。

## 3種類の商品情報をマッピング {#map-information}

AI エージェントは3種類の製品情報を検索します。 各項目をカバーするようにマッピングを計画します。

| 種類 | 内容 | 例 | [!DNL Adobe Commerce Optimizer] フィールド |
| --- | --- | --- | --- |
| コア | 基本的な事実 | 名前、価格、在庫状況、説明、ブランド、カテゴリ | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| 意味と意図の段階 | 顧客の全体像を把握する必要があります | オーディエンス、素材、色、フィット、ケア、互換性、ユースケース | `attributes` （特性ごとに1つ）、`description` |
| 関係 | 製品の関連付け | バリエーション、類似製品、アクセサリー、バンドル | `configurations`, `links`, `bundles` |

[!DNL Adobe Commerce Optimizer] サンドボックス内の1つのロケールと限られた製品セットから開始し、展開します。

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## [!DNL Adobe Commerce Optimizer]がカタログ データを整理する方法 {#how-aco-organizes-data}

- あらゆる商品データと価格データは、単一のベースカタログに保管されています。
- 各商品は、カタログソースごとに1回送信され、`en-US`など、`source.locale`によって識別されます。 複数の言語で販売している場合は、ロケールごとに各製品のバージョンを1つずつ送信します。
- 製品を送信する前に、コード、ラベル、データタイプ、検索とリストの動作など、各ロケールの属性を定義します。
- 商品とは別に、カテゴリー、価格表、価格を送付。
- カタログ ビューとポリシーは、[!DNL Adobe Commerce Optimizer] ユーザーインターフェイスで作成され、カタログの読み取り時に返されるデータのカタログ ソース、レイヤー、サブセットを制御します。
- 取り込みは非同期です。 APIはリクエスト （`{"status": "ACCEPTED", "acceptedCount": n}`）を受け入れ、バックグラウンドで処理します。 [!UICONTROL Data Sync] ページを使用して、データが届いたことを確認します。

>[!IMPORTANT]
>
>属性メタデータ、カテゴリ、商品、価格表、価格の順序でエンティティを送信します。 製品は属性とカテゴリーを参照します。 価格参照価格帳。

詳しくは、[[!DNL Adobe Commerce Optimizer] Data Ingestion API ドキュメント &#x200B;](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api)を参照してください。

## 次のステップ {#next-step}

[手順1：カタログの取り込み](ingest-catalog.md)
