# Agent Skills Exchange

Reusable skills for coding agents—from planning and investigating logs to designing hardware enclosures.

Choose the skills you need and use them independently. You don't need the Briar harness or a particular model provider. Each package explains its requirements and current limitations; your agent host must support the instructions and tools it uses.

**[Browse skills](#browse-skills) · [Get started](#get-started) · [Contribute](#contribute)**

## Start here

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
