---
title: AEM Assets統合のリリースノート
description: すべてのAEM Assets統合リリースについて詳しくは、リリースノートを参照してください。
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# AEM Assets統合のリリースノート

このリリースノートでは、AEM Assets統合のすべてのリリースについて説明します。次の内容が含まれます。

![新機能](../assets/new.svg)
![修正された問題](../assets/fix.svg)修正と改善
![既知の問題](../assets/bug.svg)既知の問題

通常の機能リリースバージョン以外でリリースされた機能の変更と修正については、_ホスト型サービスの更新_&#x200B;の節を参照してください。

今後のリリース、製品サポート、およびAEM Assets Integration拡張機能をサポートするAdobe Commerce バージョンについて詳しくは、「Adobe Commerce [&#x200B; リリーススケジュール &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-operations/release/planning/schedule)」および「[製品の可用性](https://experienceleague.adobe.com/en/docs/commerce-operations/release/product-availability)」のトピックを参照してください。

## ホスト型サービスの更新

このリリースノートでは、ホストされたサービスの通常の機能リリース以外で発生した機能変更と修正について説明します。

+++ホスト型サービスの更新

_2025年9月11日_

![新しい問題](../assets/new.svg)新しい`asset_matches`属性を持つ[&#x200B; カスタム自動一致](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} エンドポイントを更新しました。

_2025年2月11日_

![新しい問題](../assets/new.svg)これで、マーチャントは商品とカテゴリの画像を同期できます。

+++

## v1.4.13

_2026年12月14日_

[!BADGE Adobe Commerce バージョン 2.4.6以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1368 -->画像に画像の役割が割り当てられていない場合、[!DNL AEM Assets]から画像を削除しても[!DNL Catalog Service]から画像が削除されない問題を修正しました。 これらの削除が[!DNL Catalog Service]に同期されるようになったため、画像がストアフロントに表示されなくなりました。

## v1.4.12

_2026年10月28日_

[!BADGE Adobe Commerce バージョン 2.4.6以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1335 --> Adobe CommerceとAEM Assets間でビジュアライゼーションの所有権を切り替える際のカテゴリ画像の処理を修正しました。 AEM アセットの選択内容は、専用の`asset_role_image`属性に保存され、所有権が変更されたときに保持されるようになりました。 カテゴリ画像の読み取りと書き出しは、書き出し時にストアビュー固有の値を含め、AEM Assetsがビジュアライゼーションを所有する場合にAEM アセットロールの値を使用します。 カテゴリ `image`属性の既存のHTTP/HTTPS AEM アセット配信URLは、既存のアセットロール値を上書きすることなく、新しい属性に移行されます。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-2180 --> Adobe Commerceがビジュアライゼーションを所有する場合は`null`を、AEM Assetsがビジュアライゼーションを所有する場合はカテゴリーアセットロールの値を返すように、カテゴリ GraphQL `asset_role_image` フィールドを修正しました。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-2180 --> AEM アセットの役割が製品フィードで正しく書き出されなかった問題を修正しました。 これで、AEM アセットロールが正しく書き出されるようになりました。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1338 -->Adobe IMS、Commerce イベント、およびサービス ID パッケージの明示的な要件を復元し、明示的な`magento/framework`要件を削除するなど、パッケージの依存関係を更新しました。

## v1.4.9

_2026年10月7日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> `null`が配列オフセットとして使用されたため、管理画面でカテゴリを作成すると`Deprecated Functionality` エラーが表示される断続的な問題を修正しました。 これで、**新しいカテゴリ** フォームが非推奨（廃止予定）通知なしで読み込まれ、カテゴリを正常に作成できるようになりました。

## v1.4.8

_2026年10月5日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1339 --> AEM Assetsのカテゴリ画像がカタログに書き出されず、AEM Assetsがビジュアライゼーションオーナーであった場合にGraphQLの応答で返されない問題を修正しました。 画像を書き出すには、修正を適用した後で、AEM アセットをカテゴリに再割り当てします。

## v1.4.7

_2026年9月18日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1317 --> `workspace.json`のアップロードを含む&#x200B;**[!UICONTROL AEM Assets Integration]**&#x200B;設定を保存し、`Commerce Async Config Save` （Adobe Commerce 2.4.7で導入）を有効にして、テナントをARESに登録または更新できなかった問題を修正しました。 設定は正常に保存されたように見えましたが、App Builder OAuth値は変更されませんでした。 アップロードされた資格情報は、非同期コンシューマーによって正しく処理されるようになりました。

>[!IMPORTANT]
>
>非同期設定の保存が有効になっているカスタムマッチャーを使用する場合は、アップグレード後に`workspace.json` ファイルを再アップロードします。 手順については、[非同期設定の保存](synchronize/custom-match.md#async-config-save)を参照してください。

## v1.4.6

_2026年9月8日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1272 --> カスタム AEM イメージ ロールが同期中に保持されるようになりました。 4つの標準ロール （`image`、`small_image`、`thumbnail`、および`swatch_image`）に加えて、AEM `commerce:roles` メタデータフィールドのカスタム値が取り込まれ、Commerce product media-gallery dataにマッピングされます。 詳しくは、[&#x200B; カスタム自動一致](synchronize/custom-match.md)を参照してください。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerceでは、AEM Assets Integration拡張機能の更新を非同期で確認し、新しいバージョンが利用可能になったときに管理者に通知できるようになりました。 管理者は、`bin/magento aem:assets:check-update`を使用して手動チェックを実行することもできます。 詳しくは、[拡張機能の更新を確認する](get-started/check-for-updates.md)を参照してください。

## v1.4.5

_2026年8月3日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1321 --> ストアビューのアセットの表示に関する後方互換性の問題を修正しました。 非表示のストアビューを指定しない既存のアセット同期リクエストは、変更なしで引き続き機能します。

## v1.4.4

_2026年7月30日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)これで、AEM アセットの特定のストアビューを非表示にできるようになりました。 AEM Assetsが1つ以上のストアビューに対して画像を非表示としてマークすると、Commerceはその画像をそれらのストアビューのストアフロントから除外します。 管理者製品メディアギャラリーに、画像を非表示にするストアビューを示す&#x200B;**[!UICONTROL Store View Visibility]** フィールドが含まれるようになりました。<!-- Issue ACAP-1308 -->

![修正済みの問題](../assets/fix.svg) Page Builder統合パッケージが`magento/module-page-builder` パッケージを誤って必要とし、パッケージが個別にインストールされない問題を修正しました。

## v1.4.2

_2026年7月10日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg) アセットの役割の属性（画像、小さな画像、サムネール、スウォッチ画像）が空のストアビューレベルの値を蓄積し、デフォルト以外のストアビューで画像が見つからなくなる問題を修正しました。 これで、これらの属性はスコープ内でグローバルになり、既存の空のストアビュー行が削除され、画像がデフォルトのストアビューから正しく継承されるようになりました。<!-- Issue ACCS-1401 -->

## v1.4.1

_2026年6月15日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg) AEM Assets統合が有効になっている際に、管理者&#x200B;**[!UICONTROL System]** メニューに&#x200B;**[!UICONTROL OBSERVABILITY]** セクション ヘッダーが表示されず、**[!UICONTROL Subscription List]** リンクが見出しなしで表示される問題を修正しました。<!-- Issue ACAP-1302 -->

![修正済みの問題](../assets/fix.svg) Dynamic Media Open APIが有効になっていないインスタンスで、AEM Assets統合設定を保存すると、明確なメッセージではなく生のPHP警告が表示される問題を修正しました。 明確で一般的なエラーメッセージが表示されるようになりました。<!-- ACAP-1298 -->

## v1.4.0

_2026年6月12日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1101 -->一括アセット更新の呼び出しにより、全体的な安定性とイベント処理のパフォーマンスが向上しました。

## v1.3.7

_2026年6月2日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1246 --> Commerce管理者には、関連付けの代わりにアセット属性で同期されたAEM Assetsを検索、フィルタリング、並べ替え、レビューするための、アセット中心の[!UICONTROL Sync Status] リストが含まれています。 [AEM Assetsの同期ステータスの表示](get-started/sync-status.md){target=_blank}を参照してください。

## v1.3.6

_2026年5月14日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1268 -->画像またはアセットがAEMからCommerceの商品メディアギャラリーに読み込まれると、代替テキストが同期の一部として引き継がれます。 AEM Assetsでは、ストアビューごとに代替テキストを設定できます。 AEM Assets メタデータの[&#x200B; ローカライズされたalt テキスト &#x200B;](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}を参照してください。

## v1.3.5

_2026年4月1日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1223 -->構成可能な製品の管理者に、製品イメージの役割の重複セットが表示される問題を修正しました。

![修正済みの問題](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> アップグレードまたはデータパッチ中に統合性制約の違反を引き起こした`UpdateAssetImageRolesDataPatch`の問題を修正しました。

## v1.3.4

_2026年3月11日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue PAY-1041 --> Adobe Commerce 2.4.9-beta1およびPHP 8.5のサポートを追加しました。

![新しい問題](../assets/new.svg)<!-- Issue ACCS-169 --> **[!UICONTROL Program ID]**、**[!UICONTROL Environment ID]**、[**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} フィールドが、[&#x200B; ユーザーのIMS セッション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}に基づいて、ドロップダウンとして自動入力されるようになりました。

## v1.2.14

_2026年2月13日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACCS-171 --> ランタイムアクションのドロップダウンに、ページのリロード後に保存されていないワークスペースデータが表示される[&#x200B; カスタムマッチャー](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match)の問題を修正しました。

## v1.2.13

_2026年2月10日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACCS-171 --> [一致するカスタム &#x200B;](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}設定を簡素化する&#x200B;**[!UICONTROL Adobe I/O Workspace Configuration]** フィールドを追加しました。 マーチャントは、App Builder `workspace.json` ファイルをアップロードして、OAuth資格情報とランタイムアクションエンドポイントを自動的に入力できるようになりました。

## v1.2.12

_2026年1月29日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1206 --> アセットの同期中に、アセットの役割のカスタム属性の古い`no_selection`値が削除されず、一部の画像がEdge Delivery Servicesで正しく表示されない問題を修正しました。

## v1.2.11

_2026年1月15日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1180 --> AEM アセットはCDNによって動的に最適化されているため、ファイルサイズとディメンションを非表示にすることで、商品編集ページを改善しました。 AEM Assets統合が有効になっている場合に、ページが正しくプリレンダリングされるようになりました。

## v1.2.10

_2026年1月12日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1178 -->製品に画像があり、AEM Assets統合が有効になっている場合に、REST APIを介して製品のカスタム属性を更新できない問題を修正しました。 現在、製品カスタム属性はREST APIを介して正しく更新されます。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1172 -->製品編集ページの管理UIで、非表示の製品画像が非表示として表示されない問題を修正しました。 これで、画像の表示ステータスが正しく表示されるようになりました。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1170 -->逆シリアル化エラーにより、AEM Assetsの製品画像がAdobe Commerceに同期されない問題を修正しました。 これで、すべての画像属性（`image`、`small_image`、および`swatch_image`）が正しく同期されるようになりました。

## v1.2.7

_2025年11月6日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1169 --> **ミニカート**、**カート**、**チェックアウト** ページでAEM Assets統合を有効にした後、商品のサムネイル画像が一貫性なく表示される問題を修正しました。 これにより、ページを更新した後でも、あらゆるページをまたいで一貫性のある商品画像をレンダリングできます。

## v1.2.6

_2025年10月24日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1163 -->製品の一括更新要求が連続してステータス追跡フラグを停止し、後続の更新が正しく処理されなくなる問題を解決しました。 エラーが発生した場合でも、ステータスがリセットされるようになりました。

## v1.2.5

_2025年10月22日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1161 --> Adobe Commerce Adminで既存の画像マッピングの位置を更新すると、PHPのタイプエラーが発生する問題を修正しました。

## v1.2.4

_2025年10月17日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正された問題](../assets/fix.svg)<!-- Issue ACAP-1155 --> カスタム属性の全体的な安定性が向上しました。 非同期APIを使用する際に、カスタム属性が正しく更新されるようになりました。

![修正された問題](../assets/fix.svg)<!-- Issue ACAP-1074 -->これで、ベースリンク URLが定義されている場合、[製品アセットの同期](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank}が失敗しません。

## v1.2.3

_2025年10月2日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1135 -->製品属性の更新に関する問題を修正しました。 製品属性が期待どおりに更新され、更新が失敗した場合は、200応答ではなく適切なエラーが返されるようになりました。

## v1.2.2

_2025年9月18日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-1110 --> ミニカート、カート、チェックアウトページでの全体的な画像の安定性が向上しました。 これらのページの画像が正しく読み込まれるようになりました。

## v1.2.0

_2025年8月7日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1018 -->これで、管理者からAssets統合を設定する際に[&#x200B; ビジュアライゼーションオーナー](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank}を選択することで、画像アセットとメディアアセットのソースを選択できるようになりました。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1078 -->新しい`asset_matches`属性を持つ[&#x200B; カスタム自動一致](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} エンドポイントを更新しました。 この変更により、特定の`productSku`に関連付けられたすべてのアセットを返すために、独自のマッチングロジックを実装できます。

## v1.1.2

_2025年6月11日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-1041 --> Adobe Commerce 2.4.8およびPHP 8.4のサポートを追加しました。

## v1.1.0

_2025年4月23日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-955 -->これで、[&#x200B; カスタムドメイン URL](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url)をAEM配信URLの代わりに使用できます。 販売者がAEM ダッシュボードで&#x200B;**カスタムドメイン名**&#x200B;を設定した場合は、この&#x200B;**カスタムドメイン URL**&#x200B;をCommerceに追加する必要があります。

![修正済みの問題](../assets/fix.svg)<!-- Issue ACAP-987 --> AEM Assets同期プロセスの全体的なログを改善しました。

## v1.0.22

_2025年3月12日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新しい問題](../assets/new.svg)<!-- Issue ACAP-xx -->現在、[Assets セレクタ IMS クライアント ID](https://experienceleague.adobe.com/en/docs/commerce/aem-assets-integration/get-started/setup-synchronization)は、Assets セレクタで必要です。この機能を使用して、AEM Assets イメージと製品カテゴリおよびページビルダー生成コンテンツのマッピングを有効にします。

## v1.0.20

_2025年2月11日_

[!BADGE Adobe Commerce バージョン 2.4.5以降のリリースを]{type=Informative tooltip="サポート対象"} サポートしています。

![新規](../assets/new.svg)<!-- Issue ACAP-xx -->一般公開リリース。
