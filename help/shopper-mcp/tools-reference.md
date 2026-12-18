---
title: 買い物客MCP サーバーツールリファレンス
description: Shopper MCP Serverが提供する製品の検出、カート管理、チェックアウトツールを、それぞれの依存関係と通話順序とともに確認します。
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# ツールリファレンス

Shopper MCP Serverは、商品の検索、カート管理、チェックアウト、決済のためのツールを提供します。 利用できるツールは、デプロイメントによって異なります。 デプロイメント別[可用性](overview.md#availability)を参照してください。 接続に対するライブ `tools/list`応答は権限を持っています。

## 製品の発見 {#product-discovery}

| ツール | 目的 | 依存関係またはメモ |
| --- | --- | --- |
| `product_search` | フレーズ、フィルター、並べ替え、ページネーションを使用して商品を検索します。 | [!DNL Live Search]は、クラウドインフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]に必要です。 |
| `searchable_attributes` | フィルタリングと並べ替えに使用できる属性コードを一覧表示します。 | [!DNL Live Search]は、クラウドインフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]に必要です。 検索フィルターでこれらの属性コードを使用します。 |
| `product_facets` | 検索コンテキストで使用可能なフィルター値とカウントを返します。 | [!DNL Live Search]は、クラウドインフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]に必要です。 |
| `search_categories` | フレーズの候補カテゴリを検索します。 | [!DNL Live Search]は、クラウドインフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]に必要です。 |
| `product_data` | 正確なSKUで商品の詳細を取得。 | カタログデータは使用可能である必要があります。 SKUを見つける必要がある場合は、まず検索します。 |
| `product_variants` | 設定可能な製品のバリエーションとオプションの組み合わせを取得します。 | カタログデータは使用可能である必要があります。 |
| `categories_data` | カテゴリ ID別に、カテゴリと最大3つのレベルの子孫を取得します。 | Commerceのカテゴリデータを使用します。 |
| `product_recommendations` | 製品とページのコンテキストのレコメンデーションユニットを取得します。 | [!DNL Product Recommendations]は、クラウドインフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]に必要です。 |

## カート管理 {#cart-management}

サインインした買い物客のカートに対応するカートツールには、買い物客の認証が必要です。 ゲストカートのフローには認証は必要ありません。

MCP レジストリにOAuth 2.0 クライアントを持つテナントの場合は、代わりに`X-Agent-ID`、`X-Agent-Key`および`X-Session-Id`を送信し、MCPはトークンを取得します。 必要なヘッダーの[完全リスト &#x200B;](./authentication/aco-agent.md#headers)を参照してください。 MCPは次のように返されます。

- `auth_required`: `authorizationUrl`を開き、webhookがログインを確認した後に再試行します
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| ツール | 目的 | 依存関係またはメモ |
| --- | --- | --- |
| `add_to_cart` | 必要に応じてゲストカートを作成し、商品を追加します。 | 後の操作のために返されたカート IDを保存します。 |
| `get_cart` | カートの内容、商品の詳細、合計を取得します。 | カート IDが必要です。 |
| `remove_from_cart` | 商品UIDで買い物かごの商品を削除します。 | 買い物かごIDと商品UIDが必要です。 |
| `update_cart_items` | 既存のカート項目の数量を変更します。 数量が`0`の場合、項目が削除されます。 | 買い物客トークンが必要です。 |
| `merge_guest_cart` | 買い物客がログインしたら、ゲストカートを買い物客のカートに追加します。 買い物客のアクティブなカートが空の場合、ゲストカートは買い物客に割り当てられ、チェックアウト状態が維持されます（merge_strategy: &quot;assigned&quot;）。そうでない場合、ゲストアイテムは買い物客のカートにマージされ、ゲストカートはディアクティベートされます（merge_strategy: &quot;merged&quot;）。 | 買い物客トークンが必要です。 |

## チェックアウトと決済 {#checkout}

チェックアウトおよび支払いツールは、北米（NA）、欧州連合（EU）、英国（英国）、シンガポール（SG）、オーストラリア（AU）でのみ[早期アクセス &#x200B;](early-access.md)で利用できます。 インド（IN）と日本（JP）ではまだ利用できません。 [地域の利用状況](early-access.md#regions)を参照してください。

| ツール | 目的 | 依存関係またはメモ |
| --- | --- | --- |
| `set_guest_email` | ゲストカートにメールアドレスを設定します。 | ゲストチェックアウトに使用されます。 |
| `set_shipping_address` | カートの配送先住所を設定します。 | 配送方法を取得する前に必要です。 |
| `get_available_shipping_methods` | 買い物かごの配送方法を取得します。 | 最初に配送先住所を設定します。 |
| `set_shipping_method` | Selectは配送方法です。 | `get_available_shipping_methods`から返されたメソッドを使用してください。 |
| `set_billing_address` | 請求先住所を設定するか、輸送先住所と一致することを示します。 | 支払い方法を取得して注文する前に必要です。 |
| `get_available_payment_methods` | カートで利用可能な支払い方法を取得します。 | 最初に請求先住所を設定します。 |
| `get_payment_configuration` | チェックアウトやカートなど、ストアフロントの場所に対して有効な[[!DNL Payment Services]](/help/payment-services/guide-overview.md)支払い方法を一覧表示します。 読み取り専用： カートは必要ありません。 | [!DNL Payment Services]が必要です。 `create_payment_order`の前に呼び出して、ウォレット メソッドが有効であることを確認します。 応答に`capability`値が含まれている場合、その場所に対してこのメソッドは有効になっていません。 |
| `create_payment_order` | 買い物かごの[!DNL Payment Services] （[!DNL PayPal]）注文を作成します。 | [!DNL Payment Services]が必要です。 ウォレット方法（[!DNL Google Pay]、[!DNL Apple Pay]、または[!DNL PayPal] スマートボタン）については、`set_payment_method`の前に呼び出してください。 無効ではありません：各呼び出しによって新しい[!DNL PayPal]順序が作成されるため、タイムアウトまたはエラーの後に、前の呼び出しが失敗したことを確認するまで再試行しないでください。 |
| `set_payment_method` | Selectお支払い方法。 | Commerce ストア用に設定されたメソッドを使用します。 [!DNL Payment Services] ウォレット メソッドの場合、`create_payment_order`から返された`mp_order_id`と`id`を渡します。 |
| `get_payment_order` | [!DNL Payment Services] （[!DNL PayPal]）注文のステータスを取得します。 読み取り専用： | [!DNL Payment Services]が必要です。 `place_order`を呼び出す前に、ステータスが`APPROVED`であることを確認してください。 ステータスがまだ`CREATED`の場合、買い物客は支払いを確認しておらず、`place_order`は失敗します。 |
| `place_order` | カートを注文として送信します。 | 不可逆的： カート商品、請求先住所、支払い方法が必要です。 カートがバーチャルでない限り、配送先住所と配送方法も必要です。 |
| `guest_order` | 注文番号、電子メール、請求姓でゲスト注文の詳細を取得します。 | 詳細は注文と一致する必要があります。 |
| `guest_order_by_token` | `place_order`が返す注文トークンで、ゲスト注文の詳細を取得します。 | トークンがある場合は、`guest_order`の代わりに使用してください。 Commerceのすべてのバージョンで機能しますが、`guest_order`が必要とするルックアップフィールドはリリースによって異なります。 |
| `customer_orders` | サインインした顧客の注文、最新の注文、または1つの注文の詳細を注文番号で取得します。 | 買い物客トークンが必要です。 ゲスト注文の検索では注文が返されないため、登録済みの顧客には`guest_order`の代わりに使用してください。 接続されたストアビューからのみ注文を返します。 |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

支払いツールでは、Commerce ストア用に既に設定されている支払い方法を選択します。 [!DNL Payment Services]個のウォレット方法で追加のツールが使用されます。 「[決済サービスウォレット支払いの注文を設定 [!DNL Google Pay]](payments-integration.md)および[通話](#wallet-payments)する」を参照してください。 その他の決済代行会社との統合については、[!DNL Adobe Commerce]担当者にお問い合わせください。

### ゲストチェックアウトのためのコール注文 {#guest-checkout}

1. ゲストの電子メールを`set_guest_email`に設定します。
1. 配送先住所を`set_shipping_address`に設定します。
1. `get_available_shipping_methods`の配送方法を取得してから、`set_shipping_method`の配送方法を選択してください。
1. 請求先住所を`set_billing_address`に設定します。
1. `get_available_payment_methods`の支払い方法を取得し、`set_payment_method`の支払い方法を選択します。
1. 買い物客と一緒にカートを確認し、確認を受け取ります。
1. `place_order`で注文を送信します。

>[!CAUTION]
>
>`place_order`は元に戻せません。 電話する前に必ず買い物客の確認を得てください。

### [!DNL Payment Services] ウォレット支払いの通話注文 {#wallet-payments}

[!DNL Google Pay]、[!DNL Apple Pay]、および[!DNL PayPal]個のスマートボタンの場合、[&#x200B; ゲストチェックアウトの通話順序](#guest-checkout)の手順5を次の手順に置き換えます。

1. ウォレット メソッドが`get_payment_configuration`で有効になっていることを確認してください。
1. `create_payment_order`で[!DNL Payment Services]件の注文を作成し、返された`id`と`mp_order_id`を保存します。
1. 買い物客にウォレットでの支払いを確認してもらいます。
1. 支払方法を`set_payment_method`に設定します。 `mp_order_id`を`payments_order_id`として、`id`を`paypal_order_id`として渡します。
1. 注文ステータスが`APPROVED`で`get_payment_order`であることを確認してください。

次に、買い物客でカートを確認し、`place_order`で注文を送信します。

アプリケーションが実行する[!DNL PayPal]呼び出しとサンプルコードを含む完全な[!DNL Google Pay] フローについては、[&#x200B; セットアップ  [!DNL Google Pay]](payments-integration.md)を参照してください。

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## カスタムツール {#custom-tools}

登録したカスタムツールは、デフォルトツールと共に`tools/list`に表示されます。 [&#x200B; カスタムツールサーバーの作成](custom-tools/create-server.md)を参照してください。
