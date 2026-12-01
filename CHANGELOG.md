# Changelog

このファイルは [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) の形式に従います。

## [0.1.4] - 2026-12-01

### 追加

- **既定 BREX に照合していないとき（`verification.brex.missingIssue`・`verification.brex.defaultBrexReached`）の扱い。** s1000d-writer-mcp 0.16.0・s1000d-verify-mcp 0.15.0・s1000d-reader-mcp 0.21.0 以降は、文書と違う S1000D の版の既定 BREX には照合せず、`brex.state` を `incomplete` にして `brex.missingIssue` を返します（[shuji-bonji/s1000d-stack#34](https://github.com/shuji-bonji/s1000d-stack/issues/34)）。連鎖が既定 BREX に届かないときは、`brex.defaultBrexReached` が `false` になります。Skill は、どちらの場合も「BREX は合格」と書かず、利用者に伝えます。`brexDmRef` は書き換えません。

## [0.1.3] - 2026-11-30

### 追加

- **文書の版の XSD が無いとき（`verification.schema.missingIssue`）の扱い。** s1000d-writer-mcp 0.14.0・s1000d-verify-mcp 0.13.0・s1000d-reader-mcp 0.19.0 以降は、文書の版と違う版の XSD しか無いときに、別の版の XSD では検証せず、`schema-not-found` と足りない版（例: `{ "needed": "4.0", "found": ["7"] }`）を返します（[shuji-bonji/s1000d-stack#33](https://github.com/shuji-bonji/s1000d-stack/issues/33)）。writer は `write: true` でも書きません（`writeSkipped.reason` が `schema-issue-mismatch`）。このとき作業を止め、文書の版・見つかった XSD の版・足りない版と、配布物を入手して `S1000D_SPEC_DIR` の下に置くまでの操作を利用者に伝えます。`allowInvalid` や別の版の指定で、通ったことにはしません。
- 報告の XSD の欄に、足りない版を書きます。`schema.issueNotCompared`（版を比べられないまま検証した）があるときも、そう書きます。

## [0.1.2] - 2026-11-24

### 変更

- 報告の「使用ツール」に、MCP ごとに応答の最後の `_server` から `<name> <version>（core <core>）` を書き写すことにしました。MCP の応答に `_server` が付く版（hub の DECISIONS の D-38、Issue [shuji-bonji/s1000d-stack#12](https://github.com/shuji-bonji/s1000d-stack/issues/12)）に合わせた変更です。`_server` の無い応答は「版の項目なし（D-38 より前の版）」と書きます。版の解釈と、npm の公開版との比較はしません。

## [0.1.1] - 2026-10-29

hub の E2E テスト（`e2e/`）で見つかった、Skill の記述と MCP の挙動の食い違いを直しました。手順の骨組みは変えていません。

### 修正

- Phase 6: 書いた DM の訳先の言語と題名は、`read_data_module` の `section: "outline"` では出ません。`section: "identAndStatus"`（または `all`）で読む、に直しました。
- 前提 MCP の reader の最低版を 0.7.1 に上げました。Phase 6 に、書いた直後の DM が見えること（0.7.1 以降）と、それより古い版では見えないことがあり、その場合は reader を起動し直すことを書きました。

## [0.1.0] - 未リリース

- 初版（`skills/s1000d-translate/SKILL.md` と `references/`、`evals/trigger-eval.json`）。
