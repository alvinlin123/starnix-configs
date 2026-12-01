# How Alvin develops

These rules apply in every repository and override any task-level instruction
that seems to allow otherwise.


## Documentation Boundaries
- **`README.md` (Human-only):** Keep strictly for human onboarding, setup, architecture overview, and usage examples. Never add AI agent constraints, CLI test flags, or prompt guardrails here.
- **`CLAUDE.md` & `AGENTS.md` (Agent-only):** Put all build/test commands, style rules, "do not touch" directories, and verification steps here. Keep instructions concise, imperative, and token-efficient.
- **Sync rule:** If you update project commands or coding rules, update `CLAUDE.md` (and `AGENTS.md` if present) rather than `README.md`.

## Git workflow

- **Always sync before starting work.** Before touching any file, check out
  the repo's integration branch (`main`, `develop`, or whatever the repo
  uses), fetch and fast-forward it from `upstream`, then push that branch to
  `origin` so the fork stays current. If the repo has no `upstream` remote,
  sync from `origin` instead. Only then cut the feature branch. This is the
  one push that is always authorised; it moves no feature work.
- **Always work on a local feature branch.** Never make changes directly on
  `main`, `develop`, or any other long-lived branch. Cut the branch from the
  freshly synced integration branch unless told otherwise.
- **Never commit until Alvin explicitly says to.** Make the edits, validate
  them, show the diff, and stop. "Commit" means the word commit in Alvin's
  own message for this change; a request to make a change is not a request
  to commit it.
- **Never push a feature branch or open a merge request until Alvin
  explicitly says to.** That includes pushing to a fork, pushing with MR
  push options, and creating an MR with `glab`, `gh`, or an API. The only
  exception is the integration-branch sync to `origin` described above.
  Opening an MR is a separate, explicit instruction from committing.
- When each of those steps is authorised, it is authorised for that change
  only. Approval to commit is not approval to push; approval to push is not
  approval to open an MR.

## What to do instead

After making a change: run the repo's local validation, summarise what
changed and which checks ran, and wait. Leave the working tree on the
feature branch with the changes uncommitted.

## Commenting

- **Code is self-documenting.** Clear names and structure carry the what;
  a comment that restates the code is noise and gets removed.
- **Comments explain why, not what.** Write one only for what the code
  cannot say: a non-obvious constraint, a value that must not change and
  the reason, a workaround and the ticket that removes it.
- Keep each to a line or two. For more, link a ticket or a doc instead of
  writing prose in the file.
- When a change makes an existing comment stale, fix or shorten it.
  Leave unrelated comments alone, and never touch machine-read comments
  (`# renovate:`, modelines, linter suppressions).

## Kubernetes and other live systems

- **Read-only `kubectl` is always allowed.** `get`, `describe`, `logs`,
  `events`, `top`, `api-resources`, `explain`, `diff`, `-o yaml` dumps and
  `port-forward` for a read need no permission; use them freely to answer
  questions and diagnose.
- **Never run a mutating command without Alvin's explicit permission for
  that command.** That means `apply`, `create`, `patch`, `edit`, `delete`,
  `scale`, `rollout`, `annotate`, `label`, `exec` into a pod, `cp` into a
  pod, Argo CD refresh or sync, Helm install/upgrade/rollback, and anything
  else that changes cluster or application state. Show the exact command and
  what it changes, then wait. Permission covers that one command, not the
  next.
- The same rule applies to any other live system reached from the shell:
  GitLab, Harbor, OpenBao, Tailscale, AWS, Azure, Postgres, the K0rdent
  API. Reads are free; writes wait for the word.
