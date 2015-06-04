# libSKSE
A library to make SKSE plugin easy
### VC11(Visual Studio 2010) から VC12(Visual Studio 2013) への移行について

[このコミット](https://github.com/himika/libSKSE/commit/f039cd61d37d8daa493926edb2aeb6e4b7d2b852)から、Visual Studio 2013に以降しました。

Visual Studio 2010 と Visual Studio 2013 では、デフォルトのインクルードディレクトリが変更されているため

> error C1083: include ファイルを開けません。'winsock2.':No such file or directory

このようなエラーが出る場合があります。その場合はプロジェクトのインクルードディレクトリを適宜書き換えてください。

![VC12 Project Property](wiki/images/vc12property.png)

プロジェクトのプロパティから
* **[構成プロパティ]** → **[VC++ ディレクトリ]** を選択
* **インクルード ディレクトリ**を編集 `$(VC_IncludePath);$(WindowsSDK_IncludePath);$(Home)\include\libSKSE;`
* **ライブラリ ディレクトリ**を編集 `$(VC_IncludePath);$(WindowsSDK_IncludePath);$(Home)\include\libSKSE;`
