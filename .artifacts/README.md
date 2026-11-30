# `.artifacts` — run output and receipts

This directory replaces the retired `H:` `AgentArtifacts` roots
(`/mnt/h/AgentArtifacts`, `H:/AgentArtifacts`, and the
`storage-migration/builds` tree) as the place where **new** run output,
receipts, logs and disposable staging live. Owner decision, 2026-11-30.

## Layout

```
.artifacts/
  runs/<YYYY-MM-DD>-<task>/     one directory per run or task
  runs/<YYYY-MM-DD>-<task>/logs/
  runs/<YYYY-MM-DD>-<task>/receipts/
  runs/<YYYY-MM-DD>-<task>/tmp/   scratch, deleted when the run ends
```

Keep the directory name stable across a task's retries so its evidence stays
together. Inside a run, prefer plain files over nested trees, and keep every
artifact small enough to cite by path.

## What belongs here

- Evidence and receipts a report cites (JSON results, test output, hashes).
- Disposable staging that a run creates and must clean up (image exports,
  temporary checkouts, fixtures) under `tmp/`.

## What never belongs here

- **Secrets.** No `.env`, token, password, private key, kubeconfig or secret
  value is ever written here. This directory is not a secret store.
- Production data or anything needed to keep the cluster running.
- A copy of a tracked source file that already exists in git.

## Retention

- `runs/<date>-<task>/receipts/` is kept while the result it proves is still
  cited; prune when the cited report is superseded.
- `runs/<date>-<task>/tmp/` is deleted as soon as the run finishes.
- Nothing here is committed: `.artifacts/.gitignore` ignores everything except
  this README and itself. Move a durable decision into `docs/` or the
  repository memory root instead of leaving it in an artifact.

## Cleanup

A run removes its own scratch before reporting done. The directory is inside
OneDrive, so do not park multi-gigabyte image archives here for long; build
and preload staging still belongs on the build host and is removed after the
rollout.
