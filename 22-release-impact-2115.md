# 22. リリース差分 2.11.4 → 2.11.5 — downgrade 防止、Unit pin の事前検査

作成日: 2026-12-07
基準: **タグ `v2.11.4`（`61fdb122`）→ タグ `v2.11.5`（`30d674ed`）**
前回: [21-release-impact-2114.md](./21-release-impact-2114.md)
出典: ローカル clone のタグ `v2.11.5`、`CHANGELOG.md`、`core/tools/aidlc-version.ts`、対象ファイルの実測。実機でのワークフロー実行はしていない。

## 22.1 測定と追跡地点

`v2.11.5` は 2026-11-25T06:18:33Z に `v2.11.5-preview.20261124.1` から promote され、2026-11-25T06:43:28Z に公開された。`AIDLC_VERSION` は `2.11.5`。

```bash
git rev-list --count v2.11.4..v2.11.5
# 93

git diff --shortstat v2.11.4...v2.11.5
# 298 files changed, 21751 insertions(+), 2604 deletions(-)
```

2026-12-07 の最新 preview `v2.11.6-preview.20261206.1` と `origin/main` は同一の `00b1e064`（2026-12-06T08:48:48Z）である。`v2.11.5` から 126 commits / 733 files / +104,795 −12,860。`AIDLC_VERSION` は `2.11.5` のままなので、版文字列だけでは安定版と preview / main を区別できない。

記録値の再現には、将来進む `origin/main` ではなく `00b1e064` を使う。

```bash
git rev-list --count v2.11.5..00b1e064
git diff --shortstat v2.11.5...00b1e064
```

## 22.2 運用・スクリプトへの影響

1. **通常の refresh では、新しい project を古い computer が downgrade しない。** project の方が新しい場合、対象の `aidlc config` は何も変更せず exit 5。`--json` では `status: action-needed`。computer を先に update するか、意図的に project を pin する。既存 pin、copy channel、`--from`、記録だけを書く `models` / `flags` / `runtime` / `providers` / `trust` は対象外。対話型 native では更新を確認してから同じ config を続行する。
2. **`aidlc unit pin` は merge question の前に main との conflict を検査する。** conflict なら pin せず exit 1。git 2.38 未満では land 時の検査に残る。
3. **`aidlc system workspace-sync` は `--help` / `-h` / `help` で変更しない。** 未対応の flag や stray word も拒否する。誤入力で clone や workspace file の生成が走らない。
4. **plan / gate の回答が従来より保持される。** plan 名だけの回答、複数 stage の承認、strict での再審査後の承認、別 request の plan question が対象。複数 repository の plan question は対象 repository を示す。
5. **team Unit の状態管理が補強される。** claim / merge / landing の board、`aidlc/.aidlc-unit-claim.json` の読み取り、main で送り返された Unit の pin が対象。
6. **HTML knowledge は text 化して保存する。** Word / Confluence / Google Docs の export HTML を text と Markdown table へ変換する。既存 page は次回 sync で読み直す。
7. **plugin なし sync の exit 0 は条件付き。** Claude Code / Codex CLI で plugin 未導入かつ compose 記録もない場合、`no installed plugins; nothing to sync` で exit 0 になる。一覧を取得できず compose 記録が残る場合や、他 host で folder を指定しない場合は引き続き exit 1 になりうる。
8. **doctor --json の warning 数が増えうる。** git 未追跡の harness setup や Kiro の未知 agent model を数える。`ok` と exit code は不変だが、`status` は `warning` になりうる。

## 22.3 資産・監査の実測

| 指標 | v2.11.4 | v2.11.5 | preview / main（`00b1e064`） |
|---|---:|---:|---:|
| `docs/` files | 109 | 109 | 113 |
| `core/tools/*.ts` | 131 | 131 | 134 |
| `core/hooks/*.ts` | 20 | 20 | 20 |
| `core/aidlc-common/protocols` files | 17 | 17 | 17 |
| `VALID_EVENT_TYPES` | 134 | 134 | 144 |
| audit-format categories | 27 | 27 | 27 |

preview / `main` 列は 2026-12-07 の追跡値であり、安定版の評価終点には含めない。v2.11.3 の監査イベント 131 は現在値ではない。v2.11.4 / v2.11.5 は 134、追跡地点は 144。
