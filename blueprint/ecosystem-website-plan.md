# Taut-Lang Ecosystem Portal & Subsite Matrix — Architecture Plan

> **Org Policy**: Retain `github.com/taut-lang` (zero supply-chain or import-path breakage across all 13 repositories; positioned like `rust-lang` / `ziglang` as the formally verified systems toolchain family built on Taut).  
> **Root Portal**: `https://taut-lang.github.io/` (repo: `taut-lang/taut-lang.github.io`)  
> **Taut Language Subsite**: `https://taut-lang.github.io/taut/` (repo: `taut-lang/taut`, already Pages-enabled with 100% relative asset paths!)  
> **Kova Backend Subsite**: `https://taut-lang.github.io/kova/` (repo: `taut-lang/kova`, already Pages-enabled!)

---

## 1. Unified URL Topology & Ownership

Every repository owns its own `site/` directory and deploys independently via GitHub Actions Pages to its own subpath, preventing release coupling while sharing one coherent ecosystem identity:

| URL Path | Owning Repo | Role | Phase |
|---|---|---|---|
| `/` | `taut-lang/taut-lang.github.io` | **Ecosystem Portal**: full-stack map, core philosophy (Why Native FV, Why Not Lisp), transparent verification & benchmark hub | **Phase 1 (Now)** |
| `/taut/` | `taut-lang/taut` | **Taut Language**: docs, Wasm Playground, Browser AI Demo, Stdlib, Spec, Cookbook, ADRs | **Phase 1 (Live now)** |
| `/kova/` | `taut-lang/kova` | **Kova Backend**: KIR spec, 8-target matrix, Track-C & Lean 4 proofs, benchmarks | **Phase 1 (Live now)** |
| `/plumb/` | `taut-lang/plumb` | **Plumb (Go 1.24–1.28)**: `plumb test`, `llgo2/test/std` & `$GOROOT/test` live scoreboard, Go/LLGo2 benchmarks | Phase 2 (Post-M5) |
| `/anvil/` | `taut-lang/anvil` | **Anvil (C89–C23 & C++98–17+)**: `c-testsuite` scoreboard, `--verify-c` pilot, Clang/GCC benchmarks | Phase 2 (Post-M3) |
| `/p9ir/` | `taut-lang/p9ir` | **p9ir (Plan 9 `.s` → KIR)**: 6-arch coverage, 173+ Alive2 Z3 equivalence proofs | Phase 2 |
| `/wasmvm/` | `taut-lang/wasmvm` | **WasmVM (Wasm 3.0 + WASI P1/P2/P3)**: 82,374 spec suite, CoreMark & Sightglass vs Wasmtime/V8 | Phase 2 |
| `/spindle/` | `taut-lang/spindle` | **Spindle (Free-Threaded Python)**: RFC/roadmap → `Lib/test` & `pyperformance` vs CPython 3.14t/PyPy | Phase 3 (Post-Anvil M3) |

### Zero-Broken-Link Legacy Redirects (Phase 1 Mandatory)
Because `https://taut-lang.github.io/` previously mirrored `taut/site/` at root, `taut-lang.github.io` MUST serve fast static redirect stubs (HTML `<meta http-equiv="refresh">` + canonical link + JS query/hash passthrough) for every legacy root path:
- `/playground/` → `/taut/playground/`
- `/ai-demo/` → `/taut/ai-demo/`
- `/guide/` → `/taut/guide/`
- `/cookbook/` → `/taut/cookbook/`
- `/spec/` → `/taut/spec/`
- `/stdlib/` → `/taut/stdlib/`
- `/syntax/` → `/taut/syntax/`
- `/references/` → `/taut/references/`
- `/charts/` → `/taut/charts/`
- `404.html`: smart client-side check for legacy `/taut/` paths plus clean navigation back to `/` and `/taut/`.

---

## 2. Core Narrative Pillars of the Root Portal

```
         Python (Spindle) · Go (Plumb) · C/C++ (Anvil) · Plan 9 (p9ir) · Wasm 3.0 (WasmVM)
                                            │
                       Taut Language (MVS · Zero-GC · Native L0/L1/DPOR/Lean 4)
                                            │
                Kova Compiler Backend (Block-Param SSA · Zero LLVM · Track-C · 3,376+ Lean 4)
                                            │
              ARM64 · x86_64 · RISC-V · Wasm32 · Metal · CUDA · Vulkan · WebGPU
```

1. **Full-Stack Architecture Map**: Show how all 7 projects reinforce one single verified systems stack with zero LLVM dependency.
2. **Why Native Comprehensive Formal Verification (and What It Actually Caught)**:
   - Proof-carrying optimization (elided bounds/overflow checks directly accelerate Kova & WasmVM);
   - Honest empirical defect ledger (`taut/docs/verification-defect-ledger.md`) strictly separating **SMT/Lean theorem proofs** vs **compile-time static validators (Translation Validation)** vs **corpus/differential testing** (per `D-53`);
   - Clear 6-boundary rubric for **When Taut SMT/ModelCheck suffices vs When Lean 4 is required** (`Probe`, `DivConst`, arbitrary-trace `Escape`/`Defer`/`RuleP`, metatheorems, minimal TCB).
3. **Why Not Lisp for a Verified Zero-GC Systems Stack**:
   - Respectful, first-principles comparison against Common Lisp / Scheme / ACL2: uniform tagged boxing + GC dependency, unrestricted Turing-complete macros breaking incremental cache & counterexample spans, vs Taut's static value-semantic layout + Perceus/MVS + refinement-typed HIR + reviewable infix contracts.
4. **Data-Driven Verification & Benchmark Hub (`site/metrics.json`)**:
   - No stale hardcoded marketing claims: Phase 2 aggregates per-repo `metrics.json` produced by CI, carrying commit SHA, timestamp, separated verification layers (`proved_lean4`, `proved_z3_l0`, `model_checks`, `static_validators`, `unknown`, `skipped`), external compliance ratios (`llgo2/test/std`, `$GOROOT/test`, `c-testsuite`, Wasm 3.0), and same-machine competitor benchmarks.

---

## 3. Two-Phase Rollout

- **Phase 1 (Immediate)**:
  1. Build & merge **PR #1 on `taut-lang/taut-lang.github.io`**: new Ecosystem Portal at `/`, legacy `/taut/...` redirect stubs + `404.html`, fast static Pages deploy workflow (~15s instead of redundant 15-min Rust rebuilds), and `docs/PORTAL_PLAN.md` + `metrics.schema.json`.
  2. Update `taut-lang/taut` GitHub repository `homepage` to `https://taut-lang.github.io/taut/` and remove the obsolete `taut -> taut-lang.github.io` full-mirror dispatch in `taut/.github/workflows/pages.yml` (in Taut PR #240, right after PR #239 merges).
  3. Add lightweight ecosystem top-bar link (`← Taut-Lang Ecosystem` / switcher) to `taut/site/` and `kova/site/` so users move seamlessly between `/`, `/taut/`, and `/kova/`.
- **Phase 2 (As Subprojects Mature)**:
  - Publish `/plumb/`, `/anvil/`, `/p9ir/`, `/wasmvm/`, and `/spindle/` GitHub Pages subsites with CI-generated `metrics.json`, feeding live data into the root portal's `/verification/` and `/benchmarks/` views.
