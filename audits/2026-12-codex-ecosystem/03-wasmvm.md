# 1. Executive Verdict

**Recommendation — hold release for correctness fixes.**

- **The execution backends are not semantically equivalent.** Valid modules can produce different results depending on whether they execute through the stack interpreter, register interpreter, ARM64 JIT or AMD64 JIT.
- **Native instantiation needs immediate attention.** Start functions, extended constant expressions, table initializers and multi-memory operations have demonstrable correctness defects.
- **WASI has observable data-integrity and lifecycle problems.** Descriptor renumbering, partial writes, synchronization, asynchronous completion and resource accounting require fixes.
- **The reported spec-test pass rate overstates conformance.** The test runner accepts unrelated errors as successful negative assertions.
- **Review basis:** clean working tree at `6d78521b0361f9fd151973762418dbc7bb5def26`. Strictly read-only source inspection. No builds, tests, compilers or `taut` executions. Trigger cases below are derived statically. This review covers functional correctness and resource management, excluding vulnerability discovery and adversarial safety-check bypass analysis.

**20 source-verified findings — 4 P0, 12 P1, 4 P2.**

---

# 2. P0 — Critical Correctness / Integrity Findings

## P0-01 — Native instantiation silently skips the Wasm start function

**Source:** `engine/nativeexec/nativeexec.taut:162-173`, `engine/execute/interp_init.taut:338-345`, `vm/vm.taut:161-165`, `wasi/preview1/runner.taut:251-253`, `wasi/preview1/runner.taut:572-583`

**Root cause:** `NativeInstance.instantiate_with_tier` returns immediately after initialization without invoking `vm.raw.start_func`. The ordinary interpreter invokes it correctly. The Preview 1 interpreter also skips the core start function and invokes `_start` directly, whereas the native WASI runner executes both.

**Minimal trigger:** A mutable global initialized to `0`, a module start function setting it to `42`, and an exported getter. Standalone native execution observes `0`. The ordinary interpreter observes `42`.

**Recommended fix:** Introduce one shared instantiation sequence that executes the core start function exactly once after initialization and host linking. Propagate start traps and release partially constructed native instances.

## P0-02 — Native constant-expression evaluation silently produces incorrect values

**Source:** `engine/nativeexec/nativeexec.taut:93-112`, `engine/nativeexec/nativeexec.taut:247-316`, `core/validate/validator.taut:667-696`, `engine/execute/interp_init.taut:390-406`, `wasi/preview1/runner.taut:255-272`, `wasi/preview23/runner.taut:62-79`

**Root cause:** The validator accepts extended integer constant expressions. The standalone native evaluator implements neither integer arithmetic nor `global.get`. Unhandled instructions are silently ignored, and the last stack value becomes the result. Active data segments are also processed before globals are initialized. Both WASI native evaluators similarly omit arithmetic.

**Minimal trigger:** A Core 3 global initialized with `i32.const 2`, `i32.const 3`, `i32.add`. Its getter returns `3` through the native evaluator instead of `5`.

**Recommended fix:** Share a fallible constant-expression evaluator across all instantiation paths. Initialize globals before evaluating dependent segment offsets. Return `NativeUnavailable` for unsupported expressions.

## P0-03 — Native multi-memory instructions operate on memory zero

**Source:** `core/decode/expr_decode.taut:513-523`, `core/validate/validator_body.taut:563-571`, `compiler/codegen/arm64_jit_ops.taut:581-626`, `compiler/codegen/amd64_jit.taut:615-633`, `engine/nativeexec/nativeexec.taut:60-70`

**Root cause:** The decoder preserves memory indices and the validator checks them. Native `memory.size` and `memory.grow` ignore those indices and use the single memory-zero context. ARM64 bulk-memory operations likewise use memory-zero helpers. The standalone compiler lacks the multi-memory rejection already present in the WASI and Kova compilers.

**Minimal trigger:** Define two memories containing one and three pages respectively. Export a function returning `memory.size 1`. Both hand-written native backends emit a query for memory zero, yielding `1` instead of `3`.

**Recommended fix:** Immediately reject standalone native compilation of multi-memory modules until indexed memory contexts are implemented. Apply this eligibility check consistently to scalar, bulk, SIMD and atomic operations.

## P0-04 — SIMD values lose their upper 64 bits across interpreter execution paths

**Source:** `engine/execute/interp.taut:1193-1234`, `engine/execute/interp.taut:1071-1083`, `engine/execute/reg_lower.taut:748-782`, `engine/execute/reg_interp.taut:627-672`, `engine/execute/reg_interp.taut:869-885`

**Root cause:** Three independent paths mishandle the two-word representation of `v128`.

- Indirect and reference calls copy only low-word arguments into callee locals.
- Register-interpreter struct construction writes zero into upper field words. Struct and array getters/setters transfer only low words.
- Register-interpreter returns calculate `rhi` but omit the write to the caller's high register.

**Minimal trigger:** Pass a vector with distinct nonzero halves through an indirect identity function. Alternatively, pass it through a single-field `v128` struct using the register interpreter. The returned vector loses its original upper half.

**Recommended fix:** Centralize typed value movement for arguments, locals, results and GC fields. Until implemented, mark affected register-lowered functions unsupported and route them through verified full-width paths.

---

# 3. P1 — High Spec-Compliance / WASI / Resource Findings

## P1-01 — Fused interpreter branch discards structured-control semantics

**Source:** `engine/execute/interp.taut:277-290`, `engine/execute/interp.taut:782-800`, `core/validate/validator_body.taut:423-431`

**Root cause:** The seven-instruction increment/compare/branch fusion jumps directly to the target PC without applying `branch_arity` or `branch_keep_height`. It also does not require a loop target.

**Minimal trigger:** Inside a result-producing block, leave `11` and `42` on the operand stack, followed by the recognized increment-and-compare sequence with a taken `br_if` targeting that block. The unfused branch preserves `42` and discards `11`. The fused path leaves both values.

**Fix:** Restrict fusion to targets whose stack transformation is provably unnecessary, or reuse the general branch-transfer implementation.

## P1-02 — Exception handlers survive their lexical scope

**Source:** `engine/execute/interp.taut:819-833`, `engine/execute/interp.taut:865-895`, `engine/execute/interp.taut:234-257`

**Root cause:** `try_table` pushes a handler, but ordinary `end` and frame return do not remove it. Throw processing checks the protected PC range only when the handler belongs to the current frame.

**Minimal trigger:** Complete a `try_table` normally, then call a separate function that throws the formerly protected tag. The stale caller handler can incorrectly catch the later exception.

**Fix:** Track handler-stack depth per control block and call frame. Restore it on normal exits, branches, returns, tail calls and exception unwinding.

## P1-03 — AMD64 trapping float conversions omit Wasm conversion traps

**Source:** `compiler/codegen/amd64_jit.taut:549-554`, `compiler/codegen/amd64_enc.taut:430-436`, `engine/numeric/numeric.taut:397-406`, `engine/numeric/numeric.taut:419-428`

**Root cause:** AMD64 emits `CVTTSS2SI` or `CVTTSD2SI` and immediately pushes the result. It never distinguishes NaN, overflow and the valid signed minimum.

**Minimal trigger:** `f64.const nan` followed by `i32.trunc_f64_s`. The emitted conversion lacks the required `InvalidConversionToInteger` trap. An input of `2147483648.0` similarly lacks the required overflow trap.

**Fix:** Emit explicit unordered and range checks with distinct trap codes, or reuse the existing trapping conversion helper.

## P1-04 — Native tables omit declared initialization expressions

**Source:** `core/decode/decoder.taut:541-553`, `core/validate/validator.taut:320-340`, `engine/execute/interp_init.taut:163-173`, `engine/nativeexec/nativeexec.taut:115-160`, `platform/native/ctx_ops.taut:271-285`

**Root cause:** Native table initialization allocates empty entries and applies active element segments. It never evaluates `TableDecl.init_expr`. The interpreter explicitly evaluates and propagates that initializer.

**Minimal trigger:** A one-element function-reference table initialized with `ref.func $f`, without an active element segment. An indirect call to index zero should call `$f`, but native execution sees an uninitialized entry.

**Fix:** Populate every initial table slot from the evaluated declaration initializer before applying element segments.

## P1-05 — Fuel accounting varies with optimization choices

**Source:** `engine/execute/interp.taut:261-265`, `engine/execute/interp.taut:308-320`, `compiler/codegen/arm64_jit.taut:277-278`, `compiler/codegen/arm64_jit.taut:771-775`, `compiler/codegen/arm64_jit_ext.taut:1158-1195`, `vm/vm.taut:119-121`

**Root cause:** Interpreter fuel is charged per dispatch, while fused instruction sequences advance multiple instructions. ARM64 charges function entry and loop headers, but inlined calls lack the corresponding callee-entry charge.

**Minimal trigger:** Compare fuel consumed by a finite arithmetic expression containing a fused constant addition with its equivalent unfused form. Similarly, compare equivalent ARM64 calls with and without leaf inlining.

**Fix:** Define a documented fuel-cost model over logical Wasm operations. Preserve accumulated costs during fusion and inlining, with differential accounting tests across execution tiers.

## P1-06 — Atomic wait returns immediately without implementing the requested wait

**Source:** `engine/memory/memory.taut:416-440`, `engine/execute/reg_lower.taut:809-815`, `engine/execute/reg_interp.taut:693-699`, `compiler/codegen/arm64_jit_ops.taut:1057-1070`

**Root cause:** The register interpreter and ARM64 emitter discard the timeout operand and implement `wait32` as a comparison returning either mismatch or timeout. The general memory implementation also immediately reports timeout for shared memory without a shared-memory handle.

**Minimal trigger:** On shared memory containing zero, call `memory.atomic.wait32` with expected value zero and a positive timeout. The affected paths immediately return timeout.

**Fix:** Route waits through the shared-memory wait implementation, preserving timeout and notification semantics. Use the comparison-only shortcut exclusively where its result is valid.

## P1-07 — Preview 1 `fd_renumber` breaks descriptor identity and cleanup

**Source:** `wasi/preview1/preview1.taut:119-128`, `wasi/preview1/preview1.taut:335-356`, `wasi/preview1/preview1.taut:400-420`, `wasi/preview1/preview1.taut:503-516`

**Root cause:** Renumbering moves the descriptor record, but subsequent I/O still identifies stdin, stdout and stderr by their numeric slots. Process cleanup starts at slot three.

**Minimal trigger:** Open a writable regular file, renumber its descriptor onto stdout, then write to descriptor one. The runtime sends the bytes to stdout instead of the file. The moved host descriptor also escapes ordinary process cleanup.

**Fix:** Store an explicit backing kind in `FdEntry`, dispatch by that kind and close every owned host descriptor regardless of guest slot.

## P1-08 — Preview 1 timestamp updates lose file identity after rename

**Source:** `wasi/preview1/preview1.taut:623-629`, `wasi/preview1/preview1.taut:819-840`, `wasi/preview1/preview1.taut:979-982`

**Root cause:** `fd_filestat_set_times` uses the original parent directory and leaf name through `utimensat`, even though the file is already open.

**Minimal trigger:** Open `a`, rename it to `b`, then set timestamps through the original open descriptor. The operation looks up the obsolete name and fails.

**Fix:** Implement descriptor-based timestamp updates through `futimens` or an equivalent host API. Remove the additional retained parent descriptor where possible.

## P1-09 — WASI synchronization operations report success without syncing

**Source:** `wasi/preview1/preview1.taut:678-683`, `wasi/preview23/fs.taut:491-495`

**Root cause:** Preview 1 `fd_sync` and `fd_datasync` return success after descriptor validation. Preview 2/3 `descriptor.sync` and `descriptor.sync-data` similarly return a successful unit result without performing host synchronization.

**Minimal trigger:** Write a regular file and request synchronization. The guest receives success without any synchronization operation reaching the host filesystem.

**Fix:** Invoke the appropriate host synchronization primitive and translate failures. Return an unsupported-operation error on platforms lacking the requested guarantee.

## P1-10 — Preview 2 output streams acknowledge incomplete writes

**Source:** `wasi/preview23/runner_runtime.taut:683-699`, `wasi/preview23/runner_runtime.taut:707-726`, `wasi/preview23/runner_runtime.taut:858-877`

**Root cause:** File writes accept any successful byte count as completion. TCP writes return success after exhausting their retry loop even when bytes remain. Splice reports the input length while ignoring short destination writes.

**Minimal trigger:** A guest performs a blocking write of 1,024 bytes while the host accepts only 512 bytes. The file-stream implementation returns success after advancing the offset by 512.

**Fix:** Implement shared write-completion logic that handles partial progress, backpressure and errors. Report actual transferred counts for splice.

## P1-11 — Preview 3 future cancellation leaves pending operations active

**Source:** `wasi/preview23/runner_dispatch.taut:666-700`, `wasi/preview23/runner_runtime.taut:615-635`

**Root cause:** Future cancellation returns `CM_STATUS_CANCELLED` without clearing the pending-read state. Future resolution subsequently observes that pending operation and issues a completion event.

**Minimal trigger:** Create a future, begin a pending read, cancel it successfully, then resolve the future. The canceled operation still receives completion processing.

**Fix:** Model cancellation as a state transition. Clear pending operation state, synchronize queued events and ensure each operation has exactly one terminal outcome.

## P1-12 — Preview 3 CLI execution can report success before task completion

**Source:** `wasi/preview23/runner.taut:249-283`, `wasi/preview23/runner.taut:527-571`

**Root cause:** Both native and interpreted CLI runners abandon a pending wait after ten one-millisecond retries. If the task has neither returned nor exited, the resulting exit code defaults to zero.

**Minimal trigger:** An asynchronous CLI component waits for an operation completing after approximately 50 milliseconds and intends to return failure afterward. With no earlier event, the runner leaves its dispatch loop and reports success prematurely.

**Fix:** Continue scheduling until task completion, explicit cancellation or a configured deadline. Report incomplete execution as an error.

---

# 4. P2 — Medium Edge Cases & Architectural Debt

## P2-01 — GC subtype traversal has inconsistent depth limits

**Source:** `core/validate/types.taut:157-178`, `engine/execute/interp_ops.taut:1114-1131`, `engine/execute/interp_ops.taut:1158-1163`

**Root cause:** The validator checks the next supertype during each of 64 iterations. The runtime checks the current type during each iteration. Their effective supported ancestry depths differ by one.

**Minimal trigger:** A chain of 65 distinct struct types with 64 declared inheritance edges. A reference to the deepest type tested against the root produces a false runtime result despite the validator recognizing the subtype relationship.

**Fix:** Share the subtype implementation or precompute ancestry information during validation.

## P2-02 — Preview 3 stdin leaks two logical handles per stream creation

**Source:** `wasi/preview23/runner_runtime.taut:276-288`, `wasi/preview23/runner_runtime.taut:566-612`, `wasi/preview23/runner_dispatch.taut:763-774`

**Root cause:** `read-via-stream` allocates both endpoints of a stream and a future, then returns only their readable handles. The internal writable handles remain counted as live.

**Minimal trigger:** Obtain stdin through `read-via-stream`, consume it and drop both returned handles. The runtime retains two additional live handles after each cycle.

**Fix:** Allocate single-ended resources for host-produced streams and futures, or explicitly release internal endpoints after closure and resolution.

## P2-03 — Buffered stream reads perform quadratic copying

**Source:** `wasi/preview23/runner_dispatch.taut:486-492`, `wasi/preview23/abi_helpers.taut:58-67`

**Root cause:** Every partial read replaces the buffer with a newly allocated copy of its unread suffix.

**Minimal trigger:** Consume a buffered 1 MiB stdin stream in 1 KiB reads. The implementation copies approximately 511.5 MiB of remaining-buffer data over the complete read sequence.

**Fix:** Maintain a read cursor and compact periodically. The existing `AsyncByteStream` implementation in `component/component.taut:364-380` demonstrates the relevant cursor approach.

## P2-04 — Spec-test runner accepts unrelated failures as passing assertions

**Source:** `cmd/wasmvm/spectest.taut:854-862`, `cmd/wasmvm/spectest.taut:886-891`, `cmd/wasmvm/spectest.taut:922-925`, `cmd/wasmvm/spectest.taut:948-956`

**Root cause:** The runner accepts any error for trap, exhaustion and exception assertions. It also collapses decoding and validation failures into a single unsuccessful-compilation result, and similarly conflates linking and instantiation failures.

**Minimal trigger:** An `assert_exception` invocation referring to a nonexistent export produces a link error. The runner increments its passed counter.

**Fix:** Match assertion categories against `ErrorKind`, `TrapCode` and the expected failure phase. Include regression cases that deliberately produce the wrong error category.

---

# 5. Top-3 Highest-ROI Engineering Improvements

| Rank | Improvement | Expected impact |
|---|---|---|
| **1** | **Centralize instantiation and backend eligibility.** Share constant evaluation, global initialization, table initialization, segment application and start invocation. Reject unsupported native configurations before execution. | Resolves P0-01 through P0-03 and P1-04. Establishes predictable interpreter fallback. |
| **2** | **Build a strict differential conformance suite.** First correct the assertion matcher, then compare stack interpreter, register interpreter, ARM64, AMD64 and Kova execution for identical modules, including observable state, traps and fuel costs. | Detects backend-specific semantic regressions currently obscured by the test harness. |
| **3** | **Unify WASI resource and asynchronous state management.** Introduce descriptor backing kinds, common write-completion routines, owned endpoint lifetimes and explicit pending/completed/canceled states. | Addresses data loss, descriptor cleanup, premature completion and handle leakage across WASI versions. |

**Bottom line:** The strongest evidence against release readiness is the presence of reproducible, ordinary valid-module cases that yield different observable results across backends. The existing formal-verification and test-suite claims do not establish semantic equivalence between those implementations.