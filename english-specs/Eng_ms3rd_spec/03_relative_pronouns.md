# 中学3年レベルの英語文法仕様書 - 4章 関係代名詞

（全体の構成は `00_overview.md` を参照）

## 4. 関係代名詞

定義: すでにある名詞（先行詞）の直後に、その名詞を説明する完全な文（節）を、後ろからくっつけるための語です。例えば、`I have a friend who lives in Osaka.`（私には大阪に住んでいる友達がいます。）では、`friend`（先行詞）の直後に、`who lives in Osaka`という節がくっついて、`friend`を説明しています。

**関係代名詞は、節の中でS、またはOの役割を兼ねる**: `who lives in Osaka`は、元をたどれば`He lives in Osaka.`（彼は大阪に住んでいます。）という、1つの完全な文でした。この文のS（`He`）を、`who`という関係代名詞に置き換えたものが、`who lives in Osaka`です。つまり`who`は、`friend`を指しながら、同時に、節の中ではSの役割も果たしています。

同じように、`the book which I bought yesterday`（私が昨日買った本）は、元は`I bought it yesterday.`（私はそれを昨日買いました。）という文でした。このOだった`it`を、`which`に置き換えたものが、`which I bought yesterday`です。この場合の`which`は、Oの役割を果たしています。

関係代名詞にSの役割を兼ねるもの（主格）と、Oの役割を兼ねるもの（目的格）の、2種類があるのは、このためです。4.1節で主格を、4.2節で目的格を、それぞれ定義します。

**見通し**: 主格の関係代名詞は、以下のような文で使われます。

| 例文 |
|---|
| `I have a friend who lives in Osaka.`（私には大阪に住んでいる友達がいます。） |
| `The girl who is singing is my sister.`（歌っている女の子は私の妹です。） |

目的格の関係代名詞は、以下のような文で使われます。

| 例文 |
|---|
| `This is the book which I bought yesterday.`（これは私が昨日買った本です。） |
| `The movie that I watched last night was great.`（私が昨夜見た映画は素晴らしかったです。） |

### 4.1 主格の関係代名詞（`who`／`which`／`that`）

定義: 説明の節の中で、S（主語）の役割を兼ねる関係代名詞です。先行詞が人の場合は`who`、物・動物の場合は`which`を使います。`that`は、先行詞が人でも物でも使える、汎用の関係代名詞です。

| 先行詞 | 使う関係代名詞 |
|---|---|
| 人 | `who`（`that`も可） |
| 物・動物 | `which`（`that`も可） |

**組み立て方**: 2つの文から、関係代名詞を使った1つの文を作る手順を確認します。

* 元の文1: `I have a friend.`（私には友達がいます。）
* 元の文2: `He lives in Osaka.`（彼は大阪に住んでいます。）
* 組み立て: 文2の`He`（Sのポジション）を、`who`に置き換え、`friend`（文1の先行詞）の直後に移動する。
* 結果: `I have a friend who lives in Osaka.`（私には大阪に住んでいる友達がいます。）

| 例文 |
|---|
| `The girl who is singing is my sister.`（歌っている女の子は私の妹です。） |
| `I have a book which is very interesting.`（私はとても面白い本を持っています。） |
| `I know a man that speaks five languages.`（私は5か国語を話す男性を知っています。） |

### 4.2 目的格の関係代名詞（`which`／`that`）

定義: 説明の節の中で、O（目的語）の役割を兼ねる関係代名詞です。先行詞が物・動物の場合に使います（人が先行詞の目的格`whom`は、中学の範囲では`that`で代用されることが多いため、本仕様書では`that`のみ扱います）。

**組み立て方**: 主格（4.1節）との違いは、関係代名詞に置き換えたあと、それを節の先頭まで移動させる、という手順が1つ加わる点です。

* 元の文1: `This is the book.`（これはその本です。）
* 元の文2: `I bought it yesterday.`（私はそれを昨日買いました。）
* 手順1: 文2の`it`（Oのポジション）を、`which`（または`that`）に置き換える。→ `I bought which yesterday.`
* 手順2: 関係代名詞は、節の中で、必ず先頭に来るというルールがあるため、`which`を節の先頭に移動する。→ `which I bought yesterday`
* 手順3: この節を、`book`（文1の先行詞）の直後に置く。
* 結果: `This is the book which I bought yesterday.`（これは私が昨日買った本です。）

| 例文 |
|---|
| `The song which she sang was beautiful.`（彼女が歌った歌は美しかったです。） |
| `The movie that I watched last night was great.`（私が昨夜見た映画は素晴らしかったです。） |

> **補足：`The movie that I watched last night was great.`は、主格に見えるが目的格である**
>
> この文は、`S was great`（〜は素晴らしかった）という、一見するとシンプルなSVCの形に見えるため、`that`も主格なのでは、と感じるかもしれません。ですが、これは目的格です。文全体を分解すると、以下のようになります。
>
> * 文全体のS（`The movie that I watched last night`全体、1つのかたまり）、V（`was`）、C（`great`）
> * Sの中に埋め込まれた関係代名詞節（`that I watched last night`）の内部だけを見ると、S（`I`）、V（`watched`）、O（`that`＝`movie`を指す）、M（`last night`）
>
> つまり、「文全体のSがCとイコールになっている」ことと、「関係代名詞`that`が節の中でOの役割を果たしている」ことは、まったく別の階層の話です。`that`自体がOの役割（`I watched the movie last night`の`the movie`にあたる部分）を果たしているという事実は、文全体がSVCに見えるかどうかとは関係ありません。

> **補足：目的格の関係代名詞は、省略されることが多い**
>
> `This is the book I bought yesterday.`のように、目的格の関係代名詞（`which`／`that`）は、省略されることがよくあります。省略しても、名詞（`book`）の直後に、S＋Vで始まる文がそのまま続く形になるため、意味は変わりません。一方、4.1節の主格の関係代名詞は、省略できません（`I have a friend lives in Osaka.`とは言えません）。

### 4.3 名詞を後ろから修飾する方法の全体像

これまでに、名詞を後ろから修飾する方法が、4種類出そろいました。同じ名詞（`the book`）に、それぞれの方法で説明を加えると、以下のように変化します。

| 修飾の種類 | 例 | 意味 |
|---|---|---|
| 修飾なし | `the book` | その本 |
| 前置詞句（`ms1st_spec`） | `the book on the desk` | 机の上のその本 |
| 不定詞の形容詞的用法（`ms2nd_spec`） | `the book to read` | 読むためのその本 |
| 分詞（本仕様書3章） | `the book written in English` | 英語で書かれたその本 |
| 関係代名詞節（本章） | `the book which I bought yesterday` | 私が昨日買ったその本 |

情報量は、前置詞句が一番少なく（前置詞＋名詞だけ）、関係代名詞節が一番多くなります（S・Vを含む、完全な節を丸ごと使えるため）。ですが、「名詞の直後に置いて、名詞を説明する」という基本の仕組みは、4種類すべてに共通しています。

### 4.4 対応表の拡張

`ms3rd_spec`（`02_postpositive_modifiers.md`3.3節）で積み上げてきたS・V・O・C・Mの対応表に、「名詞＋関係代名詞節」という、新しい「直接入るもの」が、S・O・Cに加わります。S・V・Mの他のポジションは、これまでの積み上げをすべてそのまま引き継ぎます。新しく加わった項目は太字にしています。

| ポジション | 直接入るもの | 例 |
|---|---|---|
| S | 名詞、形容詞＋名詞、冠詞＋名詞、冠詞＋形容詞＋名詞、人称代名詞（主格）、人称代名詞（所有格）＋名詞、人称代名詞（所有格）＋形容詞＋名詞、所有代名詞、不定代名詞（単体）、不定代名詞＋名詞、不定詞（名詞的用法）、名詞＋不定詞（形容詞的用法）、動名詞、現在分詞＋名詞、過去分詞＋名詞、名詞＋現在分詞（後置修飾）、名詞＋過去分詞（後置修飾）、**名詞＋関係代名詞節** | `dog`（犬）、`a dog`（1匹の犬）、`I`（私は）、`my dog`（私の犬）、`mine`（私のもの）、`some`（いくつか）、`every book`（すべての本）、`to study`（勉強すること）、`things to do`（やるべきこと）、`playing`（することの一例）、`the running boy`（走っている男の子）、`a broken window`（壊れた窓）、`the boy running in the park`（公園で走っている男の子）、`the window broken by the storm`（嵐で割れた窓）、**`a friend who lives in Osaka`（大阪に住んでいる友達）** |
| V | 動詞、助動詞＋動詞 | `play`（する）、`can play`（できる） |
| M | 副詞、前置詞＋名詞、前置詞＋冠詞＋名詞、前置詞＋人称代名詞（目的格）、不定詞（副詞的用法）、前置詞＋動名詞 | `fast`（速く）、`in the park`（公園で）、`for me`（私のために）、`to play tennis`（テニスをするために）、`by studying hard`（一生懸命勉強することによって） |
| O | 名詞、形容詞＋名詞、冠詞＋名詞、冠詞＋形容詞＋名詞、人称代名詞（目的格）、人称代名詞（所有格）＋名詞、人称代名詞（所有格）＋形容詞＋名詞、所有代名詞、不定代名詞（単体）、不定代名詞＋名詞、不定詞（名詞的用法）、名詞＋不定詞（形容詞的用法）、動名詞、現在分詞＋名詞、過去分詞＋名詞、名詞＋現在分詞（後置修飾）、名詞＋過去分詞（後置修飾）、**名詞＋関係代名詞節** | `dog`（犬）、`me`（私を）、`mine`（私のもの）、`some`（いくつか）、`every book`（すべての本）、`to play soccer`（サッカーをすること）、`something to drink`（飲むもの）、`playing tennis`（テニスをすること）、`the running boy`、`a broken window`、`the boy running in the park`、`a window broken by the storm`、**`the book which I bought yesterday`（私が昨日買った本）** |
| C | 名詞、形容詞＋名詞、形容詞、冠詞＋名詞、冠詞＋形容詞＋名詞、人称代名詞（目的格）、人称代名詞（所有格）＋名詞、人称代名詞（所有格）＋形容詞＋名詞、所有代名詞、不定代名詞（単体）、不定詞（名詞的用法）、動名詞、現在分詞＋名詞、過去分詞＋名詞、名詞＋現在分詞（後置修飾）、名詞＋過去分詞（後置修飾）、**名詞＋関係代名詞節** | `dog`（犬）、`cute`（かわいい）、`mine`（私のもの）、`another`（別の1つ）、`to be a teacher`（先生になること）、`playing tennis`（テニスをすること）、`the running boy`、`a broken window`、`the boy running in the park`、`a window broken by the storm`、**`the man who runs this shop`（この店を経営している男性）**※`He is the man who runs this shop.`（彼はこの店を経営している男性です。）のように使う |

組み合わせのルール:
* 助動詞＋動詞（`can play`）: 助動詞の直後に動詞を置く。このとき動詞は必ず原形になる。
* 形容詞＋名詞（`cold water`）: 形容詞を名詞の直前に置く。
* 前置詞＋名詞（`in Tokyo`）: 前置詞の直後に名詞を置く。
* 冠詞＋名詞（`a dog`）: 冠詞を名詞の直前に置く。
* 冠詞＋形容詞＋名詞（`a cute dog`）: 冠詞を形容詞の直前に、形容詞を名詞の直前に置く。
* 前置詞＋冠詞＋名詞（`in the park`）: 前置詞の直後に冠詞を、冠詞の直後に名詞を置く。
* 前置詞＋人称代名詞（目的格）（`for me`）: 前置詞の直後に、代名詞を目的格の形で置く。
* 人称代名詞（所有格）＋名詞（`my dog`）: 代名詞を所有格の形にして、名詞の直前に置く。
* 人称代名詞（所有格）＋形容詞＋名詞（`my cute dog`）: 代名詞を所有格の形にして形容詞の直前に、形容詞を名詞の直前に置く。
* 不定代名詞＋名詞（`every book`）: 不定代名詞を名詞の直前に置く。
* 名詞＋不定詞（形容詞的用法）（`things to do`）: 不定詞を、説明したい名詞の直後に置く。
* 前置詞＋動名詞（`by studying`）: 前置詞の直後に動名詞を置く。
* 現在分詞＋名詞（`the running boy`）: 現在分詞を名詞の直前に置く。
* 過去分詞＋名詞（`a broken window`）: 過去分詞を名詞の直前に置く。
* 名詞＋現在分詞（後置修飾）（`the boy running in the park`）: 説明（O・Mなど）を伴う現在分詞のかたまりを、説明したい名詞の直後に置く。
* 名詞＋過去分詞（後置修飾）（`a window broken by the storm`）: 説明を伴う過去分詞のかたまりを、説明したい名詞の直後に置く。
* **名詞＋関係代名詞節**（`a friend who lives in Osaka`）: 関係代名詞節（主格・目的格とも）を、説明したい名詞（先行詞）の直後に置く。