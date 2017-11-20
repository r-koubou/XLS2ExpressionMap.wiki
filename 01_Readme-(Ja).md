## 概要

簡単に Cubase Exression map ファイル (*.expressionmap) を生成します

### 機能

- スプレッドシート上で手軽かつシンプルに編集管理が行なえます
    - 編集には MS Excel、または Libra Office を推奨します。

- 複数の Expression map を一元管理することが出来ます。
- 複数のMIDIノート指定が可能です（※列のコピー）
- 複数のMIDI CC指定が可能です（※列のコピー）



## ダウンロード

[https://github.com/r-koubou/XLS2ExpressionMap/releases/latest](https://github.com/r-koubou/XLS2ExpressionMap/releases/latest)


## システム要件

- Windows: Windows 7 SP1 以上
- macOS: 10.10 以上

### シートを編集・作成する

1. Template/Template.xlsx を別名コピー
2. そのファイルを編集
3. xlsxファイルとして保存

#### 備考

1. シート名=エクスプレッションマップファイル名として出力します。

    (例：シート名が "Guitar" なら、出力ファイル名は "Guitar.expressionmap" となります。

2. 複数のシートに対応しているので１ファイルで管理できます。シートをコピーしてお使い下さい。


### 変換

#### GUI版

ウインドウに xlsx ファイルをドラッグ・アンド・ドロップすると変換が開始されます。

![](assets/img/gui_dnd.gif)

#### コマンドライン版(CLI)

`/path/to/XLS2ExpressionMap <path/to/xlsx>`
推奨：環境変数PATHにXLS2ExpressionMapを通しておくとコマンド呼び出しが楽です。

![](assets/img/cli_convert.gif)
