[![Traverse](https://github.com/user-attachments/assets/479aa1e5-5799-4c7d-bb8a-4b30d711c7db)](https://traverse-framework.com/)


# Traverse

[![CI](https://github.com/traverse-framework/traverse/actions/workflows/ci.yml/badge.svg)](https://github.com/traverse-framework/traverse/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/badge/coverage-core%20100%25-brightgreen)](https://github.com/traverse-framework/traverse/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.95%2B-orange)](https://www.rust-lang.org/)
[![Version](https://img.shields.io/badge/version-v0.17.1-blue)](https://github.com/traverse-framework/traverse/releases)
[![Registry](https://img.shields.io/badge/registry-live%20catalog-6f42c1)](https://registry.traverse-framework.com/)

**Define once. Run anywhere.**

Traverse is a contract-driven WebAssembly runtime for portable business
capabilities. **What you get:** discover a governed capability → execute known
behavior → produce a verifiable trace. You define a piece of business logic
once — as a capability with a machine-readable contract — and the same signed
WASM binary runs on Linux, macOS, and Windows, on iOS and Android, in the
browser, and inside an AI agent.

No reimplementation per environment. No agent free-handing your pricing rules.
One behavior, governed, everywhere it needs to run.

---

## Why this matters

Business logic no longer lives in one place. The same eligibility check,
pricing rule, or approval policy now has to run in a web client, on a server,
at the edge, and — increasingly — inside an AI agent that a user is talking to.
Teams answer that by reimplementing the rule in each stack. The copies drift.
The behavior stops being one thing.

AI coding agents make this sharper, not softer. An agent asked to "add the
discount logic" will re-derive that logic from scratch, in prose, every
session — unversioned, unreviewed, and authoritative only because it ran last.

Traverse takes the other position: **the agent proposes, the runtime decides.**
A capability is a contract (JSON Schema in, JSON Schema out), an immutable
version, a signature, and a WASM artifact. The runtime validates every input
against the contract, isolates execution in a WASM sandbox, enforces policy,
and emits a trace you can audit. An agent's job is to *find and compose* the
right capabilities — not to be the source of truth for what the business does.

This is the working implementation of
[Universal Microservices Architecture](https://www.universalmicroservices.com/):
write once, run where it makes sense, keep the decisions queryable instead of
buried in a framework.

---

## Reuse instead of regenerate

The [public registry](https://registry.traverse-framework.com/) is the catalog
to search before you invent a rule — pricing, authorization, escalation,
deadline pressure, scoring, classification, summarization, and more. Every
record is contract-defined, semver'd, and signed before it merges. Live counts
belong on the registry site; they are not the product pitch.

Before an agent (or a developer) writes a rule, it can check whether that rule
already exists:

```bash
traverse-cli registry sync   --workspace local-default --json   # pull the index locally
traverse-cli registry search price --workspace local-default --json
traverse-cli registry search price --workspace local-default --commercial-use allowed --json
traverse-cli registry list   --workspace local-default --json
traverse-cli registry inspect audio-event-gate --workspace local-default --json   # model rights + status
traverse-cli registry search audio --workspace local-default --status active --model-commercial-use allowed --json
```

Licensing filters (`--commercial-use`, `--redistribution`) project Registry
spec [`025-capability-licensing-metadata`](https://github.com/traverse-framework/registry/blob/main/specs/025-capability-licensing-metadata/spec.md)
fields from the synced index. Declarative only — `unknown` / `conditional` /
`forbidden` are never treated as permission.

`registry inspect` shows each version's lifecycle status (`active` /
`deprecated` / `revoked`, with the revocation record) and the full model
rights record from Registry spec
[`026-model-rights-compliance`](https://github.com/traverse-framework/registry/blob/main/specs/026-model-rights-compliance/spec.md).
Undeclared fields print as `not stated`. `--status` and
`--model-commercial-use` filter search on the same fields.

Find `core.calculate-price@1.1.0`, compose it into a workflow, done. What you
*don't* spend tokens or review cycles on:

- re-deriving the input/output contract
- re-implementing and re-testing the logic
- re-reviewing a fresh, unverified copy of a rule the org already agreed on

The same discovery surface is exposed over MCP, so an AI client can list and
call governed capabilities directly. The
[claude-skills](https://github.com/traverse-framework/claude-skills) skill set
makes "check the registry first" the default step, so agents stop duplicating
what's already published.

---

## Quick Start

**Author a capability (plain English):** use the official Claude skill
[`traverse-capability-author`](https://github.com/traverse-framework/claude-skills/tree/main/skills/traverse-capability-author)
in [`traverse-framework/claude-skills`](https://github.com/traverse-framework/claude-skills).
It interviews you one question at a time, checks the public (and any private)
registry, writes the contract, produces executable WASM, and opens a
human-reviewed PR. You describe the business rule — you do not have to write
the Rust yourself. Under the hood the implementation is still Rust→WASM
(determinism, sandboxing, portability). That is the LLM-assisted authoring
on-ramp.

**Build / run from this repo (manual path):** Rust 1.95+

```bash
git clone https://github.com/traverse-framework/traverse.git
cd traverse
cargo build
cargo run -p traverse-cli-rs -- bundle inspect examples/expedition/registry-bundle/manifest.json
```

Expected output:

```
bundle_id: expedition.planning.seed-bundle
version: 1.0.0
capabilities: 6
events: 5
workflows: 1
```

You just inspected a live capability bundle — 6 capabilities, 5 events, 1
workflow, all defined in contracts the runtime validates and executes. From
here:

- Run it end to end and see the trace → [docs/getting-started.md](docs/getting-started.md)
- Full browser + HTTP walkthrough → [quickstart.md](quickstart.md)
- Author in plain English (skill) → [claude-skills / traverse-capability-author](https://github.com/traverse-framework/claude-skills/tree/main/skills/traverse-capability-author)
- Author manually in Rust → [docs/capability-contract-authoring-guide.md](docs/capability-contract-authoring-guide.md)

**Run an AI agent on verified public capabilities (Mode A, no Rust):**
three commands, using the `traverse-mcp` release binary
(`traverse-mcp-vX.Y.Z`, published with each product tag from `v0.16.0`):

```bash
curl -L https://github.com/traverse-framework/traverse/releases/download/traverse-mcp-v0.17.1/traverse-mcp-aarch64-apple-darwin.tar.gz | tar -xz
./traverse-mcp sync --out synced-state.json
./traverse-mcp prepare-cache --synced-state synced-state.json --cache traverse-cache --ref core/core.authorize@^1
```

Swap the target for `x86_64-unknown-linux-gnu` or `aarch64-unknown-linux-gnu`.
On Windows, use `traverse-mcp-x86_64-pc-windows-msvc.zip`. `sync` writes the
latest public registry index, and `prepare-cache` verifies and caches the
refs you name; add one `--ref` per capability. Then point your MCP client
(Claude Desktop, Cursor) at the binary with
`"args": ["stdio", "--cache", "/absolute/path/to/traverse-cache"]`. Checksum
and provenance verification, client configs and troubleshooting:
[docs/mcp-mode-a-release-evidence.md](docs/mcp-mode-a-release-evidence.md).

## Install

Public packages are on [crates.io](https://crates.io) and
[npmjs](https://www.npmjs.com/package/traverse-embedder-web), not GitHub
Packages. Current release: **v0.17.1**.

### Install the CLI

The Traverse CLI is published as **`traverse-cli-rs`** (binary name
`traverse-cli`). It needs **rustc ≥ 1.95**.

```bash
rustup toolchain install 1.95.0
cargo +1.95.0 install traverse-cli-rs --version =0.17.1 --locked
```

**Name clash:** crates.io [`traverse-cli`](https://crates.io/crates/traverse-cli)
is an **unrelated** Solidity tooling project. `cargo install traverse-cli`
installs the wrong binary with the same name — always install
`traverse-cli-rs`.

ONNX packaging (`traverse-cli model package-onnx`) also needs the audited
runner guest from the `onnx-runner-v*` artifact release (not the product
`Traverse v*` notes-only release). See
[docs/model-packaging-guide.md](docs/model-packaging-guide.md).

```bash
# Rust libraries
cargo add traverse-runtime@0.17.1
cargo add traverse-embedder@0.17.1
# also: traverse-contracts, traverse-mcp, traverse-cli-rs,
#       traverse-expedition-wasm

# Web / TypeScript
npm install traverse-embedder-web@0.17.1
```

Swift, Maven, and NuGet packages are published as of `v0.17.1` (see the
platform table below). The GitHub Release is
[**Traverse v0.17.1**](https://github.com/traverse-framework/traverse/releases/tag/v0.17.1);
binary artifacts (like the Swift xcframework) ship on their own
`swift-host-v*` artifact releases, never marked Latest.
See [docs/releases/v0.17.1.md](docs/releases/v0.17.1.md) and the
[v0.16.0 upgrade guide](docs/upgrade-to-v0.16.0.md) (breaking model registration, canonical input, input schema and Registry rights changes).

---

## Where it runs

One capability contract and one WASM artifact, executed the same way on every
target through a platform embedder that speaks `embedder-api/1.0.0`. Each
embedder digest-verifies the runtime, rejects ambient imports, and enforces the
same Host ABI — the browser is one target among several, not the default.

| Platform | Embedder | WASM host | Status |
|---|---|---|---|
| **Linux / server / CLI** | `traverse-embedder` (Rust) · `traverse-cli` | Wasmtime | Published on crates.io |
| **Browser** | `traverse-embedder-web` (TypeScript) | the browser's own `WebAssembly` (+ app-owned [`runtime.wasm`](runtime/runtime.wasm.sha256); rebuild/verify with `bash scripts/build-runtime-wasm.sh` / `bash scripts/ci/runtime_wasm_reproducibility_check.sh`) | Published (npm `traverse-embedder-web@0.17.1`) |
| **iOS / macOS** | `packages/swift` — `TraverseEmbedder` Swift Package | wasmi | Published, pre-1.0 (SwiftPM, binary xcframework on `swift-host-v0.17.1`) |
| **Android** | `packages/kotlin` — `TraverseEmbedder` Android library | Chicory | Published, pre-1.0 (Maven Central, `com.traverse-framework:traverse-embedder` 0.17.1) |
| **Windows / WinUI** | `packages/dotnet` — `TraverseEmbedder` .NET library | Wasmtime .NET | Published, pre-1.0 (nuget.org, `TraverseEmbedder` 0.17.1) |
| **AI agent** | `traverse-mcp` stdio server | via the host embedder | Published on crates.io |

All five embedders run against one CI-enforced conformance suite (spec
`068-public-platform-embedder-packages`), so a capability that passes on one
platform behaves the same on the rest. Desktop targets (Linux x86_64/aarch64,
macOS x86_64/arm64, Windows x86_64) are covered by the CI matrix on every PR.
No host is Certified under spec
[`529-production-platform-certification`](specs/529-production-platform-certification/spec.md)
yet. Signed exact-ref model execution (`ExactModelHost`) ships in every
embedder as of 0.15.0. On Apple hosts it can also run a package's signed Core
ML variant (on-device iPhone evidence: #1630).

**Edge** placement is planned, not shipped. **Cloud** placement is an explicit
non-goal for v0.1.

Scaffold your own governed bundle with `traverse-cli app new <id>` —
[docs/expedition-example-authoring.md](docs/expedition-example-authoring.md).
Guides: [docs/wasm-microservice-authoring-guide.md](docs/wasm-microservice-authoring-guide.md) ·
[docs/mcp-stdio-server.md](docs/mcp-stdio-server.md) ·
[docs/mcp-real-agent-exercise.md](docs/mcp-real-agent-exercise.md) ·
[quickstart.md](quickstart.md).

---

## Project state

Traverse is **pre-1.0 (`v0.17.1`)** and spec-driven — every capability below is
real, running, tested code.

| | |
|---|---|
| **Runtime crates** | 17 in this repo; 6 published to [crates.io](https://crates.io/search?q=traverse-) at `0.17.1` (`traverse-contracts`, `traverse-runtime`, `traverse-embedder`, `traverse-mcp`, `traverse-cli-rs`, `traverse-expedition-wasm`). `traverse-native-bridge`, `traverse-runtime-wasm`, and `traverse-swift-host` ship the real nested-wasmi `runtime.wasm` path and are not yet published as crates. The unpublished model-host crates are built into the platform packages: `traverse-model-host-frame`, `traverse-android-host`, `traverse-dotnet-host` and `traverse-coreml-adapter`. `traverse-onnx-runner-guest` and `traverse-digits-mlp-guest` are model guests. `traverse-model-trainer` is an unpublished offline model trainer, and `traverse-nested-wasm-spike` is historical. |
| **Platform SDKs** | 5 embedders on one `embedder-api/1.0.0` contract and one CI conformance suite — Rust (crates.io `0.17.1`), Web/TypeScript (npm `traverse-embedder-web@0.17.1`), Swift/iOS+macOS (wasmi, SwiftPM), Kotlin/Android (Chicory, Maven Central), and .NET/Windows (Wasmtime, nuget.org) all published and aligned on the same app-owned `runtime.wasm` orchestrator. |
| **Registry** | [`traverse-framework/registry`](https://github.com/traverse-framework/registry) — its own repo (spec 051). `traverse-registry` on crates.io; live catalog at [registry.traverse-framework.com](https://registry.traverse-framework.com). |
| **Governance** | Specs keep us honest (approved, immutable, merge-gating) — not the headline. List: `jq -r '.specs[].id' specs/governance/approved-specs.json` |
| **Quality bar** | Core crates keep a hard coverage gate; every PR runs spec-alignment and a multi-OS CI matrix. Details live in CI, not in the pitch. |
| **Reference apps** | Web, iOS, macOS, Android, Windows, Linux, and CLI clients live in [`traverse-framework/reference-apps`](https://github.com/traverse-framework/reference-apps). |
| **Latency** | No container runtime; one binary per platform. Measured cold-start and steady-state methodology in [docs/benchmarks.md](docs/benchmarks.md). |

### Toward v1.0.0

v1.0.0 is **gated, not dated** — governed by
[`spec 049-v1-milestone-gate`](specs/049-v1-milestone-gate/spec.md), checkable
with `bash scripts/ci/v1_gate_check.sh`. It signals stable public API surfaces,
every published crate live on crates.io, and the runtime stress-tested on every
supported platform. Full conditions: [docs/v1-milestone.md](docs/v1-milestone.md).

Explicitly **not** required for v1.0.0: a reference app in this repo (that's
`reference-apps`), an HTTP admin API, a cloud deployment surface, or
worker-isolation message passing (v2).

---

## How it works

| Crate | Role |
|---|---|
| `traverse-runtime` | Core execution engine — validates, places, and executes capabilities |
| `traverse-contracts` | Contract definitions, parsing, and validation |
| `traverse-cli-rs` | Command-line interface (binary: `traverse-cli`) — register, list, validate, run |
| `traverse-mcp` | Model Context Protocol stdio server and governed MCP-facing surface |
| `traverse-embedder` | Public Rust embedder SDK (`embedder-api/1.0.0`) for Linux GTK and CLI clients |
| `traverse-expedition-wasm` | Expedition example domain compiled to `wasm32-wasi` |
| `traverse-native-bridge` | Deterministic builder for the governed native runtime WebAssembly bridge |
| `traverse-swift-host` | Apple static-library feasibility host for the Traverse runtime bridge |

`traverse-registry` (capability and event registries with deterministic
traversal) lives in [`traverse-framework/registry`](https://github.com/traverse-framework/registry)
so capabilities publish and version independently of the runtime. The runtime
never talks to that repo live — `traverse-cli registry sync` pulls a signed
index artifact into local workspace state, and execution reads local state
only.

Boundaries and portability rules: [docs/adapter-boundaries.md](docs/adapter-boundaries.md) ·
[docs/compatibility-policy.md](docs/compatibility-policy.md) ·
[docs/decision-log.md](docs/decision-log.md).

---

## For Agents

This project supports AI-assisted development with Codex and Claude Code running
in parallel.

| Agent | File | Purpose |
|---|---|---|
| Claude Code | [`CLAUDE.md`](CLAUDE.md) | Project context, governance rules, speckit workflow |
| Codex | [`AGENTS.md`](AGENTS.md) | Project context, coordination rules, speckit workflow |
| All agents | [`.specify/memory/constitution.md`](.specify/memory/constitution.md) | Pointer to the org constitution in [`traverse-framework/.github`](https://github.com/traverse-framework/.github) (adopted release in [`.governance-version`](.governance-version)), plus the Traverse-specific rules |

Workflow: read your entry-point file → claim the ticket (check `agent:claude` /
`agent:codex` labels and existing branches) → branch `NNN-feature-name` → write
`specs/<branch>/spec.md` before code → implement the smallest change that
satisfies the spec → open a PR with `## Governing Spec`, `## Project Item`, and
`## Validation` sections. Full rules: [`docs/multi-thread-workflow.md`](docs/multi-thread-workflow.md).

---

## Governance

Code must align with an approved, immutable spec or it does not merge.

| Artifact | Location | Role |
|---|---|---|
| Specs | [`specs/`](specs/) | Versioned, immutable, merge-gating |
| Contracts | [`contracts/`](contracts/) | Source of truth for runtime behavior |
| Constitution | [`.specify/memory/constitution.md`](.specify/memory/constitution.md) | Overrides all convenience decisions |
| CI gate | [`scripts/ci/spec_alignment_check.sh`](scripts/ci/spec_alignment_check.sh) | Deterministic, AI-agnostic |

Start with [001-foundation-v0-1](specs/001-foundation-v0-1/spec.md) (core
runtime, CLI, MCP surface), [004-spec-alignment-gate](specs/004-spec-alignment-gate/spec.md)
(the CI gate), and [049-v1-milestone-gate](specs/049-v1-milestone-gate/spec.md)
(what v1.0.0 requires).

[GitHub Project 1](https://github.com/orgs/traverse-framework/projects/1/) is
the canonical board — all active work has an issue, a project item, and a PR.

---

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md) — especially **First contributions** —
then [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).
Pick a [`good first issue`](https://github.com/traverse-framework/traverse/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
or [`help wanted`](https://github.com/traverse-framework/traverse/labels/help%20wanted)
ticket; docs/examples marked `no-spec-needed` do not need a new `specs/` slice.
Runtime and contract changes still need an approved governing spec.

Common starting points: [docs/getting-started.md](docs/getting-started.md) ·
[docs/troubleshooting.md](docs/troubleshooting.md) ·
[docs/what-can-i-build.md](docs/what-can-i-build.md) ·
[docs/quality-standards.md](docs/quality-standards.md).

---

## Built on UMA

| | UMA | Traverse |
|---|---|---|
| What it is | Architecture model + book | Working runtime implementation |
| Business capabilities | Defines the concept | Executes them with contracts and specs |
| Portability | Describes the pattern | Enforces it through WASM and adapters |
| Governance | Specifies the rules | Immutable specs and CI gates |
| AI safety | Describes requirements | Explainable runtime traces |

Read the [UMA book](https://www.universalmicroservices.com/) and the
[UMA code examples](https://github.com/enricopiovesan/UMA-code-examples).

---

<details>
<summary><strong>Full documentation index</strong></summary>

### Authoring

- [docs/capability-contract-authoring-guide.md](docs/capability-contract-authoring-guide.md) — capability contracts
- [docs/event-contract-authoring-guide.md](docs/event-contract-authoring-guide.md) — event contracts
- [docs/wasm-agent-authoring-guide.md](docs/wasm-agent-authoring-guide.md) — WASM capability authoring
- [docs/wasm-microservice-authoring-guide.md](docs/wasm-microservice-authoring-guide.md) — WASM microservice authoring
- [docs/workflow-composition-guide.md](docs/workflow-composition-guide.md) — composing workflows
- [docs/workflow-authoring-guide.md](docs/workflow-authoring-guide.md) — plan-then-seal default vs adaptive opt-in
- [docs/capability-publish.md](docs/capability-publish.md) — publishing to the registry
- [docs/expedition-example-authoring.md](docs/expedition-example-authoring.md) — worked example

### Releases

- [docs/releases/v0.17.1.md](docs/releases/v0.17.1.md) — current release notes
- [docs/releases/v0.17.0.md](docs/releases/v0.17.0.md) — prior release notes
- [docs/releases/v0.16.2.md](docs/releases/v0.16.2.md) — prior release notes
- [docs/releases/v0.16.1.md](docs/releases/v0.16.1.md) — prior release notes
- [docs/releases/v0.16.0.md](docs/releases/v0.16.0.md) — prior release notes
- [docs/releases/v0.15.0.md](docs/releases/v0.15.0.md) — prior release notes
- [docs/releases/v0.14.0.md](docs/releases/v0.14.0.md) — prior release notes
- [docs/releases/v0.13.0.md](docs/releases/v0.13.0.md) — prior release notes
- [docs/releases/v0.12.0.md](docs/releases/v0.12.0.md) — prior release notes
- [docs/releases/v0.11.0.md](docs/releases/v0.11.0.md) — prior release notes
- [docs/releases/v0.10.2.md](docs/releases/v0.10.2.md) — prior release notes
- [docs/releases/v0.10.1.md](docs/releases/v0.10.1.md) — prior release notes
- [docs/releases/v0.10.0.md](docs/releases/v0.10.0.md) — prior release notes
- [docs/releases/v0.8.1.md](docs/releases/v0.8.1.md) — prior release notes

### Consumer and packaging paths

- [docs/app-consumable-consumer-bundle.md](docs/app-consumable-consumer-bundle.md) — versioned consumer bundle
- [docs/app-consumable-package-release-pointer.md](docs/app-consumable-package-release-pointer.md) — package release pointer
- [docs/packaged-traverse-runtime-artifact.md](docs/packaged-traverse-runtime-artifact.md) — packaged runtime artifact
- [docs/packaged-traverse-mcp-server-artifact.md](docs/packaged-traverse-mcp-server-artifact.md) — packaged MCP server artifact
- [docs/youaskm3-canonical-app-http-path.md](docs/youaskm3-canonical-app-http-path.md) — canonical HTTP app path
- [docs/youaskm3-canonical-mcp-client-path.md](docs/youaskm3-canonical-mcp-client-path.md) — canonical MCP client path
- [docs/youaskm3-integration-validation.md](docs/youaskm3-integration-validation.md) — youaskm3 integration validation
- [docs/youaskm3-published-artifact-validation.md](docs/youaskm3-published-artifact-validation.md) — published-artifact validation
- [docs/youaskm3-compatibility-conformance-suite.md](docs/youaskm3-compatibility-conformance-suite.md) — compatibility conformance suite
- [docs/youaskm3-real-shell-validation.md](docs/youaskm3-real-shell-validation.md) — real shell validation
- [docs/mcp-real-agent-exercise.md](docs/mcp-real-agent-exercise.md) — real AI agent exercise for the MCP surface

### v0.3.0 consumer paths

- [docs/v0.3.0-public-surface-compatibility.md](docs/v0.3.0-public-surface-compatibility.md) — v0.3.0 public surface compatibility
- [docs/v0.3.0-source-build-consumer-packaging.md](docs/v0.3.0-source-build-consumer-packaging.md) — source-build packaging for v0.3.0 consumers
- [docs/v0.3.0-downstream-validation-path.md](docs/v0.3.0-downstream-validation-path.md) — downstream validation path for v0.3.0
- [docs/youaskm3-v0.3.0-integration-readiness.md](docs/youaskm3-v0.3.0-integration-readiness.md) — v0.3.0 integration readiness index

### Reference

- [docs/adapter-boundaries.md](docs/adapter-boundaries.md) — adapter and portability boundaries
- [docs/compatibility-policy.md](docs/compatibility-policy.md) — versioning and compatibility
- [docs/troubleshooting.md](docs/troubleshooting.md) — shortest path through common failures
- [docs/what-can-i-build.md](docs/what-can-i-build.md) — concrete app and integration patterns
- [docs/benchmarks.md](docs/benchmarks.md) — measured latency methodology
- [docs/decision-log.md](docs/decision-log.md) — consolidated architecture decisions

</details>

---

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Related Work

- [UMA-code-examples](https://github.com/enricopiovesan/UMA-code-examples)
- [Universal Microservices Architecture — Book](https://www.amazon.com/dp/B0GTTTTQH4)
- [Contract-Driven AI Development (C-DAD) — White Paper](https://drive.google.com/file/d/1HC_ZWJl9aYaMeN78qiL3ZYBVY7mAGl3f/view)
- [Speaking](https://enricopiovesan.github.io/enricopiovesan/)
- [github.com/enricopiovesan](https://github.com/enricopiovesan)
