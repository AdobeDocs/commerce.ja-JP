---
title: カスタムツールサーバーの作成
description: '[!DNL Adobe App Builder] テンプレートを使用して、Shopper MCP Server カスタムツール用のIMS認証MCP サーバーを生成、設定、テスト、デプロイします。'
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# カスタムツールサーバーの作成

カスタムツールは、ニーズが[&#x200B; デフォルトツール &#x200B;](../tools-reference.md)を超える場合に、Shopper MCP Serverにビジネス固有の機能を追加します。 [!DNL Adobe App Builder]上の独自のMCP サーバーでそれらを構築し、[!DNL Adobe I/O Runtime]にデプロイしてから[登録](register.md)すると、Shopper MCP Serverは独自のツールと一緒に自分のツールを一覧表示します。

このページでは、[!DNL Adobe App Builder] テンプレートからのサーバーの生成、認証の設定、およびサンプル ツールを使用したサーバーのデプロイについて説明します。 独自のツールを追加するには、[&#x200B; カスタムツールの定義](define-tools.md)を参照してください。

カスタムツールのサポートは、クラウドインフラストラクチャおよびオンプレミス上の[!DNL Adobe Commerce]と[!DNL Adobe Commerce as a Cloud Service]の[早期アクセス &#x200B;](../early-access.md)にあります。 [!DNL Adobe Commerce Optimizer]のサポートが予定されています。

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## テンプレートの機能 {#template}

テンプレートは、[!DNL Adobe App Builder] テンプレート カタログで`@adobe/generator-app-commerce-merchandising-mcp-custom-tools`として利用できます。 次のようなメリットがあります。

- 1つのランタイムアクション `mcp-tool`を持つ[!DNL Adobe App Builder] アプリケーション。MCPにステートレスのストリーミング可能HTTPを使用します。 JSON応答を返し、セッションを使用しません。
- [!DNL Adobe Identity Management Services] （IMS） トークンの検証をリクエストごとに実行します。
- Zod入力スキーマとハンドラーを使用してツールを宣言する`defineTool()` ヘルパーと、2つの例ツール。
- デプロイされたエンドポイントのユニットテスト、プリント設定、エンドツーエンドのスモークテスト。

## 前提条件 {#prerequisites}

- 組織は買い物客MCP サーバーに接続しており、カスタムツールに早期アクセスできます。 カスタムツールは、既存の接続を拡張し、 買い物客のMCP サーバーへのアクセスを提供しません。 [早期アクセス &#x200B;](../early-access.md#request)を参照してください。
- カタログデータは、[!DNL Catalog Service]または[買い物客MCP カタログイネーブルメントモジュール &#x200B;](../install-enablement-module.md)を通じて利用できます。
- [!DNL Node.js] 22以降がインストールされています。
- [!DNL Adobe I/O CLI] （`aio`）、[!DNL Adobe App Builder] アクセスを持つ[!DNL Adobe Developer Console] プロジェクト、およびランタイムワークスペース （ステージまたは実稼動）があります。
- オプション：cURL、[!DNL MCP Inspector]、[!DNL Cursor]、[!DNL Claude Desktop]など、テスト用のMCP対応クライアント。

一般的な情報については、[[!DNL Adobe App Builder] 概要](https://developer.adobe.com/app-builder/docs/intro_and_overview/)および[入門ガイド &#x200B;](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro)を参照してください。

## プロジェクトの作成 {#create-project}

1. ログインしてプロジェクトフォルダーを作成します。

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. テンプレートからアプリケーションを初期化します。

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. 生成AI プロンプトに答える：

   プロジェクト名（`--project-name`、デフォルト `commerce-merchandising-mcp`）には、1 ～ 64個の小文字、数字、またはハイフンを含める必要があり、先頭は文字または数字にする必要があります。

1. 依存関係をインストールします。ローカル環境ファイルを作成し、プロジェクトをRuntime ワークスペースにリンクします。

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### スタンドアロンプロジェクトの生成 {#standalone}

`aio app init`なしでプロジェクトを生成するには、パッケージと[Yeoman](https://yeoman.io/learning/){target="_blank"}をインストールしてから、ジェネレーターを実行します。

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

`--skip-prompt` オプションでは、プロンプトではなく、指定した値が使用されます。

### 既存のプロジェクトへのテンプレートの追加 {#existing-project}

テンプレートを既存の[!DNL Adobe App Builder] プロジェクトに追加することもできます。 テンプレートは、MCP リクエストを処理し、サーバーエンドポイントとして機能する`mcp-tool` ランタイムアクションを追加します。 必要な依存関係がプロジェクトにマージされ、既存のアクションと設定が保持されます。 `mcp-tool`という名前のアクションが既に存在する場合、ジェネレーターは置き換えるのではなく停止します。 ジェネレーターは、[!DNL Adobe App Builder] action-folder、config-path、およびfull-key-to-manifest オプションもサポートしています。


## 生成されたファイルの確認 {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

`actions/mcp-tool/` ディレクトリには次が含まれます。

| ファイル | 社会的責任 |
| --- | --- |
| `index.js` | HTTP ルーティング、I/O ランタイムからWeb リクエスト/レスポンスへの変換、ミドルウェアチェーン |
| `server.js` | `createMcpServer()`。ツールを登録します |
| `tools.js` | ツール定義（`defineTool()`）と`registerTools()` |

### サーバーでのリクエストの処理方法 {#server-behavior}

サーバーは公式のMCP TypeScript SDK （`McpServer` with `WebStandardStreamableHTTPServerTransport`）を使用しています。 各リクエストは新しいサーバーとトランスポートを作成し、応答は常にJSONで、サーバーはSSE ストリームまたはセッションを使用しません。 アクションは`raw-http: true`でデプロイされるので、リクエスト本文は変更されずにトランスポートに到達します。

| メソッド | 動作 | 認証 |
| --- | --- | --- |
| `POST` | SDKを通じてMCP JSON-RPC メッセージまたはバッチを処理します。 | IMS トークンが必要です |
| `GET` | `{ "status": "healthy", ... }`などのヘルスチェックを返します。 `Accept: text/event-stream`を含むリクエストは`405`を返します。 | なし |
| `OPTIONS` | CORS プリフライトリクエストを処理し、`204`を返します。 | なし |
| `DELETE` | `200`を返します。 終了するセッションはありません。 | IMS トークンが必要です |

サーバーはステートレスなので、呼び出し間のメモリ内ステートに依存しないでください。

## 認証の設定 {#authentication}

すべてのMCP `POST` リクエストには、IMS アクセストークンを持つ`Authorization` ヘッダーを含める必要があります。 `GET`のヘルスチェックと`OPTIONS`のプリフライト要求のみが公開されています。

`.env`でIMS環境を設定します。

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

サーバーはトークン検証結果を最大5分間キャッシュします。 検証結果がキャッシュされている間、失効したトークンを引き続き受け入れることができます。 サーバーは常に期限切れのトークンを拒否します。

## ローカルにテスト {#test}

ユニットテストとリンターを実行します。

```bash
npm test
npm run lint
```

`npm test`は、アクションとミドルウェアの単体テストを実行し、`actions/`から`coverage/`までのカバレッジをテキストの要約およびLCOV形式で書き込みます。 `npm run lint`がESLintを実行しています。

オプションで、アクションをローカルで実行します。

```bash
aio app dev
```

`aio app dev`では、アクションはデフォルトで`localhost:9080`にローカルで実行されます。 `aio app run`では、UIがローカルで実行されている間、アクションがデプロイされ、[!DNL Adobe I/O Runtime]から提供されます。 詳しくは、[aio アプリ開発とaio アプリ実行](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run)および[&#x200B; デバッグ  [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging)を参照してください。

## デプロイ {#deploy}

アプリケーションをビルドしてデプロイします。

```bash
aio app build
aio app deploy
```

`aio app deploy`は、すべてのアクションを[!DNL Adobe I/O Runtime]に、すべての静的ファイルをCDNにデプロイします。 出力には、MCP エンドポイントであるweb アクション URLが一覧表示されます。

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

このURLを保存します。 サーバーを[登録](register.md)する必要があります。

後でデプロイメントを削除するには、`aio app undeploy`を実行します。

## 次のステップ {#next-step}

[カスタムツールの定義](define-tools.md)

## 参照 {#references}

- [テンプレートソース](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
