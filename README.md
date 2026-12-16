# `taut-lang/meta`

Cross-ecosystem architecture blueprints, formal verification ledgers, verifier escape audits, external code-review baselines, and cross-repository RFCs for the **`taut-lang`** ecosystem.

## Repository Layout

| Directory | Contents |
|---|---|
| [`blueprint/`](blueprint/) | Cross-repo master blueprint ([`ecosystem-master-blueprint.md`](blueprint/ecosystem-master-blueprint.md)), finalized multi-repo roadmaps (Lean 4 verification kernel & dual Stage0, 3-Tier OS, `@embed` + 32-bit MCU, dual-layer targets, `@verify.*` ergonomic simplification), and unified portal plan ([`ecosystem-website-plan.md`](blueprint/ecosystem-website-plan.md)). |
| [`verification/`](verification/) | Canonical cross-ecosystem **Verifier Escape Audit** ([`verifier-escape-audit.md`](verification/verifier-escape-audit.md), `VF-01..VF-18`), **Formal Verification Defect Ledger** ([`verification-defect-ledger.md`](verification/verification-defect-ledger.md), `DEF-01..DEF-196`), and **Formal-Discovery-Driven Performance Ledger** ([`formal-perf-discovery-ledger.md`](verification/formal-perf-discovery-ledger.md), `FPD-001..FPD-016` paper archive). |
| [`audits/`](audits/) | Cross-repo architecture health audits ([`architecture-health-audit.md`](audits/architecture-health-audit.md), [`architecture-rightsizing-audit-2026-12.md`](audits/architecture-rightsizing-audit-2026-12.md)) and independent external `codex` (`gpt-6.3-astra`) ecosystem baselines ([`2026-12-codex-ecosystem/`](audits/2026-12-codex-ecosystem/)). |
| [`rfcs/`](rfcs/) | Cross-repository RFCs (queued: `@embed` sandboxed `.rodata` resources, `kova` canonical hardware targets + `taut` thin overlay, `@verify.*` ergonomic simplification, 3-Tier Keel OS). |

## Ecosystem Repositories

| Repository | Role |
|---|---|
| [`taut-lang/taut`](https://github.com/taut-lang/taut) | Formally verified systems & AI language, compiler (`taut`), proof stack, and frozen Tier-0/1 `std/` |
| [`taut-lang/kova`](https://github.com/taut-lang/kova) | Pure-Taut Zero-LLVM native/cross/Wasm backend, multi-dialect assembler (`mod_asm`), and native linker |
| [`taut-lang/taut-kit`](https://github.com/taut-lang/taut-kit) | Shared Pure-Taut foundation libraries (`verifykit`, `coro_kit`, `kova_sdk`, `testkit`, `benchkit`, `lsp_kit`, `diag`, `cli_kit`, `fmt_lint`) |
| [`taut-lang/keel`](https://github.com/taut-lang/keel) | Zero-heap (`@mem.no_heap`) formally verified layered OS (`keel-core`, `keel-bare`, `keel-micro`) |
| [`taut-lang/wasmvm`](https://github.com/taut-lang/wasmvm) | Pure-Taut WebAssembly 2.0/3.0 + WASI P1/P2/P3 multi-tier runtime |
| [`taut-lang/carve`](https://github.com/taut-lang/carve) | Pure-Taut C89..C23 & C++98..C++26 compiler targeting Kova |
| [`taut-lang/gantry`](https://github.com/taut-lang/gantry) | Pure-Taut Go compiler targeting Kova |
| [`taut-lang/pivot`](https://github.com/taut-lang/pivot) | Pure-Taut free-threaded Python 3.14t compiler, VM, and Tier-2 JIT targeting Kova |
| [`taut-lang/p9ir`](https://github.com/taut-lang/p9ir) | Formally verified Plan 9 assembly-to-KIR lifter (`mod_asm` consumer) |
| [`taut-lang/taut-lang.github.io`](https://github.com/taut-lang/taut-lang.github.io) | Unified ecosystem website & interactive playground |

## Governance Rule

Every major milestone PR merged across `taut-lang/*` that closes a `VF-*` escape or `DEF-*` defect, or updates cross-repo architecture decisions, should update the corresponding canonical record in `taut-lang/meta`.
