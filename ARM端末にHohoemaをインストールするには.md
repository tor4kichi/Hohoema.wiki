HohoemaはARM端末向けにはストアアプリを提供していません。
これは開発者の手元でしっかりとしたテストができる環境ではないためです。

そこで有志の方にARM端末でのテストにご協力いただけないかと思い、このページを作りました。

ARM端末にHohoemaのパッケージを自主インストールするのは、結構な手間が掛かります。
また正常に動作するかもわかりませんので、その点ご了承の上でご協力いただければ幸いです。



## インストール手順

### PC側の準備
1. Windows 10 のデスクトップPC（ホストPC）とインストールしたいWindows 10 Mobile 端末を用意します
* PCからモバイル端末にアプリパッケージをインストールするツールを利用するために、**デスクトップPC**に [Windows 10 SDK](https://developer.microsoft.com/ja-jp/windows/downloads/windows-10-sdk) を導入します
* Hohoemaの[リリースページ](https://github.com/tor4kichi/Hohoema/releases)からARM端末向けのパッケージをダウンロードします


### モバイル側の準備
1. Win10M端末にアプリの証明書をインストールします（各パッケージのリリースページを確認してください）


### インストール
1. デスクトップPCにWin10M端末をUSB接続します（または両端末を同一サブネットのネットワークに接続でも可）
* Win10M端末を「サイドローディングモード」に設定します
* [WinAppDeployCmd ツールでユニバーサル Windows アプリをインストールする](https://msdn.microsoft.com/library/windows/apps/xaml/mt203806.aspx)を参考にインストールします

* WinAppDeployCmd device で接続されたデバイスを列挙して、IPまたはGUIDを把握します
* IPまたはGUIDを使ってのコマンドを実行します

`WinAppDeployCmd install -file "[展開先フォルダのパス]\NicoPlayerHohoema_0.2.1.0_arm.appxbundle" -ip <ip> `

`WinAppDeployCmd install -file "[展開先フォルダのパス]\NicoPlayerHohoema_0.2.1.0_arm.appxbundle" -guid <guid> `

* ※ \ （バックスラッシュ）は日本語環境では半角の ￥ 記号で表示されます
* ※ -file に指定するパッケージのバージョン番号はダウンロードしたファイルの数字に置き換えてください
* ※ [展開先フォルダのパス] は NicoPlayerHohoema_x.x.x.0_Test.zip を展開したフォルダへのパスに置き換えてください
