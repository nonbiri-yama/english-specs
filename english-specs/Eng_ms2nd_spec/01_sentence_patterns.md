# 中学2年レベルの英語文法仕様書 - 2章 SVOO・SVOC（第4文型・第5文型）

（全体の構成は `00_overview.md` を参照）

## 2. SVOO・SVOC（第4文型・第5文型）

`ms1st_spec`（`01_notation.md`の2.3節）で定義した5文型のうち、SV・SVC・SVOはすでに扱いました。ここでは、残りの2つ、SVOOとSVOCを定義します。

### 2.1 SVOO（第4文型）：Oが2つ並ぶ型

定義: `give`（あげる）、`show`（見せる）、`tell`（伝える）のような一部の動詞は、Vの直後に、Oを2つ連続で置くことができます。1つ目のOは「誰に」（人）、2つ目のOは「何を」（物・こと）にあたります。

**構文**: `S ＋ V ＋ O（人） ＋ O（物・こと）`

| 例文 |
|---|
| `I gave her a book.`（私は彼女に本をあげました。） |
| `He showed me his picture.`（彼は私に彼の写真を見せました。） |
| `She told us an interesting story.`（彼女は私たちに面白い話をしてくれました。） |
| `My mother made me a cake.`（母は私にケーキを作ってくれました。） |

**SVOOで使われる主な動詞**:

`give`（あげる）、`show`（見せる）、`tell`（伝える）、`teach`（教える）、`send`（送る）、`lend`（貸す）、`buy`（買う）、`make`（作る）、`bring`（持ってくる）、`ask`（尋ねる）

### 2.2 SVOOから、前置詞を使った書き換え

定義: SVOOの文は、`S ＋ V ＋ O（物・こと） ＋ to/for ＋ O（人）`という、前置詞を使った形に書き換えることができます。この2つの形は、ほぼ同じ意味です。

| 動詞のタイプ | 使う前置詞 | 例 |
|---|---|---|
| `give`, `show`, `tell`, `teach`, `send`, `lend`型 | `to` | `I gave her a book.` → `I gave a book to her.` |
| `make`, `buy`, `cook`型 | `for` | `My mother made me a cake.` → `My mother made a cake for me.` |

> **補足：`to`と`for`の使い分け**
>
> `to`を使う動詞は、「その人に確実に届く・伝わる」という意味合いを持つ動詞（`give`, `show`, `tell`など）です。`for`を使う動詞は、「その人のために（何かを準備する）」という意味合いを持つ動詞（`make`, `buy`, `cook`など）です。どちらの前置詞を使うかは、動詞ごとの個別データとして覚える必要があります（`ms1st_spec`の4.3節で扱った、他動詞・自動詞の区別と同じ考え方です）。

### 2.3 SVOC（第5文型）：OとCがイコール関係になる型

定義: `call`（呼ぶ）、`make`（〜の状態にする）、`name`（名付ける）のような一部の動詞は、Vの直後に、O（目的語）とC（補語）を続けて置くことができます。このとき、`O = C`というイコール関係が成立します。

**構文**: `S ＋ V ＋ O ＋ C`（`O = C`）

| 例文 |
|---|
| `We call him Ken.`（私たちは彼をケンと呼びます。）※`him = Ken` |
| `This news made her happy.`（この知らせは彼女を幸せにしました。）※`her = happy` |
| `We named our dog Pochi.`（私たちは犬をポチと名付けました。）※`our dog = Pochi` |
| `Keep the room clean.`（部屋をきれいに保ってください。）※`the room = clean` |

**SVOCで使われる主な動詞**:

`call`（〜と呼ぶ）、`name`（〜と名付ける）、`make`（〜の状態にする）、`keep`（〜の状態に保つ）、`find`（〜だと分かる）

> **補足：SVOOとSVOCの見分け方**
>
> どちらも`O`が2つ並んでいるように見えることがありますが、見分け方は、`ms1st_spec`（`01_notation.md`の2.1節）で定義した通り、「イコール関係が成立するかどうか」です。`I gave her a book.`では「`her` = `a book`」は成立しません（SVOO）。`We call him Ken.`では「`him` = `Ken`」が成立します（SVOC）。