# Readme

<!-- toc generator: npm i -g doctoc -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Overview](#overview)
  - [Features](#features)
- [Download](#download)
- [System Requirement](#system-requirement)
  - [Make your Expression map with Spreadsheet editor (Recommended: MS Excel, LibreOffice)](#make-your-expression-map-with-spreadsheet-editor-recommended-ms-excel-libreoffice)
    - [[NOTE]](#note)
  - [Convert](#convert)
  - [GUI version](#gui-version)
  - [Command line version (CLI)](#command-line-version-cli)
- [Run python script version](#run-python-script-version)
  - [Overview](#overview-1)
  - [Require](#require)
  - [For power user](#for-power-user)
    - [Main script files](#main-script-files)
  - [Install](#install)
    - [1. Windows user](#1-windows-user)
    - [2. macOS, Unix, Linux user](#2-macos-unix-linux-user)
  - [Run](#run)
    - [Windows](#windows)
    - [macOS, Unix, Linux user](#macos-unix-linux-user)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Overview

Easy create a Cubase Exression map file (*.expressionmap)

### Features

- Edit articulation on spreadsheet app simply and quickly
- This software is able to Manage multiple expression map files in 1 file.
- Multiple MIDI Note supported ( *copy column )
- Multiple MIDI CC supported ( *copy column )

## Download

[https://github.com/r-koubou/XLS2ExpressionMap/releases/latest](https://github.com/r-koubou/XLS2ExpressionMap/releases/latest)

## System Requirement

- Windows: Windows 7 SP1 or higher
- macOS: 10.10+

### Make your Expression map with Spreadsheet editor (Recommended: MS Excel, LibreOffice)

1. Copy Template/Template.xlsx to Yourfilename
2. Edit Spreadsheet
3. **Save as xlsx file**

#### [NOTE]

1. A sheet name is used as output expression map file name. (e.g. If a sheet name is "Guitar", expression map filename is "Guitar.expressionmap"
2. If you will manage multiple map in 1 file, copy a sheet.

### Convert

### GUI version

Drag and Drop xlsx file to window.

![](./assets/img/gui_dnd.gif)

### Command line version (CLI)

`path/to/XLS2ExpressionMap <path/to/xlsx>`

Easy of use: Add command "XLS2ExpressionMap" to environment variable "PATH".

![](assets/img/cli_convert.gif)

## Run python script version

### Overview

If executable version doesn't work or you want to run as python script, please read following steps.

### Require

- Python 3.4 or higher
- Internet connection for install external library

### For power user

Please read NOTICE file for dependencies of Python library.

Typically following library is required.

* **openpyxl** (Required)
* kivy (Optional. If use GUI version)

If you understand python & pip well, You don't have to be read following steps.

#### Main script files

* convert\_main.py (CLI)
* convert\_gui\_main.py (GUI)


### Install

#### 1. Windows user

* Open **win32/requirements.txt** and Remove a following library
    * setuptools
    * pyinstaller
    * if you will cli version only, following library is unnecessary
        * pypiwin32
        * cython
        * docutils
        * pygments
        * kivy.deps.sdl2
        * kivy.deps.glew
        * kivy

* Run following commands

    ~~~
    cd win32
    pip install -r requirements.txt
    ~~~


#### 2. macOS, Unix, Linux user

* Open **macos/requirements.txt** and Remove a following library
    * setuptools
    * cx_Freeze
    * if you will cli version only, following library is unnecessary
        * cython
        * kivy
* Run following commands

    ~~~
    cd macos
    pip install -r requirements.txt
    ~~~

### Run

Call following command.

**Recommended**: Add to environment variable of **PATH** if you want to run more easier.

#### Windows

In command prompt

~~~ batch
XLS2ExpressionMap-CLI.bat <path/to/xlsx>
~~~

#### macOS, Unix, Linux user

In terminal

~~~ bash
XLS2ExpressionMap-CLI.sh <path/to/xlsx>
~~~

Note: XLS2ExpressionMap-CLI.sh uses **/bin/sh**
