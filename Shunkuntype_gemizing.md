# Shunkuntypeのgem化

## 目的
shunkuntypeの配布を容易にするためgemを使って開発をすすめるためのメモ．
## 経緯
![](Shunkuntype_Coding)にあるとおり，command line interfaceアプリとしてshunkuntypeは動作していた．しかし，幾つかの問題点があった．

1. 開発途中でuserによる検証を行っていたので，最新版のinstallに手間がかかる
1. install時に練習履歴などのdata fileをいちいち移行しないといけない．
1. Rakefile.rbから動くようにしていたため，
  1. 各々のプログラムを起動
  1. code filesが分散
  1. directory構造が定まっていない

などである．

そこでgem標準での開発に移行した．これによって

1. 標準的なgem installで最新版を常に維持可能
1. data fileと実行ファイルが別の場所にあるので，いちいち移行する必要がない
1. directory構造やoptparseによる標準的な記述が可能

になった．また，

- class化

が強制されるためcodeの隠蔽やyardドキュメントでの参照がしやすくなった．

ここで一つ懸念事項であった教材data filesの公開の是非は，

- local serverを立てて，そこからdown load

することで回避した．

その他の設計思想は![](Shunkuntype_Coding)を踏襲している．

### 追補(2016/3/9)
瀬川杯のチョンボでむしゃくしゃしていたので，その勢いをshunkuntypeの公開に向けた．

- rubygem.orgへの登録
- githubへの公開

が完了．

方針は，todoのDB.prepareを参照して~/.shunkuntypeの下にすべてのdataをおいた．さらに，
そこにserver_data.txtを置いて，server情報を明示している．review, submitなどがその情報を利用．

```tcsh
bob% cat ~/.shunkuntype/server_data.txt
bob@dmz0:/Users/bob/Sites/nishitani0/ShunkunTyper/mem_data
```

としている．

これにともない以下のinit周りもDataFilesに統合した．

### 立ち上げ(-i)
練習，スピードデータを作成しておく必要がある．
```
bob% shunkuntype --init
```
過去のデータを移行は別に後述．

### 過去のデータを移行(-i)
gem化する前の古いshunkuntypeで練習していた人は，データを移行する必要がある．shunkuntype 1.0.1以降ではデータの名前が変更されているので注意．
```tcsh
[bob:~/.shunkuntype] bob% ls -lat
total 24
drwxr-xr-x    5 bob  501   170  3 10 14:16 ./
drwxr-xr-x  128 bob  501  4352  3 10 13:58 ../
-rw-r--r--    1 bob  501  1036  3 10 13:09 speed_data.txt
-rw-r--r--    1 bob  501  3924  3 10 13:08 training_data.txt
-rw-r--r--    1 bob  501    59  3  9 14:10 server_data.txt
```
```tcsh
bob% cp ../shunkuntype/*_data.txt .
bob% shunkuntype --init
Shunkuntype says 'Hello world'.
./shunkuntype_speed_data.txt exits.
./shunkuntype_training_data.txt exits.
```

## gem開発環境の構築
{{attach_anchor_string(「パーフェクトRuby」15章,PerfectRuby_c15_gems.pdf)}}を参照して作成していく．
