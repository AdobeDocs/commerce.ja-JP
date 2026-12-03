---
title: '[!DNL Adobe Brand Concierge]をCommerceに接続'
description: コンポーザーUIで[!DNL Adobe Brand Concierge]を[!DNL Adobe Commerce] ストアに接続し、事前設定済みのCommerce スキルを確認し、プレビューで結果をテストします。
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# [!DNL Adobe Brand Concierge]をCommerceに接続

[!DNL Adobe Brand Concierge]を[!DNL Adobe Brand Concierge] コンポーザーUIの[!DNL Adobe Commerce] Shopper MCP Serverに接続します。 次に、Commerceのスキルを確認し、プレビューでテストします。

>[!IMPORTANT]
>
>[!DNL Adobe Brand Concierge] コンポーザーUIから、接続を設定できるのは、クラウドインフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]のみです。 [!DNL Adobe Commerce as a Cloud Service]または[!DNL Adobe Commerce Optimizer]を使用するCommerce プロジェクトの場合は、[!DNL Adobe Commerce] アカウントマネージャーとAdobe実装チームに連絡して設定をリクエストしてください。

## 前提条件 {#prerequisites}

- 組織は[!DNL Adobe Brand Concierge]用にプロビジョニングされています。 アクセスするには、Adobeのアカウントチームにお問い合わせください。 [[!DNL Adobe Brand Concierge]  ドキュメント &#x200B;](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home){target="_blank"}を参照してください。
- Commerceのデプロイメントには、[!DNL Catalog Service]と[!DNL Live Search]の両方が設定されており、残りの[Shopper MCP Serverの前提条件](/help/shopper-mcp/prerequisites.md)を満たしています。
- 接続するCommerce環境の環境IDとパブリック Commerce サービス コネクタ API キーがあります。 Commerce管理者は、両方を提供できます。 [環境の特定](/help/shopper-mcp/connect.md#identify-environment)を参照してください。

## 設定パスの選択 {#deployment}

設定パスは、Adobe Commerce プロジェクトのデプロイ先によって異なります。

- クラウド インフラストラクチャまたはオンプレミスの&#x200B;**[!DNL Adobe Commerce]:**&#x200B;引き続き[買い物客MCP サーバー](#connect)に接続します。
- **[!DNL Adobe Commerce as a Cloud Service]または[!DNL Adobe Commerce Optimizer]:**&#x200B;接続設定をリクエストするには、[!DNL Adobe Commerce] アカウントマネージャーにお問い合わせください。  接続を設定したら、[Commerce スキルのレビュー](#review-skills)に進みます。

## 買い物客MCP サーバーへの接続 {#connect}

1. [!DNL Adobe Brand Concierge] コンポーザーUIで、**[!UICONTROL Browse integrations]**&#x200B;を開きます。

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. **[!UICONTROL Commerce MCP]** カードをクリックします。

   **[!UICONTROL Commerce MCP]**&#x200B;設定パネルが開きます。

   コンポーザーUI![&#128279;](assets/cfg-comm-bc.png){width="600" zoomable="yes"}の「統合を参照」ページのCommerce MCP設定パネル

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. フィールドに入力し、**[!UICONTROL Done]**&#x200B;をクリックします。 [接続フィールド &#x200B;](#fields)を参照してください。

### 接続フィールド {#fields}

| フィールド | 必須 | 説明 |
| --- | --- | --- |
| [!UICONTROL Instance name] | はい | `Commerce MCP`など、[!DNL Adobe Brand Concierge]におけるこのCommerce接続を識別する名前。 |
| [!UICONTROL Environment ID] | はい | Commerce環境ID。 入力したら、**[!UICONTROL Fetch details]**&#x200B;をクリックして、web サイト、ストア、ストアの表示オプションを読み込みます。 |
| [!UICONTROL Website code] | はい | 接続するweb サイト。 リストからSelectします。 |
| [!UICONTROL Store code] | はい | つながるお店。 リストからSelectします。 |
| [!UICONTROL Store view code] | はい | 接続するストアビュー。 買い物客に表示されるロケールと関連データが決定されます。 リストからSelectします。 |
| [!UICONTROL API key] | はい | 同じ環境用のパブリック Commerce サービス コネクタ API キー。 秘密鍵は入力しないでください。 |
| [!UICONTROL Magento endpoint] | いいえ | Commerce GraphQLのURL （通常はストアベースのURLに`/graphql`を加えたURL）。 |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Commerceのスキルを確認する {#review-skills}

接続した後、[!DNL Adobe Brand Concierge]は2つのCommerce スキルを追加します。 どちらもテンプレートで事前設定されているため、多くの場合、各スキルを確認して承認するだけで済みます。

![参照スキルページのAdobe Commerce カタログの検索とAdobe Commerce製品比較のスキルカード &#x200B;](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### カタログ検出スキルの確認 {#catalog-discovery}

1. **[!UICONTROL Browse skills]** ページで、**[!UICONTROL Adobe Commerce Catalog Discovery]**&#x200B;をクリックします。
1. スキルの説明と手順を確認し、エクスペリエンスで異なる動作が必要な場合は編集します。
1. 設定を受け入れます。

### 製品比較スキルの確認 {#product-comparison}

1. **[!UICONTROL Browse skills]** ページで、**[!UICONTROL Adobe Commerce Product Comparison]**&#x200B;をクリックします。
1. スキルの説明と手順を確認し、エクスペリエンスで異なる動作が必要な場合は編集します。
1. 設定を受け入れます。

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## 統合をテストする {#test}

プレビューを使用して、[!DNL Adobe Brand Concierge]がカタログから適切な商品を返すことを確認します。

1. プレビューを開きます。
1. `Show me running shoes under $100`などの製品に関する質問を入力します。
1. 返品された商品が接続されたストアビューに存在し、名前と価格が正しいことを確認します。

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

検索結果が返されない場合は、[!DNL Live Search]が有効になっており、カタログデータが使用可能であることを確認します。 結果に間違った製品またはストアデータが表示される場合は、環境IDとweb サイト、ストア、ストアビューコードを確認します。 詳細については、[接続とツール &#x200B;](/help/shopper-mcp/troubleshooting.md#connection)を参照してください。

## 関連トピック {#related}

- [[!DNL Adobe Brand Concierge]統合の概要](overview.md)
- [買い物客MCP サーバーの概要](/help/shopper-mcp/overview.md)
- [[!DNL Adobe Brand Concierge]件のドキュメント](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home)
