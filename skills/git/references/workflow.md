# Git state, synchronization and delivery

The entrypoint owns branch/commit naming, the intended snapshot, basic safety and the decision to commit. This reference adds concrete command sequences and remote/PR/MR behavior. Use the repository's existing policy, not a new branching model.

## Read state before choosing a command

```bash
git rev-parse --show-toplevel
git status --short --branch
git diff --stat
git diff --cached --stat
git ls-files --others --exclude-standard
git status --ignored --short
git branch -vv
git log -5 --oneline
```

Inspect changed filenames before opening sensitive content. Use a redacting scanner if configured, and never paste secrets into logs or reports. Check configured user.name and user.email locally as appropriate. A detached HEAD, unborn branch, merge, rebase or cherry-pick in progress changes the workflow. Do not create a normal delivery commit over an unfinished operation. On an unborn branch git log can fail normally; inspect the index and symbolic branch instead. For remote-only work skip these local commands.

Stage explicit paths with git add -- path and inspect the actual index:

```bash
git diff --cached --name-status
git diff --cached --stat
git diff --cached --check
git diff --cached
```

Apply the entrypoint's snapshot, testing and naming rules. Capture the reviewed index tree with `git write-tree` when precise snapshot identity matters, recheck it after validation, and verify the actual commit tree and parents after committing. If another process or hook changes the snapshot, inspect the difference and rerun affected checks. Do not claim the previously tested tree is the new commit. Check `git show --stat HEAD` and `git status --short --branch`.

## Synchronize without discarding work

Identify the exact remote and branch and confirm the user's authorization before writing to it. Avoid exposing embedded credentials from remote URLs. Fetch the intended branch and inspect its observed tip before deciding whether integration is needed.

```bash
git fetch origin refs/heads/main
git rev-parse HEAD
git rev-parse FETCH_HEAD
git log --left-right --oneline HEAD...FETCH_HEAD
```

Record the observed SHAs immediately; FETCH_HEAD is mutable. Use `git merge-base --is-ancestor` in both directions on the recorded SHAs (exit 1 means not an ancestor; other errors need investigation). If equal, no integration is needed. If only behind and the branch and worktree are safe, an authorized `git merge --ff-only <observed-remote-sha>` can update it. If ahead and normal delivery is authorized, push the reviewed branch or commit. If diverged, inspect incoming changes, including tree diffs for unrelated history, and follow the repository's merge/rebase policy. Do not choose rebase for published commits unless it is authorized and appropriate. Resolve conflicts semantically and test the combined result. Avoid blind git pull, git reset --hard, git clean or stashing another person's work.

A normal authorized push can use git push origin HEAD:refs/heads/main for a main-only repository; substitute the actual authorized remote and branch. A rejected non-fast-forward push is a signal to fetch and inspect again, not permission to force push. For an explicitly authorized rewrite, follow the single-snapshot reference when applicable and use an expected SHA lease on the exact remote ref. API connectors must provide equivalent expected-old protection or stop rather than issuing an unconditional update.

Verify the actual remote ref (for example `git ls-remote --heads origin refs/heads/main`), not just the local tracking branch. If another writer advances it, inspect the actual state before drawing conclusions.

## Remote-only repository tools

Read the exact repository, branch, commit/tree and relevant policy. Record the observed head and full base tree. Preserve unaffected entries and verify the complete proposed tree, commit parents, message and authorized identity. For normal delivery, create a child of the observed head, then use a non-forced update that rejects divergent changes; use an expected-old condition where supported. Do not confuse a connector returning a commit SHA with an actual branch update. If the ref cannot be updated safely, report the prepared commit separately. Root replacement requires the single-snapshot procedure and an atomic expected-old condition or equivalent lease. Do not emulate a lease with a separate read followed by unconditional force. Verify the returned ref and actual CI. Remote-only tools cannot inspect local worktrees, hooks, unstaged edits or locally configured identity. State those limits; access is not itself authorization.

## PR/MR delivery when allowed

Check whether the repository uses direct main delivery or a review branch. When PRs/MRs are allowed and requested, use the actual task key and a concise branch name from the entrypoint. Identify base and head, inspect the complete proposed diff, check for existing requests and preserve review history. The title should describe the actual outcome; the body should cover why, what, tests, risk and any related issue. Do not create an unsolicited PR, add reviewers, merge, bypass required checks or delete a branch outside scope.

Before an authorized merge, verify the current head SHA, review state, required check results and merge policy. A base branch update can invalidate earlier evidence. Closing keywords can close issues when a change reaches the host's configured default branch; use them only for intended closure. Use the repository's supported merge/squash/rebase mode, then verify the resulting target branch and actual CI. If a merge queue exists, distinguish queue entry from completed merge. Closing a PR/MR is not necessarily merging it.

## Recovery choices

For authorized untracking, use `git rm --cached -- <path>` for only the intended file. Confirm the local copy remains and the staged deletion is correct. Plain git rm deletes the local file too. Do not use -f to bypass a conflicting index without understanding it.

| Problem | Action |
| --- | --- |
| Accidentally staged a file | Unstage only the intended path, retain working copy. |
| Local change belongs to another task | Preserve it; stage the requested scope or use an authorized isolated workspace. |
| Commit is already shared and must be undone | Prefer an authorized revert that preserves history; check resulting behavior. |
| Local unpublished commit needs correction | Amend only when ownership and scope are clear. |
| Conflict or rejected lease | Inspect actual state and incoming changes; resolve deliberately, never advance the lease silently. |
| Credential exposed | Stop redistributing it, arrange authorized rotation and incident handling; history cleanup alone cannot revoke it. |

Use git status to identify an ongoing operation. Do not run abort/continue blindly when someone else started it. Reflog is useful for local recovery, but it is not proof that a hosted object or credential has disappeared. The git-ignore skill owns pattern design; this skill owns untracking and repository history operations.

## Evidence

Report local/remote commit IDs, branch, subject, check results, current worktree and remaining delivery state. Explicitly distinguish prepared, committed, pushed, queued, merged and verified. No agent attribution belongs in commit messages or author fields. Source-license notices stay in repository files.
