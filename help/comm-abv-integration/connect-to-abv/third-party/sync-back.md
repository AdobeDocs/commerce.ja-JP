---
title: 手順2：強化されたデータを同期する
description: '[!DNL Adobe Commerce Optimizer]個のカタログイベントをリッスンし、強化された製品名と説明をサードパーティプラットフォームに書き込む同期バックアプリケーションを作成します。'
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# 手順2：強化されたデータを同期する

[!DNL Adobe Brand Visibility]でカタログのエンリッチメントを承認すると、[!DNL Adobe Brand Visibility]という名前のレイヤーの[!DNL Adobe Commerce Optimizer]に書き込まれます。 ベースカタログは変更されません。 同期バックアプリケーション、[!DNL Adobe App Builder]の[!DNL Adobe I/O Runtime] アクション、カタログイベントのリッスン、エンリッチメントされた製品の読み取り、変更されたフィールドのプラットフォームへの書き込み。

![&#x200B; カタログ同期バックアプリケーション パターン &#x200B;](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## 強化されたデータの活用場所を決定 {#decide-destination}

構築する前に、次の質問に答えましょう。

| 質問 | なぜそれが重要なのか |
| --- | --- |
| エンリッチメントされた説明を受け取るフィールドはどれですか？ | 多くのプラットフォームでは、短く、長く、メタディスクリプションが用意されています。 ストアフロントが製品ページに表示するフィールドを選択します。 |
| ロケールはどのように保存され、更新によって置き換えられたり結合されたりしますか？ | すべての書き込みですべてのロケールを送り返す必要があるかどうかを指定します。 |

## 同期バックアプリケーションの構築 {#build-sync-back-app}

1. **カタログイベントを購読します。** [!DNL Adobe Developer Console] プロジェクトで、Runtime アクションと同じワークスペースにイベント登録を追加します。

   - イベントプロバイダー：`Commerce SaaS Catalog Events`
   - イベント：`Product Events ACO/CCDM` （`com.adobe.commerce.storefront.events.product.ccdm`）
   - 配信方法：同期バックアクションを指すランタイムアクション

   イベントは通知のみです。 SKU、カタログソース、変更のタイプを識別しますが、商品コンテンツは含まれません。

1. **イベントをフィルターします。** このフィードは、エンリッチメントだけでなく、テナント上のあらゆる製品の変更をカバーします。 `instanceId`がテナント IDと一致し、レイヤーが[!DNL Adobe Brand Visibility]の場合にのみイベントを処理します。 他のメンバーを無視。

1. **強化された製品を読む。** カタログビューから[!DNL Adobe Commerce Optimizer] マーチャンダイジング GraphQL APIをクエリします。 `AC-View-ID` ヘッダーでビューが選択され、返されるロケールとレイヤーが決まります。

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **マップ、比較、書き込み**

   - [!DNL Adobe Commerce Optimizer]のロケールとフィールドを、選択したプラットフォームのロケールとフィールドにマッピングします。
   - プラットフォームの現在の値を読み取ります。 異なるフィールドのみを書き込みます。 何も変わらないなら何もしない。
   - 影響を受けるロケールのみを書き込みます。 プラットフォーム APIが更新時にローカライズされたフィールド全体を置き換える場合は、他のすべてのロケール値を変更せずに返送し、削除しないようにします。
   - 説明フィールドのHTMLなど、プラットフォームが期待するテキストをエスケープまたは書式設定します。

## ロールバックの処理 {#handle-rollback}

[!DNL Adobe Brand Visibility]でエンリッチメントをロールバックすると、[!DNL Adobe Commerce Optimizer]はレイヤーを削除し、削除イベントを送信します。 更新のように扱う：カタログビューで製品を再度読み取り、元の基本値を返し、それらの値を書き戻します。

## 次のステップ {#next-step}

[手順3: [!DNL Adobe Commerce Optimizer] から [!DNL Adobe Brand Visibility]への接続](../optimizer.md)
