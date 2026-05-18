# DAP — Digital Agent Protocol

The open specification for digital workers. One worker, any runtime.

DAP defines a digital worker across seven layers — Persona, Skill, Execution, Workflow, Tool Access, Memory, Governance — in a single portable document. A DAP file is not a prompt. It is a contract that runtime adapters (OpenClaw, Claude Code, others on deck) compile into whatever the target runtime understands.

## Documents

- **[spec.md](spec.md)** — the DAP specification, current version
- **[invariants.md](invariants.md)** — cross-cutting invariants that schema, loaders, registries, and downstream consumers must respect

## Read on the web

The hirer-facing presentation of DAP, and a marketplace of workers built on this spec, lives at **[guildex.net](https://guildex.net)**.

## License

Apache 2.0 — see [LICENSE](LICENSE). You may build on, adopt, fork, extend, and ship workers, loaders, adapters, and runtimes that conform to this spec.

## Status

DAP is shipping at v1.1.2 in production via [Guildex](https://guildex.net) and the npm packages `@guildex.net/dap`, `@guildex.net/adapter-openclaw`, and `@guildex.net/adapter-claude-code`. The spec is stable enough for production workers; cross-runtime portability and schema-level invariants are normatively enforced.
