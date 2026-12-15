# Keel — Static Engineering Code Review

**Reviewed revision:** `7f4d36d` · **Method:** Read-only source inspection · **Findings:** 2 P0, 7 P1, 8 P2.

No builds, tests, `taut`, `qemu`, `lake`, or Lean commands were executed. The working tree remains clean. Triggers below are derived from source inspection.

## 1. Executive Verdict

- **Two critical correctness defects** remain in the architecture boundary and user-task return handling.
- **The scheduler and IPC state machines disagree.** The shell's successful IPC demonstration depends on continuing execution after marking its own task blocked.
- **The physical frame allocator is incorrectly provisioned on AArch64.** Its accounting can succeed independently of whether the underlying physical memory exists.
- **Formal verification coverage is overstated.** Several Lean theorems establish useful local properties, while the corresponding runtime transitions remain outside their scope.
- **Scope discrepancy:** This revision implements RV64, AArch64, RamFS and `ksh`. It contains no x86_64 boot implementation, networking stack, HTTP server, SSH implementation or general-purpose VFS. The supported targets are explicit in `tools/build_kernel/main.taut:419-431`.

---

## 2. P0 — Critical Kernel Correctness / MMU / Interrupt / Proof Correspondence

### P0-01 — AArch64 user-entry trampoline violates the kernel calling convention

**Sources:** `arch/aarch64/hal.S:145-171,241-259`, `kernel/trap.taut:101,166-168`

**Root cause:** `keel_arch_enter_user` is declared as an `extern "C"` function. Its kernel context saves `x19–x30` in a 96-byte frame, then clears every SIMD register before entering EL0.

The return path clears every SIMD register again and restores only the integer registers. AAPCS64 requires preservation of the low 64 bits of `v8–v15`.

The separate 832-byte trap frame preserves the **user** SIMD context correctly. It does not preserve the original kernel caller's SIMD context.

**Minimal trigger:** A kernel caller retains a live value in `d8–d15` across `arch_enter_user()`. A subsequent user exit returns with that value zeroed.

**Recommended fix:** Expand the kernel save frame to at least 160 bytes, save and restore `d8–d15`, preserve applicable FP control state, and maintain 16-byte stack alignment. Keep the EL0 register scrubbing independent of kernel context restoration.

### P0-02 — Boot exit-probe failure still reaches machine poweroff

**Sources:**

- `kernel/boot.taut:217-229,300-319,444-455`
- `kernel/trap.taut:547-550`
- `arch/aarch64/hal.S:85-95`
- `arch/riscv64/hal.S:96-111`
- `proofs/lean4/KeelMetatheory.lean:1098-1129`

**Root cause:** The newly verified `classify_user_exit_action()` is applied only to the second `arch_enter_user()` call.

The first call, which launches the TID 3 exit probe, returns numeric error `75` when the probe faults or returns an unexpected result. `keel_main_body()` propagates that value. Both HALs recognize only `KEEL_RET_PARK` as a parking request.

The resulting control flow is:

```text
TID 3 synchronous fault
  → TRAP_RET_FAULT_TAG | cause
  → run_m2_userspace_shell returns 75
  → keel_main_body returns 75
  → HAL shutdown/failure-exit path
```

**Minimal trigger:** An ordinary synchronous fault during the first userspace launch.

**Recommended fix:** Route unexpected probe returns through the same non-halt disposition logic. Separate diagnostic error codes from platform actions using an explicit tagged return type.

**Proof correspondence:** `keel_user_fault_always_parks` proves the classifier's behavior. The boot orchestration contains a path that never invokes that classifier. Additionally, the fault theorem models a 16-bit payload while dispatch retains 32 bits at `kernel/trap.taut:549`.

---

## 3. P1 — High Correctness / Service / Resource Findings

### P1-01 — Blocked IPC sender immediately resumes execution

**Sources:** `kernel/ipc.taut:197-204,257-264`, `kernel/trap.taut:737-750`, `user/ksh.taut:433-455`

**Root cause:** Sending to an idle endpoint stores the message in the sender's TCB, sets `BlockedSend`, and returns `Ok`. The syscall dispatcher unconditionally returns `TRAP_RET_RESUME`.

The scheduler excludes `BlockedSend` tasks, yet the trap return continues executing that task.

**Minimal trigger:** Run the existing `ipc` shell command. Its subsequent receive executes while the sender is marked blocked.

**Recommended fix:** Define explicit blocking and nonblocking send semantics. A blocking send must switch to a runnable context. A nonblocking buffered send must retain runnable task state and store its message independently.

---

### P1-02 — Multiple endpoints can reference the same mutable pending message

**Sources:** `kernel/ipc.taut:226-230,257-264,284-288,298-316`

**Root cause:** Send rejects only `Free` and `Dead` tasks. An already blocked sender can therefore send through another idle endpoint. Both endpoints reference the same sender TCB, which contains only one four-word message.

**Minimal trigger:** Through the kernel IPC API, send message A to endpoint 0, then message B to endpoint 1 from the same task before receiving A. Receiving from endpoint 0 reads B's register contents.

**Recommended fix:** Enforce one outstanding blocking operation per TCB. Record the pending endpoint in the task, validate both sides of every rendezvous, and reject incompatible state transitions.

---

### P1-03 — Task termination leaves stale IPC waiters

**Sources:** `kernel/trap.taut:571-575`, `kernel/ipc.taut:241-255,298-316`

**Root cause:** `SYS_EXIT` changes only the task state to `Dead`. Pending endpoint records remain intact. Rendezvous processing subsequently checks the stored TID's numerical range and writes `Ready` without confirming its current state.

**Minimal trigger:** A task has an outstanding send, terminates, and another task receives from that endpoint. The receive transition changes the terminated sender back to `Ready`.

**Recommended fix:** Centralize task termination. Cancel outstanding IPC, detach endpoint references, clear pending message state, and validate the expected blocked state before any wakeup.

---

### P1-04 — AArch64 live frame pool points outside configured RAM

**Sources:** `kernel/boot.taut:235-243`, `kernel/frame.taut:89-107,147-153`, `arch/aarch64/linker.ld:9`, `kernel/mmu.taut:621-623`, `tools/boot_qemu/main.taut:77-81`

**Root cause:** Both architectures initialize the live physical frame allocator at `0x80200000`.

| Target | Configured RAM region | Allocator base |
|---|---|---|
| RV64 virt | `0x80000000–0x87FFFFFF` | `0x80200000` |
| AArch64 virt | `0x40000000–0x47FFFFFF` | `0x80200000` |

The AArch64 pool is outside its configured 128 MiB RAM region. Furthermore, the current boot page tables cover neither architecture's proposed allocator pool.

**Minimal trigger:** Initialize the AArch64 live allocator and convert an allocated frame index into a physical address. The returned address is outside guest RAM.

**Recommended fix:** Supply architecture-specific, linker-reserved or DTB-derived frame regions. Validate the complete pool against physical RAM and explicitly provide mappings before kernel dereferences.

**Current impact:** The shell displays bitmap counters only, so `mem` can report a successful invariant despite invalid physical backing.

---

### P1-05 — Interactive shell automatically powers off after 1,024 reads

**Sources:** `user/ksh.taut:592-606,619-620,705-707`

**Root cause:** The interactive loop has a finite command budget. Every successful read increments the counter, including ignored empty lines. Exhausting the budget unconditionally invokes `SYS_HALT`.

**Minimal trigger:** Submit 1,024 blank lines.

**Recommended fix:** Use a persistent interactive loop with independently bounded parsing operations. Reserve machine shutdown for an explicit `halt` command.

---

### P1-06 — IPC model checker implements the opposite reply transition

**Sources:** `verify/model_check.taut:410-455`, `kernel/ipc.taut:331-345,375-386`, `tests/kernel_test.taut:357-368,390-425`

**Root cause:** The model's `T1Reply` succeeds when both tasks are ready, the endpoint is idle, and a message has been delivered. Production `ipc_reply()` requires a blocked sender and an endpoint in `EP_SEND_WAIT`.

| State | Model reply | Kernel reply |
|---|---|---|
| Ready sender, idle endpoint, delivered message | Accepted | Rejected |
| Blocked sender, matching waiting endpoint | Rejected | Accepted |

**Minimal trigger:** Complete a send-receive rendezvous, then attempt a reply. The existing hosted test explicitly expects rejection.

**Recommended fix:** Share a pure reply-transition function between the model and runtime. Model the pending sender, endpoint identity, task states and message ownership. Re-establish deadlock-freedom over those transitions.

---

### P1-07 — Lean auditor does not establish replacement-proof correspondence

**Sources:** `tools/verify_lean4/main.taut:102-143,241-263,315-352`, `proofs/lean4/TautSpecDefs.lean:646,877,914-916,1023-1028`

**Root cause:** The auditor removes generated theorem blocks containing `sorry` and replaces them with comments stating that the obligations were discharged in `KeelMetatheory.lean`.

It subsequently audits the axioms of surviving generated theorems and independently discovered metatheory theorems. There is no machine-checked obligation-to-replacement mapping.

The committed specification contains **19 such removed obligation markers**.

**Minimal trigger:** A replacement proof establishes a weaker proposition while retaining a valid theorem declaration. The current auditor has no proposition-equivalence check for the removed obligation.

**Recommended fix:** Preserve each generated proposition and require Lean to elaborate an explicit replacement proof against that exact type. Require complete obligation coverage before issuing a successful audit receipt.

The existing axiom checks remain valuable. Their result establishes a different property from complete obligation discharge.

---

## 4. P2 — Medium Edge Cases & Architectural Debt

| ID | Source | Root cause and minimal trigger | Recommended fix |
|---|---|---|---|
| **P2-01** | `kernel/trap.taut:439-461`, `user/ksh.taut:599-606,665-697` | **Console input loses line framing.** Reaching 128 printable bytes or 512 input steps returns a partial line without consuming its terminator. The remaining bytes become another command. CRLF also produces an extra empty read. | Track line completion, consume CRLF as one delimiter, and drain oversized lines before returning a truncation error. |
| **P2-02** | `kernel/uart.taut:37-54,113-130` | **UART timeout still performs the write.** Both transmit implementations write after 65,536 unsuccessful readiness polls. A persistently busy UART can lose output. | Return a timeout status or continue waiting under an explicit blocking policy. Propagate delivery failures. |
| **P2-03** | `kernel/frame.taut:89-98,147-153` | **Physical address arithmetic wraps.** An aligned base of `0xFFFFFFFFFFFFF000` with two frames is accepted. Frame 1 converts to physical address zero. The conversion also accepts indices beyond the configured total. | Validate the entire physical interval during initialization and enforce `idx < total` during conversion. |
| **P2-04** | `arch/aarch64/linker.ld:80-88`, `arch/riscv64/linker.ld:80-88`, `kernel/boot.taut:293-295`, `user/ksh.taut:589-591` | **Wrong scratch-buffer symbol.** Boot passes `__user_data_start`, while the reserved 4 KiB scratch begins at `__user_scratch_start`. A nonempty `.user.data` separates those addresses. | Export the actual scratch symbol through BootInfo and validate the required 640-byte extent. |
| **P2-05** | `kernel/mmu.taut:174-186,193-215`, `proofs/lean4/KeelMetatheory.lean:428-437` | **Sv39 leaf constructors accept non-leaf permissions.** Setting `r=w=x=false` satisfies both preconditions but produces an entry with zero RWX bits. The W^X theorem still succeeds. | Require `r \|\| x` for leaf construction and prove valid leaf classification alongside W^X. |
| **P2-06** | `kernel/trap.taut:138-148,192-200,269-277`, `proofs/lean4/TautSpecDefs.lean:1029-1036`, `tools/verify_lean4/main.taut:230-234` | **Hosted AArch64 syscall simulation advances the PC incorrectly.** Hosted targets recognize AArch64 SVC but always advance four bytes. Production AArch64 advances zero. The Lean export selects RV64 exclusively. | Parameterize hosted trap semantics by architecture and generate separate target-specific Lean exports. |
| **P2-07** | `proofs/lean4/KeelMetatheory.lean:285-316`, `kernel/frame.taut:157-181,186-206` | **Frame trace proof omits bitmap semantics.** Lean's `FrameOp.free` has no index. With one allocated frame, freeing a different unallocated index changes the abstract counters while production rejects the operation. | Model indexed allocation/free, bitmap membership, rejected transitions and `used = popcount(bitmap)`. Prove correspondence with the concrete updates. |
| **P2-08** | `kernel/ramfs.taut:141-142`, `.github/workflows/ci.yml:69-72`, `tools/check_pins/main.taut:117-122`, `verify/pins.txt:3-42` | **Verification telemetry is stale.** `/proc/proofs` advertises 38 pins and 106 theorems. Static declaration counts show 40 pins, 31 generated obligation theorems and 82 public metatheory theorems. CI retains the older minimum. | Generate verification metadata from build receipts and enforce the expected obligation inventory. |

### Additional verified scope limitations

These affect interpretation of the kernel's readiness.

- **Scheduling:** `SYS_YIELD` returns success without selecting another task (`kernel/trap.taut:609-613`). `sched_pick_next()` is invoked only by boot self-tests (`kernel/boot.taut:143,157,192`). The live system has no implemented task-context dispatch loop.
- **Syscall completeness:** `IpcReply`, `CapDerive` and `CapRevoke` have declared opcodes and rights policies (`kernel/types.taut:58,68-69`, `kernel/trap.taut:34-36,46-48`) but no dispatcher cases. They reach `InvalidSyscall` at `kernel/trap.taut:785`.
- **Shell proof correspondence:** Lean proves the kernel-side slice helper (`proofs/lean4/KeelMetatheory.lean:999-1012`). The actual shell calls its separately implemented helper (`user/ksh.taut:106-110,661`). Their current expressions agree, but the proof export does not enforce that agreement.

### Hardware ordering assessment

I found **no source-verified missing TLB shootdown defect** in the current boot-only mapping lifecycle.

- RV64 performs `sfence.vma` before and after installing `satp` (`arch/riscv64/hal.S:115-124`).
- AArch64 performs `dsb`, `tlbi vmalle1`, `dsb`, and `isb`, followed by an `isb` after enabling translation (`arch/aarch64/hal.S:112-125`).
- Secondary CPUs are parked at entry (`arch/riscv64/hal.S:14-15`, `arch/aarch64/hal.S:15-17`).

There is no implemented live PTE replacement, multicore page-table sharing or preemptive timer scheduling path against which to substantiate further shootdown or interrupt-race findings.

---

## 5. Top-3 Highest-ROI Engineering Improvements

1. **Unify task lifecycle, scheduling and IPC transitions.** Introduce explicit runnable, blocked, resumed and terminated transitions with endpoint ownership and cancellation. Reuse these transitions in model checking. This addresses P1-01 through P1-03 and P1-06 together.

2. **Make the architecture boundary an explicit, checked contract.** Preserve ABI-required registers, separate platform actions from error codes, and derive physical memory and scratch regions from authoritative boot layout information. Add linker assertions for page alignment, pool extents and mapped-region capacity.

3. **Require formal verification to establish implementation correspondence.** Retain exact generated obligation types, check replacement proofs against them, export both architecture configurations, and extend proofs from arithmetic helpers to concrete state transitions.

**Bottom line:** Keel has substantial, useful verification of pure kernel primitives. The highest-priority remaining work is establishing that the assembly boundary, boot orchestration and mutable kernel state machines preserve those verified properties throughout execution.