# 23. 2.11.5 → 2.12.0

測定日: 2026-12-12。安定 Latest はタグ `v2.12.0`（`a278ff75`、commit 2026-12-09T18:44:02Z、公開 2026-12-09T19:57:33Z）。`AIDLC_VERSION` は `2.12.0`。実機のワークフロー実行はしていない。

## 23.1 測定

`v2.11.5`（`30d674ed`）→ `v2.12.0`（`a278ff75`）は 158 commits / 761 files / +112,240 −13,257。

```bash
git rev-list --count v2.11.5..v2.12.0
git diff --shortstat v2.11.5...v2.12.0
```

2026-12-12 の追跡地点は評価終点ではない。最新 preview `v2.12.1-preview.20261211.1` は `da369941`（commit 2026-12-11T18:54:23Z、公開 2026-12-12T03:18:27Z）。`origin/main` は `1cab9fe4`（2026-12-11T22:26:00Z）で、preview から 4 commits 先。`AIDLC_VERSION` は stable / preview / main とも `2.12.0`。版文字列だけでは判別しない。

`v2.12.0` から preview は 30 commits / 154 files / +9,320 −1,188。`v2.12.0` から `origin/main` は 34 commits / 159 files / +9,856 −1,206。`origin/main` の CHANGELOG 見出しはまだ `2.12.0` で、後続 commit は安定版の変更一覧には入っていない。記録値の再現には、将来進む `origin/main` ではなく測定した SHA を使う。

## 23.2 運用・スクリプトへの影響

1. **2.12 で始めた remote / 複数 repository の team work は 2.12 以降が要る。** 承認済み Unit plan が repository を名指しする work も State Version 9 になり、2.11 は読めない。2.11 の computer や無人実行は更新を求め、Unit を take しない。2.12 より前に始めた team work は、従来の claim / publish / pin / land と `claim/` branch を完了まで使う。
2. **新しい team work の記録場所が変わる。** Unit 記録は `refs/aidlc/claims/<intent-id8>/<unit>`、plan は `refs/aidlc/plans/<intent-id8>`。host が ref を拒む場合は `aidlc/claims/<intent-id8>/<unit>` branch。lead の project で `aidlc unit claim` は exit 1。teammate の clone では `aidlc unit take` を使う。remote が無い team work は従来の claim flow。
3. **`aidlc unit share` の終了条件が変わる。** 共有先以外の branch では notes を commit して exit 0、`"shared": false` と `notice`。host が直接 push を拒む場合も exit 0 / `"shared": false`。以前はいずれも exit 1。2.12 の team work で `--plan` 無しの share は AI-DLC の記録だけを commit し、他の変更は commit しない。
4. **native install では、更新後の最初の chat start が refresh を走る。** `aidlc config` を待たずに project の AI-DLC files が変わる。pinned project は対象外。`aidlc update` の締めは `Each project catches up the next time you open it.`。
5. **AI-DLC 自身のファイルが `aidlc/.aidlc-engine/` へ移る。** 対象は gitignore された `.aidlc-sessions/`、`.aidlc-clone-id`、claim / Unit files、`aidlc/active-memory/`。古い path を読む script は見つからない。pinned project は移さない。
6. **`repos.json` の clone 条件が変わる。** `url` が無い repository は clone せず、`workspace-sync` は exit 2。`org` は読んで無視する。新しい一覧は `aidlc/repos.json`。refresh は git が追跡していない root の `repos.json` を `aidlc/` へ移す。2.12 より前は root の `repos.json` だけを読む。
7. **欠けた release files は入れ直して exit 0。** `aidlc update` / `aidlc use` / `aidlc config --pin` と両 installer が対象。以前の exit 4 ではない。active version の `aidlc` program 自体が無い場合は、コマンドは実行前に exit 4 のまま。Windows でファイルを戻せないときは何も変えず exit 1。JSON は `repaired: true`。repair は runtime folder を release どおりに戻し、そこに足したファイルは消える。
8. **AI-DLC project でない folder の plugin sync は何も書かず exit 0。** `--json` は `not an AI-DLC project; nothing to sync`。
9. **doctor の warning と exit が変わりうる。** rules file が無いのに stage が進む場合、Kiro で `.kiro/aidlc-plugins` を読めない場合、`--json` / `--quiet` の warning が 1 つ増える。`status` は `warning` になりうるが、`ok` と exit code はその行だけでは変わらない。copy channel の native command trust row は失敗しなくなり、pin が今動いている release を指す pin target row も失敗しなくなる。そのため以前 exit 1 だった doctor が exit 0 になりうる。
10. **copy install は project の `.env` と `bunfig.toml` の preload を読まない。** 印刷・登録されるコマンドは `bun --config=<harness folder>/tools/aidlc-bunfig.toml --no-env-file ...`。Bun が `.env` をまだ読む経路では、`GIT_*`、`SSH_ASKPASS`、`BUN_*`、`NODE_OPTIONS` などを落とす。
11. **名前と folder の規則が新しい work から変わる。** `delete` は `/aidlc intent` の予約語。文字も数字も残せない space 名は exit 1。Windows の device 名も exit 1。アクセント付きの新しい名前は基底文字の folder 名になる。既存 folder は改名しない。
12. **refresh が `.gitattributes` と `.gitignore` を書く。** Claude Code / Codex CLI / Cursor / opencode / GitHub Copilot では `.gitattributes` の AI-DLC 部分を足す。全 harness で `.gitignore` に `repos.local.json` が増える。

## 23.3 資産・監査の実測

| 指標 | v2.11.5 | v2.12.0 | preview `da369941` | main `1cab9fe4` |
|---|---:|---:|---:|---:|
| `docs/` files | 109 | 113 | 113 | 113 |
| `core/tools/*.ts` | 131 | 134 | 134 | 134 |
| `core/hooks/*.ts` | 20 | 20 | 20 | 20 |
| `core/aidlc-common/protocols` files | 17 | 17 | 17 | 17 |
| `VALID_EVENT_TYPES` | 134 | 145 | 145 | 145 |
| audit-format categories | 27 | 27 | 27 | 27 |

分類数は Event Registry 見出しの 27。形式見出しは数えない。preview / main の資産数は同じだが、commit は同じではない。v2.11.5 の監査イベント 134 は現在値ではない。
