---
title: カスタムツールの定義
description: ツールスキーマ、認証フラグ、サンプルツール、ガイドラインなど、Shopper MCP Server カスタムツールサーバーのカスタムツールを定義します。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# カスタムツールの定義

スキーマとハンドラーを使用して`actions/mcp-tool/tools.js`の各カスタムツールを定義し、`TOOLS`配列に追加します。 開始する前に、[&#x200B; カスタムツールサーバー](create-server.md)を作成してください。

## ツール定義フィールド {#fields}

| フィールド | タイプ | 必須 | 説明 |
| --- | --- | --- | --- |
| `name` | 文字列 | はい | `tools/call`が使用する名前。 |
| `title`, `description` | 文字列 | いいえ | AI モデルとクライアントに表示されます。 わかりやすい説明は、モデルがツールを選択するのに役立ちます。 |
| `inputSchema` | Zod Raw シェイプ | いいえ | ツール引数。 SDKはそれらを検証し、スキーマをJSON スキーマとして公開します。 |
| `annotations` | オブジェクト | いいえ | `readOnlyHint`などの標準MCP ヒント。 |
| `authenticated` | ブーリアン | いいえ（デフォルトは`false`） | `true`の場合、ハンドラーは呼び出し元の`{ token, clientId, scopes }`を`auth`として受信します。 [認証されたフラグ &#x200B;](#authenticated)を参照してください。 |
| `handler` | 関数 | はい | `({ args, auth, logger }) => CallToolResult` |

## 例：カスタムバックエンドの呼び出し {#example}

次のツールは、製品SKUのカスタムビジネス属性を検索します。 バックエンド呼び出しを独自のロジックに置き換えます。

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

ツールを`TOOLS`に追加すると、`tools/list`は次の形式で公開します。

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## 認証されたフラグ {#authenticated}

`authenticated` フィールドは、ハンドラーが呼び出し元の認証コンテキストを受信するかどうかを制御します。

- `authenticated`が`true`の場合、カスタムツールサーバーは呼び出し元の`{ token, clientId, scopes }`を`auth`としてハンドラーに渡します。
- `authenticated`が`false`または省略された場合、ハンドラーは認証コンテキストを受け取りません。
- サーバーは、定義を読み込むときに、ブール値以外の値を拒否します。

カスタムツールサーバーは、値`true`または`false`を持つ`tools/list`のフラグを常に`_meta.authenticated`として公開します。 これにより、買い物客のMCP サーバーに、どのツールが呼び出し元の認証ヘッダーを転送する必要があるかを伝えます。 MCP SDKはカスタムデータ用に`_meta`を予約しているため、`client.listTools()`などのSDK クライアントがフィールドを保持します。

>[!IMPORTANT]
>
>ツールの`authenticated` フラグを`false`に設定すると、そのハンドラーは呼び出し元の認証コンテキストを受信しません。 ツールは公開されません。すべてのMCP POST リクエストには、引き続きIMS認証が必要です。

## ツール例 {#example-tools}

生成された`tools.js` ファイルには、モデルとスモークテストのターゲットとして使用できる2つの例が含まれています。

| ツール | `authenticated` | 説明 |
| --- | --- | --- |
| `currentDate` | `false` | ランタイムクロックの現在の日時を返します。オプションで、`Europe/Bucharest`などのIANA タイムゾーン用にフォーマットされます。 デフォルトのタイムゾーンはUTCです。 |
| `whoAmI` | `true` | 呼び出し元のIMS クライアント ID、ユーザーID、トークンタイプ、有効期限を返します。 トークン自体は返されません。 例が有効な場合に含まれます。 |

## ガイドライン {#guidelines}

- `auth.token`を別のAPIに転送するツールなど、呼び出し元のIDを必要とするツールに対してのみ`authenticated: true`を設定します。
- `auth.token`をログに記録しない、または返さない。
- ハンドラーでRuntime-side シークレットを使用するには、`app.config.yaml`でアクション入力として追加し、アクションパラメーターから読み取ります。

## 別のアクションを保護 {#protect-action}

同じIMS保護をプロジェクト内の別のアクションに適用するには、そのハンドラーをミドルウェアチェーンでラップします。

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## テストと再デプロイ {#redeploy}

1. 生成されたテストをモデルとして使用して、`test/`でツールの単体テストを追加します。
1. `npm test`と`npm run lint`を実行します。
1. `aio app deploy`を実行します。
1. サーバーが既に登録されている場合は、[登録を更新して](register.md#manage)Shopper MCP Serverが変更されたツール定義を取得します。

## 次のステップ {#next-step}

[カスタムツールの登録](register.md)
