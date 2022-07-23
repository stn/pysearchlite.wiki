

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

### 過去の手法

#### AsciiFileInvertedIndex

([code](https://github.com/stn/pysearchlite/blob/v0.3.4/pysearchlite/inverted_index.py#L197))

インデックスを term \t id1,id2,id3 の文字列の形式で記録する。

起動時に各termを読み込み、id列の先頭へのfile positionをdictに記憶する。

検索時には検索語に対するfile positionへseekし、そこからreadline（）を呼び出して読み込む。

#### SortBasedInvertedIndex

(
[code](https://github.com/stn/pysearchlite/blob/v0.3.4/pysearchlite/inverted_index.py#L245)
|
[Blocked sort-based indexing](https://nlp.stanford.edu/IR-book/html/htmledition/blocked-sort-based-indexing-1.html)
)

正確には、Blocked sort-based indexingはメモリー内にterm docidの列を記憶し、メモリー制限に達したときにtermでソートし、term->docidの列を出力するというものである。

ここでは、単純にterm docidをファイルに出力していき、すべて読み込み終わったらsortコマンドでソートしてからterm->docidを生成するということを行った。

しかし、termが全くソートされずに出力されているため、sortが $O(T log T)$ 時間かかり、実用的ではなかった。


## Incremental Update

not supproted yet.

