# Taut standard library and Pure-Taut package review

**Reviewed revision:** `6fdcf72f`  
**Method:** Read-only static inspection of implementation files, callers, runtime implementations, existing test sources, `AGENTS.md` §3, and `docs/DECISIONS.md`. No builds, compilers, tests, or file modifications.

The trigger sketches below are derived from source inspection and have not been executed. I excluded vulnerability discovery and exploit development, so this is a correctness, data-integrity, concurrency, and architecture review. It does not establish security assurance.

## 1. Executive verdict

- **Release-blocking correctness defects exist.** The asynchronous executor and database connection pool both contain deterministic indefinite-wait paths.
- **The Pure-Taut compiler silently changes program semantics.** Loop strides, deferred execution, floating-point literals, and nested pattern matching have concrete lowering defects.
- **The GPU graph compiler can emit numerically incorrect kernels** while its tile verification succeeds.
- **Schema evolution has a material discrepancy between formal predicates and operational compatibility decisions.** The CLI can report compatibility for changes that the package's own formal model rejects.
- **Architecture enforcement is incomplete.** The frozen HTTP API lacks automatic resource cleanup, and the hygiene auditor explicitly exempts packages that use restricted intrinsics.

| Severity | Findings |
|---|---:|
| P0 | 4 |
| P1 | 11 |
| P2 | 6 |
| **Total** | **21** |

---

## 2. P0 — Critical data-corruption and deadlock findings

### P0-01 — Async executor permanently starves I/O when another task keeps yielding

**Source:** `std/net/async_net/async_net.taut:352-385`, `:406-465`, `:584-600`, `:619-677`

**Root cause**

`run_all` marks every `WAIT_KIND_YIELD` task ready immediately. Reactor polling occurs exclusively inside `if !any_ready`. A continuously yielding task therefore prevents the executor from processing registered socket events.

Even the 50 ms deadline fallback is inside the skipped branch. `run_all_cancellable` duplicates this defect.

**Concrete trigger**

1. Task A awaits a socket read, then sets a shared completion flag.
2. Task B repeatedly executes `await yield_val(0)` until that flag becomes set.
3. Both tasks run through `AsyncExecutor.run_all`.
4. Socket data arrives.

Task A remains parked. Task B remains runnable. Neither completes.

The runtime confirms that yielded values become scheduler hints in `packages/taut-rt/core/async_core.taut:29-42,107-124`.

**Recommended fix**

Poll registered descriptors with a zero timeout whenever runnable work exists. Independently process expired deadlines on every scheduling round. Consolidate both executor loops into one implementation.

---

### P0-02 — Connection pool permanently loses capacity after failed health checks

**Source:** `packages/taut-db/pool/pool.taut:46-61`, `:83-104`

**Root cause**

`acquire_healthy` permanently discards unhealthy connections and decrements `in_use`, but leaves `max_size` unchanged. It neither replenishes the connection nor closes the exhausted channel.

Subsequent acquisition calls block in `idle.recv()`.

The runtime explicitly waits while the channel is empty and open at `packages/taut-rt/sync/chan_core.taut:337-342`.

**Concrete trigger**

```taut
let pool = ConnPool[Int].new([1])
discard pool.acquire_healthy(|c| false)
discard pool.acquire()
```

The first acquisition returns `None`. The second waits indefinitely, with no outstanding lease capable of returning a connection.

**Recommended fix**

Track live capacity separately from configured capacity. Introduce a connection factory for replenishment or transition an exhausted pool into a terminal state that wakes all waiters. Provide deadline-aware acquisition.

---

### P0-03 — PostgreSQL query errors leave the connection out of synchronization

**Source:** `packages/taut-db/postgres/postgres.taut:414-419`, `:505-515`, `:527-534`, `:548-558`

**Root cause**

Both response-processing loops return immediately upon receiving `ErrorResponse` (`E`). They leave the corresponding `ReadyForQuery` (`Z`) unread.

The next query treats that preceding response's `Z` as completion of its own request.

**Concrete trigger**

```text
Query 1 → ErrorResponse, ReadyForQuery
Query 2 → DataRow("42"), ReadyForQuery
```

The client returns an error for Query 1, then consumes the outstanding `ReadyForQuery` and returns an empty successful result for Query 2. Its actual rows remain pending.

The same completion logic is used by transaction operations at `packages/taut-db/postgres/postgres.taut:563-575`.

**Recommended fix**

Preserve the first query error, continue consuming messages through the matching `ReadyForQuery`, and only then return the error. Invalidate connections when synchronization cannot be recovered.

---

### P0-04 — GPU pointwise kernels silently omit output rows

**Source:** `packages/taut-gpu/graph/graph_emit_gpu.taut:97-110`, `packages/taut-gpu/graph/graph_passes.taut:230-235,326-356`, `packages/taut-gpu/tile/tile_ir.taut:693-713`, `packages/taut-gpu/tile/tile_emit_c.taut:583-604`

**Root cause**

Pointwise lowering computes the element count as:

```taut
let total = if st.seq >= 1 && st.seq <= 256
    && st.dim_out >= 1 && st.dim_out <= 256 {
    st.seq * st.dim_out
} else {
    st.dim_out
}
```

When either dimension exceeds 256, the emitted kernel receives only the column count. Meanwhile, the graph dispatch plan calculates its grid using the complete element count.

**Concrete trigger**

A single `GoAdd` stage over two `[2, 512]` Float32 tensors, compiled with `OptNone`.

| Quantity | Value |
|---|---:|
| Required output elements | 1,024 |
| Planned threads | 1,024 |
| Emitted kernel element limit | 512 |
| Unwritten elements | 512 |

The emitted `if (i >= 512u) return` prevents every second-row write.

**Recommended fix**

Compute a checked shape product once during shape inference and propagate it unchanged through scheduling, tile construction, buffer sizing, and emission. Reject unsupported dimensions explicitly.

---

## 3. P1 — High correctness, availability and performance findings

### P1-01 — JSON integer overflow silently changes values

**Source:** `std/encoding/json/json.taut:736-752`, `:907-909`, `:1500-1511`

The integer parser uses wrapping multiplication and addition, then constructs `JInt` without checking representability.

| JSON input | Parsed integer |
|---|---:|
| `9223372036854775808` | `-9223372036854775808` |
| `18446744073709551616` | `0` |
| `18446744073709551617` | `1` |

Both DOM parsing and streaming integer deserialization share this implementation.

**Fix:** Use sign-aware checked accumulation, including explicit support for `Int.MIN`. Return a positioned `JsonError` for unrepresentable integers.

### P1-02 — Evolution lenses apply across unrelated version transitions

**Source:** `packages/taut-evolve/evolve_model.taut:188-201,815-821`, `packages/taut-evolve/evolve_engine.taut:340-347,552-568,721-728`, `packages/taut-evolve/main.taut:232,277`

`find_lens` matches only `entity_id`. `is_verified` checks two Boolean fields without comparing `from_ver` or `to_ver` against the actual schemas.

The resulting `lens_ok` overrides even `DivergentBreaking` and `NarrowingBreaking`.

**Trigger:** Compare Account v2 against v3 with a narrowing field change while retaining a previously verified Account v1→v2 lens in the schema metadata. The unrelated lens makes `upgrade_safe` true.

**Fix:** Index lenses by entity and exact source/target schema versions. Require transition-specific proof evidence and prevent lenses from overriding structural well-formedness failures.

### P1-03 — Operational evolution checker contradicts its formal compatibility predicate

**Source:** `packages/taut-evolve/schema.taut:250-264`, `packages/taut-evolve/evolve_engine.taut:359-368,467-475,542-557`

The formal model explicitly rejects changing a required field without a default into an optional field under Forward or Full compatibility.

The operational checker only implements the opposite requiredness transition.

**Trigger:** Preserve a field's tag, name and type, changing only `required=true` to `required=false`, with no old default. Under Full mode, the formal predicate returns false while the operational checker produces `HotfixCompatible`.

**Fix:** Make the operational checker consume `field_pair_compat_code` directly. Enumerate all requiredness/default combinations across all three modes in parity tests.

### P1-04 — Pure-Taut compiler discards explicit loop strides

**Source:** `packages/taut-compiler/syntax/parser_stmt.taut:499-526`, `packages/taut-compiler/mir/lower_stmt.taut:405-419`

The parser successfully parses the `step` expression and discards its value through `Ok(_) => {}`. MIR lowering always increments by one.

**Trigger:**

```taut
var sum = 0
for i in 0..6 step 2 {
    sum += i
}
```

Expected sum is `6`. Lowered iteration produces `15`.

**Fix:** Preserve the stride in the statement AST and lower it into the loop increment, including the `continue` path.

### P1-05 — Pure-Taut compiler silently erases `defer`

**Source:** `packages/taut-compiler/syntax/parser_stmt.taut:612-631`, `packages/taut-compiler/mir/lower_stmt.taut:57-67,119-131`

The parser emits `StDefer` for both expression and block forms. Statement lowering has no corresponding arm. The wildcard returns success without emitting any instructions.

**Trigger:**

```taut
fn main() {
    defer println(2)
    println(1)
}
```

The deferred print is absent from MIR. Deferred resource cleanup is equally affected.

**Fix:** Maintain lexical cleanup stacks and emit deferred operations in reverse order on normal exit, return, break, and continue. Reject unsupported statements during lowering.

### P1-06 — Floating-point literals silently lower to integer zero

**Source:** `packages/taut-compiler/syntax/parser_primary.taut:13-24`, `packages/taut-compiler/verify/resolve_expr.taut:18-21`, `packages/taut-compiler/mir/lower_expr.taut:19-26,91-99`

The parser constructs `ExFloat`, and the verifier identifies its floating-point type. The lowerer has no `ExFloat` case and uses its catch-all `emit_const_int(0)`.

**Trigger:** Lowering the literal `3.5` produces an integer-zero instruction. A `println(3.5)` expression consequently selects the integer printing path at `lower_expr.taut:448-455`.

**Fix:** Implement typed float constants and remove the successful zero-valued fallback for unsupported expression kinds.

### P1-07 — Enum payload patterns match solely by variant tag

**Source:** `packages/taut-compiler/syntax/parser_pat.taut:232-262`, `packages/taut-compiler/mir/lower_match.taut:233-276`

The parser preserves nested payload patterns. The lowerer compares only the variant tag and optionally binds the first identifier. A literal or nested pattern inside the variant contributes no predicate.

**Trigger:**

```taut
match Some(7) {
    Some(0) => 10
    Some(_) => 20
    None => 30
}
```

The first arm tests only `Some`, incorrectly selecting `10`.

**Fix:** Recursively lower payload predicates after successfully matching the outer tag. Require explicit handling of every pattern kind.

### P1-08 — CUDA graph lowering substitutes RMSNorm for LayerNorm and Softmax

**Source:** `packages/taut-gpu/graph/graph_emit_gpu.taut:70-77,311-327`, `packages/taut-gpu/tile/tile_ir.taut:641-664`, `packages/taut-gpu/tile/tile_emit_c.taut:301-330,654-665`

All three operations map to `new_rmsnorm`. CUDA emission uses that tile representation directly.

The separate StableHLO implementation correctly subtracts the mean for LayerNorm at `packages/taut-gpu/graph/graph_emit_hlo.taut:264-283`.

**Trigger:** LayerNorm on `[2.0, 2.0]` with unit weights.

- LayerNorm produces `[0, 0]`.
- The emitted RMSNorm formula produces approximately `[1, 1]`.

Softmax additionally has a different operand contract.

**Fix:** Give each operation a distinct tile representation and backend implementation. Return an unsupported-operation error until each lowering is implemented.

### P1-09 — SQLite migration metadata failures omit rollback

**Source:** `packages/taut-web/migrations.taut:36-54`

The migration runner starts `BEGIN IMMEDIATE`, then explicitly rolls back only when migration SQL fails. Metadata insertion and `COMMIT` propagate errors through `?`, bypassing rollback.

The version-presence check also occurs before acquiring the transaction.

**Trigger:** A migration statement succeeds, but recording its version fails because the migration ledger already contains that version. The function returns `Err` without issuing rollback, leaving transaction cleanup to the caller.

**Fix:** Enclose all operations after `BEGIN` in a transaction guard. Recheck the migration version inside the transaction and roll back every unsuccessful exit.

### P1-10 — HTTP connection handles violate mandatory RAII ownership

**Source:** `std/net/http/http.taut:1423-1436,1493-1495`, `std/net/http/stream.taut:12-29,42-50`

`HttpConn` owns a raw descriptor and exposes an unconditional manual close. `HttpStream` owns a transport handle and exposes manual cleanup only. Neither implements `ops.Drop`.

The transport cleanup is substantive. `packages/taut-rt/http_pal.taut:686-705` closes the underlying pipe and frees associated allocations.

**Trigger:** Successfully open either handle and return from the owning function before calling `.close()`. No automatic transport cleanup occurs.

**Fix:** Introduce shared atomic close state, `is_open()`, and `ops.Drop`. Preserve the frozen public surface through an additive owning wrapper where necessary. `std/os/net/net.taut:269-293` provides an existing implementation pattern.

### P1-11 — Frozen API checker loses enum discriminants

**Source:** `packages/taut-compiler/syntax/parser_item_types.taut:261-274`, `packages/taut-pkg/api/extractor.taut:113-141`, `packages/taut-pkg/api/spec_types.taut:390-404`, `packages/taut-pkg/api/compat_checker.taut:77-86`

The syntax tree retains explicit discriminants. Extraction constructs `ApiEnumVariant` using only the ordinal index, name, and payload types. Canonical formatting also omits discriminants at `packages/taut-pkg/api/spec_format.taut:93-107`.

**Trigger:** Change `Ready = 1` to `Ready = 2` in an exported `@ffi.repr(UInt8)` enum, preserving declaration order and names. Both versions generate identical canonical API entries, and comparison is skipped.

**Fix:** Store resolved discriminants in the API model, serialize them deterministically, and classify changed values as ABI incompatibilities.

---

## 4. P2 — Medium edge cases and API/architecture debt

| ID | Source | Verified defect and minimal trigger | Recommended fix |
|---|---|---|---|
| P2-01 | `std/sync/sync.taut:157-196,229-264` | **Selection fairness resets on every call.** When both channels continuously contain data, `select2_recv_timeout` always consumes A. The N-way variant similarly favors index zero. | Preserve a round-robin cursor across selections. |
| P2-02 | `std/context/context.taut:98-107,223-228` | **Quadratic cancellation-chain construction.** Each child copies every ancestor flag. Building depth `N` performs `N(N-1)/2` ancestor copies. Depth 10,000 requires 49,995,000 copies. | Use shared immutable ancestry or another persistent representation. |
| P2-03 | `packages/taut-web/router.taut:135-143,179-181,270-279` | **Route parameter names depend on insertion order.** Register `/users/:id/profile` followed by `/users/:name/settings`. The second handler receives parameter `id`, so `param("name")` returns `None`. | Store capture names in the matched route's metadata. |
| P2-04 | `packages/taut-pkg/semver.taut:174-181,248-269,318-332` | **Distinct SemVer prereleases compare equal.** Parsing accepts numeric prerelease identifiers longer than 18 digits. Comparison converts their parse errors to zero. `1.0.0-1000000000000000000` consequently compares equal to `1.0.0-0`. | Compare numeric identifiers by digit count and lexical order. |
| P2-05 | `packages/taut-polyglot/emit_napi.taut:13-18,160-166,297-326,739-757` | **Generated TypeScript declarations disagree with N-API conversion.** `List[Float]` accepts `number[]` in declarations, but generated C requires a typed array. A `List[Int]` return falls through to integer boxing despite its declared array type. | Generate type declarations and both conversion directions from one ABI capability table. |
| P2-06 | `packages/taut-db/pool/pool.taut:27-39,47-55`, `packages/taut-db/postgres/postgres.taut:14-24`, `scripts/audit_hygiene.py:280-290` | **H10 enforcement gap and weak domain typing.** DB code directly calls `atomic_*` and `chan_new`. PostgreSQL frame tags and descriptors remain bare `Int`. The hygiene auditor explicitly exempts the entire DB and GPU packages. | Migrate to `std.sync` methods, add missing channel constructors, introduce nominal descriptors and `@ffi.repr` tags, and narrow exemptions to justified boundaries. |

One additional detail matters for P2-06. The pool's `atomic_load(..., 2)` uses `ORDER_RELEASE` according to `std/sync/sync.taut:5-9`. The current runtime maps that value to a sequentially consistent load at `packages/taut-rt/core/sync_core.taut:32-37`. This is an ordering API defect. The inspected implementation does not establish a stale-read failure.

---

## 5. Top-3 highest-ROI hardening actions

### 1. Introduce explicit lifecycle state machines for executors, pools, and connections

Address P0-01 through P0-03 and P1-09 through P1-10 together.

- Separate runnable-task scheduling from reactor polling.
- Track configured, live, idle, and leased connection counts.
- Require PostgreSQL response completion before connection reuse.
- Use idempotent resource guards and linear transaction completion tokens.

These changes directly address indefinite waits, incorrect query results, and abandoned resources.

### 2. Eliminate silent compiler and GPU lowering fallbacks

Address P0-04 and P1-04 through P1-08.

- Make unsupported syntax and graph operations return explicit errors.
- Require exhaustive handling of expression, statement, pattern, and graph-operation enums.
- Add differential fixtures comparing the Rust reference frontend with Pure-Taut MIR and comparing emitted GPU operations against scalar numerical references.

Prioritize non-unit loop strides, `defer`, nested payload patterns, constant-valued LayerNorm, and tensor dimensions crossing 256.

### 3. Make operational checks consume the same semantics as formal checks

Address P1-01 through P1-03 and P1-11.

- Reuse formal compatibility predicates directly in the production evolution engine.
- Bind lens evidence to exact schema transitions.
- Preserve numeric representability and enum discriminants through every serialization boundary.
- Add negative regression cases that require an explicit error for each unsupported or incompatible transformation.

**Final assessment:** I would block release of the affected executor, database pool, PostgreSQL client, and GPU graph emission paths until the four P0 findings are resolved. The Pure-Taut compiler also needs explicit rejection of unsupported constructs before its successful compilation result can reliably establish semantic fidelity.