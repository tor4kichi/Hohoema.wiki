## Hohoemaでの設定等のバックアップについて

Hohoema v0.25.3 より、設定ページから「バックアップの書き出し」と「バックアップの読み込み」に対応しました。

バックアップ対象の項目は以下の通りです。

* ローカルマイリスト
* 購読
* ピン留め
* 動画リストのNG投稿者設定
* 動画リストのNGタイトル設定
* プレイヤー設定
* ランキングの非表示カテゴリ、お気に入りタグ、非表示タグ
* ニコレポの表示設定
* アプリの表示設定

アカウントのメール・パスワードなどログインに必要な情報は **含まれません。**

## Hohoemaのデータファイルについて

バックアップ機能が動作しない場合は以下のファイルを直接移植してみてください。

> C:\Users\{UserName}\AppData\Local\Packages\18803tor4kichi.Hohoema_4pjhgkyx0a7ee\LocalState\hohoema.db
> C:\Users\{UserName}\AppData\Local\Packages\18803tor4kichi.Hohoema_4pjhgkyx0a7ee\Settings\settings.dat

* hohoema.db は以下の設定が含まれます。
  * ローカルマイリスト
  * ピン留め
  * 購読
  * NG設定
* settings.dat 
  * プレイヤー設定
  * ランキングの非表示カテゴリ、お気に入りタグ、非表示タグ
  * ニコレポの表示設定
  * アプリの表示設定
  * 他アプリの設定項目


