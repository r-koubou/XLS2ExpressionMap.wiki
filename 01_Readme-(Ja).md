# Readme

<!-- toc generator: npm i -g doctoc -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [概要](#%E6%A6%82%E8%A6%81)
  - [機能](#%E6%A9%9F%E8%83%BD)
- [ダウンロード](#%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
- [システム要件](#%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E8%A6%81%E4%BB%B6)
  - [シートを編集・作成する](#%E3%82%B7%E3%83%BC%E3%83%88%E3%82%92%E7%B7%A8%E9%9B%86%E3%83%BB%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
    - [備考](#%E5%82%99%E8%80%83)
  - [変換](#%E5%A4%89%E6%8F%9B)
    - [GUI版](#gui%E7%89%88)
    - [コマンドライン版(CLI)](#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E7%89%88cli)
- [Pythonスクリプトとして実行する](#python%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%A8%E3%81%97%E3%81%A6%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)
  - [概要](#%E6%A6%82%E8%A6%81-1)
  - [必要な環境](#%E5%BF%85%E8%A6%81%E3%81%AA%E7%92%B0%E5%A2%83)
  - [パワーユーザー向け](#%E3%83%91%E3%83%AF%E3%83%BC%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%91%E3%81%91)
    - [メインスクリプトファイル](#%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)
  - [インストール](#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    - [1. Windows ユーザー](#1-windows-%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC)
    - [2. macOS, Unix, Linux ユーザー](#2-macos-unix-linux-%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC)
  - [実行](#%E5%AE%9F%E8%A1%8C)
    - [Windows ユーザー](#windows-%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC)
    - [macOS, Unix, Linux ユーザー](#macos-unix-linux-%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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


## Pythonスクリプトとして実行する

### 概要

もし、実行バイナリバージョンが動作しない場合や、スクリプトとして実行したい場合の手順書です。


### 必要な環境

* Python 3.4 またはそれ以上
* 外部ライブラリをインストールするためのインターネット接続環境

### パワーユーザー向け

NOTICE ファイル記載のライブラリを pip でインストールすることで動作します。

基本的には、以下のライブラリが必要です。

- **openpyxl** (必須)
- kivy (オプション。もしGUIバージョンを実行する場合に必要。)

Python & pipに詳しい方は以下の文章は読まなくても大丈夫です。

#### メインスクリプトファイル

* convert\_main.py (CLIバージョン)
* convert\_gui\_main.py (GUIバージョン)


### インストール

#### 1. Windows ユーザー

* **win32/requirements.txt** を開き、以下のライブラリを除去します。
    * setuptools
    * pyinstaller
    * もし、GUIバージョンを使用しない場合は以下のライブラリも不要です。
        * pypiwin32
        * cython
        * docutils
        * pygments
        * kivy.deps.sdl2
        * kivy.deps.glew
        * kivy

* 以下のコマンドを実行します。

    ~~~
    cd win32
    pip install -r requirements.txt
    ~~~


#### 2. macOS, Unix, Linux ユーザー

* **macos/requirements.txt** を開き、以下のライブラリを除去します。
    * setuptools
    * cx_Freeze
    * もし、GUIバージョンを使用しない場合は以下のライブラリも不要です。
        * cython
        * kivy
* 以下のコマンドを実行します。

    ~~~
    cd macos
    pip install -r requirements.txt
    ~~~

### 実行

以下のコマンドで実行できます。

**推奨**: 環境変数**PATH**に追加しておくことでコマンドが簡単に呼び出せます。

#### Windows ユーザー

コマンドプロンプトにて

~~~ batch
XLS2ExpressionMap-CLI.bat <path/to/xlsx>
~~~

#### macOS, Unix, Linux ユーザー

ターミナルにて

~~~ bash
XLS2ExpressionMap-CLI.sh <path/to/xlsx>
~~~
※ シェルスクリプトは **/bin/sh** を使用しています
