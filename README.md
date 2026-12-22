# agent-kit

The shared agent setup for JanKleine's repos, packaged as a Claude Code plugin. It holds the
rules, skills and scripts that the agent needs on every repo and every branch. The plugin loads
from outside the working tree, so `git switch` never removes it.

The layout, and how a change reaches the calling repos, are in [`AGENTS.md`](AGENTS.md).

## Install

- **CI.** Copy `.github/workflows/caller.yml` to `.github/workflows/` on the repo's default
  branch. Set the runner label and the job image. List any further repos the agent must reach in
  `repositories`, or drop the line. The workflow reads its secrets from the calling repo's
  environment `agent`.
- **Local.** Run `/plugin marketplace add JanKleine/agent-kit` and
  `/plugin install agent-kit@agent-kit` once. Turn on auto-update for the `agent-kit` marketplace
  under `/plugin` → **Marketplaces**, or a local session keeps the commit it installed.

## Set up a calling repo

The workflow mints the App token for the calling repo, this kit repo and the repos the caller lists
in `repositories`. Every calling repo's agent can therefore open PRs on the kit without setup, and
one App can serve mars and every fork.

1. Install the App on **Only select repositories**: each calling repo and `agent-kit`. The App is
   never installed on an upstream repo, so it cannot open a PR, issue or comment there.
2. In the calling repo, create the environment `agent`. Add the secrets `AGENT_GITHUB_APP_ID`,
   `AGENT_GITHUB_APP_PRIVATE_KEY` and `CLAUDE_CODE_OAUTH_TOKEN` to it.
3. Give the calling repo read access to the job image package under **Manage Actions access**.

### This kit repo

`.github/workflows/caller.yml` lists `mars` in `repositories`, so the agent on the kit can open
issues on mars. Set the kit up like any calling repo, with these differences:

1. Give the kit a runner scale set of its own. A scale set serves the one repo in its
   `githubConfigUrl`, so the mars scale set never picks up a job from the kit.
2. Put the scale set's label into `runs-on` in `caller.yml`.

### A fork

A fork also runs upstream's workflows, on every branch that tracks upstream. A repo secret is open
to those workflows, and the App key reaches every repo of the installation, mars included.

1. Make a branch `agent` the default branch. Keep only the caller on it. Keep `main` an exact mirror
   of upstream.
2. Limit the environment `agent` to the branch `agent` under **Deployment branches**. Keep no copy
   of the three secrets at repo level.
3. Run the job on an in-cluster scale set, not on a GitHub-hosted runner. On a hosted runner, the
   agent step can use `sudo` to read the runner process, which holds the App key.
4. If upstream's development branch is not `main`, name it as the base branch in
   `projects/<fork>/AGENTS.md`.

In the fork:

- `pull_request_review` and `pull_request_review_comment` run the workflow from the PR's merge commit,
  which has no caller. Put `@agent` in a conversation comment, not in a review.
- An agent PR targets `main`. Merging it ends the mirror. Review it in the fork, close it, and open
  the upstream PR from the same branch.
