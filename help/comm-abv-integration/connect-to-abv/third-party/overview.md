---
title: サードパーティ製Commerceとの連携の仕組み
description: サードパーティのコマースカタログが、取り込みから同期バックまで、[!DNL Adobe Brand Visibility]から[!DNL Adobe Commerce Optimizer]までにどのように接続されるかを説明します。
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# サードパーティコマース統合の仕組み

[!DNL Salesforce B2C Commerce]、[!DNL SAP Commerce]、または自社開発のプラットフォームなどのプラットフォームのマーチャントは、再生せずに[!DNL Adobe Brand Visibility]を使用できます。 コマースプラットフォーム、ストアフロント、カタログシステムを維持し、商品カタログを[!DNL Adobe Commerce Optimizer]に送信します。 [!DNL Adobe Brand Visibility]はそのカタログを使用して[PDPおよびカタログのエンリッチメント &#x200B;](../../enrich-products/overview.md)を生成し、レビューと承認を行います。

>[!NOTE]
>
>この機能は、[!DNL Adobe Commerce Optimizer]とヘッドレス [!DNL Adobe Commerce Optimizer]の両方で利用できます。 このガイドでは、[!DNL Adobe Commerce Optimizer]を使用して両方を参照します。

## データの流れ {#data-flow}

次の画像は、サードパーティのコマースカタログが[!DNL Adobe Brand Visibility]から[!DNL Adobe Commerce Optimizer]に送信される方法を示しています。

![&#x200B; サードパーティ統合の概要](../../assets/abv-integration-overview.png)

| 方向 | 何が動くか |
| --- | --- |
| **外部カタログから[!DNL Adobe Brand Visibility]**&#x200B;へ | 接続されたカタログは、[!DNL Adobe Brand Visibility]が商談と提案の生成に使用する製品およびURL データを提供します。 |
| カタログとストアフロントへの&#x200B;**[!DNL Adobe Brand Visibility]** | 承認されたカタログのエンリッチメントは、[&#x200B; サポートされているカタログソース &#x200B;](../../overview.md#supported-catalog-sources)の説明に従って記述されます。 承認されたPDPのエンリッチメントは、EdgeのOptimizeを通じて、ストアフロントのAI担当者に配信されます。 |

次のビデオでは、Salesforce Commerce Cloud ストアフロントを使用したAdobe Brand VisibilityとAdobe Commerce Optimizerの統合を示します。

>[!VIDEO](https://video.tv.adobe.com/v/3509184?captions=jpn)

## Adobe Workfrontの利点 {#benefits}

- **再生なし。** [!DNL Adobe Commerce Optimizer]は、既存のプラットフォーム、ストアフロント、およびカタログシステムと連携して動作します。
- **両方の最適化に対して1つのフィード。** [!DNL Adobe Commerce Optimizer]への単一のカタログフィードは、PDP エンリッチメントとカタログエンリッチメントを強化します。
- **一度エンリッチすると、どこでも使用できます。** カタログのエンリッチメントを同期して、ストアフロント、マーケットプレイス、広告フィードなど、カタログを使用するチャネルにリーチします。
- **PDP エンリッチメントのストアフロントの変更はありません。** CDN エッジのAI エージェントにのみ提供されるので、ストアフロントコードやテンプレートは変更されません。
- **あなたはコントロールを維持します。** あらゆる提案を本番稼働前にレビューし、承認することで、いつでもロールバックできます。 Adobeは、コマース基盤に直接書き込むことはありません。

## デザイン {#architecture}

![&#x200B; サードパーティのコマースアーキテクチャ &#x200B;](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **カタログを[!DNL Adobe Commerce Optimizer]様に送信します。** [!DNL Adobe App Builder]で実行される統合は、お使いのプラットフォームから製品データを読み取り、[!DNL Adobe Commerce Optimizer]に送信します。
1. **提案を[!DNL Adobe Brand Visibility]でレビューします。** [!DNL Adobe Brand Visibility]は、カタログと商品ページを分析し、PDPとカタログの強化の提案を生成します。 コンテンツのレビュー、編集、承認を行います。
1. **承認済み最適化をデプロイします。**
   - **PDP エンリッチメント （3a）:** [!DNL Adobe Brand Visibility]は、EdgeのOptimizeを通じて、承認されたPDP最適化をCDN エッジにデプロイします。 AI エージェントは強化されたページを受け取ります。 顧客はオリジナルのページを受け取ります。
   - **カタログの強化（3b）:** [!DNL Adobe Brand Visibility]は、承認済みのカタログ最適化を[!DNL Adobe Commerce Optimizer]にレイヤーとして書き込みます。 [!DNL Adobe Commerce Optimizer]の基本カタログは変更されていません。
1. **最適化されたカタログを元に戻します。** 製品が最適化されると、[!DNL Adobe Commerce Optimizer]がイベントを発行します。 2つ目のApp Builderとの連携では、イベントをリッスンし、最適化された商品を読み取って、カタログの情報源に書き込みます。

### 何が変化し、どこが {#what-changes}

| | PDPの強化 | カタログの強化 |
| --- | --- | --- |
| 変更点 | 構造化された商品データを使用した商品ページの、AI対応バージョン | 製品名と説明 |
| 変革の起こっている場所 | CDN エッジで | [!DNL Adobe Commerce Optimizer]を[!DNL Adobe Brand Visibility] レイヤーとして使用し、同期した後にカタログ内で使用します |
| 担当者には | AI エージェントのみ | 誰もが、自社のカタログを利用するあらゆるチャネルで |
| カタログまたはコマースバックエンドの変更 | なし | 同期再統合で書き込まれるもののみ |
| 開発者作業 | カタログ取り込み | カタログの取り込みと同期バックの統合 |
| ロールバック | [!DNL Adobe Brand Visibility]にロールバックします。 最適化の提供を停止します。 | [!DNL Adobe Brand Visibility]にロールバックします。 [!DNL Adobe Commerce Optimizer]はレイヤーを削除し、同期バック統合は元の値を復元します。 |

## 主要な概念 {#key-concepts}

| 条件 | 定義 |
| --- | --- |
| カタログの情報源 | コマースプラットフォームやPIM （商品情報管理）システムなど、商品データを今日管理するシステム。 |
| ベースカタログ | [!DNL Adobe Commerce Optimizer]に送信した変更されていない製品データ。 |
| カタログソース | `en-US`など、[!DNL Adobe Commerce Optimizer]のロケール固有の製品データのセット。 商品はカタログソースごとに1つずつ送信します。 |
| カタログレイヤー | ベースカタログの上に保存された一連の上書き（変更なし）。 [!DNL Adobe Brand Visibility]は、カタログのエンリッチメントを[!DNL Adobe Brand Visibility]という名前のレイヤーに書き込みます。 |
| カタログビュー | どのカタログ ソースとレイヤーが返されるかを定義する[!DNL Adobe Commerce Optimizer] カタログの設定済みビュー。 カタログビューで商品を読み取ると、レイヤーが結合されたベースカタログが返されます。 |

## Adobe technologies {#adobe-technologies}

| テクノロジー | このソリューションにおける役割 |
| --- | --- |
| [!DNL Adobe Brand Visibility] | AIによる可視性のインサイトを提供する。 PDPとカタログの最適化を生成、デプロイ、ロールバックします。 |
| [!DNL Adobe Commerce Optimizer] | SaaS （Software as a Service）カタログとマーチャンダイジングサービス： ベースカタログと[!DNL Adobe Brand Visibility] レイヤーを保存し、[!UICONTROL Data Sync] ページ、カタログビュー、カタログイベントを提供します。 |
| [!DNL Commerce Cloud Manager] | [!DNL Adobe Commerce Optimizer] テナント ID、地域、環境タイプを提供します。 |
| [!DNL Adobe Commerce Optimizer] Data Ingestion APIおよびSDK | 商品、属性メタデータ、カテゴリー、価格表、価格を送信するためのREST APIおよびTypeScript/JavaScriptとJava SDK。 |
| [!DNL Adobe Commerce Optimizer] マーチャンダイジング GraphQL API | カタログビューで最適化された商品を読み取ります。 |
| [!DNL Adobe Developer Console] | 統合のプロジェクト、資格情報、API サービス、イベント登録を作成します。 |
| [!DNL Adobe App Builder]と[!DNL Adobe I/O Runtime] | 取り込みと同期バックの統合を、スケジューリングとアプリケーションの状態ストレージを使用して、ランタイムアクションとしてホストします。 |
| [!DNL Adobe I/O Events] | 同期バック ランタイム アクションに[!DNL Adobe Commerce Optimizer] カタログ イベントを配信します。 |

## 前提条件 {#prerequisites}

[一般的な前提条件](../../prerequisites.md)に加えて、次のものが必要です。

| 必要なもの | なぜ | どこから入手するか |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] テナント （最初はサンドボックス） | カタログと最適化されたカタログを保存します。 | [!DNL Commerce Cloud Manager]. テナント ID、地域（`na1`など）、環境タイプをメモします。 |
| 同じAdobe組織内の[!DNL Adobe Developer Console] プロジェクトが[!DNL Adobe App Builder] テンプレートから作成されました | 取り込みアプリケーションと同期バックアプリケーションをホストします。 | [!DNL Adobe Developer Console] |
| API サービス：[!DNL Adobe Commerce Optimizer Ingestion]、[!DNL I/O Events]、[!DNL I/O Management API] | アプリケーションがデータを[!DNL Adobe Commerce Optimizer]に送信し、そのイベントを購読できるようにします。 | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## 実装ライフサイクル {#implementation-lifecycle}

![実装ライフサイクル &#x200B;](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| ステップ | 設定するもの | 所有者 | 完了した日時 |
| --- | --- | --- | --- |
| 開始する前に：[&#x200B; カタログデータを準備する](prepare-catalog-data.md) | プラットフォームと[!DNL Adobe Commerce Optimizer]の間のフィールドマッピング | 開発者/マーチャンダイザー | マッピングでは、コアデータ、インテントデータ、関係データをカバーします。 |
| [手順1: カタログを取り込む](ingest-catalog.md) | 取り込みアプリケーションとカタログビュー | 開発者 | 製品は[!UICONTROL Data Sync] ページに表示され、カタログビューで読み取ることができます。 |
| [&#x200B; ステップ 2：強化されたデータを同期して元に戻す](sync-back.md) | プラットフォームに強化された名前と説明を書き込む同期バックアプリケーション | 開発者 | アプリケーションがデプロイされ、[!DNL Adobe Commerce Optimizer]個のカタログイベントを購読しています。 |
| [&#x200B; ステップ 3：接続 [!DNL Adobe Commerce Optimizer]](../optimizer.md) | [!DNL Adobe Brand Visibility]とテナントとの接続 | [!DNL Adobe Brand Visibility]管理者 | [!DNL Adobe Brand Visibility]は接続をアクティブとして表示します。 |

これらの手順を完了すると、[!DNL Adobe Brand Visibility]は[!DNL Adobe Commerce Optimizer]からカタログを読み取り、承認済みのカタログ強化フローが信頼できる唯一の情報源に自動的に戻されます。
