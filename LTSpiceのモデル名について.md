コメントはありません。 コメント/LTSpiceのモデル名について[?](MISSING/OTHERS.md#コメント/LTSpiceのモデル名について)

お名前:

## LTSpice のデバイスモデルのパラメータの設定について (by 高橋（ち）) †

今回初めてLTSpiceを使われる方もおられるかと思います。そこで、よく悩まれるmosTrのパラメータの設定方法について簡単にまとめましたので、参考にしてい
ただけると幸いです。  
（LTSpiceの使用方法については、ここではあまり触れません）  

ポイントは、  

１）LSIでは４端子のnmos4、pmos4を使う  

２）ライブラリ mos_tt.libを定義する（回路図を参考にして下さい）  

３）各Trには正しいモデル名を定義する　nch pch 　（まず１個置いて、それに定義してコピーして使うと良いです）  

４）Spice　Error.logをたまには見てください 　（見方はView→Spice Error Logです.
シミュレーション結果がでても正しいとは限りません）  

↑

## 具体的な設定例 †

![シミュレーション注意点1.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点1.jpg)

![シミュレーション注意点2.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点2.jpg)

![シミュレーション注意点3.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点3.jpg)

![シミュレーション注意点4.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点4.jpg)

![シミュレーション注意点5.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点5.jpg)

![シミュレーション注意点6.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点6.jpg)

![file](image/file.png)[Inverter.asc](LTSpiceのモデル名について_EXT/Inverter.asc)

![file](image/file.png)[シミュレーション注意点.pdf](LTSpiceのモデル名について_EXT/シミュレーション注意点.pdf)

* * *

添付ファイル:
![file](image/file.png)[Inverter.asc](LTSpiceのモデル名について_EXT/Inverter.asc) 54件
[[詳細](LTSpiceのモデル名について_EXT/Inverter.asc)] ![file](image/file.png)[シミュレーション注意点6
.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点6.jpg) 47件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点6.jpg)] ![file](image/file.png)[シミュレーション
注意点5.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点5.jpg) 40件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点5.jpg)] ![file](image/file.png)[シミュレーション
注意点4.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点4.jpg) 40件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点4.jpg)] ![file](image/file.png)[シミュレーション
注意点3.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点3.jpg) 47件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点3.jpg)] ![file](image/file.png)[シミュレーション
注意点2.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点2.jpg) 44件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点2.jpg)] ![file](image/file.png)[シミュレーション
注意点1.jpg](LTSpiceのモデル名について_EXT/シミュレーション注意点1.jpg) 79件
[[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点1.jpg)]
![file](image/file.png)[シミュレーション注意点.pdf](LTSpiceのモデル名について_EXT/シミュレーション注意点.pdf)
116件 [[詳細](LTSpiceのモデル名について_EXT/シミュレーション注意点.pdf)]

* * *

