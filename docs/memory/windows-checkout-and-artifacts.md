---
{"version":1,"scope":"repo","owner":"opencode-memory","id":"windows-checkout-and-artifacts","title":"Canonical checkout is the Windows clone; new run output goes to the repo's .artifacts","tags":["checkout","artifacts","paths","windows","handoff"],"kind":"decision","updated":"2026-11-30","verified":"2026-11-30","sources":["AGENTS.md",".gitattributes",".artifacts/README.md","opencode.json","docs/operations/handoffs/opencode-takeover.md"]}
---

On 2026-11-30 the owner directed that work move to the Windows clone
`C:\Users\james\OneDrive\Documents\repos\branconet-homelab` on
`codex/seerr-cluster-security`, and that the retired `H:` `AgentArtifacts`
roots be replaced by a `.artifacts` folder in the repository.

- The Windows clone is the canonical working checkout. The WSL checkout
  `/home/brajam/repos/branconet-homelab` is a read-only fallback: never edit or
  commit there.
- This supersedes the earlier "one checkout in WSL" rule and any instruction to
  create another checkout.
- New run output, receipts, logs and disposable staging go to
  `<repo>/.artifacts/runs/<YYYY-MM-DD>-<task>/{logs,receipts,tmp}`, described in
  `.artifacts/README.md`. `.artifacts/.gitignore` keeps the tree out of commits
  except that README and the ignore file, and no secret is ever written there.
- The `H:` `AgentArtifacts` roots are retired for new output as of the same
  date. Historical receipts keep their original `H:` paths as facts; they are
  not rewritten, migrated or re-owned.
- Consequences recorded on the same date: `opencode.json` MCP entries launch
  with `py -3` and Windows absolute paths; `.gitattributes` pins LF so
  `core.autocrlf=true` stops producing phantom diffs; the `bortus` MCP tests are
  POSIX-only and skip with a stated reason on Windows; `agent-browser` still
  needs a WSL session until a Windows launcher exists.
