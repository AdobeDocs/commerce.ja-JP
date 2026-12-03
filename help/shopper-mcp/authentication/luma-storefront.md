---
title: Luma Storefront ログインページの準備
description: '[!DNL Adobe Commerce]のサインインページと同意画面を使用して、Luma ストアフロントでAI エージェントにログインできるようにします。'
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Luma ストアフロントへのサインインの設定

[!BADGE PaaSのみ]{type=Informative url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}

Luma ストアフロントでは、買い物客は[!DNL Adobe Commerce] ページでサインインするため、サインインでは[!DNL Adobe Commerce]顧客セッションを使用します。

1. [&#x200B; ストアフロント設定](../authentication.md#storefront-settings)で、提案された&#x200B;**[!UICONTROL Sign-in URL]**、ネイティブログインページ（`customer/account/login`）を保持するか、Luma ストアフロントの別のサインインページを入力します。 ページは、買い物客を[!DNL Adobe Commerce]顧客セッションにサインインする必要があります。

1. ログイン後、買い物客は承認要求に戻り、同意画面で要求されたアクセスを承認します。 買い物客がクライアントに対して既に承認されている範囲については、同意画面は再度表示されません。

## 次のステップ {#next-step}

[買い物客の認証の設定](../authentication.md#activate)に戻り、買い物客のMCPをアクティブ化します。
