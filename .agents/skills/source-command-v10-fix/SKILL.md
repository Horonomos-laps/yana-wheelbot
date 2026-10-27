---
name: "source-command-v10-fix"
description: "Migrated source command `v10-fix`"
---

# source-command-v10-fix

Use this skill when the user asks to run the migrated source command `v10-fix`.

## Command Template

You are applying v10 reliability fixes.

Rules:
- Fix only concrete failures from `/v10-audit` or `.Codex/scripts/verify-Codex-pack.sh`.
- Do not add new agents unless `agent-gardener` proves no existing agent can cover the role.
- Do not add TypeScript kernels, stub tools, demo loops, or unrelated application code.
- Every fix must include a verification step.

Procedure:
1. Run `.Codex/scripts/verify-Codex-pack.sh`.
2. Fix failures first, warnings second.
3. Re-run the verifier.
4. Report exact files changed and exact verification output.
