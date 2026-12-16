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

## 4. Frontier Formal Verification & Lean-Internalization Roadmap (0 New Hard Keywords)

All frontier upgrades strictly preserve Taut's core axioms (zero hard-keyword bloat, minimal zero-dep TCB, `<1ms` L0 fast path, MVS + Perceus). Beyond calling external Lean 4, Taut systematically ports Lean 4's own native automated reasoning engines directly inside `taut-prove`/`taut-verify`/`taut-mir`:

### Phase A · Immediate Type-Surface & Zero-Cost Ergonomics (Post-Gate-1)
1. **Default Nominal Distinct `type` + Contextual `alias` (`feat/type-default-distinct-alias`)**: Retire `@distinct` (`W0452` transitional warning) -> 7-repo OOP (`impl Type`) & zero-bare-`Int` convergence; make `W0451` opt-in via `taut check --warn-redundant-checks` (default OFF while keeping zero-cost MIR dead-branch folding automatic).
2. **Cross-File `impl XTrait for Type {}` Inherent Aggregation (Confirmed)**: Allow `impl XTrait for Type {}` (or partial disambiguation overrides) to declare conformance once at `Type` while aggregating inherent methods from package-wide `impl Type { ... }` blocks, enforcing complete method sets + Liskov `E0504` / gate `E0763` checks at package scope (0 new keywords).
3. **`taut check --trust-report`**: Unified Trust-Cone + Residual Trap Density summary.
4. **True Target-Width `USize`/`ISize` + `keel/arch` 70/30 Privileged Formal Architecture (Confirmed)**:
   - Bind `USize`/`ISize` across Verifier, MIR, LLVM, and Kova (`keel` 32/64-bit pointer parity);
   - Lift ~70% of `keel/arch/*/hal*.S` (BSS zeroing, `BootInfo` setup, Stage-1 MMU tables, UART/GIC/PLIC MMIO, trap dispatch) into `@mem.no_heap` Pure Taut + `comptime offset_of` / typed KIR;
   - Keep ~60-line hardware trampoline (reset pre-stack, 2048B/128B vector table, `eret`/`sret` register save/restore) backed by auto-generated `comptime offset_of` headers + Kova `mod_asm` **Privileged Asm Static Verifier** (vector alignment/size, save/restore register bijection, user-return scrub, and `isb`/`dsb`/`sfence.vma` barriers).
5. **Low-Cost Zero-Syntax Wins (~100–300 LOC each)**:
   - Automatic postcondition/range summary propagation for short private non-recursive helpers;
   - Automatic `record ... where` invariant projection on parameters and `FieldLoad`;
   - Flow-sensitive relational path refinement (post-guard & early-return negated facts);
   - Heuristic counterexample shrinking (human-readable minimal counterexamples instead of raw `i64::MIN`-like values).

### Phase B · Porting Lean 4 Native Engines into `taut-prove` / `taut-mir` (Priority Order)
1. **P1 · Lean `simp` Certified Normalizer + `Subtype` Refinement Passthrough to MIR/KIR**:
   - Pre-proved confluent rewrite rules for `std/` containers (`List`/`Bytes`/`Map`/`Set`/`Option`/`Result`/`GhostSeq`) & bitops before L0;
   - Thread `type ... where` refinement facts directly into MIR/KIR/LLVM `assume` & range metadata so proofs automatically yield dead-branch folding, BCE/overflow elision, and SIMD/branchless optimizations.
2. **P2 · Lean `grind` Core (Shared E-Graph + CutSat + ADT Injection)**:
   - Nelson-Oppen shared E-Graph combining EUF, exact integer linear + divisibility (`a | b`) CutSat, and record/enum projection axioms emitting zero-dep `proof_kernel` certificates -> pushing zero-Z3 L0 auto-proof rate to `95%+` (including browser Wasm!).
3. **P3 · Lean `bv_decide` (SAT + Zero-Dep LRAT Kernel) + `SizeOf`/SCT Termination + `fun_induction`**:
   - Bit-blast bitvector & TV goals with independent LRAT proof checking (removing Z3 from BV & TV TCB);
   - Automatic Size-Change Termination (SCT) + lexicographic `SizeOf` measures (eliminating manual `decreases`);
   - Automatic control-flow-aligned functional induction (`fun_induction`/`fun_cases`) for codecs (`decode(encode(x)) == x`) & bidirectional lenses.

### Phase C · Frontier Systems & Multi-Threaded Verification
1. **Proof-Carrying SMT (Alethe / Carcara)**: Independently verify L1 Z3/cvc5 Alethe proof certificates inside the zero-dep kernel / Lean 4.
2. **Automatic Loop Invariant Synthesis (CHC / Spacer / ICE-DT)**: Zero-annotation synthesis for coupled multi-variable & container loops.
3. **Weak-Memory Atomic-MIR Model Checking (TruSt / Optimal-DPOR / GenMC, `VF-16`)**: Explore production MIR atomics directly under SC / TSO / ARM64 acquire-release without hand-duplicated models.
4. **E-Graph Equality Saturation + Equivalence-Driven Superoptimization (Egglog / ISLE / Alive2)**: Certify Kova rewrites and formally replace readable specs with faster SIMD / branchless / lock-free implementations.
5. **Relational Hyperproperties (`2-safety` Product Programs)** & **Continuous Verifier Differential Fuzzing (`VF-17`)**: Constant-time crypto, mechanized `@verify.taint` non-interference, and automated CI L0-vs-Z3 / MIR-vs-backend soundness fuzzing.
