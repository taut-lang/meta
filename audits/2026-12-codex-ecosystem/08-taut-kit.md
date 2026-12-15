# `taut-kit` — Source-Verified Engineering Review

**Reviewed commit:** `3b6bcd7ee007671fafa01ce2fe7fb4e50c5da166`  
**Scope:** All nine packages, verification tools, Lean sources, unit-test sources, and CI configuration.

Strictly read-only static inspection. No `taut`, compiler, build, test, or proof execution. All triggers below are derived from source control flow. SHA-256 digests were not recomputed.

## 1. Executive Verdict

- **Recommendation — Block production adoption of the coroutine frame generator** until the three critical correctness findings are resolved.
- **Verification integrity is overstated.** The repository contains 38 pin entries and 40 metatheory declarations, but the verification pipeline does not enforce complete, unique proof coverage.
- **The arithmetic kernels are better specified than their callers.** Several callers silently truncate, substitute, or discard values outside the kernels’ supported domains.
- **Cancellation correctness cannot be established.** `coro_kit` implements effect analysis, liveness, frame packing, and descriptors, but contains no cancellation, destruction, or cleanup implementation to review.
- The shared tooling has concrete false-positive test results, incorrect Unicode position handling, and JIT state-machine inconsistencies.

---

## 2. P0 — Critical Correctness / Verification-Integrity Findings

### P0-01 — Suspend states ≥60 silently destroy frame liveness and GC maps

**Source:** `coro_kit/liveness.taut:163-169,218-234`, `coro_kit/packer.taut:335-351`, `coro_kit/kernels.taut:159-165`

**Root Cause**

The liveness representation supports only 60 states. Unsupported state IDs are silently ignored, and any maximum state ID ≥60 makes `suspend_state_count` zero. Meanwhile, the frame-header kernel accepts state IDs through 65535.

**Minimal Trigger**

A coroutine with a suspension at state 60 and a value used after resumption.

- The value receives a zero mask and becomes stack-only.
- If earlier suspension states also exist, their GC maps disappear because the state count becomes zero.

**Recommended Fix**

Reject unsupported state IDs before dataflow begins, returning `Result[LivenessResult, Text]`. Alternatively, introduce scalable bitsets. Enforce the same state domain throughout liveness, packing, descriptors, and validation.

### P0-02 — Frame packer allocates eight bytes for arbitrarily large values

**Source:** `coro_kit/liveness.taut:27-35`, `coro_kit/packer.taut:139,162,235,287-292,321-329`

**Root Cause**

`CoroVal.new` accepts every positive size. The packer substitutes eight bytes when the size exceeds 1,000,000, then materializes `PackedSlot` with the original size.

**Minimal Trigger**

One spilled non-pointer value of 1,048,576 bytes, alignment 8, header 16.

| Property | Result |
|---|---:|
| Allocated bucket | 8 bytes |
| Reported frame size | 24 bytes |
| Reported slot end | 1,048,592 bytes |

The returned descriptor is internally inconsistent. `verify_invariants()` would reject it, but packing returns it without validation.

**Recommended Fix**

Reject unsupported sizes explicitly or support them with checked arithmetic. Use one validated size throughout allocation and materialization. Return an error whenever the cursor cannot advance.

### P0-03 — Liveness iteration cap silently produces an incomplete fixed point

**Source:** `coro_kit/liveness.taut:192-216,218-234`

**Root Cause**

For CFGs containing at least 100,000 segments, backward propagation is capped at 100,002 iterations. Segments are visited in ascending order, and exhaustion of the iteration budget is indistinguishable from convergence.

**Minimal Trigger**

A forward chain of 100,004 segments, with a value defined in segment 0, used in segment 100003, and a suspension at segment 0.

Propagation advances one predecessor per pass. After 100,002 passes, segment 0 still lacks the required `live_out` bit.

**Recommended Fix**

Use a predecessor worklist seeded by uses. Require convergence before returning a usable result. If a resource limit is necessary, return an explicit analysis error.

### P0-04 — Lean axiom audit can certify incomplete or malformed evidence

**Source:** `verifykit/lean4_audit.taut:163-179,418-456`, `proofs/lean4/TautKitMetatheory.lean:352-391`

**Root Cause**

The auditor counts matching stdout lines without tracking theorem identities. Its closing-bracket check is ineffective because splitting a nonempty string without `]` still produces a list containing that string.

**Minimal Trigger**

- Replace one `#print axioms` directive with a duplicate of another. The count remains 40 despite one missing audit.
- Pass the following output to `audit_lean_axioms_output`:

```text
'T.bad' depends on axioms: [propext,
 sorryAx]
```

The first line is counted with an allowed axiom. The continuation is ignored.

**Recommended Fix**

Obtain structured axiom dependencies directly from Lean for an explicit declaration inventory. Require exact theorem identities, reject duplicates and missing declarations, and reject incomplete or unrecognized dependency records.

---

## 3. P1 — High Correctness / Edge-Case / Perf Findings

### Verification and proof integrity

| ID | Source | Defect and minimal trigger | Recommended fix |
|---|---|---|---|
| P1-01 | `verifykit/lean4_audit.taut:124-144,198-206` · `tools/verify_lean4/main.taut:10-15` | **Direct-proof coverage is unenforced.** The CLI requires three modules but no minimum obligation count. A successful export containing fewer than the advertised 58 obligations satisfies this wrapper. An unreadable manifest contributes zero. | Parse manifests as JSON, require the expected per-target obligation inventory, and fail on missing or malformed evidence. |
| P1-02 | `verifykit/pins.taut:109-129,154-159` | **Pin manifest verification ignores proof references, surplus entries, and duplicate keys.** Changing only a `proof_ref` passes verification. Removing a registered target leaves its manifest entry unchecked. | Require an exact registered-key set, unique keys, matching proof references, and canonical 64-character digests. |
| P1-03 | `verifykit/pins.taut:296-326` · `coro_kit/kernels.taut:16-22` | **SHA-256 input excludes verification attributes and declaration modifiers.** Removing `@verify.checkfree` or `pure` leaves the hashed token stream unchanged. Function lookup also selects the first matching unqualified name. | Hash the entire declaration, including attributes and modifiers. Resolve qualified symbols and reject ambiguous matches. |
| P1-04 | `verifykit/lean4_audit.taut:298-304,378-403` | **Two forbidden-token rules are unreachable.** `Lean.trustCompiler` and `Lean.ofReduceBool` are listed as forbidden, but the tokenizer excludes `.`, splitting both names. | Recognize qualified Lean identifiers or inspect parsed declarations through Lean. |
| P1-05 | `verifykit/lean4_audit.taut:37-49,110-119,147-159` | **`Lean4AuditConfig.root_dir` is ignored during execution.** A downstream caller running outside the configured project root resolves relative targets against the process working directory. | Resolve all project-relative paths against `root_dir` and launch tools with the intended working directory. |
| P1-06 | `verifykit/receipt.taut:85-91,127-139` · `tests/unit_test.taut:137-141` | **Markdown receipts omit trust boundaries and commit identity.** Adding `extern_ffi` makes `is_clean()` false while leaving the rendered Markdown unchanged. | Include commit SHA, cleanliness status, and every trust boundary in Markdown. |

**Important proof-scope distinction.** `proofs/lean4/TautKitMetatheory.lean:13-17,124-126,177-179,276-282` defines independent mathematical models. It does not import `TautSpecDefs`. For example, `coro_state_bit_pos` proves positivity of natural-number exponentiation, while `proofs/lean4/TautSpecDefs.lean:670-671` implements a fixed-width shift. Add explicit refinement theorems connecting these models to the exported definitions before treating them as production-function proofs.

### Coroutine correctness

| ID | Source | Defect and minimal trigger | Recommended fix |
|---|---|---|---|
| P1-07 | `coro_kit/liveness.taut:78-95,139-148,185-202` | **CFG identifiers are silently interpreted as list indices.** Segments with IDs 10 → 20, using successor/use ID 20, lose the edge and use when stored at indices 0 and 1. | Enforce dense IDs matching insertion indices or maintain an explicit ID-to-index map. Reject unresolved references. |
| P1-08 | `coro_kit/packer.taut:66-111` | **Layout verification misses essential invariants.** A scalar at offset zero with a 16-byte header and `ptrdata_bytes = 0` passes the current checks. Slot alignment and GC-map completeness are also unchecked. | Validate header exclusion, alignment, positive masks, spill coverage, and exact per-state GC maps. |
| P1-09 | `coro_kit/effects.taut:60-74,149-165` | **Invalid call-graph references default to non-suspending behavior.** An unresolved callback passed to a `StaticParam` callee falls through to propagation of zero. | Validate edge endpoints before solving. Return an error or conservatively classify unresolved effects as `MaySuspend`. |

### Runtime and shared tooling

| ID | Source | Defect and minimal trigger | Recommended fix |
|---|---|---|---|
| P1-10 | `kova_sdk/kir.taut:172-197` | **KIR stack allocation stops advancing above 1,000,000,000 bytes.** After 1,001 allocations of 1,000,000 bytes, two further aligned eight-byte slots receive the same offset. | Perform checked `off + size` and reject oversized frames before publishing a slot. |
| P1-11 | `kova_sdk/kbc_builder.taut:373-380,403-412,549-580` | **KBC encoding silently changes operands.** A callee index of 65536 becomes zero through `& 65535`. Invalid register and block references also map to zero. | Validate field widths and register/block mappings before serialization. Return encoding errors instead of substituting zero. |
| P1-12 | `kova_sdk/tiered_jit.taut:285-311` · `kova_sdk/kernels.taut:53-59` | **Empty compilation results become `Tier2Ready`.** Completing a queued compilation with `code_bytes = 0` updates the tier before validating artifact size. | Validate the artifact and current tier before committing the transition. Represent compilation failure explicitly. |
| P1-13 | `kova_sdk/tiered_jit.taut:219-235,315-331` · `kova_sdk/kernels.taut:49-53` | **Deoptimization can create an unqueued `Tier2Queued` function.** With thresholds `(1,1)` and remaining deopt budget, one call reaches Tier1. `record_deopt()` then promotes to tier 2 without enqueueing work. | Centralize transition side effects and prevent deoptimization events from triggering normal hotness promotion. |
| P1-14 | `lsp_kit/vfs.taut:97-149` · `diag/source_map.taut:133-140` · `diag/sarif.taut:58-65` · `lsp_kit/protocol.taut:41-68` | **LSP positions use UTF-8 byte columns despite no negotiated position encoding.** In `éxy`, default UTF-16 character 2 should address `y`, but the implementation addresses `x`. Diagnostics have the inverse error. | Implement shared encoding-aware position conversion, defaulting to UTF-16, and use it consistently for edits and diagnostics. |
| P1-15 | `fmt_lint/lint.taut:151-157,188-217` | **Auto-fixes lose file identity.** Findings from two files contribute edits to a single unqualified list. Applying the engine to one file can apply the other file’s edits. | Associate edits with `FileId` and apply per-file batches, or bind each engine to one file. |
| P1-16 | `testkit/doctest.taut:229-243,273-280,301-322` · `tools/doctest/main.taut:11-19` | **DocTests can pass without checking the intended source.** Unreadable input files generate warnings and disappear from the summary. Failed temporary writes are discarded. Any nonzero compiler exit satisfies `compile_fail`. | Propagate filesystem failures, require expected diagnostic failures, and reject an unexpectedly empty suite. |

---

## 4. P2 — Medium Edge Cases & Architectural Debt

| ID | Source | Finding and fix |
|---|---|---|
| P2-01 | `verifykit/receipt.taut:36-49,89-91` · `benchkit/report.taut:70-79` | A fresh zero-evidence receipt is clean, and reports accept receipts belonging to another project or commit. Track execution/completeness separately and validate receipt identity when attaching it. |
| P2-02 | `verifykit/lean4_audit.taut:285-295` | Missing Lake still produces `LAKE IDE/LSP CHECK PASS`. Return a distinct skipped status and make required workspace builds fail when unavailable. |
| P2-03 | `kova_sdk/kbc_builder.taut:278-297,437-448` · `kova_sdk/kir.taut:223-238,289-319` | Both builders allow emission after terminators. A jump followed by another instruction also breaks KBC reachability discovery, which examines only the final instruction. Reject emission into sealed blocks and validate CFGs before rendering. |
| P2-04 | `kova_sdk/kbc_builder.taut:665-684` | `kbc_validate_header` reads flags without validating them and ignores the declared module-name length. Reject unsupported flags and lengths exceeding the available envelope. |
| P2-05 | `kova_sdk/tiered_jit.taut:268-281` | FIFO removal copies the entire remaining queue on every pop, making a complete drain quadratic. The loop also drops entries beyond its hard cap. Use a head index or deque. |
| P2-06 | `lsp_kit/jsonrpc.taut:121-152` | Conflicting duplicate `Content-Length` headers are accepted using the last value. Reject duplicate length headers. |
| P2-07 | `lsp_kit/vfs.taut:106-125` | Oversized character positions clamp to the next line's beginning. For `"a\nb"`, `(0,99)` resolves to offset 2 instead of 1. Exclude line terminators from the line limit. |
| P2-08 | `fmt_lint/doc.taut:73-105,309-317` | A hardline **after** a group forces that preceding group to break because the fitting probe scans the remaining stack. Treat a hardline outside the candidate flat group as a successful line boundary. |
| P2-09 | `testkit/runner.taut:31-50,170-176` | The literal `"<EOF>"` sentinel makes `"a"` and `"a\n<EOF>"` compare as identical, producing a false exact-output pass. Compare line availability separately from line contents. |
| P2-10 | `benchkit/stats.taut:76-82,128` | Samples above `10¹²` microseconds are excluded from the sum but included in the divisor. A single such sample produces mean zero. Use checked accumulation or an overflow-safe mean. |
| P2-11 | `cli_kit/table.taut:151-172` | Progress above 10,000,000 completed units always displays 100%. `10,000,001 / 20,000,002` renders as complete. Use overflow-safe proportional arithmetic. |
| P2-12 | `cli_kit/parser.taut:300-304,495-514,531-540` | Help advertises a required `<COMMAND>`, but an empty argument list succeeds with `command = ""`. Enforce command selection unless help or version was requested. |
| P2-13 | `.github/actions/setup-taut-kova/action.yml:393-405,474-486,654-659` | The Kova cache key excludes `require-libkova`. A cache populated without the library can satisfy a later required-library invocation because the archive validation step is skipped. Validate restored artifacts or include the requirement in the key. |
| P2-14 | `tests/unit_test.taut:779-805` | The live JIT test silently skips **every** loader error, including ABI and missing-symbol regressions. Restrict skips to explicitly unsupported or unavailable environments and require successful loading on designated CI hosts. |

---

## 5. Top-3 Highest-ROI Engineering Improvements

### 1. Make verification evidence machine-checkable and complete

Unify the audit around a versioned evidence manifest containing qualified production symbols, canonical SHA-256 digests, proof references, expected obligation identities, theorem identities, and axiom dependencies.

Generate receipts from validated evidence. Preserve the existing D-53 separation of proof layers.

**Acceptance criterion:** Missing, duplicated, malformed, or mismatched evidence must cause verification failure.

### 2. Establish a validated coroutine MIR and frame-construction boundary

Introduce a fallible pipeline:

```text
CoroMirFn
    → validate_cfg()
    → compute_liveness()
    → pack_coro_frame()
    → validate_layout()
    → VerifiedFrameLayout
```

Use worklist-based liveness, checked size arithmetic, consistent state domains, and exact GC-map validation. Define cancellation edges and cleanup-only liveness requirements before claiming cancellation support.

**Acceptance criterion:** Every successful layout accounts for every live value at every suspension boundary, including cleanup paths where supported.

### 3. Add adversarial regression tests at abstraction boundaries

Prioritize these fixtures:

- Suspend states 59, 60, and 61, sparse CFG IDs, and oversized spills.
- Duplicate axiom reports, truncated axiom lists, missing obligations, and altered verification attributes.
- Empty JIT artifacts, invalid SSA references, post-terminator emission, and deoptimization during promotion.
- Unicode edits, conflicting frame headers, cross-file fixes, missing DocTest inputs, and exact-output EOF collisions.

**Final assessment:** The most consequential defects occur where verified arithmetic kernels meet unchecked orchestration code. Strengthening those boundaries delivers greater immediate correctness gains than increasing the theorem count.