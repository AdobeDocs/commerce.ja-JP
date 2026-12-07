---
title: 高度なセキュリティで不要なトラフィックを阻止
description: Adobe Commerce on Cloud Infrastructureの高度なセキュリティ、保護するもの、保護されないもの、効果的な設定が必要な理由について説明します。
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="PaaSのみ" type="Informative" url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）にのみ適用されます。"
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# 高度なセキュリティ：不要なトラフィックがストアに到達する前に停止します

Adobe Commerce Advanced Securityは、Cloud Infrastructure上のAdobe Commerce ストアフロントを、自動および大量のトラフィックから保護するためのオプションのアドオンです。 このようなトラフィックは、売上の混乱、サイトの遅延、顧客とそのデータのリスクにつながる可能性があります。 Advanced Securityは、トラフィックがストアに到達する前に、ボット管理、高度なレート制限、レイヤ 7 （アプリケーション層） DDoS保護機能の3つの保護をネットワークエッジに追加します。 アドバンスドセキュリティは、Commerce on Cloudのストアフロントで既にサービスを提供しているコンテンツ配信ネットワーク（CDN）のFastlyを活用しています。

このページでは、ビジネスレベルで、アドバンスドセキュリティとは何か、何をしないか、そしてそれを最大限に活用するために何をする必要があるかを説明します。 技術的な詳細については、[Adobe Commerce Advanced Security](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/cdn/advanced-security) ガイドを参照してください。

>[!BEGINSHADEBOX]

**開始する前に知っておくべき3つのこと**

1. **高度なセキュリティは、Adobe Commerce on Cloud Infrastructure （PaaS）でのみ使用できます。** これには、アクティブなCommerce on Cloud Infrastructure サブスクリプションが必要であり、追加料金で利用できます。

1. **有効化は最初の手順であり、最後の手順ではありません。** 高度なセキュリティは、基本的な保護から始まります。 ストアフロントを効果的に運営するには、トラフィックとユースケースに合わせて、ボット管理とレート制限のルールを設定する必要があります。

1. **これはセキュリティの1つのレイヤーであり、すべてのセキュリティではありません。** 高度なセキュリティは、トラフィックパターンにもとづいてレート制限、動的、またはブラウザーの課題が設定されている場合、ボットトラフィックからストアフロントを保護します。 これは、他のセキュリティ保護や慣行と並行して機能し、それらを置き換えるものではありません。

>[!ENDSHADEBOX]

## アドバンストセキュリティの機能

高度なセキュリティは、ストアフロントに到着するトラフィックと、ストアに到達する前に何をすべきかを決定することに重点を置いています。

- **ボット管理** – 検索エンジンのweb クローラーなどの役に立つ自動訪問者を有害な訪問者と区別し、許可、ブロック、チャレンジ、制限のそれぞれの処理方法を決定します。 ログイン試行の自動化、アカウントの乗っ取りと偽アカウントの作成、カードのテスト、コンテンツスクレイピング、インベントリの保管、不要なAIのweb クローラーなどに役立ちます。

- **高度なレート制限** – 訪問者が特定のページ、API、リソースにリクエストを繰り返すことができる頻度を制限します。 これは、不要なトラフィックが多数のアドレスに分散しており、個々のIPをブロックして停止できない場合に最も便利です。

- **レイヤ 7 DDoS対策**：ストアフロントを圧倒し、エッジで自動的に動作するように設計されたリクエストの洪水を吸収します。 これは、Commerce on Cloud Infrastructureに既に組み込まれているレイヤ 3および4のDDoS保護機能を基盤としています。

## 高度なセキュリティを有効にすることは、最初のステップです {#enabling-advanced-security-is-the-first-step}

Adobeでプロジェクトの高度なセキュリティを有効にすると、サービスがアクティブ化され、ベースラインポリシーが適用されます。 これには、`sigsci_tags`で不正なボットと疑われるボットとして分類されるトラフィックのブロックが含まれます。このボットはNew Relicで表示できます。 `sigsci_tags`に基づいて他のトラフィックをブロックする必要がある場合は、追加のルールを追加する必要があります。

ボットの管理とレート制限は異なるため、カスタマイズする必要があります。 ストアフロントは独自のトラフィック、ページ、リスクを抱えています。 期待される保護を得るには、次のようなルールをカスタマイズする必要があります。

- ログイン、アカウント作成、チェックアウト、検索、商品ページなど、最も不要なトラフィックを惹きつけるページとAPI。

- ログイン試行の繰り返し、コンテンツのスクレイピング、偽アカウントのサインアップなど、どのようなアクティビティが発生しているか。

- ブロック、チャレンジド、制限、許可など、それぞれのトラフィックの処理方法。

- コンテンツにアクセスするAIweb クローラーとフェッチャーの処理方法です。

この設定が完了するまで、ストアにはベースライン保護のみが適用され、不要なトラフィックが表示される場合があります。 「高度なセキュリティ」は、あなたがオンにして忘れるスイッチではありません。 攻撃パターンは時間とともに変化するため、定期的に確認してください。

レイヤ 7 DDoS対策は自動的に機能し、設定は必要ありません。

>[!NOTE]
>
>**現在の設定の仕組みと予定されている内容。** 現在、[Adobe Commerce サポートチケット &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)を通じて設定の変更をリクエストし、サポートチームが実装します。 2027年初頭、AdobeはAdobe Commerce用のFastly モジュールにセルフサービスインターフェイスをリリースする予定であり、独自のボットルールを管理できます。

## 高度なセキュリティの操作

1. **ニーズを評価します。** New Relicの[Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) アプリを使用して、トラフィックとボットのパターンを確認し、高度なセキュリティが適しているかどうかをAdobe アカウント チームと相談します。

1. **購入。** AdobeのアカウントチームまたはAdobeの営業担当者にお問い合わせください。

1. **有効化をリクエストします。** Commerce on Cloud Infrastructure プロジェクト IDと、実稼動環境やステージング環境など、有効にする環境を含むサポートチケットを送信します。 通常、有効化は数営業日以内に完了し、Adobeはどの保護機能が有効かを確認します。

1. **ユースケースの設定をリクエストします。** 表示されている内容と保護する内容について説明したサポートチケット（影響を受けるページまたはAPI、アクティビティの種類、および処理方法）を送信します。 サポートがルールを設定します。

1. **監視して調整します。** セキュリティイベントは、[New Relic アカウント &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management)に転送されたCDN ログに表示されます。 定期的に検証し、ルールを調整する必要があるときはいつでもチケットを送信できます。 セルフサービスのインターフェイスが利用可能になったら、自分で変更を加えることができます。

>[!TIP]
>
>設定をリクエストする場合は、New Relic ログの例と、影響を受ける日付とページを含めます。 具体的な詳細は、ストアフロントに合ったルールをサポートが設定するのに役立ちます。

## 何が含まれ、何が含まれないか

高度なセキュリティは、より広範なセキュリティアプローチのひとつのレイヤーです。 次の表では、高度なセキュリティ機能、Commerce on Cloud Infrastructureに既に含まれているもの、および提供外の機能を示します。 これは要約であり、すべてを網羅しているわけではありません。

### アドバンスドセキュリティによる追加（追加費用、PaaSのみ）

| 能力 | オンラインストアにおける機能 | あなたに必要なアクション |
|---|---|---|
| **ボット管理** | 自動化されたトラフィックを特定し、役立つボットと有害なボットを区別します。それぞれのトラフィックを許可、ブロック、課題、制限できます。 | **はい。** 不正なボットが疑われる場合をブロックするベースラインルールは、デフォルトでONになっています。 その他のルールは、ストアフロントのAdobe サポートで設定されます。<br><br>既定のルールでは、`suspected-bad-bot`に関連付けられているトラフィックのみがブロックされます。 |
| **AI ボット管理** | AIのweb クローラーとフェッチャーを検出し、それぞれに対する処理方法のポリシーを設定できます。 | AI web クローラーにマッピングされたリクエストの`sigsci_tags`をNew Relic ログで確認し、ブロックまたはレート制限のルールとして追加します。 |
| **高度なレート制限** | トラフィックが多くのアドレスから来ている場合を含め、特定のページ、API、リソースに対して繰り返しリクエストを制限します。 | はい。 保護するページとAPIに対して、Adobe サポートで設定されます。<br><br> レート制限が必要なURLまたはパスを指定する必要があります。 ブランケットのレート制限が必要な場合は、ユーザーエージェント、ドメイン、パス正規表現、IPなどに基づいて制限できます。 |
| **動的な課題** | 実際の買い物客にほとんど影響を与えずに、疑わしい訪問者に適した課題を自動的に選択します。 | **はい、必要に応じて。** Adobe サポートで構成されています。<br><br> ブラウザーの課題または動的な課題を選択するユースケースは、`?query=1&size=5`など、様々なクエリパラメーターを持つURLに分散攻撃がある場合です。 |
| **レイヤー7 DDoS保護機能** | アプリケーションレイヤーで発生する大量のリクエストを、店舗に届く前にエッジで受け取ります。 | いいえ。 有効にすると自動的に動作します。 |

### Adobe Commerce on Cloud Infrastructureには既に含まれています

| 能力 | オンラインストアにおける機能 | あなたに必要なアクション |
|---|---|---|
| **レイヤー3および4のDDoS保護機能** | ネットワークレベルの攻撃から保護します。 Fastly CDNで自動的に有効になります。 | いいえ。 |
| **Web Application Firewall （WAF）** | OWASPのトップ 10を含む一般的なWeb アプリケーション攻撃に対する管理された保護。 実稼動環境で使用できます。 | いいえ。 Adobeによる管理。 |
| **既存のFastly VCL コントロール** | IP、ジオグラフィック、ユーザーエージェントのブロックなどのカスタムルール。 高度なセキュリティによって変更されることはなく、常にそれに沿って作業を行います。 | オプション。 独自のルールを管理できます。 |

### 高度なセキュリティの一部ではありません

| 能力 | オンラインストアにおける機能 | あなたに必要なアクション |
|---|---|---|
| **不正防止** | 高度なセキュリティにより、エッジでのトラフィックを保護します。 詐欺の支払いや取引を評価するものではありません。 | 専用の不正利用防止ソリューションの利用： |
| **顧客IDとアクセス管理** | 顧客と管理者がログインする方法とアクセスできる情報の管理は、引き続きストアの独自の設定の一部となります。 | IDとアクセス管理の方法とツールを利用する。 |
| **アプリケーションのセキュリティ対策とコンプライアンス** | セキュアな開発、脆弱性テスト、規制コンプライアンスプログラムは、高度なセキュリティの範囲外です。 | 専用のツールとプロセスを利用します。 |

>[!NOTE]
>
>あらゆる脅威に対応できるセキュリティ製品はありません。 高度なセキュリティは、自動化された大量のトラフィックがストアフロントに与える影響を軽減するように設計されています。 完全なセキュリティプログラムの代わりにはなりません。 Adobeとお客様のそれぞれの責任について詳しくは、[共有責任モデル &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-operations/security-and-compliance/shared-responsibility)を参照してください。

## ボットトラフィックとチューニングオプションの例

次に、観察されるトラフィックパターンに基づいてチューニングオプションを使用する方法の例をいくつか示します。

| トラフィックパターン | 確認すべきこと | 使用できる機能 | 参照 |
|---|---|---|---|
| 単一のIP、または多数のリクエストを送信する識別可能なIPのセット | 1つのIPの場合は、スキャンが行われているかどうかを確認します。 正当でない場合は、国コードブロックまたは通常のVCLを含むIP ブロックを使用します。 | VCL update<br>国コードブロック <br>特定の信号ブロックルール | [&#x200B; ルール条件の定義](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[&#x200B; システムシグナルの使用](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| 適切な認証なしにREST API エンドポイントに対する自動攻撃 | API エンドポイントと特定のパスエンドポイントを確認します。 | 次に基づくレート制限：<br>IP<br> ユーザーエージェント <br>地域<br> パス | [高度なレート制限ルールの操作](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| 操作されたクエリパラメーターを使用したキャッシュバスティング攻撃 | キャッシュの破棄が、フィルターされたナビゲーションまたはクエリ パラメーターの変更（例：`?size=9&color=red`）が原因かどうかを確認します。 | ブラウザーチャレンジまたはダイナミックチャレンジ | [&#x200B; チャレンジの種類](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| 不要なAIweb クローラーやフェッチャーによるコンテンツへのアクセス | トラフィックがAI web クローラー、検証済みボットなどのタグ付けされているかどうかを確認します。 | `sigsci_tags`でタグ付けされた信号に基づいてブロック | [&#x200B; システム シグナルの使用](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**ヘッドレスストアフロント。** ストアフロントが別のストアフロントプロバイダーによってホストまたは配信されている場合は、そのプロバイダーと協力して、ストアフロントページで利用可能なボット管理とセキュリティ機能を評価します。 高度なセキュリティは、Commerce on Cloud Infrastructure プロジェクトを通じて提供されるトラフィックに適用されます。

## よくあるご質問

**すべてのAdobe Commerce製品で高度なセキュリティを利用できますか？**

いいえ。 これは、Adobe Commerce on Cloud Infrastructure （PaaS）プロジェクトでのみ使用できます。

**高度なセキュリティが有効になると、ストアは完全に保護されますか？**

ベースライン保護と自動レイヤ 7 DDoS保護を取得できます。 ボットの管理とレート制限がユースケースに効果的であるためには、ストアフロントに合わせて設定する必要があります。 [高度なセキュリティの有効化が最初の手順](#enabling-advanced-security-is-the-first-step)です。

**自分で設定を変更できますか？**

まだ必要ありません。 現在、Adobe Commerce サポートでは、サポートチケットを通じて設定が変更されています。 Adobeでは、2027年初頭にAdobe Commerce向けのFastly モジュールにセルフサービスインターフェイスをリリースする予定です。

**高度なセキュリティはWeb アプリケーション ファイアウォールに取って代わりますか？**

いいえ。 WAFと、Commerce on Cloud Infrastructureに既に含まれているレイヤ 3および4のDDoS攻撃対策と並行して動作します。

**高度なセキュリティは不正行為を防止しますか？**

いいえ。 高度なセキュリティにより、ストアフロントを不要な自動トラフィックから保護します。 支払いや取引の不正防止は含まれていないので、専用の不正防止ソリューションを使用してください。

**高度なセキュリティのブロックを確認できますか？**

ボット管理とレート制限ルールのアクティビティは、New Relic アカウントに転送されるCDN ログに表示されます。 レイヤ 7 DDoS対策によってブロックされるトラフィックに関する詳細は、リクエストに応じてAdobe Commerce サポートから入手できます。

## 関連資料

高度なセキュリティと関連するセキュリティ ガイダンスについて詳しくは、次のリソースを参照してください。

### 高度なセキュリティ

- [Adobe Commerceの高度なセキュリティ](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [高度なセキュリティをリクエスト](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerceのトラフィックインサイト](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### 関連するセキュリティガイダンス

- [Web Application Firewall （WAF） サービス](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [レイヤ 3および4のDDoS保護対策](https://experienceleague.adobe.com/ja/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [共有責任モデル](https://experienceleague.adobe.com/ja/docs/commerce-operations/security-and-compliance/shared-responsibility)

### サポート

- [Adobe Commerce サポートチケットを送信](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
