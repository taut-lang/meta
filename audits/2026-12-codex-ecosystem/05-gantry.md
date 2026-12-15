# Gantry — Compiler and Runtime Code Review

**Reviewed revision:** `723ba9b` (`main`)  
**Method:** Strictly read-only static source inspection. No compiler invocations, builds, tests, or repository modifications. The triggers below are derived from the implementation and have not been executed.

## 1. Executive Verdict

- **Release recommendation — block production use for correctness-sensitive workloads.** Several legal Go programs can produce unchecked memory accesses, incorrect results, or deadlocks.
- **GC correctness is the highest architectural risk.** Interior pointers, pointer-keyed maps, buffered channels, and oversized shadow frames expose distinct ways to lose live objects.
- **Concurrency semantics have fundamental gaps.** Panic unwinding uses shared state across goroutines, cooperative channel operations can complete without synchronization, and some atomic operations are ordinary load/store sequences.
- **Compiler optimizations introduce silent miscompilations.** Bounds-check elimination, in-place append, assignment lowering, and method-value capture all have concrete counterexamples.
- **The verification boundary is incomplete.** The existing certificate verifier accepts incorrectly inferred bounds and performs redundant whole-function scans. Verified arithmetic helpers cannot establish the correctness of their callers' assumptions.

Go snippets omit `package main`, imports, and surrounding functions where obvious.

---

## 2. P0 — Critical Correctness / Miscompilation / Concurrency / GC Findings

### P0-01 — String indexing performs unchecked memory reads

**Source:** `mir/builder_expr.taut:765-769`

**Root cause:** String indexing loads the data pointer, adds the supplied index, and emits a byte load. It never loads the string length or emits a bounds guard. The adjacent slice implementation does both.

**Trigger**

```go
func get(s string, i int) byte {
    return s[i]
}
println(get("abc", 3))
```

Go requires an index-out-of-range panic. Gantry emits an out-of-bounds read.

**Fix:** Load the string length and invoke `emit_bounds_panic_guard` before pointer arithmetic, including negative indices.

### P0-02 — Bounds-check elimination permits out-of-bounds array writes

**Source:** `front/parser_stmt_expr.taut:699-706`, `mir/builder_genmeth.taut:1155-1158,1249-1255,1329-1345`, `mir/builder_expr.taut:686,713-731`, `mir/cert.taut:133-142`

**Root cause:** The loop mutation detector recognizes assignments whose LHS is directly an `Ident`. Parenthesized identifiers bypass that check. Actual lvalue lowering removes parentheses, so the assignment still changes the induction variable. The resulting incorrect interval is accepted by the certificate verifier.

**Trigger**

```go
var a [1]int
for i := 0; i < 1; i++ {
    (i) = 1
    a[i] = 42
}
```

The inferred interval remains `[0,0]`, allowing the bounds check to disappear even though the store uses index `1`.

**Fix:** Normalize lvalues before mutation analysis. Base elimination on binding identity and SSA definitions, and independently verify the provenance of each certified interval.

### P0-03 — Deferred `clear(slice)` corrupts memory

**Source:** `mir/builder_defer.taut:301-310,744-750,867-869`, `runtime/str_slice_map.taut:852-864`

**Root cause:** Open-coded deferred `clear` always calls `gantry_rt_map_clear`. A saved slice argument is a 24-byte slice header. The map implementation reads a control pointer at offset 32 and writes a tombstone count at offset 56.

**Trigger**

```go
func wipe(s []int) {
    defer clear(s)
}
a := []int{42}
wipe(a)
println(a[0])
```

The generated runtime call accesses memory outside the saved header and fails to implement slice clearing.

**Fix:** Dispatch deferred builtins using their resolved operand types. Reuse the ordinary builtin lowering logic with already-evaluated arguments.

### P0-04 — GC discards objects referenced through interior pointers

**Source:** `runtime/gc_collect.taut:188-205,518-528,596-612,729-761`, `mir/builder_expr.taut:849-856`

**Root cause:** The collector's membership table contains exact allocation payload addresses. Marking requires exact equality and rejects unaligned candidates. An interior pointer or subslice data pointer therefore cannot retain its containing allocation.

**Trigger**

```go
s := make([]int, 2)[1:]
s[0] = 42
runtime.GC()

t := make([]int, 2)
t[1] = 99
println(s[0])
```

The original backing allocation becomes collectible while `s` remains live. Same-class allocation reuse can overwrite its contents.

**Fix:** Implement allocation-base discovery using spans, page metadata, or an allocation interval index. Normalize interior pointers before marking.

### P0-05 — Pointer-keyed maps lose their keys during GC

**Source:** `mir/builder.taut:110-123`, `mir/builder_builtins.taut:174-181`, `runtime/str_slice_map.taut:325-328,366-374`, `runtime/gc_collect.taut:831-837`

**Root cause:** Pointer keys enter scalar key mode. All scalar key storage is allocated with `noscan = 2`, so the collector retains the key array but never traces pointers stored inside it.

**Trigger**

```go
m := make(map[*int]int)
m[new(int)] = 42
runtime.GC()
p := new(int)
println(m[p])
```

A recycled key address can make a newly allocated pointer incorrectly match the existing entry.

**Fix:** Pass key pointer metadata independently from the hash representation. Allocate scanned storage for pointer-bearing keys and clear removed pointer slots.

### P0-06 — Buffered channel contents are invisible to GC

**Source:** `runtime/goroutine_chan.taut:515-530,910-914`, `runtime/alloc_gc.taut:64-73`, `runtime/gc_collect.taut:614-661`

**Root cause:** Channel headers and buffers use raw `calloc` allocations. Neither is registered as a managed object or GC root. A pointer held exclusively inside a channel buffer is consequently unreachable to the marker.

**Trigger**

```go
c := make(chan *int, 1)
c <- new(int)
runtime.GC()

p := new(int)
*p = 99
q := <-c
println(p == q)
```

The object awaiting receipt is eligible for reclamation and address reuse.

**Fix:** Make channels GC-managed objects with element-type-aware scanning of occupied buffer slots and pending handoffs. Clear consumed pointer slots.

### P0-07 — GC silently drops roots after the 48th registration

**Source:** `mir/builder_gc_rtti.taut:14-15,343-364,414-448`, `mir/builder.taut:1165-1173,1193-1195`, `runtime/gc_collect.taut:245-246,626-639`

**Root cause:** The compiler returns immediately when `gc_frame_next_idx >= 48`. It emits no overflow frame, diagnostic, or alternative rooting mechanism. Registration indices are allocated cumulatively.

**Trigger**

```go
func f(a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,
       A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V *int) {
    live := new(int)
    *live = 42
    runtime.GC()
    println(*live)
}
```

The 48 parameters consume all registration positions. `live` receives none.

**Fix:** Compute frame size from actual root requirements, reuse dead slots, or chain overflow frames. Reject compilation if complete root coverage cannot be established.

### P0-08 — Dynamic defer argument packs are unrooted

**Source:** `mir/builder_defer.taut:259-291,374-395`, `runtime/iface_defer.taut:285-293`, `mir/builder_gc_rtti.taut:480-500`, `runtime/gc_collect.taut:614-661`

**Root cause:** Loop defers allocate managed argument packs and save their addresses in runtime defer storage. Global root registration covers Go globals, and the collector never scans active defer entries.

**Trigger**

```go
func f() {
    for i := 0; i < 1; i++ {
        defer println(i)
    }
    runtime.GC()
    x := make([]int, 3)
    x[0] = 99
    println(x[0])
}
```

The pending defer should print `0`. Its argument pack can be recycled before the epilogue reads it.

**Fix:** Trace all pending defer records, closure environments, active panic payloads, and saved pointer-bearing arguments as runtime-owned roots.

### P0-09 — Panic unwinding can jump into another goroutine's stack

**Source:** `mir/builder.taut:214,303-304`, `mir/builder_defer.taut:40-46`, `runtime/iface_defer.taut:97-116,153-163,173-187`, `backend/kova/kir_emit.taut:990-1019`

**Root cause:** Jump-buffer depth, jump-buffer pointers, panic records, and call depth reside in the single global `gantry_rt_state`. Native goroutines share this storage. A panic selects the globally most recent jump buffer irrespective of its owning thread.

**Trigger**

```go
func child(ready, stop chan int) {
    defer func() { recover() }()
    close(ready)
    <-stop
}

func parent() {
    defer func() { recover() }()
    ready := make(chan int)
    go child(ready, nil)
    <-ready
    panic("parent")
}
```

The child's jump buffer is registered after the parent's. The parent can execute `longjmp` using the child's stack context.

**Fix:** Move panic, recover, defer, call-depth, and unwind ownership into per-goroutine state, including native-thread and coroutine execution contexts. A global lock alone cannot make cross-thread `longjmp` valid.

### P0-10 — Cooperative channels fabricate successful sends and closed receives

**Source:** `runtime/goroutine_chan.taut:585-598,725-744,877-888,938-954`, `runtime/coro_sched.taut:349-357,537-547`, `mir/coro_lower.taut:225-231,949-969`

**Root cause:** When the cooperative scheduler has no runnable coroutine, channel wait loops execute `break`. A full buffered channel then accepts another write, while an empty open channel can return zero with `ok=false`.

**Trigger**

```go
func park(c chan int) { <-c }

go park(make(chan int))
c := make(chan int, 1)
c <- 1
c <- 2
println(len(c), cap(c))
```

With the coroutine path active, the second send can advance the count to `2` on a capacity-`1` channel.

**Fix:** Recheck the channel predicate after scheduler exhaustion. Park the caller or invoke deadlock detection. Commit a send or receive only when its actual channel precondition holds.

### P0-11 — A blocking `select` can rendezvous with itself and deadlock

**Source:** `runtime/goroutine_chan.taut:1038-1063,1136-1156,1177-1207`, `mir/builder_conc.taut:375-386,443-448`

**Root cause:** A blocking select registers every unbuffered receive in a shared receiver count. Its own send case sees that count, publishes a handoff, and waits for acknowledgment. No independent receiver exists to acknowledge it.

**Trigger**

```go
c := make(chan int)
ready := make(chan int)
close(ready)

select {
case <-ready:
case <-c:
case c <- 1:
case c <- 2:
}
```

The ready case guarantees progress under Go semantics. A send-first probe can instead block on the select's own registration.

**Fix:** Associate each waiter with a unique select operation. Exclude sibling cases from matching and atomically commit exactly one case before acknowledging a rendezvous.

### P0-12 — `sync/atomic.And*` and `Or*` lose concurrent updates

**Source:** `mir/builder_ext.taut:769-786,833-844`, `backend/kova/kir_emit.taut:881-914,943-971`

**Root cause:** The bodyless GOROOT atomic implementation emits ordinary `Load`, `BitAnd`/`BitOr`, and `Store` instructions. These operations lack atomic read-modify-write semantics.

**Trigger**

```go
var word uint64

func set(mask uint64) {
    atomic.OrUint64(&word, mask)
}

// Concurrently
go set(1)
go set(2)
```

Both operations can read zero and overwrite one another. After both finish, the required value is `3`.

**Fix:** Introduce sequentially consistent atomic AND/OR MIR operations or implement them with a CAS retry loop. Cover every supported width and return the previous value.

### P0-13 — Plan 9 bridge discards additional return values

**Source:** `mir/builder_closures.taut:437-459,470-475`, `backend/kova/p9_bridge.taut:173-184`, `mir/builder_genmeth.taut:93-109`

**Root cause:** The assembly wrapper examines only `fd.results[0]` and emits one scalar result. Ordinary Go multi-result callers interpret that returned word as the address of a tuple.

**Trigger**

```go
// Implemented in pair_amd64.s using ABI0.
func pair() (a, b uint64)

func main() {
    a, b := pair()
    println(a, b)
}
```

For an assembly implementation returning `(1, 2)`, the wrapper cannot represent the second result. The caller's tuple loads can dereference address `1`.

**Fix:** Construct the complete assembly result layout and marshal every result into Gantry's Go tuple representation. Reject unsupported signatures before KIR generation.

### P0-14 — Composite map keys silently collide after serialization truncation

**Source:** `mir/builder_expr.taut:877-887`, `runtime/sync_ext.taut:703-706,828-851,867-885`, `runtime/str_slice_map.taut:386-394`

**Root cause:** Composite keys receive a fixed 512-byte serialization buffer. Scalar fields consume eight bytes each. Once full, the serializer silently ignores additional fields. The map compares only serialized bytes.

**Trigger**

```go
var a, b [65]int
b[64] = 1

m := make(map[[65]int]int)
m[a] = 10
m[b] = 20
println(len(m), m[a], m[b])
```

Both keys serialize identically. Go requires `2 10 20`.

**Fix:** Use type-directed hash and equality functions, or dynamically size serialization buffers and reject incomplete serialization. Preserve full key identity independently of hash collisions.

---

## 3. P1 — High Spec-Compliance / Runtime / Perf Findings

### P1-01 — Three-index slicing ignores the maximum bound

**Source:** `front/parser_stmt_expr.taut:584-599`, `mir/builder_expr.taut:813-857`

**Root cause:** The parser stores `max_expr`, but lowering never evaluates it. Capacity is always `old_cap - lo`.

```go
a := []int{1, 2, 3}
s := a[0:1:1]
s = append(s, 9)
println(cap(s), a[1])
```

The append must allocate independent storage and preserve `a[1] == 2`. Gantry permits overwriting it.

**Fix:** Evaluate `max_expr` exactly once, enforce `0 <= lo <= hi <= max <= cap`, and compute `max - lo`.

### P1-02 — In-place append modifies the destination before evaluating arguments

**Source:** `mir/builder_stmt.taut:374-385`, `mir/builder_builtins.taut:222-243,255`

**Root cause:** The fast path publishes the new length or grown header before lowering the appended expressions.

```go
s := make([]int, 1, 2)
s = append(s, len(s))
println(s[1]) // Must be 1
```

The argument observes length `2`.

**Fix:** Evaluate and snapshot all arguments before changing the destination header or backing storage. Publish the result after evaluation succeeds.

### P1-03 — Indexed assignment evaluates operands repeatedly and in the wrong order

**Source:** `mir/builder_stmt.taut:453-484,609-618`, `mir/builder_expr.taut:696-699`

**Root cause:** RHS expressions are lowered first. The LHS base is then evaluated to detect maps and evaluated again by `lower_lvalue` for non-map indexing.

```go
func a() []int { print(1); return make([]int, 1) }
func b() int   { print(2); return 0 }
func c() int   { print(3); return 7 }

a()[b()] = c()
```

Go requires the calls in order `123`. The lowering emits calls in order `3112`.

**Fix:** Build an evaluated assignment-target representation containing the base, index, address, or map-key operands, and reuse it during commit.

### P1-04 — Parallel map assignment observes already-updated variables

**Source:** `mir/builder_go_spec.taut:727-732,748-754`, `mir/builder_stmt.taut:609-614`

**Root cause:** Map-index targets are left unevaluated until the assignment commit phase.

```go
i := 0
m := make(map[int]int)
i, m[i] = 1, 42
println(m[0], m[1]) // Must be 42 0
```

The second store evaluates `i` after it has become `1`.

**Fix:** Freeze the map reference and evaluated key alongside other LHS operands before performing any stores.

### P1-05 — Map increment and compound assignment evaluate keys twice

**Source:** `mir/builder_stmt.taut:155-170,491-494,532`, `mir/builder_expr.taut:904-907,938-940`

**Root cause:** Map lookup and insertion independently lower the original key expression.

```go
i := 0
next := func() int { i++; return i }
m := make(map[int]int)
m[next()]++
println(i, m[1]) // Must be 1 1
```

The lookup uses key `1`, while insertion uses key `2`.

**Fix:** Evaluate and normalize the key once. Pass the resulting key representation to both operations.

### P1-06 — Named return values are assigned sequentially

**Source:** `mir/builder.taut:1193-1203`, `mir/builder_stmt.taut:223-229`

**Root cause:** Each result expression is evaluated immediately before storing into its named return slot.

```go
func swap() (a, b int) {
    a, b = 1, 2
    return b, a
}
```

The first store changes `a` before the second expression reads it, producing `(2,2)`.

**Fix:** Evaluate all return operands into independent temporaries, then assign result slots and enter the defer epilogue.

### P1-07 — Array range iterates mutable source storage

**Source:** `mir/builder_expr.taut:82-86`, `mir/builder_stmt.taut:867-875,972-975,992-1003`

**Root cause:** Aggregate identifier lowering returns the variable's address. Range retains this address and reloads elements from the original array on each iteration.

```go
a := [2]int{1, 2}
for i, v := range a {
    if i == 0 { a[1] = 9 }
    println(v)
}
```

Go prints `1, 2`. The generated loop can print `1, 9`.

**Fix:** Snapshot array-valued range expressions. Preserve reference semantics for pointer-to-array and snapshot the header for slice ranges.

### P1-08 — Map growth during iteration invalidates the iteration cursor

**Source:** `runtime/str_slice_map.taut:192-200,487-518,530-540,868-903`, `runtime/map_match.taut:62-66`

**Root cause:** Iteration stores a physical slot cursor. Every call subsequently reloads the current table. Rehashing moves entries to different slots, and even updating an existing key can trigger rehash before lookup.

```go
m := make(map[string]int)
for _, k := range []string{
    "a","f","b","c","d","e","g",
    "h","i","j","k","l","m","n",
} {
    m[k] = 1
}

n := 0
for k := range m {
    if k == "a" { n++ }
    m[k] = 2
}
println(n) // Must be 1
```

At the initial 14-entry threshold, updating the first entry grows the table from two to four groups. Under the implemented hash, `"a"` moves from group 0 to group 2, allowing it to be visited twice.

**Fix:** Preserve iterator state across growth using an old-table reference and current-table lookup, or snapshot keys and validate their continued existence before yielding.

### P1-09 — Go 1.22 loop-variable capture handles only single-variable initializers

**Source:** `mir/builder_stmt.taut:753-763,779-807,830-848`, `mir/builder_closures.taut:60-78`

**Root cause:** Per-iteration boxing requires `len(is_n.lhs_list) == 1`. Multiple variables declared by a `for` initializer consequently share their original cells.

```go
var f func() int
for i, j := 0, 1; i < j; i++ {
    f = func() int { return i }
}
println(f()) // Must be 0
```

The captured variable is incremented to `1`.

**Fix:** Create fresh cells for every captured variable declared by the initializer, with the correct transition before the post statement.

### P1-10 — Promoted value-receiver method values retain mutable storage

**Source:** `mir/builder_ext.taut:68-71,278-294,313-326`

**Root cause:** Direct aggregate value receivers are copied. Promoted receivers instead retain the resolved embedded-field address, even for value-receiver methods.

```go
type T struct{ N int }
func (t T) Get() int { return t.N }
type S struct{ T }

s := S{T{1}}
f := s.Get
s.N = 9
println(f()) // Must be 1
```

The bound method reads the mutated embedded receiver.

**Fix:** Resolve the promoted receiver first, then apply ordinary receiver snapshot rules using the declaring receiver type.

### P1-11 — Array equality compares representation bytes

**Source:** `mir/builder_float.taut:1137-1144,1266-1273`, `runtime/str_slice_map.taut:69-84`

**Root cause:** Every array comparison uses bytewise string equality. This bypasses element-specific equality, including interface comparability checks.

```go
var a [1]any
a[0] = []int{1}
println(a == a)
```

Go must panic when comparing the dynamically uncomparable slices. The runtime equality helper immediately returns true for identical addresses.

**Fix:** Generate element-wise equality for arrays unless the element type is proven safe for representation equality. Short-circuit at the first unequal element.

### P1-12 — Shadowing the predeclared `nil` breaks interface comparisons

**Source:** `mir/builder_expr.taut:69-85`, `mir/builder_float.taut:1161-1173,1289-1293`

**Root cause:** The compiler interprets identifiers spelling `nil` before resolving local bindings. Equality lowering also recognizes nil by token spelling.

```go
var p *int
var x any = p
nil := p
println(x == nil) // Must be true
```

Here `nil` denotes a typed local pointer. Gantry uses the untyped-nil comparison path and tests whether the interface tag is zero.

**Fix:** Resolve predeclared identifiers through lexical scope and carry the resolved untyped-nil identity into MIR.

### P1-13 — A nil dereference can bypass the enclosing defer and recover

**Source:** `front/parser_stmt_expr.taut:461-466`, `mir/builder_defer.taut:28-50,671-685,699`, `mir/builder_expr.taut:34-36`

**Root cause:** The parser represents dereference as `ExprKind.Star`. The defer panic analysis checks for `ExprKind.Unary` with operator `Star`. A function containing one defer and a plain dereference can therefore omit its panic-catching frame.

```go
func f(p *int) {
    defer func() { println(recover() != nil) }()
    _ = *p
}
f(nil)
```

The dereference emits a panic guard, but the enclosing recovery frame is absent.

**Fix:** Include `ExprKind.Star` in panic-effect analysis. Prefer deriving panic capability from emitted operations to avoid AST classification drift.

### P1-14 — Loop defers silently discard methods and `close`

**Source:** `mir/builder_defer.taut:258-291,390-409,449-466`

**Root cause:** The dynamic defer thunk handles closure and identifier callees. Selector callees fall through to an empty return, and `close` is explicitly excluded without alternative handling.

```go
func f(c chan int) {
    for i := 0; i < 1; i++ {
        defer close(c)
    }
}
c := make(chan int)
f(c)
_, ok := <-c
println(ok)
```

The channel remains open. Deferred method calls such as `defer mu.Unlock()` have the same missing-dispatch problem inside loops.

**Fix:** Share a typed deferred-call representation between dynamic and open-coded paths, including receiver evaluation, builtin dispatch, and argument conversion.

### P1-15 — Fixed-depth defer and panic stacks silently overflow

**Source:** `runtime/iface_defer.taut:97-108,111-116,285-294`, `mir/builder_defer.taut:42-46,289-292`

**Root cause:** Dynamic defer registration stops at 128 entries. Panic jump registration stops at 64 entries, while subsequent pops still decrement the recorded depth.

```go
func f() (n int) {
    for i := 0; i < 129; i++ {
        defer func() { n++ }()
    }
    return
}
```

The 129th defer is discarded. Deep recursive panic handlers similarly lose registration integrity.

**Fix:** Use growable per-goroutine stacks. Make registration failure explicit and preserve strict push/pop pairing.

### P1-16 — `sync.Once.Do` deadlocks after a recovered panic

**Source:** `mir/shim_sync_conc.taut:565-580,743-757`, `runtime/goroutine_chan.taut:1400-1425`

**Root cause:** `once_begin` writes the running state. Completion executes only after the indirect callback returns normally. Panic unwinding skips the completion transition.

```go
var once sync.Once
func() {
    defer func() { recover() }()
    once.Do(func() { panic("failed") })
}()
once.Do(func() { println("unexpected") })
```

Go considers the first call complete. Gantry's second call waits indefinitely on state `1`.

**Fix:** Guarantee the completion transition during both ordinary return and panic unwinding, then propagate the original panic.

### P1-17 — Finalizers execute synchronously inside `runtime.GC()`

**Source:** `mir/shim_reflect_json.taut:22-26`, `mir/builder_reflect.taut:925-946`, `runtime/gc_collect.taut:703-707`

**Root cause:** Explicit GC directly invokes a generated finalizer-draining loop on the collecting goroutine. A blocking finalizer can prevent `runtime.GC()` from returning.

```go
done := make(chan int)
func() {
    p := new([64]byte)
    runtime.SetFinalizer(p, func(*[64]byte) {
        done <- 1
    })
}()
runtime.GC()
<-done
```

Once queued, this finalizer waits for a receiver that cannot run until collection returns.

**Fix:** Run finalizers on a dedicated runtime goroutine and root the active callback and object until invocation finishes.

### P1-18 — Small allocation workloads never trigger automatic GC

**Source:** `runtime/gc_collect.taut:402-414,477-481,490-499`

**Root cause:** `rt_gc_maybe_collect` immediately returns whenever an individual allocation is smaller than 8 KiB, regardless of accumulated allocation debt.

```go
var sink []byte
for i := 0; i < 1_000_000; i++ {
    sink = make([]byte, 4096)
}
```

This loop generates approximately 3.8 GiB of allocation traffic while retaining only one slice. None of these allocations initiates automatic collection.

**Fix:** Charge allocation debt on every allocation. Amortize threshold checks through TLAB refills or periodic checks independent of individual object size.

### P1-19 — Negative runtime shift counts silently produce values

**Source:** `mir/builder_expr.taut:426-428,524-557`

**Root cause:** Shift lowering uses an unsigned width comparison. Negative signed counts enter the oversized-shift path, producing zero or sign fill without panicking.

```go
func shift(n int) int { return 1 << n }
println(shift(-1))
```

Go requires a negative-shift-count panic.

**Fix:** Emit a signed negative-count check before width handling. Reuse the same lowering for compound shifts.

### P1-20 — Narrow unary integer operations retain incorrect upper bits

**Source:** `mir/builder_expr.taut:326-334,343-345`, `backend/kova/kir_emit.taut:660,667-670`, `mir/builder_call.taut:935-964`

**Root cause:** Unary negation and complement emit 64-bit operations without normalizing narrow integer results. Widening conversions can preserve those incorrect bits.

```go
func complement(x uint8) uint64 {
    return uint64(^x)
}
println(complement(0)) // Must be 255
```

The emitted complement produces all 64 bits set.

**Fix:** Apply type-width normalization immediately after unary arithmetic, using the same masking and sign-extension rules as binary arithmetic.

### P1-21 — A shadowed package constant changes runtime division

**Source:** `mir/rodata.taut:65-72`, `mir/builder_expr.taut:560-561`, `mir/builder_gc_rtti.taut:872-875,893-904`

**Root cause:** The division optimization resolves constant identifiers through the package constant table without consulting local bindings. A presumed divisor of `-1` replaces division with negation.

```go
const divisor = -1

func divide(x, divisor int) int {
    return x / divisor
}
println(divide(12, 3)) // Must be 4
```

The optimization emits `-x`, producing `-12`.

**Fix:** Require resolved constant bindings for all constant-driven optimizations. Share scope-aware constant evaluation across lowering and guard elimination.

### P1-22 — Missing identifiers and bodyless functions silently become zero

**Source:** `front/checker_body.taut:252-265,392-394`, `mir/builder_expr.taut:219-230`, `mir/builder_call.taut:442-452`, `mir/builder_ext.taut:872-900`

**Root cause:** Unresolved identifiers and non-callable expressions fall back to integer zero. Unrecognized bodyless functions receive synthesized zero-returning implementations. Aggregate fallback implementations additionally return addresses of stack allocations.

```go
func missing() int

func main() {
    println(missing())
}
```

Without a corresponding implementation, this must fail compilation or linking. Gantry synthesizes a successful zero return.

**Fix:** Require successful symbol resolution and explicit intrinsic registration. Produce source-located diagnostics for unsupported declarations and expressions.

### P1-23 — Package initialization misses dependencies through functions

**Source:** `front/pkg_dag.taut:206-242,293-316`, `mir/builder_go_spec.taut:760-772,793-808`, `mir/builder.taut:933-953`

**Root cause:** Both dependency analyses inspect initializer expressions without following references through called function bodies.

```go
var a = readB()
var b = value()

func readB() int { return b }
func value() int { return 42 }

func main() { println(a) }
```

Go initializes `b` before `a`. The implemented analysis cannot discover that dependency and can initialize `a` to zero.

**Fix:** Construct a package-level dependency graph including transitive references through function and method bodies. Select the earliest ready declaration in source order.

---

## 4. P2 — Medium Edge Cases & Architectural Debt

### P2-01 — Escape certificate verification is quadratic

**Source:** `mir/passes.taut:1238-1265`, `mir/cert.taut:111-129,189-193`, `cmd/gantry/main.taut:58`

**Root cause:** Escape analysis already builds a set of escaped values. Certificate verification subsequently scans every instruction once per certified allocation. With `A` certified allocations and `I` instructions, verification costs `O(A × I)`.

```go
func f(x int) int {
    a := x + 1
    b := x + 2
    c := x + 3
    return a + b + c
}
```

Scaling this pattern to generated functions with many surviving local slots creates quadratic verification work.

**Fix:** Independently build the verifier's escape-use index in one pass, then validate each certificate in constant time.

### P2-02 — Ordinary slice clearing allocates a full-sized temporary buffer

**Source:** `mir/builder_builtins.taut:404-419`, `runtime/rt_exports.taut:29-31`

**Root cause:** Slice clearing allocates a zero-filled buffer, copies it over the destination, then frees it. The runtime already exposes an in-place zeroing operation.

```go
s := make([]byte, 64<<20)
for i := 0; i < 100; i++ {
    clear(s)
}
```

Each iteration requests an unnecessary 64 MiB temporary allocation.

**Fix:** Call `gantry_rt_zero_bytes` directly, with appropriate pointer-clearing semantics for managed elements.

### P2-03 — Invalid binary and octal literals pass lexical validation

**Source:** `front/lexer.taut:179-195,645-674`, `front/parser_stmt_expr.taut:637-642`

**Root cause:** Binary and octal scanning accepts all decimal digits. Integer parsing accumulates those digits without checking that each is smaller than the base.

```go
println(0b102)
println(0o89)
```

Both literals require compilation errors.

**Fix:** Validate base-specific digits, required digit counts, and underscore placement during lexing.

### P2-04 — Raw strings preserve carriage returns that Go discards

**Source:** `front/lexer.taut:272-299`, `front/parser_stmt_expr.taut:651-655`, `mir/builder_expr.taut:59-65`

**Root cause:** Raw literal text is copied verbatim into the token, including carriage returns.

```go
println(len(`a
b`))
```

With a physical CRLF between `a` and `b`, Go requires length `3`. Gantry preserves both line-ending bytes.

**Fix:** Remove carriage-return bytes from the raw literal value while retaining original source positions for diagnostics.

### P2-05 — Plan 9 file filtering drops transitive assembly dependencies

**Source:** `backend/kova/p9_bridge.taut:114-144,189-195`

**Root cause:** The translator skips assembly files unless their source contains a directly reachable Go bridge name. It does not compute reachability through assembly-only helper functions or data references.

```go
func transform(x uint64) uint64
println(transform(42))
```

If `transform.s` calls `·helper` implemented exclusively in `helper.s`, and that second file contains no bridged Go symbol, Gantry skips the dependency.

**Fix:** Translate the complete selected assembly package or build an assembly symbol-reference graph before filtering files.

---

## 5. Top-3 Highest-ROI Engineering Improvements

| Priority | Improvement | Engineering action |
|---|---|---|
| **1** | **Establish GC ownership and root completeness** | Implement interior-pointer resolution, dynamically sized root frames, typed channel/map scanning, runtime-owned roots, and allocation-debt-based collection. Make missing root coverage a compilation error. |
| **2** | **Unify expression, assignment, and deferred-call lowering** | Introduce evaluated lvalues, immutable operand snapshots, resolved bindings, typed builtin operations, and a shared integer-width normalization mechanism. Remove zero-producing unsupported fallbacks. |
| **3** | **Make concurrency state goroutine-local and synchronization explicit** | Give each goroutine its own unwind state. Implement select ownership and atomic commitment, predicate-preserving channel waits, panic-safe `Once`, and genuine atomic read-modify-write operations. |

**Recommended acceptance gate:** Convert the triggers above into differential regression cases, prioritizing memory safety and synchronization. Extend certificate verification to establish the origin and validity of inferred facts, particularly bounds and escape assumptions.

**Review limitation:** These findings are source-verified against Gantry's implementation. No executable behavior, benchmark measurements, or external Kova/p9ir register-allocation behavior was tested. I have excluded speculative register-clobber and backend defects that could not be established from the inspected source.