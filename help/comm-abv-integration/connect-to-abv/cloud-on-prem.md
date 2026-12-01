---
title: '[!DNL Adobe Commerce] カタログを[!DNL Adobe Brand Visibility]に接続'
description: オポチュニティをレビューする前に、クラウドインフラストラクチャ、オンプレミス、またはAdobe Commerce as a Cloud Service上のAdobe Commerce カタログを[!DNL Adobe Brand Visibility]に接続します。
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# [!DNL Adobe Commerce] カタログを[!DNL Adobe Brand Visibility]に接続します

[!DNL Adobe Brand Visibility]が[!DNL Adobe Commerce] カタログにアクセスできるように、ストアビュー接続を設定します。 承認されたカタログのエンリッチメントは、このカタログの製品フィールドに適用されます。

これらの手順は、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]と[!DNL Adobe Commerce as a Cloud Service]で同じです。

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## 始める前に {#before-you-begin}

[前提条件](../prerequisites.md)を完了し、Commerce管理者から次の情報を取得します。

- ストアビューURL
- 環境ID
- web サイトコード、ストアコード、ストアビューコード
- API キー
- ホスト名と[!DNL Adobe Commerce] エンドポイント（環境で必要な場合）

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## ストアビューを追加 {#add-store-view}

1. [!DNL Adobe Brand Visibility]の左側のパネルで、**[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**&#x200B;に移動します。
1. 設定するブランドを見つけて、その鉛筆アイコンをクリックします。

   鉛筆の編集アイコンがハイライト表示されたブランド管理の![&#x200B; ブランドカード &#x200B;](../assets/brand-management-edit-icon.png)

1. **[!UICONTROL Manage connections]**&#x200B;をクリックします。
1. 「**[!UICONTROL Commerce]**」タブを選択し、「**[!UICONTROL Add Store View]**」をクリックします。

   ![&#x200B; ストアビューのURL、Environment ID、Web サイトのコード、ストアコード、ストアビューのコードフィールドが必要なCommerce設定フォーム &#x200B;](../assets/abv-commerce-paas-config.png)

1. フィールドに入力します。 [&#x200B; フィールドの説明](#commerce-connection-fields)を参照してください。
1. **[!UICONTROL Save]**&#x200B;をクリックします。

ストアビュー設定を削除するには、そのエントリを開き、**[!UICONTROL Delete]**&#x200B;をクリックします。

## フィールドの説明 {#commerce-connection-fields}

| フィールド | 必須 | 説明 |
| --- | --- | --- |
| [!UICONTROL Store View URL] | はい | ストアビューのストアフロント URL （ロケールまたはパス接頭辞（`https://brand.example.com/fr/`など）。 |
| [!UICONTROL Environment ID] | はい | [!DNL Adobe Brand Visibility]が接続する[!DNL Adobe Commerce]環境を識別します。 |
| [!UICONTROL Website Code] | はい | [!DNL Adobe Commerce] web サイトのコード。 |
| [!UICONTROL Store Code] | はい | [!DNL Adobe Commerce] ストアのコード。 |
| [!UICONTROL Store View Code] | はい | [!DNL Adobe Commerce] ストアビューのコード。 |
| [!UICONTROL Host Name] | いいえ | [!DNL Adobe Commerce] インスタンスのホスト名。 |
| [!UICONTROL Adobe Commerce Endpoint] | いいえ | [!DNL Adobe Commerce] インスタンスのURL。 |
| [!UICONTROL API Key] | はい | リクエストを[!DNL Adobe Commerce]個のAPIに認証します。 **[!UICONTROL Copy]**&#x200B;をクリックして、保存したキーをコピーします。 |

## 次のステップ {#next-steps}

[&#x200B; エンリッチメントの機会を確認](../enrich-products/overview.md)。
