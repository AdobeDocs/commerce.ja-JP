---
title: '[!DNL Adobe Commerce as a Cloud Service] リリースノート'
description: '[!DNL Adobe Commerce as a Cloud Service]の最新の機能と機能強化について説明します。'
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="SaaSのみ" type="Positive" url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce as a Cloud ServiceおよびAdobe Commerce Optimizer プロジェクト（Adobeが管理するSaaS インフラストラクチャ）にのみ適用されます。"
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# リリースノート

次のリリースノートには、[!DNL Adobe Commerce as a Cloud Service]の更新が含まれています。

>[!NOTE]
>
>Adobe Commerce オンプレミスまたはAdobe Commerce オンクラウドインフラストラクチャを使用している場合は、[Adobe Commerce リリースノート &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-operations/release/notes/overview)を参照してください。

## 管理者UIの変更

[!DNL Adobe Commerce as a Cloud Service]管理者は、既に使用している他のAdobe製品と同じように、同じトップ ナビゲーション、製品スイッチャー、組織スイッチャーで機能するようになりました。 一度ログインすれば、Commerce Cloud Managerと各インスタンスに個別にログインすることなく、製品とCommerce インスタンス間をシームレスに移動できます。 インスタンススイッチャーと検索可能なCommerceナビゲーションにより、必要な場所に迅速にアクセスできます。

各管理者エクスペリエンスには独自のURLがあります。 Commerce Cloud Managerのインスタンスリンクは、**[!UICONTROL Admin URL (Unified Shell UI)]**&#x200B;を使用して、デフォルトで新しいCommerce管理エクスペリエンスを開きます。 クラシック UIは引き続きサポートされるので、新しいエクスペリエンスに適応している間も使い慣れたワークフローを使用できます。 クラシック UIを使用するには、インスタンスの詳細パネルを開き、**[!UICONTROL Admin URL (Classic UI)]**&#x200B;を選択します。 既存の管理者URLとブックマークは、引き続きクラシック UIを開きます。

詳しくは、[Adobe Unified ExperienceのCommerce管理者](https://experienceleague.adobe.com/ja/docs/commerce-admin/start/admin/admin-unified-experience)を参照してください。

## 2027年1月 – リリース #1 {#latest}

[!BADGE &#x200B; サンドボックス &#x200B;]{type=Caution tooltip="リストされている項目は、現在サンドボックス環境でのみ使用できます。 Adobeでは、サンドボックス環境で新しいリリースを最初に使用できるようになりました。これにより、本番環境でリリースを利用できるようになる前に、今後の変更をテストする時間を確保できます。"}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

2027年1月5日にサンドボックス環境に対して以下の項目がリリースされました。

>[!BEGINSHADEBOX]


### プライベートカタログビュー用に独自の公開キーを追加します

新しい&#x200B;**[!UICONTROL Public Access Keys]** ページでは、独自の公開鍵を追加してカタログビューに割り当てることができるため、Commerce以外で生成および管理するRSA キーペアを使用して、[&#x200B; プライベートカタログビュー](https://experienceleague.adobe.com/ja/docs/commerce/optimizer/setup/restricted-access-keys)にアクセスできます。<!-- COMOPT-2946 -->

### ウィッシュリストで在庫切れ商品を許可する

新しい&#x200B;**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;設定により、買い物客は、ストアフロントの他の場所で在庫切れの商品を表示することなく、在庫切れの商品をウィッシュリストに保存できます。<!-- ACCS-2409 -->

この設定を有効にするには、[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options]に移動し、**[!UICONTROL Allow Out-of-Stock Products in Wish Lists]**&#x200B;を&#x200B;**はい**&#x200B;に設定します。

### ストアフロントから選択した注文項目をキャンセルする

新しい`cancelOrderItems` GraphQLの突然変異により、ログインしたお客様は、自分の注文で選択した商品をキャンセルできます：<!-- ACCS-2447 -->

この変更には、ストアの[注文キャンセル &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow)を有効にする必要があります。

### 未払い請求書の作成と外部支払いの記録

支払いをキャプチャせずに&#x200B;**保留中**&#x200B;の状態で請求書を作成し、Commerce外で支払いを受け取った後に支払いを記録できるようになりました。<!-- ACCS-2227 -->

* 未払い請求書を作成するには、`POST /V1/order/:orderId/invoice`要求で`deferred_payment`を`true`に設定します。 この設定は`capture: true`を上書きします。

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* お支払いを受け取ったら、金額なしで`POST /V1/invoices/:invoiceId/capture` リクエストを送信します。 Commerceは、請求金額の全額の支払いを記録し、支払いプロバイダーに連絡することなく、請求書、注文、支払いの合計を更新します。

### 注文イベントでの管理者ユーザーの特定

イベントサブスクリプションに、変更を加えた管理者ユーザーのユーザー名とメールアドレスを含めることができるようになりました。 `context_admin_user.get_username`と`context_admin_user.get_email`を[&#x200B; コンテキストフィールド &#x200B;](https://developer.adobe.com/commerce/extensibility/events/context-fields)のソースとして使用します（例：`observer.sales_order_save_after`と`observer.sales_order_status_history_save_after` サブスクリプション）。<!-- ACCS-1889 -->

### GraphQLを使用した注文編集チェーンの取得

`customer.order_chains` GraphQL クエリは、顧客の注文編集チェーンを返します。 チェーンはオリジナルの注文であり、そのチェーンから編集されるすべての注文です。<!-- ACCS-2226 -->

`OrderChain`には次が含まれています：

* `anchor_number`、`order_count`および`order_numbers`は、元の注文を識別し、チェーン内の注文を一覧表示します。
* `items`は、注文、請求書、発送、返金の数量を含め、チェーン内のすべての注文に対して行項目を統合します。<!-- ACCS-2248 -->
* `current_order_number`と`current_order`はチェーン内の最新の注文を返し、`original_order`は元の注文を返し、`orders`はチェーン内のすべての注文を最初に返します。<!-- ACCS-2318 -->
* `totals`は、チェーン内のすべての注文の集計販売合計を返します。<!-- ACCS-2226 -->

B2B企業ユーザーの場合、`order_chains`と`chain_totals`は、`customer.orders` クエリと同じ企業注文表示ルールに従います。<!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### RESTを使用して他の返品理由を保存する

`POST /V1/returns`および`PUT /V1/returns/:id`のREST エンドポイントは、返品項目に対して`reason_other`を受け入れて返すようになりました。 このフィールドには、アイテムの理由が&#x200B;**その他**&#x200B;の場合の返り値を説明するテキストが格納されます。<!-- ACCS-2348 -->

### AI エージェントから適切なサインインページに顧客を送信する

[!DNL Commerce Shopper MCP Server]には、各ストアビューのログイン URLが送信されるようになりました。そのため、AI エージェントは、買い物客をアカウントが存在するweb サイトのサインインページに送信します。 [&#x200B; ストアフロント設定の設定](/help/shopper-mcp/authentication.md#storefront-settings)を参照してください。<!-- AGENTCOM-2780 -->

### チェックボックスおよび複数選択バンドルオプションのユーザー定義の数量を設定

[!DNL Commerce Admin]で、**[!UICONTROL Checkbox]**&#x200B;および&#x200B;**[!UICONTROL Multiple Select]** バンドルオプションの選択範囲に&#x200B;**[!UICONTROL User Defined]**&#x200B;を選択できるようになりました。 買い物客は、GraphQLの`addProductsToCart`個の変異を持つバンドルをカートに追加したときに、選択した各商品の数量を設定できます。<!-- ACCS-2500 -->

>[!IMPORTANT]
>
>この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### 管理者グリッドにクレジットメモのカスタム属性を表示する

[!DNL Admin UI SDK]個のアプリで、[&#x200B; クレジットメモのカスタム属性グリッド列](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns)を使用して、クレジットメモのカスタム属性をクレジットメモのグリッドに表示できるようになりました。<!-- ACCS-2157 -->

これらの列をフィルタリングするには、クレジットメモのカスタム属性フィルタリングが必要です。これはデフォルトでは無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### ニュースレター購読イベント

`observer.newsletter_subscriber_save_after` イベントを購読して、ニュースレター購読者の変更を受信できるようになりました。 イベントペイロードには、`subscriber_id`、`store_id`、`customer_id`、`subscriber_email`、`subscriber_status`および`change_status_at`が含まれます。<!-- ACCS-2186 -->

パスワードやトークンなどのイベントペイロードの機密値は、[&#x200B; マスク &#x200B;](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads)です。これは、クラウドインフラストラクチャおよびオンプレミスの[!DNL Adobe Commerce]と同じです。

### 管理者注文のカート通貨の切り替え

新しい`PUT /V1/carts/:cartId/currency`管理者REST エンドポイントは、管理者&#x200B;**[!UICONTROL Create New Order]** ページの通貨セレクターなど、そのストアで許可されている別の通貨にカートを切り替えます。<!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### 注文項目カスタム属性の更新

新しい`POST /V1/orders/items/:itemId/customAttributes` REST エンドポイントは、既存の注文項目のカスタム属性を追加、更新、または削除します。<!-- ACCS-2304 -->

* `customAttributes`配列の属性を送信します。 属性は`attribute_code`によって照合され、リクエストに含まれていない属性は保持されます。
* 空の値を送信して属性を削除します。

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* `ProductReview` GraphQLの種類に`product_sku`、`product_name`、`product_url_key`が含まれるようになりました。<!-- ACCS-2291 -->

* ストアの再入荷または価格通知が無効になっている場合、`subscribeProductAlertStock`および`subscribeProductAlertPrice` GraphQLの突然変異でエラーが返されるようになりました。<!-- ACCS-2450 -->

* 多数の注文またはアイテムを返す`customer.orders`や`guestOrder`などのGraphQL注文クエリのパフォーマンスを向上しました。<!-- ACCS-2531 -->

* 特殊文字を含むweb サイト、ストア、ストアビュー名を保存する際の問題を修正しました。<!-- ACCS-2558 -->

* どのweb サイトにも製品が割り当てられていない場合に、REST APIを介して製品をカートに追加できなくなります。

* ストアのルートカテゴリを変更するとエラーが返される問題を修正しました。<!-- PR #2196 (no ticket) -->

* 多くのオプションと選択を含むバンドル製品の保存に失敗する問題を修正しました。<!-- ACCS-2553 -->

* 設定可能な製品を削除すると、非表示のアイテムや誤った数量や合計を含むカートが残り、チェックアウトがブロックされる問題を修正しました。<!-- ACCS-2585, AC-20513 -->

* 交渉可能な引用符で囲まれた商品の削除を改善しました。<!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 – リリース #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年12月8日に実稼動環境に対して以下の項目がリリースされました。

>[!BEGINSHADEBOX]

### PDF ファイルをカスタムメールに添付

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) REST エンドポイントは、オプションの`attachments`配列を受け入れるようになりました。これにより、返品ラベルなどのファイルをメールで送信できます。<!-- ACCS-2224 -->

1. [事前署名済みアップロードエンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads)を使用してファイルをアップロードします。設定は`mediaResourceType`から`CUSTOM_EMAIL_ATTACHMENT`です。
1. アップロードによって返された`key`を`attachments` アレイに送信し、オプションの`filename`を受信者に表示します。

### 選択した注文項目をキャンセル

新しい[`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) REST エンドポイントは、選択した注文項目を、残りの注文に影響を与えずにキャンセルします。<!-- ACCS-2379, ACCS-2380 -->

選択した商品をキャンセルしても、支払いやトリガーの全注文解約のwebhookは無効になりません。

### Webhookでの未保存のカートアイテムの特定

プロセス外の[totals collector](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items)および[tax collection](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) webhookでは、[Adobe Commerce Webhook 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes)で追加されたカート行キーが使用されるようになりました。これにより、アプリはカート項目を保存する前に操作できるようになります。

* 合計コレクターのWebhook ペイロード （割引、カスタム料金、商品価格）には、各カート商品の`line_key`と`parent_line_key`が含まれます。
* 税コレクション Webhook ペイロードの`oopQuote.items`の製品行には、一致するカート項目の`line_key`が含まれます。<!-- CEXT-7102, ACCS-2275 -->
* アイテムの価格と割引の回答では、未保存のアイテムを`line_key`で参照します。 `price_updates` エントリで`item_id`の代わりに`line_key`を使用するか、`discount_item_id_array`で行キーを一覧表示します。
* 処理外の合計コレクターのWebhook ペイロードのカート項目には、保存されていない項目が含まれる`is_virtual`が含まれるようになりました。<!-- ACCS-2383 -->

### 配送料を利用不可としてマーク

`plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` Webhook応答に、レートの`error_message`を含めることができるようになりました。 ストアフロントに、メッセージと`available: false`が記載されたキャリアが表示されます。 通信事業者のその他の料金は引き続き利用可能です。 メッセージを含まないレートを非表示にするには、`remove: true`を引き続き使用します。<!-- ACCS-2359 -->

### すぐに利用できるオンライン決済の返金

請求書からクレジットメモを作成する際に、プロセス外の支払い方法で&#x200B;**[!UICONTROL Refund Online]** ボタンを表示できるようになりました。 支払い方法に表示するには、支払い方法の`custom_config`に`{"key": "allow_online_refunds", "value": "true"}`を追加します。<!-- ACCS-2200 -->

新しい同期`plugin.magento.out_of_process_payment_methods.api.refund_request.execute` Webhookは、Commerceがクレジットメモを保存する前に、返金の詳細（返金がオンラインかオフラインかを含む）を支払いアプリに送信します。 アプリは、払い戻しを拒否するか、Commerceが内部コメントとしてクレジットメモに追加する`comment`を返すことができます。 [処理中でない支払い返金](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds)を参照してください。

### 管理者注文作成用の比較対象製品の取得

新しい[管理者REST エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists)は、お客様と比較した製品を返します。そのため、[!DNL Admin UI SDK]で構築されたカスタムの「注文を作成」ページをカートに追加できます。

* `GET /V1/customers/:customerId/compare-list/items`は、顧客の比較リストの商品を返します。<!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items`は、顧客の最近比較した商品を返します。<!-- ACCS-2332 -->

`createCompareList`、`addProductsToCompareList`、`assignCompareListToCustomer`のGraphQLの突然変異は、最近ログインした顧客の商品を比較して記録するようになりました。そのため、これらの商品は管理者向け作成注文にも表示されます。<!-- ACCS-2333 -->

この機能を使用するには、[&#x200B; レポートを有効にする](https://experienceleague.adobe.com/ja/docs/commerce-admin/config/general/reports)必要があります。 [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options]に移動し、次の設定を確認します。

* **[!UICONTROL Enable Reports]**&#x200B;を&#x200B;**[!UICONTROL Yes]**&#x200B;に設定
* **[!UICONTROL Enable "Add Product To Compare List" Report]**&#x200B;を&#x200B;**[!UICONTROL Yes]**&#x200B;に設定

### 各クーポンの有効期限の設定

特定のクーポンを使用するカート価格ルールで、各クーポンコードに[有効期限](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates)を設定できるようになりました。<!-- CCSAAS-5883 -->

クーポンの有効期限を使用するには、カート価格ルールの&#x200B;**[!UICONTROL Use individual coupon expiration dates]**&#x200B;をオンにします。 このオプションは、クーポンコードを自動生成しない[!UICONTROL Specific Coupon] ルールで使用できます。

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 会社アドレス REST APIは、`GET`件の応答で`is_default`を返し、アドレスを作成または更新するときに受け入れるようになりました。<!-- USF-4552 -->

* 商品を追加する前に、`addProductsToRequisitionList` GraphQLの変異で、お客様が購買依頼リストに属していることが確認されるようになりました。<!-- CCSAAS-5854 -->

* 正常な応答を返す際に、B2B企業のREST APIが会社名と住所を切り捨てる問題を修正しました。 会社名は最大255文字までサポートされるようになりました。<!-- CCSAAS-5581 -->

* REST APIを介してカテゴリを移動すると成功が返されたが、カテゴリを正しい位置に配置しなかった問題を修正しました。<!-- ACCS-2203 -->

* アドレス検証Webhookによって返されたエラーを含むアドレス検証エラーが、汎用の「アドレスを保存できませんでした」メッセージに置き換えられた問題を修正しました。<!-- CEXT-7068 -->

* `company.addresses.items.custom_attributes`がGraphQLの応答で空の配列を返す問題を修正しました。<!-- USF-4541 -->

* 新しく作成された会社のデフォルトユーザーの役割に、会社のアドレスを表示する権限が含まれていない問題を修正しました。<!-- USF-4556 -->

* 管理者ユーザーが出品者支援の購入セッションを終了した後、顧客がログインできない問題を修正しました。<!-- USF-4160 -->

* 在庫の戻り通知メールと価格通知メールの製品リンクで間違ったURLが使用される問題を修正しました。<!-- ACCS-2347 -->

* [!DNL Commerce Admin]でのWebhookの編集または削除が失敗する可能性がある問題を修正しました。<!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年12月 – リリース #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年12月2日に実稼動環境に対して以下の項目がリリースされました。

>[!BEGINSHADEBOX]

### カスタムメールのコピーを送信する

[`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) REST エンドポイントは、オプションの`ccEmails`および`bccEmails`配列を受け入れて、メールのコピーを追加の受信者に送信できるようになりました。<!-- ACCS-2225 -->

### RESTを通じて在庫ソースを指名する

次の新しい管理者REST エンドポイントは、[&#x200B; ソースの指名](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination)と可用性の機能を提供します：<!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources`と`PUT /V1/carts/:cartId/nominated-sources`は、カートの各項目に対して指定された在庫ソースを読み取って設定します。
* `GET /V1/inventory/source-availability`は、ストアのソースごとの可用性を返します。
* `GET /V1/inventory/stock-availability`は、店舗の在庫レベルの販売可能な数量を返します。

### カスタムカートの商品価格をリセット

アイテムを削除して再追加することなく、カートのアイテムから[&#x200B; カスタム価格](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)を削除できるようになりました。 `PUT /V1/carts/:cartId/items/:itemId` リクエストで`reset_custom_price`拡張機能の属性を`true`に設定します。<!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### 割引から買い物かごアイテムを除外

`apply_discounts`拡張機能の属性を`POST /V1/carts/:quoteId/items`および`PUT /V1/carts/:cartId/items/:itemId`要求で`false`に設定することで、カート価格ルールの割引から個々のカート項目を除外できるようになりました。<!-- ACCS-2190 -->

### 顧客ウィッシュリストの取得

次の新しいREST エンドポイントを使用すると、[顧客ウィッシュリスト &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists)を取得できます：<!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists`は、お客様のウィッシュリストを返します。
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items`は、保存された製品オプションを含むウィッシュリスト内のアイテムを返します。

### 税金のカスタム手数料

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` Webhookから返されたカスタム料金は、課税目的で、コード `oope_custom_fee_<fee code>`のアイテムとして`plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` Webhookに送信されるようになりました。<!-- ACCS-2274 -->

### 管理画面でイベントとwebhookを検索する

[!DNL Commerce Admin]の&#x200B;**[!UICONTROL Events List]** （[!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]）および&#x200B;**[!UICONTROL Webhooks List]** （[!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]）ページには、再設計された検索可能なレイアウトがあります。 モジュール、イベント、またはWebhook名で検索し、項目を選択して、リストの横にあるペイロードスキーマ（フィールド名とタイプ）を表示し、スキーマをJSONとしてコピーできます。<!-- CEXT-6999 -->

### ストアフロント登録時に会社のアドレス帳の設定を適用する

[`createCompany` GraphQLの突然変異](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings)は、会社の作成時に会社のアドレス帳の設定（`address_book_enabled`と`custom_shipping_address_enabled`）を適用するオプションの`config`入力を受け入れるようになりました。<!-- USF-4527 -->

このオプションはデフォルトでは無効です。 これを有効にするには、[!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General]に移動し、**[!UICONTROL Allow Company Configuration on Storefront Registration]**&#x200B;を&#x200B;**はい**&#x200B;に設定します。 このフィールドは、**[!UICONTROL Allow Company Registration from the Storefront]**&#x200B;が&#x200B;**はい**&#x200B;に設定されている場合にのみ表示されます。

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* `collect_taxes` Webhookへの繰り返し呼び出しを減らすには、オプション設定を使用できます。 Adobe Commerce カスタマーサクセスマネージャーに連絡して有効にしましょう。

* `collect_taxes` Webhook ペイロードには、各項目に`is_virtual`が、動的価格バンドルの子項目に`parent_code`が含まれるようになりました。<!-- CEXT-7035, CEXT-7049 -->

* `addProductsToCart` GraphQLの突然変異が、Webhookによって返された商品価格ではなく、新しい商品の元の価格を返す可能性がある問題を修正しました。<!-- CEXT-7019 -->

* `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` Webhookが処理外の配送業者から提供された料金を削除しなかった問題を修正しました。<!-- ACCS-2251 -->

* カスタム属性を使用する際に行われた`observer.rma_save_before` Webhookの変更がRESTを通じて保存されない問題を修正しました。<!-- CCSAAS-5728 -->

* 管理者が交渉可能な見積もりを作成した後に404 エラーを返す問題を修正しました。<!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 – リリース #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年11月18日（PT）に実稼動環境に対して以下のアイテムがリリースされました。

>[!BEGINSHADEBOX]

### 製品レビュー

[製品レビュー](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews)が[!DNL Adobe Commerce as a Cloud Service]で利用できるようになりました。<!-- ACCS-2277, ACCS-432 -->

製品レビューはデフォルトでは無効になっています。 レビューを有効にするには、[!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews]に移動し、[!UICONTROL Use System Value] チェックボックスをオフにし、[!UICONTROL Enabled]を&#x200B;**Yes**&#x200B;に設定します。

[`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) GraphQL クエリを使用してレビューを取得し、[`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review)の変更を使用してレビューを作成します。

### カスタム属性

このリリースでは、カスタム属性を処理するための新しいRESTおよびGraphQL機能がいくつか導入されています。

* **クレジットメモ**
  * `GET /V1/creditmemos` REST エンドポイントで、カスタム属性値によってクレジットメモをフィルタリングできるようになりました。 `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`など、検索条件に`custom_attributes.<code>` フィールド名を使用します。<!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

* **注文**
  * 新しい`POST /V1/orders/:orderId/customAttributes` REST エンドポイントは、既存の注文にカスタム属性を追加または更新します。<!-- ACCS-2137 -->
* **返品**
  * 返品商品認証（RMA）は、返品商品に加えて、返品自体でカスタム属性をサポートするようになりました。<!-- CEXT-6925 -->
    * `/V1/returns`個のREST エンドポイントが保存され、返り値として`custom_attributes`が返されます。
    * GraphQL `Return` タイプには`custom_attributes` フィールドが含まれています。
  * リターンに`return_address` カスタム属性がある場合、Commerceは、設定されたリターンアドレスの代わりにそのアドレスを使用します。 この属性は、`/V1/returns` REST エンドポイントまたは`observer.rma_save_before` Webhookを使用して設定できます。<!-- ACCS-2184 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* `PUT /V1/system/config` REST エンドポイントを介して[!DNL AEM Assets]統合設定を保存しても、製品画像が同期されない問題を修正しました。<!-- ACCS-2282 -->

* 複数の在庫ソースが有効になっている場合に、無料ギフトカート価格ルールのギフト SKU セレクターが開かない問題を修正しました。<!-- ACCS-2208 -->

* 会社の共有カタログから商品が削除された場合、B2B バイヤーがストアフロントで発送済みの商品を返品できない問題を修正しました。<!-- ACCS-2283, AC-19727 -->

* 顧客が「会社にリンクされました」という追加の電子メールを受信する問題を修正しました。<!-- ACCS-2292, ACCS-856 -->

* 交渉可能な見積もりと見積もりテンプレートに、販売者の名前と購入者の名前を含む`created_by` GraphQL フィールドが含まれるようになりました。<!-- USF-4511 -->

* `POST /V1/customers` REST エンドポイントで400 エラーが返される問題を修正しました。<!-- CCSAAS-5786 -->

* 顧客を保存すると、変更されていないアドレスが再保存されなくなります。<!-- CCSAAS-5599 -->

* [!UICONTROL Manage Stock]がオフになっている同じ製品の同時注文が失敗する問題を修正しました。<!-- CCSAAS-5778, ACP2E-5457 -->

* 残りの請求済数量を全額返金したときに`POST /V1/invoice/:invoiceId/refund` REST エンドポイントがエラーを返す問題を修正しました。<!-- CCSAAS-5794, AC-16056 -->

* `GET /V1/products` REST エンドポイントのパフォーマンスが向上しました。<!-- CCSAAS-4664 -->

* 製品のCSV インポートで、ファイル名拡張子で終わらない画像URLがサポートされるようになりました。<!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年11月 – リリース #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年11月10日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 商品をカートに追加する際にカスタム属性を適用する

`CartItemInput.custom_attributes` フィールドでキーと値のペアの配列を指定することで、[`addProductsToCart`の突然変異](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products)を持つカート項目にカスタム属性を適用できるようになりました。<!-- ACCS-1980 -->

### 返品品目の属性の変更

新しい`observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)では、リターンを読み取り、リターンが保存される前にそのアイテムを読み取り、属性値を変更できます。<!-- ACCS-2062 -->

* ペイロードには、saveがアイテムを作成または編集する際のリターン項目が含まれます。例えば、[!DNL Commerce Admin]でリターンが作成された場合、RESTで作成された場合、または`requestReturn` GraphQLの突然変異でリターンが作成された場合です。
* Webhookは、リターンの保存の一環として実行されます。 必要なWebhookが失敗した場合、リターンは保存されません。

### 出荷から品目を除外

新しい`plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)では、サードパーティが処理するアイテムなど、新しい出荷から注文項目を除外できます。<!-- ACCS-2088 -->

### 配送先住所を含める

`POST /V1/orders`および`PUT /V1/orders/create`のREST エンドポイントを通じて作成された新しい仮想以外の注文には、[配送先住所](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders)が必要になりました。 配送先住所を持たないリクエストでは、HTTP 400 エラーが返されます。 この変更により、出荷情報のない注文が注文メールの失敗を引き起こさないようにします。<!-- CCSAAS-5351 -->

配送先住所なしで注文を作成するには：

* 注文にデジタル製品のみが含まれている場合は、`is_virtual`を`1`に設定します。
* `PUT /V1/carts/:cartId/order` エンドポイントを使用してカートから注文します。

### [!DNL AEM Assets] カテゴリ画像の取得

`CategoryInterface`および`CategoryTree`個のGraphQL型に、[!DNL AEM Assets]から割り当てられたカテゴリ画像を返す[`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) フィールドが含まれるようになりました。<!-- ACCS-2180 -->

### 顧客ストアのクレジット残高の取得

新しい[`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) REST エンドポイントは、顧客の店舗クレジット残高を返します。 このエンドポイントには[!UICONTROL Manage Store Credit Balances]権限が必要です。<!-- CCSAAS-5274 -->

### 請求項目行の合計の取得

[`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) GraphQL タイプに、請求書項目の保存済み行の小計を返す`row_total` フィールドが含まれるようになりました。<!-- USF-4460 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* GraphQL製品クエリで画像ロールなしで[!DNL AEM Assets]個の製品画像が返される問題を修正しました。 この修正の前にエクスポートされた製品の画像の役割を復元するには、[製品データフィードを再同期します](https://experienceleague.adobe.com/ja/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)。<!-- ACCS-2180 -->

* 注文項目にカスタムオプションが含まれている場合に、GraphQLの注文応答で`selected_options`に色やサイズなどの設定可能な商品オプションが見つからない問題を修正しました。<!-- CCSAAS-5722 -->

* 会社が無効になっているweb サイトで、会社のアドレス帳ルールが会社のユーザーに適用される問題を修正しました。<!-- ACCS-2138 -->

* 変更された配送先住所を使用して注文を編集すると、`POST /V1/orders/:orderId/edit/start` REST エンドポイントで404 エラーが返される問題を修正しました。<!-- ACCS-2220 -->

* オプションの返品項目カスタム属性が空の値で送信されたときに`requestReturn` GraphQLの変更が失敗する問題を修正しました。<!-- CCSAAS-5628 -->

* [!UICONTROL Update attributes]個の一括処理の後に製品が削除された場合に、在庫処理が停止する可能性がある問題を修正しました。<!-- CCSAAS-5713 -->

* カート放棄リマインダーメールで追加のリマインダーメールが送信される問題を修正しました。<!-- CCSAAS-5707 -->

* 価格と入荷アラートメールが送信されない問題を修正しました。<!-- ACCS-2268 -->

* `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` Webhookで`custom_attributes`を省略できる問題を修正しました。<!-- CEXT-6870, CEXT-6959 -->

* プロセス外の合計コレクターを使用すると、`addProductsToCart` GraphQLの突然変異でエラーが返される問題を修正しました。<!-- ACCS-2263, CEXT-6986 -->

* 設定可能な商品が買い物かごから削除された後、GraphQLの買い物かごのクエリと変更でエラーが返される問題を修正しました。<!-- CCSAAS-5721 -->

* 多数の保存されたアドレスを持つ顧客の保存または取得がタイムアウトする問題を修正しました。<!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 – リリース #3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年10月28日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 注釈メールを注文するためのカスタム変数の追加

`observer.email_order_comment_set_template_vars_before` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)が利用できるようになりました。 このツールを使用すると、電子メールがレンダリングされる前に、注文コメントメールでテンプレート変数を追加または変更できます。<!-- ACCS-2087 -->

### 店舗クレジットの返金

[`POST /V1/creditmemo/refund` REST エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit)は、お客様の店舗クレジットにクレジットメモの全部または一部を返金するオプションの`extension_attributes.refund_to_store_credit_amount` フィールドを受け入れるようになりました。<!-- ACCS-2068 -->

2つの[新しい管理者役割の権限](https://experienceleague.adobe.com/ja/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources)により、ストアクレジットへのアクセスが制御されます：<!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### 取引メールの送信

[!DNL Adobe I/O Events]で次のイベントを購読し、[!DNL App Builder]を使用してサードパーティの電子メールプラットフォームからトランザクションメールを送信できるようになりました：<!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` – お客様に会社割り当てメールが送信されます。 ペイロードには、会社と顧客の詳細が含まれます。
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` – 注文は実店舗での受け取り準備完了としてマークされます。
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` – 発注が拒否されました。

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 新しい注文、請求書、および発送が[!DNL Commerce Admin]のセールスグリッドに表示されるまでに時間がかかる場合がある問題を修正しました。<!-- ACCS-2122 -->

* 製品を保存すると、関連製品の販売可能数量が0に設定される問題を修正しました。<!-- ACCS-2139 -->

* カテゴリの割り当てがない商品が、適切なカテゴリ権限を持たずにGraphQLを通じてカートに追加される問題を修正しました。<!-- CCSAAS-5560 -->

* カテゴリを移動すると、重複したカテゴリが作成される可能性がある問題を修正しました。<!-- MDEE-1473 -->

* `/V1/products/external-media` REST エンドポイントが失敗した問題を修正しました。<!-- ACCS-1776 -->

* `credit_comment` フィールドが空でない場合、`PUT /V1/companyCredits/:id` REST エンドポイントが400 エラーを返す問題を修正しました。 コメントが保存されました。<!-- ACCS-2141 -->

* PHPの非推奨化、注意、および警告により、リクエストが失敗することはなくなりました。 これらのメッセージはログに記録され、リクエストは完了します。<!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 – リリース #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年10月20日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### カスタム国別リージョンの管理

新しい[REST API エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions)を使用すると、統合で、既定の地域データでカバーされていない国の州や県などのカスタム地域を管理できます。

既定（システム）の地域は変更または削除できません。 これらのエンドポイントには[!UICONTROL Manage Country Regions]権限が必要です。<!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` – 国の地域を一覧表示して検索します。
* `POST /V1/directory/countries/:countryId/regions` - 1回のリクエストで最大500個のカスタム領域を作成します。 いずれかのリージョンで検証に失敗した場合、リージョンは作成されません。
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - カスタム領域を更新します。
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - カスタム領域を削除します。

### 顧客アドレスイベントの購読

統合機能は、[!DNL Adobe I/O Events]を通じて次のイベントを購読し、登録済みの顧客アドレス帳への変更を同期できるようになりました。 ゲストチェックアウトアドレスは、これらのイベントをトリガーしません。<!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` – 顧客アドレスが削除されました。
* `observer.customer_address_save_commit_after` – 顧客アドレスが作成または更新されました。

### アップロードされたファイルとインポートされたファイルの検証

事前署名済みのアップロード URLをリクエストする際に、オプションのSHA-256 チェックサムを指定できるようになりました。 ファイルをアップロードするときに、`x-amz-checksum-sha256` ヘッダーに同じ値を送信します。<!-- ACCS-1464 -->

* GraphQL - [`initiateUpload`変異](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation)への入力として`checksum_sha256` フィールドを指定します。
* REST - `checksumSha256` フィールドで新しい[`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) エンドポイントを使用します。

### 注文編集チェーン全体で注文合計を表示

`Customer` GraphQL タイプに、注文編集チェーンのすべての注文の集計された合計を返す`chain_totals(filter: CustomerChainTotalsFilterInput)` フィールドが含まれるようになりました。 `original_number`を含むチェーン内の任意の注文番号でフィルタリングします。 `eq`条件のみがサポートされています。 このフィールドでは、デフォルトで無効になっている`original_number`注文フィルターと同じ機能フラグが使用されます。<!-- ACCS-1443 -->

[!DNL Commerce Admin]は、[!UICONTROL Order Chains] グリッド （[!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]）および受注チェーンの詳細ビューの[!UICONTROL Order Chain Totals]概要に、受注編集チェーン全体の統合合計を表示することもできます。

これらのフィールドを有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### 在庫レベルの在庫状況の確認

新しい[`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) GraphQL クエリでは、最大100 SKUの在庫レベルの空き状況が返されます。<!-- ACCS-2079 -->

>[!IMPORTANT]
>
>このリリースには、[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability) GraphQL クエリの変更が含まれています。
>
>* `is_saleable`と`backorder_message`のフィールドが`sourceAvailability`から削除されます。 代わりに`stockAvailability` クエリからリクエストしてください。

### 製品フィードの在庫と数量

商品フィードは、在庫とカートの数量の設定を`ac_inventory` カスタム製品属性を通じて書き出し、税区分と属性を`ac_tax_class`および`ac_attribute_set` カスタム製品属性を通じて設定できるようになりました。<!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

これらの外部エンドポイントが変更されたため、[&#x200B; データフィードを手動で再同期する必要があります](https://experienceleague.adobe.com/ja/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports)。


### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* [!DNL AEM Assets]がビジュアライゼーションオーナーである場合に、GraphQLでカテゴリーイメージが返されない問題を修正しました。<!-- ACCS-1943 -->

* [!DNL AEM Assets]の使用時にカテゴリを作成するとエラーが返される問題を修正しました。<!-- CCSAAS-5562 -->

* ギフトレジストリの共有メールが送信できなかった問題を修正しました。<!-- CCSAAS-5312 -->

* 消費税名をリクエストする際に`placeOrder` GraphQLの変更がエラーを返す場合がある問題を修正しました。<!-- CCSAAS-5569 -->

* 属性オプションに削除されたストアのラベルがある場合やラベルがない場合に、製品フィードの同期が停止する問題を修正しました。<!-- ACCS-2097 -->

* `PUT /V1/carts/:cartId/order`を通じて作成されたカートからの注文が、支払いの承認後に失敗する問題を修正しました。<!-- ACCS-2091, PAY-6857 -->

* [!DNL Commerce Admin]で顧客のショッピングカートから注文を作成すると、支払い承認合計が変更され、顧客のストアフロントカートからアドレスが削除される問題を修正しました。<!-- ACCS-2100 -->

* 同じカートから注文が行われている間に、REST APIを介して配送割引を適用または削除すると、再試行可能なエラーが返されるようになりました。<!-- ACCS-2077 -->

* 製品の保存イベント （`observer.catalog_product_save_commit_after`および`observer.catalog_product_save_after`）に、製品リンクが追加、更新、または削除されたときに、現在の関連、アップセル、およびクロスセル製品が含まれるようになりました。<!-- ACCS-2049 -->

* `/V1/returns`のREST エンドポイントは、カスタム属性を保存して返すようになりました。<!-- CCSAAS-5588 -->

* `CartAddressInput` GraphQL入力で`telephone` フィールドが必要になる問題を修正しました。これにより、チェックアウト時に配送方法が表示されない可能性があります。<!-- ACCS-1944 -->

* 日付範囲を持つ特別価格が、web サイトのタイムゾーンではなくデフォルトのタイムゾーンを使用して書き出される問題を修正しました。<!-- ACCS-2101 -->

* GraphQLを通じて行われた注文について、送料と税金が正しく処理されない問題を修正しました。<!-- ACCS-1995 -->

* Web サイト スコープで[!UICONTROL Company]と[!UICONTROL Shared Catalog]を有効にできない問題を修正しました。<!-- ACCS-1999 -->

* 子製品が設定可能な属性に空の値を持つ場合に、一部の設定可能な製品がカタログへの同期を停止する問題を修正しました。<!-- ACCS-2107 -->

* アイテムの状態、解決、または理由が設定されていない場合に、返されたアイテムがリストされていない状態で[!UICONTROL New Return]件のメールを送信できる問題を修正しました。<!-- CCSAAS-5585 -->

* [!DNL Commerce Admin]の[!UICONTROL Catalog] > [!UICONTROL Categories] ページで、入力タイプのないカテゴリ属性を持つストアの読み込みに失敗する問題を修正しました。<!-- CCSAAS-5582 -->

* [!UICONTROL Global] スコープを[!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]で開くことができなかった問題を修正しました。<!-- CCSAAS-5583 -->

* 製品価格またはステータスを編集する権限を持たない管理者ユーザーが[!UICONTROL Add Product] ページを開けない問題を修正しました。<!-- CCSAAS-5584 -->

* マルチストアモードで税率フォームを開くことができなかった問題を修正しました。<!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年10月 – リリース #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年10月7日（PT）に本番環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 配送料Webhookで会社の詳細にアクセスする

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` Webhook ペイロードには、カートの`company_id`と会社のカスタム属性が含まれるようになりました。そのため、[!DNL App Builder]の出荷統合では、[!DNL Commerce]に電話しなくても、送料無料などの実施要件を判断できます。 Webhookの[!UICONTROL Hook Fields]設定の`rateRequest.company` フィールドをマッピングします。<!-- CCSAAS-5485 -->

### RESTでのカタログ価格ルールの管理

新しい[REST API エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules)を使用すると、統合で[&#x200B; カタログ価格ルール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)をプログラムで管理および検索できます。<!-- ACCS-1621 -->

次のエンドポイントは`Magento_CatalogRule::promo_catalog`権限によって保護され、管理カタログの価格ルール画面も保護されます。 このエンドポイントを使用するには、管理者または統合レベルのアクセス権が必要です。

* `GET /V1/catalogPriceRules/metadata` – 許可されている割引アクションと条件属性を、その演算子と値ソースとともに検索します。
* `GET /V1/catalogPriceRules/search` – 標準の検索条件（フィルター、並べ替え、ページング）を使用してルールを一覧表示および検索します。
* `GET /V1/catalogPriceRules/:ruleId` – 完全な条件ツリーを含む1つのルールを取得します。
* `POST /V1/catalogPriceRules` - ルールを作成します。
* `PUT /V1/catalogPriceRules/:ruleId` - ルールを更新します。 変更するフィールドのみを送信します。
* `DELETE /V1/catalogPriceRules/:ruleId` - ルールを削除します。

### reCAPTCHAで事前署名済みアップロードを保護する

事前署名済みファイルのアップロードを保護するために、[`initiateUpload` GraphQLの突然変異](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload)に[!DNL Google reCAPTCHA]の検証を必要とできるようになりました。 [!DNL Admin]でこの設定を有効にするには、[!UICONTROL **Stores**] > [!UICONTROL **Configuration**] > [!UICONTROL **Security**] > [!UICONTROL **Google reCAPTCHA Storefront**]&#x200B;で&#x200B;[!UICONTROL **Enable for Presigned Upload**]&#x200B;に移動します。<!-- CCSAAS-5490 -->

### RESTを使用した返品用のカスタム属性の作成

`/V1/returns`のREST API エンドポイントは、返品時（RMA）のカスタム属性を受け入れるので、注文管理システムなどのバックエンド統合では、ストアフロント GraphQL APIを使用せずに返品フィールドを同期できます。

`/V1/media/initiate-upload`および`finish-upload` フローのキーを使用して、ファイルと画像の属性値を設定します。<!-- CCSAAS-5502 -->

### ゲスト会社登録の制限

新しい設定オプションを使用すると、未認証のゲストユーザーが`createCompany` GraphQLの変更を通じてストアフロントから会社を登録することを防ぐことができます。

このオプションは[!DNL Commerce Admin]では利用できません。 これを有効にするには、[`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) REST API エンドポイントを使用して`btob/company/restrict_guest_company_registration`設定フラグを`1`に設定します。

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

有効にすると、[!DNL Commerce]は`createCompany`の突然変異と`isCompanyEmailAvailable` クエリの両方からゲスト呼び出しをブロックします。<!-- ACCS-1823 -->

### GraphQLを使用した注文の監査

`CustomerOrdersFilterInput` GraphQL入力オブジェクトは、order-edit チェーン内の任意の注文番号でフィルタリングできる`original_number` フィールドをサポートするようになりました。 応答は、元の注文と、その後の編集から作成されたすべての注文を単一のチェーンとして返し、RESTの`order_original_id` フィルターと一致します。<!-- ACCS-1442 -->

この機能を有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### カタログ価格ルールを日時ごとにスケジュール

[&#x200B; カタログ価格ルール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog)が[!DNL Commerce Admin]で開始または終了する時間帯を設定できるようになりました。<!-- ACCS-1762 -->

### Adobe REST APIを使用したカスタム配送割引の適用

カートの価格ルールに適合しない場合は、管理者REST APIを介して任意の[配送割引](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts)をカートに適用できるようになりました。

`POST /V1/carts/:cartId/shipping-discount`を使用して割引を設定します。 このエンドポイントを使用するには、管理者または統合レベルのアクセス権が必要です。<!-- ACCS-1156 -->

### カート商品をカスタム価格で追加

標準のカート項目REST エンドポイント （`POST /V1/carts/:cartId/items`および`PUT /V1/carts/:cartId/items/:itemId`）に`custom_price`拡張機能の属性を追加して、カート項目[&#128279;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price)に カスタム価格を設定できるようになりました。 カスタム価格を設定するには、管理者または統合トークンを指定する必要があります。 価格がマイナスのリクエスト、または動的価格設定のバンドル製品など、サポートされていない製品タイプのリクエストは拒否されます。<!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

`GET /V1/carts/:cartId`および`GET /V1/carts/:cartId/items` エンドポイントも`custom_price`値を返します。

### 管理者作成のカートをストアフロントカートから分離する

デフォルトで無効になっているオプトイン機能は、管理者と統合機能がREST APIを通じて作成できるカートを、顧客のアクティブなストアフロントカートから分離します。 有効にすると、`POST /V1/customers/:customerId/carts`は常に、管理者と統合呼び出し担当者が買い物客のストアフロントカートを変更することなく、カート REST エンドポイントを通じて管理できる新しい非アクティブなカートを作成します。<!-- ACCS-1153 -->

有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

### サードパーティプラットフォームを通じてトランザクションメールを送信する

新しいイベントを使用すると、[!DNL Salesforce Marketing Cloud]などのサードパーティのメールプラットフォームから[!DNL App Builder]を通じてトランザクションメールを送信できます。 [!DNL Adobe I/O Events]を通じて次のイベントを購読します：<!-- ACCS-1929 -->

* `observer.customer_balance_save_after` – 店舗のクレジット残高が保存されます。 `notify_by_email`が`1`に等しい購読ルールを追加して、店舗ごとに1つのイベントのクレジット通知メールを受信します。
* `observer.giftcard_item_email_send_after` – 注文商品のギフトカードの電子メールが送信されます。 ペイロードには、商品のすべてのギフトカードコードが含まれています。
* `plugin.customer.api.account_management.activate` – 顧客がアカウントを確認します。
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` – 交渉可能な見積もりが拒否されました。

### 一括API制限

[Bulk API](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints)では、リクエストごとにエンティティの最大数が適用されるようになりました。 制限を超えるリクエストはエラーを返します。 [構成参照](https://experienceleague.adobe.com/ja/docs/commerce-admin/config/general/bulk-api)の設定不可[!UICONTROL Maximum Entities Per Bulk Request] フィールドに制限が表示されます。 詳しくは、[API セキュリティ &#x200B;](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints)を参照してください。<!-- ACCS-703 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* Adobe I/O Runtime `X-OW-EXTRA-LOGGING` ヘッダーを`on`に設定したWebhookを作成または編集すると、[!DNL Commerce Admin]に警告が表示されるようになりました。 ヘッダーはデバッグ用に作成されており、実稼動環境では推奨されません。<!-- CCSAAS-5486 -->

* 事前署名済みのS3 アップロード URLを介してアップロードされたファイルに、マルウェアのスキャンが追加されるようになりました。<!-- ACCS-1463 -->

* 商品の販売可能数量が過小報告される可能性があり、買い物かごへの追加、REST、GraphQLの在庫確認が誤ってブロックされる可能性がある問題を修正しました。<!-- ACCS-1908 -->

* [!DNL Commerce Admin]顧客グリッドに、会社に属するB2B顧客の重複した行が表示される問題を修正しました。<!-- ACCS-1143 -->

* [!DNL AEM Assets]統合設定を保存してもテナントが登録されない問題を修正しました。<!-- ACAP-1317 -->

* 特別価格が有効期限を超える可能性がある問題を修正しました。<!-- CCSAAS-5499 -->

* 保留中のリターンで[!UICONTROL Return Items] グリッドの読み込みに失敗する問題を修正しました。<!-- CCSAAS-5514 -->

* カートに在庫切れの商品が含まれている場合に、カートの価格または合計を要求するとエラーが返される問題を修正しました。<!-- CEXT-6776 -->

* 見つからないSKUを見つけようとすると、在庫消費者がメッセージキューを圧倒する可能性がある問題を解決しました。<!-- ACCS-1976 -->

* `customerDownloadableProducts` GraphQL クエリは、外部URLで設定されたダウンロード可能な製品のファイルメタデータを返すようになりました。そのため、ストアフロントでは、ファイルの種類と、アセットを開くかダウンロードするかを判断できます。<!-- ACCS-1735 -->

* `sourceAvailability` GraphQL クエリで、B2B共有カタログとカテゴリの権限が適用されるようになりました。買い物客は、表示が許可されている商品に対してのみ、ソースごとの在庫を受け取ることができます。<!-- ACCS-1888 -->

* ウェルカムメール リンクからパスワードを設定できず、新しく作成された顧客が[!DNL Commerce Admin]顧客グリッドに表示されない問題を修正しました。<!-- ACCS-1979 -->

* 注文編集REST APIで編集された注文が、誤った価格の商品を保存する可能性がある問題を修正しました。<!-- ACCS-1982 -->

* 会社の共有カタログから削除された製品がストアフロントに表示されたままになり、カートからサイレントにドロップされる問題を修正しました。<!-- CCSAAS-5544 -->

* 顧客グループに対して拒否されたカテゴリ内の共有カタログ製品がストアフロントに表示されたが、カートに追加できなかった問題を修正しました。 カテゴリ拒否の権限が、共有カタログのメンバーシップよりも優先されるようになりました。<!-- CCSAAS-5549 -->

* GraphQLを通じて注文を行うと、送料の税金項目にタイトルがない場合にエラーが返される問題を修正しました。<!-- CCSAAS-5552 -->

* `GET /V1/customers/:customerId/companyRoles` REST エンドポイントが会社管理者に対して空の権限を返す問題を修正しました。<!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 – リリース #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年9月22日に実稼動環境に追加された項目は次のとおりです。

>[!BEGINSHADEBOX]

### リターンリクエストにファイルと画像を添付

ストアフロント [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) GraphQLのミューテーションを通じて返品リクエストを送信する際に、ファイルと画像をアップロードできるようになりました。 [`initiateUpload`の変異](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation)を使用してファイルをアップロードし、返されたキーを返品項目のカスタム属性に割り当てます。<!-- CCSAAS-5410 -->

### 在庫ソースの外観の管理

各インベントリソースには、[!DNL Commerce Admin] （[!UICONTROL **ストア**] > [!UICONTROL **インベントリ**] > [!UICONTROL **ソース**]）の[&#x200B; ソース編集ページ &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/inventory/sources/sources-add)で&#x200B;[!UICONTROL **ストアフロントで表示できる**] トグルが含まれるようになりました。 [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL クエリは、表示されているようにフラグを設定したソースに対してのみ在庫情報を返します。 ソースはデフォルトで非表示になっています。<!-- ACCS-1645 -->

### マルチソースの配送をガイド

注文に異なる在庫ソースにノミネートされた商品が含まれている場合、[!DNL Commerce Admin] [!UICONTROL **Sourceの選択範囲**] ページで、各商品に適切なソースを選択する方法が自動的にガイドされるようになりました。<!-- ACCS-1832 -->

### ストアフロントのソースの可用性の詳細をクエリします

[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL クエリで、ストアフロントの追加情報が返されるようになりました。

* 各ソースには`name`と`is_pickup_location_active` フラグが含まれているため、ストアフロントではソース名を表示し、アクティブな実店舗の受け取り場所を特定できます。<!-- ACCS-1614 -->

* `SourceAvailability` タイプには`is_saleable`と`backorder_message` フィールドが含まれるようになりました。そのため、ストアフロントでは、物理的な在庫ではなく、真の販売可能性に関する[!UICONTROL Add to Cart]をゲートできます。<!-- ACCS-1858 -->

### 顧客の権限の取得

新しい[!DNL Commerce] REST エンドポイント （`GET /V1/customers/:customerId/companyRoles`）は、顧客に割り当てられたすべての会社の役割と権限を返します。 GraphQL `CompanyBasicInfo` タイプには、`role_id`、`role_name`、および権限データも含まれるようになりました。これにより、統合は、1回のリクエストで、関連するすべてのアカウントでユーザーの会社ロールの割り当てを取得できます。<!-- ACCS-1617 -->

### 請求書を購読するwebhookを保存

`observer.sales_order_invoice_save_after` Webhookでは、請求書を保存した後にロジックを実行できます。<!-- CEXT-6706 -->

### 候補のソース情報を表示

注文に在庫ソースが指定された品目が含まれている場合、注文ビューページおよび出荷ソース選択画面でそれらの品目にラベルが付けられるようになりました。これにより、加盟店は正しいソースから注文を処理できます。<!-- ACCS-941 -->[!DNL Commerce Admin]

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 多数の共有カタログに関する問題を防ぐために、カートとチェックアウト層の価格読み込みを最適化しました。<!-- ACCS-1150 -->

* ファイル属性の変更が尊重されない問題を修正しました。<!-- CCSAAS-5395 -->

* 製品の上書きデータに一貫性がない場合がある問題を修正しました。<!-- ACCS-1844 -->

* 同時REST API要求が断続的に401 エラーを引き起こす可能性がある問題を修正しました。<!-- CCSAAS-5417 -->

* カート価格ルールの開始日または終了日が、明示的な時間が設定されていないときに予期せず機能する問題を修正しました。<!-- ACCS-1856 -->

* カート価格ルールが存在しない開始日または終了日を受け入れた問題を修正しました。<!-- ACCS-1902 -->

* [!UICONTROL Catalog]設定を保存できない問題を修正しました。<!-- CCSAAS-5436 -->

* インポート API （`POST /V1/import/json`）に対して同時リクエストを行う際に発生する可能性がある問題を修正しました。<!-- ACCS-1053 -->

* 指定された在庫ソースを持つ製品について、販売可能な数量が在庫状況を過剰に報告する可能性がある問題を修正しました。<!-- ACCS-1103 -->

* 注文コメント API （`POST /V1/orders/{id}/comments`）で大文字と小文字が区別されない問題を修正しました。<!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## 2026年9月 – リリース #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年9月8日にプロダクションに公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Serviceを2.4.9に更新

[!DNL Adobe Commerce as a Cloud Service]には、[!DNL Adobe Commerce] バージョン 2.4.9からのすべての変更が含まれるようになりました。

詳しくは、[Adobe Commerce 2.4.9 リリースノート &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-operations/release/notes/adobe-commerce/2-4-9)を参照してください。

### REST APIを使用してサンドボックスと実稼動設定を同期する

新しい[`GET`および`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config)のREST API エンドポイントを使用すると、次のようなCommerce システム設定値を読み取り、更新できます。

* 店舗情報
* 送料と税金の設定
* お支払い方法の設定
* B2Bと企業の設定

これらのエンドポイントを使用すると、管理者は[!DNL Commerce Admin]を手動で再設定するのではなく、プログラムによって環境間で設定を同期できます。 サンドボックス環境で`GET /V1/system/config`を実行してから、以前に取得したサンドボックス設定で`PUT /V1/system/config`を実行すると、サンドボックスから実稼動環境に設定変更を同期できます。<!-- ACCS-607, CCSAAS-5346 -->

### GraphQLを通じて、在庫状況を照会します

新しい[`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) GraphQL クエリでは、1つ以上のSKUについてソースごとの在庫状況が返されるため、商品ページやカテゴリーページなどのストアフロントでは、各在庫ソースの正確な在庫情報を表示できます。

[Sourceごとの&#x200B;**可用性**](https://experienceleague.adobe.com/ja/docs/commerce-admin/inventory/configuration/global-options)を有効にします。<!-- ACCS-933 -->

### GraphQLによる永続的なウィッシュリストおよびアカウント共有設定の読み取り

[`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) GraphQL クエリで`persistent_enabled`、`persistent_shopping_cart`、`persistent_options_wishlist`、`share_customer_accounts_scope`の設定値が返されるようになったため、ストアフロントはサポートに連絡しなくてもマーチャントの永続的なショッピングカートとウィッシュリストの設定にアクセスできます。<!-- USF-4051 -->

### 商品、SKU、注文IDで顧客の注文を検索する

[`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) GraphQL入力で、注文番号、商品SKU、または商品名に一致するオプションの`search` フィールドが、指定した他のフィルターと組み合わせてサポートされるようになりました。<!-- USF-4290 -->

### APIを介してカスタムメールテンプレートを更新および削除する

新しい`PUT`および`DELETE` [&#x200B; カスタムメール &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) テンプレートエンドポイントを使用すると、統合でカスタムメールテンプレートを更新および削除できます。<!-- CCSAAS-5091 -->

### REST APIを使用した製品オプショングループと識別子の表示

`GET /V1/products/:sku/options` REST呼び出しでは、各オプションの`group`および`option_uids` フィールドが返され、GraphQLを通じて既に使用できる識別子と一致するようになりました。<!-- ACCS-1370 -->

### 新しい共有カタログイベント

次の共有カタログイベントが、[!DNL Adobe I/O Events]を使用して購読できるようになりました：<!-- ACCS-1532 -->

* カテゴリ割り当て（`observer.shared_catalog_assign_categories`）
* カテゴリの割り当て解除（`observer.shared_catalog_unassign_categories`）
* 会社の割り当て（`plugin.magento.shared_catalog.api.company_management.assign_companies`）
* 会社の割り当て解除（`plugin.magento.shared_catalog.api.company_management.unassign_companies`）
* 会社unassign-all （`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`）
* 共有カタログの保存（`plugin.magento.shared_catalog.api.shared_catalog_repository.save`）
* 共有カタログの削除（`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`）

### 発注、見積、返品に関して自社の住所を使用する

会社のアドレス帳は、追加のB2B ワークフローと統合されるようになりました。 共有アドレス帳を使用する企業は、次の場所で企業範囲の一貫したアドレスを確認できます。

* 発注
* 今すぐ購入
* ギフトレジストリ
* 並べ替え
* 返品/RMA
* 請求書
* 発送数
* クレジットメモ
* 交渉可能な引用符
* 見積もりテンプレート

GraphQLの変異やREST エンドポイントなどの詳細については、[Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20)を参照してください。

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### [!DNL AEM Assets]でストアビューから画像を非表示にする

[!DNL AEM Assets]統合で`hiddenStoreViews` パラメーターがサポートされるようになったため、インポートされた画像を特定のストアビューで非表示としてスコープできます。 これにより、異なる地域やデモグラフィックのストアフロントに、異なる製品イメージを表示することができます。<!-- ACAP-1308 -->

### web サイトの範囲でPayPal アカウントをオンボーディングする

販売者は、Web サイトの範囲で別のPayPal アカウントのオンボーディングを[!DNL Commerce Admin]から直接セルフサービスで行えるようになりました。 支払いサービスホームに、支払い方法の管理者設定ページにリダイレクトするweb サイト **ボタンの別のPayPal アカウントを**&#x200B;接続できるようになりました。 詳しくは、[Web サイトの別のPayPal アカウントを接続する](https://experienceleague.adobe.com/ja/docs/commerce/payment-services/configure/connect-website-account)を参照してください。<!-- PAY-6961 -->

### 無料のギフトカート価格ルール

[**無料ギフト** カート価格ルール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift)が、ストアフロントの[!DNL Commerce Admin]で利用できるようになりました。
<!-- AC-17678 -->

このルールを使用すると、ルール条件が満たされたときに、無料のギフト商品をカートに追加できます。 ルールで選択が必要な場合、買い物客は、新しい[`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift) GraphQLの突然変異を使用してギフト SKUを選択できます。この機能では、設定可能なギフト商品とバンドル ギフト商品をサポートしています。

### 日時ごとにカート価格ルールをスケジュール

[&#x200B; カート価格ルール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information)を[!DNL Commerce Admin]で開始または終了する時刻を設定できるようになりました。 「カート価格ルール」グリッドにはスケジュールされた時間が表示され、REST APIはルールを午前0時に設定するのではなく、`from_date`と`to_date`に送信された時間を尊重します。<!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### 注文履歴に注文編集を記録する

>[!IMPORTANT]
>
>この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

注文が編集されると、Commerceは、新しい注文の履歴に人間が読み取れるコメントを追加して、置き換えられた注文に対して変更された内容を要約できるようになりました。<!-- ACCS-1157 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 登録済みのお客様の電子メールを使用してゲスト注文を行った場合に発生する可能性がある問題を修正しました。<!-- CCSAAS-5313 -->

* データの書き出しが繰り返し実行され、リソースの問題が発生する可能性がある問題を修正しました。<!-- CCSAAS-5275 -->

* [!DNL AEM Assets]統合でのGraphQL media gallery ラベルのフォールバックの問題を修正しました。<!-- ACAP-1308 -->

* チェックアウトのレンダリングに影響を与える可能性のある[!DNL PayPal]個のSDK パラメーターに関する問題を修正しました。<!-- PAY-6961 -->

* サポートされていない[!DNL Payment Services]支払い方法がチェックアウト時に表示される問題を修正しました。<!-- PAY-6976 -->

* 共有カタログカテゴリや会社割り当てイベントなど、配列値のフィールドを持つイベントペイロードに、想定されるデータではなく空のオブジェクトが含まれる場合がある問題を修正しました。<!-- CEXT-6554 -->

* 複数の検索可能な顧客または顧客アドレス属性を設定すると、表示エラーが発生する可能性がある問題を修正しました。 上限に達すると、顧客グリッドに通知が表示されます。<!-- CCSAAS-5303 -->

* カテゴリーデータ書き出しフィードでカテゴリ画像URLが破損する問題を修正しました。<!-- ACCS-1571 -->

* 異なる共有カタログ間で製品を同時に割り当てまたは割り当て解除すると、断続的に失敗する可能性がある問題を修正しました。<!-- CCSAAS-5287 -->

* 検索オプションで&#x200B;**使用**&#x200B;を「いいえ」に設定すると、属性はグリッド列として表示されますが、16列の制限にはカウントされません。<!-- CCSAAS-5370 -->

* 管理者のナビゲーションに影響を与える可能性がある問題を解決しました。<!-- CCSAAS-5232 -->

* 空のカートがゼロ以外の合計を報告する場合がある問題を修正しました。<!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## 2026年8月 – リリース #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年8月12日にプロダクションに公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 請求書支払いのイベントの購読

請求書支払いが記録されると、新しい`observer.sales_order_invoice_pay` イベントが発行されるので、統合は請求書のステータス変更をポーリングする代わりにイベントを購読できます。<!-- CEXT-5983 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* GraphQLを介して顧客の割り当てられた会社を取得する際に時間がかかる場合がある問題を修正しました。<!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## 2026年7月

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

2026年7月28日現在、実稼動環境では次の項目を利用できます。

>[!BEGINSHADEBOX]

### RESTを使用した注文の編集

>[!IMPORTANT]
>
>この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

新しい[REST API エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)は、[!DNL Commerce Admin] [!UICONTROL **注文を編集**]&#x200B;機能をレプリケートし、統合がプログラムで注文を編集できるようにします。

| メソッド | エンドポイント | 説明 |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | 注文を新しい編集可能なカートにコピーし、カート IDを返します。 |
| `POST` | `/V1/orders/{orderId}/edit/submit` | 変更したカートを新しい注文として送信し、元の注文をキャンセルします。 |

`edit/start`を呼び出した後、標準カート REST エンドポイントを使用して返されたカートを変更し、`edit/submit`を呼び出します。 新しい注文は、カートを通じて上書きしない限り、元の注文の支払い方法を継承し、キャンセルされた元の注文のリンクされた代替品として作成されます。 両方のエンドポイントには`Magento_Sales::actions_edit` ACL リソースが必要です。<!-- ACCS-1284 -->

### 会社ごとの注文と請求書のフィルタリング

`GET /V1/orders`および`GET /V1/invoices`のREST API エンドポイントで、`company_id`および`company_name`によるフィルタリングがサポートされるようになりました。これにより、B2B統合で1回のリクエストで特定の企業の注文または請求書を取得できるようになりました。<!-- ACCS-1111, CCSAAS-5076 -->

### ファイルごとにより多くのクーポンコードをインポート

ファイルごとの一括クーポンの読み込み上限は、Adobe Commerce カスタマーサクセスマネージャーに連絡するか、サポートチケットを作成することで調整できます。<!-- CCSAAS-5176 -->

### APIを介したカスタムメールテンプレートの管理

次の新しいREST API エンドポイントを使用すると、統合で[&#x200B; カスタムメールテンプレート &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)のリスト、取得、作成が可能になります。

| メソッド | エンドポイント | 説明 |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | カスタムメールテンプレートを一覧表示し、各テンプレートのID、コード、件名、タイプを返します。 |
| `GET` | `/V1/custom-email/templates/{id}` | 本文とスタイルを含む単一のテンプレートを取得します。 |
| `POST` | `/V1/custom-email/templates` | カスタムメールテンプレートを作成し、サーバーに割り当てられたIDを返します。 |

IDを手動で検索する代わりに、`POST /V1/custom-email/send` エンドポイントで返されたテンプレート IDを使用します。

すべての`custom-email` エンドポイントには、`Marketing > Communications > Email template` [役割リソース &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources)へのアクセスが必要です。<!-- CCSAAS-5089, CCSAAS-5090 -->

### REST APIを使用してフルオーダー順序を管理します

>[!IMPORTANT]
>
>この機能は実験的な機能であり、Adobe Commerce カスタマーサクセスマネージャーに連絡するか、サポートチケットを作成して有効にする必要があります。

新しい[`orderChain` REST API エンドポイント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/)を使用すると、統合はIDを使用して注文を変更し、編集された注文のチェーン全体を自動的に解決できます。

| メソッド | エンドポイント | 説明 |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | 注文の請求書を作成し、注文チェーン全体で請求書に品目を解決します。 |
| `POST` | `/V1/orderChain/{id}/cancel` | チェーン内の現在の注文をキャンセルします。 |
| `POST` | `/V1/orderChain/{id}/hold` | 注文を保留にします。 |
| `POST` | `/V1/orderChain/{id}/unhold` | 注文から保留を削除します。 |
| `POST` | `/V1/orderChain/{id}/emails` | 注文のメール通知を送信する。 |
| `POST` | `/V1/orderChain/{id}/comments` | 注文にコメントを追加します。 |
| `GET` | `/V1/orderChain/{id}/comments` | 注文コメントを取得します。 |
| `GET` | `/V1/orderChain/{id}/statuses` | 現在の注文ステータスを取得します。 |

請求書、出荷、クレジットメモ、返品のフィルタリングをサポートする`GET` エンドポイントで、`order_original_id`によるフィルタリングがサポートされるようになりました。 `order_original_id`でフィルタリングすると、1つの注文だけでなく、注文チェーン全体に関する詳細が返されます。 この機能をサポートするエンドポイントの例は`GET /V1/invoices`です。<!-- ACCS-1004, ACCS-1005 -->

### カスタム属性値による注文グリッドの検索

>[!IMPORTANT]
>
>この機能はデフォルトで無効になっています。 有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせいただくか、サポートチケットを作成してください。

注文カスタム属性に保存された値によって[!DNL Commerce Admin]注文グリッドをフィルタリングできるようになりました。 [!UICONTROL **カスタム属性**] フィルターは、注文グリッドフィルター行<!-- ACCS-923 -->で使用できます。

### カート商品に対してノミネートされた在庫ソースを設定します

新しい`setNominatedSourceOnCartItems` GraphQLの変異は、特定の在庫ソースをカート商品に割り当て、実店舗での受け取り（BOPIS）や実店舗からの出荷などのシナリオをサポートします。 この突然変異は`cart_id`と項目のリストを受け入れ、それぞれに`cart_item_uid`と`source_code`が付き、構造化エラーコード `UNKNOWN_SOURCE`、`SOURCE_DISABLED`、`NOT_ENOUGH_QTY`または`SKU_SOURCE_CONFLICT`が付いた`rejected_items`を返します。 カート内の各SKUは、1つのノミネートされたソースに解決され、nullまたは空の`source_code`を渡すと、ノミネーションがクリアされます。<!-- ACCS-932 -->

### リマインダールールに一致するカートのイベントの購読

新しい`observer.reminder_matched_carts` イベントは、メールリマインダールールが一致するロジックを実行し、一致したカートに関する情報を含んだ後に発行されます。 統合により、ネイティブのリマインダーメールに頼るのではなく、このイベントを購読し、マーケティングプラットフォームなどの外部システムにデータを転送することができます。<!-- CCSAAS-5173 -->

### 領域またはテンプレート別にトランザクションメールを抑制

新しい[電子メール抑制](https://experienceleague.adobe.com/ja/docs/commerce-admin/config/services/email-suppression)設定（[!UICONTROL **店舗**] > [!UICONTROL **設定**] > [!UICONTROL **Adobe サービス**] > [!UICONTROL **電子メール抑制**]）を使用すると、管理者はトランザクション電子メールの送信を選択的に停止できます。 [!DNL Commerce]機能領域（カスタマーアカウント、Order Management、返品、チェックアウト、マーケティング、B2B）またはテンプレート IDの正確なリストでメールを抑制できます。<!-- ACCS-1025 -->

### 管理画面での注文変更履歴の表示

[!DNL Commerce Admin]の注文詳細ページに、元の注文と、その後の編集を通じて作成されたすべての子注文を含む注文の完全な変更シーケンスが表示されるようになりました。 加盟店は、注文間を移動したり、キャンセルされた注文の表示を切り替えたり、関連するすべての請求書、出荷、クレジットメモ、注文コメントにシーケンス ビュー内からアクセスしたりできます。<!-- ACCS-968 -->

>[!NOTE]
>
>この機能を有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせください。

### [!DNL AEM Assets]の同期済みアセットの表示

[!DNL AEM Assets]統合には、[!UICONTROL **Sync Status**] ページ （[!UICONTROL **Stores**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **Sync Status**]）が含まれ、フィルタリング、前回の同期日などの並べ替え可能な列、失敗した同期のエラー詳細など、同期されたすべてのアセットのアセット中心のリストビューが表示されるようになりました。<!-- ACAP-1246 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 大規模な共有カタログは、管理者での管理が容易になり、読み込み時間が短縮され、タイムアウトの可能性も減りました。<!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* 設定可能な製品を含む注文の出荷を作成する際に発生した出荷作成エラーを修正しました。<!-- ACCS-1095 -->

* 左側のナビゲーションメニューが消える可能性がある[!DNL Commerce Admin]の問題を修正しました。<!-- ACCS-1035 -->

* 共有カタログでの割り当てと割り当て解除のパフォーマンスが向上しました。<!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* [!DNL AEM Assets]統合のパフォーマンスが向上しました。<!-- ACAP-1242 -->

* [!DNL Commerce Admin]の設定可能な製品にシンプルな製品SKUを追加する際に発生する可能性があるエラーを修正しました。<!-- ACCS-1132 -->

* メッセージキューが古いレコードを大量に蓄積すると、新しいメッセージの処理を停止する可能性がある問題を修正しました。<!-- ACCS-1292 -->

* 「共有カタログで使用できないSKU」エラーで管理者注文の作成が失敗する問題を修正しました。<!-- ACCS-1318 -->

* バンドル製品の作成時または編集時に発生したクラッシュを解決しました。<!-- CCSAAS-5211 -->

* 実店舗での受け取りまたは実店舗からの配送を使用する商品について、注文時に指定されたソースで在庫が予約されない問題を修正しました。<!-- ACCS-1374 -->

* 古いカスタム料金がカートクエリの応答からクリアされるようになりました。<!-- ACCS-1400 -->

* カタログの書き出し中に製品アセットの役割の属性がロケールデータを失う[!DNL AEM Assets]統合の問題を解決しました。<!-- ACCS-1401 -->

* [!DNL Dynamic Media]が有効になっていないことを示す統合を保存する際に受け取る警告を改善しました。<!-- ACAP-1298 -->

* イベントを購読する際に、イベント名とエイリアスフィールドが小文字になるように検証されるようになりました。<!-- CEXT-6164 -->

* 条件付きWebhookを保存すると、Webhook正規表現ルールパターンが検証されるようになりました。<!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## 2026年6月 – リリース #1

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

2026年6月4日に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 管理画面でのカスタムクーポンコードの追加と編集

販売者は、手動カート価格ルールで[!DNL Commerce Admin]から直接カスタムクーポンコード [&#128279;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes)を作成および編集できるようになりました。 新しい「[!UICONTROL **カスタムクーポンを追加**]」ボタンは、カート価格ルールの編集時に「[!UICONTROL **クーポンコードを管理**]」セクションで使用できます。<!-- CCSAAS-4508 -->

### デフォルトキャリアとカスタムキャリアを使用して出荷を追跡

[!DNL Commerce Admin]のデフォルトおよびカスタムの配送業者に対して注文追跡が信頼性が向上し、加盟店が一貫した購入後の追跡体験を提供できるようになりました。 以前は、UPSやFedExなどの通信事業者を選択し、トラッキング IDを適用すると、トラッキングリンクが表示されない可能性がありました。この動作を復元するために加盟店の操作は必要ありません。 トラッキングリンクのサポートは、[!DNL App Builder Integration Starter Kit]で作成された[&#x200B; カスタムキャリア &#x200B;](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference)でも利用できます。<!-- ACCS-891 -->

### 製品属性グリッドでの属性入力タイプの表示

新しい&#x200B;[!UICONTROL **属性タイプ**]&#x200B;列が（[!UICONTROL **Stores**] > _[!UICONTROL Attributes]_>[!UICONTROL **Product**]）の製品属性グリッドに表示され、拡張機能によって提供されたタイプを含む、各製品属性の入力タイプ（テキストフィールド、ドロップダウン、yes/noなど）が表示されるようになりました。 これにより、大規模な属性セットを操作する際の属性の識別と管理が容易になります。<!-- ACCS-925 -->

### カスタムメールの返信先ヘッダーをカスタマイズする

販売者は、[POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) エンドポイントで使用される&#x200B;[!UICONTROL **Reply-To**] ヘッダーを設定できるようになりました。これにより、顧客からの返信を送信者とは別のアドレスにルーティングできます。<!-- ACCS-1037 -->

### 大規模な共有カタログ環境で、製品編集ページで階層価格を表示します

多数の共有カタログを持つマーチャントは、[!DNL Commerce Admin]の製品編集ページの読み取り専用&#x200B;[!UICONTROL **階層の価格**] タブにアクセスできるようになりました。<!-- CCSAAS-4922 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* POST `V1/async/custom-email/send` REST エンドポイントで`UnstructuredArray`検証エラーが返される問題を修正しました。 非同期エンドポイントは、同期POST `V1/custom-email/send` エンドポイントと一貫して機能するようになりました。<!-- ACCS-921 -->

* ペイロードにカスタム属性を含めずにRESTを使用してエンティティを更新する際に、会社などのエンティティのカスタム シリアル化可能な属性が意図せずクリアされる問題を修正しました。 カスタム属性が指定されていない場合に保持されるようになりました。<!-- ACCS-946 -->

* `X-Adobe-Company` ヘッダーがリクエストに存在する場合にゲスト GraphQLのログインを妨げる「consumer is not authorized」エラーを解決しました。<!-- ACCS-949 -->

* PUT `V1/customers/companies` REST エンドポイントを介して顧客を会社に割り当てた後、[!DNL Commerce Admin]の会社を編集または削除すると、「そのようなエンティティはありません」エラーで失敗する可能性がある問題を修正しました。<!-- ACCS-856 -->

* 古い受注グリッドのステータスに関する問題を解決しました。<!-- CCSAAS-4915 -->

* ダウンロード可能な製品のサンプルおよびリンクとして添付されたファイルが、製品編集ページからアクセスしたときに`404` エラーを返す[!DNL Commerce Admin]の問題を修正しました。<!-- CCSAAS-4394 -->

* 設定可能な製品を含む注文の出荷を作成する際に発生する可能性がある「未定義の配列キー「simple_sku」エラーを修正しました。<!-- CCSAAS-4877 -->

* `guestOrderByToken` GraphQL クエリは、内部サーバーエラーではなく、形式が正しくないトークンで呼び出された場合に、より有益なエラーメッセージを返すようになりました。<!-- CCSAAS-4921 -->

* お客様の注文を読み込めなくなったときに、`customer` GraphQL クエリが、より情報の多いエラーメッセージを返すようになりました。<!-- ACCS-867 -->

* GET `V1/customers/{customerId}` REST エンドポイントが`assistance_allowed`設定フィールドを返すようになりました。<!-- USF-4132 -->

>[!ENDSHADEBOX]

## 2026年5月リリース #1

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年5月7日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### プログラマティック OTP認証用のreCAPTCHAをスキップする

新しいコンフィギュレーションオプションを使用すると、[`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token) GraphQLの変異に対するreCAPTCHA検証をスキップできます。 これにより、B2Bのパンチアウトワークフローが可能になります。 1回限りのパスワード（OTP）交換は、フォーム入力なしでプログラムで開始され、reCAPTCHA検証は不要になります。 この機能は、2026年3月リリースで導入された[1回限りのコードログイン &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"}機能に基づいて構築されています。 reCAPTCHAが顧客ログインに対して有効になっている場合、`exchangeOtpForCustomerToken`の突然変異では、デフォルトでreCAPTCHAが引き続き必要になります。 このオプションを有効にするには、Adobe Commerce カスタマーサクセスマネージャーにお問い合わせください。<!-- ACCS-850 -->

### 部分的に請求された注文の編集

[!UICONTROL **編集**] ボタンは、部分的に請求された注文の&#x200B;[!UICONTROL **注文表示**]&#x200B;画面で利用できるようになりました。これにより、まだ処理中の注文を柔軟に変更できます。 以前は、未請求項目が残っている場合でも、請求書を含む注文を編集できませんでした。 注文の任意の項目を引き続き請求できる限り、注文を編集できます。 以前の編集制限に依存しているカスタム統合を持つマーチャントは、ワークフローをレビューする必要があります。<!-- ACCS-849 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* `GET /V1/products` REST API リストエンドポイントで`stock_item`拡張機能の属性が返されない問題を修正しました。 これで、応答が文書化されたAPI コントラクトと一致するようになりました。<!-- ACCS-819 -->

* 電子メールのパスワードリセットリンクが404 エラーを返す問題を修正しました。<!-- ACCS-797 -->

* 日付範囲フィルターを使用する企業の注文履歴クエリのパフォーマンスが向上しました。<!-- ACCS-859 -->

* B2B企業のユーザーが、ユーザーが会社に入社する前からピア注文を確認できる問題を修正しました。<!-- ACCS-859 -->

* `trigger_recollect`が有効になっている引用符を読み込む際にREST APIのパフォーマンスに影響を与える可能性があるチェックアウトタイムアウトの問題を解決しました。<!-- CCSAAS-4904 -->

* [!DNL Commerce Admin]で注文を送信した後に発生する可能性があるページ読み込みの問題を修正しました。<!-- CCSAAS-4413 -->

* 同じタイムスタンプを持つ注文で、受注グリッドに古い注文ステータス情報が表示される場合がある問題を修正しました。<!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## 2026年4月 – リリース #3

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年4月27日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 状態の割り当てで設定されたすべての注文ステータスを取得するための`GET /V1/order-statuses` REST API エンドポイントを追加しました。<!-- CEXT-6100 -->

* 注文、買い物かご、請求書、クレジットメモ、会社などのエンティティの`custom_attributes`がREST スキーマに表示されない問題を解決しました。<!-- CCSAAS-4818 -->

* 非同期バルク API コンシューマーの重複メッセージ処理エラー（`MessageLockException`）を解決しました。<!-- CCSAAS-4805 -->

* フィルターオプションで属性が有効になっている場合、製品属性の数が[!DNL Commerce Admin]製品グリッドで範囲フィルターの開始点/終了点としてレンダリングされるようになりました。<!-- ACCS-761 -->

* [!DNL AEM Assets]の使用時にカート放棄リマインダーメールで商品画像が表示されない問題を修正しました。<!-- ACCS-798 -->

* ダウンロード可能な製品にファイル、サンプル、またはリンクを追加する際に、誤った「最大アップロードサイズ」エラーが表示される問題を修正しました。<!-- ACCS-813 -->

* 複数の共有カタログに割り当てられた製品を保存するとエラーが発生する問題を修正しました。<!-- ACCS-788 -->

* 注文履歴クエリが遅くなり、多くの注文を持つ企業でデータベースのメモリ不足エラーが発生する可能性がある問題を修正しました。<!-- ACCS-808 -->

* ファイルの読み込みの検証が失敗する問題を修正しました。<!-- CCSAAS-4364 -->

* [!DNL Adobe Commerce as a Cloud Service]管理者ではサポートされていないため、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;の&#x200B;**[!UICONTROL Catalog]**&#x200B;セクションから&#x200B;**[!UICONTROL Recently Viewed/Compared Products]**&#x200B;設定を削除しました。<!-- ACCS-793 -->

>[!ENDSHADEBOX]

## 2026年4月 – リリース #2

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

2026年4月16日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### Webhookによるカスタム見積もり合計の実装

`plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [Webhook](https://developer.adobe.com/commerce/extensibility/webhooks/)が[!DNL Adobe Commerce as a Cloud Service]で利用できるようになりました。 プロセス外の拡張性を使用して、カスタム見積もり合計の変更を実装する場合に使用します。<!-- CEXT-5896 -->

### 再利用可能なメールリマインダールール（実験的）

>[!IMPORTANT]
>
>この機能は実験的な機能であり、Adobe Commerce カスタマーサクセスマネージャーに連絡するか、サポートチケットを作成して有効にする必要があります。

[電子メールリマインダールール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability)は、元のトリガー条件が適用されなくなった後に同じルールを顧客に再適用できる、オプションのルール再利用性設定をサポートするようになりました。

例えば、買い物かごを放棄した後、購入を完了し、後で新しい買い物かごを放棄した場合、ルールは再度トリガーできます。 この設定がないと、元のトリガーをクリアしたお客様は、同じルールの今後の一致から完全に除外されます。

### 決済サービスのトランザクションレポートを表示

[[!DNL Payment Services]](https://experienceleague.adobe.com/ja/docs/commerce/payment-services/get-started/production)が有効になっている場合、[!DNL Commerce Admin]で[&#x200B; ダッシュボード UI](../payment-services/payments-home.md)が利用できるようになり、支払いトランザクションの表示と管理のために[&#x200B; トランザクションレポート &#x200B;](../payment-services/reporting.md#transactions-report-view)にアクセスできるようになりました。<!-- PAY-6510 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 管理UI SDKで大規模な共有カタログを使用する際に発生する可能性がある、共有カタログ割り当て会社ページの500 エラーを修正しました。<!-- CCSAAS-4783 -->

* 顧客が会社に割り当てられる前に注文が行われた場合、会社の顧客が自分の注文を確認できない問題を修正しました。<!-- ACCS-746 -->

>[!ENDSHADEBOX]

## 2026年4月

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年4月1日に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### 製品へのファイルの追加

[!DNL Adobe Commerce as a Cloud Service]は、ファイルタイプの製品属性を使用して製品[&#128279;](./product-files.md)にファイルを追加できるようになりました。 CSVで外部URLを指定することで、製品編集ページ、REST APIを介してプログラムでファイルを手動でアップロードしたり、一括アップロードしたりできます。<!-- ACCS-535, ACCS-565 -->

### GraphQLで価格と在庫アラートのサブスクリプション状況を確認する

新しいGraphQLのクエリ [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"}と[`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}により、ストアフロントで、買い物客が既に商品の在庫情報や価格情報を購読しているかどうかを判断できます。<!-- ACCS-334 -->

### 負の値をサポートする数値製品属性を作成します

新しい`numeric` [製品属性入力タイプ &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/catalog/product-attributes/attributes-input-types)を使用すると、販売者は負の値をサポートする10進数属性を作成できます。<!-- ACCS-600 -->

### 1つのGraphQL リクエストで複数のフォームのreCAPTCHA設定をクエリする

[`recaptchaFormConfigs` クエリ &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs)は、1回のリクエストで複数のフォーム タイプの設定の詳細を返すことができます。<!-- ACCS-628 -->

### 新しいB2B権限ですべての会社の注文を表示する

新しい`view_all_company_orders` [会社の役割](https://developer.adobe.com/commerce/webapi/rest/b2b/roles)により、B2B会社のお客様は、管理者ユーザーが作成した過去の注文を含め、社内のすべての注文を表示できます。<!-- ACCS-675 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 適用可能なカスタム属性を使用して、注文および会社REST APIの結果をフィルタリングできるようになりました。会社スコープの注文検索などのシナリオをサポートします。<!-- ACCS-633 -->

* ブラウザー開発者コンソールに表示される可能性があるエラーを解決しました。<!-- CCSAAS-4650 -->

* 注文コメントを含むゲスト注文をキャンセルする際に発生する可能性があるエラーを修正しました。<!-- ACCS-674 -->

* 多くの関連アイテムを含むグループ化された製品を購買リストに追加する際に発生する可能性があるエラーを修正しました。<!-- ACCS-627 -->

>[!ENDSHADEBOX]

## 2026年3月 – リリース #2

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

2026年3月24日（PT）に実稼動環境に公開されたアイテムは次のとおりです。

>[!BEGINSHADEBOX]

### ワンタイムコードを使用して顧客としてログイン

管理者は、[!DNL Commerce Admin]およびREST APIを通じて、顧客の偽装のために[1回限りのコード &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer)を生成できるようになりました。 1回限りのコードは、`generateCustomerToken`または`exchangeOtpForCustomerToken`個のGraphQLの変異を介して顧客アクセストークンと交換でき、出品者が支援するショッピング シナリオのパスワードなし「顧客としてログイン」フローを有効にします。<!-- ACCS-404 -->

APIを使用してこの機能を実装する方法については、[REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/)および[GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token)のドキュメントを参照してください。

### REST APIによるギフトカードアカウントの管理

[&#x200B; ギフトカードアカウント &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/)は、REST APIを通じて作成、更新、削除、およびクエリできるようになりました。 さらに、JSON一括読み込みサポートは`/V1/import/json` エンドポイントを通じて利用でき、サードパーティ統合でギフトカードをプログラムで同期できるようになります。<!-- ACCS-476 -->

### REST APIを介したトランザクションメールのトリガー

新しいREST API エンドポイント （`POST /V1/custom-email/send`）を使用すると、電子メールテンプレート ID、受信者メール、テンプレート変数を指定して、必要に応じてトランザクションメール [&#128279;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/)をトリガーできます。 APIは、複雑なメールコンテンツのテンプレート変数として、ネストされた配列をサポートしています。<!-- ACCS-325, ACCS-481 -->

### すぐに使用できる送料無料のget-rates webhookを購入する

`plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` Webhookは、[!DNL Adobe Commerce as a Cloud Service]のAdmin Webhook リストで利用できるようになりました。 [&#x200B; カスタム配送方法](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods)の実装に使用します。<!-- ACCS-478 -->

### 製品属性を使用したPDFやその他のファイルのアップロード

新しい「ファイル」 [属性入力タイプ &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/catalog/product-attributes/attributes-input-types)を使用すると、PDFなどのファイルを個々の製品にアップロードできる属性セットを作成できます。 [!UICONTROL **Stores**] > [!UICONTROL **Configuration**] > [!UICONTROL _Catalog_] > [!UICONTROL **製品ファイル属性**]&#x200B;に移動して、許可されたファイル拡張子と最大ファイルサイズを設定できます。<!-- ACCS-535, ACCS-565 -->

### 会社のカスタム属性の設定

管理者は、[!DNL Commerce Admin]の会社編集ページで、会社のカスタム属性を管理できるようになりました。 カスタム属性は、[!DNL Adobe Commerce as a Cloud Service]の管理UIから設定、保存、検証できます。

会社のカスタム属性を設定するには、[!UICONTROL **Customers**] > [!UICONTROL **Companies**]&#x200B;に移動し、会社を選択して編集ページを開きます。 次に、[!UICONTROL **カスタム属性**] タブを選択して、新しい属性を追加します。
<!-- ACCS-294 -->

### GraphQLで価格と在庫のアラートを購読する

EDS ストアフロントが[価格と在庫アラート &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup)で機能するようになりました。<!-- ACCS-334 -->

さらに、価格と在庫アラートを購読および購読解除するための新しいGraphQLの突然変異がいくつかあります。

+++新しいGraphQL変異

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* [!UICONTROL Sales] > [!UICONTROL View Orders]会社の役割が期待どおりに機能するようになりました。<!-- ACCS-604 -->

* `last_login_at`の顧客拡張機能の属性がREST APIを通じて利用できるようになりました。これにより、統合は各顧客の最新のログイン日を取得できるようになります。<!-- ACCS-555 -->

* [!DNL AEM Assets]統合フォームの提案に関する問題を修正しました。<!-- ACCS-209 -->

* 共有カタロググリッドで一括会社の割り当てと割り当て解除アクションがエラーを引き起こす可能性がある問題を修正しました。<!-- CCSAAS-4614 -->

* 同じ商品が異なる数量またはカスタム価格で再びカートに追加されたときに、カスタムカートの価格が上書きされる問題を修正しました。<!-- ACCS-529 -->

* リクエストリスト項目のUIDが、買い物かごおよびウィッシュリスト項目のUIDと一致するようになりました。<!-- ACCS-349 -->

* 大規模な共有カタログで発生する可能性がある製品編集ページのタイムアウトを修正しました。<!-- CCSAAS-4657 -->

* 管理者統合のGET `/V1/directory/countries`およびGET `/V1/directory/countries/:countryId` REST API エンドポイントを再度有効にし、クライアントが有効な国と地域のデータを検索できるようにしました。<!-- ACCS-518 -->

* ユーザーが大規模な共有カタログを持っている場合にREST APIで発生する可能性があるタイムアウトの問題を修正しました。<!-- ACCS-4657 -->

* ブロックされたB2B企業が引き続き商品をカートに追加できる問題を修正しました。<!-- ACCS-552 -->

* お客様または会社のグリッドに大量のデータがある場合、書き出しボタンを使用してエラーを防止できなくなります。<!-- ACCS-320 -->

* 添付ファイルサイズが正しく表示されない問題を修正しました。<!-- ACCS-566 -->

* [!DNL Commerce Admin]で「ファイル」属性タイプを作成および削除する際の問題を修正しました。<!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## 2026年3月 – リリース #1

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

以下の項目は、2026年3月9日に[!DNL Adobe Commerce as a Cloud Service]の実稼動環境にリリースされました。

>[!BEGINSHADEBOX]

### App BuilderのAI コーディングツールとチュートリアル

[AI コーディング開発者ツール &#x200B;](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"}を使用して、新しい[!DNL App Builder] アプリケーションを作成し、既存の[!DNL Adobe Commerce]のPHP拡張機能を[!DNL App Builder] アプリケーションに変換できるようになりました。 ツールの使用方法を示すために、次のチュートリアルを利用できます。

* [チュートリアルの前提条件](./tutorials/tutorial-prerequisites.md)
* [評価拡張機能のチュートリアル](./tutorials/ratings-extension.md)
* [出荷方法の拡張機能チュートリアル](./tutorials/shipping-method-extension.md)

### 管理者からApp Builder アプリ管理にアクセス

[!DNL Commerce Admin]には、Commerce インスタンスに関連付けられた[!DNL App Builder]個のアプリを管理するための統合シェルである[App Management](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}にリンクするメニュー項目が含まれるようになりました。 この機能は、管理者UI SDKの最新アップデートによって強化されています。<!-- CEXT-5755 -->

### 要求エンティティ作成制限の変更

web サイト、実店舗、実店舗の閲覧数は、以前は50に制限されていました。 必要に応じて、[&#x200B; サポートリクエスト &#x200B;](https://experienceleague.adobe.com/home?lang=ja&support-tab=home#support)を送信して、これらの制限を変更できるようになりました。<!-- ACCS-398 -->

### 構造化されたエラーコードを使用して、ストアフロント認証メッセージをカスタマイズする

[`generateCustomerToken` GraphQLの突然変異](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"}は、入力されたエラーコードをエラーメッセージとともに返すようになり、ストアフロントでエラーの理由ごとに特定のUI メッセージを表示できるようになりました。 使用可能なエラーコードは、`CUSTOMER_MISSING_EMAIL`、`CUSTOMER_MISSING_PASSWORD`、`CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`、`CUSTOMER_ACCOUNT_NOT_CONFIRMED`および`CUSTOMER_GENERIC_ERROR`です。<!-- ACCS-301 -->

### カートやウィッシュリストが非アクティブな場合の自動メールリマインダーの送信

[電子メールリマインダーモジュール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) （`Magento_Reminder`）が[!DNL Adobe Commerce as a Cloud Service]でアクティブになりました。 これにより、自動リマインダールールを作成し、カートやウィッシュリストの非アクティブな状態にもとづいてメールをトリガーすることができます。<!-- CCSAAS-4597 -->

### カテゴリ削除イベント webhookの購読

`observer.catalog_category_delete_before` Webhookが[!DNL Adobe Commerce as a Cloud Service]で利用できるようになりました。 カテゴリが削除される前にロジックを実行する場合に使用します。<!-- CEXT-5862 -->

### 登録済みの電子メールによるゲスト注文の追跡

新しいオプションのストアレベル設定では、顧客は[&#x200B; ゲスト注文を追跡](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails)できます。 これは、登録済みの顧客アカウントと一致するメールアドレスを使用して注文された場合に適用されます。<!-- ACCS-289 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* 一部の組織の管理者が、テナントごとの使用権限を持たずにテナントインスタンスに誤ってアクセスする問題を修正しました。<!-- ACCS-335 -->

* 共有カタログを変更すると、ユーザーが[!DNL Commerce Admin]からログアウトする可能性がある問題を修正しました。<!-- ACCS-318 -->

* [!DNL Commerce Admin] UIで一部のWebhook フィールドが正しく表示されない問題を修正しました。<!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## 2026年2月 – リリース #2

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

以下の項目は、2026年2月24日に[!DNL Adobe Commerce as a Cloud Service]の実稼動環境にリリースされました。

>[!BEGINSHADEBOX]

### コマースイベントを使用したコンテキストフィールドの送信

[!DNL Adobe Commerce as a Cloud Service]では、イベントペイロードで[&#x200B; コンテキストフィールド &#x200B;](https://developer.adobe.com/commerce/extensibility/events/context-fields)がサポートされるようになりました。これにより、デフォルトでイベントに含まれていないデータを含めることができます。<!-- CEXT-5713 -->

### 新しいWebhookを使用して見積もり項目の保存イベントを購読する

`observer.sales_quote_item_save_before` Webhookが[!DNL Adobe Commerce as a Cloud Service]で利用できるようになりました。 見積もり項目を保存する前にロジックを実行する場合に使用します。<!-- ACCS-346 -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* [!DNL Commerce Admin]製品リストの表示の問題を引き起こす可能性のあるエラーを修正しました。 製品リストでは、パフォーマンスを向上させるために、表示される共有カタログの数が制限されるようになりました。<!-- CCSAAS-1242 -->

* カスタマイズ可能なギフトカードをカートに追加できない可能性があるGraphQLのエラーを修正しました。<!-- ACCS-313 -->

>[!ENDSHADEBOX]

## 2026年2月 – リリース #1

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

以下の項目は、2026年2月10日に[!DNL Adobe Commerce as a Cloud Service]の実稼動環境にリリースされました。

>[!BEGINSHADEBOX]

### 配送方法のカスタマイズと管理者レポートの表示

[!DNL Commerce Admin]に対して次の機能強化が行われました：

* 発送先住所のカスタム属性を含めるように、[shipping webhook ペイロード &#x200B;](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload)のプロセスを強化しました。 この変更により、販売者はカスタム配送方法を実装できるようになります。<!-- ACCS-235 -->

* [顧客](https://experienceleague.adobe.com/ja/docs/commerce-admin/start/reporting/customer-reports)、[&#x200B; マーケティング &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/start/reporting/marketing-reports)、[製品](https://experienceleague.adobe.com/ja/docs/commerce-admin/start/reporting/product-reports)、および[販売](https://experienceleague.adobe.com/ja/docs/commerce-admin/start/reporting/sales-reports)のレポートを含む管理者レポートへのアクセスを追加しました。<!-- CCSAAS-3085 -->

>[!NOTE]
>
>[!DNL Adobe Commerce as a Cloud Service]で使用できないレポートは、PaaSとしてのみラベル付けされます（[!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}）。

### REST APIを使用してカスタム請求金額を取得します

請求書APIで、拡張機能の属性を使用して[&#x200B; カスタムキャプチャ金額](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts)がサポートされるようになりました。<!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>法的な制限により、カスタムキャプチャ金額は、北米（NA）地域および支払い超過キャプチャが許可されているその他の地域でのみ使用できます。

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* クーポングリッドフィルターを修正して、APIまたは読み込みによって作成されたすべてのカスタムクーポンを表示しました。<!-- CCSAAS-4509 -->

* `save_in_address_book`が`true`に設定されている場合でも、`setNegotiableQuoteShippingAddress`の突然変異が手動で入力されたアドレスを顧客のアドレス帳に保存しなかった[!DNL Storefront Compatibility B2B Package]の問題を修正しました。<!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* アセットの役割に関連するカスタム属性の`no_selection`値が破損しているため、[!DNL Edge Delivery Services]で製品画像が正しく表示されない問題を解決しました。<!-- ACAP-1206 -->

* nullの名または姓の値を持つフェデレーションユーザーアカウントがCommerce管理者にアクセスできない問題を解決しました。<!-- ACCS-200 -->

* 地域固有のIMS クライアント IDを自動的に提供することで、アセットセレクターの設定を簡素化しました。 マーチャントは、製品カテゴリ画像とアセットをマッピングするためにアセットセレクターを設定するサポートチケットを送信する必要がなくなりました。 Commerce リージョンに基づいて、専用のIMS クライアント IDが自動的に使用されるようになりました。<!-- ACCS-175 -->

* さまざまなパフォーマンスと最適化の改善。<!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## 「Generative AI tool deployment - internal study

[!BADGE 本番]{type=Neutral tooltip="リストされている項目は、現在、実稼動環境で使用できます。"}

以下の項目は、2026年1月20日に[!DNL Adobe Commerce as a Cloud Service]の実稼動環境にリリースされました。

>[!BEGINSHADEBOX]

### B2B ドロップイン

B2B ドロップインコンポーネントに次の変更が加えられました。

* [!DNL Commerce Storefront on Edge Delivery Services]には、[B2B ドロップインコンポーネント &#x200B;](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/)が含まれています。 次のB2B ドロップインを使用できるようになりました。

  * **[会社管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Adobe Commerce ストアフロントの会社プロファイル管理とロールベースの権限を有効にします。
  * **[会社スイッチャー](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - ユーザーが関連付けられている複数の会社を切り替えるためのUI コンポーネントを提供します。
  * **[発注](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - B2B トランザクションの発注ワークフロー、承認ルール、発注履歴を管理します。
  * **[見積もり管理](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** – 見積もり要求、交渉、承認ワークフローを使用して、B2B顧客に対して交渉可能な見積もりを有効にします。
  * **[購買リスト &#x200B;](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - リピート購入と一括注文の購買リストを作成および管理するためのツールを提供します。

* B2B Storefront互換性パッケージをリリース。 このパッケージは、[!DNL Adobe Commerce] B2B GraphQL スキーマを強化して、B2B システムの開発を改善するのに役立ちます。

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### クリック可能な外部シッピングトラッカーへのリンク

カスタムトラッキング URL[&#128279;](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls)を有効にして、買い物客のメールに含まれる出荷追跡番号をプレーンテキストからクリック可能なリンクに変換します。 この機能は、USPS、UPS、FedEx、およびDHLでサポートされています。<!-- See PR #716 in commerce-admin -->

### Google reCAPTCHA Enterprise サポート

[!DNL Adobe Commerce as a Cloud Service]のストアフロントで[reCAPTCHA Enterprise](https://experienceleague.adobe.com/ja/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise)がサポートされるようになりました。 この機能は、適応型リスク分析とマシンラーニング（機械学習）を使用して、自動化されたボットと人間のユーザーを正確に区別することで、高度なボット保護を実現します。 サイトのセキュリティを強化し、不正なアクティビティを防止し、迷惑メールや悪用を低減することで、信頼できるショッピング体験を維持できます。<!-- CCSAAS-4242 -->

### インスタンス固有の管理者アクセス

Admin Consoleの個々の[!DNL Adobe Commerce as a Cloud Service] インスタンスに[&#x200B; ユーザーのアクセス権](./user-management.md#add-users)を割り当てることができるようになりました。<!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### 可観測性

[!DNL App Builder]を使用すると、[OpenTelemetry observability](https://developer.adobe.com/commerce/extensibility/observability/)で[!DNL Adobe Commerce as a Cloud Service] インスタンスをより詳細に可視化できます。これは自動的に使用できるようになりました。 OpenTelemetryは、パフォーマンスの監視、問題の迅速なトラブルシューティング、ストアフロントの最適化に役立つ指標、ログ、トレースを提供します。 この機能により、システムの健全性に関する先見的なインサイトが可能になり、顧客の信頼性を向上させます。

>[!NOTE]
>
>OpenTelemetry オブザーバビリティを使用するには、[!DNL App Builder]またはその他のプロセス外拡張機能（OOPE）製品を使用する必要があります。

### カタログ価格ルールの階層価格

[&#x200B; カタログ価格ルール &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules)を使用して、階層制の価格割引とカタログ ルール割引を組み合わせることができるようになりました。 この機能強化により、より動的で競争力のある価格戦略を構築し、一括購入に特典を提供すると同時に、プロモーション割引を適用することができます。 その結果、顧客を惹きつけ、注文額を増やし、コンバージョンを促進するための柔軟性が高まります。<!-- See PR #708 in commerce-admin -->

### 機能強化とバグ修正

このリリースには、次の選択した機能強化、最適化、およびバグ修正が含まれています。

* S3にファイルをアップロードする際に発生する可能性があるエラーを解決しました。<!-- CCSAAS-4189 -->

* Commerce管理者にログインするか、REST APIにアクセスする際に発生する可能性がある`User is not entitled to access this instance` エラーを解決しました。<!-- CCSAAS-4324 -->

* ニュースレターテンプレートグリッドからニュースレターをプレビューまたはキューに入れる際に発生するエラーを修正しました。<!-- CCSAAS-4398 -->

* 管理者ダッシュボードの「[!UICONTROL **データを再読み込み**]」ボタンをクリックしたときに発生した`404` エラーを修正しました。<!-- CCSAAS-4468 -->

* [!DNL AEM Assets integration]が有効になっていて、製品に画像がある場合に、REST APIを通じて製品カスタム属性が更新されない問題を解決しました。<!-- ACAP-1178 -->

* さまざまなパフォーマンスと最適化の改善。
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## 2025年11月

>[!BEGINSHADEBOX]

### 機能強化

* [&#x200B; ユーザー管理](./user-management.md) — Commerce管理者へのユーザーアクセス権を自動的に更新するように、Admin Consoleの&#x200B;**製品管理者**&#x200B;の役割を変更しました。<!-- CCSAAS-3012 -->

* [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/)および[REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/)で、事前に署名されたURLを使用して、交渉可能な見積もり添付ファイルおよびお客様とお客様のアドレスに関連付けられたファイルと画像をAmazon S3にアップロードして取得する機能を追加しました。 RESTでは、カテゴリ画像をアップロードすることもできます。<!-- CCSAAS-3250 -->

* `POST /V1/customers`および`PUT /V1/customers/{customerId}` エンドポイントを[REST API](https://developer.adobe.com/commerce/webapi/rest/reference/)に追加して、顧客を作成および更新しました。 これらのエンドポイントにはIMS認証が必要です。<!-- CCSAAS-3112 -->

* 買い物客の電子メールアドレスとワンタイムパスワード（OTP）が必要で、引き換えに顧客トークンを受け取る[`exchangeOtpForCustomerToken`の変異](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token)を追加しました。 この突然変異は、通常、顧客が電子メールまたは電話に送信されたOTPを使用して認証する必要があるシナリオで使用されます。

* 管理画面の&#x200B;[!UICONTROL **メールアドレスの保存**]&#x200B;設定画面で定義されたアドレスに`example.com`で終わる値が含まれている場合、Commerceはこのアドレスにメールを送信しません。 代わりに、電子メールが送信されなかったことがログに記録されます。 <!-- CCSAAS-3533 -->

#### カスタム注文属性

* 管理者ユーザーは、管理パネルの注文表示、編集、作成画面から直接[&#x200B; カスタム注文属性](https://experienceleague.adobe.com/ja/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes)を表示および編集できるようになりました。 この機能強化により、GraphQLで作成されたカスタム注文データの管理が改善されます。<!-- CEXT-5044 -->

>[!ENDSHADEBOX]
