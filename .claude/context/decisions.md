# Decisions Log

Newest first. One entry per significant change or decision.

## 2026-12-31: AGENTS.md removed, Claude only

- `AGENTS.md`, the one-line pointer to `CLAUDE.md`, was deleted by the user on 2026-12-30 (`3604fb8`): this is a personal project and only Claude is used on it, so a file for other AI tools makes no sense.
- Agent instructions live only in `CLAUDE.md` and `.claude/`.
- Replaces the pointer kept in [Agent instructions moved to Claude Code layout](#2026-11-25-agent-instructions-moved-to-claude-code-layout).

## 2026-12-22: Dependabot monthly, not weekly

- `schedule.interval` in `.github/dependabot.yml` goes from `weekly` to `monthly` for npm and GitHub Actions, at the user's request (reason not given). Runs come on the first day of the month.
- Groups, commit messages and the pull request limit are unchanged. Security updates don't wait for the schedule.
- Replaces the weekly schedule mentioned in [Dependabot majors grouped by family](#2026-12-22-dependabot-majors-grouped-by-family).

## 2026-12-22: Node.js minimum raised to 22.22.2

- `engines.node` in `package.json` goes from `^20.19.0 || >=22.12.0` to `^22.22.2 || ^24.15.0 || >=26.0.0`, approved by the user.
- It is the range of `npm-run-all2` 9.1.0, the strictest direct package; `lint-staged` 17.7.0 (`>=22.22.1`) and `@vueuse/core` 15.1.0 (`>=22`) had also dropped Node.js 20. CI runs Node.js 22 (22.24.0 on this date).

## 2026-12-22: Dependabot majors grouped by family

- `.github/dependabot.yml` follows the setup of `pandoras-box-app`, at the user's request. The weekly schedule and the `npm-minor-and-patch` and `actions` groups were already there.
- Major versions share a pull request only for packages that must match: `vite`, `eslint` and `oxlint` through peer dependencies (`eslint-plugin-oxlint` requires the same minor version of `oxlint`), `tailwindcss` because `@tailwindcss/vite` depends on its exact version. Other majors come alone.
- Commit messages are fixed to `chore(deps): …` / `chore(deps-dev): …`.
- No `ignore` entries: every direct package's latest version was compatible with the others on this date.
- Weekly schedule replaced on 2026-12-22 by [Dependabot monthly, not weekly](#2026-12-22-dependabot-monthly-not-weekly).

## 2026-12-14: "magna cum laude" removed, share image has a source file

- The BSc is stated without honours everywhere (README, hero photo badge "BSc graduate" / "Laurea triennale", About text, journey entry), at the user's request.
- `public/og-image.png` is now rendered from `scripts/og-image.html` with headless Chrome (command in its header comment); the old image had no saved source. `og:image` / `twitter:image` bumped to `?v=3`.

## 2026-12-09: Work-in-progress projects

- Projects can set `inProgress: true` (`src/data/projects.js`): the card and the dialog show an "In progress" badge (`InProgressBadge.vue`) and the highlights are titled "Done so far" instead of "Key results", so unfinished work is not presented as finished.
- First use: `swiss-train-delays`, placed second, after the flagship. Facts taken from its README and code on this date; update the entry as the project reaches new steps (exploration, model).

## 2026-11-25: Agent instructions moved to Claude Code layout

- `AGENTS.md` → `CLAUDE.md`; `.agents/rules/` → `.claude/rules/` (`paths:` frontmatter); architecture section → `.claude/context/overview.md`.
- General workflow rules (act directly, branches, commits, pushing, formatters, imports, UI) now live in the global `~/.claude/CLAUDE.md`.
- `npm run fix` is no longer run after every change; the pre-commit hook formats staged files.
- `.claude/` is now tracked by git (removed from `.git/info/exclude`).
- `AGENTS.md` kept as a one-line pointer for other AI tools. Originals backed up in `~/dev/agent-config-backup-2026-11-25/`.
- Schema comment in `src/data/projects.js` now points to `.claude/rules/state-logic.md`.
- `AGENTS.md` pointer replaced on 2026-12-31 by [AGENTS.md removed, Claude only](#2026-12-31-agentsmd-removed-claude-only).
