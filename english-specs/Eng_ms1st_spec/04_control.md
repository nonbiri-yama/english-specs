# 中学1年レベルの英語文法仕様書 - 5章 制御構文仕様

（全体の構成は `00_overview.md` を参照）

## 5. 制御構文仕様

ここまでの章では、`I play tennis.`のような、事実をそのまま述べる文（平叙文）だけを扱ってきました。しかし実際の会話では、事実を打ち消したり（否定文）、相手に尋ねたり（疑問文）、指示をしたり（命令文）、一緒に行動しようと誘ったり（勧誘構文）といった、平叙文とは異なる働きをする文が必要になります。この章では、これらの文を、これまでに定義したS・V・O・C・Mの並びに対して、どのような操作を加えることで作るのかを定義します。具体的には、以下の種類を扱います。

* **平叙文**: 疑問でも命令でもなく、情報をそのまま伝えるための文。肯定文と否定文の両方を含む。
* **肯定文**: 平叙文のうち、事実を打ち消さずにそのまま述べる文。
* **否定文**: 平叙文のうち、文の内容を打ち消す文。
* **疑問文（Yes/Noの問い）**: `Yes`／`No`で答えられる形で、相手に情報を尋ねる文。
* **疑問文（5W1Hの問い）**: 疑問詞（誰・何・どこ・いつ・なぜ・どのように）を使って、不特定の要素そのものを尋ねる文。
* **命令文**: 相手に指示・依頼をする文。
* **勧誘構文**: 話者を含む集団に、共同の行動を提案する文。

### 5.1 否定文（Negative Sentence／ネガティブ・センテンス）

定義: 動詞が表す内容を打ち消す文です。be動詞と一般動詞とで、打ち消し方が異なります。否定文では、`not`を含む形が短縮形になることがよくあります。

> **補足：`You two`という表現の構造について**
>
> 以降の表では、2人称複数の例文の一部に、`You two`（あなたたち2人）という表現を使っています。ここでの`two`は、副詞でも独立した修飾語（M）でもなく、代名詞`you`に直接くっついて、「あなたたち2人」という、1つの主語のかたまりを作る一部です。数を表す語（数詞）が代名詞の直後に置かれ、その代名詞が指す人数を限定する、という働きをしています。`we three`（私たち3人）、`us both`（私たち2人を）なども、同じ仕組みの表現です。`You two were happy.`の骨組みは、S（`You two`）・V（`were`）・C（`happy`）です。

**be動詞の否定文**: 動詞の直後に`not`を挿入します。

現在形:

| 人称 | 肯定文 | 否定文 | 短縮形 |
|---|---|---|---|
| 1人称単数 | `I am a student.`（私は学生です。） | `I am not a student.`（私は学生ではありません。） | （`am not`に一般的な短縮形はありません） |
| 1人称複数 | `We are students.`（私たちは学生です。） | `We are not students.`（私たちは学生ではありません。） | `aren't` |
| 2人称単数 | `You are a student.`（あなたは学生です。） | `You are not a student.`（あなたは学生ではありません。） | `aren't` |
| 2人称複数 | `You are students.`（あなたたちは学生です。） | `You are not students.`（あなたたちは学生ではありません。） | `aren't` |
| 3人称単数 | `He is busy.`（彼は忙しいです。） | `He is not busy.`（彼は忙しくありません。） | `isn't` |
| 3人称複数 | `They are happy.`（彼らは幸せです。） | `They are not happy.`（彼らは幸せではありません。） | `aren't` |

過去形:

| 人称 | 肯定文 | 否定文 | 短縮形 |
|---|---|---|---|
| 1人称単数 | `I was busy.`（私は忙しかったです。） | `I was not busy.`（私は忙しくありませんでした。） | `wasn't` |
| 1人称複数 | `We were happy.`（私たちは幸せでした。） | `We were not happy.`（私たちは幸せではありませんでした。） | `weren't` |
| 2人称単数 | `You were busy.`（あなたは忙しかったです。） | `You were not busy.`（あなたは忙しくありませんでした。） | `weren't` |
| 2人称複数 | `You two were happy.`（あなたたち2人は幸せでした。） | `You two were not happy.`（あなたたち2人は幸せではありませんでした。） | `weren't` |
| 3人称単数 | `He was busy.`（彼は忙しかったです。） | `He was not busy.`（彼は忙しくありませんでした。） | `wasn't` |
| 3人称複数 | `They were happy.`（彼らは幸せでした。） | `They were not happy.`（彼らは幸せではありませんでした。） | `weren't` |

**一般動詞の否定文**: 動詞の前にヘルパー`do not`／`does not`／`did not`を挿入し、メイン動詞は原形に戻します。

現在形:

| 人称 | 肯定文 | 否定文 | 短縮形 |
|---|---|---|---|
| 1人称単数 | `I play tennis.`（私はテニスをします。） | `I do not play tennis.`（私はテニスをしません。） | `don't` |
| 1人称複数 | `We play tennis.`（私たちはテニスをします。） | `We do not play tennis.`（私たちはテニスをしません。） | `don't` |
| 2人称単数 | `You play tennis.`（あなたはテニスをします。） | `You do not play tennis.`（あなたはテニスをしません。） | `don't` |
| 2人称複数 | `You two play tennis.`（あなたたち2人はテニスをします。） | `You two do not play tennis.`（あなたたち2人はテニスをしません。） | `don't` |
| 3人称単数 | `He plays tennis.`（彼はテニスをします。） | `He does not play tennis.`（彼はテニスをしません。） | `doesn't` |
| 3人称複数 | `They play tennis.`（彼らはテニスをします。） | `They do not play tennis.`（彼らはテニスをしません。） | `don't` |

過去形:

| 人称 | 肯定文 | 否定文 | 短縮形 |
|---|---|---|---|
| 1人称単数 | `I played tennis.`（私はテニスをしました。） | `I did not play tennis.`（私はテニスをしませんでした。） | `didn't` |
| 1人称複数 | `We played tennis.`（私たちはテニスをしました。） | `We did not play tennis.`（私たちはテニスをしませんでした。） | `didn't` |
| 2人称単数 | `You played tennis.`（あなたはテニスをしました。） | `You did not play tennis.`（あなたはテニスをしませんでした。） | `didn't` |
| 2人称複数 | `You two played tennis.`（あなたたち2人はテニスをしました。） | `You two did not play tennis.`（あなたたち2人はテニスをしませんでした。） | `didn't` |
| 3人称単数 | `He played tennis.`（彼はテニスをしました。） | `He did not play tennis.`（彼はテニスをしませんでした。） | `didn't` |
| 3人称複数 | `They played tennis.`（彼らはテニスをしました。） | `They did not play tennis.`（彼らはテニスをしませんでした。） | `didn't` |

> **補足：短縮形は何のためにあるのか**
>
> `is not`と`isn't`のように、同じ意味を持つ2つの形がわざわざ存在するのは、話し言葉での発音のしやすさのためです。`is not`のように単語を1つずつ区切って発音するよりも、`isn't`のようにひとつなぎの単語として発音するほうが、実際の会話のスピードでは滑らかに発音できます。日本語で「ではありません」を、くだけた場面で「じゃないです」と縮めて言うのと、似たような現象だと考えると分かりやすいはずです。短縮形は、くだけた会話やカジュアルな文章でよく使われ、正式な文書やあらたまった場面では、`is not`のような、短縮しない形が好まれる傾向があります。どちらの形も文法的には正しく、意味も同じです。

### 5.2 疑問文（Yes/Noの問い）（Interrogative Sentence／インタロガティブ・センテンス）

定義: 相手に情報を尋ねる文です。文末には`?`（クエスチョンマーク）を付けます。この5.2節で扱うのは、話し手が`Yes`／`No`で答えられる形の疑問文です。疑問詞を使って、`Yes`／`No`では答えられない情報を尋ねる疑問文は、5.3節で改めて定義します。

**be動詞の疑問文**: 主語とbe動詞の位置を入れ替えます。

現在形:

| 人称 | 平叙文 | 疑問文 |
|---|---|---|
| 1人称単数 | `I am a student.`（私は学生です。） | `Am I a student?`（私は学生ですか。） |
| 1人称複数 | `We are students.`（私たちは学生です。） | `Are we students?`（私たちは学生ですか。） |
| 2人称単数 | `You are a student.`（あなたは学生です。） | `Are you a student?`（あなたは学生ですか。） |
| 2人称複数 | `You are students.`（あなたたちは学生です。） | `Are you students?`（あなたたちは学生ですか。） |
| 3人称単数 | `He is busy.`（彼は忙しいです。） | `Is he busy?`（彼は忙しいですか。） |
| 3人称複数 | `They are happy.`（彼らは幸せです。） | `Are they happy?`（彼らは幸せですか。） |

過去形:

| 人称 | 平叙文 | 疑問文 |
|---|---|---|
| 1人称単数 | `I was busy.`（私は忙しかったです。） | `Was I busy?`（私は忙しかったですか。） |
| 1人称複数 | `We were happy.`（私たちは幸せでした。） | `Were we happy?`（私たちは幸せでしたか。） |
| 2人称単数 | `You were busy.`（あなたは忙しかったです。） | `Were you busy?`（あなたは忙しかったですか。） |
| 2人称複数 | `You two were happy.`（あなたたち2人は幸せでした。） | `Were you two happy?`（あなたたち2人は幸せでしたか。） |
| 3人称単数 | `He was busy.`（彼は忙しかったです。） | `Was he busy?`（彼は忙しかったですか。） |
| 3人称複数 | `They were happy.`（彼らは幸せでした。） | `Were they happy?`（彼らは幸せでしたか。） |

**一般動詞の疑問文**: 文頭にヘルパー`Do`／`Does`／`Did`を配置し、メイン動詞は原形に戻します。

現在形:

| 人称 | 平叙文 | 疑問文 |
|---|---|---|
| 1人称単数 | `I play tennis.`（私はテニスをします。） | `Do I play tennis?`（私はテニスをしますか。） |
| 1人称複数 | `We play tennis.`（私たちはテニスをします。） | `Do we play tennis?`（私たちはテニスをしますか。） |
| 2人称単数 | `You play tennis.`（あなたはテニスをします。） | `Do you play tennis?`（あなたはテニスをしますか。） |
| 2人称複数 | `You two play tennis.`（あなたたち2人はテニスをします。） | `Do you two play tennis?`（あなたたち2人はテニスをしますか。） |
| 3人称単数 | `He plays tennis.`（彼はテニスをします。） | `Does he play tennis?`（彼はテニスをしますか。） |
| 3人称複数 | `They play tennis.`（彼らはテニスをします。） | `Do they play tennis?`（彼らはテニスをしますか。） |

過去形:

| 人称 | 平叙文 | 疑問文 |
|---|---|---|
| 1人称単数 | `I played tennis.`（私はテニスをしました。） | `Did I play tennis?`（私はテニスをしましたか。） |
| 1人称複数 | `We played tennis.`（私たちはテニスをしました。） | `Did we play tennis?`（私たちはテニスをしましたか。） |
| 2人称単数 | `You played tennis.`（あなたはテニスをしました。） | `Did you play tennis?`（あなたはテニスをしましたか。） |
| 2人称複数 | `You two played tennis.`（あなたたち2人はテニスをしました。） | `Did you two play tennis?`（あなたたち2人はテニスをしましたか。） |
| 3人称単数 | `She played tennis.`（彼女はテニスをしました。） | `Did she play tennis?`（彼女はテニスをしましたか。） |
| 3人称複数 | `They played tennis.`（彼らはテニスをしました。） | `Did they play tennis?`（彼らはテニスをしましたか。） |

**疑問文への応答**: 以下の構造で答えます。

| 答え | 構造 |
|---|---|
| Yesの場合 | `Yes` ＋ `,` ＋ 主格の代名詞 ＋ be動詞または助動詞 ＋ `.` |
| Noの場合 | `No` ＋ `,` ＋ 主格の代名詞 ＋ be動詞または助動詞 ＋ `not` ＋ `.` |

**be動詞の疑問文への応答**

現在形:

| 人称 | 質問 | Yesの答え | Noの答え |
|---|---|---|---|
| 1人称単数 | `Am I a student?` | `Yes, I am.`（はい、そうです。） | `No, I am not.`（いいえ、違います。） |
| 1人称複数 | `Are we students?` | `Yes, we are.`（はい、そうです。） | `No, we are not.`（いいえ、違います。） |
| 2人称単数 | `Are you a student?` | `Yes, I am.`（はい、そうです。） | `No, I am not.`（いいえ、違います。） |
| 2人称複数 | `Are you students?` | `Yes, we are.`（はい、そうです。） | `No, we are not.`（いいえ、違います。） |
| 3人称単数 | `Is he busy?` | `Yes, he is.`（はい、忙しいです。） | `No, he is not.`（いいえ、忙しくありません。） |
| 3人称複数 | `Are they happy?` | `Yes, they are.`（はい、幸せです。） | `No, they are not.`（いいえ、幸せではありません。） |

過去形:

| 人称 | 質問 | Yesの答え | Noの答え |
|---|---|---|---|
| 1人称単数 | `Was I busy?` | `Yes, I was.`（はい、忙しかったです。） | `No, I was not.`（いいえ、忙しくありませんでした。） |
| 1人称複数 | `Were we happy?` | `Yes, we were.`（はい、幸せでした。） | `No, we were not.`（いいえ、幸せではありませんでした。） |
| 2人称単数 | `Were you busy?` | `Yes, I was.`（はい、忙しかったです。） | `No, I was not.`（いいえ、忙しくありませんでした。） |
| 2人称複数 | `Were you two happy?` | `Yes, we were.`（はい、幸せでした。） | `No, we were not.`（いいえ、幸せではありませんでした。） |
| 3人称単数 | `Was he busy?` | `Yes, he was.`（はい、忙しかったです。） | `No, he was not.`（いいえ、忙しくありませんでした。） |
| 3人称複数 | `Were they happy?` | `Yes, they were.`（はい、幸せでした。） | `No, they were not.`（いいえ、幸せではありませんでした。） |

**一般動詞の疑問文への応答**

現在形:

| 人称 | 質問 | Yesの答え | Noの答え |
|---|---|---|---|
| 1人称単数 | `Do I play tennis?` | `Yes, I do.`（はい、します。） | `No, I do not.`（いいえ、しません。） |
| 1人称複数 | `Do we play tennis?` | `Yes, we do.`（はい、します。） | `No, we do not.`（いいえ、しません。） |
| 2人称単数 | `Do you play tennis?` | `Yes, I do.`（はい、します。） | `No, I do not.`（いいえ、しません。） |
| 2人称複数 | `Do you two play tennis?` | `Yes, we do.`（はい、します。） | `No, we do not.`（いいえ、しません。） |
| 3人称単数 | `Does he play tennis?` | `Yes, he does.`（はい、します。） | `No, he does not.`（いいえ、しません。） |
| 3人称複数 | `Do they play tennis?` | `Yes, they do.`（はい、します。） | `No, they do not.`（いいえ、しません。） |

過去形:

| 人称 | 質問 | Yesの答え | Noの答え |
|---|---|---|---|
| 1人称単数 | `Did I play tennis?` | `Yes, I did.`（はい、しました。） | `No, I did not.`（いいえ、しませんでした。） |
| 1人称複数 | `Did we play tennis?` | `Yes, we did.`（はい、しました。） | `No, we did not.`（いいえ、しませんでした。） |
| 2人称単数 | `Did you play tennis?` | `Yes, I did.`（はい、しました。） | `No, I did not.`（いいえ、しませんでした。） |
| 2人称複数 | `Did you two play tennis?` | `Yes, we did.`（はい、しました。） | `No, we did not.`（いいえ、しませんでした。） |
| 3人称単数 | `Did she play tennis?` | `Yes, she did.`（はい、しました。） | `No, she did not.`（いいえ、しませんでした。） |
| 3人称複数 | `Did they play tennis?` | `Yes, they did.`（はい、しました。） | `No, they did not.`（いいえ、しませんでした。） |

### 5.3 疑問文（5W1Hの問い）（Question Word／クエスチョン・ワード）

#### 5.3.1 疑問詞疑問文の作り方

定義: 疑問詞（不特定の要素、つまり人・物・場所・時間・理由・方法そのものを尋ねるための語）を使って尋ねる疑問文です。`Yes`／`No`では答えられません。

5.2節の`Yes`／`No`で答えられる疑問文は、次のようなルールで作成しました。

* **be動詞の疑問文**:
  * 平叙文（S＋V＋C）：`I am a student.`（私は学生です。）
  * 疑問文（V＋S＋C？）：`Am I a student?`（私は学生ですか。）
  * 主語（S）と、be動詞（V）を入れ替えます。
* **一般動詞の疑問文**:
  * 平叙文（S＋V＋O）：`He plays tennis.`（彼はテニスをします。）
  * 疑問文（ヘルパー＋S＋V＋O？）：`Does he play tennis?`（彼はテニスをしますか。）
  * 文頭に助動詞であるヘルパー（`Do`／`Does`／`Did`）を加えます。組み合わせのルール（一部）: 助動詞＋動詞: 助動詞の直後に動詞を置く。このとき動詞は必ず原形になる（`plays`→`play`）。

それに対し、`Yes`／`No`では答えられない疑問文では、文の中のS・O・C・Mのどこを尋ねたいかによって、文の作り方が変わります。

例えば、ガヤガヤとうるさい環境で、他のことを考えてぼんやりしていた人が、`He plays tennis.`（彼はテニスをします。）という平叙文を聞いたけれど、よく聞き取れなかった、という場合、次のような質問のパターンがあり得ます。

* 誰がテニスをすると言ったんだろう？（誰？→疑問詞は`who`）
* 彼が、何をする、って言ってたんだろう？（何？→疑問詞は`what`）

一方、ちゃんと聞いていて、さらに知りたいことがある場合には、次のようなパターンがあり得ます。

* 彼がテニスをするのは、いつの話だろう？（いつ？→疑問詞は`when`）
* 彼は、どこで、テニスをするんだろう？（どこで？→疑問詞は`where`）
* 彼は、何のために、テニスをするんだろう？（なぜ？→疑問詞は`why`）
* 彼は、どうやって、テニスをするんだろう？（どうやって？→疑問詞は`how`）

この2つのグループの違いは、置き換えている要素が、文の骨組み（S・O・C）に含まれるかどうかに対応しています。

`who`・`what`は、`He plays tennis.`の骨組みそのもの、つまりS（`who`は`He`の代わり）かO（`what`は`tennis`の代わり）を尋ねています。骨組みの一部が聞き取れていなければ、文の意味そのものが成立しませんので、これは「文の意味が分からなかったので、そこを埋めてほしい」という質問です。

`when`・`where`・`why`・`how`は、いずれもMを尋ねています。`He plays tennis.`という文の骨組み自体はすでに成立しているので、これは「文の意味は分かったが、それに加えて情報がほしい」という質問です。

このように、疑問詞疑問文は、S・O・C・Mのうち、尋ねたいポジションを疑問詞に置き換えて作ります。ポジションごとに、be動詞の場合と一般動詞の場合を確認します。

**Sを尋ねる場合**: 上のルールを経由しません。平叙文の主語（S）を、そのまま疑問詞に置き換えるだけです。

* be動詞の例:
  * 平叙文（S＋V＋C）：`He is busy.`（彼は忙しいです。）
  * 疑問詞疑問文（疑問詞＋V＋C？）：`Who is busy?`（誰が忙しいですか。）

  主語（S）を疑問詞に置き換えます。

* 一般動詞の例:
  * 平叙文（S＋V＋O）：`He plays tennis.`（彼はテニスをします。）
  * 疑問詞疑問文（疑問詞＋V＋O？）：`Who plays tennis?`（誰がテニスをしますか。）

  主語（S）を疑問詞に置き換えます。動詞（V）は原形に戻さず、三単現の形のままです。

**Oを尋ねる場合**: 上のルールで、いったん`Yes`／`No`疑問文を作ります。そのあと、Oを取り除き、代わりに疑問詞を文頭に置きます。

* be動詞の例: 成立しません。be動詞が作る文の骨組みは、常にS＋V＋C（イコール関係）であり、S＋V＋Oという骨組みそのものを持たないためです。Oを尋ねる疑問文は、一般動詞の文でしか作れません。
* 一般動詞の例:
  * 平叙文（S＋V＋O）：`You have a pen.`（あなたはペンを持っています。）
  * `Yes`／`No`疑問文（ヘルパー＋S＋V＋O？）：`Do you have a pen?`（あなたはペンを持っていますか。）
  * 疑問詞疑問文（疑問詞＋ヘルパー＋S＋V？）：`What do you have?`（あなたは何を持っていますか。）

  Oを取り除き、疑問詞に置き換えます。ヘルパー＋S＋Vの並びは、そのまま残ります。

**Cを尋ねる場合**: 上のルールで、いったん`Yes`／`No`疑問文を作ります。そのあと、Cを取り除き、代わりに疑問詞を文頭に置きます。

* be動詞の例:
  * 平叙文（S＋V＋C）：`He is a teacher.`（彼は先生です。）
  * `Yes`／`No`疑問文（V＋S＋C？）：`Is he a teacher?`（彼は先生ですか。）
  * 疑問詞疑問文（疑問詞＋V＋S？）：`What is he?`（彼は何者ですか。）

  Cを取り除き、疑問詞に置き換えます。V＋Sの並び（`Yes`／`No`疑問文で入れ替えた形）は、そのまま残ります。

* 一般動詞の例: 中学1年の範囲では扱いません。一般動詞の中にも、`become`（〜になる）のように、be動詞と同じくS＋V＋Cという骨組みを作れる動詞がありますが、これは中学1年の範囲を超えるため、別の学年の仕様書で改めて定義します。

**Mを尋ねる場合**: 上のルールで、いったん`Yes`／`No`疑問文を作ります。そのあと、Mを取り除き、代わりに疑問詞を文頭に置きます。Mは、be動詞・一般動詞のどちらの文にも付けられるため、どちらの場合も成立します。

* be動詞の例:
  * 平叙文（S＋V＋C＋M）：`He is busy today.`（彼は今日忙しいです。）
  * `Yes`／`No`疑問文（V＋S＋C＋M？）：`Is he busy today?`（彼は今日忙しいですか。）

  「いつ（`When`）を教えてほしい」という場合、疑問詞`When`を先頭に付けます。

  * 疑問詞疑問文（疑問詞＋V＋S＋C？）：`When is he busy?`（彼はいつ忙しいですか。）

  Mを取り除き、疑問詞に置き換えます。V＋S＋Cの並びは、そのまま残ります。

* 一般動詞の例:
  * 平叙文（S＋V＋O＋M）：`You live in Tokyo.`（あなたは東京に住んでいます。）
  * `Yes`／`No`疑問文（ヘルパー＋S＋V＋O＋M？）：`Do you live in Tokyo?`（あなたは東京に住んでいますか。）

  「どこ（`Where`）を教えてほしい」という場合、疑問詞`Where`を先頭に付けます。

  * 疑問詞疑問文（疑問詞＋ヘルパー＋S＋V？）：`Where do you live?`（あなたはどこに住んでいますか。）

  Mを取り除き、疑問詞に置き換えます。ヘルパー＋S＋Vの並びは、そのまま残ります。

> **補足：`Yes`／`No`疑問文と疑問詞疑問文の、質問としての性質の違い**
>
> `Do you live in Tokyo?`（あなたは東京に住んでいますか。）のような`Yes`／`No`疑問文は、話し手が`Tokyo`という具体的な候補を、すでに自分の中で用意した（お膳立てした）うえで、その候補が合っているかどうかを確認する質問です。
>
> これに対して、`Where do you live?`（あなたはどこに住んでいますか。）のような疑問詞疑問文は、話し手がそもそも候補を持っておらず、まだお膳立てできていない部分を、そのまま埋めてほしいと相手に委ねる質問です。
>
> つまり、`Yes`／`No`疑問文は「これで合っていますか」という確認の質問であるのに対し、疑問詞疑問文は「分からないところを教えてください」という、空欄埋めの質問だということになります。

まとめると、以下のようになります。

| 尋ねる対象 | be動詞 | 一般動詞 |
|---|---|---|
| S | 成立する（`Yes`／`No`疑問文を経由せず、主語を疑問詞に置き換える） | 成立する（`Yes`／`No`疑問文を経由せず、主語を疑問詞に置き換える） |
| O | 成立しない（be動詞の文にはOが存在しない） | 成立する |
| C | 成立する | 中学1年の範囲では扱わない |
| M | 成立する | 成立する |

Sを尋ねる場合、`who`/`what`自体が「まだ分かっていない主語」を表します。そのため、他のポジションを尋ねる場合にはあった、1人称単数・1人称複数・2人称単数・2人称複数・3人称単数・3人称複数という、人称・数の6区分は、いずれも成立しません。残るのは、現在形・過去形という、時制による2パターンだけです。なお、`who`が主語になる場合、この`who`自体は3人称単数として扱われます。そのため、動詞には三単現の`-s`が付きます（`Who plays tennis?`のように）。

| 疑問詞 | 問う内容 | be動詞を使う例文 | 一般動詞を使う例文 |
|---|---|---|---|
| `what` | 物・事柄 | `What is this?`（これは何ですか。） | `What do you have?`（あなたは何を持っていますか。） |
| `who` | 人 | `Who is that?`（あの人は誰ですか。） | `Who plays tennis?`（誰がテニスをしますか。） |
| `where` | 場所 | `Where is he?`（彼はどこにいますか。） | `Where do you live?`（あなたはどこに住んでいますか。） |
| `when` | 時 | `When is your birthday?`（あなたの誕生日はいつですか。） | `When do you play tennis?`（あなたはいつテニスをしますか。） |
| `why` | 理由 | `Why are you tired?`（あなたはなぜ疲れているのですか。） | `Why do you like it?`（あなたはなぜそれが好きなのですか。） |
| `how` | 方法・状態・程度 | `How are you?`（お元気ですか。） | `How do you go to school?`（あなたはどうやって学校へ行きますか。） |

`how`は、直後に名詞を伴って、範囲を絞った疑問文を作ることができます。`how many`（可算名詞、つまり数えられる名詞の数を問う）＋名詞、`how much`（不可算名詞、つまり数えられない名詞の量・値段を問う）＋名詞、のように、名詞が数えられるかどうかに応じて使い分けます。

5.3.2の表は、S・V・O・Cの組み合わせとして文法的に成立するパターンを、人称・数の6区分すべてについて網羅的に示したものです。文法的に成立することと、実際の会話で自然に使われる頻度とは、別の話です。例えば`What do I have?`（私は何を持っていますか。）は、普通に考えれば、自分が何を持っているかは自分自身が一番よく分かっているはずなので、日常会話でこの文をそのまま使う場面はほとんどなく（手品師が観客に向かって自分の手の中にあるものを当てさせる、というような特殊な場面であれば使われます）、表の全行を日常会話の定型文として暗記する必要はありません。

#### 5.3.2 具体例

##### `what`

`what`がOのポジションを尋ねる場合です。

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I have a pen.`（私はペンを持っています。） | `What do I have?`（私は何を持っていますか。） | `You have a pen.`（あなたはペンを持っています。） |
| 1人称複数 | `We have pens.`（私たちはペンを持っています。） | `What do we have?`（私たちは何を持っていますか。） | `You have pens.`（あなたたちはペンを持っています。） |
| 2人称単数 | `You have a pen.`（あなたはペンを持っています。） | `What do you have?`（あなたは何を持っていますか。） | `I have a pen.`（私はペンを持っています。） |
| 2人称複数 | `You two have pens.`（あなたたち2人はペンを持っています。） | `What do you two have?`（あなたたち2人は何を持っていますか。） | `We have pens.`（私たちはペンを持っています。） |
| 3人称単数 | `He has a pen.`（彼はペンを持っています。） | `What does he have?`（彼は何を持っていますか。） | `He has a pen.`（彼はペンを持っています。） |
| 3人称複数 | `They have pens.`（彼らはペンを持っています。） | `What do they have?`（彼らは何を持っていますか。） | `They have pens.`（彼らはペンを持っています。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I had a pen.`（私はペンを持っていました。） | `What did I have?`（私は何を持っていましたか。） | `You had a pen.`（あなたはペンを持っていました。） |
| 1人称複数 | `We had pens.`（私たちはペンを持っていました。） | `What did we have?`（私たちは何を持っていましたか。） | `You had pens.`（あなたたちはペンを持っていました。） |
| 2人称単数 | `You had a pen.`（あなたはペンを持っていました。） | `What did you have?`（あなたは何を持っていましたか。） | `I had a pen.`（私はペンを持っていました。） |
| 2人称複数 | `You two had pens.`（あなたたち2人はペンを持っていました。） | `What did you two have?`（あなたたち2人は何を持っていましたか。） | `We had pens.`（私たちはペンを持っていました。） |
| 3人称単数 | `He had a pen.`（彼はペンを持っていました。） | `What did he have?`（彼は何を持っていましたか。） | `He had a pen.`（彼はペンを持っていました。） |
| 3人称複数 | `They had pens.`（彼らはペンを持っていました。） | `What did they have?`（彼らは何を持っていましたか。） | `They had pens.`（彼らはペンを持っていました。） |

`what`がCのポジションを尋ね、正体・職業などを問う場合です。

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I am a teacher.`（私は先生です。） | `What am I?`（私は何者ですか。） | `You are a teacher.`（あなたは先生です。） |
| 1人称複数 | `We are teachers.`（私たちは先生です。） | `What are we?`（私たちは何者ですか。） | `You are teachers.`（あなたたちは先生です。） |
| 2人称単数 | `You are a teacher.`（あなたは先生です。） | `What are you?`（あなたは何者ですか。） | `I am a teacher.`（私は先生です。） |
| 2人称複数 | `You two are teachers.`（あなたたち2人は先生です。） | `What are you two?`（あなたたち2人は何者ですか。） | `We are teachers.`（私たちは先生です。） |
| 3人称単数 | `He is a teacher.`（彼は先生です。） | `What is he?`（彼は何者ですか。） | `He is a teacher.`（彼は先生です。） |
| 3人称複数 | `They are teachers.`（彼らは先生です。） | `What are they?`（彼らは何者ですか。） | `They are teachers.`（彼らは先生です。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I was a student.`（私は学生でした。） | `What was I?`（私は何者でしたか。） | `You were a student.`（あなたは学生でした。） |
| 1人称複数 | `We were students.`（私たちは学生でした。） | `What were we?`（私たちは何者でしたか。） | `You were students.`（あなたたちは学生でした。） |
| 2人称単数 | `You were a student.`（あなたは学生でした。） | `What were you?`（あなたは何者でしたか。） | `I was a student.`（私は学生でした。） |
| 2人称複数 | `You two were students.`（あなたたち2人は学生でした。） | `What were you two?`（あなたたち2人は何者でしたか。） | `We were students.`（私たちは学生でした。） |
| 3人称単数 | `He was a student.`（彼は学生でした。） | `What was he?`（彼は何者でしたか。） | `He was a student.`（彼は学生でした。） |
| 3人称複数 | `They were students.`（彼らは学生でした。） | `What were they?`（彼らは何者でしたか。） | `They were students.`（彼らは学生でした。） |

| 時制 | 疑問文 |
|---|---|
| 現在形 | `What happens next?`（次に何が起きますか。） |
| 過去形 | `What happened?`（何が起きましたか。） |

##### `who`

`who`がCのポジションを尋ね、正体を問う場合です。

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I am Ken.`（私はケンです。） | `Who am I?`（私は誰ですか。） | `You are Ken.`（あなたはケンです。） |
| 1人称複数 | `We are the Suzukis.`（私たちは鈴木家の人たちです。） | `Who are we?`（私たちは誰ですか。） | `You are the Suzukis.`（あなたたちは鈴木家の人たちです。） |
| 2人称単数 | `You are Ken.`（あなたはケンです。） | `Who are you?`（あなたは誰ですか。） | `I am Ken.`（私はケンです。） |
| 2人称複数 | `You two are the Suzukis.`（あなたたち2人は鈴木家の人たちです。） | `Who are you two?`（あなたたち2人は誰ですか。） | `We are the Suzukis.`（私たちは鈴木家の人たちです。） |
| 3人称単数 | `He is Ken.`（彼はケンです。） | `Who is he?`（彼は誰ですか。） | `He is Ken.`（彼はケンです。） |
| 3人称複数 | `They are the Suzukis.`（彼らは鈴木家の人たちです。） | `Who are they?`（彼らは誰ですか。） | `They are the Suzukis.`（彼らは鈴木家の人たちです。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I was the winner.`（私が優勝者でした。） | `Who was I?`（私は誰でしたか。） | `You were the winner.`（あなたが優勝者でした。） |
| 1人称複数 | `We were the winners.`（私たちが優勝者でした。） | `Who were we?`（私たちは誰でしたか。） | `You were the winners.`（あなたたちが優勝者でした。） |
| 2人称単数 | `You were the winner.`（あなたが優勝者でした。） | `Who were you?`（あなたは誰でしたか。） | `I was the winner.`（私が優勝者でした。） |
| 2人称複数 | `You two were the winners.`（あなたたち2人が優勝者でした。） | `Who were you two?`（あなたたち2人は誰でしたか。） | `We were the winners.`（私たちが優勝者でした。） |
| 3人称単数 | `He was the winner.`（彼が優勝者でした。） | `Who was he?`（彼は誰でしたか。） | `He was the winner.`（彼が優勝者でした。） |
| 3人称複数 | `They were the winners.`（彼らが優勝者でした。） | `Who were they?`（彼らは誰でしたか。） | `They were the winners.`（彼らが優勝者でした。） |

`who`がOのポジションを尋ねる場合です。

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I know Ken.`（私はケンを知っています。） | `Who do I know?`（私は誰を知っていますか。） | `You know Ken.`（あなたはケンを知っています。） |
| 1人称複数 | `We know Ken.`（私たちはケンを知っています。） | `Who do we know?`（私たちは誰を知っていますか。） | `You know Ken.`（あなたたちはケンを知っています。） |
| 2人称単数 | `You know Ken.`（あなたはケンを知っています。） | `Who do you know?`（あなたは誰を知っていますか。） | `I know Ken.`（私はケンを知っています。） |
| 2人称複数 | `You two know Ken.`（あなたたち2人はケンを知っています。） | `Who do you two know?`（あなたたち2人は誰を知っていますか。） | `We know Ken.`（私たちはケンを知っています。） |
| 3人称単数 | `He knows Ken.`（彼はケンを知っています。） | `Who does he know?`（彼は誰を知っていますか。） | `He knows Ken.`（彼はケンを知っています。） |
| 3人称複数 | `They know Ken.`（彼らはケンを知っています。） | `Who do they know?`（彼らは誰を知っていますか。） | `They know Ken.`（彼らはケンを知っています。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I knew Ken.`（私はケンを知っていました。） | `Who did I know?`（私は誰を知っていましたか。） | `You knew Ken.`（あなたはケンを知っていました。） |
| 1人称複数 | `We knew Ken.`（私たちはケンを知っていました。） | `Who did we know?`（私たちは誰を知っていましたか。） | `You knew Ken.`（あなたたちはケンを知っていました。） |
| 2人称単数 | `You knew Ken.`（あなたはケンを知っていました。） | `Who did you know?`（あなたは誰を知っていましたか。） | `I knew Ken.`（私はケンを知っていました。） |
| 2人称複数 | `You two knew Ken.`（あなたたち2人はケンを知っていました。） | `Who did you two know?`（あなたたち2人は誰を知っていましたか。） | `We knew Ken.`（私たちはケンを知っていました。） |
| 3人称単数 | `He knew Ken.`（彼はケンを知っていました。） | `Who did he know?`（彼は誰を知っていましたか。） | `He knew Ken.`（彼はケンを知っていました。） |
| 3人称複数 | `They knew Ken.`（彼らはケンを知っていました。） | `Who did they know?`（彼らは誰を知っていましたか。） | `They knew Ken.`（彼らはケンを知っていました。） |

| 時制 | 疑問文 |
|---|---|
| 現在形 | `Who plays tennis?`（誰がテニスをしますか。） |
| 過去形 | `Who played tennis?`（誰がテニスをしましたか。） |

##### `where`

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I am in the park.`（私は公園にいます。） | `Where am I?`（私はどこにいますか。） | `You are in the park.`（あなたは公園にいます。） |
| 1人称複数 | `We are in the park.`（私たちは公園にいます。） | `Where are we?`（私たちはどこにいますか。） | `You are in the park.`（あなたたちは公園にいます。） |
| 2人称単数 | `You are in the park.`（あなたは公園にいます。） | `Where are you?`（あなたはどこにいますか。） | `I am in the park.`（私は公園にいます。） |
| 2人称複数 | `You two are in the park.`（あなたたち2人は公園にいます。） | `Where are you two?`（あなたたち2人はどこにいますか。） | `We are in the park.`（私たちは公園にいます。） |
| 3人称単数 | `He is in the park.`（彼は公園にいます。） | `Where is he?`（彼はどこにいますか。） | `He is in the park.`（彼は公園にいます。） |
| 3人称複数 | `They are in the park.`（彼らは公園にいます。） | `Where are they?`（彼らはどこにいますか。） | `They are in the park.`（彼らは公園にいます。） |

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I live in Tokyo.`（私は東京に住んでいます。） | `Where do I live?`（私はどこに住んでいますか。） | `You live in Tokyo.`（あなたは東京に住んでいます。） |
| 1人称複数 | `We live in Tokyo.`（私たちは東京に住んでいます。） | `Where do we live?`（私たちはどこに住んでいますか。） | `You live in Tokyo.`（あなたたちは東京に住んでいます。） |
| 2人称単数 | `You live in Tokyo.`（あなたは東京に住んでいます。） | `Where do you live?`（あなたはどこに住んでいますか。） | `I live in Tokyo.`（私は東京に住んでいます。） |
| 2人称複数 | `You two live in Tokyo.`（あなたたち2人は東京に住んでいます。） | `Where do you two live?`（あなたたち2人はどこに住んでいますか。） | `We live in Tokyo.`（私たちは東京に住んでいます。） |
| 3人称単数 | `He lives in Tokyo.`（彼は東京に住んでいます。） | `Where does he live?`（彼はどこに住んでいますか。） | `He lives in Tokyo.`（彼は東京に住んでいます。） |
| 3人称複数 | `They live in Tokyo.`（彼らは東京に住んでいます。） | `Where do they live?`（彼らはどこに住んでいますか。） | `They live in Tokyo.`（彼らは東京に住んでいます。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I was in the library.`（私は図書館にいました。） | `Where was I?`（私はどこにいましたか。） | `You were in the library.`（あなたは図書館にいました。） |
| 1人称複数 | `We were in the library.`（私たちは図書館にいました。） | `Where were we?`（私たちはどこにいましたか。） | `You were in the library.`（あなたたちは図書館にいました。） |
| 2人称単数 | `You were in the library.`（あなたは図書館にいました。） | `Where were you?`（あなたはどこにいましたか。） | `I was in the library.`（私は図書館にいました。） |
| 2人称複数 | `You two were in the library.`（あなたたち2人は図書館にいました。） | `Where were you two?`（あなたたち2人はどこにいましたか。） | `We were in the library.`（私たちは図書館にいました。） |
| 3人称単数 | `He was in the library.`（彼は図書館にいました。） | `Where was he?`（彼はどこにいましたか。） | `He was in the library.`（彼は図書館にいました。） |
| 3人称複数 | `They were in the library.`（彼らは図書館にいました。） | `Where were they?`（彼らはどこにいましたか。） | `They were in the library.`（彼らは図書館にいました。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I lived in Osaka.`（私は大阪に住んでいました。） | `Where did I live?`（私はどこに住んでいましたか。） | `You lived in Osaka.`（あなたは大阪に住んでいました。） |
| 1人称複数 | `We lived in Osaka.`（私たちは大阪に住んでいました。） | `Where did we live?`（私たちはどこに住んでいましたか。） | `You lived in Osaka.`（あなたたちは大阪に住んでいました。） |
| 2人称単数 | `You lived in Osaka.`（あなたは大阪に住んでいました。） | `Where did you live?`（あなたはどこに住んでいましたか。） | `I lived in Osaka.`（私は大阪に住んでいました。） |
| 2人称複数 | `You two lived in Osaka.`（あなたたち2人は大阪に住んでいました。） | `Where did you two live?`（あなたたち2人はどこに住んでいましたか。） | `We lived in Osaka.`（私たちは大阪に住んでいました。） |
| 3人称単数 | `He lived in Osaka.`（彼は大阪に住んでいました。） | `Where did he live?`（彼はどこに住んでいましたか。） | `He lived in Osaka.`（彼は大阪に住んでいました。） |
| 3人称複数 | `They lived in Osaka.`（彼らは大阪に住んでいました。） | `Where did they live?`（彼らはどこに住んでいましたか。） | `They lived in Osaka.`（彼らは大阪に住んでいました。） |

##### `when`

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `My birthday is May 3.`（私の誕生日は5月3日です。） | `When is my birthday?`（私の誕生日はいつですか。） | `It is May 3.`（5月3日です。） |
| 1人称複数 | `Our sports day is October 10.`（私たちの体育祭は10月10日です。） | `When is our sports day?`（私たちの体育祭はいつですか。） | `It is October 10.`（10月10日です。） |
| 2人称単数 | `Your birthday is May 3.`（あなたの誕生日は5月3日です。） | `When is your birthday?`（あなたの誕生日はいつですか。） | `It is May 3.`（5月3日です。） |
| 2人称複数 | `Your concert is October 10.`（あなたたち2人のコンサートは10月10日です。） | `When is your concert?`（あなたたち2人のコンサートはいつですか。） | `It is October 10.`（10月10日です。） |
| 3人称単数 | `His birthday is May 3.`（彼の誕生日は5月3日です。） | `When is his birthday?`（彼の誕生日はいつですか。） | `It is May 3.`（5月3日です。） |
| 3人称複数 | `Their sports day is October 10.`（彼らの体育祭は10月10日です。） | `When is their sports day?`（彼らの体育祭はいつですか。） | `It is October 10.`（10月10日です。） |

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I play tennis on Sunday.`（私は日曜日にテニスをします。） | `When do I play tennis?`（私はいつテニスをしますか。） | `You play tennis on Sunday.`（あなたは日曜日にテニスをします。） |
| 1人称複数 | `We play tennis on Sunday.`（私たちは日曜日にテニスをします。） | `When do we play tennis?`（私たちはいつテニスをしますか。） | `You play tennis on Sunday.`（あなたたちは日曜日にテニスをします。） |
| 2人称単数 | `You play tennis on Sunday.`（あなたは日曜日にテニスをします。） | `When do you play tennis?`（あなたはいつテニスをしますか。） | `I play tennis on Sunday.`（私は日曜日にテニスをします。） |
| 2人称複数 | `You two play tennis on Sunday.`（あなたたち2人は日曜日にテニスをします。） | `When do you two play tennis?`（あなたたち2人はいつテニスをしますか。） | `We play tennis on Sunday.`（私たちは日曜日にテニスをします。） |
| 3人称単数 | `He plays tennis on Sunday.`（彼は日曜日にテニスをします。） | `When does he play tennis?`（彼はいつテニスをしますか。） | `He plays tennis on Sunday.`（彼は日曜日にテニスをします。） |
| 3人称複数 | `They play tennis on Sunday.`（彼らは日曜日にテニスをします。） | `When do they play tennis?`（彼らはいつテニスをしますか。） | `They play tennis on Sunday.`（彼らは日曜日にテニスをします。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `My test was last Friday.`（私のテストは先週の金曜日でした。） | `When was my test?`（私のテストはいつでしたか。） | `It was last Friday.`（先週の金曜日でした。） |
| 1人称複数 | `Our trip was last summer.`（私たちの旅行は去年の夏でした。） | `When was our trip?`（私たちの旅行はいつでしたか。） | `It was last summer.`（去年の夏でした。） |
| 2人称単数 | `Your birthday was last month.`（あなたの誕生日は先月でした。） | `When was your birthday?`（あなたの誕生日はいつでしたか。） | `It was last month.`（先月でした。） |
| 2人称複数 | `Your concert was last Friday.`（あなたたち2人のコンサートは先週の金曜日でした。） | `When was your concert?`（あなたたち2人のコンサートはいつでしたか。） | `It was last Friday.`（先週の金曜日でした。） |
| 3人称単数 | `His birthday was last month.`（彼の誕生日は先月でした。） | `When was his birthday?`（彼の誕生日はいつでしたか。） | `It was last month.`（先月でした。） |
| 3人称複数 | `Their trip was last summer.`（彼らの旅行は去年の夏でした。） | `When was their trip?`（彼らの旅行はいつでしたか。） | `It was last summer.`（去年の夏でした。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I played tennis yesterday.`（私は昨日テニスをしました。） | `When did I play tennis?`（私はいつテニスをしましたか。） | `You played tennis yesterday.`（あなたは昨日テニスをしました。） |
| 1人称複数 | `We played tennis yesterday.`（私たちは昨日テニスをしました。） | `When did we play tennis?`（私たちはいつテニスをしましたか。） | `You played tennis yesterday.`（あなたたちは昨日テニスをしました。） |
| 2人称単数 | `You played tennis yesterday.`（あなたは昨日テニスをしました。） | `When did you play tennis?`（あなたはいつテニスをしましたか。） | `I played tennis yesterday.`（私は昨日テニスをしました。） |
| 2人称複数 | `You two played tennis yesterday.`（あなたたち2人は昨日テニスをしました。） | `When did you two play tennis?`（あなたたち2人はいつテニスをしましたか。） | `We played tennis yesterday.`（私たちは昨日テニスをしました。） |
| 3人称単数 | `He played tennis yesterday.`（彼は昨日テニスをしました。） | `When did he play tennis?`（彼はいつテニスをしましたか。） | `He played tennis yesterday.`（彼は昨日テニスをしました。） |
| 3人称複数 | `They played tennis yesterday.`（彼らは昨日テニスをしました。） | `When did they play tennis?`（彼らはいつテニスをしましたか。） | `They played tennis yesterday.`（彼らは昨日テニスをしました。） |

##### `why`

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I am tired.`（私は疲れています。） | `Why am I tired?`（私はなぜ疲れているのですか。） | `You worked too much.`（あなたは働きすぎました。） |
| 1人称複数 | `We are tired.`（私たちは疲れています。） | `Why are we tired?`（私たちはなぜ疲れているのですか。） | `You worked too much.`（あなたたちは働きすぎました。） |
| 2人称単数 | `You are tired.`（あなたは疲れています。） | `Why are you tired?`（あなたはなぜ疲れているのですか。） | `I worked too much.`（私は働きすぎました。） |
| 2人称複数 | `You two are tired.`（あなたたち2人は疲れています。） | `Why are you two tired?`（あなたたち2人はなぜ疲れているのですか。） | `We worked too much.`（私たちは働きすぎました。） |
| 3人称単数 | `He is tired.`（彼は疲れています。） | `Why is he tired?`（彼はなぜ疲れているのですか。） | `He worked too much.`（彼は働きすぎました。） |
| 3人称複数 | `They are tired.`（彼らは疲れています。） | `Why are they tired?`（彼らはなぜ疲れているのですか。） | `They worked too much.`（彼らは働きすぎました。） |

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I like it.`（私はそれが好きです。） | `Why do I like it?`（私はなぜそれが好きなのですか。） | `You like its color.`（あなたはその色が好きなのです。） |
| 1人称複数 | `We like it.`（私たちはそれが好きです。） | `Why do we like it?`（私たちはなぜそれが好きなのですか。） | `You like its color.`（あなたたちはその色が好きなのです。） |
| 2人称単数 | `You like it.`（あなたはそれが好きです。） | `Why do you like it?`（あなたはなぜそれが好きなのですか。） | `I like its color.`（私はその色が好きなのです。） |
| 2人称複数 | `You two like it.`（あなたたち2人はそれが好きです。） | `Why do you two like it?`（あなたたち2人はなぜそれが好きなのですか。） | `We like its color.`（私たちはその色が好きなのです。） |
| 3人称単数 | `He likes it.`（彼はそれが好きです。） | `Why does he like it?`（彼はなぜそれが好きなのですか。） | `He likes its color.`（彼はその色が好きなのです。） |
| 3人称複数 | `They like it.`（彼らはそれが好きです。） | `Why do they like it?`（彼らはなぜそれが好きなのですか。） | `They like its color.`（彼らはその色が好きなのです。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I was tired.`（私は疲れていました。） | `Why was I tired?`（私はなぜ疲れていたのですか。） | `You worked too much.`（あなたは働きすぎました。） |
| 1人称複数 | `We were tired.`（私たちは疲れていました。） | `Why were we tired?`（私たちはなぜ疲れていたのですか。） | `You worked too much.`（あなたたちは働きすぎました。） |
| 2人称単数 | `You were tired.`（あなたは疲れていました。） | `Why were you tired?`（あなたはなぜ疲れていたのですか。） | `I worked too much.`（私は働きすぎました。） |
| 2人称複数 | `You two were tired.`（あなたたち2人は疲れていました。） | `Why were you two tired?`（あなたたち2人はなぜ疲れていたのですか。） | `We worked too much.`（私たちは働きすぎました。） |
| 3人称単数 | `He was tired.`（彼は疲れていました。） | `Why was he tired?`（彼はなぜ疲れていたのですか。） | `He worked too much.`（彼は働きすぎました。） |
| 3人称複数 | `They were tired.`（彼らは疲れていました。） | `Why were they tired?`（彼らはなぜ疲れていたのですか。） | `They worked too much.`（彼らは働きすぎました。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I liked it.`（私はそれが好きでした。） | `Why did I like it?`（私はなぜそれが好きだったのですか。） | `You liked its color.`（あなたはその色が好きだったのです。） |
| 1人称複数 | `We liked it.`（私たちはそれが好きでした。） | `Why did we like it?`（私たちはなぜそれが好きだったのですか。） | `You liked its color.`（あなたたちはその色が好きだったのです。） |
| 2人称単数 | `You liked it.`（あなたはそれが好きでした。） | `Why did you like it?`（あなたはなぜそれが好きだったのですか。） | `I liked its color.`（私はその色が好きだったのです。） |
| 2人称複数 | `You two liked it.`（あなたたち2人はそれが好きでした。） | `Why did you two like it?`（あなたたち2人はなぜそれが好きだったのですか。） | `We liked its color.`（私たちはその色が好きだったのです。） |
| 3人称単数 | `He liked it.`（彼はそれが好きでした。） | `Why did he like it?`（彼はなぜそれが好きだったのですか。） | `He liked its color.`（彼はその色が好きだったのです。） |
| 3人称複数 | `They liked it.`（彼らはそれが好きでした。） | `Why did they like it?`（彼らはなぜそれが好きだったのですか。） | `They liked its color.`（彼らはその色が好きだったのです。） |

##### `how`

現在形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I am great.`（私は調子がいいです。） | `How am I?`（私は調子はどうですか。） | `You are great.`（あなたは調子がいいです。） |
| 1人称複数 | `We are great.`（私たちは調子がいいです。） | `How are we?`（私たちは調子はどうですか。） | `You are great.`（あなたたちは調子がいいです。） |
| 2人称単数 | `You are great.`（あなたは調子がいいです。） | `How are you?`（あなたは調子はどうですか。） | `I am great.`（私は調子がいいです。） |
| 2人称複数 | `You two are great.`（あなたたち2人は調子がいいです。） | `How are you two?`（あなたたち2人は調子はどうですか。） | `We are great.`（私たちは調子がいいです。） |
| 3人称単数 | `He is great.`（彼は調子がいいです。） | `How is he?`（彼は調子はどうですか。） | `He is great.`（彼は調子がいいです。） |
| 3人称複数 | `They are great.`（彼らは調子がいいです。） | `How are they?`（彼らは調子はどうですか。） | `They are great.`（彼らは調子がいいです。） |

現在形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I go to school by bike.`（私は自転車で学校へ行きます。） | `How do I go to school?`（私はどうやって学校へ行きますか。） | `You go to school by bike.`（あなたは自転車で学校へ行きます。） |
| 1人称複数 | `We go to school by bike.`（私たちは自転車で学校へ行きます。） | `How do we go to school?`（私たちはどうやって学校へ行きますか。） | `You go to school by bike.`（あなたたちは自転車で学校へ行きます。） |
| 2人称単数 | `You go to school by bike.`（あなたは自転車で学校へ行きます。） | `How do you go to school?`（あなたはどうやって学校へ行きますか。） | `I go to school by bike.`（私は自転車で学校へ行きます。） |
| 2人称複数 | `You two go to school by bike.`（あなたたち2人は自転車で学校へ行きます。） | `How do you two go to school?`（あなたたち2人はどうやって学校へ行きますか。） | `We go to school by bike.`（私たちは自転車で学校へ行きます。） |
| 3人称単数 | `He goes to school by bike.`（彼は自転車で学校へ行きます。） | `How does he go to school?`（彼はどうやって学校へ行きますか。） | `He goes to school by bike.`（彼は自転車で学校へ行きます。） |
| 3人称複数 | `They go to school by bike.`（彼らは自転車で学校へ行きます。） | `How do they go to school?`（彼らはどうやって学校へ行きますか。） | `They go to school by bike.`（彼らは自転車で学校へ行きます。） |

過去形・be動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I was great.`（私は素晴らしかったです。） | `How was I?`（私はどうでしたか。） | `You were great.`（あなたは素晴らしかったです。） |
| 1人称複数 | `We were great.`（私たちは素晴らしかったです。） | `How were we?`（私たちはどうでしたか。） | `You were great.`（あなたたちは素晴らしかったです。） |
| 2人称単数 | `You were great.`（あなたは素晴らしかったです。） | `How were you?`（あなたはどうでしたか。） | `I was great.`（私は素晴らしかったです。） |
| 2人称複数 | `You two were great.`（あなたたち2人は素晴らしかったです。） | `How were you two?`（あなたたち2人はどうでしたか。） | `We were great.`（私たちは素晴らしかったです。） |
| 3人称単数 | `He was great.`（彼は素晴らしかったです。） | `How was he?`（彼はどうでしたか。） | `He was great.`（彼は素晴らしかったです。） |
| 3人称複数 | `They were great.`（彼らは素晴らしかったです。） | `How were they?`（彼らはどうでしたか。） | `They were great.`（彼らは素晴らしかったです。） |

過去形・一般動詞:

| 人称 | 平叙文 | 疑問文 | 応答例 |
|---|---|---|---|
| 1人称単数 | `I went to school by bike.`（私は自転車で学校へ行きました。） | `How did I go to school?`（私はどうやって学校へ行きましたか。） | `You went to school by bike.`（あなたは自転車で学校へ行きました。） |
| 1人称複数 | `We went to school by bike.`（私たちは自転車で学校へ行きました。） | `How did we go to school?`（私たちはどうやって学校へ行きましたか。） | `You went to school by bike.`（あなたたちは自転車で学校へ行きました。） |
| 2人称単数 | `You went to school by bike.`（あなたは自転車で学校へ行きました。） | `How did you go to school?`（あなたはどうやって学校へ行きましたか。） | `I went to school by bike.`（私は自転車で学校へ行きました。） |
| 2人称複数 | `You two went to school by bike.`（あなたたち2人は自転車で学校へ行きました。） | `How did you two go to school?`（あなたたち2人はどうやって学校へ行きましたか。） | `We went to school by bike.`（私たちは自転車で学校へ行きました。） |
| 3人称単数 | `He went to school by bike.`（彼は自転車で学校へ行きました。） | `How did he go to school?`（彼はどうやって学校へ行きましたか。） | `He went to school by bike.`（彼は自転車で学校へ行きました。） |
| 3人称複数 | `They went to school by bike.`（彼らは自転車で学校へ行きました。） | `How did they go to school?`（彼らはどうやって学校へ行きましたか。） | `They went to school by bike.`（彼らは自転車で学校へ行きました。） |

| パターン | 例文 |
|---|---|
| `how many`＋可算名詞 | `How many books do you have?`（あなたは本を何冊持っていますか。） |
| `how much`＋不可算名詞 | `How much water do you need?`（あなたはどのくらいの水が必要ですか。） |


### 5.4 命令文（Imperative Sentence／インパラティブ・センテンス）

定義: 相手に対する直接的な指示・依頼を表す文です。主語（通常は`You`）のスロットを完全に削除し、動詞の原形から文を始めます。

| 平叙文 | 命令文 |
|---|---|
| `You open the door.`（あなたはドアを開けます。） | `Open the door.`（ドアを開けてください。） |
| `You are quiet.`（あなたは静かです。） | `Be quiet.`（静かにしてください。） |

`Be quiet.`のように、be動詞の命令形も例外なく原形`Be`にキャストされます。

**否定命令**: 文頭に`Don't`を配置し、動詞は原形のまま維持します。

| 肯定の命令文 | 否定の命令文 |
|---|---|
| `Open the door.`（ドアを開けてください。） | `Don't open the door.`（ドアを開けないでください。） |
| `Be late.`（遅れなさい。） | `Don't be late.`（遅れないでください。） |

### 5.5 勧誘構文

定義: 話者を含む集団に対して、共同の行動を提案する構文です。`Let's + 動詞の原形`という形を取ります。

| 提案 | 意味 |
|---|---|
| `Let's play tennis.` | テニスをしましょう。 |
| `Let's go home.` | 家に帰りましょう。 |

応答は、`Yes, let's.`（はい、そうしましょう。）／`No, let's not.`（いいえ、やめておきましょう。）のペアで処理されます。
