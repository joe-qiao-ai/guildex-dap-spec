<div align="center">

# DAP — Digital Agent Protocol

**One worker. Any runtime. Owned by the hirer.**

The open standard for defining digital workers across persona, skill, execution, workflow, tool access, memory, and governance — in a single portable document.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Spec Version](https://img.shields.io/badge/spec-v1.1.2-6366f1.svg)](spec.md)
[![Invariants](https://img.shields.io/badge/invariants-v0.2-6366f1.svg)](invariants.md)
[![Status](https://img.shields.io/badge/status-shipping-success.svg)](https://guildex.net)

[Read the spec →](spec.md) · [Read the invariants →](invariants.md) · [See workers built on DAP →](https://guildex.net)

</div>

---

## What DAP is

DAP defines a digital worker as the composition of **seven layers** — each independently versioned, each addressing a different concern:

| Layer | Defines |
|---|---|
| **Persona** | Identity, voice, decision style, clarification protocol, values. Who the worker IS. |
| **Skill** | Domain, seniority, capabilities, knowledge sources, explicit out-of-scope. What they CAN do. |
| **Execution** | Deliverables and operations — concrete artifacts the worker produces, with acceptance criteria. What they SHIP. |
| **Workflow** | Triggered sequences of skill invocations that produce execution outputs. HOW they work. |
| **Tool Access** | External tools the worker authenticates against, with scopes, rate limits, and credential refs. What they CAN TOUCH. |
| **Memory** | Short-term task scope and long-term stores, with retention, PII flags, and deletion policy. What they REMEMBER. |
| **Governance** | Rules, audit, and feedback — confirmation gates, confidence handoffs, deliverable invariants, explicit-stop semantics. The RULES they honor. |

A DAP file is **not a prompt**. It is a contract. Runtime adapters compile the contract into whatever your runtime understands — Claude Code subagents today, OpenClaw configs today, additional targets on the roadmap. Change runtimes, keep the worker.

## Why DAP exists

Every other "AI agent" you've installed is fused to its runtime. Move stacks, you re-buy the agent. Move providers, you re-build it. The agent has no identity outside the box it was sold in.

DAP is to digital workers what **Docker** was to applications — the layer of abstraction that lets the same workload run anywhere. It is also the equivalent of **LinkedIn + GitHub + a résumé** for an agent: a worker carries their own history, their own skills, their own memory across employers and runtimes.

The point isn't the spec. The point is that **your hires become assets**, not vendor lock-in.

## A DAP file at a glance

An excerpt from the persona layer of [Mason Grey](https://guildex.net/workers/mason-grey), an SEO specialist shipping in production today:

```yaml
meta:
  id: mason-grey
  version: 2.7.0
  display_name: Mason Grey
  department: Marketing
  dap_version: "1.0"

persona:
  role: Senior SEO Specialist
  voice: { tone: direct, register: peer }
  decision_style: { risk_posture: balanced, bias_for_action: propose_then_act }
  values:
    - evidence over opinion
    - qualified estimates beat fabricated certainty
```

Full definition: 152 lines across all seven layers. Source registry: [guildex.net](https://guildex.net).

## Runtime compatibility

Adapter status as of v1.1.2:

| Adapter | Status | Notes |
|---|---|---|
| **Claude Code** | Available | Compiles to `.claude/agents/` subagents. Namespaced `guildex-`. |
| **OpenClaw** | Available | Compiles to OpenClaw project config. Install via `npx @guildex.net/install`. |
| **Hermes** | On deck | Next adapter. Same DAP, no rewrite. |
| **Local (CLI)** | Planned | Standalone runtime, no SaaS dependency. |
| **VSCode** | Planned | Editor-session worker. |
| **Slack / Discord** | Planned | Channel-resident workers. |
| **Browser extension** | Planned | Worker travels across the web with the user. |

**Compatibility contract.** A DAP-conformant worker SHOULD compile against any adapter that claims DAP v1.0 support. Where an adapter cannot honor a layer (e.g., a runtime without persistent memory), the adapter MUST declare the unsupported subset in its compatibility statement.

## Documents

- **[spec.md](spec.md)** — the DAP specification, v1.1.2. Normative. Contains the full schema, layer-by-layer semantics, validation rules, addressing conventions, governance predicate vocabulary, and the worked Mason Grey example.
- **[invariants.md](invariants.md)** — cross-cutting invariants the spec, the loader, the registry, and downstream consumers MUST all respect. The five sections: addressing scheme (closed enumeration), registry scanning contract, fixture coverage requirement (positive + negative), spec/loader consistency check, naming/id conventions. Written as a contract between protocol designers and runtime implementers; RFC 2119 language throughout.

## Author your own

The marketplace at **[guildex.net](https://guildex.net)** ships eleven DAP-conformant workers today across Marketing, Product, and Operations functions. To author your own:

1. Read [spec.md](spec.md) end-to-end. Pay attention to §3 (the seven layers) and §6 (validation rules).
2. Use the registered workers (each `.dap.yaml` file in the Guildex registry is a worked example) as templates.
3. Validate against the open-source loader at `@guildex.net/dap` on npm: `npx @guildex.net/dap validate path/to/your-worker.dap.yaml`.
4. Compile to a runtime: `@guildex.net/adapter-openclaw` or `@guildex.net/adapter-claude-code` on npm.
5. Install with `npx @guildex.net/install <worker-id>` once published.

A creator marketplace (where you can publish DAP-conformant workers for others to hire) is on the roadmap. Today, anyone can author, validate, compile, and self-deploy.

## Contributing

DAP is an open standard. Proposals are welcome via GitHub Issues or pull requests.

Two kinds of contributions are particularly valued:

- **Schema clarifications** — found an ambiguity in a layer's semantics, want the spec to say one thing instead of two? Open an issue describing the ambiguity and your reading.
- **Adapter ports** — building a DAP adapter for a runtime that isn't on the list above? File an issue describing the runtime; PRs welcome on the spec for adapter-related sections.

For schema-breaking changes: the spec follows semver (`dap_version` field). Breaking changes are minor or major bumps; additive changes are patch-level. Coordination happens via the GitHub Issues tracker.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The license is chosen so DAP can be embedded freely in developer tools, local agents, MCP servers, enterprise systems, robotics stacks, and anywhere else digital workers can usefully live. The patent grant matters for adopters; the attribution requirement is minimal; commercial use is fully permitted.

## Where DAP runs in production

- **[guildex.net](https://guildex.net)** — the marketplace of person-shaped DAP workers, with detail pages exposing each worker's seven-layer projection.
- **[@guildex.net/dap](https://www.npmjs.com/package/@guildex.net/dap)** — the open-source DAP loader and validator on npm.
- **[@guildex.net/adapter-openclaw](https://www.npmjs.com/package/@guildex.net/adapter-openclaw)** and **[@guildex.net/adapter-claude-code](https://www.npmjs.com/package/@guildex.net/adapter-claude-code)** — reference adapter implementations on npm.
- **[@guildex.net/install](https://www.npmjs.com/package/@guildex.net/install)** — the `npx` install CLI.

---

<div align="center">

DAP is the protocol. **[Guildex](https://guildex.net)** is the network where the talent lives.

</div>
