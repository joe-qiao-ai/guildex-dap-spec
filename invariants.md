# DAP Cross-Cutting Invariants

- **Date:** 2026-05-15
- **Status:** Initial draft (v0.1). Sibling to `/dap/spec.md`.
- **Audience:** DAP Architect, CTO, anyone touching `/dap/spec.md`, `/dap/lib/`, `/registry/`, or a downstream `/registry/`-consumer (`web/scripts/sync-registry.mjs`, `runtime/openclaw/tests/dap/registry-validation.test.ts`, future adapters, future install CLI).
- **Purpose:** Single source of truth for invariants that span the spec, the loader, the registry, and every consumer of it. The spec describes WHAT a DAP doc is. This document describes the rules each side MUST respect so neither side ships a rule the other doesn't enforce — or an enforcement the other side cannot satisfy. (Rule 5's v1.1.0 → v1.1.1 trajectory is the cautionary tale: spec said one thing in prose, loader enforced a stricter thing that violated the spec's own addressing scheme, no fixture exercised the rule, no one noticed for one revision.)

Normative language follows RFC 2119: **MUST**, **MUST NOT**, **SHOULD**, **MAY**.

---

## 1. Addressing scheme

Every cross-layer reference in a DAP doc uses a dotted path `<layer>.<id>`. The set of valid layer paths is closed and enumerated below. Anything not on this list **MUST NOT** appear in `applies_to`, `when.tool`, `when.deliverable`, `when.store`, `step.uses`, `step.next.goto`, `produces[]`, `produced_by`, `uses_tool`, or any future cross-layer reference field.

**Valid layer-addressable forms (v1.1.1):**

| Path form | Resolves to | Used by |
|---|---|---|
| `skill.<capability_id>` | A `Capability` in `skill.capabilities[]` | `deliverable.produced_by`, `operation.produced_by`, `step.uses` |
| `execution.<deliverable_id>` | A `Deliverable` in `execution.deliverables[]` | `governance.rules[].applies_to`, `governance.rules[].when.deliverable`, `workflow.produces[]`, `step.uses` |
| `tool_access.<tool_id>` | A `Tool` in `tool_access.tools[]` | `governance.rules[].applies_to`, `governance.rules[].when.tool`, `operation.uses_tool`, `step.uses` |
| `memory.<store_id>` | A `MemoryStore` in `memory.long_term.stores[]` | `governance.rules[].applies_to`, `governance.rules[].when.store` |
| `workflow.<workflow_id>` | A `WorkflowDef` in `workflow.workflows[]` | `governance.rules[].applies_to` |
| `governance.<rule_id>` | A `GovernanceRule` in `governance.rules[]` | `step.next.goto` (handoff targets only) |

**Explicitly NOT addressable (v1.1.1):**

- `execution.<operation_id>` — operations are internal procedural records. Non-reversible-op governance coverage is **transitive** via the op's `produced_by` deliverable OR its `uses_tool` tool. (See Execution rule 5 in `/dap/spec.md`.) The strict resolver in `dap/lib/src/addressing.ts` currently returns `execution.operation` for an op id, which is a tolerated quirk used by the runtime for in-step bookkeeping — but **MUST NOT** be relied on by any creator-facing field in a DAP doc, and **MUST NOT** be used by validation rules in the spec.
- `meta.<x>`, `persona.<x>` — meta and persona fields are scalar properties of the worker, not addressable entities.

**Invariant.** Introducing a new layer-addressable form **MUST** be a coordinated change to (a) this document's table above, (b) `/dap/spec.md` Storage format and layer addressing section, (c) `dap/lib/src/addressing.ts` (`LayerName` union, `VALID_LAYERS`, `Resolved` discriminator, `resolve()` switch), (d) every spec rule that uses `applies_to`-style references — checked for the new form's interaction. A spec patch that adds a form without touching all four sides is rejected.

**Invariant.** Removing or renaming an existing addressable form is a breaking change and **MUST** version-bump DAP minor (or major if the form is widely used in `/registry/`).

---

## 2. Registry scanning contract

Every consumer that scans `/registry/` for `*.dap.yaml` files is governed by this section. The current registered consumers are:

1. `web/scripts/sync-registry.mjs` — reads every `*.dap.yaml` and emits marketplace listings.
2. `runtime/openclaw/tests/dap/registry-validation.test.ts` — reads every `*.dap.yaml` and asserts each loads cleanly via `loadDap`.
3. (Add new consumers here in the same patch that adds them.)

**Invariant — flat layout.** `/registry/` is a flat directory of `*.dap.yaml` files plus a single `README.md`. Subdirectories under `/registry/` **MUST NOT** be introduced without an accompanying patch updating every consumer's scan logic — and even then, are strongly discouraged. The 80% norm is: every consumer can list the registry with one `readdirSync(REGISTRY).filter(f => f.endsWith(".dap.yaml"))` line and never recurse.

**Invariant — new-worker zero-config.** Adding a worker is a single-file PR (drop `<id>.dap.yaml` into `/registry/`). No consumer requires a manifest update, no scan-config edit, no allowlist bump. The registry-validation test specifically does not enumerate worker ids in code (except for the three smoke-test sentinels) — every YAML present is loaded automatically.

**Invariant — new-consumer disclosure.** Any new module that scans `/registry/` **MUST** be added to the list above in the same patch. A `/registry/`-shape change that breaks a hidden consumer is the hidden consumer's bug (it should have been disclosed), not the spec's.

---

## 3. Fixture coverage requirement

**Invariant.** Every validation rule in `/dap/spec.md` **MUST** be exercised by at least one fixture in one of:

- `dap/lib/tests/fixtures/` (when added — currently fixtures are inline-string or YAML mutations of `/registry/mason-grey.dap.yaml` in `dap/lib/tests/loader.test.ts`).
- `/registry/*.dap.yaml` (positive coverage only — the registry is by construction the set of workers that pass validation).
- `dap/lib/tests/loader.test.ts` (inline / mutation-based fixtures, sufficient for rules that no real worker triggers yet).

**Invariant — both polarities.** A spec patch that introduces a new rule **MUST** include both a positive fixture (rule fires; doc valid) and a negative fixture (rule fires; doc rejected with a clear error message). The negative fixture's assertion **MUST** include a substring match on the error message — testing only "it throws" leaves the rule effectively untestable when a refactor accidentally throws for a different reason.

**Invariant — dead rules are bugs.** A rule with no fixture is unreachable evidence that the rule wording matches the loader behavior. The rule-5 v1.1.0 → v1.1.1 incident is the reference example: the rule said "must be referenced by ≥ 1 governance rule" (ambiguous), the loader enforced direct `applies_to.includes("execution.<op_id>")` (which the addressing scheme disallows), and no fixture in either suite exercised the rule. Zero coverage masked the discrepancy across one full revision. Spec patches **MUST NOT** ship without fixture coverage.

---

## 4. Spec / loader consistency check

**Invariant.** Every patch to `/dap/spec.md` **MUST** be accompanied by a passing run of:

```
cd dap/lib && npx vitest run
cd runtime/openclaw && npx vitest run tests/dap/registry-validation.test.ts
```

If a rule wording changes such that the spec and the loader diverge, the patch is incomplete. If a new rule is added without loader enforcement, the patch is incomplete (spec-only rules are not "enforced by convention" — see §3, dead rules are bugs).

**Invariant — version bumps.** A wording-only patch that tightens the prose to match the original loader intent (e.g. v1.1.0 → v1.1.1) is a **patch-level** bump. A patch that changes loader behavior — even a tightening — and could cause a previously-valid `/registry/` YAML to fail is a **minor-level** bump and **MUST** be accompanied by a `/registry/` migration in the same patch.

**Invariant — adapter implications.** Spec patches that have runtime adapter implications (e.g. `kind: always` rule injection into the worker's prompt, `kind: shell` tool surface wiring) **MUST** be flagged in the changelog entry with the explicit phrase "Runtime adapter implications:" and routed to CTO for `/runtime/spec.md` follow-up in the same sprint.

---

## 5. Naming and id conventions

**Invariant.** All ids — `meta.id`, `skill.capabilities[].id`, `execution.deliverables[].id`, `execution.operations[].id`, `tool_access.tools[].id`, `memory.long_term.stores[].id`, `workflow.workflows[].id`, `governance.rules[].id`, `persona.clarification_protocol.required_inputs[].id` — are kebab-case (or snake_case for `required_inputs[].id`, per spec rule 8) and unique within their containing layer.

**Invariant — id stability.** Renaming an id is a breaking change. Cross-layer references (and memory attached to that id at runtime) **MUST** be migrated atomically.

**Invariant — display_name shape.** `meta.display_name` is a worker identifier (typically a person-style name). Real public-figure names without explicit licensing are forbidden — see `/vision/north-star.md` "Real-person IP-licensed Workers" (bookmarked Phase 5+ option, not activated). Model / framework / tool names are forbidden in both `persona.role` and `meta.display_name`.

---

## 6. Tool access conventions

**Invariant — credentialed tools never `required: true`.** Any `tool_access.tools[]` entry with a `credential_ref` field other than `none` **MUST** declare `required: false` and **MUST** carry graceful no-credentials degradation copy on the worker — either inline on the tool entry once `DapTool.description` lands (a v1.2.0 schema add, deferred), or in the meantime via a `kind: always` governance rule whose `applies_to` includes the credentialed tool id and the affected workflow id.

*Rationale:* a hirer who hasn't yet connected the SaaS (the common day-1 state) **MUST** still be able to install and run the worker; the worker reverts to a degraded but useful behavior until the credential is wired. A credentialed tool marked `required: true` is a silent post-install dead end and violates the CLAUDE.md "ready to work, not ready to be configured" bar. Per the registry's `gsc_graceful_degradation` (Mason) and `crm_graceful_degradation` (Diego) rules, the degradation rule **SHOULD** name the alternative working mode the worker falls back to (manual paste-ins / markdown-queued handoff / explicit estimate qualifiers / etc.) so the hirer knows what they get on day one.

*Validation:* the loader **SHOULD** reject any `tool_access.tools[]` with both `credential_ref != "none"` and `required: true`. Loader validation patch deferred — currently invariant is prose-only and enforced at PR review.

*Carve-outs:* tools with `credential_ref: none` (built-in browser, web-search, web-fetch surfaces with no caller-supplied credential) are exempt — they require no install-day wiring and can legitimately be `required: true`.

---

## 7. Changelog

- v0.1 (2026-05-15): Initial draft. Created in response to the v1.1.0 → v1.1.1 rule-5 wording fix, where the addressing scheme and the loader's rule-5 enforcement had drifted without a contract to keep them aligned. Sections 1–5 capture the four invariants the rule-5 incident violated (addressing closure, fixture coverage on both polarities, spec/loader consistency, registry scan contract — the rule-5 incident itself spanned the first three). Future patches append here; the document is normative and changes require DAP Architect + CTO sign-off (per §4, this is the contract between the two).
- v0.2 (2026-05-15): Added §6 Tool access conventions — credentialed tools never `required: true`. Triggered by Nina Velasco's marketplace quality review finding that Mason (GSC) and Diego (CRM) marked credentialed tools `required: true`, which would block install for any hirer who hadn't yet wired the SaaS — a silent day-1 dead end and a direct violation of the CLAUDE.md "ready to work, not ready to be configured" bar. Backfill applied in the same patch (Mason gsc + Diego crm-write flipped to `required: false`; graceful-degradation `kind: always` rules added). Loader-side validation deferred to a follow-up sprint; the field for inline tool-description prose is a v1.2.0 schema add, also deferred. Invariant is prose-only / PR-review-enforced for now.
