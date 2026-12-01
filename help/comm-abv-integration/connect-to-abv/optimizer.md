---
title: '[!DNL Adobe Commerce Optimizer] カタログを[!DNL Adobe Brand Visibility]に接続'
description: サードパーティのコマースカタログを含むAdobe Commerce Optimizer カタログを[!DNL Adobe Brand Visibility]に接続します。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# [!DNL Adobe Commerce Optimizer] カタログを[!DNL Adobe Brand Visibility]に接続します

[!DNL Adobe Brand Visibility]でストアビューを追加し、テクニカルアカウントマネージャーと協力して[!DNL Adobe Commerce Optimizer] テナントを接続します。 承認されたカタログのエンリッチメントは[!DNL Adobe Commerce Optimizer]に[!DNL Adobe Brand Visibility]という名前のレイヤーとして保存されます。 ベースカタログは変更されません。

>[!IMPORTANT]
>
>カタログがサードパーティのコマースプラットフォームから提供されている場合、これは[&#x200B; サードパーティ設定](third-party/overview.md#implementation-lifecycle)の最後のステップです。 [手順1: カタログを取り込む](third-party/ingest-catalog.md)および[手順2: エンリッチメントされたデータを最初に同期](third-party/sync-back.md)します。

## 始める前に {#before-you-begin}

- [前提条件](../prerequisites.md)を完了します。
- カタログが使用可能で、[!DNL Adobe Commerce Optimizer]に同期されていることを確認します。
- [!DNL Adobe Commerce Optimizer]のテナント ID、地域、および環境タイプ （サンドボックスまたは実稼動）を[!DNL Commerce Cloud Manager]から取得します。

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## ストアビューを追加 {#add-store-view}

1. [!DNL Adobe Brand Visibility]の左側のパネルで、**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**&#x200B;に移動します。
1. 設定するブランドを見つけて、その鉛筆アイコンをクリックします。

   鉛筆の編集アイコンがハイライト表示されたブランド管理の![&#x200B; ブランドカード &#x200B;](../assets/brand-management-edit-icon.png)

1. **[!UICONTROL Manage connections]**&#x200B;をクリックします。
1. 「**[!UICONTROL Commerce]**」タブを選択し、「**[!UICONTROL Add Store View]**」をクリックします。

   ![Commerce設定フォーム &#x200B;](../assets/abv-commerce-config.png)

1. フィールドに入力します。 [&#x200B; フィールドの説明](#field-descriptions)を参照してください。
1. **[!UICONTROL Save]**&#x200B;をクリックします。

ストアビュー設定を削除するには、そのエントリを開き、**[!UICONTROL Delete]**&#x200B;をクリックします。

## テナントを接続する {#connect-tenant}

1. テクニカルアカウントマネージャーと協力して、[!DNL Adobe Commerce Optimizer] カタログを[!DNL Adobe Brand Visibility] テナントに接続します。
1. カタログまたはストアビューの監査結果に依存する前に、最初の同期または検証ジョブが終了するのを待ちます。
1. カタログとストアフロントのデータが[!DNL Adobe Brand Visibility]で使用可能であることを確認します。

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## フィールドの説明 {#field-descriptions}

| フィールド | 必須 | 説明 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | はい | ストアビューのストアフロント URL （`https://brand.example.com/`や`https://brand.example.com/fr/`など、任意のロケールまたはパス接頭辞を含む）。 [!DNL Adobe Brand Visibility]は、このURLをカタログおよび監査ワークフローの範囲として扱います。 |
| [!UICONTROL Environment ID] | はい | [!DNL Adobe Brand Visibility]が接続する[!DNL Adobe Commerce Optimizer]環境を識別します。 |
| [!UICONTROL Limit maximum characters for product name] | いいえ | 生成される製品名の候補の最大文字数。 |
| [!UICONTROL Limit maximum characters for product description] | いいえ | 生成された製品説明の提案の最大文字数。 |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## 次のステップ {#next-steps}

[&#x200B; エンリッチメントの機会を確認](../enrich-products/overview.md)。
