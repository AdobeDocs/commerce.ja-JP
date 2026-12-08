---
title: '[!DNL Payment Services] ガイド'
description: これらの [!DNL Payment Services] for [!DNL Adobe Commerce] ドキュメントの対象オーディエンス。
seo-title: Adobe Commerce Payments Services Audience
seo-description: Describes contents of the [!DNL Payment Services] for Adobe Commerce documentation
exl-id: 30b23f26-9aac-4a24-a607-2431455fc935
feature: Payments, Checkout, Paas, Saas
recommendations: noCatalog
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '553'
ht-degree: 1%
---

# [!DNL Payment Services] ガイド

Adobe CommerceとMagento Open Sourceの[!DNL Payment Services]は、完全に統合された決済ソリューションであり、あらゆるストアフロントの決済データと注文データをCommerce ダッシュボードで効率的に管理できます。

シンプルなデプロイメント、自動更新、直感的なインターフェイスにより、支払いの管理がこれまでになく簡単になりました。  この合理化されたシステムは、業務の複雑さを軽減するだけでなく、迅速、信頼性の高い、安全な支払いオプションを提供することで、顧客体験を向上させます。 [!DNL Payment Services]を活用することで、販売者はビジネスの成長に注力しながら、顧客にスムーズで信頼できるチェックアウト体験を提供できます。

このガイドでは、[!DNL Payment Services]の機能と利点の概要、およびオンボーディングと実装に関する重要な情報（サービスの設定と管理に関する詳細な手順など）について説明します。

主な内容：

![check](assets/icon-check.png)目的、利点、およびレポート機能やセキュリティコンプライアンスなどの主要機能の概要。

![check](assets/icon-check.png)互換性と利用可能な支払いエクスペリエンスのオプション（地域によって決定）とサポートされている支払い方法。

![check](assets/icon-check.png) オンボーディング、設定オプション、サンドボックス設定（テスト用）および実稼動設定（ライブ支払い処理用）に関するステップバイステップのドキュメント。

![check](assets/icon-check.png)財務報告、返金処理、無効など、支払いを管理および監視するためのツール。

![check](assets/icon-check.png)継続的な更新に関するベストプラクティス、サポートチャネル、リリースノートなどの追加リソース。

## [!DNL Payment Services]のドキュメントを見る

このガイドでは、[!DNL Payment Services]がどのようにコマース業務を変革できるのか関心がある場合や、[!DNL Payment Services]に関する詳細な技術的ガイダンスが必要な場合に、Adobe CommerceとMagento Open Sourceについて説明します。

機能や利点など、すぐに利用できる決済ソリューションの概要については、[主な利点](introduction.md)から始めてください。 実装に関する手順ごとの手順については、[&#x200B; オンボーディング &#x200B;](onboard.md)にスキップしてください。

Hyväを使用しているストアについては、[Hyvä Themes](hyva-themes.md)および[Hyvä Checkout](hyva-checkout.md)のインストール手順を参照してください。

<table style="table-layout:fixed">
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="introduction.md">
      <img alt="決済サービス" src="assets/benefits.jpg">
      <strong >主なメリット </strong>
      </a>
   </div>
   <p>
      <em>決済サービスがお客様のビジネスにどのように役立つのかをご案内します。 主な機能とメリットについて詳しく見る</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="compatibility.md">
      <img alt="決済サービス" src="assets/compatibility.jpg">
      <strong>互換性</strong>
      </a>
   </div>
   <p>
      <em>市場の可用性、サポートされている支払い方法、Adobeのセキュリティおよびコンプライアンス基準について調べる</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="onboard.md">
      <img alt="決済サービス" src="assets/onboard.jpg">
      <strong> オンボーディング </strong>
      </a>
   </div>
   <p>
      <em>設定とオンボーディングに役立つステップバイステップガイドと技術ドキュメントを表示</em>
   </p>
</td>
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="configure-admin.md">
      <img alt="決済サービス" src="assets/configuration.jpg">
      <strong>設定</strong>
      </a>
   </div>
   <p>
      <em>設定をカスタマイズし、チェックアウト エクスペリエンスをテストして、ライブ決済の処理を開始します</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="reporting.md">
      <img alt="決済サービス" src="assets/reporting.jpg">
      <strong> レポート </strong>
      </a>
   </div>
   <p>
      <em>すべての注文と支払い方法に関する操作を管理し、パフォーマンスを追跡するためのレポートにアクセス </em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="release-notes.md">
      <img alt="決済サービス" src="assets/resources.jpg">
      <strong> リソース </strong>
      </a>
   </div>
   <p>
      <em> カスタマーサポートへの問い合わせ方法に関する役立つリンク、ビデオチュートリアル、手順を参照する</em>
   </p>
</td>
</table>

>[!MORELIKETHIS]
>
> * [[!DNL Adobe Commerce] 2.4 ユーザーガイド &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/user-guides/home) - [!DNL Adobe Commerce]と[!DNL Magento Open Source]の両方のマーチャントに焦点を当てたドキュメント
> * [[!DNL Adobe Commerce] 2.4 ユーザーガイド &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-admin/user-guides/home) - [!DNL Adobe Commerce]または[!DNL Magento Open Source]の構築とカスタマイズに使用する開発者向けドキュメント
> * [&#x200B; リリースノート &#x200B;](release-notes.md)：今後のリリース、製品の詳細、および[!DNL Payment Services]拡張機能をサポートするAdobe Commerceのバージョンについて詳しく説明します
> * [&#x200B; ヘルプセンター](https://experienceleague.adobe.com/ja/docs/commerce-knowledge-base/kb/overview) - ナレッジベースで[!DNL Payment Services]関連のトラブルシューティング記事を検索します
> * [&#x200B; サポートチケット &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) - Commerceのお客様は、チケットを送信して追加のヘルプを受け取ることができます

## サポート

[!DNL Payment Services]に関する情報が必要な場合や、このガイドに記載されていない質問がある場合は、[!DNL Payment Services]の営業担当者にお問い合わせいただくか、[!DNL Payment Services]のホームで利用可能なリソースをご利用ください。

>[!VIDEO](https://video.tv.adobe.com/v/3448228?captions=jpn)

[どの [!DNL Payment Services]  オプションが適していますか？](compatibility.md#which-payment-services-option-is-right-for-you)を参照してください どの[!DNL Payment Services] オプションが最も適しているかを確認するトピック。
