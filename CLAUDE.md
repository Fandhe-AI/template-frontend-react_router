# CLAUDE.md

フロントエンドテンプレート（React Router） — Fandhe Inc.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Use **pnpm** only (npm/yarn forbidden). All commands run from the repo root; scripts are listed in `package.json` (`pnpm <script>`), make targets via `make help`. Initial setup: `make setup`.

The Makefile is a thin entry point: multi-line / conditional logic lives in `scripts/*.sh` (shared helpers: `scripts/lib.sh`), single-line commands are written inline. When adding or renaming a target, update `scripts/help.sh` too. See the `make` skill (`.claude/skills/make`).

## Rules

- `.claude/rules/makefile.md` — Makefile / `scripts/` editing rules (thin Makefile, target add/rename procedure)
- `.claude/rules/github-actions.md` — workflow editing rules (runner policy, required checks, triggers, checklist, cache policy)
- `.claude/rules/git-hooks.md` — lefthook rules
- `.claude/rules/dotclaude-via-temp.md` — how to edit `.claude/`
- `.claude/rules/context-budget.md` — context budget (always loaded: size budgets for always-loaded files, principles for adding text, reading / delegation / output habits)
- `.claude/rules/worktree.md` — worktree を作成・削除・棚卸しする前に必ず読む（`paths:` 付き。置き場は `_/worktrees/`、操作は `manage-worktrees`）

## Architecture

Turborepo monorepo with pnpm workspaces, organized by Feature-Sliced Design (FSD). Layout: see `apps/` and `packages/` (`packages/shared/config-*` are Git submodules); versions: `package.json`; task graph: `turbo.json`.

- **Lefthook** for git hooks (pre-commit: biome, commit-msg: commitlint; no pre-push — type check / test / knip / syncpack run in CI only. See `.claude/rules/git-hooks.md`)
- Biome replaces ESLint + Prettier (lint + format + import sorting)

Supabase backend and environment variables: see `docs/claude-md-details.md`.

## Knip Notes

- Knip config is in `@fandhe-ai/shared-config-knip` (Git submodule: `packages/shared/config-knip/src/config/base.json`)
- `apps/web` の `ignoreUnresolved: ["\\./\\+types/"]` は **削除禁止** — React Router の `+types/` ディレクトリは `react-router typegen` で生成されるため、CI 環境や `pnpm knip` 単体実行時には存在しない。この ignore を削除すると CI の knip チェックが失敗する
- knip の ignore エントリを変更する際は `pnpm knip` をローカルで実行し、Configuration hints が出ないことを確認すること

## Storybook Conventions

- Stories are auto-discovered from `packages/**/src/ui/**/*.stories.@(ts|tsx)`
- Do not set `title` manually — auto-title from file path is used

## 開発ルール

- 開発原則: 設計・実装・レビュー・デバッグで判断に迷ったら、`dev-principles` の索引から場面に合う原則を選び、`references/<群>.md` の該当節だけを読む（本書と rules の規約が優先）
- 確認の前: ユーザーに質問・確認する前に `decide-before-ask` の手順で判定し、判断記録と判断軸で決まるものは決めて報告する（計画承認・安全上の確認・手順や規約が定める確認は省かない）
