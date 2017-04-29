## Overview

Easy create a Cubase Exression map file (*.expressionmap)

### Features

- Edit on spreadsheet app simply and quickly
    - Provide template files for MS Excel and Apple Numbers

- Manage multiple expression map files in 1 file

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
