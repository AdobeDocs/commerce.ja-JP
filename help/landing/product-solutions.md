---
title: Commerce製品ソリューション
description: バッジを使用して、さまざまなAdobe Commerce ソリューション（SaaS、PaaS、オンプレミス）に適用されるドキュメントを特定する方法について説明します。
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0361b1e5a37dc34cedd49d78c3efe196d6b0d3ca
workflow-type: tm+mt
source-wordcount: '621'
ht-degree: 0%
---
# Adobe Commerce製品ソリューション

Adobeは、コマースビジネスの要件を満たすソリューションをいくつかご提供しています。 [Experience League](https://experienceleague.adobe.com/ja/docs/commerce)および[Adobe Developer](https://developer.adobe.com/commerce/docs/) サイトのAdobe Commerce ドキュメントでは、すべてのソリューションをサポートするセルフサービス リソースをお客様に提供しています。 しかし、こうした膨大なコンテンツを適切に管理することは、容易なことではありません。

>[!NOTE]
>
>[!DNL Adobe Commerce as a Cloud Service] （SaaS）の利用可能な機能と、これらの機能が[!DNL Adobe Commerce on Cloud]や[!DNL Adobe Commerce on Premises] （PaaS）などの他のバージョンのAdobe Commerceとどのように連携しているかについて詳しくは、[機能の比較](../cloud-service/feature-comparison.md)を参照してください。

## バッジ

バッジを使用すると、Commerce ドキュメントの関連性を特定の製品ソリューションにすばやく特定できます。 このバッジシステムは、コンテンツが1つのソリューションにのみ適用される場合に特に役立ちます。

バッジが表示されている場合、コンテンツは指定されたソリューションにのみ適用されます。 バッジが表示されない場合は、その内容がすべてのAdobe Commerce ソリューションに適用されます。

例えば、Adobe Commerce as a Cloud Serviceを使用している場合、Product Recommendations拡張機能を[&#x200B; インストール &#x200B;](../product-recommendations/install-configure.md#install-product-recommendations)し、Commerce Services Connectorを[設定](../product-recommendations/install-configure.md#configure-product-recommendations)するといった内容は無視する必要があります。 Adobeは、インスタンスを作成すると、これらの手順を自動的に実行します。

### 定義

次の表に、Adobe Commerce ドキュメント全体に表示されるバッジを示します。

>[!BEGINSHADEBOX]

![info](../cloud-service/assets/Smock_InfoOutline_18_N.svg)ここで説明するバッジは、Adobe Commerce ドキュメントに特に適用されます。 これらは、他のAdobe Experience Cloud製品のドキュメントでバッジがどのように使用されるかを表すものではありません。

>[!ENDSHADEBOX]

#### [!BADGE SaaSのみ]{type=Positive tooltip="Adobe Commerce as a Cloud ServiceおよびAdobe Commerce Optimizer プロジェクト（Adobeが管理するSaaS インフラストラクチャ）にのみ適用されます。"}

このバッジは、[Adobe Commerce as a Cloud Service](../cloud-service/overview.md)および[Adobe Commerce Optimizer](../optimizer/overview.md) プロジェクトのドキュメントのみを識別します。 これらのプロジェクトは、フルマネージド型のSaaS プラットフォーム上で運営され、Adobeがアップデート、セキュリティ、スケーラビリティを処理するので、お客様はビジネスに集中することができます。

#### [!BADGE PaaSのみ]{type=Informative tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"}

このバッジは、[Adobe Commerce on Cloud](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/overview)およびオンプレミス プロジェクトに関連するドキュメントのみを識別します。 Adobe Commerce on Cloud プロジェクトは、Adobe Commerceのすべてのコア機能を備えた、クラウドネイティブでフルマネージドのPaaS （Platform-as-a-Service）ソリューション上で事前プロビジョニングされた環境でホストされます。 オンプレミスのプロジェクトは、顧客が管理するインフラストラクチャ上でホストされます。

>[!NOTE]
>
>特に記載がない限り、この定義には、Magento Open Source コードベースに基づくセルフホスティング型プロジェクトも含まれます。

#### [!BADGE &#x200B; ロードマップ &#x200B;]{type=Neutral tooltip="近日リリース予定"}

このバッジは、今後リリースされる予定の機能に関するドキュメントを示します。 これらの機能は現在、開発段階または計画段階にあり、一般的な使用にはまだ利用できません。 製品ロードマップのバッジは、顧客がどのような機能を利用するのかを理解し、今後の実装に応じて計画するのに役立ちます。

### ルール

次のルールを使用して、Adobe Commerceの各ソリューションに適用されるコンテンツを把握します。

- **ページレベルのバッジ**：これらのバッジは、ページの上部（ページタイトルの上）に表示されます。 これらは、ページ上の&#x200B;_all_&#x200B;のコンテンツが、指定されたソリューションにのみ適用されることを示しています。

- **セクションレベルのバッジ**：これらのバッジは、ページ上の他のすべての見出しの直下に表示されます（ページタイトルを除く）。 このセクションの内容は、指定されたソリューションにのみ適用されることを示しています。

- **インラインバッジ**：これらのバッジは、表、段落、リストなど、見出し以外のすべてのページ要素に表示されます。 これは、そのエレメント内のコンテンツが、指定されたソリューションにのみ適用されることを示します。

>[!NOTE]
>
>バッジは、相互に排他的であることを目的としています。 つまり、同じページやセクションに複数のページレベルやセクションレベルのバッジは表示されません。 ただし、同じページまたは同じセクションの複数のインラインバッジを使用できます。
