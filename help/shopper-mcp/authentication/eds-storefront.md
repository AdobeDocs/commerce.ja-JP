---
title: Commerce Storefront ログインページの準備
description: AI エージェント用のOAuth 2.0のハンドオフを、[!DNL Edge Delivery Services]を利用したCommerce Storefrontのサインインブロックとcreate-account ブロックに追加します。
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Commerce Storefront ログインページの準備

ログインページでは、エージェントが買い物客を送信します。 ページは、クエリ文字列でOAuth 2.0 リクエストパラメーター（`response_type`、`client_id`、`redirect_uri`、`scope`、`state`、`code_challenge`、`code_challenge_method`）を受け取ります。

[!DNL Edge Delivery Services]を利用したCommerce Storefrontでは、OAuth 2.0のハンドオフが`commerce-login`および`commerce-create-account` ブロックで実行されます。 ストアフロントが[Commerce ボイラープレート &#x200B;](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491)上に構築されている場合は、[&#x200B; ログインするか、OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/)でAI エージェントのアカウントを作成して、これらのブロックを更新します。

## 次のステップ {#next-step}

[買い物客の認証の設定](../authentication.md#activate)に戻り、買い物客のMCPをアクティブ化します。
