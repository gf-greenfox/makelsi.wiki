Makerが使えそうな、LSIの設計ツールの情報。

このあたりのまとまっている情報がある。（ただしちょっと古い）<https://staff.aist.go.jp/ikehara.t/maskcad/cad.
html>

(2015/7/1追記)森山さんがまとめられている、フリーウエア・OSWのCADツールの情報→<https://sites.google.com/a/ana
gix.com/public/free-opensource-eda-tools>

## Mosesシステム †

東大・浅田邦博先生作のCAD。この中のWGexがレイアウトツール。今回の設計試作のためにご提供いただけました。／[WGexの使い方](WGexの使い方)

↑

## LayoutEditor[?](MISSING/OTHERS.md#LayoutEditor) †

けっこう機能は充実している。回路設計ツールとレイアウト設計ツールがある。ただし有料。大学でこれを使って演習している先生がいたはず。
<http://www.layouteditor.net/>

[(有)アナロジストの使い方マニュアル](http://www.analogist.co.jp/TG/LE_Man20100123.pdf)（ただしちょっと
古い）

↑

## Magic †

けっこう機能は充実している（ただし少しクセがある模様）。大学でこれを使って演習をしている先生がいたはず。

<http://opencircuitdesign.com/magic/>

↑

## 市販の専用ツール †

Cadence, Synopsysなどの、いわゆるCADベンダの商用ツールは、高機能だし便利。ただし異常に高価（1億円オーダー）なので、とても個人で使うこと
はできない。ただし大学高専関係者であれば、[VDEC](http://www.vdec.u-tokyo.ac.jp)を通して利用することはできる。が、多機能
すぎるし、Maker向けではない（と個人的には思う）

↑

## [Inkscape](Inkscape) †

ふつうはLSIの設計には使わないが、LSIのレイアウト設計は、原理的には長方形を描くだけなので、こういう描画ツールでも原理的には設計可能。SVG形式からLS
Iレイアウト(マスク)データのフォーマットであるGDSへは自作スクリプトを使っている。(実例→
<http://www.nicovideo.jp/watch/sm24280073> or
<https://www.youtube.com/watch?v=NN1wNf66vXw)> ただしDRCなどの検証の機能はいっさいない。ただし基板設計CA
DのPCBE用の[DRCツール](http://www.vector.co.jp/soft/win95/business/se365751.html)を作っ
たこともあるので、その気になればDRCルールぐらいは作れるはず・・・

レイヤ定義などは、実際につかってみたい方がおられたら、情報をまとめますので、[akita@is.t.kanazawa-u.ac.jp](mailto:aki
ta@is.t.kanazawa-u.ac.jp)までご連絡ください。

(2015/8/13) WGex形式からInkscape SVG形式への変換スクリプトの情報を追記しました。

↑

## ミニマルCAD †

少量多品種のLSI製造装置を開発している[ミニマルファブ](http://www.minimalfab.com/)では、設計CADの開発も並行して行っている
。費用も、個人で利用できるくらいの価格（発注ごとの従量制を予定しているらしい）を狙っているので、Maker的には今後に期待したい。

↑

## Qflow †

こちら <http://opencircuitdesign.com/qflow/> そのうちサーベイ予定

* * *

