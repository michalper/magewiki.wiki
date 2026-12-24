# MageWiki-AI

A catalog and chat agent for your Magento 2 codebase. Point it at `app/code`,
`vendor`, or any in-house module repo, and it builds a searchable knowledge
base — descriptions, features, integrations, security risks, dependency
graph — and lets you ask it questions in plain English, with every answer
citing the exact module and file it came from.

This wiki explains what each screen does and how to read it. For
installation, the tech stack, and real measured LLM costs, see the
[README](https://github.com/michalper/magewiki#readme).

Every screenshot in this wiki shows a real scan of
[Ordo_Automation](https://github.com/michalper/ordo) — a large,
actively-developed third-party Magento module — not a synthetic demo
fixture.

## Pages

- **[Getting Started](Getting-Started)** — scanning your first store, scan roots, what happens on a second scan.
- **[Modules](Modules)** — the module list: badges, filters, states, and what each quality-finding count means.
- **[The Module Page](The-Module-Page)** — a single module's AI-written README, risks, config, and structural facts.
- **[Quality & Security Checks](Quality-and-Security-Checks)** — PHPStan, CVEs, hardcoded secrets, conflicts between modules, Magento upgrade blockers.
- **[Stats](Stats)** — the fleet-wide dashboard and how to drill from a number into the modules behind it.
- **[Dependency Graph](Dependency-Graph)** — visualizing what a module depends on, overrides, and plugs into.
- **[Chat](Chat)** — asking questions, reading citations, and the PM/Dev modes.
- **[Repos](Repos)** — the multi-store fleet view, cross-store version drift, reports, and removing a store.
- **[Costs, API Keys & Budget](Costs-API-Keys-and-Budget)** — what's free, what calls a paid LLM, and the monthly spend cap.

For the full architecture (data model, RAG design, and the decision recorded
behind every phase of the build), see
[`CLAUDE.md`](https://github.com/michalper/magewiki/blob/main/CLAUDE.md) in
the main repo. What changed in each version is listed under
[Releases](https://github.com/michalper/magewiki/releases).
