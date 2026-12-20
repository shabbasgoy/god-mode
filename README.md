# God Mode

God Mode is a starter workspace for **Claude Duet and Claude Code**. It puts task intake, implementation, testing and review into one workflow that can run locally or in a Claude Code cloud session.

1. **Coordinator (Duet):** Define the goal, constraints and checks, then hand the task to Claude Code when coding is needed.
2. **Implementer (Claude Code):** Make the smallest change that meets the brief and run focused tests.
3. **Reviewer:** Inspect the diff and the test results, and call out anything unverified before shipping.

## Repository and plugin catalog

The public repo contains the workspace guide and this catalog. The tools below are upstream projects or optional plugins; they are **not vendored, installed, or enabled** here.

| Source | Purpose |
| --- | --- |
| [Anthropic Claude Code](https://github.com/anthropics/claude-code) | Local and cloud coding agent, with settings and workflow examples. |
| [Claude Code Setup](https://github.com/anthropics/claude-plugins-official) | Recommends project-specific skills, hooks and integrations. |
| [Anthropic Claude add-ons](https://github.com/anthropics/claude-plugins-official) | Code Review, PR Review Toolkit, TypeScript LSP, GitHub MCP and Context7. |
| [Claude Mem](https://github.com/thedotmack/claude-mem) | Searchable memory and task handoffs across sessions. |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Helps keep code changes small and simple. |
| [Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills) | State assumptions, avoid overbuilding, keep edits scoped and verify results. |
| Unslop | Reviews UI design and flags generic patterns. |
| Google Elephant & Goldfish Model | Records design decisions and checks for drift through draft and review cycles. |
| [Superpowers](https://github.com/obra/superpowers) | Planning, debugging, test-driven development and agent workflows. |
| [RTK](https://github.com/rtk-ai/rtk) | Filters verbose terminal output. End-to-end token savings vary. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes code relationships so agents can navigate a repository. |
| Claude-BugHunter | Listed for licensing and responsible-use documentation only; no tooling included. |
| [Small Business](https://github.com/anthropics/knowledge-work-plugins/tree/main/small-business) | Optional Duet workflows for sales, finance, operations and hiring. |
| [Claude Duet Bridge](https://github.com/calebgrimes/claude-duet-bridge) | Optional third-party connection from Duet to a local Claude Code runner. Use native handoff first. |

### Plugin functions

- **Code Review** and **PR Review Toolkit:** general and focused review passes, including tests and error handling.
- **TypeScript LSP:** editor diagnostics and navigation. **GitHub MCP:** repository tools. **Context7:** library documentation lookup.
- **Ponytail**, **Superpowers**, **Claude Mem**, **Claude Code Setup** and **Small Business:** optional workflow plugins. Claude Mem has separate CMEM Pro, Cursor, Cloud and Grok Bot variants.
- **Claude Code reference modules:** Agents MD, Diff, Easel, Telemetry, Privacy, HIPAA Default and Security Default. These are references, not assurances of compliance or security.

### Skill families

| Family | Skills and workflows |
| --- | --- |
| Planning and review | Brainstorming, writing plans, design drafts, resolving review feedback and reporting drift. |
| Development | Scoped implementation, delegation, Git worktrees, test-driven development, systematic debugging and completion checks. |
| Simplicity and design | Assumptions and verification, code simplification, technical-debt audits, and UI critique. |
| Codebase navigation | CodeGraph language support and agent evaluation, codebase learning, search and repository recaps. |
| Session and release operations | Memory search, handoffs, progress tracking, release checks and digests. |
| Business operations | Sales, finance, marketing, operations and hiring workflows. |

## Start a session

- **Local:** Open this repo in Claude Code. Use the coordinator, implementer and reviewer roles above to plan the task.
- **Cloud:** Open [Claude Code on the web](https://claude.ai/code), grant GitHub access to the repository that holds the actual work and select its intended branch. Use Duet’s native Claude Code handoff if available.
- **Optional tools:** Install only what the task needs using the upstream instructions. Keep account credentials out of Git, and do not auto-start third-party connectors.
