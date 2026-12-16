# Formal Verification × Testing Governance & Frontier Roadmap (`taut-lang/meta`)

> **Status**: Active Governance Standard (2026-12-16)
> **Scope**: All repositories under `taut-lang/*` (`taut`, `kova`, `keel`, `gantry`, `carve`, `pivot`, `wasmvm`, `taut-kit`).

---

## 1. Review & Testing Convergence Policy

1. **1-Round Review Gate (R1 Only)**:
   - Every PR gets at most **1 round of external review (R1)** focused strictly on **P0 / severe P1 soundness, memory safety, ABI, concurrency, or TCB flaws**.
   - Low-priority findings (**P2 / style / theoretical nits**) are **passed without multi-round churn**.
   - Difficult bug localization / root-cause debugging may still invoke `codex` on demand.
2. **Test Slimming Principle (No Testing What Is Universally Proved)**:
   - Do **not** accumulate dozens of repetitive boundary unit tests for properties already universally proved (`∀x`) by types (`where` / nominal `type` / `@linear` / exhaustive `match`) or L0/Z3/TV/model checking.
   - Each verifier rule or formal pass requires only **1 minimal positive test + 1 minimal fail-closed fault-injection negative test** (proving the verifier is alive).
   - Concentrate test budgets and differential oracles on **unverified trust boundaries** (OS syscalls, external C/Go/Python/Wasm specs, ABI interop, and Rust host / runtime RC edges).

---

## 2. Four-Quadrant Division: Formal Coverage vs Test Coverage

| Quadrant | Primary Mechanism | Minimal Complement | Examples |
|---|---|---|---|
| **① Internal Invariants & Memory/Arithmetic/Protocol Safety (`∀x`)** | **Formal** (default nominal `type ... where`, `@linear`, exhaustive `match`, L0/Z3, `@verify.model_check`) | 1 positive + 1 fault-injection negative test | Overflow, OOB, div-by-zero, cross-`await` `@linear` leak (`E0862`), lock order, ledger conservation |
| **② Compiler / Optimizer / Backend Semantic Equivalence** | **Translation Validation (`QF_BV` / Alive2)** + deterministic post-RA/post-emit/post-link validators | Compact differential fuzzer for non-arithmetic RC/coro paths | Shift/saturation/bit-width parity, Kova `mod_asm` encoding round-trip, Win64 ABI |
| **③ External Specifications & Heterogeneous World** | **Differential Oracles + Upstream Conformance Suites** | `@ffi.repr` + `comptime size_of/offset_of` layout locks | Windows `syscall.EEXIST`, Python `hash(True)==hash(1)`, SysV bitfields, SQLite/CPython/GOROOT |
| **④ Verifier & Proof Kernel (TCB)** | **Mechanized Metatheory (`CoreTautSoundness.lean`) + L0-vs-Z3 self-checks** | 1-round R1 independent audit | Preventing verifier escapes (`VF-01..VF-18`) |

---

## 3. Three-Dimensional Joint Reliability Metric (Trust-Cone Health)

Avoid vanity line-coverage or raw proof-count inflation. Judge reliability jointly across three orthogonal metrics:

1. **Residual Trap Density (`taut check --report-traps`)**: Number of unproved runtime traps/checks remaining in production hot paths (target: approaching `0` via stronger types & automatic synthesis rather than more boundary tests).
2. **Trust-Cone Surface Ratio (`D-24` Receipt `spec_cone_sha256` + `@verify.pin --strict-wired`)**: Ratio of Verified Pure-Taut vs unverified boundary code (`unsafe`, `extern "C"`, OS/FFI shims, Rust host), ensuring high-density differential tests focus on the unverified boundary.
3. **Escape-to-Formal Ratio**: Every real defect in Quadrant ①/② MUST upgrade a type, invariant, or verifier/validator (never close solely by adding a point boundary unit test); Quadrant ③ external spec diffs go into minimal differential oracles.

---

## 4. Frontier Formal Verification Roadmap (High-Leverage Research Adoption)

All frontier upgrades strictly preserve Taut's core axioms (zero hard-keyword bloat, minimal zero-dep TCB, `<1ms` L0 fast path, MVS + Perceus):

1. **Type-System Surface Hardening (Immediate — Post-Gate-1)**:
   - Default nominal distinct `type` (retiring `@distinct`) + contextual `alias` -> 7-repo OOP (`impl Type`) & zero-bare-`Int` convergence.
   - `taut check --trust-report`: unified Trust-Cone + Residual Trap Density summary.
   - True target-width `USize`/`ISize` across Verifier, MIR, LLVM, and Kova.
2. **Proof-Carrying SMT & TCB Minimization (Alethe / Carcara / Lean-auto)**:
   - Independently check L1 Z3/cvc5 **Alethe proof certificates** inside Taut's zero-dep proof kernel / Lean 4 so even Z3 exits the trusted computing base.
3. **Automatic Loop & Recursive Invariant Synthesis (CHC / Spacer / ICE-DT)**:
   - Constrained Horn Clause (CHC) & data-driven ICE-DT invariant synthesis over MVS/SSA loops so developers get zero-annotation verification even for coupled multi-variable & container loops.
4. **Weak-Memory Atomic-MIR Model Checking (TruSt / Optimal-DPOR / GenMC, `VF-16`)**:
   - Directly explore production MIR atomic loads/stores/CAS under SC / TSO / ARM64 acquire-release semantics with Optimal-DPOR (POPL 2022 TruSt) — eliminating hand-duplicated protocol models.
5. **E-Graph Equality Saturation + Equivalence-Driven Superoptimization (Egglog / ISLE / Alive2)**:
   - Certify Kova rewrite passes via e-graphs + SMT TV, and unlock **formally proved faster replacements** (SIMD vectorization, branchless/bounds-free/lock-free transforms proved equivalent to readable specs).
6. **Relational Hyperproperties (`2-safety` Product Programs)**:
   - Compile-time constant-time cryptography checks (zero secret-dependent branches/indices) and mechanized non-interference (`@verify.taint`) building directly on `CoreTautSoundness.lean`.
7. **Continuous Verifier Differential Soundness Fuzzing (`VF-17`)**:
   - Automated CI L0-vs-Z3 and MIR-vs-LLVM/Kova soundness fuzzing to catch verifier escapes before merge.
