# Afrowave AI Settings

**Shared, open, vendor-neutral agent instructions, prompt templates and coordination standards.**

This repository is the canonical home for reusable Afrowave AI-agent settings. It is designed for RCommander, Codex CLI, Hermes, Goose, Ollama-based workers and future runtimes. Agents are independent collaborators; RCommander may coordinate their tasks without requiring all work to run inside RCommander.

## Start here
1. Read [Common Agent Charter](standards/COMMON-AGENT-CHARTER.md).
2. Read [Main-first Git Workflow](standards/GIT-WORKFLOW.md).
3. Read the local project's AGENTS.md, implementation plan, status and handoff. **Project-specific rules and the owner's explicit instructions remain authoritative**; never weaken safety or skip verification.
4. Choose the [generic project template](templates/AGENTS.md) or [task prompt](templates/TASK-PROMPT.md), adapt to the actual runtime and project, and record the settings version/source.
5. For future architecture, read [External Agent Orchestration & Agent Lab](standards/AGENT-LAB-ROADMAP.md).

## Repository layout
| Path | Purpose |
| --- | --- |
| `standards/COMMON-AGENT-CHARTER.md` | Collaboration, honesty, permissions, handoffs |
| `standards/GIT-WORKFLOW.md` | Keep main current; small verified PRs; multiple worktrees |
| `standards/AGENT-LAB-ROADMAP.md` | Future agent registry, CLI adapters, qualification and benchmarks |
| `templates/AGENTS.md` | Starter instructions for a new repository |
| `templates/TASK-PROMPT.md` | Reusable bounded task assignment and handoff |
| `templates/AGENT-PROFILE.yaml` | Example agent/runtime/model capability profile |
| `templates/HANDOFF.md` | Durable cross-agent checkpoint |

## How to use
For a new project, copy `templates/AGENTS.md` to the project root and replace placeholders. Point agents to this repository **and** retain essential rules locally: not every agent can fetch a URL or automatically read a remote document. Check how each runtime loads instructions before enabling it. An external link is a reference, not proof the instructions were loaded.

Suggested reference: `https://github.com/afrowaveltd/AISettings`.

## Operating principles
- **Main is integration truth**, not a shared scratchpad. Small, isolated branches and worktrees; tested PRs merged promptly, never by bypassing review or CI.
- Record branch owner, base/head SHA, test evidence, PR and whether changes reached main.
- Use honest checkpoints when budget or context is limited. Never silently leave incomplete work marked done.
- Preserve user control over prompts, provider choice, permissions and costs.
- Credit third-party authors and respect licenses. Be respectful, helpful and candid about blockers.
- Distinguish **planned**, **implemented** and **verified** capabilities.

## Status
These are reusable policy and planning documents. They do **not** mean all agent runtimes already support automated import, full CLI tracing or resume. Those integrations require separate implementation and testing.

## Contributing
Propose small, reviewable changes via pull requests. Preserve backward compatibility where possible and explain migrations. Do not commit credentials, private prompts containing secrets, or user data.

Afrowave — tools and cooperation for people.
