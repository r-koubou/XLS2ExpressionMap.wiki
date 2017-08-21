## 概要

簡単に Cubase Exression map ファイル (*.expressionmap) を生成します

### Features

- スプレッドシート上で手軽かつシンプルに編集管理が行なえます
    - 編集には MS Excel、または Libra Office を推奨します。

- 複数の Expression map を一元管理することが出来ます。
- 複数のMIDIノート指定が可能です（※列のコピー）
- 複数のMIDI CC指定が可能です（※列のコピー）



## ダウンロード

[https://github.com/r-koubou/XLS2ExpressionMap/releases](https://github.com/r-koubou/XLS2ExpressionMap/releases)


## システム要件

- Python3が動作するOS

     (バイナリ版を使用する場合はPython3不要)

### 依存ライブラリ（Pythonコマンドを使用する場合)

- openpyxl ([https://pypi.python.org/pypi/openpyxl](https://pypi.python.org/pypi/openpyxl))

    インストール方法

    `$ pip install openpyxl`

### シートを編集・作成する

1. Template.xlsx を別名コピー
2. そのファイルを編集
3. xlsxファイルとして保存

#### 備考

1. シート名=エクスプレッションマップファイル名として出力します。

    (例：シート名が "Guitar" なら、出力ファイル名は "Guitar.expressionmap" となります。

2. 複数のシートに対応しているので１ファイルで管理できます。シートをコピーしてお使い下さい。


### 変換(Pythonを使用する場合)

- macOS, Unix/Linux

    `XLS2ExpressionMap.sh <path/to/xlsx>`

- Windows

    `XLS2ExpressionMap.bat <path/to/xlsx>`

### 変換(バイナリ版使用する場合)

- macOS, Unix/Linux

    `XLS2ExpressionMap <path/to/xlsx>`

- Windows

    `XLS2ExpressionMap.exe <path/to/xlsx>`

## ソースファイルからバイナリ版を作成する

もし、バイナリ版が動作しない場合、かつバイナリ版を使用したい場合は以下の手順でビルドを行って下さい。

### 必要なもの

* GNU Make
* Python3

### 手順

1. ターミナル(macOS,Unix,Linux)・コマンドプロンプト(Windows)を起動し、カレントディレクトリをこのソフトウェアの直下に移動
2. 下記コマンドを実行

    `make depend`
    `make convert`

3. ./build フォルダ以下にバイナリ版一式が作成されまます
