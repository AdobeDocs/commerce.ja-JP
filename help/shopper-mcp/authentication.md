---
title: 買い物客認証の設定
description: 買い物客がAI エージェントから[!DNL Adobe Commerce] アカウントにログインして、買い物客のMCP サーバーが買い物かご、注文、プロファイルを自分の代わりに管理できるようにします。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# 買い物客認証の設定

買い物客の認証では、買い物客がAI エージェントから[!DNL Adobe Commerce] アカウントにログインできるので、エージェントはサインインした買い物客として買い物客MCP サーバーにリクエストを送信できます。

[!DNL Adobe Commerce]はOAuth 2.0認証サーバーとして機能します。 買い物客は常にストアフロントにサインインするため、担当者は買い物客のパスワードを見ることはありません。

1. エージェントは、買い物客をストアフロントのサインインページに送信します。
1. 顧客がログインするか、アカウントを作成します。
1. [!DNL Adobe Commerce]は、1回限りの認証コードをエージェントに返します。
1. エージェントは、コードをアクセストークンとリフレッシュトークンと交換する。
1. 買い物客MCP Serverは、アクセストークンを使用して[!DNL Adobe Commerce] GraphQL APIを呼び出します。 トークンは、そのスコープでカバーされているGraphQL操作のみを呼び出すことができます。

このフローでは、PKCE （Proof Key for Code Exchange）を使用したOAuth 2.0認証コード付与を使用します。 商品の発見に買い物客の認証は必要ありません。

>[!NOTE]
>
>[!DNL Adobe Commerce Optimizer]では、買い物客は自分のOAuth 2.0認証サーバーでログインし、カスタムツールのみが買い物客のトークンを受け取ります。 [Adobe Commerce Optimizerの買い物客の認証の設定](authentication/aco-merchant.md)およびエージェントビルダーの場合は[買い物客の認証にAI エージェントを設定](authentication/aco-agent.md)を参照してください。

## 始める前に {#before-you-begin}

- デプロイメントが[前提条件](prerequisites.md)を満たしていることを確認します。
- ストアフロントと[!DNL Adobe Commerce] インスタンスがHTTPS経由で提供されていることを確認します。
- [!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"} [買い物客MCP認証有効化モジュールをインストール &#x200B;](authentication/install-module.md)。
- 管理者の役割が買い物客のMCP ページにアクセスできることを確認します。 **[!UICONTROL Administrators]**&#x200B;などのすべてのリソースにアクセスできる役割には、既にアクセス権があります。 カスタムロールは、新しいリソースを自動的に受け取りません。 [管理者権限](#admin-permissions)を参照してください。

## 管理者権限 {#admin-permissions}

買い物客MCPは、役割リソースツリーの最上位レベルに&#x200B;**[!UICONTROL Agentic Commerce]** リソースを追加します。 カスタムの役割に付与するには、**[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**&#x200B;に移動し、役割を開いて、**[!UICONTROL Role Resources]**&#x200B;タブでリソースを選択します。 [&#x200B; ユーザーロール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/systems/user-accounts/permissions-user-roles)を参照してください。

>[!NOTE]
>
>[!BADGE SaaSのみ]{type=Positive url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service プロジェクト（Adobeで管理されるSaaS インフラストラクチャ）にのみ適用されます。"}各インスタンスにはデフォルトの役割が含まれています。 **[!UICONTROL Administrators (Default)]**&#x200B;と&#x200B;**[!UICONTROL Integrations (Default)]**&#x200B;は、**[!UICONTROL Agentic Commerce]**&#x200B;を含むすべてのリソースにアクセスできます。 **[!UICONTROL Developers (Default)]**&#x200B;と&#x200B;**[!UICONTROL Users (Default)]**&#x200B;には&#x200B;**[!UICONTROL Agentic Commerce]** リソースが含まれていません。 デフォルトの役割の名前を変更したり削除したりすることはできませんが、同じ方法でリソースを編集できます。 **[!UICONTROL Save Role]**&#x200B;をクリックする前に、**[!UICONTROL Role Info]** タブを開き、**[!UICONTROL Verify Identity with Adobe IMS]**&#x200B;の横にある&#x200B;**[!UICONTROL Confirm Identity]**&#x200B;をクリックします。 Adobe IDが確認されるまで、ロールは保存されません。

| リソース | へのアクセス権を付与 | リソース ID |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL OAuth 2.0 Clients]** ページ | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | **[!UICONTROL Shopper MCP]** ページと&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]**&#x200B;および&#x200B;**[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]**&#x200B;のリソースには、Commerce設定ページの「買い物客MCP」および「OAuth2」セクションが表示されますが、ページ自体へのアクセス権は付与されません。 設定ページ （**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**）を開くには、役割に同じ名前のコアリソースも必要です。 ロールリソースツリーの両方でSelectを使用します。

役割の変更は、ユーザーが次回ログインしたときに有効になります。 役割を変更したら、その役割を持つユーザーにログアウトして再度ログインするように依頼します。

ページは、管理者UIに応じて異なるメニューに表示されます。

| 管理者UI | OAuth 2.0 クライアント | 買い物客MCP |
| --- | --- | --- |
| 統合シェル UI [!BADGE SaaSのみ]{type=Positive tooltip="Adobe Commerce as a Cloud ServiceおよびAdobe Commerce Optimizer プロジェクト（Adobeが管理するSaaS インフラストラクチャ）にのみ適用されます。"} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| クラシック UI | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## 手順1:OAuth 2.0 クライアントの登録 {#register-client}

OAuth 2.0 クライアントは、買い物客のアクセスを要求するアプリケーションを識別します。

1. Commerce管理者で、**[!UICONTROL OAuth 2.0 Clients]** ページを開きます。 メニューパスについては、[管理者権限](#admin-permissions)を参照してください。

1. **[!UICONTROL New Client]**&#x200B;をクリックします。

1. **[!UICONTROL Name]**&#x200B;を入力します。 新規のお客様はアクティブです。

1. **[!UICONTROL Redirect URIs]**&#x200B;に、1行につき1つのURIを入力します。 各リクエストのリダイレクト URIは、これらの値のいずれかと正確に一致する必要があります。

   各URIは絶対で、フラグメント （`#`）を持たない必要があります。 `localhost`、`127.0.0.1`、`[::1]`の`https`、`http`をローカルテストに使用するか、ネイティブアプリの場合は`com.example.app:`などのプライベート使用スキームを使用します。

1. **[!UICONTROL Allowed Scopes]**&#x200B;で、クライアントが要求できるスコープを選択します。 [範囲](#scopes)を参照してください。

1. **[!UICONTROL Save Client]**&#x200B;をクリックします。

   ![OAuth 2.0 クライアントフォーム &#x200B;](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. 確認メッセージから&#x200B;**[!UICONTROL Client ID]**&#x200B;とクライアントの秘密鍵をコピーします。

>[!WARNING]
>
>クライアントシークレットは1回だけ表示されます。 シークレットマネージャーに保存します。 ストアフロントコード、MCP リクエストヘッダー、ソースコントロールなどに絶対に含めないでください。

>[!IMPORTANT]
>
>顧客がヘッドレスストアフロントを通じてログインした場合、同意画面で顧客を承認するように求められることはありません。 顧客を登録すると、ログインしているすべての買い物客に対して顧客が承認されます。 信頼できるクライアントのみを登録し、必要なスコープのみを付与します。

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### 範囲 {#scopes}

| 範囲 | エージェントに次を許可する |
| --- | --- |
| `cart_read` | 買い物客のカートを読む |
| `cart_write` | 買い物かごアイテムの追加、更新、削除、チェックアウト |
| `customer_orders_read` | 買い物客の注文を読む |
| `customer_profile_read` | 買い物客のアカウント情報を読む |
| `customer_profile_write` | 顧客のアカウント情報の更新 |
| `customer_addresses_read` | 買い物客のアドレスを読む |
| `customer_addresses_write` | 買い物客のアドレスを追加、更新、削除する |
| `wishlist_read` | 買い物客の要望リストを読む |

アクセストークンは、そのスコープにバインドされたGraphQL操作のみを呼び出すことができます。 他のすべての操作は`graphql-authorization` エラーで拒否されます。 カタログ、ストア、CMSのクエリにはスコープは必要ありません。

## 手順2：ストアフロント設定の設定 {#storefront-settings}

買い物客MCP サーバーは、各ストアビューのストアフロント URLとポリシーURLを受け取ります。 Commerceは、ログイン URLを使用して、買い物客を適切なログインページに送信します。

1. Commerce管理者で、**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**&#x200B;に移動します。

1. **[!UICONTROL Scope]** セレクターのストアビューをSelectします。

1. **[!UICONTROL Storefront]** セクションを展開し、値を確認します。 空のフィールドに推奨値が表示されます。

   | フィールド | 説明 |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | 買い物客がカートを継続するストアフロントのホームページ。 |
   | **[!UICONTROL Sign-in URL]** | 顧客がログインしてAI エージェントにアカウントをリンクさせるストアフロントページ。 [手順3](#sign-in-page)を参照してください。 [!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"} [!DNL Fastly] CDN モジュールがサービス IDとAPI トークンで設定され、[!DNL Fastly] サービスが[!DNL Edge Delivery Services]にルーティングされている場合、推奨値はネイティブログインページ （`customer/account/login`）または`customer/login`です。 |
   | **[!UICONTROL Privacy Policy URL]** | ストアフロントのプライバシーポリシーのページ。 |
   | **[!UICONTROL Terms of Service URL]** | ストアフロントの利用規約ページ。 |

   すべての値は絶対`https` URLである必要があります。

   ![買い物客のMCP ストアフロント設定](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. **[!UICONTROL Save Config]**&#x200B;をクリックします。

   保存するまで、ストアフロント URLとログイン URLは推奨値を使用します。 プライバシーポリシーとサービス利用規約のURLは、保存した後にのみ公開されます。

## 手順3：サインインページの準備 {#sign-in-page}

ログインページでは、エージェントが買い物客を送信します。 ページは、クエリ文字列でOAuth 2.0 リクエストパラメーター（`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`）を受け取ります。

ストアフロントのガイドに従います。

| ストアフロント | ガイド |
| --- | --- |
| [!DNL Edge Delivery Services]を活用したCommerce Storefront | [Commerce Storefront ログインページの準備](authentication/eds-storefront.md) |
| その他のヘッドレスストアフロント | [&#x200B; ヘッドレスストアフロントのログインページを準備](authentication/headless-storefront.md) |
| Luma ストアフロント [!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"} | [Luma ストアフロントのサインインページを準備](authentication/luma-storefront.md) |

### [!DNL Fastly]でOAuth 2.0 パスをルーティングする {#fastly}

[!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}

認証サーバーの発行者は、**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**&#x200B;に設定できます。 このフィールドを空白のままにすると、サーバーはストアビューのセキュアベース URLを使用します。

[!DNL Fastly]が同じドメイン上の[!DNL Edge Delivery Services] ストアフロントと[!DNL Adobe Commerce]の両方を提供している場合は、次のパスのリクエストを[!DNL Adobe Commerce]にルーティングするようにFastlyを設定します。

- `/oauth2ac/*`：認証エンドポイント
- `/rest/V1/oauth2ac/*`: トークン、失効、イントロスペクションエンドポイント
- `/.well-known/oauth-authorization-server`：認証サーバーのメタデータ
- `/.well-known/oauth2ac/jwks`：署名キー

[!DNL Adobe Commerce]がストアフロントとは異なるドメインで実行されている場合は、**[!UICONTROL Issuer]**&#x200B;をストアフロントドメインに設定し、ストアフロント CDNから[!DNL Adobe Commerce]に同じパスをルーティングします。 メタデータは、イシュアからあらゆるエンドポイントを構築します。

[!DNL Adobe Commerce]が送信するキャッシュヘッダーを保持します。トークン応答はキャッシュできず、メタデータと署名キーは短時間キャッシュできます。

## ステップ 4：買い物客のMCPの有効化 {#activate}

アクティベーションにより、ストアがShopper MCP Serverに登録され、AI エージェントがストアフロントを検索して買い物客にログインできるようになります。

1. Commerce管理者で、**[!UICONTROL Shopper MCP]** ページを開きます。 メニューパスについては、[管理者権限](#admin-permissions)を参照してください。

1. **[!UICONTROL Activate]**&#x200B;をクリックします。

   **[!UICONTROL Status]**&#x200B;が&#x200B;**[!UICONTROL Active]**&#x200B;に変更され、**[!UICONTROL Last published]**&#x200B;にはアクティベーションの日時が表示されます。 **[!UICONTROL Registry entry]**&#x200B;には、公開されたエンドポイントとストアビューが一覧表示されます。

   ![買い物客MCP ページ &#x200B;](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

ストアビューを追加または変更したり、ストアフロント設定を変更したりした後に更新を適用するには、**[!UICONTROL Republish]**&#x200B;をクリックします。

買い物客のMCPを無効にするには、**[!UICONTROL Deactivate]**&#x200B;をクリックします。  非アクティブ化しても、ストアはレジストリから削除されません。

Commerce Services Connector環境は、実稼動キーを実稼動に公開し、サンドボックスキーをサンドボックスに公開するというレジストリを決定します。 レジストリエンドポイントについては、地域と環境ごとの[&#x200B; エンドポイント &#x200B;](connect.md#endpoints)を参照してください。

## 手順5：設定の確認 {#verify}

1. 認証サーバーのメタデータを開き、イシュア、エンドポイント、およびスコープで`200`が返されることを確認します。

   | 展開 | メタデータ URL |
   | --- | --- |
   | クラウド インフラストラクチャまたはオンプレミス [!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}の[!DNL Adobe Commerce] | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE SaaSのみ]{type=Positive url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud Service プロジェクト（Adobeで管理されるSaaS インフラストラクチャ）にのみ適用されます。"} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. 買い物客のMCP ページに&#x200B;**[!UICONTROL Active]**&#x200B;が表示されていることを確認します。

1. 実稼動以外の環境では、AI エージェントを接続し、カートを表示するように依頼し、ストアフロントに送信されたときにログインします。 担当者が買い物かごを返品したことを確認します。

メタデータには、トークン、失効、イントロスペクションエンドポイント、署名キー（JWKS）、サポートされているクライアント認証方法（`client_secret_basic`、`client_secret_post`）が一覧表示されます。

## 次のステップ {#next-step}

[買い物客MCP サーバーへの接続](connect.md)
