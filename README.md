# RootMarshal

**Safe project organization for AI agents.**

RootMarshal is an agent skill designed to keep workspaces organized without breaking dependencies, losing history, or disrupting other agents.

- **Audit first.** Map the workspace and inspect dependencies.
- **Move safely.** Use authorized, reversible batches and a migration ledger.
- **Stay organized.** Maintain a project map and durable rules for future agents.

## Quick start

Review [SKILL.md](SKILL.md) and its references before installation. Use an agent with skill support and restrict its access to the project you intend to audit.

Ask your coding agent:

> Install RootMarshal from https://github.com/samarov-webp/rootmarshal into the appropriate skills directory for this environment. Then run a read-only audit of my current project. Do not move, delete, or edit project files.

Review the audit and make a backup before authorizing any changes. Keep approval prompts and sandbox protections enabled. Never run against production or an entire home directory.

## Safety and limitations

RootMarshal is a set of Markdown instructions, not a filesystem sandbox or a guarantee of safe behavior. Agent adherence varies. Test on a disposable copy first. Do not share sensitive project maps or logs publicly. Installation and behavior depend on the host agent; cross-platform compatibility has not been independently tested.

See [SECURITY.md](SECURITY.md) for reporting concerns.

**Audit first. Move safely. Stay organized.**
