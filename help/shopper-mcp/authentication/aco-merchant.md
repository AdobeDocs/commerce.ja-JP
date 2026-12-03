---
title: Adobe Commerce Optimizerの買い物客認証の設定
description: OAuth 2.0認証サーバーとクライアントをMCP レジストリに登録し、サインイン結果をMCP認証サーバーに転送し、カスタムツールで[!DNL Adobe Commerce Optimizer]に買い物客のサインインを求めるようにします。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# [!DNL Adobe Commerce Optimizer]の買い物客認証を設定

買い物客の認証により、AI エージェントはサインインした買い物客の代わりにカスタムツールを呼び出すことができます。 [!DNL Adobe Commerce Optimizer]で、買い物客は&#x200B;**自分の**&#x200B;のOAuth 2.0認証サーバーにサインインします。

- Adobeは買い物客のパスワードを見ることはありません。
- Adobeは、買い物客のトークンを取得、暗号化、保存、更新します。 エージェントは買い物客トークンを決して受け取りません。 サインインリンクのみを受け取ります。
- カスタムツールは、買い物客のアクセストークンを`X-Tool-Authorization` ヘッダーで受け取り、APIに対する他のリクエストと同様に検証します。

このページはマーチャント向けです。 エージェントビルダーは[買い物客の認証用にAI エージェントを設定します](aco-agent.md)。

## コンポーネント {#components}

| コンポーネント | 所有者 | 役割 |
| --- | --- | --- |
| 買い物客MCP サーバー | Adobe | エージェントが呼び出す`/mcp` エンドポイント。 エージェントを認証し、カスタムツールを呼び出し、MCP認証サーバーに買い物客トークンを要求します。 |
| MCP レジストリ | Adobe | OAuth 2.0 サーバーとクライアントの登録、カスタムツールのランタイム、エージェントの登録を保存します。 GraphQL APIを呼び出します。 |
| MCP認証サーバー | Adobe | PKCEを使用して、OAuth 2.0認証コードフローを認証サーバーに対して実行し、買い物客のトークンを保存、暗号化、更新して、エージェントに通知します。 |
| OAuth 2.0認証サーバー | 加盟店 | 買い物客に署名し、MCP認証サーバーにトークンを発行します。 |
| リダイレクト ページ （`redirect_uri`） | 加盟店 | サインイン後に認証コードと状態を受け取り、MCP認証サーバーに転送し、買い物客に結果を伝えます。 |
| AI エージェント | エージェントビルダー | 買い物客のMCP サーバーを呼び出し、買い物客にサインインを送信し、通知を受信して再試行します。 |

## 仕組み {#how-it-works}

1. エージェントは、エージェントの資格情報と買い物客のセッション ID （`X-Session-Id`）を使用して、`/mcp`上のカスタムツールの1つを呼び出します。
1. 買い物客MCP Serverは、カスタムツールのランタイムを呼び出します。 呼び出しには買い物客トークンが含まれていないため、ランタイムはHTTP `401`に応答します。
1. 買い物客MCP サーバーは、MCP認証サーバーに、このテナント、エージェント、セッションのトークンを要求します。 まだ存在しないため、ツールはサインインリンク （`authorizationUrl`）を含む`auth_required`を返します。
1. エージェントは、買い物客へのリンクを表示します。買い物客は、認証サーバーにサインインして同意します。
1. 認証サーバーは、買い物客を`redirect_uri`にリダイレクトします。 バックエンドは、MCP Auth Serverのコールバックに変更せずにクエリ文字列を転送します。
1. MCP認証サーバーは、トークン エンドポイントでコードを交換し、トークンを保存し、エージェントのWebhook （`AUTHORIZED`）に通知します。
1. エージェントは、同じ`X-Session-Id`で同じツール呼び出しを再試行します。 買い物客のMCP サーバーが`X-Tool-Authorization: Bearer <shopper-access-token>`を使用してランタイムを再度呼び出します。 ランタイムはトークンを検証し、結果を返します。

同じセッション IDを持つ後の呼び出しは、トークンを再利用します。 サーバーが更新トークンを発行すると、MCP認証サーバーはアクセストークンを自動的に更新するため、買い物客は再ログインする必要がありません。

>[!NOTE]
>
>買い物客トークンは、1つのテナント、1つのエージェント、1つの買い物客セッションにバインドされます。

## 始める前に {#before-you-begin}

- お客様の[!DNL Adobe Commerce Optimizer] インスタンスはShopper MCP Serverにオンボーディングされます。 [早期アクセス &#x200B;](../early-access.md)を参照してください。
- PKCE （`S256`）および機密クライアント （HTTP Basic クライアント認証）での認証コード付与をサポートする買い物客用のOAuth 2.0認証サーバーがあります。
- リダイレクトページをホストできるパブリック HTTPS web サイトがあります。
- カスタムツールのランタイムがデプロイされています。 [&#x200B; カスタムツールサーバーの作成](../custom-tools/create-server.md)を参照してください。
- IMS サービストークンを取得するためにAdobeが提供するOAuth サーバー間の資格情報があります。 このトークンをMCP レジストリとMCP Auth Server コールバックに送信します。

### 必要な情報 {#required-information}

| Information | 説明 | 例 |
| --- | --- | --- |
| テナント ID | エージェントが`X-Environment-Id`に送信する[!DNL Adobe Commerce Optimizer] インスタンスのインスタンス ID。 すべての登録で同じ値を使用します。 | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| ビューID | [!DNL Adobe Commerce Optimizer] ビュー識別子（`X-View-Id`）。 | `<your-view-id>` |
| ストアフロント URL | ストアフロント （`websiteUrl`）のパブリック HTTPS URL。 | `https://www.example.com` |
| 認証エンドポイント | 顧客がログインするHTTPS URL。 | `https://login.example.com/oauth2/authorize` |
| トークン エンドポイント | インターネットから到達可能なトークンを発行するHTTPS URL。 | `https://login.example.com/oauth2/token` |
| クライアント IDとクライアント秘密鍵 | Shopper MCP Serverの認証サーバーで作成した機密性の高いクライアント。 | `smcp-client` |
| リダイレクト URI | ログイン後に買い物客を受け取るサイト上のページ。 [手順6](#redirect-page)を参照してください。 | `https://www.example.com/oauth/smcp-callback` |
| スコープ （オプション） | カスタムツールに必要なOAuth 2.0のスコープ。 | `openid orders:read` |
| ランタイム URL | カスタムツールのランタイムの[!DNL Adobe I/O Runtime]のMCP エンドポイント。 [手順2](#custom-tools)を参照してください。 | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| IMS サービス資格情報 | MCP レジストリとMCP Auth Server コールバックを呼び出すOAuth サーバー間の資格情報。 | Adobe提供 |

### 環境別のエンドポイント {#endpoints}

| サービス | 本番 | サンドボックス |
| --- | --- | --- |
| 買い物客MCP サーバー（エージェント） | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| MCP Registry GraphQL API | EU: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP Auth Server コールバック | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>サンドボックス環境で開始します。 登録は環境ごとに行います。 本番稼動時に、これらのルールを繰り返します。

## 手順1:IMS サービストークンの取得 {#ims-token}

Adobeが[!DNL Adobe Developer Console]で提供するOAuth サーバー間の資格情報を含むトークンをリクエストします。

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

すべてのMCP Registry リクエストをGraphQL `POST`として、`Authorization: Bearer` ヘッダーにトークンを含めて、お使いの環境のレジストリに送信します。 アクセスを確認するには、次を実行します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

[手順3](#register-server)で認証サーバーを登録するまで、応答は`null`を返します。 シークレットをインラインではなくGraphQL変数として渡します。

## 手順2：カスタムツールの登録 {#custom-tools}

[!DNL Adobe Commerce Optimizer]で買い物客のログインを要求できるのは、カスタムツールのみです。 最初にカスタムツールランタイムのMCP エンドポイントを登録します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

このレジストリは、指定したURLを正確に使用し、`/mcp`を追加しません。 ツールの変更をデプロイしたら、`refreshCustomTools(tenantId: "<tenant-id>")`に電話してください。

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## 手順3:OAuth 2.0認証サーバーの準備 {#prepare-server}

Shopper MCP Server用の&#x200B;**機密クライアント**&#x200B;を認証サーバーに作成し、次の要件を確認します。

| 要件 | 詳細 |
| --- | --- |
| 認証エンドポイント | PKCE `S256`で`response_type=code`をサポートする絶対`https://` URL。 MCP認証サーバーが追加するパラメーター（`response_type`、`client_id`、`redirect_uri`、`state`、`code_challenge`、`code_challenge_method`、`scope`）をまだ含めず、フラグメント（`#`）を含めることはできません。 |
| リダイレクト URI | リダイレクトページ （[&#x200B; ステップ 6](#redirect-page)）は、[&#x200B; ステップ 5](#register-client)で登録した通りです。 |
| トークン エンドポイント | パブリック ホストの絶対`https://` URL。 プライベート、ループバック、リンクローカル、またはその他の予約済みアドレスに解決するホストは拒否されます。 `grant_type=authorization_code` （`code`、`redirect_uri`、`code_verifier`）および`grant_type=refresh_token`のフォーム本文でHTTP Basic クライアント認証（`client_secret_basic`）を受け入れます。 5秒以内の回答。 |
| トークン応答 | 空でない`access_token`と`token_type` `Bearer`が含まれています。 トークンは有効期限が5分前に更新されるため、`expires_in`は5分以上である必要があります。 `expires_in`がなければ、30分と見なされます。 `refresh_token`はオプションですが、お勧めします。このオプションを使用しない場合、アクセストークンの有効期限が切れたときに買い物客が再度ログインします。 `scope`はオプションで、存在する場合はスペース区切りの文字列にする必要があります。 付与されたスコープは、そのスコープから読み取られるか、またはアクセストークン （JWT）の`scope`要求から読み取られます。 サーバーが許可するスコープ数が要求された数より少ない場合でも、許可されたスコープでのみサインインが成功します。 |
| スコープ （オプション） | `scopes_supported`を含む`https://<storefront-host>/.well-known/oauth-authorization-server`に認証サーバーのメタデータ （RFC 8414）を公開します。 スコープを登録すると、レジストリが読み取られます（[手順5](#register-client)）。 認証サーバーがストアフロントとは異なるドメインで実行されている場合は、ストアフロント CDNから認証サーバーに`/.well-known/oauth-authorization-server`をルーティングします。 |

## 手順4:OAuth 2.0認証サーバーの登録 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| フィールド | 必須 | メモ |
| --- | --- | --- |
| `tenantId` | はい | テナント ID （`X-Environment-Id`）。 |
| `authorizationEndpoint` | はい | 絶対`https://` URL。 [手順3](#prepare-server)を参照してください。 |
| `tokenEndpoint` | はい | パブリック ホストの絶対`https://` URL。 [手順3](#prepare-server)を参照してください。 |
| `type` | `storefronts`様と | `ACO` |
| `storefronts` | スコープを使用する場合 | [!DNL Adobe Commerce Optimizer] ビューごとに1つのエントリ。 各エントリには`viewId`が必要です。 すべてのURLは絶対`https://` URLです。 `websiteUrl`を持つ最初のストアフロントは、スコープのメタデータの読み取りに使用されます。 |
| `customerAccountType` | いいえ | `GLOBAL`または`WEBSITE`：顧客アカウントの共有方法。 |

>[!CAUTION]
>
>同じテナントに再度登録すると、`createdAt`を除くすべてのフィールドが置き換えられます。 除外したフィールドはクリアされるので、常に完全な登録を送信します。

## 手順5:OAuth 2.0 クライアントの登録 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri`は&#x200B;**あなたの** リダイレクトページ （[&#x200B; ステップ 6](#redirect-page)）です。Adobe URLではありません。 認証サーバー上のクライアントに設定されたリダイレクト URIと一致する必要があります。
- クライアントの秘密鍵は保存される前に暗号化され、返されたりログに記録されたりすることはありません。
- `scopes`はオプションです。 各スコープは、スペース、`"`および`\`を除き、1 ～ 256の印刷可能なASCII文字です。 最大50個の異なるスコープを登録できます。 重複は削除され、スコープでは大文字と小文字が区別されます。 ストアフロント `websiteUrl`でサーバーを最初に登録（[&#x200B; ステップ 4](#register-server)）：すべてのスコープを`https://<websiteUrl-host>/.well-known/oauth-authorization-server`の`scopes_supported`に一覧表示する必要があります。このスコープは、5秒のタイムアウトで読み取られ、次のリダイレクトは行われません。
- スコープはクライアント IDごとに固定されます。 変更するには、認証サーバーに新しいクライアントを作成し、そのクライアント IDと秘密鍵を登録します。

### レジストリエラー {#registry-errors}

| コード | 意味 | 今後の施策 |
| --- | --- | --- |
| `BAD_REQUEST` | フィールドが見つからないか、無効です。例えば、`https` URL、無効なスコープ、サポートされていないスコープなどです。 メッセージはフィールドに名前を付けます。秘密鍵は決してありません。 | フィールドを修正し、もう一度リクエストを送信します。 何も保存されませんでした。 |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later`、または別のサーバーエラー。 | 後で再試行してください。 再試行しても安全です。 |

## 手順6：リダイレクトページのホスト {#redirect-page}

ログイン後、認証サーバーは買い物客のブラウザーを`code`と`state`、または`error`と`state`で`redirect_uri`にリダイレクトします。 **お使いのサーバー**&#x200B;で、ページは次の必要があります。

1. クエリ文字列&#x200B;**unchanged**&#x200B;を`Authorization: Bearer <ims-service-token>`を含むMCP Auth Server コールバック `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`に転送します。
1. ブラウザー（`302`）を、URLが&#x200B;**no** `code`または`state`の結果ページにリダイレクトし、結果に基づくメッセージを表示します。 買い物客の[&#x200B; メッセージ &#x200B;](#shopper-messages)を参照してください。 買い物客が結果ページを更新しても、コールバックは再送信されません。

リダイレクトハンドラーの例（Node.jsおよびExpress）:

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### コールバック応答 {#callback-responses}

| 状況 | HTTP | 応答 | テクノロジーの意味 |
| --- | --- | --- | --- |
| ログインしました | `200` | `{"status":"AUTHORIZED"}` | トークンが保存され、エージェントに通知されます。 |
| 買い物客または認証サーバーがリクエストを拒否しました | `200` | `{"status":"DENIED","error":"access_denied"}` （例） | 何も保存されず、エージェントに通知されます。 `error`は、サーバーが返したOAuth 2.0 エラーコードです。 コードが標準のOAuth 2.0 エラーではない場合は省略されます。 |
| サーバーが付与するスコープは要求された範囲より少なくなります | `200` | `{"status":"AUTHORIZED"}` | トークンは、許可されたスコープでのみ保存され、エージェントに通知されます。 カスタムツールは、スコープが不足している必要がある呼び出しを処理します（[&#x200B; ステップ 7](#custom-tool-responses)）。 サーバーがこのクライアントに付与するスコープを確認します。 |
| `code`または`error`が見つからないか、繰り返されているか、追加されています | `400` | `invalid_request` | 元のクエリ文字列を変更せずに転送します。 |
| 不明、期限切れ、または使用済みの状態 | `400` | `invalid_state` | サインインリンクは10分間有効で、1回使用できます。 新しいログインを開始します。 |
| トークンエンドポイントがコードを拒否しました | `400` | `invalid_grant` | 新しいログインを開始します。 |
| クライアントの設定が正しくない | `502` | `server_error` | 登録または認証サーバーを修正してから、新しいサインインを開始します。 「[&#x200B; トラブルシューティング &#x200B;](#troubleshooting)」を参照してください。 |
| 依存関係を使用できません | `503` | `temporarily_unavailable` | 新しいログインを開始します。 再試行で`invalid_state`が返された場合、その試行は既に使用されています。 |

エラー応答（`4xx`および`5xx`）はJSON、`{"error": "<code>", "error_description": "..."}`です。 テーブルに`error` コードが表示されます。

### 買い物客へのメッセージ {#shopper-messages}

買い物客に結果ごとにメッセージを表示：

| 結果 | コールバック応答 | 推奨メッセージ |
| --- | --- | --- |
| ログインしました | `"status": "AUTHORIZED"` | ログインしています。 会話に戻ることができます。 |
| 辞退 | `"status": "DENIED"` | アクセスが拒否されました。 会話からもう一度試すことができます。 |
| リンクは期限切れか既に使用されています | `"error": "invalid_state"` | このリンクは有効期限が切れているか、既に使用されています。 会話から新しい会話をリクエストします。 |
| その他のエラーまたは応答なし | その他のエラー、またはタイムアウト | ログインを完了できませんでした。 会話からもう一度試してください。 |

## 手順7：カスタムツールで買い物客のログインを求める {#custom-tool-responses}

買い物客MCP サーバーからの各リクエストに次のように回答します。

| リクエスト | 次で応答する |
| --- | --- |
| `initialize`, `tools/list` | 通常の応答。 ここで`401`に対して回答しない買い物客：`initialize`の`401`は、買い物客MCP サーバーのサービス資格情報が拒否されたことを意味します。 |
| `tools/call`は、買い物客が必要なツール用です。`X-Tool-Authorization`は使用せず、トークンが無効であるか、有効期限が切れています | HTTP ステータス `401`。 買い物客MCP サーバーは、買い物客のログインを開始します。 |
| `tools/call` with `X-Tool-Authorization: Bearer <shopper-access-token>` | 認証サーバー（署名またはイントロスペクション、有効期限、オーディエンス、およびスコープ）に対してトークンを検証し、そのトークンから買い物客を特定し、結果を返します。 |
| ツールに必要なスコープのない有効なトークンを持つ`tools/call` | 不足している権限を説明する通常のツール結果。 再度ログインすると同じスコープが付与されるので、`401`に回答しないでください。 |
| 買い物客を必要としないツールの`tools/call` | 正常な結果です。 |

>[!IMPORTANT]
>
>ツールの引数ではなく、検証されたトークンからのみ買い物客を識別します。 ランタイムが引き続きトークンを使用して再試行で`401`と回答した場合、エージェントは新しいサインインリンクではなく`auth_unavailable`を受信します。

## 手順8：設定の確認 {#verify}

1. サーバー登録をクエリし、エンドポイントとストアフロントを確認します。

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. スコープを使用する場合は、`https://<storefront-host>/.well-known/oauth-authorization-server`がスコープを一覧表示していることを確認してください。

1. エージェントビルダーを使用して、サンドボックスでエンドツーエンドのテストを実行します。

   1. 新しい`X-Session-Id`を持つ買い物客を必要とするカスタムツールを呼び出します。 `auth_required`を期待します。
   1. ブラウザーで`authorizationUrl`を開き、テストショッパーでログインします。
   1. リダイレクトページに成功メッセージが表示され、コールバックが`AUTHORIZED`を返したことを確認します。
   1. エージェントのWebhookが同じ`state`で`{"status": "AUTHORIZED"}`を受信することを確認します。
   1. 同じ`X-Session-Id`でツール呼び出しを再試行してください。 買い物客のデータを活用。
   1. 同じ`X-Session-Id`で後でもう一度ツールを呼び出します。 新しいログインは必要ありません。

   ランタイムは再試行時にのみ`X-Tool-Authorization`を受け取り、エージェントは買い物客トークンを見ることはありません。

## 登録を維持 {#maintain}

| タスク | 方法 |
| --- | --- |
| クライアントシークレットのローテーション（年に1回推奨） | &#x200B;1. 認証サーバー上のクライアントに新しいシークレットを追加し、古いシークレットを保持します。<br>2。 このテーブルの後に示すように、`rotateOAuth2ClientSecret`を呼び出します。 前の秘密鍵は、7日間フォールバックとして使用されます。<br>3. その7日以内に認証サーバーから古い秘密鍵を削除します。 |
| 範囲の変更 | 認証サーバーで新しいクライアントを作成し、そのクライアント IDと秘密鍵を登録します（[手順5](#register-client)）。 古いクライアントに発行されたトークンは、有効期限が切れるまで機能し続けます。 |
| エンドポイントまたはストアフロントの更新 | 入力完了後に再度登録します（[手順4](#register-server)）。 |
| 買い物客認証の削除 | この表の後に示すように、削除の変更を呼び出します。 |

クライアントシークレットを回転します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

買い物客の認証とカスタムツールの登録を削除します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## 制限とタイムアウト {#limits}

| 項目 | 値 |
| --- | --- |
| サインインリンク （`state`） | 10分間有効です。 1回使用できます。 |
| アクセストークンの更新 | 有効期限の5分前です。 `expires_in`なしで30分と仮定されます。 |
| 更新トークンの保持 | 最後に保管されてから365日後。 |
| トークン エンドポイント | 1 リクエストあたり5秒。 パブリックホストに存在する必要があります。 |
| ローテーション後のクライアントシークレット | 以前の秘密鍵は7日間フォールバックとして保持されます。 |
| 範囲 | 最大50個の異なるスコープ、各1 ～ 256文字。 |
| カスタムツールの発見 | 15秒、応答あたり4 MB、合計8 MB、および1000 ツール。 |

## トラブルシューティング {#troubleshooting}

| 問題 | Solution |
| --- | --- |
| スコープの登録が`BAD_REQUEST`で失敗します。 | `websiteUrl`を持つストアフロントを使用して、サーバーを最初に登録します。 `https://<websiteUrl-host>/.well-known/oauth-authorization-server`は、リダイレクトなしで5秒以内に回答し、`scopes_supported`のすべての範囲を一覧表示する必要があります。 同じクライアント IDを異なるスコープで登録することは拒否されます。 新しいクライアントを使う： |
| コールバックは`502` `server_error`を返します。 | クライアント登録または認証サーバーが正しく設定されていません。 クライアント IDとシークレットが認証サーバーと一致し、トークンエンドポイントがパブリックであり、`access_token`、`token_type`、`Bearer`、および5分を超える`expires_in`と回答していることを確認してください。 |
| エージェントは、サインインリンクの代わりに`auth_unavailable`を取得します。 | 認証サーバー（[&#x200B; ステップ 4](#register-server)）とクライアント（[&#x200B; ステップ 5](#register-client)）の両方がこのテナントに登録されていること、および認証エンドポイントにフラグメント （`#`）がなく、`client_id`や`scope`などのOAuth 2.0 パラメーターがまだ含まれていないことを確認してください。 また、ランタイムが再試行時に買い物客トークンを受け入れることを確認します。 |
| コールバックは`invalid_state`を返します。 | リンクが期限切れになっているか（10分）、すでに使用されているか、リクエストが2回転送されています。 担当者がツールに再度電話して、新しいリンクを取得します。 |

### FAQ {#faq}

**買い物客のパスワードまたはトークンを見たことがありますか？**

いいえ。 買い物客は認証サーバーでログインします。 Adobeは、トークンを暗号化して保存し、カスタムツールにのみ送信します。

**買い物客のログインを求めるツールはどれですか？**

`tools/call`のHTTP `401`に回答するカスタムツールのみ。 [手順7](#custom-tool-responses)を参照してください。

**更新トークンが必要ですか？**

いいえ。アクセストークンの有効期限が切れるたびに、顧客はログインし直します。

**トークンエンドポイントをプライベートネットワークに接続できますか？**

いいえ。 パブリック アドレスにのみ解決し、`https://`を使用して、インターネットからアクセスできるようにする必要があります。

## 次のステップ {#next-step}

テナント ID、ビューID、および買い物客MCP サーバーエンドポイントを、[買い物客の認証用にAI エージェントを設定する](aco-agent.md)に従うエージェントビルダーと共有します。
