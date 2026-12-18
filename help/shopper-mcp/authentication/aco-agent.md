---
title: Adobe Commerce Optimizerでの買い物客認証用AI エージェントの設定
description: MCP レジストリを使用してAI エージェントをオンボーディングし、エージェントの資格情報と買い物客のセッションを買い物客MCP サーバーに送信し、サインイン要求を処理し、Webhook通知を受信し、[!DNL Adobe Commerce Optimizer]人のマーチャントに対するツール呼び出しを再試行します。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# 買い物客の認証用にAI エージェントを設定する

このガイドを使用して、買い物客のMCP サーバーを[!DNL Adobe Commerce Optimizer] マーチャントに呼び出すAI エージェントに買い物客のログインを追加します。 エージェントをオンボーディングし、その資格情報と買い物客セッション IDをリクエストに含める方法について説明します。 このガイドでは、サインイン要求の処理方法、通知の受信方法、再試行呼び出しの処理方法についても説明します

フローの仕組みとマーチャントの設定については、[仕組み](aco-merchant.md#how-it-works)を参照してください。

## 始める前に {#before-you-begin}

- MCP Registry APIのIMS サービストークンを取得するためにAdobeが提供するOAuth サーバー間の資格情報があります。 [IMS サービストークンの取得](aco-merchant.md#ims-token)を参照してください。
- Webhook通知を受信できるパブリック HTTPS エンドポイントがあります。
- シークレット マネージャーなどのシークレット（エージェント API キー）を保存する場所があります。
- マーチャントには、テナント ID （`X-Environment-Id`）とビューID （`X-View-Id`）があります。

Shopper MCP ServerとMCP Registry URLについては、[地域と環境によるエンドポイント &#x200B;](../connect.md#get-endpoint)と[&#x200B; エンドポイントの取得](../connect.md#endpoints)を参照してください。

## 手順1：担当者の登録 {#register-agent}

MCP Registryの`onboardAgent`にWebhook URLを呼び出します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl`は、公開ホスト上の絶対`https://` URLで、最大2048文字です。 [手順4](#webhook)を参照してください。
- 応答には、`agentId`と`apiKey` （64小文字の16進文字）が含まれています。 キーは必ず返された通りに送信してください。
- 代理店登録は、1つの加盟店に関連付けられていません。 [!DNL Adobe Commerce Optimizer] テナントごとに同じ資格情報を使用します。

>[!WARNING]
>
>API キーは1回だけ表示されます。 シークレットマネージャーに保存します。 ソースコントロール、URL、ログには絶対に入れないでください。

## 手順2：エージェントの資格情報と買い物客セッションの送信 {#headers}

買い物客のMCP サーバーへの呼び出しごとに、次のヘッダーを送信します。

| ヘッダー | 必須 | 値 |
| --- | --- | --- |
| `X-Agent-ID` | 常に | あなたの`agentId`。 |
| `X-Agent-Key` | 常に | 登録時に正確に返された`apiKey`です。 |
| `X-Environment-Id` | 常に | 加盟店のテナント ID。 |
| `X-View-Id` | 常に | 加盟店の[!DNL Adobe Commerce Optimizer] ビューID。 呼び出しを[!DNL Adobe Commerce Optimizer]としてルーティングするために必要です。 |
| `X-Session-Id` | ツールに買い物客が必要な場合 | 買い物客の会話のID: `A-Z`、`a-z`、`0-9`、`.`、`_`、および`-`から少なくとも32文字。 メッセージを送信する必要があります。 |
| `X-Mcp-Registry` | 常に | `true`. その後、買い物客のMCP サーバーは、MCP レジストリから加盟店の登録を読み取ります。 このヘッダーがなければ、マーチャントのカスタムツールは読み込まれず、買い物客のログインは使用できません。 |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- 安全なランダムジェネレーターでセッション IDを生成します（例：`python3 -c "import secrets; print(secrets.token_urlsafe(32))"` （43文字）。
- セッション IDをセッション Cookieのように扱います。推測の余地がなく、URLやログに記録されず、買い物客の間で共有されることはありません。
- セッション IDはエージェントに属しています。 別のエージェントが同じセッション IDを送信すると、別のセッションと独自のサインインが取得されます。
- 同じセッション IDを再利用して、買い物客のログインを再利用します。 アクセストークンが有効期限から5分以内に入ると、次の呼び出しによって更新されるか、使用可能な更新トークンがない場合は再びサインインするように顧客に求められます。 新しいセッション IDを使用して、買い物客がサインアウトしたり、別の買い物客がエージェントを使用したりする場合などに最初からやり直します。
- エージェントの資格情報が見つからないか、誤って`{"error": "unauthorized", "message": "Invalid agent credentials."}`のHTTP `401`が返されます。

## 手順3：サインイン要求の処理 {#sign-in-requests}

サインインしている買い物客なしでツールを実行できない場合、ツールの結果は`isError: true`になり、そのテキストコンテンツはJSON オブジェクトになります。

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | いつ | 今後の施策 |
| --- | --- | --- |
| `auth_required` | 買い物客はまだログインしていないか、再度ログインする必要があります。 | 買い物客に`authorizationUrl`を表示します。 10分後、`expiresAt`に有効期限が切れます。 この会話の`state`を記憶し、Webhookを待ちます（[&#x200B; ステップ 4](#webhook)）。 |
| `session_id_required` | `X-Session-Id`がないか、形式が正しくありません。 | 有効な`X-Session-Id`を送信して、再試行してください。 |
| `auth_unavailable` | ログインが一時的に利用できないか、マーチャントのランタイムが買い物客のトークンを拒否しました。 | 後で再試行してください。 それでもエラーが解決しない場合は、加盟店にお問い合わせください。 |

>[!NOTE]
>
>買い物客のトークンを自分で渡さないでください。 ツールは`auth_token`引数を受け入れず、送信した`Authorization` ヘッダーは[!DNL Adobe Commerce]またはカスタムツールに転送されません。

## ステップ 4:Webhook通知の受信 {#webhook}

ログインが完了すると、MCP Auth Serverは次の情報を送信します。

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | いつ | `error` |
| --- | --- | --- |
| `AUTHORIZED` | 買い物客がログインし、トークンが保存されます。 | 不在 |
| `DENIED` | 買い物客または加盟店の認証サーバーがリクエストを拒否しました。 | OAuth 2.0 エラーコード （例：`access_denied`または`invalid_scope`）。 認証サーバーが非標準コードを返したときに欠席しました。 |
| `FAILED` | ログインを完了できませんでした。 | `invalid_grant`、`temporarily_unavailable`または`server_error` |

- 任意の`2xx`を5秒以内に回答してください。 `5xx`件の応答、タイムアウト、接続エラーが再試行され、合計3回の試行と0.5秒からの指数関数的なバックオフが発生しました。 `3xx`と`4xx`の応答は再試行されず、リダイレクトはフォローされません。
- 配信はベストエフォートです。 通知が届かない場合は、買い物客に完了したことを伝え、再試行します。
- `tenantId`と`state`を使用して会話を検索します。

>[!IMPORTANT]
>
>通知は署名されておらず、トークンやセッション IDが含まれていません。 ログインの証明ではなく、再試行のシグナルとして扱います。

## 手順5：ツール呼び出しを再試行する {#retry}

| 通知 | 次のステップ |
| --- | --- |
| `AUTHORIZED` | 同じ`X-Session-Id`とヘッダーで同じツール呼び出しを再試行してください。 買い物客MCP サーバーは、買い物客のトークンをカスタムツールに渡します。 |
| `DENIED` | `error`を確認してください。 `access_denied`またはエラーがない場合は、サインインがキャンセルされたことを顧客に伝えます。 ツールを再度呼び出すと、新しいログインが開始されます。 `temporarily_unavailable`については、後でもう一度お試しください。 `invalid_scope`、`unauthorized_client`、`server_error`など、その他のコードの場合、マーチャントは最初に設定を修正する必要があります。 ループ内で再試行しないでください。 |
| `FAILED` | `invalid_grant`または`temporarily_unavailable`の場合、ツールを再度呼び出して、新しいサインインを開始します。 `server_error`の場合、マーチャントは最初に設定を修正する必要があります。 |

## エージェント資格情報の管理 {#manage}

API キーを回転します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

新しいキーは1回だけ表示されます。 前のキーは、キャッシュされた検証の有効期限が切れるまで、最大2分（120秒）まで機能し続けます。

エージェントを削除します。

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## トラブルシューティング {#troubleshooting}

| 問題 | Solution |
| --- | --- |
| エージェントはHTTP `401` `Invalid agent credentials.`を取得します | `X-Agent-ID`と`X-Agent-Key`の両方を確認し、キーが回転しておらず、エージェントが削除されていないことを確認します。 |
| `onboardAgent`または`rotateAgentApiKey`が`Agent key generation is temporarily unavailable`で失敗しました。 | エージェントまたはキーが作成または変更されませんでした。 後で呼び出しを再試行してください。 |
| 販売者のカスタムツールが`tools/list`にありません。 | `X-Mcp-Registry: true`を送信します。 カスタムツールは、MCP レジストリからのみ読み込まれます。 |
| エージェントは、サインインリンクの代わりに`auth_unavailable`を取得します。 | `X-Mcp-Registry: true`が送信されていることを確認してください。 この操作を行うと、マーチャントの登録またはランタイムが誤って設定されます。 [加盟店のトラブルシューティング &#x200B;](aco-merchant.md#troubleshooting)を参照してください。 |
| Webhookが届きません。 | Webhook URLがパブリック `https://` URLであり、5秒以内に`2xx`に回答し、リダイレクトしないことを確認してください。 配信は最善の努力です。それでもツール呼び出しを再試行してください。 |

## 制限 {#limits}

| 項目 | 値 |
| --- | --- |
| サインインリンク （`state`） | 10分間有効です。 1回使用できます。 |
| `X-Session-Id` | `A-Z`、`a-z`、`0-9`、`.`、`_`および`-`の少なくとも32文字。 |
| Webhook | 3回の試行、各5秒、0.5秒からの指数的なバックオフ |
| Webhook URL | `https://`、公開ホスト、最大2048文字。 |

## 次のステップ {#next-step}

[買い物客MCP サーバー](../connect.md)に接続し、加盟店のカスタムツールが`tools/list`に表示されていることを確認します。
