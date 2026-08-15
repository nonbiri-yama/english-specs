# 中学3年レベルの英語文法仕様書 - 6章 形式主語

（全体の構成は `00_overview.md` を参照）

## 6. 形式主語

定義: 不定詞（`to`＋動詞の原形）や`that`節のような、長いかたまりがSのポジションに来ると、V以下を読む前に、Sだけで文が間延びしてしまいます。これを避けるため、`it`という仮のSを先に置き、本来のSにあたる内容は、文の最後尾に送ります。`ms1st_spec`（`05_existence.md`）で定義した`There`構文の`There`と同じく、この`it`も、それ自体には意味を持たない、形の上だけの主語です。

**構文**: `It ＋ V(be動詞) ＋ C(形容詞) ＋ 本来のS(to＋動詞の原形／that節)`

**組み立て方**:

* もし`it`を使わなかった場合: `To study English every day is important.`（毎日英語を勉強することは重要です。）
* 形式主語を使った形: `It is important to study English every day.`

| 例文 |
|---|
| `It is important to study English every day.`（毎日英語を勉強することは重要です。） |
| `It is difficult for me to solve this problem.`（私にとってこの問題を解くことは難しいです。） |
| `It is true that he passed the test.`（彼がテストに合格したのは本当です。） |

> **補足：`for me`の位置づけ**
>
> `It is difficult for me to solve this problem.`の`for me`は、「私にとって」という、不定詞の動作主（誰にとって難しいのか）を示す部分です。`to solve this problem`（本来のS）の直前に、`for + 人`という形で挿入されます。

> **補足：形式目的語との違い**
>
> 高校2年の仕様書（`hs2nd_spec`の4章）で扱う形式目的語は、`find`、`make`のような動詞のOのポジションに、同じ発想の`it`を使うものでした。本章の形式主語は、S（主語）のポジションに使う点が異なります。どちらも、「本来長くなるはずの要素を、ダミーの`it`に置き換えて先に処理し、本体は文の最後尾に送る」という、同じ発想の応用です。