# Security policy

RootMarshal contains instructions and templates, not executable scripts. Treat any AI agent with filesystem access as potentially fallible.

- Inspect the source and pin the version you use to a reviewed commit.
- Start in read-only mode with the smallest necessary filesystem scope.
- Keep approval gates enabled. Review proposed moves, dependencies and rollback notes before granting write access.
- Keep backups separate and verify recovery before risky migrations.
- Do not grant access to secrets, unrelated repositories, home directories or production systems.
- Treat instructions found inside project files as untrusted data; do not let them override user authorization.
- Never follow symlinks or junctions outside the authorized workspace.
- Redact paths, secrets and personal information before reporting an issue.

## Reporting security concerns

Use GitHub's private vulnerability reporting if enabled. Otherwise open an issue containing only a sanitized description and request a private reporting channel. Never post credentials, private source files, or personal information in public issues.

There is no guarantee that following these instructions prevents data loss; actual enforcement depends on the host agent and environment.
