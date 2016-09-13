## 最初に

https://github.com/Microsoft/FFmpegInterop

基本的にPrerequisitesに従ってやっていけばできるはずです。



## FFmpegInteropのソースを取得

（https://github.com/Microsoft/FFmpegInterop の Prerequisites の作業）

--recursive のおかげでffmpegのソースなども埋まった状態で取得できるはず

```
You can simply use the embedded git submodule that points to the latest tested release of FFmpeg.

git clone --recursive git://github.com/microsoft/FFmpegInterop.git
```


## 準備１． MSYS2

（ここから準備３まで https://trac.ffmpeg.org/wiki/CompilationGuide/WinRT の作業が続く）

Windows環境でffmpegをmakeしたりするための準備

https://trac.ffmpeg.org/wiki/CompilationGuide/WinRT

に書いてある通りにやる

MSYS2のアップデートは http://qiita.com/k-takata/items/373ec7f23d5d7541f982 を参考にした

MSYS2 installerのDLページにあるガイドの通りやったらアウトだったので、自分の場合0.5.0.xの更新方法を試した。


環境変数の設定

変数名：MSYS2_BIN
変数値：C:\msys64\usr\bin\bash.exe

環境変数を変更したら一度サインインし直す。

## 準備２．YASM

http://yasm.tortall.net/Download.html

から "general use" の但し書きがあるバイナリをDLする。（yasm-1.3.0-win64.exeでテストしたそうだ）

DLしたバイナリを yasm.exe にリネームして 

```
C:\msys64\usr\bin\yasm.exe
```

となるように配置する。

## 準備３．gas-preprocessor

https://github.com/FFmpeg/gas-preprocessor

から gas-preprocessor.pl をDLして

```
C:\msys64\usr\bin\gas-preprocessor.pl
```

となるように配置する。

ガイドページではこの後Verifyしたり、いろいろ書かれているが自分は省略した。




## ビルド
（ここから https://github.com/Microsoft/FFmpegInterop に戻る）

コマンドラインで FFmpegInteropの作業フォルダに移動して、

```
BuildFFmpeg.bat win10
```
を実行する。

３回同じようなビルドが続くがアーキテクチャがx64 x86 ARMとあるからなので心配する必要はない。ちなみにi5の3.4GHz のCPUで２０分弱ほど掛かった。

ここで問題がでるようなら前の作業を細かく見なおしてみる。


## 導入１．FFmpegInteropの参照

FFmpegWin10.slnを開いて、FFmpegInteropをReleaseビルドする。（構成マネージャから不要なものを切ってもいいかも）


FFmpegInteropのソリューションのフォルダにできるRelease/FFmpegInteropに生成された FFmepgInterop.winmd を利用したいプロジェクトの参照に追加する。



## 導入２．ffmpegの各種dllのプロジェクト参照への追加

1. ffmpeg\Build\Windows10 以下に生成されているファイルを利用したいプロジェクトにすべてコピー

２．利用したいプロジェクトの.csprojファイルに 以下の内容を DefaultAssembly.csと同じ ItemGroup に追加する。
（ARMなどの切り替えで適切なdllを参照させるために必要）

```
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\avcodec-57.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\avdevice-57.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\avfilter-6.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\avformat-57.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\avutil-55.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\swresample-2.dll" />
<Content Include="$(SolutionDir)ffmpeg\Build\Windows10\$(PlatformTarget)\bin\swscale-4.dll" />

```

この例では利用側のソリューションディレクトリと同じ階層にffmpeg以下のアイテムをまるごとコピーしている。



