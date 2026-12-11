# P1AY 2.0 beta
## Your Data. Rules. Decisions.

Your work moves between conversations, projects, and AI agents. Your context should move with it.

**P1AY gives compatible AI agents a shared foundation: your decisions, projects, sources, and rules — in files you control.**

Discuss an idea with one agent. Develop it with another. Continue from the context you’ve already built.

**2.0 beta brings a rebuilt core, new Context, State Navigator, and Handshake into one compact, open-source package.**

## What’s new

### Rebuilt core
**A shared foundation for your AI workflow.**

The release CORE brings the operating rules together in one self-contained file: how agents read context, distinguish evidence from interpretation, propose changes, and check results.

- Full rule texts assembled into the release CORE.
- Separate layers for personal context, communication style, and history.
- One designated writer to reconcile updates.
- A shared TEMP queue for proposals from other agents.

Your statements, AI suggestions, and unresolved questions remain distinguishable as the context grows.

### New Context / MAP
**Keep the history. Find what matters now.**

Context connects your archive with the work in front of you. Sources and history form the underlying knowledge base; current information gives agents a focused starting point.

- Organize sources and extended history.
- Keep current context connected to its evidence.
- Preserve corrections and the decisions behind them.
- Load relevant material when the task calls for it.

Build on what you already know, with a path back to where it came from.

### New State Navigator
**Understand where you are. Choose your next move.**

State Navigator connects your current state, your intended direction, and a practical action.

Its framework follows a complete transition:

- **Observe:** describe the current state and circumstances.
- **Choose:** identify the desired change.
- **Prepare:** check resources, conditions, and constraints.
- **Act:** take a manageable step.
- **Review:** use feedback to adjust the next move.

Observations, hypotheses, actions, and outcomes stay connected over time.

### Handshake / Pact
**Make the agreement explicit.**

Shared work needs clear terms: who participates, what is shared, which actions are allowed, and how the agreement can change.

Handshake brings that structure into P1AY through an experimental agreement and scoped-access workflow.

- Versioned terms and participant approval.
- Defined resources, purposes, and permitted actions.
- Permission checks within the controlled gateway.
- Revocation and a record of agreement changes.
- Agreement building, PDF review, and a signing-provider adapter.

A foundation for collaboration between people and AI on agreed terms.

## One compact distribution

The package brings the core and all three modules together with the tools to get started:

- **Installer** for fresh setups and existing installations.
- **Migration safeguards** with backup and preservation checks.
- **English and Russian onboarding.**
- **Pulse dashboard builder** for viewing structured context.
- **SHA-256 manifest** for checking file integrity.
- **Open source** for inspection, testing, and contribution.

Personal templates start empty. You choose the context to bring into your installation.

## Shared context across agents

P1AY uses readable files in a folder you control.

Compatible clients load the same foundation. Other agents submit proposed updates through TEMP, and the designated writer reconciles them into the canonical context.

For cross-device file synchronization, use your configured Google Drive setup. Each AI client needs access to the relevant files and integration with the protocol.

**The aim is continuity: carry decisions, corrections, and useful context into the next piece of work.**

## Work in progress — built for testing

The architecture lays the foundation for stronger agent coordination, independent verification, and explicit permission boundaries.

This beta opens that work to inspection and practical testing. We want concrete examples of what works, what breaks, and what needs to change.

### Put it through your workflow

- Correct a fact, then check what the next session remembers.
- Hand a project to another agent and see whether it preserves the decisions.
- Submit conflicting updates and inspect how they are handled.
- Update an earlier installation and check that your data survives.
- Test Handshake approvals, scope changes, and revocation.

When reporting an issue, include:

- Your AI client, operating system, and Python version.
- The steps to reproduce it.
- What you expected.
- What actually happened.

Use synthetic data for initial tests and remove personal information or credentials from reports.

## Get started

1. Download **P1AY_2.0_BETA.zip**.
2. Attach it to a compatible AI client with ZIP-reading and Python execution capabilities.
3. Write **“Install P1AY”** — or **«Установи P1AY»**.

You can also unpack the archive and run the included installer with Python 3.8+.

**Explore the source. Test the workflow. Help shape the next version.**

## Open source

P1AY is distributed under the **MIT License**.

Inspect it, adapt it, and contribute improvements.

**Your Data. Rules. Decisions.**
