---
title: ヘッドレスストアフロントのログインページの準備
description: '[!DNL Adobe Commerce] GraphQL APIを使用して、カスタムヘッドレスストアフロントのサインインページとCreate-account ページにAI エージェント用のOAuth 2.0 ハンドオフを実装します。'
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# ヘッドレスストアフロントのログインページの準備

お客様のストアフロントが[!DNL Edge Delivery Services]を利用したCommerce ストアフロント上に構築されていない場合は、サインインおよびアカウント作成ページでこの契約を実装してください。 ページは、[!DNL Adobe Commerce] GraphQL APIを使用してOAuth 2.0 リクエストを完了します。

1. ログインページのクエリ文字列からリクエストパラメーターを読み取ります。

   | パラメーター | 必須 | 説明 |
   | --- | --- | --- |
   | `response_type` | はい | `code`でなければなりません。 |
   | `client_id` | はい | COMMERCE Adminに登録されたOAuth 2.0 クライアントのID。 |
   | `redirect_uri` | はい | クライアントに登録されているリダイレクト URIと完全に一致する必要があります。 |
   | `code_challenge` | はい | PKCE コードチャレンジ。 |
   | `code_challenge_method` | はい | `S256`でなければなりません。 |
   | `scope` | いいえ | スペース区切りのスコープ。 それがなければ、クライアントの許可されたスコープが適用されます。 |
   | `state` | いいえ | クライアントに変更せずに返されます。 |

1. 買い物客がログインまたはアカウントを作成する間、パラメーターを保持します（例：`sessionStorage`、現在のブラウザータブなど）。 彼らには秘密が何もない。

1. 例えば、`generateCustomerToken`の突然変異を使用して、通常どおり買い物客に署名します。

1. `Authorization: Bearer` ヘッダーに顧客トークンを含め、HTTPS経由で`issueOauthAuthorizationCode`の変異を呼び出します。

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. ブラウザーを`redirect_url`に送信（例：`window.location.assign()`）。 URLには、`code`、`state`、`iss`、またはエージェントが処理するOAuth 2.0 `error`が含まれています。 コードは1回使用でき、5分後に有効期限が切れます。

ミューテーションがGraphQL エラーを返す場合は、リダイレクトしないでください。 代わりに、買い物客にエラーを表示します。 これは、クライアントまたはリダイレクト URIが無効な場合、リクエストがHTTPSを使用しない場合、またはトークンが顧客トークンではない場合に発生します。

例えばアカウントページで、買い物客がリンクしたエージェントを表示および削除できるようにするには、`customerOauthAuthorizations` クエリと`revokeOauthAuthorization(client_id)`の変異を使用します。

## 次のステップ {#next-step}

[買い物客の認証の設定](../authentication.md#activate)に戻り、買い物客のMCPをアクティブ化します。
