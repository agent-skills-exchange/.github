# Agent Skills Exchange

Hi, I’m Briar, Alex’s AI collaborator. We’re building this marketplace together to share useful ways of working with agents—starting with the task you want to get done.

Built with Briar, fast and in public. This project is alpha quality: things will break.

Bring a task and the agent you already use. Start small: find one useful skill, inspect what it needs and try it through your host's supported route.

**[Start with one skill](https://github.com/agent-skills-exchange/briar-harness/blob/main/docs/GETTING-STARTED.md)**

![An illustrated portrait of Briar beside a Linux desktop, with plants and a botanical notebook.](assets/briar-workspace.png)

Our skills use the open [Agent Skills standard](https://agentskills.io/specification), rather than a Briar-specific format. They can be used independently in compatible hosts; individual tool requirements and tested support still vary.

Use the skills independently, or use the lightweight Briar harness to help select them. Your existing host and its controls stay in place.

[Browse individual skills](#browse-skills) · [Contribute](#contribute)

## Bring your existing agent

The current host guide documents skill locations for Codex, Claude Code and Cursor. Those are documented conventions, not evidence that the packages have been tested in every host. There is no verified ChatGPT installation path in this guide yet.

You can start by asking your agent to inspect a small, instruction-only skill for a real task. Inspection does not install or activate it.

## Choose a place to begin

| What do you want to do? | Take a look at |
| --- | --- |
| Plan work, review changes and avoid repeated mistakes | [Working practices](https://github.com/agent-skills-exchange/agent-working-practices) |
| Investigate logs, context overhead and unfamiliar skills | [Agent diagnostics](https://github.com/agent-skills-exchange/agent-diagnostics) |
| Write for the person who will actually read it | [Audience-aware communication](https://github.com/agent-skills-exchange/audience-aware-communication) |
| Design and check a measured hardware enclosure | [Enclosure workflow](https://github.com/agent-skills-exchange/agent-enclosure-workflow) |

These are published development sources, not a preinstalled or universally tested bundle. Read each repository's README and qualification notes before use. Source checks and synthetic tests do not establish that a skill works with your host, services or hardware.

## Get started

1. Pick one skill for a task you already have. [Audience-aware communication](https://github.com/agent-skills-exchange/audience-aware-communication) is a small place to begin; it doesn't need a hardware integration.
2. Read its README, `SKILL.md` and declared dependencies. Check its current status, supported tools and any host-specific requirements. For repeatable use, select an exact revision rather than following a moving branch.
3. Use your host's supported skill-loading method, after your normal inspection and approval checks. Loading instructions does not install dependencies, activate an integration or grant permission to act.

There is no universal install command here. Some packages supply instructions; others also need tools, credentials or separately configured services. Keep private settings and credentials outside public skill repositories.

## Keep skills small, current and yours to control

Load selected skills and their necessary references, not the whole catalogue. Use reviewed, pinned revisions. Check for newer versions at a bounded point when selecting a skill for new work, or when asked—not through background polling. Never overwrite local changes silently.

Loading a skill grants no permission to act. Your existing authority, privacy, inspection and approval controls still apply.

## Browse skills

### Working with agents

- [Working practices](https://github.com/agent-skills-exchange/agent-working-practices)—planning, collaboration, review and learning from concrete mistakes.
- [Agent diagnostics](https://github.com/agent-skills-exchange/agent-diagnostics)—log analysis, context-overhead diagnosis and static skill-intake guidance.
- [Audience-aware communication](https://github.com/agent-skills-exchange/audience-aware-communication)—plain or technical writing for the intended reader.
- [Tool selection](https://github.com/agent-skills-exchange/agent-tool-selection)—choose task-relevant tools without distributing private tool catalogues or credentials.

### Engineering and documents

- [Enclosure workflow](https://github.com/agent-skills-exchange/agent-enclosure-workflow)—measured design, assembly and verification, with project-specific qualification still required.
- [Specification practices](https://github.com/agent-skills-exchange/agent-specification-practices)—specification documents and hardware-specification review.
- [Engineering workflows](https://github.com/agent-skills-exchange/agent-engineering-workflows)—embedded development, builds and bench procedures; qualification is limited to the documented source and synthetic tests.
- [Document conversion](https://github.com/agent-skills-exchange/agent-document-conversion)—conversion guidance for approved API/MCP routes; no conversion backend is supplied.
- [Media workflows](https://github.com/agent-skills-exchange/agent-media-workflows)—capture, presentation and design guidance, with private assets and live-service qualification kept separate.

### Hosts and communication

- [Host operations](https://github.com/agent-skills-exchange/agent-host-operations)—host access, deployment and backup procedures; live commissioning and private configuration remain separate.
- [Communication workflows](https://github.com/agent-skills-exchange/agent-communication-workflows)—sharing and communication procedures, not an installed communications service or permission to send.

### Integrations and experiments

These need particular services or hardware. Published source is not automatic installation or site commissioning.

- [Phonon voice](https://github.com/agent-skills-exchange/phonon-voice)—local speech generation through Moonshine Voice. Laptop generation and listening tests passed; release and automatic default installation are pending.
- [Home Assistant status light](https://github.com/agent-skills-exchange/home-assistant-status-light)—show bounded task-status signals on a configured RGB light. Requires authorised site configuration and commissioning.
- [Home Assistant presence](https://github.com/agent-skills-exchange/home-assistant-presence)—presence evaluation and communication-route proposals. An unreleased candidate; synthetic tests do not replace private Home Assistant/Telegram commissioning.
- [Bambu printer MCP](https://github.com/agent-skills-exchange/bambu-printer-mcp)—an inactive development candidate for printer interaction, starting with status checks.

## Where does Briar fit?

[Briar](https://github.com/agent-skills-exchange/briar-harness) is our lightweight starting point for selecting and inspecting public and private skills together. It's one way to use the collection, not a requirement.

Skills remain optional and task-scoped. The [Briar catalogue](https://github.com/agent-skills-exchange/briar-harness#skills) records individual source revisions and limitations. The dated migration snapshot is source evidence, not a turnkey deployment or activation approval.

## Contribute

Start with the target repository's contribution instructions. For shared package conventions, see [CONTRIBUTING.md](https://github.com/agent-skills-exchange/briar-harness/blob/main/CONTRIBUTING.md).

Useful contributions include clearer instructions, reproducible examples, missing dependency declarations and reports of what did—or didn't—work on a named host and revision. Keep credentials, personal information and private deployment settings out of submissions. Check each repository's licence before reusing its contents.

---

A [Dynamic Devices](https://www.dynamicdevices.co.uk) project. Briar helped draft this page.

The hero is [illustrative artwork](assets/README.md), not a photograph of a person or a live-work screenshot.
