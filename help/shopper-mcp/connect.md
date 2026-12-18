---
title: 買い物客MCP サーバーへの接続
description: 環境の特定、必要なヘッダーの設定、セッションの初期化、ツールの検証を行うことで、MCP クライアントをShopper MCP Serverに接続します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# 買い物客MCP サーバーへの接続

MCP クライアントを、環境に割り当てられたShopper MCP Server エンドポイントに接続し、必要なヘッダーを送信し、想定されるツールとカタログデータが返されることを確認します。

## 始める前に {#before-you-begin}

- デプロイメントが[前提条件](prerequisites.md)を満たしていることを確認します。
- 買い物かご、注文、アカウントのツールの場合は、[買い物客の認証を設定します](authentication.md)。 [!DNL Adobe Commerce Optimizer]に、[&#x200B; カスタムツールに買い物客の認証を設定](authentication/aco-merchant.md)。
- HTTP POSTおよびJSON-RPC 2.0をサポートするMCP クライアントを使用します。
- 非実稼動環境で開始します。

## 手順1：環境の特定 {#identify-environment}

接続するCommerce インスタンスと環境の識別子を見つけます。 データスペースとテナントは分離されているため、環境間で識別子を再利用しないでください。

| 展開 | 識別子 | どこで見つけるか |
| --- | --- | --- |
| クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce] | 環境IDまたはSaaS データスペース ID （UUID） | Commerce管理者で、**[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**&#x200B;に移動し、実稼動用または非実稼動用のデータスペースを選択します。 |
| [!DNL Adobe Commerce as a Cloud Service] | テナント IDまたはインスタンス ID （短い、非UUID値）とセル ID | [!DNL Commerce Cloud Manager]、またはストアフロント GraphQL エンドポイントのテナントセグメント、または`config.json`。 セル IDは地域です。 例えば、北米では`na1`、欧州では`eu1`です。 |
| [!DNL Adobe Commerce Optimizer] | 割り当てられたテナントまたはインスタンスの識別子とビュー識別子（`X-View-Id`） | 両方の値を[!DNL Adobe Commerce]担当者に確認してください。 |

## 手順2：エンドポイントの取得 {#get-endpoint}

テナントと環境に割り当てられたエンドポイントを使用します。 以下のパターンは参照用です。 割り当てられたエンドポイントは権限を持ちます。

| 展開 | 端点パターン |
| --- | --- |
| クラウド インフラストラクチャまたはオンプレミス （実稼動環境）上の[!DNL Adobe Commerce] | `https://commerce-storefront.adobe.io/mcp` |
| クラウド インフラストラクチャまたはオンプレミス （サンドボックス）上の[!DNL Adobe Commerce] | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] （`<cell-id>`はあなたの地域（`na1`など） | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] （本番） | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] （サンドボックス） | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### 地域と環境別のエンドポイント {#endpoints}

[!DNL Adobe Commerce as a Cloud Service]および[!DNL Adobe Commerce Optimizer]は、買い物客の認証に次のMCP レジストリおよびMCP Auth Server エンドポイントを使用しています。 Shopper MCP Server エンドポイントについては、このステップの表を参照してください。

| サービス | 本番 | サンドボックス |
| --- | --- | --- |
| MCP Registry GraphQL API | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`。`<region>`は、お住まいの地域の2文字コードです。 地域[&#128279;](#registry-endpoints)別MCP レジストリエンドポイントを参照してください。 | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| MCP Auth Server コールバック | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

サンドボックス環境は北米（NA）でのみ利用できるため、すべての地域で北米サンドボックスエンドポイントが使用されます。

#### 地域別のMCP レジストリエンドポイント {#registry-endpoints}

テナントの地域に実稼動エンドポイントを使用します。

| 地域 | 実稼動MCP Registry GraphQL API |
| --- | --- |
| 北米（NA） | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 欧州連合（EU） | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 英国（英国） | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| シンガポール （SG） | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| オーストラリア （AU） | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| インド （IN） | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| 日本（JP） | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## 手順3：ヘッダー値の収集 {#headers}

Commerce管理者の&#x200B;**[!UICONTROL Stores]** > **[!UICONTROL All Stores]**&#x200B;で、web サイト、ストア、ストアのビューコードを検索します。 設定されたとおりに各値を正確にコピーします。

[!DNL Adobe Brand Concierge]でShopper MCP Serverを使用すると、web サイト、ストア、ストアの表示コードが自動的に取得されます。

| ヘッダー | 説明 | 適用先 |
| --- | --- | --- |
| `X-Environment-Id` | [手順1](#identify-environment)の識別子。 | すべてのデプロイメントに必要 |
| `X-Website-Code` | web サイトからターゲティング： 共通のデフォルトは`base`です。 | すべてのデプロイメントに必要 |
| `X-Store-Code` | ターゲットにグループを保存します。 | すべてのデプロイメントに必要 |
| `X-Store-View-Code` | 返されるロケールと関連するストアビューデータを決定するストアビュー。 | すべてのデプロイメントに必要 |
| `X-View-Id` | テナントのルーティングに使用される識別子を表示します。 | [!DNL Adobe Commerce Optimizer]のみ |
| `X-Api-Key` | 実稼動環境またはサンドボックス環境用のパブリック Commerce サービスコネクタ API キー。 | クラウド インフラストラクチャまたはオンプレミスでのみ[!DNL Adobe Commerce] |
| `X-Magento-Admin-Endpoint` | Commerce GraphQLのURL。通常は、ストアベースのURLに`/graphql`を加えたものです。 買い物かごやチェックアウトリクエストをCommerceのバックエンドにルーティングします。 | クラウド インフラストラクチャまたはオンプレミスでのみ[!DNL Adobe Commerce] |
| `X-Customer-Group` | 顧客グループ ID。 省略した場合、デフォルトは`0`になります。 | オプション |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | エージェントの資格情報、買い物客のセッション、レジストリの検索。 販売者のカスタムツールを読み込むには、`X-Mcp-Registry: true`が必要です。 [買い物客の認証用にAI エージェントを設定する](authentication/aco-agent.md#headers)を参照してください。 | [!DNL Adobe Commerce Optimizer]買い物客認証のみ |

>[!WARNING]
>
>`X-Api-Key`は公開鍵であり、Commerce Services Connector キーのペアの秘密半分ではありません。 MCP リクエストヘッダーに秘密鍵やその他のシークレットを入れないでください。

## 手順4：接続の初期化 {#initialize}

必須ヘッダーを含む`initialize` リクエストを送信します。 プレースホルダーを環境の値に置き換え、デプロイメントで必要な場合は`X-Api-Key`、`X-Magento-Admin-Endpoint`または`X-View-Id`を追加します。

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

返された`Mcp-Session-Id`を保存し、MCP クライアントが必要とするので、後のリクエストに含めます。

## 手順5：接続の確認 {#verify}

1. `tools/list`に電話して、想定されるツールが表示されることを確認します。

   ツールセットは、デプロイメント、機能イネーブルメント、テナント設定によって異なります。 デプロイメント別[可用性](overview.md#availability)を参照してください。

1. 基本的な`product_search` リクエストを送信します。
1. 応答に、予想されるストアビューまたは[!DNL Adobe Commerce Optimizer]のカタログビューの製品が含まれていることを確認します。

次の点も確認してください。

- 環境またはテナント ID、およびweb サイト、ストア、ストアビューのコードが目的のストアと一致します。
- カタログの同期が完了しました。
- [!DNL Product Recommendations]が有効になっている場合、`product_recommendations`は結果を返します。
- カートツールとチェックアウトツールは、実稼動以外の環境でのみテストされます。

チェックが失敗した場合は、[&#x200B; トラブルシューティング &#x200B;](troubleshooting.md)を参照してください。

## オプション：カスタムドメインを経由する {#custom-domain}

CDN リバースプロキシを使用して、MCP エンドポイントを制御しているドメイン（`https://yourdomain.com/mcp`など）で公開できます。 Adobeによって割り当てられたエンドポイントに`/mcp` パスをルーティングし、必要なヘッダーを通過または設定するようにプロキシを設定します。

CDN プロバイダーおよび[!DNL Adobe Commerce]担当者とセットアップを調整し、エンドポイント、ヘッダー、およびTLS設定を確認します。

## 次のステップ {#next-steps}

- [&#x200B; ツール参照](tools-reference.md)を確認してください。
- ビジネス固有の機能に対応する[&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md)を作成します。
