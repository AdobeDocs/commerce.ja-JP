---
title: 手順1：カタログの取り込み
description: サードパーティのコマースカタログを[!DNL Adobe Commerce Optimizer]に送信する取り込みアプリケーションを構築またはデプロイしてから、カタログビューを作成します。
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# 手順1：カタログの取り込み

プラットフォームから製品データを読み取り、[!DNL Adobe Commerce Optimizer]に送信する取り込みアプリケーションを[!DNL Adobe App Builder]でビルドまたはデプロイします。 次に、[!DNL Adobe Brand Visibility]と同期バックアプリケーションがカタログの読み取りに使用するカタログビューを作成します。

開始する前に、[&#x200B; カタログデータを準備](prepare-catalog-data.md)してください。

![&#x200B; カタログ取り込みアプリケーションパターン &#x200B;](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## アプローチの選択 {#choose-approach}

| プラットフォーム | アプローチ |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | GitHubで利用可能な[!DNL Adobe Commerce Optimizer] SFCC スターターキット （[Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)）と[!DNL Adobe Commerce Optimizer] SFCC カートリッジ （[Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)）を使用します。 |
| [!DNL SAP Commerce] | 事前構築済みのコネクタは、2026年12月初旬に予定されています。 |
| その他のプラットフォーム | [!DNL Adobe Commerce Optimizer] SDKを使用して、App Builderで独自の取り込みアプリケーションを構築します。 SFCC スターターキットを参照として使用します。 |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## 取り込みアプリケーションの構築 {#build-ingestion-app}

1. **SDKを設定します。** TypeScript SDK （`@adobe-commerce/aco-ts-sdk`）またはJava SDKを使用します。 資格情報、テナント ID、地域、環境を使用してクライアントを設定します。 SDKでは、商品、商品メタデータ、カテゴリー、価格表、価格の作成、更新、削除の方法を提供しています。
1. **データをマッピングします。** フィールド、カスタム属性、画像の役割、バリエーションおよび`variantReferenceId`、カテゴリルート、ロケールを含むプラットフォームデータを[!DNL Adobe Commerce Optimizer] スキーマにマッピングします。 更新しやすいように、コード内の1か所にマッピングを保持します。
1. **エンティティを順番に送信：**&#x200B;属性メタデータ、カテゴリ、製品、価格表、価格。
1. **同期モードを実装します。** ほとんどの取り込みアプリケーションには、次の3つの機能があります。

   | モード | 次の目的で使用します |
   | --- | --- |
   | 完全同期 | カタログ全体を初めて読み込むか、再構築します。 |
   | Delta sync | 前回の実行以降に変更された内容のみを送信します。 カタログの変更頻度に合わせて、App Builderのアラームトリガーでスケジュールを設定できます。 Salesforceのリファレンスは、毎時15分前に実行されます。 |
   | オンデマンド同期 | テストと修正のために、特定のSKU リストを送信します。 |

1. **差分同期の変更を検出します。** 最後に変更されたタイムスタンプ、変更追跡ジョブ、書き出しファイル、またはwebhookを使用します。 Salesforce リファレンスでは、変更されたオブジェクトを追跡し、カスタム APIを通じて公開するカートリッジを使用します。

## 取り込みを確認 {#verify-ingestion}

1. [!DNL Adobe Commerce Optimizer]で、**[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**&#x200B;に移動します。
1. 送信したカタログソース（ロケール）を選択します。
1. 最近受け取った製品の合計数と製品の合計数を確認します。
1. SKUを検索し、そのJSON データを開いて、フィールドと属性が期待どおりに届いたことを確認します。

## カタログビューの作成 {#create-catalog-view}

[!DNL Adobe Commerce Optimizer] ユーザーインターフェイスで、送信したカタログ ソースのカタログ ビューを作成します。 ビューを通じて製品を読み取ると、強化された名前と説明が返されるように、[!DNL Adobe Brand Visibility] レイヤーを含めます。

カタログビューIDをメモします。 ステップ 2とステップ 3が必要です。

## 次のステップ {#next-step}

[手順2：強化されたデータを同期する](sync-back.md)
