---
name: s1000d-translate
description: S1000D のデータモジュール（DM）の翻訳。writer の extract_segments で人が読む文（題名・段落・手順・警告・表のセル・図の題）を {1} {2} のプレースホルダー付きで取り出し、LLM が訳し、xcomet-mcp があれば訳文を採点し、低得点の文は DeepL の訳と比べて採用を決め、apply_segments で同じ DMC・言語だけ違う DM に差し戻す。差し戻せなかった文（unapplied）と skeleton-mismatch を扱い、Translation Report を返す。ユーザーが「この DM を英語にして」「CSDB の日本語 DM を en-US 版にして」「DM を翻訳して xcomet で採点して」「用語集に沿って DM を訳して」「手順 DM の多言語版を作って」などに言及したら、単発のツール呼び出しで済ませず必ずこの Skill を使う。DM のレビューは s1000d-review、DM の作成は s1000d-publish、体験型マニュアルからの変換は experience-to-s1000d、一般の文書や PDF の翻訳には使わない。
---

# s1000d-translate — DM の翻訳（同じ DMC、言語だけ違う DM）

DM を別の言語に訳し、同じ DMC で `language` だけが違う DM を作る Skill。
翻訳するのは LLM で、writer は文を取り出して戻すだけ。XML は一切書かない。

## 原則（4 つの Skill 共通）

1. **XML を書かない。** XML は writer が組み立てる。訳すのは文（`text`）だけで、タグも属性値も触らない。
2. **判定はサーバーが下し、Skill は説明する。** XSD・BREX・参照の判定は `apply_segments` の応答（`verification`）をそのまま根拠にする。訳の採点は xcomet の得点をそのまま写し、LLM が点数を付け直さない。
3. **候補の外の値を使わない。** `apply_segments` の応答に残った `fixes[]` は、候補の中から選ぶ。`confidence: none` のときと、`valueForm` が `range` / `pattern` のときは利用者に聞く。この Skill は `apply_fixes` を呼ばず、案を示すところまでにする。
4. **書き込む前に確かめる。** `write: true` は、利用者が訳先の言語・書き込み先・ファイル名を確認してからにする。
5. **検証状態を必ず報告に書く。** `schema-not-found` と `not-run` を「合格」と書かない。S1000D への準拠は判定しない。
6. **前提の MCP が無いときは止まる。** 必須の MCP が無ければ、その旨と接続の方法を伝えて止まる。任意の MCP が無いときは、報告の該当項目に「未実施（ツール未接続）」と書く。

## 前提 MCP

| MCP | 必須/任意 | 役割 | 最低版 |
|---|---|---|---|
| s1000d-writer-mcp | **必須** | `extract_segments`（文の取り出し）、`apply_segments`（差し戻しと検証） | 0.1.1 |
| xcomet-mcp-server | 任意 | `xcomet_batch_evaluate`（訳文の採点）、`xcomet_detect_errors`（誤りの箇所） | 0.7.0 |
| DeepL の MCP | 任意 | `translate-text`（比較用の訳）、用語集（`list-glossaries`）。用語集の作成は `deepl-glossary-translation` Skill | — |
| s1000d-reader-mcp | 任意 | `read_data_module`（機密区分の確認、訳した DM を読んで見せる） | 0.7.1 |

writer が無いときは、止まって次を伝える。

- `/plugin install s1000d-writer-mcp@shuji-bonji`
- 設定ファイル `~/.config/s1000d-stack/config.json` の `specDir`（利用者が入手した S1000D の配布物）と `csdbDirs`（プロジェクトの CSDB）。CSDB の外のファイルを読ませるなら `inputDirs`（入力の置き場所。読むだけ）も書く。環境変数（`S1000D_CSDB_DIR`・`S1000D_INPUT_DIRS`）が MCP に渡らない環境では、こちらに書く。書いたら MCP を起動し直す
- CSDB と入力の置き場所は起動時の設定だけで決まる。ツールの引数で `csdbDirs` は渡せない（reader 0.26.0・verify 0.20.0・brex 0.15.0・writer 0.21.0 以降。渡すと `argument-removed`）。`path` は、絶対パスか、入力の置き場所・CSDB を基準にした相対パスで渡す。どちらの外も `outside-locations` で断られる。設定の外のファイルを読ませるための別の道は探さず、利用者に設定を頼む

任意の xcomet は `/plugin install xcomet-mcp@shuji-bonji`（npm のパッケージ名は `xcomet-mcp-server`）で入る。無ければ採点は「未実施（ツール未接続）」と報告に書く。

## 全体の流れ

```mermaid
flowchart LR
  A["Phase 0<br/>確認"] --> B["Phase 1<br/>extract_segments"]
  B --> C["Phase 2<br/>LLM が訳す"]
  C --> D["Phase 3<br/>DeepL の訳（任意）"]
  D --> E["Phase 4<br/>xcomet で採点（任意）"]
  E --> F["Phase 5<br/>apply_segments<br/>write: false"]
  F -->|unapplied| C
  F -->|skeleton-mismatch| B
  F --> G["Phase 6<br/>write: true"]
  G --> H["Phase 7<br/>Translation Report"]
```

## 手順

### Phase 0 — 対象・訳先・材料を確かめる

利用者に次を確かめる。分かっていることは聞き直さない。

- 対象の DM: DMC かファイルのパス。DM のフォルダーなら 1 件ずつ Phase 1〜6 を回す
- **訳先の言語**: `languageIsoCode` と `countryIsoCode`（例: `en` / `US`、`ja` / `JP`）。元の言語は `extract_segments` の `language` に出る
- 用語集と文体の決まり: `references/glossary.md` の形式。無ければ「用語集なし」で進める
- **CSDB の設定**（`S1000D_CSDB_DIR` か設定ファイルの `csdbDirs`）: 書き込み先（先頭のフォルダー）と参照の検証に要る。設定が無ければ `write: false` までで進め、設定を利用者に頼む。元の DM が入力の置き場所にあっても、訳した DM は CSDB に書く
- 同じ DMC の訳先言語の DM が既にあるか（`list_data_modules` を `filter` の `infoCode` などで絞り、各行の言語で確かめる。reader があるとき）。あれば上書きするかを聞く（`overwrite` は利用者が明示したときだけ）

### Phase 1 — 文を取り出す

1. **機密区分の確認**（reader があるとき）: `read_data_module` を `section: "outline"` で呼び、`securityClassification` を見る。値の意味は解釈しない。値を利用者に見せ、**本文を外部のサービス（DeepL など）に送ってよいか**を確かめる。「送らない」なら Phase 3 は行わない。reader が無いときは、利用者に同じ確認をする
2. `extract_segments`（`path` か `xml`）を呼ぶ。既定は全種類の文。`include` で種類を絞ると、絞った外の文は訳されず元の言語のまま残る。`maxSegments` で切った分も同じなので、全文を訳すときは付けない
3. 応答の読み方:
   - `skeletonHash`: 文を全部空にした XML のハッシュ。`include` や `maxSegments` に左右されない。**Phase 5 まで保存する**
   - `counts`: 種類ごとの件数
   - `segments[]`: `id`（安定した短い文字列）、`xpath`、`element`、`category`（title / para / step / admonition / table / caption）、`context`（訳の手がかり）、`text`、`placeholders[]`
   - `_notes`: 切れた件数など
4. 属性値・DMC・ICN・適用性の式・id は取り出されない。識別・状態部のデータ制限の文などは取り出されない文がある。訳されない文は元の言語のまま残るので、Phase 7 に書く

### Phase 2 — LLM が訳す

`segments[]` の 1 件につき、`id` と訳文 `text` の対を作る。規則:

1. **プレースホルダー `{1}` `{2}` を、訳文に元と同じ数だけ、1 回ずつ残す。** 番号を変えない。増やさない。減らさない。語順は訳先の言語に合わせて動かしてよい
2. **`{{` と `}}` は文字としての `{` `}`。** 訳文でも `{{` `}}` のまま書く。それ以外の波括弧は書かない
3. **`context` を手がかりにする。** `dmTitle/techName` は部品名、`step 3` は手順の 3 番目、`applic displayText` は適用性の表示文、警告の種類（warning / caution / note）は文の強さ。手順の文は命令形（日本語は文体を DM の中で揃える）
4. **1 つの `id` に 1 つの訳文。** 文を結合しない、分割しない、並べ替えない。`id` を足さない
5. 数値・単位・型番・部品の識別子は変えない。用語集があれば `references/glossary.md` のとおりに訳す
6. 訳せない・訳してはいけない文（固有名詞だけの題など）は、元の文をそのまま `text` に入れる（`applied` に数えられ、変わらない）。その `id` を Phase 7 の「そのまま」の欄に書く
7. 文脈が足りず意味が決まらない文は、推測で訳さず、利用者に聞く

### Phase 3 — DeepL の訳を取る（DeepL の MCP があり、Phase 1 で送ってよいとき）

1. 用語集を使うなら `list-glossaries` で言語対の合うものを選ぶ。`glossaryId` を渡すときは `sourceLangCode` が必須（省略すると自動検出になり、用語集が適用されない）
2. `translate-text`（`sourceLangCode`、`targetLangCode`、`glossaryId`、`context`）で、**Phase 2 と同じ文**を訳す。`context` には、保守手順の DM であること、`{1}` が相互参照の置き場所で変えてはいけないことを書く
3. 2026-10-28 の試行では、`text` に配列を渡すと、応答が 1 つの文字列に連結されて返り、文の境界が分からなくなった。**文ごとに 1 回ずつ呼ぶ**か、境界を確かめられる形で受ける
4. 返ってきた訳文のプレースホルダーを数える。DeepL が `{1}` を消す、動かす、全角にすることがある。合わない訳文は採用しない
5. DeepL は比較用。DeepL の訳を無条件に採用しない

### Phase 4 — xcomet で採点する（xcomet-mcp があるとき）

閾値と読み方は `references/scoring.md`。

1. `xcomet_batch_evaluate` に、`pairs: [{ source, translation }]`（`source` は元の `text`、`translation` は Phase 2 の訳文）、`source_lang`、`target_lang`（2 文字、例 `en` / `ja`）を渡す。1 回の上限は 500 対、1 文は 10000 文字まで
2. DeepL の訳も採点する（Phase 3 を行ったとき）。2 つの訳を同じ `source` で並べる
3. 応答の `results[]`（`index`、`score`、`error_count`、`has_critical_errors`、`errors[]`）を、文の `id` に対応させて表にする。`index` は `pairs` の位置
4. `scoring.md` の線で、各文を次の 3 つに分ける。
   - 合格: そのまま Phase 5 へ
   - 低得点: DeepL の訳と比べて採用を決める。差が小さいときは、`errors[]` の `text` と `severity` を見て、意味の誤りか、文体や箇条書きの書き方による減点かを判断し、理由を書く
   - critical あり（`has_critical_errors: true`）: 必ず訳を見直す。採用して先へ進める場合は、利用者に理由を伝えて確かめる
5. 採点は意味の対応を見る道具で、用語の一致は見ない。用語は `glossary.md` と照らして確かめる
6. xcomet が無いときは、報告の採点の欄に「未実施（ツール未接続）」と書く。LLM が点数を代わりに付けない

### Phase 5 — 差し戻す（`write: false`）

1. 差し戻す前に、各訳文の `{n}` の数が元と合うかを数えて確かめる
2. `apply_segments` を `path`（または `xml`）、`skeletonHash`、`segments: [{ id, text }]`、`language`（訳先）で呼ぶ。`issueInfo` を渡すと訳した DM の版を指定できる（省略すると元の版のまま）。`write` は省略（false）
3. 応答の読み方:

| 項目 | 意味 |
|---|---|
| `applied` | 訳文を適用した文の数（元の文と同じで変えなかった文を含む） |
| `unapplied[]` | 適用しなかった文。`id` と `reason`。元の文が残る |
| `fileName` | 言語だけ違う `DMC-….XML`（例 `…_JA-JP.XML`） |
| `verification` | 訳した DM の XSD・BREX・参照の検証状態 |
| `fixes[]` | 残った修正の案。訳に由来しないものが多い（参照の `no-csdb` など） |
| `error.code` | `skeleton-mismatch` など。応答が `xml` でなく `error` で返る |

4. **`unapplied[]` の扱い**（`reason` ごと）:
   - `placeholder-mismatch`: `{n}` が欠けた、重複した、番号が違う、`{` `}` の書き方が壊れた。該当の訳文を直して Phase 5 をやり直す
   - `unknown-id`: 取り出していない `id`。`id` の写し間違い。`segments[]` と照らして直す
   - `duplicate-id`: 同じ `id` を 2 回渡した。1 つにする
   - 直さずに先へ進むときは、元の言語のまま残ることを利用者に伝える
5. **`skeleton-mismatch`**: `error.expected` と `error.actual` が違う。取り出したあとに DM が変わった。**古い `skeletonHash` で再試行しない。** Phase 1 からやり直し、訳は `id` と元の `text` が同じ文だけ使い回す（元の `text` が変わった文は訳し直す）
6. `verification` を読む。`schema.state` が `invalid` なら訳文が原因でないかを `fixes[]` の `location` で確かめる。`schema-not-found` と `not-run` は未検証と書く
7. **`verification.schema.missingIssue` があるとき**（例: `{ "needed": "4.0", "found": ["7"] }`。writer 0.14.0 以降）は、DM の版（`needed`）の XSD が無く、XSD 検証を行っていない。writer は `write: true` でも書かない（`writeSkipped.reason` が `schema-issue-mismatch`。`allowInvalid: true` でも書かない）。**Phase 6 に進まず止め**、DM の版・見つかった XSD の版・足りない版を利用者に伝える。応答の `_notes` の先頭の文に、配布物を置くまでの操作がある。そのまま伝える: [S1000D Downloads](https://users.s1000d.org/) で `needed` の版の配布物を入手する → 「XML Schema Package」の zip を `S1000D_SPEC_DIR` の下に展開する（複数の版を並べて置ける） → verify の `list_schemas` で確かめる。配布物は、この Skill では入手しない（利用条件により再配布できない。入手するのは利用者）。利用者が置いたら `list_schemas` で確かめ、同じ引数で Phase 5 をやり直す（訳文はそのまま使える）。`schema.issueNotCompared` があるときは、版を比べられないまま検証したことを報告に書く
8. **`verification.brex.missingIssue` があるとき**（例: `{ "needed": "4.2", "found": ["7"] }`。writer 0.16.0 以降）は、DM か、連鎖の中の BREX が、DM と違う S1000D の版の既定 BREX を指していて、その既定 BREX には照合されていない（`brex.state` は `incomplete`）。訳す前の DM も同じ状態のはずなので、訳文が原因ではない。利用者に伝える。`brex.defaultBrexReached` が `false` のときは、連鎖が S1000D の既定 BREX に届いていない。どちらも「BREX は合格」と書かない。書き込みは止まらない
9. **`verification.brex.layerIssues[]`（writer 0.17.0 以降）を、報告の「照合した BREX」の欄にいつも書く。** 層ごとに、BREX の DMC（`brex`）と照合に使った発行番号（`used`。`004-00` の形。BREX のデータモジュール自身の版で、S1000D の Issue とは別のもの）を書く。`newerIssue`（照合した版より新しい版が CSDB にある）、`requestedNotFound`（`brexDmRef` が指した発行番号の BREX が無く、別の版で照合した）、`inWork`（作業中の版の BREX で照合した）は、`brex.state` に出ない（`passed` のままのことがある）。当てはまる層があれば必ず書く。訳す前の DM も同じ状態のはずなので、訳文が原因ではない。どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えを提案しない
10. **`brex.state` が `not-run` で、`verification.brex.noBrexDmRef` があるとき**（writer 0.18.0 以降）は、DM に `brexDmRef` が無く、BREX に照合していない。未検証と書く。`optional`・`not-in-schema` は、XSD が `brexDmRef` の省略を認めているか、置く場所が無い文書で、誤りではない

### Phase 6 — 書き込む

利用者に、訳先の言語、書き込み先（設定の CSDB の先頭のフォルダー）、`fileName`、未訳・`unapplied` の件数、`verification` を見せて確認してもらう。確認後に、同じ引数で `write: true` を付けて呼ぶ。

- 応答の `written`（書いたファイル）か `writeSkipped`（`no-csdb-dir`、`write-conflict`、`schema-invalid`、`schema-issue-mismatch`）を読む。書かなかったときは理由を伝えて止まる
- `write-conflict`（同じ名前のファイルがある）は、利用者が上書きを明示したときだけ `overwrite: true`
- `schema-invalid` は、利用者が明示したときだけ `allowInvalid: true`
- `schema-issue-mismatch` は、DM の版の XSD が無いとき。`allowInvalid: true` では書けない。Phase 5 の 7 に従う
- reader があれば、書いた DM を `read_data_module` の `section: "identAndStatus"`（または `all`）で読み、`language` と題名が訳先になっていることを利用者に見せる。**`section: "outline"` では訳先の言語も題名も出ない**（見出し・手順の番号・最初の文・大きさだけ）ので、確認には使わない。訳文の本文は `section: "content"` か `all` で読む
- **書いた直後の DM が見えること。** reader 0.7.1 以降は、サーバーを起動した後に writer が書いた DM も次の呼び出しから見える。それより古い版は、起動時に作った CSDB の索引を使い続けるので、書いた直後の DM が見つからないことがある（`dmc` で読むとき）。その場合は reader を起動し直してから読む

### Phase 7 — Translation Report

`references/report.md` の雛形で返す。

## 場面ごとの判断

| 場面 | 判断 |
|---|---|
| `applied` が取り出した文の数より少ない | `unapplied[]` の件数と合うか確かめる。合わなければ、渡した `segments` の件数と `id` を数え直す |
| `unapplied[]` が `placeholder-mismatch` | 元の `placeholders[]` と訳文の `{n}` を並べて数える。日本語の語順に合わせて `{1}` を動かすのは構わない。消す・増やすは不可 |
| xcomet が `{` を minor の誤りとして出す | プレースホルダーが合っていれば無視する（`references/scoring.md`） |
| 文が 500 を超える | `xcomet_batch_evaluate` を 500 対ずつに分ける。`index` は分けた単位の位置なので、`id` との対応を呼び出しごとに作る |
| 訳先の DM が既にある（`write-conflict`） | 上書きしてよいかを聞く。同じ DMC・言語の DM を訳し直すのか、版（`issueInfo`）を上げるのかも確かめる |
| 訳した DM の `verification.references` が `unresolved`（`no-csdb`） | CSDB が設定されていない。訳に由来する問題ではない。利用者に設定と MCP の起動し直しを頼み、`write: false` の呼び出しをやり直す |
| 利用者が DM 以外の文書（PDF、Markdown）の翻訳を頼む | この Skill の対象外。DM でないと伝える |
| 利用者が訳文の文体（です・ます／だ・である）を指定していない | 利用者に聞く。聞けなければ、元の DM の文体に近い側を選び、報告に書く |
| 機密区分が付いていて、利用者が DeepL への送信を認めない | Phase 3 を行わない。報告の DeepL の欄に「送信なし（利用者の判断）」と書く。採点は xcomet がローカルで動く構成なら行える（外部に送るかは利用者に確かめる） |

## 応答の例（読み方の確認用）

`extract_segments` の 1 件と、それに対する訳文の対（手順 DM の抜粋）。

```json
{ "id": "pr.mp.st1.p1", "context": "step 1",
  "text": "Remove the stem, refer to:{1}",
  "placeholders": [{ "index": 1, "element": "dmRef", "xml": "…" }] }
```

```json
{ "id": "pr.mp.st1.p1", "text": "ステムを取り外す。参照:{1}" }
```

`{1}` は 1 回だけ残っているので適用される。同じ DM で、`pr.mp.st2.p1` の訳文から `{1}` を落とすと、`apply_segments` は `unapplied: [{ "id": "pr.mp.st2.p1", "reason": "placeholder-mismatch" }]` を返し、その文は英語のまま残る。取り出していない `id` を渡すと `reason` は `unknown-id` になる。`applied` は適用できた文の数だけを数える。

## やらないこと

- 訳の採点の代行（xcomet が無いとき LLM が点数を付ける）
- 文の結合・分割・並べ替え、`id` の追加
- 取り出されない文（データ制限の文、属性値、コメント）を訳したと書くこと
- DeepL への送信の確認前の送信
- S1000D への準拠の判定
- DM の翻訳以外（一般の文書・PDF の翻訳）
