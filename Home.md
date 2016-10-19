2016年9月25日

2010年12月20日からhaskellで書いてたchip8のエミュレータが，やっと画面を表示するようになった．記録によると，2010年末から2011年始，2012年2月，2015年6月にマイブームが来てるみたい．

chip8エミュレータは，新しい言語を覚えるために書いてみることが多く，2003年にc++，2005年にpythonで書きました．ちなみに，chip8は，1977年に開発されたcosmac vipで動く，インタプリタ言語です．cf. https://en.wikipedia.org/wiki/COSMAC_VIP

haskell版は，python版コードを見ながら翻訳した．haskellで同じものを書いてみた感想としては，

1. pythonでのオブジェクト指向的な記述は，haskellでもmodule構造を使うことで実現できる．
2. エミュレータ独特のビット操作は，Data.BitsやData.Wordで実現できる．
3. pythonのfor文は，リスト内包記法 [(x,y)| ...]と，末尾再帰で同じことができる．
4. do文を使えば，pythonの逐次処理も実現できる．
5. ただ，haskellは，型チェックが厳しく，生産性は高くない．雰囲気で動いてくれればいいコードには向かない．
 * 昔のgccとかだと，警告レベルを上げられたが，ghcの場合，型チェックを下げることができるといいかもしれない．
6. haskellは書く人を選ぶ言語だと思う．

2016年9月26日

emacsで，haskell-modeを使えるようにする方法　

1. melpa stable (https://melpa.org/#/haskell-mode )で，パッケージを"download"する．
2. haskell-mode-nn.tarみたいのを何処かに保存する．
3. emacsを管理者権限で起動する（右クリック）．
4. M-x package-install-fileで，さっきのファイル(haskell-mode-nn.tar)を指定する．
5. 勝手にインストールされる．
6. haskell-modeが使えるようになる（はず）．

2016年10月2日

haskell版chip8エミュレータで，PONGを実行している画面です．本日初めて，glossを使ってみました．概念を理解するまでに時間を要しました．現時点では，vramの内容を表示しているだけです．来週は，vramが変更されたら，表示も更新します．

![](https://pbs.twimg.com/media/CtvyyNDUsAA_uVP.jpg:large)