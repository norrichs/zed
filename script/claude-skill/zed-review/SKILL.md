---
name: zed-review
description: Use when the user asks to review, open, show or compare a branch, a pull request, a teammate's changes or "my changes" in Zed (a branch diff or PR diff in Zed), or to clean up or list Zed review worktrees. Also for /zed-review.
---

# zed-review

`zed-review` opens Zed's branch diff (changes since the merge base, like a PR) in a new Zed window. A HEAD that isn't checked out goes in a separate review worktree, so the user's own checkout is never touched. Run it from the repo, or pass `-C <repo>`.

## Argument order: BASE first, HEAD second

`zed-review [BASE] [HEAD]`:
- BASE is what the changes are measured against.
- HEAD is the branch being reviewed.
- **One argument is always BASE**, compared against the user's own working tree.

So a teammate's branch always needs **two** arguments. `zed-review sam/login-fix` is wrong: it diffs the user's tree against Sam's branch.

| Request | Command |
|---|---|
| "my changes" / "my branch vs main" | `zed-review` (base = remote default branch) |
| "my changes vs develop" | `zed-review origin/develop` |
| teammate's branch, or a PR | `zed-review origin/<PR base> origin/<their branch>` (no PR: base is `origin/<default>`) |
| two given refs | `zed-review <base> <head>` (also accepts `base...head`) |
| "clean up review worktrees" | `zed-review --cleanup --all` (this repo only; refuses dirty ones, so add `--force` only if the user says so) |
| "what reviews are open" | `zed-review --list` |

Branch names work with or without `origin/`. The launcher fetches first and falls back to `origin/<name>`.

## Choosing BASE for someone else's work

Review against what the PR merges into, not an assumed `main`:

For someone else's work, pass **both** BASE and HEAD as `origin/<branch>`. The launcher fetches first, so remote refs are current. A local copy (for example from `gh pr checkout`) may be stale and would show old code.

1. **A PR number was given:** `gh pr view <n> --json headRefName,baseRefName,title`, then run `zed-review origin/<baseRefName> origin/<headRefName>`.
2. **A person was named:** the name may not be their GitHub login. Look them up in this order, keeping only results whose `author` (or branch prefix) actually matches the person, and stop at the first step that leaves a match:
   - `gh pr list --author <name> --json number,headRefName,baseRefName,title`;
   - `gh pr list --json number,headRefName,baseRefName,title,author`, matching the name case-insensitively against `author.login` and `author.name`, and against the branch prefix (e.g. `sam/…`).
   - If that returns nothing, or gh isn't available, try `git branch -r --list '*<name>*'`.
   - If one PR matches, use its `baseRefName`. If that field is empty or missing, get it with `gh pr view <number> --json baseRefName`. With no PR, use the remote default branch as BASE (`git symbolic-ref --short refs/remotes/origin/HEAD`, e.g. `zed-review origin/main <branch>`).
   - If a PR matched but its base still can't be found, use the remote default branch and tell the user which base you assumed.
   - **If more than one branch or PR matches, ask which one.** List them with their titles.
3. **A branch was named:** check `gh pr list --head <branch> --json baseRefName`. If a PR exists, use its base. Otherwise use the remote default branch.

## Running it

- Run it once, for real. Use `--dry-run` only when asked to preview.
- Report it in one line: what was opened (head vs base, plus the PR number and title if there is one) and the worktree path when one was used.
- Repeat any `zed-review:` notes it printed, such as "has uncommitted changes; not updating" or "N commits behind its upstream". They mean the review may not show the latest code.
- Running it again for a branch that already has a review worktree reuses that worktree. A detached one is updated to the latest push. One the user has put on their own branch is left alone, and the launcher prints a note saying so; pass that note on.
- A teammate's branch opens **detached**. If the user wants to commit fixes during review, tell them to create a branch in that worktree first.

## If it fails

- `zed-review: command not found`: tell the user to install it with `ln -sf ~/dev/personal/zed/script/zed-review ~/.local/bin/zed-review`. Don't fall back to `git diff` or stock `zed`, which can't open this view.
- `zed-dev` not found, or Zed reports an unknown `--branch-diff` flag: the forked Zed isn't installed. See `~/dev/personal/zed/script/zed-review-UPDATING.md`.
- `unknown ref '<x>'`: the branch doesn't exist locally or on origin. Show the user close matches from `git branch -r`.
