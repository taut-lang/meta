# Cross-Ecosystem Architecture Health & Right-Sizing Audit (2026-12)

> **Mandate**: Pause `dast-os-v3` and Pure-Taut Lean 4 kernel; stop piling up micro-optimizations; first honestly diagnose whether every existing repository's architecture is still **clean, well-layered, and right-sized ("良好、恰好")**, and sequence targeted architectural improvements **before** finishing remaining project features.

---

## 1. Executive Verdict by Repository

| Repo | Prod Size (Git-Tracked) | Arch Verdict | Core Structural Diagnosis |
|---|---|---|---|
| **`keel`** | 31 `.taut` / 18.5k LOC (`0` `.py/.sh/.c`) | **A (Clean & Right-Sized)** | Best modularity in the ecosystem (`1` file >=1200L: `tools/build_kernel/main.taut` 1812L). 70/30 formal `arch/` split & 3-tier profiles are crisp. Only needs `@verify.pin` -> bidirectional `@verify.lean` migration + `build_kernel` split. |
| **`p9ir`** | 30 `.taut` / 24.3k LOC (`0` `.py/.sh/.c`) | **A (Clean & Right-Sized)** | Clean `core/` + per-arch `arch/{arm64,amd64,riscv64,arm,wasm}/` separation, 0 `unsafe{}`, 100% GOROOT `.s` coverage. Feature-complete; only light file splitting if any arch file exceeds 1500L. |
| **`wasmvm`** | 60 `.taut` / 45.4k LOC (`1` `.c` 345L) | **A- (Clean, Minor Duplication)** | Clean core/engine/compiler/wasi layering, 0-GC Perceus `live=0`, beats LLVM/V8/Wasmtime. Minor debt: `compiler/codegen/kova_tier2_kbc.taut` (1,188L) duplicates `taut-kit/kova_sdk/kbc_builder.taut` (938L). |
| **`taut-kit`** | 30 `.taut` / 13.6k LOC (`0` `.py/.sh/.c`) | **A- (Clean, Under-Consumed)** | Right concept (shared `verifykit`, `kova_sdk`, `fmt_lint`, `benchkit`, `testkit`), but `style_lint.taut` grew to `2,339L` and several downstream repos still duplicate KBC encoders / Lean 4 audit runners instead of consuming `taut-kit`. |
| **`carve`** | 93 `.taut` / 65.5k LOC (`0` non-test `.c`) | **B+ (Clean Layering, Cap-Crowding)** | Zero `unsafe{}` in prod, clean `preproc -> front -> sema -> ir -> backend/kova` pipeline. 17 files crowd `1,200–1,433L`; remaining work is M10 `libc++` 14 headers (C++ template/concept completeness, not architecture distortion). |
| **`pivot`** | 86 `.taut` / 63.8k LOC (`0` non-test `.c`) | **B+ (Good, Needs Legacy & KBC Cleanup)** | Clean `abi -> front -> compiler -> vm/jit -> runtime -> capi`, 257 Lean 4 proofs. Still carries **46 prefix `await`** + **8 `@distinct`** legacy syntax sites, duplicates `jit/kbc_builder.taut` (605L), and mounts `Lib/test` with 251 `XFAIL`s remaining. |
| **`gantry`** | 88 `.taut` / 65.4k LOC (`0` non-test `.c`) | **B (Moderate Shim/Builder Sprawl)** | Clean zero-toolchain design, **but** `mir/` has 31 files with **25 files >=1,200L** and **160 KB of compiler-side stdlib shims** (`shim_fmt_os.taut` 76KB, `shim_sync_conc.taut` 50KB, `shim_reflect_json.taut` 27KB) competing with compiling untouched GOROOT stdlib packages (currently 84/179 `llgo2/test/std`). |
| **`kova`** | 191 `.taut` / 133.5k LOC + **20 `.py` (13.5kL)** | **B (Strong Core, Wrong-Layer Leaks & Python Debt)** | Formal verification core (4,500 Lean 4 theorems, `perf_invariants.taut`, `reentrancy_audit.taut`) is world-class, **but**: (1) lacks native Mach-O `RelocRel32` & direct `blr` codegen (forcing `llgo2` to write a 993L binary patcher!), (2) 36 files >=1,200L (`cfg_switch_opt` 1,844L, `regalloc_fast` 1,685L), (3) still relies on **13.5k LOC of Python** verification/test scripts (`verify_peepholes_z3.py` 2,422L, `verify_mod_asm_z3.py` 1,877L, `verify_smt_z3.py` 1,533L, `verify_lean4.py` 413L) instead of Pure-Taut/`taut-kit`, and (4) `0` `@verify.lean` / `@verify.model_check` annotations in `.taut` source. |
| **`taut`** | 458.5kL Rust + 178kL prod `.taut` | **B- (Backend Triplication & Legacy Debt)** | Front-end `VerifiedHir` & formal verification stack (`taut-verify` + `taut-prove`) are strong, **but**: (1) **`taut-kova` (68.4kL) > `taut-llvm` (53.6kL)** with **~22.5kL of Perceus RC / CoW / borrow-release / container / type-infer passes triplicated** across `taut-kova`, `taut-llvm`, and `taut-codegen` instead of living once in `taut-mir`!; (2) `std/encoding/json/json.taut` is `2,926L`; (3) **187 prod files >=1,200L** riding the `H15` 2,250L ceiling; (4) legacy `@distinct` (66), prefix `await` (46), `mutate` (10), and procedural `size_of`/`align_of` still live in parser & codebase. |
| **`llgo2/backend/kova` + `mir/lower`** | `backend/kova` 14.2kL + `mir/lower` 21.9kL | **C+ (Sprint Growth — Layering Inversion!)** | Achieved historic perf victory (4/4 sustained workloads beat Go & LLVM), **but** grew **4,483 LOC of backend-layer logic inside `llgo2`** (`macho_rel32.go` 993L, `switch_lower.go` 2,011L, `jump_thread.go` 785L, `alloc_zero.go` 694L) + `emit_func.go` **4,293L** + `gcshadow.go` **2,862L** because Kova lacked native Mach-O `RelocRel32`, direct `blr`, and multi-range switch hoisting. Pushing those 2 general capabilities DOWN into `kova` lets `llgo2/backend/kova` shed ~3,000+ LOC while simultaneously accelerating `gantry`, `carve`, `pivot`, and `taut`! |

---

## 2. Six Root Structural Issues to Fix BEFORE Finishing Remaining Features

### Issue 1 (Highest Leverage): Layering Inversion Between `llgo2/backend/kova` and `kova`
- **Symptom**: During the Goal #2 sprint, `llgo2/backend/kova` accumulated `macho_rel32.go` (993L binary post-patcher for `ARM64_RELOC_SUBTRACTOR` + `blr x21` trampoline stripping), `switch_lower.go` (2,011L KIR switch fusion/hoisting), and `jump_thread.go` (785L KIR CFG cleanup), while `emit_func.go` reached `4,293L` and `gcshadow.go` reached `2,862L`. R1 `codex` caught 2 of its 5 P1 bugs specifically inside `switch_lower.go` because doing switch/load-key fusion on pre-lowered Go MIR inside a backend emitter is inherently fragile.
- **Right-Sized Fix**:
  1. Promote **native Mach-O `RelocRel32` (`SUBTRACTOR`+`UNSIGNED`)** and **direct indirect-call `blr` lowering (no `___kova_ind_*` trampoline when reg-addressable)** directly into `kova` (`backend/obj/macho.taut` + `backend/emit/a64/emit_a64.taut`), backed by Lean 4 + `obj_verify.taut` invariants.
  2. Promote **general typed/offset-safe multi-range switch fusion & constant-phi jump threading** cleanly into `kova/opt/` (splitting `cfg_switch_opt.taut` 1,844L into focused passes with formal KIR-level invariants).
  3. Then **delete** `macho_rel32.go` and shrink `switch_lower.go`/`jump_thread.go` in `llgo2` (and modularize `emit_func.go` + `gcshadow.go` to `<1,200L` per file), so **every** Kova frontend (`taut`, `gantry`, `carve`, `pivot`, `llgo2`) gets the exact same speedup automatically!

### Issue 2 (Biggest Maintenance Drag in `taut`): Three-Way Backend Duplication (`taut-kova` 68.4kL vs `taut-llvm` 53.6kL vs `taut-codegen` 14.3kL)
- **Symptom**: `taut-kova` (`68,402L`) is now **larger than `taut-llvm` (`53,644L`)**! Why? Because `borrow_release.rs`, `rec_rc.rs`, `rc_cleanup.rs`, `reclaim.rs`, `record_cow.rs`, `closure_rc.rs`, `containers.rs`, `field_borrow_promote.rs`, `flat_enum.rs`, `stack_arrays.rs`, `ssa_opt.rs`, `ssa_promote.rs`, and `types_infer.rs` (**22,549 LOC** in `taut-kova` alone!) duplicate Perceus RC / CoW / ownership / container lowering passes that ALSO exist independently in `taut-llvm/src/llvm_aot/mir_codegen/` (**18,274 LOC**) and `taut-codegen/src/jit/mir_codegen/`. Every language or RC fix (like `FPD-016`'s biased-RC checks!) has to be hunted down and fixed in **three** places.
- **Right-Sized Fix**:
  - Stop adding new RC/CoW/ownership optimizations inside `taut-kova` or `taut-llvm`!
  - Consolidate backend-agnostic Perceus RC, borrow-release, CoW-uniqueness, and flat-container lowering as **explicit, formally verified MIR passes inside `taut-mir`** (with `taut-mir/src/verify.rs` checking RC balance & uniqueness invariants on MIR before any backend runs). `taut-kova`, `taut-llvm`, and `taut-codegen` then become thin, dumb, deterministic emitters (~50% smaller, zero 3-way semantic drift).

### Issue 3 (Formal Stack Under-Utilization): Bidirectional `@verify.lean` = `0` Uses & Legacy `@verify.pin` / Python Provers
- **Symptom**: We merged full bidirectional `@verify.lean` + `taut lean sync` + caller L0/L1 SMT feedback (`taut#340`), yet **0 out of 9 repos** use `@verify.lean` (still 293 legacy one-way `@verify.pin` annotations + per-repo `verify_lean4` scripts totaling ~4kL, plus **13.5kL of Python** verifier scripts in `kova/scripts/`!).
- **Right-Sized Fix**:
  - Migrate `keel`, `gantry`, `carve`, `pivot`, `kova`, and `taut` core proofs from one-way `@verify.pin` -> compiler-enforced bidirectional `@verify.lean` so Lean 4 theorems actually feed back into L0/L1 verification of callers (and eliminate redundant `pins.txt` boilerplate!).
  - Consolidate per-repo `tools/verify_lean4` & `tools/check_pins` onto `taut-kit/verifykit` and gradually retire `kova/scripts/verify_*.py` into Pure-Taut `kova` subcommands (`kova verify-rules` / `kova audit-perf` / `taut lean sync`).

### Issue 4 (Cross-Repo SDK Duplication): 5 Separate `.kbc` / KIR Builders Across the Ecosystem
- **Symptom**: `taut-kit/kova_sdk/kbc_builder.taut` (938L) was built to be the single canonical Pure-Taut KBC emitter, yet `pivot/jit/kbc_builder.taut` (605L), `wasmvm/compiler/codegen/kova_tier2_kbc.taut` (1,188L), `carve/backend/kova/kir_emit.taut` (1,433L), and `p9ir/core/kir_builder.taut` (1,537L) all re-implement KBC/KIR serialization separately (`>5,000 LOC` duplicated, risking ABI drift whenever Kova evolves).
- **Right-Sized Fix**:
  - Make `taut-kit/kova_sdk` the single source of truth for `.kbc` v1 binary encoding (with a formal round-trip verifier against `kova/ir/kbc.taut`) and migrate `pivot` and `wasmvm` onto `taut_kit.kova_sdk` first.

### Issue 5 (Language Surface Cleanliness — Track A): Legacy Syntax Sunset & `lint_style` (`S001–S041`)
- **Symptom**: Production `.taut` files still carry **94 `@distinct`**, **92 prefix `await`**, and **13 `mutate`** occurrences (`taut`, `pivot`, `taut-kit`, `keel`, `kova`, `carve`), keeping legacy dual parser/checker branches alive in `taut-syntax` & `taut-verify`.
- **Right-Sized Fix (Track A — immediate, low-risk, net code deletion!)**:
  1. Run `taut-kit/tools/lint_style --fix` (`S001–S041`) across all 9 repos and eliminate all remaining `@distinct`, prefix `await`, infix `as`, and unnecessary `mutate` sites.
  2. Flip `W0452` (`@distinct`), `W0453` (prefix `await`), and `W0454` (infix `as`) to hard errors in `taut`, delete legacy dual parser paths, deprecate procedural `size_of`/`align_of`/`offset_of`/`type_name` in favor of `T.type.*`, and codify `S001–S041` into `taut/AGENTS.md` & `taut/docs/DECISIONS.md`.

### Issue 6 (`gantry` Compiler Shims vs Untouched GOROOT Stdlib — Strategy Choice Before Finishing `gantry`)
- **Symptom**: `gantry/mir/` holds **160 KB of hardcoded compiler shims** (`shim_fmt_os.taut`, `shim_sync_conc.taut`, `shim_reflect_json.taut`, `shim_net.taut`) while simultaneously compiling untouched GOROOT packages (`84/179` of `llgo2/test/std`).
- **Right-Sized Fix**: Stop growing `shim_*.taut`! Instead of adding more compiler-side shims to chase `llgo2/test/std` coverage, shrink `shim_*.taut` by compiling untouched GOROOT packages (`runtime/internal`, `syscall`, `os`, `sync`, `reflect`, `encoding/json`) over a tiny, formally verified OS/PAL syscall layer — exactly the clean architecture `pivot` uses to mount unmodified CPython `Lib/*.py`!

---

## 3. Recommended Phased Execution Plan (No Micro-Opt Sprawl, Refactor-Before-Finish)

| Phase | Scope | Architectural Goal | Measurable Done Bar |
|---|---|---|---|
| **Phase 1: Track A Clean Convergence (Now)** | All 9 `taut-lang` repos | Delete legacy dual syntax & enforce unified `S001–S041` style + archive paper ledger | `0` `@distinct`/prefix `await`/infix `as` across all 9 repos; `W0452–W0454` hard errors in `taut`; legacy parser code deleted; `S001–S041` in `AGENTS.md`/`DECISIONS.md` |
| **Phase 2: Structural Right-Sizing (High-Leverage Refactors)** | `kova`, `llgo2`, `taut-kit`, `taut` | Fix the 4 layering/duplication issues **before** new features | (1) Native Mach-O `RelocRel32` + direct `blr` in `kova` -> delete `llgo2/backend/kova/macho_rel32.go` & modularize `emit_func.go`/`gcshadow.go`; (2) Split oversized `std/encoding/json/json.taut` (2,926L), `style_lint.taut` (2,339L), `cfg_switch_opt.taut` (1,844L); (3) Consolidate `pivot`/`wasmvm` `.kbc` onto `taut-kit/kova_sdk`; (4) Extract shared Perceus RC / CoW MIR pass out of `taut-kova`/`taut-llvm`/`taut-codegen` into `taut-mir` (net `-10k+` Rust LOC!) |
| **Phase 3: Bidirectional Formal Upgrade** | `keel`, `gantry`, `carve`, `pivot`, `kova` | Turn Lean 4 proofs from one-way doc pins into live compiler-checked `@verify.lean` SMT axioms; retire Python proof scripts in `kova` | All core repos adopt `@verify.lean` + `taut lean sync` in CI; `kova/scripts/verify_*.py` shrunk/migrated to Pure-Taut |
| **Phase 4: Finish Existing Projects (Clean & Complete)** | `carve`, `gantry`, `pivot`, `wasmvm`, `keel` | Complete remaining real-world compatibility milestones on top of the clean architecture | • **`carve` M10**: remaining 14 unmodified upstream LLVM `libc++` headers + C99 `_Complex`<br>• **`gantry`**: GOROOT-native `llgo2/test/std` from `84/179 -> 140+/179` while *shrinking* `shim_*.taut`<br>• **`pivot`**: unmodified CPython `Lib/test` strict passes `13 -> 60+` + fast `_json` parity<br>• **`wasmvm` / `keel`**: polish remaining WASI RSS & `build_kernel` modularity |
