---
title: 買い物客MCP サーバーアーリーアクセスプログラム
description: どの買い物客MCP サーバー機能が早期アクセス中か、どこで利用できるか、チェックアウトとカスタムツールの招待をリクエストする方法について説明します。
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 3b5861fd4ff44655e8ecf53de50bbe61aaa146ec
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---

# 早期アクセスプログラム

商品の検索やカートの管理は一般に利用可能で、登録は必要ありません。 このページの機能は早期アクセス中なので、早期アクセス プログラムに参加するための招待状が必要です。

## 早期アクセス機能 {#capabilities}

| 能力 | この記事の内容 | サポートされているデプロイメント |
| --- | --- | --- |
| [&#x200B; チェックアウトと支払い](tools-reference.md#checkout) | 配送、請求、支払い方法の選択、注文の配置、ゲスト注文の検索など、ゲストチェックアウトツール。 [!DNL Google Pay]の[&#x200B; セットアップ  [!DNL Google Pay]](payments-integration.md)を参照してください。 | クラウド インフラストラクチャまたはオンプレミス上の[!DNL Adobe Commerce]、[!DNL Adobe Commerce as a Cloud Service] |
| [&#x200B; カスタムツール &#x200B;](custom-tools/create-server.md) | [!DNL Adobe App Builder]上に構築され、Shopper MCP Serverに登録された独自のツール。 カスタムツールを使用して、企業固有の機能を追加したり、サードパーティの検索サービスなどの他のプロバイダーからAPIを取り込んだりできます。 | クラウド インフラストラクチャまたはオンプレミスの[!DNL Adobe Commerce]、[!DNL Adobe Commerce as a Cloud Service]。 [!DNL Adobe Commerce Optimizer]のカスタムツールのサポートが計画されています。 |

## 地域の可用性 {#regions}

チェックアウトおよび支払いツールは、北米（NA）、欧州連合（EU）、英国（UK）、シンガポール（SG）、オーストラリア（AU）でのみ早期アクセスが可能です。 インド（IN）と日本（JP）では、早期アクセスを含め、まだ利用できません。

カスタムツールは、[&#x200B; サポートされているデプロイメント &#x200B;](#capabilities)について、Shopper MCP Serverが利用可能なすべての地域で早期アクセスできます。 [地域の利用状況](overview.md#regions)を参照してください。

## 早期アクセスを申請 {#request}

招待をリクエストするには、次の内容を含むメールを[commerceeap@adobe.com](mailto:commerceeap@adobe.com)に送信します。

- 使用する機能：チェックアウト、カスタムツール、またはその両方
- デプロイメントタイプ
- ターゲット環境と、実稼動環境か非実稼動環境かです
- 意図したユースケース

Adobeチームは、次のステップや適格性の要件で対応しています。 登録が完了したら、実稼動環境で使用する前に、非実稼動環境で早期アクセス機能をテストします。
