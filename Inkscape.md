## Inkscapeでレイアウト設計 †

コメントはありません。 コメント/Inkscape[?](MISSING/OTHERS.md#コメント/Inkscape)

お名前:

Inkscapeは、Adobe Illustratorに似たお絵かきツール（フリーウエア！）です。<https://inkscape.org/ja/>
などからダウンロードできます。Macでも使えますよ。

で、Inkscapeは、本来はお絵かきツールなわけですが、[WGexの使い方](WGexの使い方)を見ていただくとわかるように、LSI設計（レイアウト設計）
は、基本的には、四角形を描くだけです。

というわけで、Inkscapeでレイアウト設計をしてみたいと思います。 (実例→
<http://www.nicovideo.jp/watch/sm24280073> or
<https://www.youtube.com/watch?v=NN1wNf66vXw)>

※ここにおいてあるファイルは、GitHub[?](MISSING/OTHERS.md#GitHub)にも置いてあります→<https://github.co
m/akita11/mklsi/tree/master/Inkscape>

↑

## 準備 †

Inkscapeをインストールしておきます。 Inkscape形式のデータからWGexで読めるデータ形式に変換するスクリプトをつくりましたが、これを使うため
には、awkというツールが必要です。Windowsな方はCygwinあたりか、[このあたり](https://www.google.co.jp/search
?q=awk&oq=awk&aqs=chrome..69i57j69i65j0l4.919j0j7&sourceid=chrome&es_sm=122&ie
=UTF-8#q=awk+windows+%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB&re
vid=373283063)を参考に、Macの方はMacPort[?](MISSING/OTHERS.md#MacPort)あたりをお使いください(もしかし
てMacはすでに入っているのかな?)

↑

## 絵を描いてみよう †

こちらのテンプレートをダウンロードしておいてください。

![file](image/file.png)[sample.svg](Inkscape_EXT/sample.svg)

こいつをリネームして、この中のML2というところの色（青）だけ残して、ほかは削除しましょう。

![fig1.png](Inkscape_EXT/fig1.png)

あわせて、Inkscapeのグリッド設定を「6mm」にしておきます。

![grid.png](Inkscape_EXT/grid.png)

これは、今回LSIをつくる製造プロセスでは、ML2（上の層のアルミ）の最小寸法・最小間隔が6umなので、そのサイズの正方形を単位として絵を描くためです。

で、さきほどの正方形を、グリッドに合わせて6mm四方のサイズに変形しておきます。

続いて、描きたい絵を読み込んでおきます。ここでは、「ほげ」という文字を書いてみましょう。中抜きにしておくと見やすいと思います。

![fig2.png](Inkscape_EXT/fig2.png)

あとは地道に、ドット(6mm角の青の正方形)を置いていきます。

![fig3.png](Inkscape_EXT/fig3.png)

まずは「ほ」ができました。

で、こいつをfig.svgとして保存したら、こちらのスクリプトを使ってWGexのレイアウトデータに変換します。

![file](image/file.png)[svg2gex.awk](Inkscape_EXT/svg2gex.awk)

使い方はこんな感じ。

    
    
    awk -f svg2gex.awk fig.svg > fig.gex

これでできたfig.gexをWGexで開くと、たしかにML2層で描いた絵になっています。

![fig4.png](Inkscape_EXT/fig4.png)

もちろんDRCもばっちりです。

↑

## ビットマップ画像から自動的に変換する †

いちいちドットを置くなんてめんどいよ・・・という方は、ビットマップ画像をInkscape形式に変換するプログラムを使うと便利です。

![file](image/file.png)[pgm2svg.c](Inkscape_EXT/pgm2svg.c)

詳しい使い方はおいおい書きますが、白黒二値画像をPGM形式で用意してこいつに吸わせれば、Inkscape形式のデータが出力されます。つまりWGexでも使える
、ということですね。 というわけで、LSI上に、あんな絵とかこんな絵とかを描けそうですね！

あるいはビットマップ画像から直接WGexデータへ変換する手順も便利ですね→[WGexの使い方/ビットマップ画像でお絵かき](WGexの使い方%2F%A5%D
3%A5%C3%A5%C8%A5%DE%A5%C3%A5%D7%B2%E8%C1%FC%A4%C7%A4%AA%B3%A8%A4%AB%A4%AD)
(2015/1/18:akita)

↑

## WGex形式からInkscape SVG形式への変換 †

(2015/8/13:akita)データ形式を変換するawkスクリプト(gex2svg.awk)を書いてみました。
<https://github.com/akita11/mklsi/tree/master/Inkscape>

* * *

添付ファイル: ![file](image/file.png)[pgm2svg.c](Inkscape_EXT/pgm2svg.c) 257件
[[詳細](Inkscape_EXT/pgm2svg.c)]
![file](image/file.png)[sample.svg](Inkscape_EXT/sample.svg) 147件
[[詳細](Inkscape_EXT/sample.svg)]
![file](image/file.png)[svg2gex.awk](Inkscape_EXT/svg2gex.awk) 158件
[[詳細](Inkscape_EXT/svg2gex.awk)]
![file](image/file.png)[grid.png](Inkscape_EXT/grid.png) 177件
[[詳細](Inkscape_EXT/grid.png)]
![file](image/file.png)[fig4.png](Inkscape_EXT/fig4.png) 178件
[[詳細](Inkscape_EXT/fig4.png)]
![file](image/file.png)[fig3.png](Inkscape_EXT/fig3.png) 176件
[[詳細](Inkscape_EXT/fig3.png)]
![file](image/file.png)[fig2.png](Inkscape_EXT/fig2.png) 173件
[[詳細](Inkscape_EXT/fig2.png)]
![file](image/file.png)[fig1.png](Inkscape_EXT/fig1.png) 176件
[[詳細](Inkscape_EXT/fig1.png)]

* * *

