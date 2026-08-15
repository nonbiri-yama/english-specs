# 高校2年レベルの英語文法仕様書 - 5章 共通関係

（全体の構成は `00_overview.md` を参照）

## 5. 共通関係

定義: `and`／`or`のような等位接続詞（`ms2nd_spec`の`02_conjunctions.md`の3.1節）で、2つ以上の要素をつなぐとき、それぞれの要素に共通してかかる語（動詞・前置詞・修飾語など）が1つだけ書かれ、残りの要素からは省略される場合があります。この、共通する1語が、複数の要素すべてにかかっている関係を、共通関係と呼びます。

### 5.1 動詞が共通する場合

**組み立て方**:

* 省略前: `He can speak English, and he can speak French.`（彼は英語を話せますし、彼はフランス語を話せます。）
* 共通関係: `He can speak English and French.`（彼は英語とフランス語を話せます。）

`can speak`（助動詞＋動詞）が、`English`と`French`の両方に共通してかかっているため、2回書かずに1回だけ書きます。

### 5.2 前置詞が共通する場合

**組み立て方**:

* 省略前: `The train stopped before the bridge and after the bridge.`（電車は橋の前で止まり、橋の後でも止まりました。）
* 共通関係: `The train stopped before and after the bridge.`（電車は橋の前後で止まりました。）

`before`と`after`という、2つの異なる前置詞が、共通の名詞`the bridge`に対して、それぞれかかっています。

### 5.3 共通関係の読み解き方

定義: 共通関係を含む文を読むときは、共通してかかっている語（動詞・前置詞など）を、対応するそれぞれの要素の位置に、頭の中で補いながら読みます。

**手順**:

1. `and`／`or`でつながれている、並列の要素（`English and French`など）を見つける。
2. その前後にある、動詞・前置詞・形容詞などが、両方の要素に共通してかかっていないかを確認する。
3. 共通してかかっている場合は、それぞれの要素の直前に、その語を補って読む。

| 例文 | 補って読む形 |
|---|---|
| `Reading and writing English are both important.`（英語の読み書きは、どちらも重要です。） | `Reading English and writing English are both important.` |
| `She is interested in and good at chemistry.`（彼女は化学に興味があり、得意でもあります。） | `She is interested in chemistry and good at chemistry.` |

> **補足：挿入・省略との関係**
>
> 共通関係は、文中の重複を避けるための処理という意味で、高校3年の仕様書（`hs3rd_spec`の2章）で定義した省略・挿入と、発想が近いところがあります。あちらは、文脈から復元できる要素（主節と重複する主語など）をまるごと省く処理でしたが、本章の共通関係は、複数の並列要素に対して、共通してかかる1語だけを残し、残りを省く処理です。
