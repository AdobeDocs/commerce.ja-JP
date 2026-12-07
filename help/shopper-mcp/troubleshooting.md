---
title: 買い物客のMCP サーバーのトラブルシューティング
description: Shopper MCP Serverの一般的な接続、ツール、カスタムツールのサーバーの問題を解決し、必要な場合にAdobeに何を送るべきかを学びます。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# トラブルシューティング

これらのチェックを使用して、Shopper MCP Server接続とカスタムツールサーバーに関する一般的な問題を解決します。

## 接続とツール {#connection}

| 症状 | チェック |
| --- | --- |
| 認証またはテナント検証エラー | エンドポイント、環境またはテナント ID、デプロイメント固有のヘッダーを確認します。 クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]の場合、API キーが選択した環境と一致することを確認します。 |
| 接続テストが失敗する | ネットワークアクセス、ファイアウォールルール、TLS サポート、エンドポイントパス、リクエスト形式、および必要なヘッダーを確認します。 |
| 検索ツールが見つからないか失敗しています | [!DNL Live Search]が有効になっており、カタログデータが使用可能であることを確認します。 |
| Recommendations ツールがありません | テナントに対して[!DNL Product Recommendations]が有効になっていることを確認してください。 |
| 間違った商品やストアデータ | 環境IDと、web サイト、ストア、ストアビューコードを確認します。 |
| カートまたはチェックアウトの呼び出しが失敗する | デプロイメントがツールをサポートしていること、必須カートまたはアドレス値が存在すること、および該当する場合は`X-Magento-Admin-Endpoint`が設定されていることを確認します。 |
| 管理者メニューに&#x200B;**[!UICONTROL OAuth 2.0 Clients]**&#x200B;または&#x200B;**[!UICONTROL Shopper MCP]**&#x200B;が見つかりません | ユーザーの役割に&#x200B;**[!UICONTROL Agentic Commerce]** リソースを付与します。 カスタムロールは自動的に受け取りません。 [管理者権限](authentication.md#admin-permissions)を参照してください。 |
| `tools/list`にカスタムツールがありません | `php bin/onboard-custom-tools get`を実行して登録を確認し、ツールの変更をデプロイした後に`refresh`を実行します。 [&#x200B; カスタムツールの登録](custom-tools/register.md)を参照してください。 |

ヘッダーの完全なリストについては、[買い物客MCP サーバーへの接続](connect.md#headers)を参照してください。

## カスタムツールサーバー {#custom-tools}

| ステータス | 意味 | 確認すべきこと |
| --- | --- | --- |
| `401` | ベアラートークンが見つからないか、形式が正しくないか、無効または期限切れのトークンがあります | トークンの鮮度 |
| `503` | IMSに到達できませんでした | 再試行して、ネットワークまたはIMS ステータスを確認します。 |
| `500` | 予期しないサーバーエラー | アクションログ |

アクションログを表示するには、最近のアクティベーションを一覧表示し、必要なアクティベーションを開きます。 サーバーは`info` レベルでIMSの拒否の理由を記録します。

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

`.env`またはツール コードを変更した場合は、`aio app deploy`を再実行してください。

## Adobeへのお問い合わせ {#contact}

問題が解決しない場合は、次の担当者にお問い合わせください。[!DNL Adobe Commerce]

- 環境ID
- エンドポイント
- エラー応答
- サニタイズされたリクエストの例

機密情報や顧客データを送信前に墨消しする。
