# 高校2年レベルの英語文法仕様書 - 2章 強調構文・倒置

（全体の構成は `00_overview.md` を参照）

## 2. 強調構文・倒置

### 2.1 強調構文（`It is ... that`）

定義: 文中の特定の要素（S・O・M）を、`It is`と`that`の間にはさむことで、その要素が文の中で一番伝えたい情報であることを示す構文です。

**組み立て方**:

* 元の文: `I met her at the station yesterday.`（私は昨日、駅で彼女に会いました。）
* Sを強調: `It was I who met her at the station yesterday.`（昨日、駅で彼女に会ったのは私でした。）
* Oを強調: `It was her that I met at the station yesterday.`（昨日、駅で私が会ったのは彼女でした。）
* M（時）を強調: `It was yesterday that I met her at the station.`（私が駅で彼女に会ったのは昨日でした。）

強調する要素が人の場合、`that`の代わりに`who`が使われることもあります（上の例の`who met her`のように）。

### 2.2 倒置

定義: 否定の意味を持つ語句（`Never`、`Little`、`Hardly`など）や、場所・様態を表す副詞句が文頭に出るとき、その直後の主語と動詞（または助動詞）の位置が、疑問文と同じ語順に入れ替わります。

**組み立て方**:

* 元の文: `I little dreamed that I would win the prize.`（私はその賞を取るとは、ほとんど夢にも思っていませんでした。）
* 倒置: `Little did I dream that I would win the prize.`

| 文頭に来る語句 | 例文 |
|---|---|
| `Never` | `Never have I seen such a beautiful sunset.`（こんなに美しい夕日を見たことがありません。） |
| `Hardly` | `Hardly had I arrived when it started to rain.`（到着するとすぐに雨が降り始めました。） |
| `Little` | `Little did I know that he was lying.`（彼が嘘をついているとは、まったく知りませんでした。） |

> **補足：なぜ倒置が起きるのか**
>
> `ms1st_spec`（`01_notation.md`の2.1節）で定義した通り、英語では位置によって役割が決まります。否定語を文頭に出すと、通常はSが占めるはずの、文頭という最も目立つ位置に、否定語が割り込むことになります。このとき、Sをそのまま元の位置に残しておくと、否定の強調が弱まってしまうため、疑問文と同じ語順（助動詞・be動詞＋S）に変えることで、「これは通常の語順ではない、特別な強調をしている文だ」という信号を、読み手に送っています。
