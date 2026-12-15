# Kova compiler backend — adversarial code review

**Revision** `d71bebc223d4b745440693432b807b76e74c52f6`

Strictly read-only static inspection. No compiler, build, test, `taut`, `kova`, `lake`, or Lean execution. All triggers below are derived from source inspection. Performance bounds are analytical.

## 1. Executive Verdict

- **Release-blocking correctness defects exist in both optimized KIR and native instruction selection.** Several produce valid-looking machine code with incorrect results.
- **Register allocation and emission disagree about scratch-register ownership.** This causes deterministic SIMD corruption under register pressure and violations of Win64 preservation requirements.
- **The native linkers lose relocation semantics.** ARM64 PE can overwrite instructions, executable writers omit data-pointer fixups, and debug COFF emission drops program data.
- **Large-function compilation has avoidable cubic and quadratic paths**, including parallel-copy scheduling, memory optimization, and ABI argument assignment.
- **Formal verification coverage is materially weaker than the implementation comments imply.** The checkout contains no `proofs/lean4/` directory. The standalone Lean source is `opt/proofs/divconst_lean4.lean`, with additional obligations exported from Taut by `scripts/verify_lean4.py:23-59,186-205`. Several proofs establish isolated arithmetic properties while leaving the actual transformation's preconditions unchecked.

---

## 2. P0 — Critical Miscompilation / ABI / Linker / Proof-Gap Findings

### P0-01 — Backedge parallel copies execute on the wrong control-flow edge

**Source** `backend/codegen/isel.taut:49-54,533-597,636-670`, `backend/codegen/isel_helpers.taut:499-505`

**Root cause.** The zero-trampoline optimization emits loop-header parameter assignments before a conditional branch. Its safety check excludes both the header and current latch from the use search. The alternate successor can revisit the latch and observe the overwritten header value.

**Concrete trigger.** At instruction selection, with blocks ordered as follows:

```text
entry        → H(0)
H(i)         → i != 0 ? exit(i) : L(0)
L(k)         → n = i + 1
               k != 0 ? H(n) : L(1)
exit(r)      → return r
```

The first execution of `L` prematurely assigns `i = 1`, including when taking `L(1)`. The second execution computes `n = 2`. Correct result **1**, lowered result **2**.

**Recommended fix.** Keep copies on their respective CFG edges unless successor-sensitive liveness proves every overwritten destination dead along the alternate edge, including paths that revisit the latch.

### P0-02 — Indexed load forwarding conflates `sext` and `zext`

**Source** `opt/mem_opt_ext.taut:51-70`, `opt/mem_opt.taut:585-597,613-642`, `ir/interp.taut:775-777`

**Root cause.** Indexed-pointer decomposition strips both extension operations and uses `(base, raw_index, scale)` as the identity. Memory forwarding then treats different effective addresses as identical.

**Concrete trigger.**

```text
p = buf + 1                    // 257-byte allocation
i = i8 parameter               // runtime value 0xff
a = load.i8(p + sext64(i))
b = load.i8(p + zext64(i))
return a == b
```

With `buf[0] = 1` and `buf[256] = 2`, the accesses differ. The second load can reuse the first and return true.

**Recommended fix.** Include extension opcode, source width and destination width in the address identity, or retain the extended SSA value itself. Apply the same correction to select and phi forwarding.

### P0-03 — Readonly calls invalidate both slot-DSE and stack-slot coloring

**Source** `ir/types.taut:119`, `opt/slot_dse.taut:33-54,212-219,478-494,534-545`, `backend/codegen/slot_color.taut:247-255,359-379,430-442,545-555,616-622`

**Root cause.** Both passes treat readonly calls as preventing pointer escape. `FLAG_READONLY` promises absence of observable memory mutation. A readonly function can return its pointer argument. Neither slot resolver follows that returned alias.

**Concrete triggers.**

```text
entry:
    S = stack_slot(8)
    q = call readonly identity(S)
    store S, 7
    jump next
next:
    return load(q)
```

Backward DSE misses the indirect read and deletes the store before reaching the call.

Independently, slot coloring can merge two equal-size slots in this sequence:

```text
store S, 7
q = call readonly identity(S)
store T, 9
return load(q)
```

The recorded lifetime of `S` ends at the call. Reusing its storage for `T` changes the result to **9**.

**Recommended fix.** Require proven non-escape and non-returned-alias properties, or propagate returned pointer provenance. Conservatively mark slots escaped otherwise.

### P0-04 — AEGraph assumes zero bits for parameters arriving through `invoke`

**Source** `ir/verify.taut:1019-1027`, `opt/aegraph_helpers.taut:410-420,495-555,632-654`, `opt/aegraph.taut:27,64-71,212-216,1078-1081`

**Root cause.** Non-entry integer parameters start with known-mask zero. The fixed-point join processes only `OP_JMP` and `OP_BR`. The verifier and AEGraph rewriting both support normal and exceptional `OP_INVOKE` arguments. Missing invoke edges therefore allow false convergence.

**Concrete trigger.**

```text
invoke f() normal N(2) unwind U()
N(p: i64):
    return p & 1
```

With `N` reached only through the invoke, its mask remains zero. The AND-removal rule replaces `p & 1` with `p`, returning **2** instead of **0**.

**Recommended fix.** Share one complete successor-and-argument enumerator across CFG analyses. Initialize parameters conservatively when an incoming edge cannot be modeled.

### P0-05 — Narrow pointer-offset reassociation changes the effective address

**Source** `opt/aegraph.taut:859-893`, `ir/verify.taut:688-695`, `ir/interp.taut:773-778`

**Root cause.** Combining two constant pointer additions retains the second offset's integer type and accepts positive sums through 255. KIR sign-extends each pointer offset according to its own width.

**Concrete trigger.**

```text
q = ptr_add(p, i8 100)
r = ptr_add(q, i8 100)
return load.i8(r)
```

The original offset is `+200`. The replacement `i8 200` sign-extends to `-56`. Taking `p = buf + 64` in a sufficiently large allocation keeps both addresses valid and exposes the difference.

**Recommended fix.** Sign-extend inputs to the pointer arithmetic width before folding. Emit the combined offset at that width or prove representability in the retained type.

### P0-06 — Non-null propagation applies a theorem outside its proven domain

**Source** `opt/dom_prop.taut:24-28,113-115,488-506,535-544,563-566`, `opt/proofs/opt_proofs.taut:923-934`, `ir/interp_intrin.taut:785-797`

**Root cause.** The proof requires `4096 ≤ base ≤ 1073741824`. The implementation checks only that the base is nonzero and the displacement is below 4096. It establishes no upper bound preventing wraparound.

**Concrete trigger.** Under the repository's interpreter pointer representation:

```text
p = bitcast.ptr(0x0000ffffffffffff_i64)
q = ptr_add(p, 1)
return q == null
```

`make_ptr` masks the offset to 48 bits, producing zero. Dominator propagation declares `q` non-null and folds the comparison false. Native 64-bit wrapping arithmetic has the analogous all-ones-base case.

**Recommended fix.** Require a proven no-wrap range or valid object-relative bounds before propagating non-nullness. Prove the actual decision predicate against the pointer model.

### P0-07 — Spilled SIMD FMA accumulator is overwritten by the emitter

**Source** `target/x86_64/x86_64.taut:26-28,108-116`, `backend/codegen/regalloc.taut:1013-1017,1163-1193`, `backend/emit/x64/simd_x64.taut:270-279,293-304`, `ir/interp_crypto.taut:250-270`

**Root cause.** The allocator materializes a spilled third operand in XMM14. The baseline SSE FMA fallback independently selects XMM14 as its multiplication temporary.

**Concrete trigger.** On baseline x86-64 SysV, keep a `v128` accumulator live across an ordinary call, then execute `v128_fma_f32(a,b,acc)`. SysV has no vector callee-saved registers in this target pack.

For lanes `a=2`, `b=3`, `acc=5`, emission becomes equivalent to:

```asm
movapd xmm14, a
mulps  xmm14, b
addps  xmm14, xmm14
```

Result **12**, expected **11**. The F64 fallback has the same collision.

**Recommended fix.** Represent emitter temporaries and operand exclusions explicitly in MIR. Select an alias-safe destination or preserve the accumulator before destructive operations.

### P0-08 — Win64 silently corrupts nonvolatile XMM14 and XMM15

**Source** `target/x86_64/x86_64.taut:170-178`, `backend/codegen/regalloc_split.taut:528-545`, `backend/emit/x64/intrin_x64.taut:421-442`, `backend/emit/x64/emit_x64_helpers.taut:387-425`

**Root cause.** Win64 reserves XMM14–15 as scratch but omits them from its preserved-register lists. Frame finalization scans explicit MIR destinations. The intrinsic emitter writes both registers implicitly.

**Concrete trigger.** A Win64 caller keeps sentinel values in XMM14 and XMM15 and invokes a Kova function computing `v128_cmpeq_mask16(ptr, byte)`. The generated function overwrites both registers without restoring them.

**Recommended fix.** Model implicit SIMD definitions, preserve the full 128-bit nonvolatile registers actually touched, and generate matching unwind records.

### P0-09 — SysV x86-64 stack-passed vectors lose their upper 64 bits

**Source** `backend/mir/mir.taut:906-915,939-948`, `backend/codegen/regalloc.taut:1215-1230`, `backend/emit/x64/emit_x64.taut:996-1010`, `backend/emit/x64/emit_x64_helpers.taut:471-492`

**Root cause.** ABI layout records a 16-byte vector argument. Both stack-argument emission paths ignore that width and invoke scalar MOVSD helpers.

**Concrete trigger.** Pass nine `v128` arguments to a SysV function. The ninth argument overflows the eight XMM argument registers. Extract lane 3 of the ninth vector containing `[1,2,3,4]`. Its upper half is lost.

**Recommended fix.** Dispatch stack transfers by register class and byte width. Reuse the existing full-width helpers at `backend/emit/x64/emit_x64_helpers.taut:341-363` and enforce vector stack alignment.

### P0-10 — Tail-call eligibility ignores real callee ABI attributes

**Source** `backend/codegen/isel.taut:700-711`, `backend/mir/mir.taut:883-889,1079-1093`, `backend/codegen/regalloc.taut:1293-1311`, `backend/codegen/post_ra_verify.taut:915-933`

**Root cause.** ISel checks stack-argument eligibility using empty attributes. Allocation subsequently uses the actual attributes, silently omits arguments assigned to stack locations, and the verifier checks only nonnegative register assignments.

**Concrete trigger.** A SysV wrapper with no incoming stack arguments tail-calls `g(ptr byval(16))`. ISel considers the pointer register-passed. Actual layout assigns the aggregate to the stack. No copy occurs, and the callee reads unrelated incoming storage through `M_BYVAL_ARG_ADDR` at `backend/emit/x64/emit_x64.taut:1012-1017`.

**Recommended fix.** Use `abi_call_stack_arg_count_callee` throughout. Reject unsupported tail calls or lower them into an ordinary call followed by return.

### P0-11 — Tail-call epilogues overwrite outgoing context arguments

**Source** `target/aarch64/aarch64.taut:86-88`, `target/x86_64/x86_64.taut:103-105`, `backend/codegen/regalloc.taut:855-868,1293-1311`, `backend/emit/a64/emit_a64.taut:1289-1292`, `backend/emit/a64/emit_a64_frame.taut:693-720`, `backend/emit/x64/emit_x64.taut:1121-1133`

**Root cause.** Context argument registers are callee-saved. The allocator installs the new context before `M_TAILCALL`. The emitter subsequently restores the caller's saved registers before jumping.

**Concrete trigger.** An ordinary function tail-calls `g(ctx(0) ptr new_context)`. On ARM64, the epilogue restores the old X20. On x86-64, the analogous register is R13. The callee receives the old context.

**Recommended fix.** Check preservation compatibility during tail-call eligibility. Fall back to an ordinary call when the outgoing context conflicts with the caller's preservation obligations.

### P0-12 — x86-64 shuffle and SHA256 lowering discard required operands

**Source** `backend/emit/x64/simd_x64.taut:343-355`, `backend/codegen/isel.taut:904-913`, `ir/interp_crypto.taut:291-304,350-375`

Two independent semantic failures:

| Operation | Root cause and minimal trigger |
|---|---|
| `v128_shuffle` | Emits one `PSHUFB` using only `r0` and the raw mask. `shuffle(zero, B, 0x7654)` must return `B` according to the interpreter, but the emitted operation can only select bytes from zero. |
| `sha256_rnd` | Emits one `SHA256RNDS2`, omits explicit `wk` setup in implicit XMM0 and performs only two rounds. With zero state and `wk=[0,0,0,1]`, KIR returns `[1,0,0,0]`. The emitted operation has no dependency on that fourth word. |

**Recommended fix.** Expand lane selectors into two valid byte-shuffle masks and combine the results. Implement the SHA state packing, implicit operand setup and complete four-round sequence, with a feature-gated fallback.

### P0-13 — ARM64 PE linker changes tail jumps into calls and corrupts split relocations

**Source** `backend/emit/a64/emit_a64_stream.taut:179-185`, `backend/link/ext_link.taut:986-1006`, `backend/link/exe_pe.taut:288-329`, `cli_compile.taut:844-852`

**Root cause.**

- External relocations always receive `BL`, including `RELOC_TAIL_PC`.
- Separate `PAGE21` and `PAGEOFF12` relocations are each treated as a complete two-instruction ADRP+ADD sequence.

**Concrete triggers.**

1. Tail-call imported `GetStdHandle`. The patched `BL` overwrites LR after frame teardown, so the import returns into the wrapper's following bytes.
2. Link an ARM64 COFF object containing `adrp x0,k` followed by `ldr x0,[x0,:lo12:k]` and `ret`. The first fixup overwrites the LDR. The second overwrites the following RET.

**Recommended fix.** Dispatch precisely by relocation kind. Preserve B versus BL and patch individual instruction fields using the existing approach at `backend/link/exe_common.taut:425-430,464-473`.

### P0-14 — Direct executable linking loses vtable and function-pointer relocations

**Source** `ir/module.taut:36-49,501-509`, `backend/mir/emitted.taut:374-383,398-407`, `backend/link/linker.taut:149-174`, `backend/link/ext_link.taut:1316,1323`

**Root cause.** Reachability GC follows instruction references but ignores relocation edges originating in data blobs. The direct executable writers copy raw data without applying the separate `rodata_relocs` and `rwdata_relocs` records.

Relevant output paths:

- ELF — `backend/link/exe_elf.taut:130-146,315-320`
- Mach-O — `backend/link/exe_common.taut:434-443`, `backend/link/exe_macho.taut:318-322`
- PE — `backend/link/exe_pe.taut:125-130,168-173`

**Concrete trigger.** A zero-initialized eight-byte vtable entry with `DataReloc(offset=0, target_sym="f")`, subsequently loaded and called indirectly. GC can discard `f` when the table is its only reference. Even when independently retained, the direct writer leaves the pointer unpatched.

**Recommended fix.** Traverse data relocation edges during reachability analysis. Resolve absolute addresses and required loader rebases after final layout. Reject unsupported relocation kinds explicitly.

### P0-15 — Debug COFF output drops data sections and their references

**Source** `backend/pipeline/driver.taut:239-257`, `backend/obj/coff.taut:824-840,913-929`, `backend/emit/x64/emit_x64.taut:882-895`

**Root cause.** Enabling debug selects a separate COFF writer with exactly five sections: `.text`, `.xdata`, `.pdata`, `.debug$S`, `.debug$T`. It writes only `em.relocs` as text relocations, omitting data sections and `em.data_relocs`.

**Concrete trigger.** Compile a Windows function returning `&global` with debug enabled. Its RIP-relative LEA has a zero displacement placeholder and no corresponding data relocation. The resulting address points into the instruction stream.

**Recommended fix.** Use one COFF section and relocation planner for all modes. Append CodeView sections independently.

---

## 3. P1 — High Correctness / Compile-Time / Codegen Performance Findings

| ID | Source | Verified defect and concrete trigger | Recommended fix |
|---|---|---|---|
| **P1-01** | `opt/aegraph_helpers.taut:1149-1155,1242-1287,1301-1328` · `opt/aegraph_narrow.taut:469-488` | DCE stops after 64 iterations even when liveness is still changing. A loop with 70 parameters, backedge `p[i] ← p[i-1]`, and only `p[69]` consumed on exit propagates one position per round. Compaction can retain an argument whose source maps to `-1`. | Use a liveness worklist or retain all unresolved parameters on budget exhaustion. |
| **P1-02** | `opt/slot_dse.taut:33-54,170-180,478-494` | Pointer resolution gives up after depth 12. An unresolved read is ignored. Store to `S`, form 13 chained `ptr_add` operations with runtime-zero offsets, then load in a successor. The defining store can be deleted. | Resolve iteratively or conservatively invalidate candidate slots when provenance is unknown. |
| **P1-03** | `mod_wasm/wasm.taut:180-204` · `ir/interp.taut:552-564` | Checked multiplication validates overflow only for non-i64 values. `mul.ovf.i64(INT64_MAX,2)` emits wrapping multiplication and returns `-2` where KIR traps. | Implement signed i64 overflow detection, including `INT64_MIN × -1`. |
| **P1-04** | `mod_wasm/wasm.taut:245-262,301-323` · `ir/interp.taut:677-689` | Narrow truncation masks to unsigned i32. Signed comparisons then consume that i32 directly. `slt.i8(trunc.i8(255),0)` returns false instead of true. | Sign-extend narrow operands before signed comparisons. |
| **P1-05** | `mod_asm/emit_x64.taut:84-95,431-443` · `mod_asm/obj_bridge.taut:405-418` · `backend/obj/elf.taut:867-869` | ELF RELA emission loses symbolic displacement and hardcodes `-4`. GAS `movq g+8(%rip),%rax` and Intel `[rel g+8]` resolve to `g`. `movl $1,g(%rip)` additionally requires `-8` because an immediate follows the displacement. | Preserve explicit addends and instruction-end PC bias through the object bridge. |
| **P1-06** | `mod_asm/parse_plan9_ext.taut:908-915` · `mod_asm/parse_plan9.taut:588-600` · `mod_asm/emit_a64.taut:11-12,408-425` | Plan 9 `MOVD g(SB), R1` produces a symbolic operand, bypasses memory lowering, then reaches register MOV. The absent physical register is clamped to X0. The emitted instruction copies X0 without referencing `g`. | Lower symbolic memory and address operands separately. Reject invalid register operands. |
| **P1-07** | `mod_asm/emit_a64.taut:559-560,594-598` | The shifted-immediate path treats every mnemonic except `add` as non-flag-setting SUB. `adds x0,x1,#4096` subtracts 4096 and leaves NZCV unchanged. | Dispatch all four arithmetic opcodes and preserve flag semantics. |
| **P1-08** | `backend/link/ext_link.taut:1015-1049` · `backend/link/exe_pe.taut:205-217` | COFF `REL32_1` through `REL32_5` retain extra PC bias for text targets but lose it for data. `cmp byte ptr [rip+g],1` with `REL32_1` accesses `g+1`. | Carry the additional PC adjustment through final data relocation. |
| **P1-09** | `backend/obj/coff.taut:623-641,794-810` · `backend/obj/proofs/obj_proofs.taut:121-145` | ARM64 unwind metadata always describes a chained 32-byte frame with zero register saves and clamps lengths to 2047 words. A frameless leaf or large frame gets incorrect unwind state. AMD64 likewise describes only a fixed RBP prologue. The proof establishes field packing alone. | Generate unwind information from actual frame operations and use expanded records when packed encoding cannot represent them. |
| **P1-10** | `backend/mir/emitted.taut:452-496` · `backend/link/exe_dyn.taut:199-205,234,347,653-659` | Dynamic layout prefixes aligned data with a GOT aligned only to 16 bytes. One Mach-O import followed by a first, 64-byte aligned BSS symbol at relative offset zero gives a final address congruent to 16 modulo 64. | Carry maximum section alignment into final segment layout and verify actual virtual addresses. |
| **P1-11** | `backend/obj/eh_table.taut:557-580` · `backend/emit/x64/emit_x64.taut:99-103,1346-1351` | The x64 FDE always records `push rbp` and establishment of RBP. Naked functions omit both instructions. Unwinding inside a sufficiently long naked function uses a fictitious frame. | Emit per-function CFI using the actual prologue and epilogue transitions. |

### Compile-time performance cliffs

| ID | Complexity and evidence | Trigger and remediation |
|---|---|---|
| **P1-12** | **Θ(m³)** — `backend/codegen/isel_helpers.taut:32-66`, `backend/codegen/isel.taut:511-522` | Parallel copies `d0←external, d1←d0, …, d[m-1]←d[m-2]` leave only the last pending destination ready each round. Repeated nested source searches are cubic. Maintain source-use counts and a ready queue, with explicit cycle breaking. |
| **P1-13** | **Θ(n²) time and potentially Θ(n²) retained facts** — `opt/mem_opt.taut:459-488,548-579,772` | Distinct loads at `p+8i` scan every previous fact. A linear CFG with one new load per block also copies each predecessor's growing fact list into retained exit state. Use indexed facts, persistent sharing, and bounded alias partitions. |
| **P1-14** | **Θ(a²) per call** — `backend/mir/mir.taut:873-878,974`, `backend/codegen/regalloc.taut:1212-1241` | Each argument assignment recomputes the prefix layout from argument zero. The allocator performs this in both stack and register passes. Generate a single layout vector per call and reuse it in verification and emission. |

---

## 4. P2 — Medium Edge Cases & Architectural Debt

### P2-01 — LICM reads the symbol kind and index backwards

**Source** `opt/licm.taut:259-266`, `ir/verify.taut:423-436`, `opt/proofs/opt_proofs.taut:1173-1184`

The verifier defines `arg0` as symbol kind and `extra` as symbol index. LICM checks `extra == 0` and interprets `arg0` as the blob index.

A conditional loop load from immutable blob 1 misses the intended rodata hoist. A function-address reference to function 0 can instead consult blob 1's metadata.

The accompanying proof assumes the bounds it advertises and returns literal `1`. It does not establish that the implementation selected the correct blob.

**Fix.** Introduce shared typed symbol accessors and prove the complete hoisting predicate.

### P2-02 — ARM64 function-address materialization has an artificial 16 MiB limit

**Source** `backend/emit/a64/emit_a64_stream.taut:191-220,227-231`

Taking the address of a function more than 16 MiB away fails during emission, even when a direct branch remains representable. The implementation reserves three instructions and rejects larger distances before final linking.

**Trigger.** A large generated module takes the address of a function located 17 MiB later in `.text`.

**Fix.** Use relocatable ADRP+ADD address materialization and support linker-managed long-range call veneers.

### P2-03 — Register-allocation spill proof is logically circular

**Source** `opt/proofs/opt_proofs.taut:568-573`, `backend/codegen/regalloc_fast.taut:107-128,170-183`, `backend/codegen/regalloc_liveness.taut:236-245`

`prove_regalloc_returns_twice_forces_spill` requires bit 8 already set and proves that testing bit 8 returns true.

Removing the allocator's `returns_twice` rejection at `regalloc_liveness.taut:241-243` would leave that proof unchanged. The theorem captures neither liveness computation nor physical-register assignment.

**Fix.** Prove that a value live across a returns-twice call cannot receive an unsafe physical assignment, including spill rescue and rematerialization.

### P2-04 — Lean signed-division theorem lacks the machine-level correspondence lemma

**Source** `opt/proofs/divconst_lean4.lean:263-272`, `opt/divconst.taut:195-205,343-365,544-588`

The standalone theorem proves an unbounded mathematical quotient using `Int.fdiv` and the sign of `n`. Production lowering uses signed high-half multiplication, optional wrapping correction, arithmetic shift, and the sign of intermediate `t`.

The high-bit multiplier case requiring `add_ind` is a concrete missing correspondence obligation. The Lean theorem does not model those emitted instructions.

**Fix.** Prove a `BitVec 64` refinement lemma covering signed-high multiplication, wrapping correction and sign extraction before invoking the existing quotient theorem. This is a proof gap, with no arithmetic counterexample claimed.

### P2-05 — Lean audit accepts compiler-trust axioms and counts duplicate obligations

**Source** `scripts/verify_lean4.py:62-74,85-109,132-134,147-149,196-205`

The exported-module audit permits `Lean.trustCompiler` and `Lean.ofReduceBool`. Its completeness check counts printed axiom reports and manifest entries without enforcing unique theorem identities.

A manifest listing the same successful theorem twice can satisfy the corresponding two-entry count check.

**Fix.** Require unique obligation identities, compare exact expected theorem sets, and separately report obligations depending on compiler-trust axioms.

---

## 5. Top-3 Highest-ROI Hardening Actions

1. **Build differential semantic regression coverage around KIR.** Prioritize alternate-edge loops, invoke parameters, mixed-sign address indexing, returned stack aliases, narrow pointer additions and checked Wasm arithmetic. Compare interpreter results against every optimization stage and native target.

2. **Unify ABI, register-clobber and frame metadata.** Represent implicit uses, definitions, scratch exclusions, vector widths, callee preservation and tail-call eligibility in shared machine-level descriptions. Extend post-RA verification through actual expansion, including prologues, epilogues and unwind generation.

3. **Create a single lossless relocation pipeline and strengthen proof correspondence.** Preserve relocation kind, addend, PC bias, instruction field, target section and alignment through final layout. Require every relocation to be consumed exactly once. Connect formal obligations to these production predicates and their actual inputs.

**Recommended release gate:** resolve P0-01 through P0-15 before treating optimized native output, Windows ABI interoperability, or direct executable linking as production-safe. The most urgent regression targets are wrong-edge copies, alias forwarding, spilled SIMD operands and ARM64 PE fixups.