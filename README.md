# run-the-campaign

Takes finished work from the working tree to the default branch in one run: commit, push, pull request, CI, merge, cleanup. It stops the moment a green light would be a lie.

## Install

```bash
npx skills add kleenpulse/run-the-campaign
```

Works with Claude Code, Codex, Cursor, Copilot, and anything else that reads `SKILL.md`.

## Why this one

"Commit, push and merge" is easy to say and easy to do badly: `git add -A` sweeps in a stray file, `--no-verify` skips the hook, a red check gets re-run until it is green, and the branch is force-deleted on the strength of an exit code. This skill makes every step prove the one before it. It merges the exact commit CI passed on, deletes a branch only after seeing that commit on the default branch, and has a short list of situations where it stops and reports instead of pushing through.

## What it does

- **Scouts first:** finds the default branch, the house rules, the merge method the repo uses, and which files belong to the change.
- **Commits cleanly:** moves work off the default branch, stages files by name, runs the hooks, writes the message in the repo's style.
- **Pushes and opens the pull request,** or reuses the one that exists.
- **Watches CI when there is any.** It waits for every check, reads the failing log when one goes red, and fixes failures the change caused, for at most three rounds. When the repo has no CI it says so and names the local checks that ran.
- **Merges with the head commit pinned** (`--match-head-commit`), using the repo's own merge method, and handles "branch is behind" and merge queues.
- **Watches the default branch** after the merge and reports a red run before anything else.
- **Cleans up:** fast-forwards the default branch, deletes the branch locally with `-d` and on the remote, removes its worktree, and leaves unrelated work untouched.
- **Speeds up CI as a follow-up.** It times the run, then hands over to the [one-minute-ci](https://github.com/kleenpulse/one-minute-ci) skill: an audit, and one speed-up in its own small pull request.
- **Three routes:** pull request (default), local merge when there is no pull request host, and trunk when the repo commits straight to its default branch.

## What it refuses to do

- Stage with `git add -A` or `git add .`, or commit a secret
- Skip a hook, force-push, or rewrite a pushed commit
- Merge on red, merge with `--admin`, or approve its own pull request
- Re-run, skip, retry or loosen a check to get to green
- Delete a branch it has not proven merged
- Put a CI workflow change inside your pull request
- Merge a pull request that waits on a human review
- Revert a broken default branch without asking

## Usage

- "/run-the-campaign"
- "Run the campaign"
- "Ship this to main"
- "Commit, push, watch CI, merge and clean up"
- "PR #212 is green, finish it"
- "Run the campaign, straight to main"

## License

MIT
