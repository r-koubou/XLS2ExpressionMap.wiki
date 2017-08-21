## Overview

Easy create a Cubase Exression map file (*.expressionmap)

### Features

- Edit on Excel spreadsheet app simply and quickly
- This software is able to Manage multiple expression map files in 1 file.
- Multiple MIDI Note supported ( *copy column )
- Multiple MIDI CC supported ( *copy column )

## Download

[https://github.com/r-koubou/XLS2ExpressionMap/releases](https://github.com/r-koubou/XLS2ExpressionMap/releases)

## System Requirement

- Any OS (**Python3** required)

    If you use binary version, not necessary installing Python3.

### Dependency(If use python script version)

- openpyxl ([https://pypi.python.org/pypi/openpyxl](https://pypi.python.org/pypi/openpyxl))

    How to install

    `$ pip install openpyxl`

### Make your Expression map with Spreadsheet editor (Recommended: MS Excel, LibreOffice)

1. Copy Template.xlsx to Yourfilename
2. Edit Spreadsheet
3. **Save as xlsx file**

#### [NOTE]

1. A sheet name is used as output expression map file name. (e.g. If a sheet name is "Guitar", expression map filename is "Guitar.expressionmap"
2. If you will manage multiple map in 1 file, copy a sheet.


### Convert (via Python Script ver)

- macOS, Unix/Linux

    `XLS2ExpressionMap.sh <path/to/xlsx>`

- Windows

    `XLS2ExpressionMap.bat <path/to/xlsx>`

### Convert (via binary ver)

- macOS, Unix/Linux

    `XLS2ExpressionMap <path/to/xlsx>`

- Windows

    `XLS2ExpressionMap.exe <path/to/xlsx>`


## Build to binary version from source

If binary version does not work and you want to use binary version, do following.

### Requirement

* GNU Make
* Python3

### STEPS

1. Launch terminal(macOS,Unix,Linux) / cmd.exe(Windows). And change a current directory to this software's root.
2. Type a command:

    `make depend`
    `make convert`

3. Binary files will be created in ./build folder
