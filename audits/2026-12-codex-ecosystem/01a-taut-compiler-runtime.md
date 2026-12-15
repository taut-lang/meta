# Taut compiler and runtime — source review

**Reviewed revision:** `6fdcf72f`  
**Method:** Read-only static inspection against `AGENTS.md` and `docs/DECISIONS.md`. No builds, compiler invocations, tests, or filesystem modifications were performed.

The findings below concern compiler correctness, mathematical soundness, verification coverage, concurrency, and performance. Security vulnerability discovery and memory-corruption exploitation are outside this review. Reproduction sketches are source-derived and have not been executed.

## 1. Executive Verdict

- **The verification stack does not consistently satisfy D-11's fail-closed requirement.** L0 contains independently demonstrable arithmetic reasoning errors, and the dependent kernel's large-elimination check is insufficient.
- **Checked arithmetic differs across execution backends.** Kova omits shift-count checks and implements width-polymorphic saturation through signed 64-bit helpers. MIR evaluation loses `Float32` precision semantics.
- **Translation validation can report equivalence despite different observable trapping behavior.** Its LLVM model explicitly excludes important paths from comparison.
- **The Pure-Taut runtime reproduces several C11 scheduler defects.** Both implementations share incorrect fairness accounting, blocking-pool underutilization, and startup failure handling.
- **I would block a release claiming complete formal soundness or exact backend parity** until the P0 findings are addressed.

## 2. P0 — Critical soundness and silent miscompilation

### P0-01 — L0 confuses congruence with exact remainder equality

**Sources**

- `crates/taut-prove/src/l0/mod.rs:169-180`
- `crates/taut-prove/src/l0/eval.rs:1142-1178`
- `crates/taut-verify/src/checker/contracts_kernel.rs:636-653`
- `crates/taut-prove/src/proof_kernel.rs:367-386`

**Root cause.** `implies_mod_eq` normalizes the expected remainder using `rem_euclid`. The comparison checker interprets congruence as equality of the actual remainder. The extracted kernel witness repeats the same normalization.

**Trigger**

```taut
pub pure fn identity(x Int) Int
ensures x % 1 == 1
{
    x
}
```

The unknown congruence has modulus 1. Both residues normalize to zero, so the L0 comparison returns `Proved`. The actual remainder is always zero.

Negative dividends expose a second discrepancy because MIR uses truncating remainder at `crates/taut-mir/src/eval_builtins.rs:1989-1994`.

**Fix.** Require a canonical, sign-compatible remainder before converting congruence into equality. Encode the actual remainder semantics in the kernel witness.

### P0-02 — Saturating `i128` arithmetic produces false mathematical equalities

**Sources**

- `crates/taut-prove/src/l0/mod.rs:60-85,123-148`
- `crates/taut-prove/src/l0/eval.rs:397-408,1458-1463,1521-1523`
- `crates/taut-verify/src/checker/contracts.rs:336-352`

**Root cause.** The interval and exact-congruence domains saturate intermediate arithmetic at `i128` limits. Saturated endpoints remain ordinary exact values, which contradicts D-08's mathematical-integer specification semantics.

**Trigger.** Evaluate the following specification predicate through `L0Env::check_predicate` with an exact `n = 10000000000000`.

```taut
n * n * n == n * n * n * 2
```

Both products saturate to `i128::MAX`. The singleton-interval equality rule consequently proves equality between distinct mathematical integers.

**Fix.** Use checked arithmetic and propagate an unbounded endpoint or `Unknown` on representation overflow. Exact congruences must also lose precision when their representation overflows.

### P0-03 — Dependent kernel accepts an unsound `Prop` large-elimination criterion

**Sources**

- `crates/taut-prove/src/dep_kernel.rs:495-506`
- `crates/taut-prove/src/dep_kernel.rs:1452-1459,1481-1482`
- `crates/taut-prove/src/dep_kernel.rs:1586-1597`
- `crates/taut-prove/src/dep_kernel.rs:870-875`

**Root cause.** A non-proof constructor field qualifies for subsingleton elimination whenever an index syntactically contains its free variable. Syntactic occurrence establishes no injectivity or recoverability.

**Trigger.** Consider this kernel-level inductive family, in mathematical notation.

```text
P  : Nat → Prop
mk : (n : Nat) → P ((λ _ : Nat, 0) n)
```

The index contains `n` syntactically but reduces to zero for every argument. Consequently `P 0` has constructors carrying distinguishable natural numbers. The current check nevertheless permits elimination into a computational universe, conflicting with the kernel's proof-irrelevance rule.

**Fix.** Require constructor data to correspond directly to distinct, normalized return indices under a formally justified singleton-elimination criterion. Reject other non-proof fields conservatively.

### P0-04 — Narrow unsigned bitwise complement has incorrect L0 and SMT semantics

**Sources**

- `crates/taut-prove/src/l0/eval.rs:335-346`
- `crates/taut-prove/src/smt/bv.rs:135-150,577-582,629-632`
- `crates/taut-mir/src/lower/exprs.rs:326-340,371-375`
- `crates/taut-codegen/src/jit/mir_codegen/emit_insts.rs:386-396`

**Root cause.** L0 models complement as `-x-1`. The BV encoder applies a 64-bit `bvnot` without restoring the operand's narrow unsigned width. Runtime lowering explicitly restores that width.

**Trigger**

```taut
((~(0 as UInt8)) as Int) < 0
```

The abstract arithmetic gives `-1`. The BV representation likewise has all 64 bits set. The runtime `UInt8` result is `255`, making the predicate false.

**Fix.** Preserve operand width and signedness throughout L0 and BV encoding. Normalize complement using the same truncation and extension rules as MIR.

### P0-05 — Kova omits checked shift-count traps

**Sources**

- `crates/taut-kova/src/lower_ops.rs:395-434`
- `crates/taut-kova/src/translation_validation.rs:282-317`
- `crates/taut-mir/src/eval_builtins.rs:1937-1954`
- `crates/taut-llvm/src/llvm_aot/mir_codegen/emit_insts.rs:880-901`
- `crates/taut-codegen/src/jit/mir_codegen/emit_insts.rs:585-634`

**Root cause.** Kova emits direct `shl`, `ashr`, and `lshr` operations without checking the shift count. Its translation validator independently omits the corresponding trap condition.

**Trigger**

```taut
pub fn shift(x UInt8, k Int) UInt8 {
    x << k
}
```

With checked overflow enabled and a dynamic `k = 8`, MIR, LLVM, and Cranelift enforce the eight-bit limit. Kova emits a 64-bit shift followed by truncation, yielding zero for `x = 1`.

**Fix.** Emit `unsigned(k) >= operand_width` guards whenever the shift lacks a valid proof. Accumulate the same condition in Kova's symbolic MIR trap model.

### P0-06 — Kova and lowered MIR implement unsigned saturation as signed `i64`

**Sources**

- `crates/taut-lower/src/lower_interfaces/exprs_builtins_ops.rs:1132-1140`
- `crates/taut-kova/src/calls.rs:2141-2144`
- `crates/taut-kova/src/calls_method.rs:698-702`
- `crates/taut-kova/src/kir_bridge.rs:1321-1358`
- `crates/taut-mir/src/eval_builtins.rs:1021-1031`

**Root cause.** Width-polymorphic saturation methods lower to generic calls. Kova implements those calls through signed 64-bit saturation helpers. The MIR free-function builtin evaluator also uses signed Rust `i64` saturation.

**Trigger**

```taut
pub fn sub(x UInt64, y UInt64) UInt64 {
    x.saturating_sub(y)
}
```

For `(0, 1)`, signed saturation produces `-1`, whose unsigned representation is `18446744073709551615`. The required result is zero.

Cranelift explicitly handles unsigned underflow at `crates/taut-codegen/src/jit/mir_codegen/emit_cabi.rs:452-465`. LLVM selects `usub` at `crates/taut-llvm/src/llvm_aot/mir_codegen/emit_cabi.rs:1142-1152`.

**Fix.** Represent saturation as typed MIR arithmetic, and implement signed and unsigned saturation independently at every width.

### P0-07 — LLVM translation validation excludes potentially incorrect traps

**Sources**

- `crates/taut-llvm/src/translation_validation/llvm_eval.rs:437-445,885-919`
- `crates/taut-llvm/src/translation_validation/mod.rs:794-796,845-865`
- `crates/taut-llvm/src/translation_validation/mir_eval.rs:238-251`

**Root cause.** Recognized LLVM trap branches become assumptions describing the surviving path. The symbolic MIR arithmetic produces return-value expressions without equivalent trap outcomes. An expression-equality shortcut additionally ignores accumulated trap assumptions.

**Trigger.** Compare MIR for `identity(x) = x` against LLVM IR implementing:

```text
if x == 0:
    overflow_trap()
else:
    return x
```

The LLVM evaluator follows the returning branch and records a non-trapping assumption. Both return expressions are identical, allowing `ProvedEquivalent` despite the observable discrepancy at zero.

**Fix.** Represent both executions as `(trap_condition, return_value)`. Prove equivalence of trap conditions before comparing values over the common returning domain.

### P0-08 — A tactic block can erase its enclosing runtime function

**Sources**

- `crates/taut-syntax/src/parser/stmts.rs:103-113`
- `crates/taut-verify/src/checker/fn_check.rs:13-20`
- `crates/taut-verify/src/checker/layer3.rs:41-50,111-114`
- `crates/taut-verify/src/checker/mod.rs:713-717`
- `crates/taut-lower/src/lower_interfaces/mod.rs:876-900`
- `crates/taut-lower/src/lower_interfaces/stmts.rs:345-347`

**Root cause.** The presence of **any** top-level tactic block classifies the entire enclosing function as a proof function, skips normal function checking, and adds its name to the runtime erasure plan.

The separate ghost inference implementation correctly requires an exclusively tactic-based body at `crates/taut-verify/src/checker/purity_ghost.rs:624-630`.

**Trigger**

```taut
import std.proof

pub fn emit() {
    proof { trivial }
    println("observable")
}
```

The tactic bridge defaults a function without a return type or postconditions to `True` at `crates/taut-prove/src/tactic_bridge.rs:658-665`. The erasure path then excludes `emit` and removes direct statement calls to it.

**Fix.** Use one authoritative ghost-function classification. Preserve ordinary function checking and erase individual tactic statements in mixed bodies.

## 3. P1 — High correctness, concurrency and performance findings

| ID | Finding and source evidence | Concrete trigger | Recommended fix |
|---|---|---|---|
| **P1-01** | **MIR loses `Float32` rounding.** `crates/taut-mir/src/eval.rs:17-20,854-890` and `crates/taut-mir/src/eval_builtins.rs:2038-2041` evaluate floating arithmetic in `f64`. Cranelift uses `F32` at `crates/taut-codegen/src/jit/mir_codegen/emit_insts.rs:523-532`. | A `Float32` function computing `(x + y) - x` with `x = 16777216` and `y = 1` produces 1 in MIR and 0 under binary32 arithmetic. | Round every binary32 arithmetic result before subsequent operations. |
| **P1-02** | **Opaque predicates are unfolded by L0.** `crates/taut-prove/src/l0/mod.rs:544-593` returns declarations without opacity filtering. `crates/taut-prove/src/l0/eval.rs:990-1019,1125-1133` substitutes their bodies. | An unrevealed `@verify.opaque` pure Boolean helper with body `x >= 0` can be unfolded when checking a caller whose environment already establishes `x >= 0`. | Centralize body visibility checks and apply them to predicate unfolding, bitmask inference and CTFE. |
| **P1-03** | **Separation logic discards branch state.** `crates/taut-prove/src/sep_logic.rs:778-791,820-851` clones both states but merges only `verified_steps`. | Opening an invariant in one branch leaves no corresponding entry in the state examined at function exit. A prophecy resolved in both branches remains unresolved in the parent state. | Implement explicit resource-state joins and require compatible ownership, masks and prophecy states across reachable exits. |
| **P1-04** | **Fractional ghost cells have no allocation identity.** `crates/taut-prove/src/sep_logic.rs:341-344,384-405,410-439` stores only fraction and value. | Allocate two independent cells initialized to zero, split each, then join one half from each. The checker accepts a full fraction because the values agree. | Preserve a fresh allocation identity through splitting and require identical identities when joining. |
| **P1-05** | **Incremental checks can cache a report under the wrong source revision.** `crates/taut-verify/src/db.rs:430-440,444-460,475-493`. | Thread A captures source hash A. Thread B calls `set_file` with revision B. Thread A subsequently parses B and stores B's report under hash A. Restoring A retrieves the incorrect report. | Snapshot the hash and source atomically, then parse and verify that immutable snapshot. |
| **P1-06** | **Scheduler fairness counts completions instead of dispatches.** `crates/taut-rt-src/c/taut_sync.c:1306,1327-1328,1432-1437` and `packages/taut-rt/sync/mn_worker_core.taut:209-216`, `packages/taut-rt/sync/mn_sched_core.taut:734-735,758-767`. | A worker repeatedly polls locally requeued yielding futures that return `Pending`. Its completion counter never advances, so the required once-per-16-dispatch global probe can be skipped indefinitely. | Maintain a separate per-processor dispatch counter incremented on every poll. |
| **P1-07** | **Blocking pool can strand queued work behind one blocked worker.** `crates/taut-rt-src/c/taut_sync.c:962-968,984-992` and `packages/taut-rt/sync/blocking_pool_core.taut:65-78,121-138`. | With one idle worker, submit two requests before it reacquires the mutex. Both submissions observe one idle worker and skip spawning. If the first request waits for the second, progress stops despite unused thread capacity. | Compare queued demand against available workers, accounting for outstanding wakeups and workers starting. |
| **P1-08** | **Failed worker or poller creation causes permanent loss of progress.** `crates/taut-rt-src/c/taut_sync.c:1161-1163,1210-1213,1507-1510` and `packages/taut-rt/sync/mn_worker_core.taut:301-307,480-493`, `packages/taut-rt/sync/poller_core.taut:193-201`. | A failed worker creation leaves startup waiting for the originally requested worker count. Failed poller creation still sets `g_poller_started`, preventing retries while timers remain queued. | Publish startup state only after successful creation. Propagate failure or establish a functioning reduced configuration. |
| **P1-09** | **Perceus planning performs quadratic CFG lookup.** `crates/taut-mir/src/perceus.rs:329-385,516-538`. | A chain of B basic blocks performs a linear `f.blocks.iter().find()` for almost every successor, yielding Θ(B²) comparisons before further fixed-point iterations. | Build a block-ID index once and share it across ownership analyses. |

## 4. P2 — Medium edge cases and architectural debt

### P2-01 — Kernel certification counts can overstate primary coverage

`crates/taut-prove/src/proof_kernel.rs:630-681,699-710`

`certified_l0_obligations` is assigned the number of accepted witnesses before the implementation computes one-to-one primary obligation matching.

With two recorded obligations and two witnesses belonging exclusively to the first obligation, the bundle reports two certified and zero uncertified obligations, alongside one unmatched primary obligation.

**Fix.** Derive primary certification statistics from matched obligations. Report auxiliary witnesses separately.

### P2-02 — Layer-3 kernel export records string substitution as theorem evidence

`crates/taut-verify/src/checker/layer3.rs:120-138`  
`crates/taut-prove/src/proof_kernel.rs:465-478`  
`crates/taut-prove/src/tactic.rs:1861-1872`

Online tactic completion correctly checks the proof term through the dependent kernel. The exported generic kernel witness subsequently checks whether a textual replacement of `"goal"` matches the expected string.

Consequently, replaying that witness does not independently establish the theorem.

**Fix.** Export the theorem's dependent-kernel proof term and environment references, or classify this record as metadata excluded from independent certification counts.

### P2-03 — Lowering independently repeats method resolution

`crates/taut-lower/src/lower_interfaces/types_resolve.rs:34-79,542-585`  
`crates/taut-verify/src/checker/exprs_overflow_hir.rs:514-548`

When the verified symbol is unavailable, lowering independently resolves concrete methods, scores overloads and ultimately chooses `list.first()` when scoring produces no winner.

This violates D-05's single semantic authority and makes fallback resolution dependent on declaration order.

**Fix.** Carry instantiated method identities through HIR. Reject unresolved verified calls and narrowly isolate synthetic-expression resolution.

### P2-04 — LLVM translation validation rescans the module per function

`crates/taut-llvm/src/translation_validation/mod.rs:589-599,962-975`

The validator parses the module once, then scans all LLVM source lines again for each function's linkage classification.

For N similarly sized functions, this adds Θ(N²) textual work independently of solver cost.

**Fix.** Store linkage in `TvLlvmFn` during the initial module parse.

### P2-05 — Channel selection has quadratic registration and inconsistent limits

`crates/taut-rt-src/c/taut_sync.c:573-587,596-610`  
`packages/taut-rt/sync/chan_core.taut:529-554,561-589`

Both implementations deduplicate channels through a nested linear search. Selecting 65,536 distinct, initially empty channels performs up to **2,147,450,880** identity comparisons before waiting.

The Pure-Taut implementation additionally returns the all-closed status for `n > 65536`, while C11 has no equivalent limit.

**Fix.** Use linear-time identity deduplication for large sets, establish the deadline before registration, and standardize limit handling.

## 5. Top-3 Highest-ROI Hardening Actions

1. **Make mathematical proof discharge fail closed.** Correct congruence and intermediate-overflow handling, preserve narrow scalar semantics, enforce opacity consistently, and tighten dependent elimination. Add negative regression cases for P0-01 through P0-04.

2. **Centralize typed arithmetic and observable outcomes in MIR.** Represent saturation, shift widths, floating precision and trap conditions explicitly. Require all execution backends and translation validators to consume those semantics.

3. **Establish deterministic scheduler and cache interleaving tests.** Cover repeated pending polls, rapid blocking submissions, failed thread creation, and concurrent source updates. Apply identical scenarios to both runtime implementations.

---

**Review limitations:** These are static findings against the inspected revision. I did not establish exhaustive coverage of the entire verifier, ABI surface, Wasm pipeline, linear typestate analysis, or reference-counting implementation. The repository remained unchanged, and no competing build or test workloads were started.