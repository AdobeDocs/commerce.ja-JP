---
title: Signifyd Fraud Protection
description: Signifydで[!DNL Payment Services]の自動不正利用防止を有効にします。
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# 重要な不正利用防止

[Signifyd拡張機能](https://commercemarketplace.adobe.com/signifyd-module-connect.html)を使用して、[!DNL Payment Services]の自動不正防止を有効にできます。

Adobe Commerceは、Signifyd バージョン 5.4.0以降をサポートしています。 [!DNL Payment Services]は、事前認証および事後認証のSignifyd フローをサポートしています。

Signifyd/[!DNL Payment Services]との統合により、クレジットカード、デビットカード、アークトカード、Admin経由でのチェックアウト、PayPalおよびApple Payの支払い方法に対応しています。 決済サービスとSignifydの間では取引の詳細が共有されていませんが、Signifydはあらゆる決済方法に包括的なリスク対策を提供しており、高度な保護を実現しています。

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button)はSignifydと互換性がありません。

拡張機能のインストールと設定について詳しくは、[Signifyd ドキュメント &#x200B;](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension)を参照してください。

## オンボーディング

[!DNL Payment Services]で使用するために拡張機能をオンボーディングするためにSignifydと直接通信します。[!DNL Payment Services]の設定は必要ありません。 インストールが完了したら、AdminでSignifyd拡張機能を設定できます。 Signifydは、この拡張機能に関連するすべてのサポートを管理します。

Signifydでオンボーディングを行う場合は、以下を行う必要があります。

1. 新しいアカウントを設定するには、Signifydにお問い合わせください。
1. デフォルトでは、Signifydは現在サポートしていない他の支払い方法をトリガーしないように[許可リストに加える](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md)されています。 特定の支払い方法を制限する場合は、変更を加える必要があります。
1. Signifydが承認できるPayPalの加盟店の不正利用防止の設定により、PayPalが注文を拒否しないことをSignifydに確認します。
1. Signifyd拡張機能を有効にして[!DNL Payment Services]と互換性を持たせます：
   * _Live_ モードで[!DNL Payment Services]を使用する場合、Signifydは実稼動モードである必要があります。
   * _サンドボックス_ モードで[!DNL Payment Services]を使用する場合、Signifydはテストモードである必要があります。

## 設定

Signifydは注文に対して何らかのアクションを実行するため、[!DNL Payment Services]に設定した支払いアクションに基づいて適切に動作するように拡張機能を設定する必要があります。

これらの設定オプションは、決済サービスおよびSignifyd統合と互換性がありません。

* [!DNL Payment Services]が`Authorize`支払いアクション _と_&#x200B;で設定されている場合、Signifydは`PostAuth` モードで、_[!UICONTROL Decline Guarantees]_&#x200B;オプションが&#x200B;**クレジットメモを作成**&#x200B;に設定されています。

  理由：[!DNL Payment Services]は、Signifydが返金を試みる認証トランザクションを作成します。


* [!DNL Payment Services]は`Authorize and Capture`支払いアクション _で設定されており、_ Signifydは`PostAuth` モードで、_[!UICONTROL Decline Guarantees]_&#x200B;オプションが&#x200B;**注文をキャンセル**&#x200B;に設定されています。

  理由：[!DNL Payment Services]は、Signifydが無効化しようとするキャプチャ トランザクションを作成します。


拡張機能の設定[について詳しくは、Signifydのドキュメントを参照してください](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension)。

注文ワークフローについて詳しくは、[に関するSignifydのドキュメントを参照してください](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works)。
