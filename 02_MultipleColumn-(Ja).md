## 複数の MIDI Note, MIDI CC, Program Change を追加する

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [注意](#%E6%B3%A8%E6%84%8F)
- [MIDI Note](#midi-note)
- [MIDI CC](#midi-cc)
- [Program Change](#program-change)
- [例](#%E4%BE%8B)
  - [２つの MIDI ノートを設定する](#%EF%BC%92%E3%81%A4%E3%81%AE-midi-%E3%83%8E%E3%83%BC%E3%83%88%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)
  - [３つの MIDI CC を設定する](#%EF%BC%93%E3%81%A4%E3%81%AE-midi-cc-%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

列の追加、列の名前を更新するだけです。

### 注意

追加する毎に列名の末尾の数字を足していって下さい。 (2, 3, 4, .....)

### MIDI Note

![](assets/img/insert_note.gif)

### MIDI CC

![](assets/img/insert_cc.gif)

### Program Change

![](assets/img/insert_pc.gif)

### 例

#### ２つの MIDI ノートを設定する

追加前:

| MIDI Note1 | Velocity1 |
|:----------:|:---------:|

追加後:

| MIDI Note1 | Velocity1 | MIDI Note2 | Velocity2 |
|:----------:|:---------:|:----------:|:---------:|

#### ３つの MIDI CC を設定する

追加前:

| CC No1 | CC Value1 |
|:------:|:---------:|

追加後:

| CC No1 | CC Value1 | CC No2 | CC Value2 | CC No3 | CC Value3 |
|:------:|:---------:|:------:|:---------:|:------:|:---------:|
