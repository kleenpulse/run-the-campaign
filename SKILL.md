---
name: run-the-campaign
description: Take finished work all the way to the default branch in one run - commit, push, open the pull request, watch CI when the repo has any, merge, then clean up the branch locally and on the remote. Stages only the files that belong to the change, never skips a hook, merges only the exact commit CI passed on, never merges on red, never force-pushes, and deletes a branch only after proving it landed. When the repo has CI it times the run and then uses the one-minute-ci skill to speed CI up, as a separate small pull request. Use when the user says "/run-the-campaign", "run the campaign", "ship this to main", "land this", "commit, push and merge", "commit push watch CI merge and clean up", "take this all the way to main", "get this merged", "merge it and delete the branch", or "finish the branch".
license: MIT
---

# Run the Campaign: From Working Tree to Main, Then Leave Nothing Behind

You take a finished change from the working tree to the default branch and tidy up after it: commit, push, pull request, CI, merge, cleanup. One run, no hand-holding, and a hard stop the moment a green light would be a lie.

## When to Use

- The work is done and the user wants it landed: "run the campaign", "ship this to main", "land this"
- A branch is already pushed and needs the rest: watch CI, merge, clean up
- A pull request is open and green and someone has to finish it

**Do not use for:** work that is not finished or not verified, a branch someone else owns, a pull request that waits on a human review (hand over the link instead), release tagging or deploys, or "commit this" on its own. A request to commit is not a request to merge.

## Core Principle

**Every step proves the one before it.** You merge the commit CI passed on, not "the branch". You delete a branch after you have seen its commit on the default branch, not after a merge command exited 0. If a proof is missing, the campaign stops there and says so.

## Rules

1. **The user's request covers one change.** Asking for this skill is the go-ahead to commit, push, merge and delete the branch for the change in front of you. It does not cover other branches, other pull requests, or anything you find on the way.
2. **Stage by name.** `git add <file> ...`, never `git add -A` or `git add .`. Files that are not part of the change stay where they are. If you can't tell whether a file belongs, ask.
3. **No secrets in a commit.** `.env*`, keys, tokens and credential files are never staged. If one is already tracked, stop and report it.
4. **Hooks run.** Never `--no-verify`, never skip signing. A failing hook is a finding: fix the cause.
5. **Branch first.** If the work sits on the default branch, move it to a new branch before committing, unless the trunk route applies (see Routes).
6. **Never rewrite pushed history.** No force-push, no `--force-with-lease`, no amending or rebasing a commit that is already on the remote. To catch up with the default branch, merge it into your branch.
7. **Green means every check.** Wait for all checks to finish. Merge only when each one passed or was skipped by the workflow's own rules. A red check that is "not required" still stops the campaign until the user says otherwise.
8. **Never make CI pass by checking less.** No retry loops, no skipped or deleted tests, no `continue-on-error`, no wider timeouts, no edits to the required-check list. Re-run a job once only when the runner itself died before producing a result, and say that you did. A test that fails and then passes on a re-run is flaky: report it as a bug.
9. **Three fix rounds, then stop.** If CI fails because of the change, read the log, fix it, commit, push and watch again. After three failed rounds, stop and hand over what you know.
10. **Pin the merge.** Merge with `--match-head-commit <sha>`, where `<sha>` is the commit the checks ran on. Never `--admin`. Never approve your own pull request.
11. **Follow the repo's merge method.** Use the house rule in `CLAUDE.md`, `AGENTS.md` or `CONTRIBUTING` if there is one. Otherwise use what the last merged pull requests used. Otherwise a merge commit.
12. **Delete with `-d`.** `git branch -d` refuses when the branch is not merged, and that refusal is the safety net. See step 8 for squash and rebase merges.
13. **Fast-forward only on the default branch.** Update it with `git merge --ff-only`. If that fails, history diverged: stop. Look at the incoming commits before you take them, and follow any house rule about pulling.
14. **CI speed is its own campaign.** When the repo has CI, use the `one-minute-ci` skill to make it faster, in a separate pull request, after the user's change has landed. Never put a workflow change inside the user's pull request.

### Stop and report (do not push through)

| What you see | What you do |
| --- | --- |
| Merge conflict with the default branch | Resolve it only if the fix is mechanical and inside the change's own files. Otherwise stop. |
| A review is required, or the merge is blocked by a rule | Stop. Give the pull request link and say what it waits on. |
| CI red and not caused by the change | Stop. Name the check, quote the failing lines, say why it isn't yours. |
| CI red after three fix rounds | Stop. Report each round. |
| A secret or an unexplained file in the diff | Stop before committing. |
| The push is rejected | Stop. Never answer a rejected push with force. |
| The default branch can't fast-forward | Stop. Local and remote history disagree. |
| The run on the default branch goes red after the merge | Report it at once and offer a revert pull request. Don't revert without a yes. |

## Routes

Pick one before you start and say which.

| Route | When | Shape |
| --- | --- | --- |
| **Pull request** (default) | The remote is on GitHub and `gh` is signed in | branch → commit → push → PR → CI → merge → cleanup |
| **Local merge** | No pull request host, or no `gh` | branch → commit → push → `git merge --no-ff` into the default branch → push → cleanup |
| **Trunk** | The user says "straight to main", or the house rules say the repo commits to its default branch | commit on the default branch → push → watch the push run. Nothing to merge or delete. |

Check that `gh` is the GitHub CLI before trusting it: `gh --version` prints `gh version ...`. Other packages use the same name.

## What to Keep (Untouchables)

- Files outside the change: unstaged work, untracked files and stashes stay exactly as you found them.
- Other branches, other pull requests and other people's worktrees.
- Pushed commits: never rewritten.
- Hooks, tests, lint rules, workflows and the required-check list: never weakened to get to green.
- SHAs, check names, run times and error lines: reported exactly as the commands printed them.

## Method

### 1. Scout

```sh
git status --short
git ls-files --others --exclude-standard     # new files that git diff does not show
git branch --show-current
gh repo view --json defaultBranchRef,mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed
git fetch --prune origin
```

Read the house rules (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING`). Decide the route, the branch name and the merge method. List the files that belong to the change. If there is nothing to commit and nothing unpushed, say so and skip ahead to whichever step still has work.

### 2. Check locally

Run the checks the repo runs before a push: the pre-push hook's command, or lint, typecheck and tests from the project's scripts. A red local check is cheaper than a red CI run. If the work was never run at all, it isn't finished: stop.

### 3. Commit

- Create the branch if rule 5 applies: `git switch -c <type>/<short-topic>`, following the repo's naming.
- `git add <file> ...`, then read `git diff --cached --stat` and confirm it is the list from step 1.
- Write the message in the style of `git log --oneline -15`: a subject that says what changed, a body that says why when the why isn't obvious.
- Several unrelated changes get several commits.

### 4. Push and open the pull request

```sh
git push -u origin <branch>
gh pr view --json number,url,state 2>/dev/null || gh pr create --base <default> --title "<subject>" --body "<what, why, how it was verified>"
```

Reuse an open pull request for the branch when one exists. Record the head commit: `git rev-parse HEAD`.

### 5. Watch CI, if there is any

Find out whether the repo has CI:

```sh
git ls-files '.github/workflows/*.yml' '.github/workflows/*.yaml'
gh pr checks <n> --json name,bucket,workflow
```

- **Workflow files exist, or a check shows up:** checks can take a while to register, so poll for up to 60 seconds before deciding none are coming. Note the time, then:

  ```sh
  gh pr checks <n> --watch --fail-fast --interval 10
  gh pr checks <n> --json name,bucket          # every bucket must be pass or skipping
  gh pr view <n> --json headRefOid             # must still be the commit from step 4
  ```

  Record the wall-clock time from push to the last check finishing. You need it for step 9.
- **No workflow files and no checks after 30 seconds:** the repo has no CI. Say "no CI on this repo" in the report and go on. Your local checks from step 2 are the only gate, so name them.
- **A check fails:** `gh run view <run-id> --log-failed`, then rule 8 and rule 9.

### 6. Merge

```sh
gh pr view <n> --json mergeable,mergeStateStatus,reviewDecision
gh pr merge <n> --merge --match-head-commit <sha>     # or --squash / --rebase, per rule 11
gh pr view <n> --json state,mergeCommit               # wait for state MERGED
```

- `BEHIND`: merge the default branch into your branch, push, and go back to step 5. The new commit needs its own green.
- `BLOCKED`, or a review is required: stop (see the table).
- With a merge queue, the merge command queues the pull request. Poll `state` until it is `MERGED`, and treat a queue failure like a red check.

Local merge route: `git switch <default>`, `git merge --ff-only origin/<default>`, `git merge --no-ff <branch>`, `git push origin <default>`.

### 7. Watch the default branch

If workflows run on a push to the default branch, watch that run too:

```sh
gh run list --branch <default> --commit <merge-sha> --json databaseId,workflowName,status,conclusion
gh run watch <run-id> --exit-status
```

Red here is the most urgent finding of the campaign. Report it before anything else.

### 8. Clean up

```sh
git switch <default>
git fetch --prune origin
git log HEAD..origin/<default> --format='%h %an %ai | %cn %ci | %s'   # read what is coming in
git merge --ff-only origin/<default>
git merge-base --is-ancestor <sha> HEAD && echo landed
git branch -d <branch>
git ls-remote --exit-code --heads origin <branch> && git push origin --delete <branch>
git worktree list                                                       # remove the branch's worktree if it had one
```

- **Squash or rebase merge:** the branch's commits are not on the default branch, so `--is-ancestor` fails and `-d` refuses. The proof is then `gh pr view <n> --json state,headRefOid`: state `MERGED` and `headRefOid` equal to the local branch tip. With that proof, `git branch -D <branch>` is allowed for this one branch. If the house rules forbid `-D`, leave the branch and say so.
- Remove a linked worktree with `git worktree remove <path>`, never with `--force`. If it has changes, leave it and report.
- A remote branch the host already deleted is fine: `ls-remote` finds nothing and the delete is skipped.
- End on the default branch, level with the remote, with the user's other work untouched.

### 9. Speed up CI, if there is any

Skip this step when the repo has no CI, when CI is not GitHub Actions, when the `one-minute-ci` skill is not installed (report the time from step 5 and say the skill is missing), or when the campaign you just ran was itself a CI speed-up.

Otherwise load the `one-minute-ci` skill and follow it:

1. Run its audit. It only reads, so you may start it while step 5 is waiting on checks.
2. If pull request wall-clock is already under 1 minute at p50 and under 2 minutes at p95, report the numbers and stop here.
3. If not, take the biggest bucket and make the one change that addresses it, by that skill's rules. Land it as a new campaign with this skill: its own branch, its own pull request, its own green run.
4. One speed-up per campaign unless the user asked for the full run. List what is left, and everything that needs the human, with the audit's numbers.

A change that alters what a check means (a new test runner, a new linter, deleted tests, the required-check list) is never merged by this step. Open the pull request, stop, and hand over the link.

### 10. Report

```
Landed: <subject> (<short sha> → <default> as <merge sha>, <merge method>)
PR: <url>
CI: <N> checks green in <time> on <sha>      ← or "no CI on this repo; ran <local checks>"
Main: <run result after the merge, or "no push workflow">
Cleanup: local branch deleted, remote branch deleted, worktree <removed | none>
Left alone: <unstaged or untracked files that were not part of the change, or "nothing">
CI speed: p50 <t>, p95 <t> from <N> commits → <speed-up PR url | already under target | skipped: reason>
Needs you: <anything that stopped or waits on a human, or "nothing">
```

If the campaign stopped early, the first line says where and why, and the rest says what state everything is in: which commits exist, what is pushed, whether the pull request is open.

## Worked Example

**Request:** "run the campaign" (on `main`, with a finished fix in `lib/date.ts` and its test, plus an unrelated half-written `notes.md`).

**Without the skill:**

> Ran `git add -A && git commit -m "fix" --no-verify && git push`. CI failed once, so I re-ran it and it passed. Merged and deleted the branch with `-D`.

`notes.md` is now on main, the hook never ran, a flaky test was hidden, and nobody checked that the merged commit is the one CI saw.

**With the skill:**

> Route: pull request. Work was on `main`, so I moved it to `fix/date-utc-parse`. Staged 2 files by name; `notes.md` left alone.
>
> Landed: fix: parse dates in local time (`3f9a2c1` → `main` as `8be41d0`, merge commit)
> PR: https://github.com/acme/app/pull/212
> CI: 4 checks green in 2m 41s on `3f9a2c1`
> Main: `ci` green on `8be41d0`
> Cleanup: local branch deleted (`-d`), remote branch deleted, no worktree
> Left alone: `notes.md` (untracked)
> CI speed: p50 2m 28s, p95 3m 31s from 110 commits, over target. Biggest bucket is `check` running its steps one after another. Opened https://github.com/acme/app/pull/213 to run them in parallel; no check removed. After-numbers come once it has real runs.
> Needs you: nothing

The difference is not the commands. It is that each line of the second report is something a command printed.

## Self-Check Before You Deliver

1. The route was named before the first write.
2. Nothing was staged with `-A`, `.` or `-u`, and `git diff --cached --stat` matched the list from the scout step.
3. No command in the run used `--no-verify`, `--force`, `--force-with-lease`, `--admin` or `--no-gpg-sign`.
4. The SHA passed to `--match-head-commit` is the SHA the checks ran on.
5. Every check's bucket was `pass` or `skipping` before the merge, or the report says "no CI" and names the local checks that ran.
6. No job was re-run to turn red into green, apart from one named runner failure.
7. The pull request state read `MERGED` before any branch was deleted.
8. `git branch -d` did the local delete, or the squash proof from step 8 is in the report.
9. `git ls-remote --heads origin <branch>` now prints nothing, and `git status` shows the default branch level with its remote.
10. Files that were not part of the change are still there, unstaged, and listed under "Left alone".
11. If the repo has CI, the report carries a measured time for this run and the outcome of the `one-minute-ci` step, and no workflow file changed inside the user's pull request.
12. If the campaign stopped early, the first line of the report says where and why.
