---
# inkscape-cloud-architect-o0kc
title: collect marks every account failed when optional AWS calls return an error
status: todo
type: bug
created_at: 2026-11-26T08:33:25Z
updated_at: 2026-11-26T08:33:25Z
---

`rme collect_customer improvement-it` (run 2026-11-20) wrote a manifest with `complete: false`, `collected: []` and all 17 accounts in `failed` with reason "collect exited non-zero".

The data itself is complete: every account has the same command outputs in all 17 regions. The only differences between accounts are three calls that are expected to fail on some accounts:

- `securityhub-describe-hub` (Security Hub not enabled)
- `iam-get-account-password-policy` (no password policy set)
- `organizations-list-accounts` (only allowed from the management or delegated account)

These errors likely make the per-account collect exit non-zero, so a complete account is reported as failed.

## Expected

- Expected "not enabled / not found / not allowed here" errors do not fail an account.
- When an account does fail, the manifest records the actual error (stderr or failing command), not only "collect exited non-zero".

## Workaround

Manifest was edited by hand to move all accounts to `collected`.
