## MonadChip8開発記

2010/12/20

開発をはじめました．
年末年始休の暇潰しプロジェクトです．

2011/01/03

現在，CPUというデータ抽象型を引きまわしているのですが，これは正しくありません．
本来は，Stateというデータ抽象型を作り，それを引き回すように修正する予定です．
PPUレジスタもそこに含めてしまいます．

2012/02/21

性懲りもなく，また作り始めました．
次は，データを読み込む処理を書くつもりです．

2016/9/24

本日，2013年6月に書いた，drawspriteのルーチンを再度実装しました．
パドルが画面に出るようになりました．
でも，まだ点数表示はされません．
また，来週時間があれば，それをやることにします．

2016/9/25

2010年12月20日からhaskellで書いていたchip8のエミュレータが，やっと画面を表示するようになりました．
記録によると，2010年末から2011年始，2012年2月，2015年6月にマイブームが来てるみたいです．

chip8エミュレータは，新しい言語を覚えるために書いてみることが多く，2003年にc++，2005年にpythonで書きました．
ちなみに，chip8は，1977年に開発されたcosmac vipで動く，インタプリタ言語です．
cf. https://en.wikipedia.org/wiki/COSMAC_VIP

haskell版は，python版コードを見ながら翻訳しました．
haskellで同じものを書いてみた感想としては，

1. pythonでのオブジェクト指向的な記述は，haskellでもmodule構造を使うことで実現できる
2. エミュレータ独特のビット操作は，Data.BitsやData.Wordで実現できる
3. pythonのfor文は，リスト内包記法 [(x,y)| ...]と，末尾再帰で同じことができる
4. do文を使えば，pythonの逐次処理も実現できる
5. ただ，haskellは，型チェックが厳しく，生産性は高くない．雰囲気で動いてくれればいいコードには向かない
 * 昔のgccとかだと，警告レベルを上げられたが，ghcの場合，型チェックを下げることができるといいかもしれない
6. haskellは書く人を選ぶ言語だと思う

2016/9/26

emacsで，haskell-modeを使えるようにする方法　

1. melpa stable (https://melpa.org/#/haskell-mode )で，パッケージを"download"する．
2. haskell-mode-nn.tarみたいのを何処かに保存する．
3. emacsを管理者権限で起動する（右クリック）．
4. M-x package-install-fileで，さっきのファイル(haskell-mode-nn.tar)を指定する．
5. 勝手にインストールされる．
6. haskell-modeが使えるようになる（はず）．

2016/10/01

先週は朝1時間ぐらいを使って，0xFxxxの命令を実装していきました．
drawspriteを超えてしまえば，あとはなだらかな下り坂なのが，chip8エミュレータ作成です．
2タイマー（delay, sound）も実装し，CPUの上位にSystemというモジュールを作り，全体を制御することにしました．
1/60秒で，VSYNCという仮定で，タイマーをカウントダウンしていくようにしました．
少しコーディングした内容が間違っていたが，それも直して，点数表示が正しくされるようになりました．

2016/10/2

haskell版chip8エミュレータで，PONGを実行している画面です．
本日初めて，glossを使ってみました．概念を理解するまでに時間を要しました．
現時点では，vramの内容を表示しているだけです．
来週は，vramが変更されたら，表示も更新します．

![](https://pbs.twimg.com/media/CtvyyNDUsAA_uVP.jpg:large)

こちらは，ghci上で動作している画面です．
vramの内容を，asciiアートで表示していたのですが，本日，glossで画面実装してみました．

![](https://pbs.twimg.com/media/Ctv0LmuUAAE9Bh6.jpg)

夜にも気になって，glossを調べていると，Graphics.Gloss.Interface.IO.Game.playIO という関数を発見しました．
これまでのモジュールとのグルーロジックを記述すると，見事に画面が表示されました．
キーイベントは未実装なので，それは来週やります．

2016/10/07

先週は，結構なコードを書きました
システム全体の動きを制御するSystem.hsを実装しました．
その上位モジュールとして，MonadChip8.hsも実装しました．
グラフィックモジュールとしては，glossを選びました．

2016/10/8

haskell版chip-8エミュレータですが，キーイベント処理を実装です．
glossを使えば，簡単にできます．
これでPONGのパドルが動くようになったので，ほぼ完成です．
あとはサウンドだけど，glossにサウンド処理あったかな．
ソースは希望があれば公開します．

![](https://pbs.twimg.com/media/CuNWSgPWIAMENu7.jpg)

2016/10/12

今は早めに帰宅できました．
haskell版chip8エミュレータに，別のROMイメージを食わせてみたら，結構動きました．
これは，VBRIXというブロック崩しのようなゲームです．
実は，結構面白いゲームです．

![](https://pbs.twimg.com/media/CukBTrQVIAEDuaj.jpg)

2016/10/15

haskell版chip8エミュレータのソース(https://github.com/jay-kumogata/MonadChip8 …)を公開しました．
ライブラリとして，gloss(http://gloss.ouroborus.net/ )が必要です．
'With cabal'に書いてある手順でインストールして下さい．
そして，コンパイル($ ghc MonadChip8.hs)して，実行($ MonadChip8 PONG)します．
著作権フリーのROM(http://www.zophar.net/pdroms/chip8/chip-8-games-pack.html …)を利用下さい．
現行法では，違法コンテンツを落とすだけで犯罪になりますので，ご注意下さい.

[EOF]