## 概要

簡単に Cubase Exression map ファイル (*.expressionmap) を生成します

### Features

- スプレッドシート上で手軽かつシンプルに編集管理が行なえます
    - MS Excel形式とApple Numbers形式のテンプレートを提供します。

- 複数の Expression map を一元管理することが出来ます。


## ダウンロード

[https://github.com/r-koubou/XLS2ExpressionMap/releases](https://github.com/r-koubou/XLS2ExpressionMap/releases)


## システム要件

- Python3が動作するOS

     (バイナリ版を使用する場合はPython3不要)

### 依存ライブラリ（Pythonコマンドを使用する場合)

- xlrd ([https://pypi.python.org/pypi/xlrd](https://pypi.python.org/pypi/xlrd))

    インストール方法

    `$ pip install xlrd`

### ExcelやNumbersなどでシートを作成する

1. Template/(Excel|Numbers)/Template.xlsx (またはTemplate.numbers) を別名コピー
2. そのファイルを編集
3. xlsxファイルとして保存

#### [NOTE]

1. シート名=エクスプレッションマップファイル名として出力します。

    (例：シート名が "Guitar" なら、出力ファイル名は"Guitar.expressionmap"

2. 複数のシートに対応しているので１ファイルで管理できます。


### 変換(Pythonを使用する場合)

`python XLS2ExpressionMap.py <path/to/xlsx>`

### 変換(バイナリ版使用する場合)

`win: XLS2ExpressionMap.exe <path/to/xlsx>`

`mac: XLS2ExpressionMap <path/to/xlsx>`

## [NEW] 既存 Expression Map ファイルからの逆変換

バージョン 0.0.7 から既存の Expression map を タブ区切りの csv に逆変換できるようになりました。
コピー＆ペーストでテンプレートのスプレッドシートに貼り付けることができます。

### 変換(Pythonを使用する場合)

`python ExpressionMap2Csv.py <path/to/expressionmap>`

### 変換(バイナリ版使用する場合)

`win: ExpressionMap2Csv.exe <path/to/expressionmap>`

`mac: ExpressionMap2Csv <path/to/expressionmap>`