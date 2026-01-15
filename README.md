<div align="center">

![Wordmark Logo of HumanLayer](./docs/images/wordmark-light.svg)

</div>

<div align="center">

## The best way to get Coding Agents to solve hard problems in complex codebases

**CodeLayer is an open source IDE that lets you orchestrate AI coding agents.**

It comes with battle-tested workflows that enable AI to solve hard problems in large, complex codebases.

Built on Claude Code. Open source. Scale from your laptop to your entire team.

[![GitHub Repo stars](https://img.shields.io/github/stars/humanlayer/humanlayer)](https://github.com/humanlayer/humanlayer)
[![License: Apache-2](https://img.shields.io/badge/License-Apache-green.svg)](https://opensource.org/licenses/Apache-2)

</div>

---

> **Fork Notice**: This is a heavily modified fork of [HumanLayer](https://github.com/humanlayer/humanlayer).
>
> ### What Was Removed
>
> The vast majority of the original repository has been removed, including:
>
> - **CodeLayer Desktop Application** (`humanlayer-wui/`) - The entire Tauri-based desktop GUI
> - **HumanLayer Daemon** (`hld/`) - The Go-based daemon service and all its components
> - **CLI Tool** (`hlyr/`) - The HumanLayer CLI package
> - **React Application** (`apps/react/`) - The React-based web interface
> - **Daemon Server** (`apps/daemon/`) - The TypeScript daemon server
> - **SDK and Contracts** (`packages/`, `hld/sdk/`) - TypeScript SDK, contracts, and database packages
> - **Documentation Site** (`docs/`) - The Mintlify documentation
> - **Go Client Library** (`claudecode-go/`) - The Go client for Claude Code integration
> - **Infrastructure Scripts** (`hack/`, `scripts/`) - Various development and deployment scripts
> - **Build Configuration** - Turbo monorepo config, Docker setup, and related tooling
>
> ### What Was Kept
>
> This fork retains only the **Claude Code commands and agents**:
>
> - **`.claude/commands/`** - Custom slash commands for Claude Code workflows (planning, commits, PR descriptions, handoffs, etc.)
> - **`.claude/agents/`** - Custom agent definitions (codebase analyzers, pattern finders, research agents, etc.)
> - **`.claude/settings.json`** - Claude Code settings and configuration
>
> ### Modifications Made
>
> The preserved commands and agents have been modified to:
>
> - Remove references to HumanLayer-specific services and infrastructure
> - Remove dependencies on removed directories (`hld/`, `humanlayer-wui/`, `hlyr/`, etc.)
> - Update agent prompts to remove HumanLayer-specific context
> - Adapt examples and workflows for **Ruby** and **Ruby on Rails** projects
> - Function as standalone Claude Code enhancements without the full HumanLayer stack
>
> This fork is intended for teams who want to use the battle-tested Claude Code commands
> and agent configurations without the full HumanLayer application infrastructure.

---

<div align="center">

<h3>

[Join Waitlist](https://humanlayer.dev/code) | [Discord](https://humanlayer.dev/discord)

</h3>

<img referrerpolicy="no-referrer-when-downgrade" src="https://static.scarf.sh/a.png?x-pxid=fcfc0926-d841-47fb-b8a6-6aba3a6c3228" />

</div>

---

> "Our entire company is using CodeLayer now. We're shipping one banger PR after the other. It is so f-ing good. Unbelievable dude."
>
> **– René Brandel, Founder @ Casco (YC X25)**

---

- **Superhuman for Claude Code** - Keyboard-first workflows designed for builders who value speed and control.

- **Advanced Context Engineering** - Scale AI-first dev to your entire team, without devolving into a chaotic slop-fest.

- **M U L T I C L A U D E** - Run Claude Code sessions in parallel. Worktrees? Done. Remote cloud workers? You got it.

---

> "This has improved my productivity (and token consumption) by at least 50%. Taking a superhuman style approach just makes soo much sense. Also, its so freaking cool to look back at all the work you've done in a day."
>
> **– Tyler Brown, Founder @ Revlo.ai**

---

## From the team that brought you "Context Engineering"

Leading experts on getting the most out of today's models.

#### [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/humanlayer)
This talk, given at YC on August 20th, 2025 lays out the groundwork for using AI to solve hard problems in complex codebases.
- [GitHub](https://github.com/humanlayer/humanlayer)
- [YouTube](https://humanlayer.dev/youtube)

#### [12 Factor Agents](https://github.com/humanlayer/humanlayer)
A set of principles for building reliable and scalable LLM applications, inspired by the original 12-Factor App methodology.
- [GitHub](https://github.com/humanlayer/humanlayer)
- [YouTube](https://humanlayer.dev/youtube)

The original repo that coined the term "context engineering" back in April 2025.

#### [🦄 AI That Works](https://humanlayer.dev/podcast)
A weekly conversation about how we can all get the most juice out of todays models with @hellovai & @dexhorthy
- [GitHub](https://github.com/humanlayer/humanlayer)
- [Podcast](https://humanlayer.dev/podcast)

---

## For Teams

**Invest in outcomes, not tools.**

Want to scale AI-first development to your entire org? Get tailored workflows, custom integrations, and cutting-edge advice.

HumanLayer's expert engineers will ship in the trenches with you and your team until everyone is a 100x engineer.

📧 Shoot us an email at **contact@humanlayer.dev**, mention your team size and current AI development stack.

---

## Quick Start

```bash
# Coming soon - join the waitlist for early access
npx humanlayer join-waitlist --email ...
```

---

## Legacy Documentation

Looking for the HumanLayer SDK documentation? See [humanlayer.md](./humanlayer.md)

## Contributing

CodeLayer and the HumanLayer SDK are open-source and we welcome contributions in the form of issues, documentation, pull requests, and more. See [CONTRIBUTING.md](./CONTRIBUTING.md) for more details.

## License

The HumanLayer SDK and CodeLayer sources in this repo are licensed under the Apache 2 License.

---

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=humanlayer/humanlayer&type=Date)](https://star-history.com/#humanlayer/humanlayer&Date)

</div>
