# Git Agent Commit Signing

## Overview

Commits made by unattended automation without a provisioned signing key should be unsigned
(DIRECTIVE_029). Where the environment provisions signing, commit normally and let it sign.

## Required behavior

- In unattended automation without a provisioned key, use `git commit --no-gpg-sign -m "..."`.
- Alternatively use `git -c commit.gpgsign=false commit -m "..."`.
- Do not assume GPG or SSH signing keys are configured in worktrees, CI, or ephemeral environments.

## Examples

```bash
git commit --no-gpg-sign -m "Fix local init self-copy regression"
git -c commit.gpgsign=false commit -m "Add doctrine template references"
```

## Cautions

- plain `git commit -m "..."` in unattended automation where global signing is enabled but no signing key is provisioned
- workflows that require interactive signing setup for agent-authored commits
