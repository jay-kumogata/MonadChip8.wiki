Welcome to the MonadChip8 wiki!




2016年9月25日

2010年12月20日からhaskellで書いてたchip8のエミュレータが，やっと画面を表示するようになった．記録によると，2010年末から2011年始，2012年2月，2015年6月にマイブームが来てるみたい．

15:55 - 2016年9月25日

chip8エミュレータは，新しい言語を覚えるために書いてみることが多く，2003年にc++，2005年にpythonで書きました．ちなみに，chip8は，1977年に開発されたcosmac vipで動く，インタプリタ言語です．cf. https://en.wikipedia.org/wiki/COSMAC_VIP

haskell版は，python版コードを見ながら翻訳した．haskellで同じものを書いてみた感想としては，1) pythonでのオブジェクト指向的な記述は，haskellでもmodule構造を使うことで実現できる，