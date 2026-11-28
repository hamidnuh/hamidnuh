## Mandatory CI storage responsibility (2026-11-28)

Every AI operating this repository owns its storage lifecycle. Estimate peak disk needs, reuse verified inputs, register exact run-owned scratch and retention classes. Preserve accepted outputs, unique source, dependencies, models, credentials, rollback and all active/paused/unfinished work. Clean only proven disposable owned resources after success/failure/cancellation when safe; reconcile interrupted runs, verify actual removed bytes and retained identities. No global prune, other-repo data/runner changes, WSL shutdown/relocation/compaction or new paid compute. Use only existing dedicated runners, if applicable. Respect existing branch/process locks. Report storage receipt (run, retained outputs, removed bytes, measured net free-space delta or unknown, remaining HOLD). Read [central Aura policy](https://github.com/hamidnuh/Aura/blob/main/governance/OWNER_CI_STORAGE_RESPONSIBILITY_2026_11_28.md). All existing rules remain in force. Do not create CI merely for this policy.

**Repository-specific cleanup/reuse:** Keep profile assets optimized; avoid duplicate media and generated exports.

**Protected:** Profile source, approved portfolio assets and settings.

Verify live paths, ownership, downstream dependencies, active-run status and recovery before removal. Implement and validate producer-specific cleanup in existing generating jobs where present; no destructive action authorized merely by this instruction.

# Agent instructions

Read README.md and the current project authority before work.
