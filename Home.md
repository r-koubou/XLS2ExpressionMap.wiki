\* Japanese follows the English

## Download

https://github.com/r-koubou/XLS2ExpressionMap/releases

## System Requirement

- Any OS (Python3 required)

    If you use binary version, not necessary installing Python3.

### Dependency( If use python script version)

- xlrd ([https://pypi.python.org/pypi/xlrd](https://pypi.python.org/pypi/xlrd))

    How to install

    `$ pip install xlrd`

### Make your Expression map with Spreadsheet editor (e.g. MS Excel, Apple Numbers)

1. Copy Template/(Excel|Numbers)/Template.xlsx (or Template.numbers) to Yourfilename
2. Edit Spreadsheet
3. **Save as xlsx file**

#### [NOTE]

1. A sheet name is used as output expression map file name. (e.g. A sheet name is "Guitar", expression map filename is "Guitar.expressionmap"
2. If multiple map in 1 file. copy a sheet.


### Convert (via Python Script ver)

`python XLS2ExpressionMap.py <path/to/xlsx>`

### Convert (via binary ver)

`win: XLS2ExpressionMap.exe <path/to/xlsx>`

`mac: XLS2ExpressionMap <path/to/xlsx>`

## [NEW] Decode existing Expression Map file

Since ver 0.0.7, avalable decode from existing Expression map to csv format (TAB separated).
You can copy&paste to the Template spread sheet from the csv file.

### Decode (via Python Script ver)

`python ExpressionMap2Csv.py <path/to/expressionmap>`

### Decode (via binary ver)

`win: ExpressionMap2Csv.exe <path/to/expressionmap>`

`mac: ExpressionMap2Csv <path/to/expressionmap>`

----

Japanese

## ダウンロード

https://github.com/r-koubou/XLS2ExpressionMap/releases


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