# AGENTS.md

agent-kit is the Claude Code plugin that carries the agent setup for JanKleine's repos. Every
calling repo runs the kit from `main`, so **a merge to `main` reaches the agent on every calling
repo at its next run**. A PR body here says what changes for that agent, and what to watch on its
next run.

`rules.md` loads here too. In this repo the working tree is the kit, so a learning for every repo
goes into `rules.md` or a skill in the normal PR.

## Layout

| Path | What it is | How it reaches the agent |
|---|---|---|
| `rules.md` | Rules for every repo | A `SessionStart` hook prints it at startup, after `/clear` and after compaction |
| `projects/<repo>/AGENTS.md` | Notes for one repo that carries no agent docs of its own, such as a fork | `hooks/project-file` prints the file whose `<repo>` matches the calling repo's name |
| `skills/` | Skills | Namespaced as `/agent-kit:<skill>` |
| `bin/` | Scripts such as `gh-read` | On the Bash tool's `PATH` while the plugin is enabled |
| `.github/workflows/agent.yml` | Reusable workflow that answers `@agent` | Every calling repo runs it from `main` |
| `.github/workflows/caller.yml` | This repo's caller, and the template that every other calling repo copies | Copied by hand, so a change here reaches no other repo |

## Gotchas

- **This repo is public, and it must stay public.** A public fork can call `agent.yml` only from a
  public repo. Everything here is world-readable, so keep secrets and private details of a calling
  repo out of `rules.md`, the project files and the skills.
- **`rules.md` and every project file are always-loaded agent docs.** Edit them with the
  `agent-kit:writing-for-agents` skill, like an `AGENTS.md`.
- **A hook's output over 10,000 characters reaches context only as a 2,000-character preview.**
  Keep `rules.md` and each project file under the cap.
- **Every calling repo holds its own copy of `caller.yml`, and every copy calls `agent.yml@main`.**
  A new required input or a renamed one fails every calling repo's next run. Give a new input a
  default.
- **This repo's own runs load the kit from `main`, not from the PR branch.** To try a branch, run
  `claude --plugin-dir <clone>`.
- **`.claude-plugin/plugin.json` sets no `version`.** A local install then takes the commit SHA as
  its version. A `version` string pins every local install until the string changes.

## Checks

Run `claude plugin validate .` before you push.
