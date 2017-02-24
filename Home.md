\* Japanese follows the English

## System Requirement

- Any OS (Python3 supported)

    If you use binary version, not necessary installing Python3.

### Dependency( If use python script version)

- xlrd ([https://pypi.python.org/pypi/xlrd](https://pypi.python.org/pypi/xlrd))

    How to install

    `$ pip install xlrd`

### Make your Expression map with Spreadsheet editor (e.g. MS Excel)

1. Copy Template.xlsx to Yourfilename
2. Edit Spreadsheet

####[NOTE]

1. A sheet name is used as output expression map file name. (e.g. A sheet name is "Guitar", expression map filename is "Guitar.expressionmap"
2. If multiple map in 1 file. copy a sheet.


### Convert (via Python Script)

`python XLS2ExpressionMap.py <path/to/xlsx>`

### Convert (via binary)

`win: XLS2ExpressionMap.exe <path/to/xlsx>`

`mac: XLS2ExpressionMap <path/to/xlsx>`

----

Japanese

## システム要件

- Python3が動作するOS

     (バイナリ版を使用する場合はPython3不要)

### 依存ライブラリ（Pythonコマンドを使用する場合)

- xlrd ([https://pypi.python.org/pypi/xlrd](https://pypi.python.org/pypi/xlrd))

    インストール方法

    `$ pip install xlrd`

### Excelなどでシートを作成する

1. ファイル Template.xlsx を別名コピー
2. そのファイルを編集

####[NOTE]

1. シート名=エクスプレッションマップファイル名として出力します。

    (例：シート名が "Guitar" なら、出力ファイル名は"Guitar.expressionmap"

2. 複数のシートに対応しているので１ファイルで管理できます。


### 変換(Pythonを使用する場合)

`python XLS2ExpressionMap.py <path/to/xlsx>`

### 変換(バイナリ版使用する場合)

`win: XLS2ExpressionMap.exe <path/to/xlsx>`

`mac: XLS2ExpressionMap <path/to/xlsx>`