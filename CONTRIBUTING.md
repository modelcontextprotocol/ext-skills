# Contributing

## Documentation Website

Use Node.js 22 or later:

```sh
npm ci
npm run docs:dev
```

Before submitting a change, build and preview the production site:

```sh
npm run docs:build
npm run docs:preview
```

The site follows the Tasks extension layout: an overview at `/` and a separate
specification page. `index.md` includes excerpts from the released
`specification/beta/skills.mdx` using VitePress Markdown includes; it does not
maintain a second copy of that text. The include ranges refer to the released
revision; update them when switching the overview to a new revision.
The adjacent `specification/beta/skills.md` includes the full specification
text. Follow the [specification change process](AGENTS.md#proposing-changes-to-the-specification)
when proposing changes.
Navigation links to the condensed overview on the
[MCP website](https://modelcontextprotocol.io/extensions/skills/overview).
Working Group research and historical documents under `docs/` remain available on GitHub.

Pull requests build the website in CI, including contributions from forks.
Broken internal page links fail the build. Cloudflare Pages builds the site with
`npm run docs:build` and serves `.vitepress/dist`.

## Schema Validation

Run `npm run check:schema` before submitting schema or specification changes.
This type-checks `schema/beta/schema.ts`, compares its declarations with the
released specification, checks that the generated JSON Schema is current, and
validates the JSON examples and regression fixtures. The schema CI job runs the
same command on pull requests, including forks.

Use `npm run generate:schemas` to regenerate `schema/beta/schema.json`. Generation
and validation run offline after `npm ci`; they never fetch an SDK or a moving
upstream schema. The base protocol types and their license notice are vendored
at a commit pinned in `scripts/fetch-spec-types.mjs`. `npm run fetch:spec-types`
reproduces that snapshot. A repin must be reviewed explicitly and followed by
generation and validation.

The Beta types mirror the released specification, which remains normative.
Propose wire changes through the decision-log process rather than editing the
released revision. Neither a schema pass nor an example pass establishes
semantic conformance, host security, or consent handling.

## How to Participate

This Working Group welcomes contributions from anyone interested in skills distribution over MCP. You can participate by:

- Joining discussions in the [#skills-over-mcp-wg Discord channel](https://discord.com/channels/1358869848138059966/1464745826629976084) (info on joining the Discord server [here](https://modelcontextprotocol.io/community/communication#discord))
- Opening or commenting on [GitHub Discussions](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/categories/meeting-notes-skills-over-mcp-wg) in the main MCP repo
- Sharing findings from your own implementations as GitHub issues
- Contributing to documentation and pattern evaluation

## Communication Channels

| Channel | Purpose | Response Expectation |
| :--- | :--- | :--- |
| [Discord #skills-over-mcp-wg](https://discord.com/channels/1358869848138059966/1464745826629976084) | Quick questions, coordination, async discussion | Best effort |
| [GitHub Discussions](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/categories/meeting-notes-skills-over-mcp-wg) | Meeting notes, long-form technical proposals, experimental findings | Weekly triage |
| This repository | The specification, decision log, and design rationale | Updated after meetings |

## Coordination with the Agent Skills Spec

The [Agent Skills spec](https://agentskills.io/) is maintained in the [agentskills/agentskills](https://github.com/agentskills/agentskills) repository. For topics that intersect with both this WG and the Agent Skills spec (e.g., protocol design questions, proposed extensions, or alignment on terminology), the recommended channel is [Discussions](https://github.com/agentskills/agentskills/discussions) in that repository.

Before opening a discussion, review the [Agent Skills contributing guide](https://github.com/agentskills/agentskills/blob/main/CONTRIBUTING.md).

## Meetings

Working Session cadence is defined in the [charter](https://modelcontextprotocol.io/community/skills-over-mcp/charter#operations); the schedule is published on [meet.modelcontextprotocol.io](https://meet.modelcontextprotocol.io). Meeting requirements — advance notice, agendas, and notes — follow MCP [group governance](https://modelcontextprotocol.io/community/working-interest-groups#meeting-requirements).

Notes are published to [Meeting Notes — Skills Over MCP WG](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/categories/meeting-notes-skills-over-mcp-wg). Scheduling surveys and between-meeting coordination happen in [#skills-over-mcp-wg](https://discord.com/channels/1358869848138059966/1464745826629976084).

## Decision-Making

Scope and per-decision-type authority are defined in the [charter](https://modelcontextprotocol.io/community/skills-over-mcp/charter#authority-decision-rights). The decision progression (lazy consensus → formal vote → escalation) follows MCP [group governance](https://modelcontextprotocol.io/community/working-interest-groups#decision-making-process).

Outputs include:

- SEPs we shepherd from proposal through review (Extensions Track and related protocol changes)
- Reference implementations demonstrating skill discovery and consumption
- Documented requirements, evaluated approaches, and experimental findings

## Contribution Guidelines

### Sharing Implementation Findings

Findings from implementations are shared as [GitHub issues](https://github.com/modelcontextprotocol/ext-skills/issues) rather than as documents in this repository. The pre-v1 findings and their template are frozen in [`docs/archive/`](docs/archive/). When reporting a finding:

- Include enough detail for others to reproduce or evaluate
- Note which clients and servers were tested, and the specification revision
- Be explicit about what worked, what didn't, and what remains untested
- Write "Not documented" for missing details instead of inferring them
- Attribute community input with GitHub handles and link to the source where possible

### Listing Implementations

[docs/implementations.md](docs/implementations.md) is a broad, community-maintained list. While the extension is new, the Working Group errs toward listing projects that meet these criteria, and may prune the list at a later date.

A row should:

- Link to public source code, or to public documentation for a hosted or closed-source product
- Use a status from the legend, with a link to the tracking issue or PR where one exists
- Describe in one line what the implementation does with the extension, without marketing copy

Every listed implementation, whether an SDK, framework, server, gateway, or host, should also be of broad interest, shown by at least one of:

- It is maintained by the organization behind an established product or service
- People other than its author use it, for example through dependents, downloads, or issues and PRs from others
- It is published as a released package or a hosted service others can sign up for, with a history of maintenance

A project that does not meet these yet can open a new PR once it has users.

Closed-source and hosted-only implementations are listed only when an established organization runs them, with public documentation that names that organization. Skills are instructions loaded into an agent's context, and without source the only basis for trust is the operator.

Maintainers may also decline or remove a row when:

- The link mainly sends traffic to a commercial page with little about the implementation
- The project or its maintainers have no history that can be checked independently

Conformance results are encouraged and noted in the row. They are not required. Run the official [conformance suite](https://github.com/modelcontextprotocol/conformance#quick-start), whose [`sep-2640.yaml`](https://github.com/modelcontextprotocol/conformance/blob/main/src/seps/sep-2640.yaml) maps each check to the specification text it tests, and name the suite version and protocol revisions tested.

### Community Input

When adding quotes or input from community discussions:

- Attribute to the contributor by name and GitHub handle
- Link to the original source (Discord thread, GitHub comment, etc.) where possible
- Present input as blockquotes to distinguish it from editorial content

### Decision Log

Significant decisions made during meetings or through async discussion should be recorded in [docs/decisions.md](docs/decisions.md) using the ADR-lite format defined there. A decision is worth logging when it:

- Chooses one approach over alternatives
- Sets or changes the group's scope
- Establishes a convention or coordination mechanism

Add a new entry after the meeting where the decision was made or when consensus is reached asynchronously. Include context, the decision itself, rationale, and links to relevant issues, PRs, or discussion threads.

### Filing Issues

Use GitHub Issues for:

- Proposing new approaches or use cases
- Reporting gaps in documentation
- Tracking action items from meetings
