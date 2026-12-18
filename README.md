# Prreitor

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Hosts](https://img.shields.io/badge/Hosts-Claude%20Code%20%7C%20Codex%20%7C%20OpenCode%20%7C%20Antigravity-6366f1)](#install)
[![Requires](https://img.shields.io/badge/Requires-GitHub%20CLI%20(gh)-000000?logo=github)](https://cli.github.com)

An expert PR reviewer for your coding agents — senior software engineer +
QA mindset — that works **on GitHub**: it discovers your open pull requests
(or reviews the exact ones you name), reads the diff, linked issues, repo
conventions and CI, and **posts detailed comments directly on each PR**.
Every finding explains *what* is wrong, *why* it matters, and *exactly* what
to change. Severity-tagged, iterative across review rounds, and able to
squash-merge your own PR when — and only when — it is perfectly clean.

Works in **Claude Code, Codex, OpenCode and Antigravity (agy)** from one
portable `SKILL.md`. Trigger it with `/prreitor`, or by saying *"review my
PRs"*, *"revisa mis PRs"*, *"review PR #42"*.

---

## What it does

- **Discovers your PRs** — open PRs you authored or that request your review
  in the current repo, or the specific PRs you list (numbers, URLs,
  `owner/repo#N`).
- **Reviews like a senior + QA** — correctness, implications & risks, test
  coverage of new behavior, security, performance, repo consistency. CI
  status is part of the review.
- **Comments on the PR, in the repo's language** — detected from the PR/repo
  (Spanish repos get Spanish comments). One editable summary per PR plus
  inline comments on blocking findings only.
- **Iterative across rounds** — a PR that goes through many review rounds
  gets one evolving summary: findings are carried forward as ✅ resolved,
  🔴 still open, or 🆕 new. Re-running never spams duplicates.
- **Review-only by default** — never formally approves or requests changes.
  Merging is the single exception, gated hard (below).

### Severity taxonomy

| Tag | Meaning |
|---|---|
| 🔴 Blocking | Must fix before merge — bugs, security holes, broken contracts |
| 🟡 Should fix | Real problem; merge only with conscious acceptance |
| 🔵 Minor | Worth fixing, low risk either way |
| 💡 Nit | Style/taste — never blocks anything |

### The merge rule (explicit `/prreitor` only)

Prreitor squash-merges **only** when *all five* gates pass:

1. You invoked it explicitly (`/prreitor` / the token in your prompt) —
   phrase invocations ("revisa mis PRs") **never** merge.
2. Final round is perfectly clean: zero 🔴/🟡/🔵 (💡 nits don't block).
3. It's **your** PR — never auto-merges anyone else's.
4. CI is green — all checks pass, none pending (`gh pr checks` exit 0).
5. Mergeable right now — no conflicts, not a draft, branch up to date.

Anything else → comments only, and it tells you which gate stopped it.

---

## Install

Prerequisite: the [GitHub CLI](https://cli.github.com) authenticated
(`gh auth login`). The skill posts as your GitHub user.

### Claude Code (plugin + `/prreitor` command)

```text
/plugin marketplace add ElAdagioDeJP/Prreitor-Skill
/plugin install prreitor@eladagiodejp
```

### Codex, Antigravity, OpenCode, Claude (skill copy)

One portable skill serves all of them — `~/.agents/skills` is the shared
store Claude Code (`~/.claude/skills`), Codex (`~/.codex/skills`) and
Antigravity (`~/.gemini/skills`) already symlink to on typical setups:

```bash
git clone https://github.com/ElAdagioDeJP/Prreitor-Skill.git
cp -r Prreitor-Skill/skills/prreitor ~/.agents/skills/prreitor      # Claude / Codex / agy
cp -r Prreitor-Skill/skills/prreitor ~/.config/opencode/skills/prreitor  # OpenCode
```

Prefer a symlink so updates flow in: replace `cp -r` with
`ln -s "$PWD/Prreitor-Skill/skills/prreitor" ~/.agents/skills/prreitor`.

## Usage

```text
/prreitor                     # my open PRs in this repo (may merge if perfectly clean)
/prreitor 128                 # just PR #128
/prreitor 128 131 owner/repo#7
```

Natural language works too (review-only, **never merges**):

```text
revisa mis PRs
review my PRs
revisa la PR #42
review PR https://github.com/owner/repo/pull/42
```

## How it posts (so PRs stay clean)

- **One summary comment per PR**, marked with
  `<!-- prreitor:summary sha=… round=… -->` and edited in place on later
  rounds — the round history lives in that single comment.
- **Inline comments only for 🔴/🟡**, tied to the head SHA and deduped
  against what Prreitor already posted at that path+line.
- Posted via `gh` as a plain comment — no formal approve/request-changes
  events; the verdict is prose inside the summary.

## Repository layout

```text
skills/prreitor/
├── SKILL.md            # the whole reviewer (shared by all hosts)
└── agents/openai.yaml  # Codex presentation metadata
commands/prreitor.md    # Claude Code slash command (/prreitor)
.claude-plugin/         # Claude marketplace + plugin manifests
```

## License

MIT — see [LICENSE](LICENSE). By [ElAdagioDeJP](https://github.com/ElAdagioDeJP).
Pairs well with [Clean-Context](https://github.com/ElAdagioDeJP/Clean-Context)
for context-budget control across your agents.
