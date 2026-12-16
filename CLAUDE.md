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

## Architecture

Turborepo monorepo with pnpm workspaces, organized by Feature-Sliced Design (FSD). Layout: see `apps/` and `packages/` (`packages/shared/config-*` are Git submodules); versions: `package.json`; task graph: `turbo.json`.

- **Lefthook** for git hooks (pre-commit: biome, commit-msg: commitlint; no pre-push — type check / test / knip / syncpack run in CI only. See `.claude/rules/git-hooks.md`)
- Biome replaces ESLint + Prettier (lint + format + import sorting)

## Backend (Supabase — optional)

- Default backend is Supabase (Vercel × Supabase environment)
- `supabase/` directory contains local dev config and migrations
- `apps/web/src/lib/supabase/` provides server/client utilities
- Supabase can be removed — see README.md "Supabase を使わない場合" section

## Environment Variables

- `.env.example` files define required env vars with local defaults
- `make setup-env` auto-detects all `.env.example` and generates `.env` (skips if `.env` is newer, backs up if older)
- Hardcoded values (URLs, timeouts) are centralized in `src/consts/env.ts` per app

## Knip Notes

- Knip config is in `@fandhe-ai/shared-config-knip` (Git submodule: `packages/shared/config-knip/src/config/base.json`)
- `apps/web` の `ignoreUnresolved: ["\\./\\+types/"]` は **削除禁止** — React Router の `+types/` ディレクトリは `react-router typegen` で生成されるため、CI 環境や `pnpm knip` 単体実行時には存在しない。この ignore を削除すると CI の knip チェックが失敗する
- knip の ignore エントリを変更する際は `pnpm knip` をローカルで実行し、Configuration hints が出ないことを確認すること

## Storybook Conventions

- Stories are auto-discovered from `packages/**/src/ui/**/*.stories.@(ts|tsx)`
- Do not set `title` manually — auto-title from file path is used
