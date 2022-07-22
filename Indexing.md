

## Indexerの種類


### MemoryInvertedIndex

[(code)](https://github.com/stn/pysearchlite/blob/v0.3.2/pysearchlite/inverted_index.py#L32)

現在のコンピュータは数TBものメモリーを搭載でき、全てをメモリーに入れてしまうというのも一つの考えだろう。
本当に速度が重要であるときにどのようにインデックスをメモリーに保持するべきかというのはそれほど単純なことではないかもしれない。

また、mmapを用いたシステムと実際にどの程度の速度差がでるのかは興味がある。

インデックスをファイルから読み込みメモリーに入れるための時間が長く、起動が遅いということは欠点だろう。


### SinglePassInMemoryInvertedIndex

(
[code](https://github.com/stn/pysearchlite/blob/v0.3.4/pysearchlite/inverted_index.py#L73)
|
[Single-pass in-memory indexing](https://nlp.stanford.edu/IR-book/html/htmledition/single-pass-in-memory-indexing-1.html)
)

指定されたメモリーの範囲内でdictを用いてtoken -> docId listを保持する。

メモリーの制限に達したとき、そのdictをファイルに出力する。
その際には、tokenを辞書式順序で出力する。

すべての文書を読み込み終わったら、出力されたファイルをマージする。
それぞれのファイルはtokenが辞書式順序で出力されているため、2つのファイルを先頭から順に1行ずつ比較するだけでマージできる。

TODO: 現在のマージはマージ対象をリストの先頭から2つずつマージしている。
リストが奇数だったときに、最後のファイルが残る。
`[a, b, c, d, e] -> [ab, cd, e] -> [abcd, e] -> [abcde]`
しかし、最後の一つを残すか先頭を残すかを適宜変えることでより効率よくマージできる。
`[a, b, c, d, e] -> [ab, cd, e] -> [ab, cde] -> [abcde]`


## Incremental Update

not supproted yet.

