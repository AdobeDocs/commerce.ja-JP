---
title: '[!DNL Google Pay]を設定'
description: 支払いフロー、実装するコンポーネント、コードの例など、[!DNL Payment Services]のShopper MCP Serverを通じて[!DNL Google Pay]を受け入れます。
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# [!DNL Google Pay]を設定

買い物客は、webまたはチャットインターフェイス、または代理で動作するエージェントを通じて[!DNL Google Pay]で支払うことができます。 買い物客MCP Serverは、支払いのCommerce側を処理します。 アプリケーションは[!DNL Google Pay] トークンを収集し、[!DNL PayPal]で承認し、注文を行います。

>[!NOTE]
>
>チェックアウトおよび支払いツールは[早期アクセス &#x200B;](early-access.md)にあります。 [!DNL Google Pay] ～ Shopper MCP Serverは、[!DNL Adobe Commerce]のクラウドインフラストラクチャまたはオンプレミスで利用でき、[!DNL Adobe Commerce as a Cloud Service]は、北米（NA）、欧州連合（EU）、英国（英国）、シンガポール（SG）、オーストラリア（AU）でのみ利用できます。 インド（IN）と日本（JP）ではまだ利用できません。

## 前提条件 {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md)がオンボーディングされ、[[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button)が有効になっています。
- [!DNL Google Pay]支払いアクションは&#x200B;**[!UICONTROL Authorize]**&#x200B;または&#x200B;**[!UICONTROL Authorize and Capture]**&#x200B;に設定されています（**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_）。 [Configure [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay)を参照してください。
- お客様は、[!DNL Google Pay] APIの利用規約、許容される使用ポリシー、およびブランドガイドラインを遵守する責任があります。
- チェックアウトページはHTTPS経由で配信されます。

## 提供：買い物客MCP サーバー {#provided}

| ツール | 用途 |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] クライアント ID、マーチャント ID、および環境 |
| `get_cart` | 買い物かごの合計。住所と配送が設定されていることを確認します |
| `create_payment_order` | 支払い指示を作成します。 [!DNL PayPal]注文IDと支払い注文IDを返します |
| `set_payment_method` | [!DNL Google Pay]をカートの支払い方法として設定します |
| `place_order` | 注文を設定します。 Commerceは、支払いを認証またはキャプチャします |

各ツールについて詳しくは、[&#x200B; ツールのリファレンス &#x200B;](tools-reference.md#checkout)を参照してください。

## 導入すること {#implement}

| コンポーネント | 目的 |
| --- | --- |
| [!DNL Google Pay]設定 | [!DNL PayPal] `GetGooglePayConfig`に電話して、[!DNL Google Pay] リクエストのゲートウェイ設定を取得します |
| トークンコレクション | Web: [!DNL Google Pay] ボタンと支払い用紙。 エージェント：エージェント プラットフォームが`paymentMethodData`を返します |
| 支払いの承認 | [!DNL PayPal] `ApproveGooglePayPayment`に電話して、トークンを[!DNL PayPal]注文に添付します |
| 決済 | アプリケーションコードで、支払い手順を順番に実行します |

## 支払いフロー {#payment-flow}

1. カートの配送先住所、請求先住所、配送方法を設定します。 ゲストチェックアウト [&#128279;](tools-reference.md#guest-checkout)の通話注文を参照してください。
1. [!DNL Google Pay] リクエストを作成します：`get_payment_configuration`を呼び出してから[!DNL PayPal] `GetGooglePayConfig`を呼び出し、カートの合計を`get_cart`から最終価格（`totalPriceStatus: FINAL`）にします。
1. 買い物客の[!DNL Google Pay] トークン （`paymentMethodData`）を収集します。 Webでは、`isReadyToPay`が成功した場合にのみ[!DNL Google Pay] ボタンを表示します。
1. `create_payment_order`に電話してください。
1. トークンと[!DNL PayPal]注文IDを使用して[!DNL PayPal] `ApproveGooglePayPayment`を呼び出します。
1. 両方の注文IDで`set_payment_method`を呼び出します。
1. `place_order`に電話して、注文番号を返してください。

>[!IMPORTANT]
>
>最初のエラーで停止します。 各手順で支払いが作成または変更されるため、手順4 ～ 7を自動的に再試行しないでください。

## セキュリティと決済処理 {#security}

- [!DNL Google Pay] トークンを[!DNL PayPal]にのみ送信します。 これをログに記録したり、言語モデルに渡したりしないでください。
- 言語モデルによって選択されたツール呼び出しではなく、アプリケーションコードで決済を実行します。
- [!DNL PayPal]が`PAYER_ACTION_REQUIRED`を返す場合、3-D セキュアを処理します。 この例ではカバーされていません。

## テスト {#testing}

- [!DNL PayPal] サンドボックスを使用します。 [!DNL Google Pay]が`TEST` モードで実行されています。 [&#x200B; サンドボックステスト &#x200B;](/help/payment-services/sandbox.md)を参照してください。
- [!DNL PayPal]の[!DNL Google Pay]のテストカード（Visa `4566 2015 6284 9481`など）を使用します。
- ブラウザーは`http://localhost`にローカルテストを許可しています。

## サンプルコード {#example-code}

`call_tool(name, args)`はMCP クライアント呼び出しであり、解析されたJSON結果を返します。 エージェントはブラウザーの例をスキップし、エージェントプラットフォームから`paymentMethodData`を`settle_google_pay`に渡します。

### サーバー（Python） {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### ブラウザー {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
