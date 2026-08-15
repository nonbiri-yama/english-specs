# 高校2年レベルの英語文法仕様書 - 4章 形式目的語・同格のthat

（全体の構成は `00_overview.md` を参照）

## 4. 形式目的語・同格の`that`

### 4.1 形式目的語

定義: `find`、`make`、`think`、`keep`のような動詞のOのポジションに、長い不定詞（`to`＋動詞の原形）や`that`節を直接置くと、Cとの間が間延びして読みにくくなります。これを避けるため、`it`という仮のOを先に置き、本来のOにあたる内容（不定詞や`that`節）は、文の最後尾に送ります。

**構文**: `S ＋ V(find/make/think/keepなど) ＋ it ＋ C(形容詞) ＋ 本来のO(to＋動詞の原形／that節)`

**組み立て方**:

* もし`it`を使わなかった場合（不自然な形）: `I found to master Lojban difficult.`
* 形式目的語を使った形: `I found it difficult to master Lojban.`（私はロジバンをマスターすることが難しいと分かりました。）

| 例文 |
|---|
| `I found it difficult to master Lojban.`（私はロジバンをマスターすることが難しいと分かりました。） |
| `The Internet has made it easy to communicate with people abroad.`（インターネットは、海外の人々と連絡を取ることを簡単にしました。） |
| `I think it strange that he didn't come.`（彼が来なかったのは奇妙だと思います。） |

> **補足：`it`は、ここでは意味を持たないダミーの目的語**
>
> `ms1st_spec`（`05_existence.md`）で定義した`There`構文の`There`と同じように、この`it`も、それ自体には意味を持たない、形の上だけの目的語です。実際に伝えたい内容（`to master Lojban`など）は、文の最後尾にあります。

### 4.2 同格の`that`

定義: `fact`（事実）、`idea`（考え）、`rumor`（噂）、`news`（ニュース）のような、抽象度の高い名詞の直後に`that`を置くことで、その名詞の具体的な中身を、完全な文（S＋V＋...）として補います。

中学3年の仕様書（`ms3rd_spec`の4章）で定義した関係代名詞の`that`とは、仕組みが異なります。関係代名詞の`that`節は、内部に、主語や目的語が欠けたスロットを持ちます。同格の`that`節は、内部に欠けたスロットがない、完全な文です。

| 例文 |
|---|
| `I heard the news that he won the prize.`（私は、彼がその賞を取ったというニュースを聞きました。） |
| `There is no evidence that supports this idea.`（この考えを裏付ける証拠はありません。）※この`that`は、`evidence`を先行詞とする関係代名詞（主語の役割を兼ねる）であり、同格の`that`ではない点に注意してください。 |
| `The fact that the Earth is round was once doubted.`（地球が丸いという事実は、かつて疑われていました。） |

> **補足：関係代名詞の`that`と、同格の`that`の見分け方**
>
> `that`の直後の文に、主語やOが欠けたスロットがあれば関係代名詞、欠けたスロットがない完全な文であれば同格です。`the news that he won the prize`（彼がその賞を取ったというニュース）では、`he won the prize`という文にS・V・Oが全部そろっているため、同格です。一方`the man that lives next door`（隣に住む男性）では、`lives next door`にSがないため、関係代名詞です。
