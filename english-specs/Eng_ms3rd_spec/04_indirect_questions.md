# 中学3年レベルの英語文法仕様書 - 5章 間接疑問文

（全体の構成は `00_overview.md` を参照）

## 5. 間接疑問文

定義: 疑問文を、そのまま別の文のOのポジションに組み込む構文です。組み込む際に、`ms1st_spec`（`04_control.md`の5.2節・5.3節）で定義した疑問文の制御（`Do`/`Does`/`Did`の挿入、be動詞の位置入れ替え）を解除し、「疑問詞＋S＋V」という、通常の語順に戻します。

### 5.1 組み立て方

* 元の疑問文: `Where does he live?`（彼はどこに住んでいますか。）
* 組み込み先の文: `I don't know 〜.`（私は〜を知りません。）
* 変換: 疑問文制御を解除し、`where he lives`（疑問詞＋S＋V、通常の語順）という、1つのかたまりに戻す。三単現の`-s`も、`does`から`lives`本体に戻る。
* 結果: `I don't know where he lives.`（私は彼がどこに住んでいるか知りません。）

| 疑問文（そのまま使う場合） | 間接疑問文（組み込む場合） |
|---|---|
| `Where does he live?` | `I don't know where he lives.` |
| `What is this?` | `Do you know what this is?`（あなたはこれが何か知っていますか。） |
| `Who is that?` | `I want to know who that is.`（私はあれが誰か知りたいです。） |

> **補足：なぜ語順が戻るのか**
>
> `Do`/`Does`/`Did`や、be動詞のSwappingは、`ms1st_spec`（`04_control.md`）で定義した通り、疑問文であることを示すための処理です。間接疑問文では、`I don't know 〜`という、文全体としては疑問文ではない（平叙文の）Oのポジションに、疑問詞から始まる情報のかたまりを埋め込んでいるだけです。文全体が疑問文でなくなった以上、内側の`where he lives`という部分に、疑問文特有のSwappingや`Do`/`Does`/`Did`を残しておく理由がなくなり、通常の語順に戻ります。
