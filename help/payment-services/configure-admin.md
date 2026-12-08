---
title: '[!DNL Payment Services]の設定'
description: インストール後、ストア設定のAdminで[!DNL Payment Services]を設定できます。
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '3885'
ht-degree: 0%
---
# [!DNL Payment Services]の設定

管理者の便利な設定オプションを使用して、[!DNL Payment Services]をニーズに合わせてカスタマイズできます。

管理者で[!DNL Adobe Commerce]および[!DNL Magento Open Source]の[!DNL Payment Services]を設定する場合、これらの設定は&#x200B;_[!UICONTROL General Configuration]_&#x200B;の_[!UICONTROL Method]_ フィールドで設定された環境に適用されます。 設定フィールドで行った変更は、_[!UICONTROL Method]_&#x200B;の選択を切り替えることとは関係ありません。メソッドを切り替えた場合、選択はリセットされません。

複数のweb サイト（およびストアビュー）を持つ単一のCommerce インスタンスを実行する場合、一部のweb サイトに対して別のPayPal マーチャント アカウントが必要になる場合があります。 [!DNL Payment Services]は、インスタンスを設定し、グローバル（デフォルト）スコープでオンボーディングした後、管理者がweb サイトのスコープを指定したPayPal オンボーディングをサポートしています。 Web サイトに対応するPayPal アカウントをオンボーディングするための前提条件と完全な手順については、[Web サイトに対応する別のPayPal アカウントを接続する](connect-website-account.md)を参照してください。

Hyväを使用しているストアについては、[Hyvä Themes](hyva-themes.md#configure-payment-methods)および[Hyvä Checkout](hyva-checkout.md#configure-payment-methods)の設定手順と制限を参照してください。

## 一般設定

「_[!UICONTROL General Configuration]_」セクションで、加盟店の国を設定し、「支払いサービス」を有効にし、「サンドボックスのテスト」または「実稼動支払い」を選択します。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。

1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。

1. _[!UICONTROL Merchant Location]_&#x200B;に_[!UICONTROL Merchant Country]_ フィールドを設定します。 _[!UICONTROL Merchant Country]_&#x200B;が指定されていない場合は、一般設定の&#x200B;_[!UICONTROL Default Country]_&#x200B;が使用されます。

1. _[!UICONTROL Payment Services]_&#x200B;セクションにアクセスするには、_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_ セクションを展開します。

1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL General Configuration]_ セクションを展開します。

1. ストアの[!DNL Payment Services]を有効にするには、**Enable**&#x200B;を`Yes`に設定します。

1. **メソッド**&#x200B;の場合、ストアの[!DNL Payment Services]をまだテストしている場合は`Sandbox`に、ライブ支払いを有効にする準備ができている場合は`Production`に設定します。

1. [!UICONTROL Payment Services Sandbox ID]および[!UICONTROL Payment Services Production ID] フィールドに値が含まれていることを確認します。

   [!DNL Payment Services]は、[Commerce Services Connector](../landing/saas.md){target=_blank}を設定し、[!DNL Payment Services] ダッシュボードを初めて開いた後、これらのフィールドに自動的に入力します。 これらのIDは、Commerce Services データスペースを[!DNL Payment Services]にリンクします。

   >[!WARNING]
   >
   > Commerce Services Connectorでデータスペース IDを変更する必要がある場合は、[!DNL Payment Services] IDをリセットする必要があります。 「**決済サービス IDのリセット**」をクリックして、サンドボックス IDをリセットします。 [!DNL Payment Services] サンドボックス IDをリセットした場合は、再度オンボーディングする必要があります。

1. [!UICONTROL PayPal Merchant ID]および[!UICONTROL PayPal Merchant Status] フィールドに値が含まれていることを確認します。

   PayPalは、[!DNL Payment Services] ダッシュボードを初めて開いたときに、これらの値を自動的に提供します。

1. **[!UICONTROL Soft Descriptor]**&#x200B;に、カスタムテキスト（最大22文字）を入力し、`Soft descriptor`または既存の値を置き換えます。

   このテキストは、顧客の銀行取引明細書に表示され、様々な店舗、ブランド、カタログとの取引を区別するのに役立ちます。

1. [!DNL Payment Services] 2.17.0以降を使用して対象となるマーチャントである場合、**[!UICONTROL Over Capture Enabled]**&#x200B;を`Yes`に設定して[overcapture](over-capture.md)を有効にします。

   このオプションでは、支払い方法にPayPalのオーバーキャプチャ契約と[!UICONTROL Payment Action]の値`Authorize`が必要です。

1. **[!UICONTROL Save Config]**&#x200B;をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
| --- | --- | --- |
| [!UICONTROL Enable] | web サイト | Web サイトの[!DNL Payment Services]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | web サイト | PayPalのオーバーキャプチャ契約を持つ対象となるマーチャントの[&#x200B; オーバーキャプチャ &#x200B;](over-capture.md)を有効または無効にします。 [!DNL Payment Services] 2.17.0以降と`Authorize`の支払いアクションが必要です。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]`。 既定：`[!UICONTROL No]`。 |
| [!UICONTROL Method] | ストアビュー | ストアのメソッドまたは環境を設定します。 オプション：[!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | ストアビュー | サンドボックスのオンボーディング中に自動生成されるサンドボックスマーチャント ID。 |
| [!UICONTROL Payment Services Production ID] | ストアビュー | 本番環境でのオンボーディング中に自動生成される、本番環境のマーチャント ID。 |
| [!UICONTROL PayPal Merchant ID] | ストアビュー | PayPal アカウントの作成時に生成された、一意のPayPal加盟店アカウント ID。 |
| [!UICONTROL PayPal Merchant Status] | ストアビュー | PayPal加盟店IDのステータス。 |
| [!UICONTROL Soft Descriptor] | web サイトまたはストアビュー | Web サイトとストアビューにソフト記述子を追加して、ブランド、ストア、または製品ラインを描く顧客トランザクションに情報を追加します。 |

## Web サイトの別のPayPal アカウントを接続する

**複数のweb サイト** （およびストアビュー）で1つのCommerce インスタンスを実行する場合、一部のweb サイトに&#x200B;**異なるPayPal マーチャント アカウント**&#x200B;が必要になる場合があります。 [!DNL Payment Services]では、**グローバル** （デフォルト）スコープでインスタンスを設定してオンボーディングした後、管理画面で&#x200B;**web サイト範囲**&#x200B;のPayPal オンボーディングを完了できます。

以前のリリースでは、web サイト レベルのPayPal アカウントマッピングでは、通常、[&#x200B; サポート &#x200B;](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)またはAdobe担当者にお問い合わせください。 以下の前提条件を満たす場合は、**[!UICONTROL Connect different account]** アクションを使用します。

### 前提条件（グローバルスコープ）

**[!UICONTROL Connect different account]** コントロールは、**デフォルト/グローバル**&#x200B;設定のインスタンスに対して次の&#x200B;**すべて**&#x200B;が既にtrueである場合、**web サイト** スコープでのみ使用でき、有効になります。

1. [Commerce Services Connector](../landing/saas.md)のセットアップが完了しました。

1. [&#x200B; サンドボックスおよび実稼動](connect.md#configure-commerce-services)のAPI キー（公開および非公開）が管理者に保存されます。

1. **[!UICONTROL Payment Services Sandbox ID]**&#x200B;と&#x200B;**[!UICONTROL Payment Services Production ID]**&#x200B;は[一般設定](#general-configuration)に入力されています。

1. グローバル PayPal マーチャント アカウントが接続され、そのデフォルトのスコープのPayPal オンボーディングが完了しました（**[!UICONTROL PayPal Merchant ID]**&#x200B;および関連フィールドは、[一般設定](#general-configuration)で説明されているように、グローバル スコープに入力されます）。

   グローバル オンボーディングが不完全な場合、[!UICONTROL Website]の範囲の[!UICONTROL Payment Methods] > [!UICONTROL Payment Services]で[!UICONTROL Connect different account] ボタンが無効になります。 別のアカウントを接続する前に、Commerce Services Connectorの設定とPayPal オンボーディングをグローバル（デフォルト）範囲で完了します。

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields]の支払いオプションは、クレジットカードまたはデビットカードの支払い方法にシンプルで安全なチェックアウトを提供します。

詳しくは、[支払いオプション &#x200B;](payments-options.md#credit-card-fields)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Credit Card Fields]_ セクションを展開します。
1. 「**[!UICONTROL Title]**」に、チェックアウト時に表示される支払い方法の名前を変更するテキスト（必要に応じて）を入力します。
1. 支払いアクション [&#128279;](production.md#set-payment-services-as-payment-method)を設定するには、**[!UICONTROL Authorize]**&#x200B;または&#x200B;**承認とキャプチャ**&#x200B;を選択します。
1. チェックアウトページで支払い方法を優先するには、**[!UICONTROL Sort order]** フィールドに`Numeric Only`値を入力します。
1. **[!UICONTROL Show on checkout page]**&#x200B;の場合、`Yes`を選択して、チェックアウトページでクレジットカードのフィールドを有効にします。
1. **[!UICONTROL Vault Enabled]**&#x200B;の場合、`Yes`を選択して、チェックアウト用のクレジットカードの保管を有効にします。
1. **[!UICONTROL Vault Enabled in Admin]**&#x200B;で、`Yes`を選択して、保管されているクレジットカードを使用して顧客の注文を作成できるようにします。
1. **[!UICONTROL 3D Secure authentication]**&#x200B;を有効にするには（`Off`をデフォルトで有効にする）、`Always`または`When required`を選択します。
1. **[!UICONTROL Debug Mode]**&#x200B;の場合、「`Yes`」を選択してデバッグモードを有効にするか、「`No`」を選択して無効にします。
1. **[!UICONTROL Save Config]**&#x200B;をクリックして変更を保存します。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Title] | ストアビュー | チェックアウト時に支払い方法ビューでこの支払いオプションのタイトルとして表示するテキストを追加します。 オプション：[!UICONTROL text field] |
| [!UICONTROL Payment Action] | web サイト | 指定された支払い方法の[支払いアクション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 オプション：[!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | ストアビュー | チェックアウトページで指定した支払い方法の並べ替え順序。 `Numeric Only`値 |
| [!UICONTROL Show on checkout page] | web サイト | チェックアウトページでクレジットカード情報フィールドを有効または無効にします。 オプション：[!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | ストアビュー | [&#x200B; クレジットカードの資格情報の保管](vaulting.md)を有効または無効にします。 オプション：[!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | ストアビュー | 管理者[&#128279;](vaulting.md)の顧客に対する注文を マーチャントが優先支払い方法を使用して完了する機能を有効または無効にします。 オプション：[!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | web サイト | [3DS セキュア認証](security.md#3ds)を有効または無効にします。 オプション：[!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | web サイト | デバッグモードを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

[[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096)では、ゲストチェックアウト時にカードと配送情報を保存して、今後の購入を迅速に行うことができます。

詳しくは、[支払いオプション &#x200B;](payments-options.md#fastlane-button)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Fastlane]_ セクションを展開します。
1. 有効にするには、**[!UICONTROL Enable Fastlane]**&#x200B;の`Yes`を選択します（`No`は無効にします）。

   >[!NOTE]
   >
   > [!UICONTROL Fastlane]が有効になっている場合、[!UICONTROL Credit Card Fields]支払いオプションは無効になります。

1. 「**[!UICONTROL Title]**」に、チェックアウト時に表示される支払い方法の名前を変更するテキスト（必要に応じて）を入力します。 既定のタイトルは`Credit Card (via Fastlane)`です
1. 支払いアクション [&#128279;](production.md#set-payment-services-as-payment-method)を設定するには、**[!UICONTROL Authorize]**&#x200B;または&#x200B;**承認とキャプチャ**&#x200B;を選択します。
1. **[!UICONTROL 3D Secure Authentication for Fastlane]**&#x200B;を有効にするには（デフォルトでは`Off`）、EUの規制に準拠する`When required`を選択するか、追加の不正利用防止レイヤーを追加する`Always`を選択します。

   >[!NOTE]
   >
   > カード発行者が3D セキュア認証を必要とする場合、[!UICONTROL Payment Services]設定に関係なく、この手順を回避することはできません。

1. チェックアウトページで支払い方法を優先するには、**[!UICONTROL Sort order]** フィールドに`Numeric Only`値を入力します。
1. Adobe Commerceのチェックアウト中に[!UICONTROL Fastlane] ブランディングを有効にするかどうかを指定するには、**[!UICONTROL Enable messaging]** フィールドを`Yes`に設定します。
1. **[!UICONTROL Save Config]**&#x200B;をクリックして変更を保存します。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Enable Fastlane] | ストアビュー | チェックアウトページで[!DNL Fastlane]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | ストアビュー | チェックアウト時に支払い方法ビューでこの支払いオプションのタイトルとして表示するテキストを追加します。 デフォルト値は`Credit Card (via Fastlane)`です。 オプション：[!UICONTROL text field] |
| [!UICONTROL Payment Action] | web サイト | 指定された支払い方法の[支払いアクション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 オプション：[!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | ストアビュー | Fastlane[&#128279;](security.md#3ds)の3D セキュア認証を有効または無効にします。 オプション：[!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | ストアビュー | チェックアウトページで指定した支払い方法の並べ替え順序。 `Numeric Only`値 |
| [!UICONTROL Enable messaging] | ストアビュー | Adobe Commerceのチェックアウト時に[!UICONTROL Fastlane] ブランディングを有効にするかどうかを指定します。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

### オプション。 スタイルの詳細設定

これらのオプション設定は、web サイトでの[!UICONTROL Fastlane]の表示方法をカスタマイズできます。

>[!TIP]
>
>アクセシビリティガイドラインを満たさないスタイルは、デフォルト設定に戻ります。

1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Fastlane]_ セクションに移動します。
1. _[!UICONTROL Advanced Style Settings (optional)]_&#x200B;セクションを展開します。
1. 必要に応じて設定を変更します。
1. **[!UICONTROL Save Config]**&#x200B;をクリックして変更を保存します。

カスタマイズについて詳しくは、[PayPal Developer Docs](https://developer.paypal.com/limited-release/accelerated-checkout-bt/)を参照してください。

#### ルート設定

これらのオプション設定は、全体的な[!UICONTROL Fastlane] チェックアウトコンポーネントを変更します。

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Background Color] | ストアビュー | コンポーネントの背景色を定義します。 `RGB`値のみ |
| [!UICONTROL Border Color] | ストアビュー | コンポーネントの境界線カラーを定義します。 `RGB`値のみ |
| [!UICONTROL Font Family] | ストアビュー | コンポーネントのフォントを設定します。 テーマで使用できるフォントのみが表示されます |
| [!UICONTROL Font Size Base] | ストアビュー | フォントのサイズを定義します。 `px` （ピクセル）値のみ |
| [!UICONTROL Padding] | ストアビュー | コンポーネントのパディングを設定します。 `px` （ピクセル）値のみ |
| [!UICONTROL Primary Color] | ストアビュー | コンポーネントのメインカラーを定義します。 `RGB`値のみ |
| [!UICONTROL Text Color] | ストアビュー | コンポーネントのテキストのメインカラーを定義します。 `RGB`値のみ |

#### 入力設定

これらのオプション設定は、[!UICONTROL Fastlane] コンポーネントの顧客入力フィールドに適用されます。

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Background Color] | ストアビュー | コンポーネントの背景色を定義します。 `RGB`値のみ |
| [!UICONTROL Border Color] | ストアビュー | コンポーネントの境界線カラーを定義します。 `RGB`値のみ |
| [!UICONTROL Border Radius] | ストアビュー | 境界線の半径を定義します。 `px` （ピクセル）値のみ |
| [!UICONTROL Border Width] | ストアビュー | 境界線の幅を定義します。 `px` （ピクセル）値のみ |
| [!UICONTROL Focus Border Color] | ストアビュー | コンポーネントのフォーカスの境界線カラーを定義します。 `RGB`値のみ |
| [!UICONTROL Text Color Base] | ストアビュー | コンポーネントのテキストのメインカラーを定義します。 `RGB`値のみ |

## [!UICONTROL Apple Pay]

[!DNL Apple Pay]を使用すると、マーチャントは安全で高速かつシームレスなチェックアウト体験を提供でき、1 アカウントにつき最大99 ドメインをサポートできます。 **Safari** （macOSおよびiOS）では、[!DNL Apple Pay] ボタンは、チェックアウトの開始時（express）と最終チェックアウトページの両方で、お客様のデバイスから支払い、連絡先、配送情報を自動的に入力します。 **Chrome、Firefox、またはMicrosoft Edge**&#x200B;では、[!DNL Apple Pay]は&#x200B;**express チェックアウト**&#x200B;および&#x200B;**最終チェックアウト手順**&#x200B;中に利用できます。 デスクトップでは、QR コードと&#x200B;**iPhone** （iOS 18以降）を使用して、買い物客はApple支払い用紙で支払いを完了できます。 Express チェックアウトを行う場所で、**[!UICONTROL Show Apple Pay on product detail page]**&#x200B;またはその他のプレースメントが有効になっていることを確認してください。

>[!IMPORTANT]
>
> Appleは、未確認のドメインからの支払いを拒否します。 加盟店は、Appleの「支払い」ボタンが使用されているドメインを確認する必要があります。 国の制限が適用されます。 ドメイン認証要件について詳しくは、[Apple Pay ドキュメント &#x200B;](https://developer.apple.com/documentation/applepayontheweb/)を参照してください。

詳しくは、[支払いオプション &#x200B;](payments-options.md#apple-pay-button)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Apple Pay]_ セクションを展開します。
1. 「**[!UICONTROL Title]**」に、チェックアウト時に表示される支払い方法の名前を変更するテキスト（必要に応じて）を入力します。
1. 支払いアクション [&#128279;](production.md#set-payment-services-as-payment-method)を設定するには、**[!UICONTROL Authorize]**&#x200B;または&#x200B;**[!UICONTROL Authorize and Capture]**&#x200B;を選択します。
1. Adobe Commerceで[!DNL Apple Pay] オプションを有効にする場所を指定するには、必要に応じて次のオプションで`Yes`を選択します。
   * **[!UICONTROL Show Apple Pay on checkout page]**
   * **[!UICONTROL Show Apple Pay at start of checkout]**
   * **[!UICONTROL Show Apple Pay on product detail page]**
   * **[!UICONTROL Show Apple Pay in mini cart preview]**
   * **[!UICONTROL Show Apple Pay on cart page]**
1. デバッグモードを有効にするには、**[!UICONTROL Debug Mode]**&#x200B;の`Yes`を選択します（`No`は無効にします）。
1. 変更を保存するには、「**[!UICONTROL Save Config]**」をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Title] | ストアビュー | チェックアウト時に支払い方法ビューでこの支払いオプションのタイトルとして表示するテキストを追加します。 オプション：[!UICONTROL text field] |
| [!UICONTROL Payment Action] | web サイト | 指定された支払い方法の[支払いアクション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 オプション：[!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | web サイト | チェックアウトページで[!DNL Apple Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | ストアビュー | チェックアウトフローの開始時に[!DNL Apple Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | ストアビュー | チェックアウトページで指定した支払い方法の並べ替え順序。 `Numeric Only`値 |
| [!UICONTROL Show Apple Pay on product detail page] | ストアビュー | 製品詳細ページで[!DNL Apple Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | ストアビュー | ミニカートのプレビューで[!DNL Apple Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | ストアビュー | カートページで[!DNL Apple Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | web サイト | デバッグモードを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

[!UICONTROL Google Pay]支払いオプションを使用すると、販売者は買い物客にGoogle Payを提供でき、買い物客はデバイスでGoogle Walletを使用して購入できます。

詳しくは、[支払いオプション &#x200B;](payments-options.md#google-pay-button)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Google Pay]_ セクションを展開します。
1. （オプション） **[!UICONTROL Title]** フィールドに新しい名前を入力して、チェックアウト時に表示される支払い方法の名前を変更します。
1. [**[!UICONTROL Authorize]**&#x200B;または&#x200B;**[!UICONTROL Authorize and Capture]**&#x200B;を選択して、支払いアクション &#x200B;](production.md#set-payment-services-as-payment-method)を設定します。
1. Adobe Commerceで[!DNL Google Pay] オプションを有効にする場所を指定するには、必要に応じて次のオプションで`Yes`を選択します。
   * **[!UICONTROL Show Google Pay on checkout page]**
   * **[!UICONTROL Show Google Pay at start of checkout]**
   * **[!UICONTROL Show Google Pay on product detail page]**
   * **[!UICONTROL Show Google Pay in mini cart preview]**
   * **[!UICONTROL Show Google Pay on cart page]**
1. Googleの支払い明細の後に&#x200B;**Googleの支払いレビュー** ページを表示するかどうかを選択するには、**[!UICONTROL Skip Review]**&#x200B;を`Yes`または`No`に設定します。 `Yes`に設定すると、サポートされているExpress フローは、Google支払いシート **（クライアント側の送料）の**&#x200B;配送方法を示し、追加のレビュー手順なしで完了する場合があります。 `No`に設定すると、買い物客は支払い前にレビューページで送料と合計を確認できます。
1. **[!UICONTROL 3D Secure authentication]**&#x200B;を有効にするには（`Off`をデフォルトで有効にする）、`Always`または`When required`を選択します。
1. デバッグモードを有効にするには、**[!UICONTROL Debug Mode]**&#x200B;の`Yes`を選択します（`No`は無効にします）。
1. 必要に応じて&#x200B;**[!UICONTROL Button Color]**、**[!UICONTROL Button Type]**&#x200B;および&#x200B;**[!UICONTROL Button Style]**&#x200B;を選択して、_[!UICONTROL Google Pay]_&#x200B;ボタンの外観を設定します。
1. 高さを設定するには、**[!UICONTROL Button Style]**&#x200B;で定義されている高さの既定値を使用します。
1. 変更を保存するには、「**[!UICONTROL Save Config]**」をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Title] | ストアビュー | チェックアウト時に支払い方法ビューにこの支払いオプションに表示されるテキストラベルを指定します。 オプション：`[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | web サイト | 指定された支払い方法の[支払いアクション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods)。 オプション：`[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | web サイト | チェックアウトページで[!DNL Google Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | ストアビュー | チェックアウトフローの開始時に[!DNL Google Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | ストアビュー | チェックアウトページで指定した支払い方法の並べ替え順序。 `Numeric Only`値 |
| [!UICONTROL Show Google Pay on product detail page] | ストアビュー | 製品詳細ページで[!DNL Google Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | ストアビュー | ミニカートのプレビューで[!DNL Google Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | ストアビュー | 買い物かごページの[!DNL Google Pay]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | ストアビュー | `[!UICONTROL Yes]`に設定すると、対象となる[!DNL Google Pay]のExpress フローでは、支払い用紙の後に別のレビューページを省略できます。Google支払い用紙に配送方法が表示されます。 `[!UICONTROL No]`に設定すると、買い物客はレビューページに進み、配送と合計を確認します。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | ストアビュー | [3D セキュア認証](security.md#3ds)を有効または無効にします。 オプション：[!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | web サイト | デバッグモードを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | ストアビュー | [!DNL Google Pay] ボタンの色を定義します。 オプション：`[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | ストアビュー | [!DNL Google Pay] ボタンの種類を定義します。 オプション：`[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

詳しくは、[Google Pay API リクエストオブジェクトオプション &#x200B;](https://developers.google.com/pay/api/web/reference/request-objects)のドキュメントを参照してください。

## [!DNL PayPal Payment Buttons]

[!DNL PayPal payment buttons]の支払いオプションは、顧客にシンプルで迅速かつ安全なチェックアウトプロセスを提供します。

詳しくは、[支払いオプション &#x200B;](payments-options.md#paypal-payment-buttons)を参照してください。

[!DNL PayPal payment buttons]の設定

管理画面でPayPal支払いボタン支払いオプションを有効にして設定できます。

[!DNL Payment Services] 2.17.0以降では、**[!UICONTROL Skip Review]**&#x200B;は、買い物客がPayPal支払いモーダルを離脱した後にPayPal Express Checkoutに加盟店レビューページを含めるかどうかを制御します。 このレビューページは、PayPalの支払い方法とは別のものです。 詳しくは、[PayPal Express レビューページ &#x200B;](payments-options.md#paypal-express-review-page)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL PayPal payment buttons]_ セクションを展開します。
1. チェックアウト時に表示される支払い方法の名前を変更するには、_[!UICONTROL Title]_&#x200B;フィールドを編集します。
1. 支払いアクション [&#128279;](production.md#set-payment-services-as-payment-method)を設定するには、**[!UICONTROL Authorize]**&#x200B;または&#x200B;**[!UICONTROL Authorize and Capture]**&#x200B;を選択します。
1. PayPal Express Checkoutの場合、**[!UICONTROL Skip Review]**&#x200B;を`No`に設定して、買い物客が注文する前に加盟店レビューページを表示するか、`Yes`にスキップします。
1. チェックアウトページで支払い方法を優先するには、**[!UICONTROL Sort order]** フィールドに`Numeric Only`値を入力します。
1. [後払いメッセージ &#x200B;](payments-options.md#pay-later-button)を有効または無効にするには、**[!UICONTROL Display Pay Later Message]**&#x200B;の`Yes`/`No`を選択します。

   * [後払いメッセージ &#x200B;](payments-options.md#pay-later-button)を有効にすると、**[!UICONTROL Configure Messaging]** モーダルボタンが表示され、**[!UICONTROL PayPal Pay Later messaging]**&#x200B;のスタイルを設定できます。

1. Adobe CommerceでPayPal支払いボタンを有効にする場所を指定するには、必要に応じて次のオプションで`Yes`を選択します。
   * **[!UICONTROL Show buttons on checkout page]**
   * **[!UICONTROL Show buttons at start of checkout]**
   * **[!UICONTROL Show buttons on product detail page]**
   * **[!UICONTROL Show buttons in mini cart preview]**
   * **[!UICONTROL Show buttons on cart page]**
1. Venmoを支払いオプションとして有効にするには、**[!UICONTROL Venmo Enabled]**&#x200B;の`Yes`を選択します。
1. 支払いオプション （PayPal スマートボタン）としてクレジットカードとデビットカードを有効にするには、**[!UICONTROL Credit and Debit Card Enabled]**&#x200B;の`Yes`を選択します。
1. [PayPal Pay Later](payments-options.md#pay-later-button)支払いオプションを有効または無効にするには、**[!UICONTROL PayPal Pay Later Enabled]**&#x200B;の`Yes`/`No`を選択します。
1. デバッグモードを有効にするには、**[!UICONTROL Debug Mode]**&#x200B;の`Yes`を選択します（`No`は無効にします）。
1. 変更を保存するには、「**[!UICONTROL Save Config]**」をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Title] | ストアビュー | チェックアウト時に支払い方法ビューでこの支払いオプションのタイトルとして表示するテキストを追加します。 オプション：テキストフィールド |
| [!UICONTROL Payment Action] | web サイト | 指定された支払い方法の[支払いアクション &#x200B;](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"}。 オプション：[!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | ストアビュー | [!DNL Payment Services] 2.17.0以降では、PayPal Express チェックアウトのマーチャントのレビューページを制御します。 PayPal支払いモーダルの後にページを表示するには`[!UICONTROL No]`に、スキップするには`[!UICONTROL Yes]`に設定します。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]`。 既定：`[!UICONTROL Yes]`。 |
| [!UICONTROL Display Pay Later Message] | web サイト | ショッピングカート、商品ページ、ミニカート、チェックアウトフロー中に、PayPal Pay Later メッセージを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | ストアビュー | PayPal Pay Later Messagingのスタイルを変更する。 オプション：`[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | ストアビュー | チェックアウトページで[!DNL PayPal payment buttons]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | ストアビュー | チェックアウトフローの開始時に[!DNL PayPal payment buttons]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | ストアビュー | チェックアウトページで指定した支払い方法の並べ替え順序。 `Numeric Only`値 |
| [!UICONTROL Show buttons on product detail page] | ストアビュー | 製品詳細ページで[!DNL PayPal payment buttons]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | ストアビュー | ミニカートのプレビューで[!DNL PayPal payment buttons]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | ストアビュー | カートページで[!DNL PayPal payment buttons]を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | ストアビュー | このオプションは、**US**&#x200B;のマーチャントと購入者にのみ適用されます。 有効にすると、すべてのExpress PayPal支払いが利用可能な場合、PayPal モバイルアプリ経由で行われます。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | ストアビュー | このオプションは、**US**&#x200B;のマーチャントと購入者にのみ適用されます。 **yes**&#x200B;に設定すると、購入者の電子メールと電話番号がPayPal支払いモーダルに表示されます。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | ストアビュー | 支払いボタンが表示されるVenmo支払いオプションを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | ストアビュー | 支払いボタンが表示されるクレジットカードとデビットカードのオプションを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | ストアビュー | 支払いボタンが表示されるPayPal Pay Later支払いオプションの表示を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | web サイト | デバッグモードを有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

## 現地での支払い方法

ローカル支払い方法（LPM）は、銀行振込やローカライズされた支払いソリューションなど、地域固有およびローカルの支払い方法と、既存のカードベースのオプションをサポートします。 マーチャントは、Commerce設定内で利用可能なLPMを直接有効または無効にできます。 利用可能な支払い方法について詳しくは、[支払いオプション &#x200B;](payments-options.md#local-payment-methods)を参照してください。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL Local Payment Methods]_ セクションを展開します。
1. **[!UICONTROL Active]**&#x200B;の場合、`Yes`を選択してLPMを有効にするか、`No`を選択して無効にします。
1. **[!UICONTROL Title]**&#x200B;の場合、チェックアウト時に支払い方法の名前として表示するテキストを入力します。 このタイトルは、受注グリッドにも表示されます。
1. **[!UICONTROL Allowed Payment Methods]**&#x200B;で、提供する支払い方法を選択します。 利用可能な支払い方法は、購入者の請求先住所とweb サイトの基本通貨によって異なります。
1. **[!UICONTROL Sort Order]**&#x200B;に数値を入力して、使用可能な支払い方法のリスト内のLPMの表示位置を決定します。
1. 変更を保存するには、**[!UICONTROL Save Config]**&#x200B;をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Active] | web サイト | ローカル支払い方法を有効または無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | ストアビュー | チェックアウト時および受注グリッドに表示される支払方法名。 オプション：[!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | web サイト | 提供するLPMのSelect。 メソッドは、請求先住所とweb サイトの通貨がメソッドの要件に一致する顧客にのみ表示されます。 オプション：`Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | ストアビュー | 使用可能な支払い方法のリスト内のLPM グループの表示位置。 この設定は、すべてのLPMにグループとして適用されます。個々のLPMは個別に並べ替えることはできません。 `Numeric Only`値 |

>[!NOTE]
>
>各現地決済方法（LPM）には、特定の国と通貨の要件があります。 支払い方法は、顧客の請求先国とweb サイトの基本通貨が要件に一致する場合にのみ表示されます。 例えば、ベース通貨がEURの場合、ベルギーの請求先住所を持つ顧客に対してのみBancontactが表示されます。

## 行項目

ライン項目は、商品の詳細、数量、価格などの詳細な注文情報をPayPalに送信します。 システムは、デフォルトでこの機能を有効にします。 詳しくは、[行項目](line-items.md)を参照してください。

### 設定オプション

| フィールド | 範囲 | 説明 |
|---|---|---|
| [!UICONTROL Line Items Enabled] | web サイト | PayPalへの行項目と金額の内訳の送信を有効または無効にします。 [!DNL Payment Services]でサポートされていないカスタム料金を追加するサードパーティの拡張機能を使用する場合は、この設定を無効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

## ボタンのスタイル

支払いボタンの&#x200B;_[!UICONTROL Button style]_&#x200B;オプションを設定することもできます。

1. _管理者_ サイドバーで、**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**&#x200B;に移動します。
1. 左側のパネルで、**[!UICONTROL Sales]**&#x200B;を展開し、**[!UICONTROL Payment Methods]**&#x200B;を選択します。
1. _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_&#x200B;セクションを展開します。
1. _[!UICONTROL Payment Services]_&#x200B;セクションで、_[!UICONTROL PayPal Smart Button Styling]_ セクションを展開します。
1. レイアウトを設定するには、**[!UICONTROL Layout]**&#x200B;の`Vertical`または`Horizontal`を選択します
1. 色を設定するには、**[!UICONTROL Color]**&#x200B;の使用可能な色から選択します。
1. シェイプを設定するには、**[!UICONTROL Shape]**&#x200B;の`Rectangular`または`Pill`を選択します。
1. デフォルトの高さを使用するには、**[!UICONTROL Use Default Height]**&#x200B;の`Yes`または`No`を選択します。
1. カスタムの高さを設定するには、**[!UICONTROL Height]**&#x200B;に必要なピクセル高さを追加します。
1. キャッチフレーズを設定するには、**[!UICONTROL Tagline]**&#x200B;の`Yes`または`No`を選択します。
1. 変更を保存するには、「**[!UICONTROL Save Config]**」をクリックします。
1. **[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動し、**[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

### 設定オプション

| フィールド | 範囲 | 説明 |
|--- |--- |--- |
| [!UICONTROL Layout] | ストアビュー | Paypal支払いボタンのレイアウトのスタイルを定義します。 オプション：`[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]` |
| [!UICONTROL Color] | ストアビュー | Paypal支払いボタンの色を定義します。 オプション：[!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]` |
| [!UICONTROL Shape] | ストアビュー | Paypal支払いボタンの形状を定義します。 オプション：`[!UICONTROL Rectangular]` / `[!UICONTROL Pill]` |
| [!UICONTROL Use Default Height] | ストアビュー | PayPal支払いボタンでデフォルトの高さを使用するかどうかを定義します。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Height] | ストアビュー | PayPal支払いボタンの高さを定義します。 デフォルト値：なし |
| [!UICONTROL Label] | ストアビュー | PayPalの支払いボタンに表示されるラベルを定義します。 オプション：`[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]` |
| [!UICONTROL Tagline] | ストアビュー | taglineを有効にします。 オプション：`[!UICONTROL Yes]` / `[!UICONTROL No]` |

## キャッシュをフラッシュする

_設定_&#x200B;で設定を変更する場合は、ストアに最新の設定が表示されるように、手動でキャッシュをフラッシュします。

1. _管理者_ サイドバーで、**[!UICONTROL System]** > **[!UICONTROL Cache Management]**&#x200B;に移動します。
1. **[!UICONTROL Flush Cache]**&#x200B;をクリックして、無効なすべてのキャッシュを更新します。

キャッシュ管理テーブルのキャッシュタイプのステータスが`INVALIDATED`の場合、ストアにその項目の最新の設定が表示されない可能性があります。 キャッシュをフラッシュしてストアを更新し、最新の設定を表示します。

ストアに正しい設定が表示されていることを確認するには、定期的に[&#x200B; キャッシュをフラッシュします](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/cache-management)。

## 役割の設定

管理者ユーザーがCommerce Adminで注文を作成および管理できるようにするには、[!DNL Payment Services]固有のリソースをユーザーロールに対して有効にします。

役割の管理方法については、[&#x200B; ユーザーの役割](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles)を参照してください。

役割にリソースを割り当てる場合は、次を選択する必要があります。

* **[!DNL Payment Services]**&#x200B;でのお支払い – このリソースを使用すると、管理画面で注文を作成する際に、支払い方法として[!DNL Payment Services]のクレジットカードを利用できるようになります。 **アクション**&#x200B;親リソースを選択すると、このリソースも選択されます。

* **[!DNL Payment Services]** – このリソースには、**ダッシュボード**&#x200B;および&#x200B;**SaaS サービスプロキシ**&#x200B;のリソースが含まれています。これも選択する必要があります。 [!DNL Payment Services]が&#x200B;_Sales_ メニューに表示されていることを確認します。

  ![決済サービスリソース &#x200B;](assets/roles-payments.png){width="400" zoomable="yes"}


## カード保管

お客様が自分のマイアカウントにクレジットカード情報を保存し、今後の購入に使用できるようにする機能を有効にできます。

管理画面のカード保管を使用して、既存顧客に対する後続の注文を完了することもできます。

[&#x200B; クレジットカードのフィールド設定](#credit-card-fields)でカードの保管を有効または無効にします。

詳しくは、[&#x200B; クレジットカードの保管](vaulting.md)を参照してください。

## 3DS

3DSは、お客様や販売者を店舗での不正行為から守り、欧州連合（EU）基準への準拠を可能にします。

[&#x200B; クレジットカードのフィールド設定](#credit-card-fields)で3DSを有効または無効にします。

詳細については、「[3DS in Security](security.md#3ds)」を参照してください。

## 複数のPayPal アカウントを使用

[!UICONTROL Payment Services]では、web サイト レベルで&#x200B;**1**&#x200B;個の加盟店アカウント内で複数のPayPal アカウントを使用できます。 例えば、複数の国（異なる[通貨](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/currency/currency)を使用している）で店舗を運営している場合、またはビジネスの一部にAdobe Commerceを使用する場合に&#x200B;_all_&#x200B;ではなく、複数のPayPal アカウントを使用するように加盟店アカウントを設定できます。

Web サイト、ストア、ストアビューの階層について詳しくは、[&#x200B; サイト、ストア、およびビューの範囲](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views)を参照してください。

**グローバル**&#x200B;のCommerce サービスとPayPal オンボーディングが完了した後、管理者から&#x200B;**異なるPayPal アカウントを個々のweb サイト**&#x200B;に接続するには、**[!UICONTROL Website]**&#x200B;の範囲で&#x200B;**[!UICONTROL Connect different account]**&#x200B;を使用します。 「[Web サイトの別のPayPal アカウントを接続する](#connect-a-different-paypal-account-for-a-website)」を参照してください。

CLIを使用した複数のPayPal アカウントのスコープの設定について詳しくは、[&#x200B; コマンドライン設定](configure-cli.md#configure-scope-via-cli)を参照してください。
