HohoemaはARM端末向けにはストアアプリを提供していません。
これは開発者の手元でしっかりとしたテストができる環境ではないためです。

そこで有志の方にARM端末でのテストにご協力いただけないかと思い、このページを作りました。

ARM端末にHohoemaのパッケージを自主インストールするのは、結構な手間が掛かります。
また正常に動作するかもわかりませんので、その点ご了承の上でご協力いただければ幸いです。


#### フィードバックのお願い
「インストール手順の修正」や「端末へのインストール後の動作」などのフィードバックをいただける場合には 

* twitter: [@tor4kichi](https://twitter.com/tor4kichi)
* mail: tor4kichi@hotmail.com （クリックするとメーラーが開きます）
* github: [#157 Win10 ARM端末への対応](https://github.com/tor4kichi/Hohoema/issues/157) （要githubアカウント）

のいずれかにまでご連絡ください。なおgithub以外からいただいた内容は、共有と整理のために [#157 Win10 ARM端末への対応](https://github.com/tor4kichi/Hohoema/issues/157) にtor4kichiが代理で投稿する場合があります。

## インストール手順

※ 以下の手順は出来る限り調べて書いていますが、実機がないため正しくない内容を書いているかもしれません。修正が必要な箇所がありましたらご連絡いただけると助かります。

### PC側の準備
1. **デスクトップPC**に [Windows 10 SDK](https://developer.microsoft.com/ja-jp/windows/downloads/windows-10-sdk) を導入します（PCからモバイル端末にアプリパッケージをインストールするツールを利用するために必要になります）
* Hohoemaの[リリースページ](https://github.com/tor4kichi/Hohoema/releases)からARM端末向けのパッケージ(例: NicoPlayerHohoema_0.2.1.0_Test.zip )をダウンロードします


### モバイル側の準備
1. Win10M端末にアプリの証明書(例: NicoPlayerHohoema_0.2.1.0_arm.cer )をインストールします（[リリースページ](https://github.com/tor4kichi/Hohoema/releases)を確認してください）

（証明書インストールの詳細な方法は未確認です）
（.cer をダウンロードして端末上で実行すればインストールを開始できる…？）
（「Win10M端末への証明書のインストール方法」についてフィードバック頂けると助かります）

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
