# 高校2年レベルの英語文法仕様書 - 2章 話法の転換

（全体の構成は `00_overview.md` を参照）

## 2. 話法の転換

定義: 誰かの発言を伝える方法には、発言をそのまま引用符（`" "`）で囲んで伝える直接話法と、発言の内容を、伝える人自身の視点に立った文（`that`節など）に変換して伝える間接話法の、2種類があります。直接話法から間接話法に変換する処理を、話法の転換と呼びます。

### 2.1 平叙文の転換

**構文**: `S ＋ said, "文"` → `S ＋ said (that) ＋ 文（時制・人称を変換）`

変換の際は、以下の3つの要素を、伝える人（元の発言者ではない）の視点に合わせて書き換えます。

| 要素 | 変換のルール |
|---|---|
| 動詞の時制 | 伝達動詞（`said`など）が過去形の場合、`that`節の中の時制も、1段階過去にずらす（時制の一致） |
| 代名詞 | 発言者・聞き手の視点から、伝える人の視点に置き換える | 
| 時・場所を表す語 | `now`→`then`、`today`→`that day`、`here`→`there`のように、発言時点を基準にした語から、伝達時点を基準にした語に置き換える |

**組み立て方**:

* 直接話法: `He said, "I am tired."`（彼は「私は疲れています」と言いました。）
* 間接話法: `He said that he was tired.`（彼は自分が疲れていると言いました。）

`I`が`he`に（代名詞の変換）、`am`が`was`に（時制の一致）、それぞれ変わっています。

| 直接話法 | 間接話法 |
|---|---|
| `She said, "I will call you tomorrow."` | `She said that she would call me the next day.` |
| `He said, "I am studying now."` | `He said that he was studying then.` |

### 2.2 疑問文の転換

**Yes/No疑問文（5.2節、`ms1st_spec`の`04_control.md`）の場合**: `if`または`whether`（〜かどうか）を使い、間接疑問文（`ms3rd_spec`の`03_indirect_questions.md`の5章）と同じ、通常の語順に戻します。

| 直接話法 | 間接話法 |
|---|---|
| `He asked me, "Do you like tennis?"` | `He asked me if I liked tennis.` |

**疑問詞疑問文（5.3節、`ms1st_spec`の`04_control.md`）の場合**: 疑問詞をそのまま使い、間接疑問文と同じ語順に戻します。

| 直接話法 | 間接話法 |
|---|---|
| `She asked me, "Where do you live?"` | `She asked me where I lived.` |

### 2.3 命令文の転換

**構文**: `S ＋ told/asked ＋ O ＋ to ＋ 動詞の原形`

命令文（`ms1st_spec`の`04_control.md`の5.4節）を伝える場合は、`that`節ではなく、不定詞（`ms2nd_spec`の4章）を使います。

| 直接話法 | 間接話法 |
|---|---|
| `He said to me, "Open the door."` | `He told me to open the door.` |
| `She said to me, "Don't be late."` | `She told me not to be late.` |
