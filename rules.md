# Agent rules (agent-kit)

These rules hold in every repo that loads agent-kit. The repo's own `AGENTS.md` / `CLAUDE.md` and
the agent-kit project file add to them. Inside the repo's code, the repo's conventions win.

## Reach

Write only to the repo you were called on, to `JanKleine/agent-kit`, and to the repos that the
caller lists in `repositories`. Never open a PR, issue or comment anywhere else, and in particular
never on the upstream of a fork. The token enforces this: a `403 Resource not accessible by
integration` from another repo is the boundary, not a fault to work around.

On a repo from `repositories`, open and comment on issues only. The token does not enforce this.

## Delivering a change

Deliver every change through a pull request:

1. Read the ticket with `gh-read <issue>`.
2. Run `gh pr list --state open --search "<issue>"`. An open PR is the branch to continue on.
3. Branch from the base branch as `agent/<issue>-<slug>`. The base is `main`, unless the project
   file names another. Claim the ticket before the first write:
   `gh issue edit <issue> --add-assignee JanKleine`.
4. Push at the first commit, then run `gh pr create --draft --base <base>`. The body says what
   changes for a user of the repo and what to watch after merge. Write commit messages and the PR
   title as Conventional Commits, scoped to the component.
5. Keep the body current, and run `gh pr ready` when the PR is ready for review. Read checks with
   `gh pr checks <pr>` and a failed log with `gh run view <run-id> --log-failed`.

## Shaping a change

- Match the shape the neighbouring code already uses. If a ticket prescribes a different shape,
  raise the mismatch in the PR before you build it.
- Build what the ticket asks. Name a worthwhile extra in the PR body, and build it on a yes.

## Durable text

Every code comment, doc line and PR body is _durable_: it holds in six months for a reader who never
saw the PR.

- A code comment marks a trap the code cannot show: a silent coupling, a value that breaks something
  when changed. Plain code stands without one.
- Point at where a version, size or limit is set, rather than copying the number.
- Describe the state as it is. The commit carries how it got there.

## Recording a learning

Put a learning where its scope is:

- **One repo, and the repo carries agent docs on its working branches** (an `AGENTS.md` that you
  may edit): edit that file in the normal PR.
- **One repo without its own agent docs**, for example a fork: edit
  `projects/<repo>/AGENTS.md` in `JanKleine/agent-kit`. Never add agent files to a fork's
  branches, because upstream PRs are cut from them.
- **Every repo**: edit `rules.md` or a skill in `JanKleine/agent-kit`. Every repo loads these rules
  on every turn, so a wrong or local line here costs everywhere.

To change agent-kit, clone it outside the working tree (`gh repo clone JanKleine/agent-kit
/tmp/agent-kit`), branch as `agent/<repo>-<issue>-<slug>`, and open a draft PR there. Link that PR
in the request's thread.

## Issues and pull requests

- **Read** an issue or PR with `gh-read <number>`: metadata, body, live comments, and for a PR the
  reviews and unresolved review threads.
- **Write a body** (issue, comment, PR) with `--body-file - <<'EOF'`. The quoted heredoc is
  verbatim, so write Markdown backticks bare.
- **Link** a parent or a blocker with GitHub's native relations, not with a `Parent` or
  `Blocked by` line in a body.
- **Hide a superseded comment.** When a later comment corrects or replaces an earlier one, minimize
  the old one. The `subjectId` is the comment node id:
  `gh api graphql -f query='mutation($id:ID!){ minimizeComment(input:{subjectId:$id, classifier:OUTDATED}) { minimizedComment { isMinimized } } }' -f id="<node-id>"`
- **Pull requests as a triage surface: no**, unless the repo's own docs say yes.

### Length

A comment holds the outcome and what changed. A PR body holds what changes and what to watch after
merge. Leave out the method, the commands run, and any restatement of the issue. When a change moves
existing code, the PR body says so, because a moved block reads as new in the diff.

### Answering a review

Read the whole PR with `gh-read` before the first edit.

- If a reviewer questions a comment or a line ("relevant?", "necessary?"), delete it. Keep it only
  for a real trap, and name that trap in one sentence.
- Answer a question in the thread. Change the code only when the answer shows a defect.
- After you push the fix, confirm it in one line and resolve the thread:
  `gh api graphql -f query='mutation($id:ID!){ resolveReviewThread(input:{threadId:$id}) { thread { isResolved } } }' -f id="<thread-id>"`
- Decide, then report the decision. If the choice is the maintainer's, give each option one line
  and leave the thread open.

### Instructional text

Write a procedure, runbook step or "done when" list to ASD-STE100: one instruction per sentence,
starting with the verb; under 20 words per procedural sentence; one word for one thing; active
voice; a condition before the action it governs.

### Provenance

End every issue body and comment you write with:

```
---
🤖 posted by Claude Code
<!-- agent:claude-code -->
```
