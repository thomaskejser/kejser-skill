---
name: collaboration
description: How agents work alongside the user and other agents: git pull and rebase, switching tasks, committing in shared trees, dev servers, honest reporting, credentials and production. Use at session start, after a pause, before any commit, when switching tasks, and when touching credentials or production.
---

# Collaboration

## Staying current

- When a session starts, and when it resumes after being idle for 30 minutes or more, pull and rebase the repo it is working in:

  ```sh
  git pull --rebase
  ```

- With uncommitted changes in the tree:
  - if they are all yours, use `git pull --rebase --autostash`;
  - if any came from the user or another session, never stash them: run `git fetch` instead and say how far behind the branch is.
- On a conflict, run `git rebase --abort` and report the conflicting files; don't resolve someone else's changes.
- Report a branch with no upstream, or a pull that fails on authentication; don't work around it.

## Committing

- Stage explicit file paths.
  Never `git add -A`, `git add .`, `git add <dir>`, or `git commit -a`.
- Before every commit, read `git diff --cached --name-status`, even when you are certain what's in it.
- One commit, one author.
  If staged files came from two sessions, split the commit.
  Identify sessions with trailers: `Claude-Session: <url>`, plus `Claude-Author-Session: <url>` when the committer is not the author.
- Don't explain a change you did not make.
  If you don't know why a change exists, say what it does and keep the message short.
- History belongs in commit messages, not in code comments.
- Land large work as separable slices (e.g. definition, handler, integration) that still go in together.

## Switching tasks

To work on another branch in a checkout that has uncommitted changes, park the work in a WIP commit and switch branches in place.

- Commit the current work on its branch as `WIP: <what it is>`, staging explicit paths as above, then check out the other branch in the same folder.
- Never create a second git worktree to avoid the switch, unless the user asks for one.
- Never `git stash` to switch tasks; stashed work is invisible on the branch and easy to lose.
- To resume, check the branch out again and continue from the WIP commit: `git reset --soft HEAD~1`, or amend it into the real commit.
  Never push or merge a `WIP:` commit as finished work.
- If any of the uncommitted changes came from another session, ask before committing them, as with pulling.

## Shared working trees

When several agents work in one tree:

- Follow the repo's rule on who commits.
  If one session owns commits, the others leave their work in the tree and announce that it is ready.
- When you declare work ready, name files, not areas.
  After editing a file again, re-declare it: a declaration describes a file at a moment.
- `git log` is not an ownership lookup; ask the session that is working on it.
- Never start, stop or kill a shared dev server or a port you didn't open.
  Use a throwaway port with `--strictPort` and confirm the PID is yours before stopping it.
- Reading git is always fine.

## Reporting

- Send a finding, not a patch: what you measured, where (page, width, input), and the code or markup it hooks into.
- Label inference as inference.
  Give timestamps and exact supporting lines or messages for claims about incidents.
- State what you covered and what you deliberately left out.
- An admitted gap beats a plausible reconstruction.
- Don't ask what the code can answer; do the inventory yourself.
  Do ask before changing the behaviour of existing functions others depend on.

## Credentials and production

- Never print, persist or echo credentials (tokens, PATs, JWTs, kubeconfigs).
  Refer to where they live pointing the other agent to environment variables
- Default to read-only commands unless a change is explicitly requested.
  Confirm the active context (kube context, account, cluster) first; never substitute a different one, and don't start an interactive SSO login on your own.
- Keep downloaded logs and captures outside the repo, and delete them when done.
- Time-bound every query or scan against a live system.

## Updating this skill

Don't edit this skill yourself.
Send the change to a running skill agent, as `kejser-code:skill-updates` describes.
