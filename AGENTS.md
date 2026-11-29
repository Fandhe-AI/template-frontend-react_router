# AGENTS.md

## 文書の位置づけ

このファイルは AI レビューがベースブランチ側から読む審査基準。ここに書いていない観点は汎用のレビュー基準で評価する。
運用ガイドの正は `CLAUDE.md` と `.claude/rules/`（workflow は `github-actions.md`）で、本書はそれと重複させない。

テンプレートから作ったリポジトリは、下の条項を自分の workflow（ジョブ名・省く対象・判定の実装）に合わせて書き換える。

## CI の例外条項

### PR での重いジョブの省略（現行の動作と安全条件の記録。組織の CI 方針 Fandhe-AI/actions#227）

現行の `check-pr.yml` は、`changes` ジョブ（`Detect changes`）が PR の変更ファイルを GitHub の API で取得し、
すべてが `docs/`・`.agents/`・`.claude/`・`skills-lock.json`・`*.md`（`.github/` 配下を除く）のときに限り
`code=false` を出す。そのとき次の 8 ジョブを skipped にする（skipped は必須チェックで成功扱い）:
`Biome lint & format`・`TypeScript type check`・`Knip (unused code)`・`Syncpack (dependency consistency)`・
`Test`・`E2E Test (Playwright)`・`Storybook build`・`Build`。
この節は現行の動作と、それが保っている安全条件を記録するだけで、レビューの基準を変えない。
この動作や下の条件を変える PR は、汎用のレビュー基準で評価する。

- 省くのは PR だけ。`check-pr.yml` は `pull_request` でだけ動き、main への push は `ci.yml` が `paths` /
  `paths-ignore` なしで全ジョブを実行する。main の失敗は `main-red-notify.yml` が Issue で知らせ、revert を含めて直ちに是正する
- 判定できないときは全体を実行する（fail-closed）。`changes` は既定を `code=true` とし、PR の取得失敗・変更ファイルの
  一覧の取得失敗・一覧が空・API の PR の head が event の head と違う・一覧の件数が PR の `changed_files` と一致しない
  （files API は最大 3000 件で打ち切られる）ときは `code=true` のままにする。rename は変更前のパスも判定する。
  重いジョブの `if` は `!cancelled()` を付け、`needs.changes.result != 'success' || needs.changes.outputs.code != 'false'`
  で判定する（`changes` の失敗でも skipped にならない）
- CI 定義・検証スクリプト・ロックファイル・ツールチェーンを変える PR では省かない。`.github/` 配下は md も含めて常に
  `code=true`。`pnpm-lock.yaml`・`pnpm-workspace.yaml`・`package.json`（`engines`・`packageManager`・`volta`）・`.npmrc`・
  `turbo.json`・`biome.jsonc`・`lefthook.yml`・`Makefile`・`scripts/`・submodule の参照は省く対象に入らない。
  このリポにチェックサム定義はない
  - `skills-lock.json` は Agent Skill の lock で、依存の lock ではない。`.agents/skills/` の配下にあるサンプルの
    lockfile は pnpm workspace の外で、CI のキャッシュキーもルートの `pnpm-lock.yaml` だけを使う
  - 省く対象の md は、現行の CI のジョブが読まない（Biome は md を検査せず、Storybook の stories は `*.stories.ts(x)`、
    TypeDoc は CI で実行しない）。テストやビルドが省く対象のパスを読むようにするときは、同じ PR で省く対象から外す
- `Biome (reviewdog)`・`EditorConfig`・`Commitlint`・CodeQL（`Analyze (javascript-typescript)`）は PR でも省かない。
  チェックサム検証・署名・権限の判定、シンボル検査、SHA 固定検査、シークレット・fork 経路に関する検査は弱めない
- 省いたジョブの検査項目は別の検査へ置き換えていない。置き換える PR には、置き換え前の job 名と検査項目の一覧を示す

draft の PR と、main 以外を base にする PR で重いジョブが動かないのは、この条項とは別の既存の発火条件
（`check-pr.yml` の各ジョブの `if`）である。
