---
title: カスタムツールの登録
description: オンボードのカスタムツールスクリプトを使用して、デプロイしたカスタムツールサーバーをShopper MCP Serverに登録し、登録を更新または削除します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# カスタムツールの登録

カスタムツールサーバー[&#128279;](create-server.md#deploy)を デプロイしたら、そのMCP エンドポイントをShopper MCP Serverに登録します。 登録により、エンドポイントが[!DNL Adobe Commerce] インスタンスのCommerce Shopper MCP Server Registryに追加されます。 次に、買い物客のMCP サーバーは、デフォルトのツールとともにツールをリストし、エージェントがカスタムツールを使用するとエンドポイントを呼び出します。

エンドポイントは、Commerce インスタンスから実行するAdobeが提供する`bin/onboard-custom-tools` スクリプトに登録します。

## 始める前に {#before-you-begin}

- カスタムツールサーバーをデプロイし、そのMCP エンドポイント URLをメモします。 エンドポイントは、`<namespace>.adobeioruntime.net`または`runtime.adobe.io`でHTTPSを使用する必要があります。 スクリプトは他のホストを拒否します。
- `onboard-custom-tools` スクリプトを[!DNL Adobe Commerce] ルートフォルダーの`bin` フォルダーにアップロードします。
- Commerce Services Connectorで[!DNL Adobe Commerce] JWT資格情報（`Magento_JWT` モード）が使用されていることを確認します。 スクリプトはこれらの資格情報を使用してリクエストに署名します。 コネクタでIMS テクニカルアカウント資格情報を使用している場合、スクリプトは、レジストリがリクエストを拒否する可能性があることを警告します。

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## エンドポイントの登録 {#register}

これらのコマンドを[!DNL Adobe Commerce] ルートフォルダーから実行します。 URLを独自のデプロイメントのエンドポイントに置き換えます。 このレジストリは、指定したURLを正確に使用し、`/mcp`を追加しません。

1. 登録リクエストを送信せずにプレビューします。

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. エンドポイントを登録します。

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   カスタムツールサーバーをサンドボックスレジストリに追加するには、`--env=sandbox`を使用します。

1. 登録と検出されたツールを確認します。

   ```bash
   php bin/onboard-custom-tools get
   ```

1. MCP クライアントで、`tools/list`に電話して、カスタムツールが表示されていることを確認します。

## 登録の管理 {#manage}

| タスク | コマンド |
| --- | --- |
| ツールの変更をデプロイした後にツール定義を更新する | `php bin/onboard-custom-tools refresh` |
| 現在の登録と保存されているツールの表示 | `php bin/onboard-custom-tools get` |
| 登録エンドポイントを置き換える | 新しい`--runtime-url`を使用して`onboard`を再実行します |
| 登録を削除 | `php bin/onboard-custom-tools delete` |

## コマンド参照 {#reference}

### コマンド {#commands}

| コマンド | 説明 |
| --- | --- |
| `onboard` | Runtime URLを登録または置き換え、そのツールを取得します。 `--runtime-url`が必要です。 |
| `refresh` | 登録されたランタイムから更新されたツール定義を取得します。 |
| `get` | 現在の登録と保存されているツールを表示します。 |
| `delete` | 登録を削除します。 |

### オプション {#options}

| オプション | 説明 |
| --- | --- |
| `--env=production\|sandbox` | サービスコネクターのキーとレジストリを選択します。 デフォルトは`magento_saas/environment`、次に`production`です。 |
| `--runtime-url=<url>` | `onboard`が使用する完全なMCP エンドポイント URL。 スクリプトに`/mcp`が追加されていません。 |
| `--created-by=<text>` | 登録と共に保存されるオプションの作成者名。 |
| `--tenant-id=<id>` | テナント IDを上書きします。 デフォルトは、サービスコネクタ環境IDです。 |
| `--registry-url=<url>` | レジストリ GraphQL エンドポイントを上書きします。 |
| `--dry-run` | リクエストを送信せずに、エンドポイント、ペイロード、およびマスクされたヘッダーを表示します。 |
| `-h`, `--help` | 使用状況を表示します。 |

### レジストリエンドポイント {#registry-endpoints}

| 環境 | GraphQL エンドポイント |
| --- | --- |
| 本番 | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| サンドボックス | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## 関連トピック {#related}

- [トラブルシューティング](../troubleshooting.md#custom-tools)
