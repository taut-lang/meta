# Pivot — Python 3.14t compiler and runtime review

**Reviewed revision:** `a8e95795277be5a86ccff5ee63d7d853cafdb8ea`

**Method:** Strictly read-only source inspection. No compiler, interpreter, build, benchmark, or test execution. No repository changes. The Python snippets below are source-derived regression cases, not experimentally reproduced results. JIT findings assume successful native compilation with Kova available.

## 1. Executive Verdict

- **I would block a production release.** Several ordinary Python programs silently produce incorrect results, including positive arbitrary-precision integers evaluating as false, closures capturing the wrong arguments, and dictionary keys violating numeric equality.
- **Free-threading is unsound.** The VM bypasses container synchronization, biased reference counting loses reclamation opportunities, and the thread registration table can assign multiple live threads the same slot.
- **JIT execution changes program semantics.** Integer narrowing, missing invalidation guards, incorrect result boxing, and replay of committed mutations during deoptimization are independently visible in production lowering paths.
- **Exception and suspension handling needs a unified frame model.** Cleanup state is lost across suspension, control-flow transfers bypass cleanup, and exception causes are discarded.
- **The existing verification does not establish end-to-end correctness.** Several defects occur where production code bypasses a correctly implemented helper or violates the assumptions under which a lower-level operation is valid.

---

## 2. P0 — Critical Correctness / Miscompilation / Concurrency / Memory Findings

### P0-01 — Concurrent list access bypasses synchronization

**Source:** `vm/vm.taut:234-257`, `vm/vm.taut:879-886`, `vm/vm.taut:920-929`, `runtime/containers.taut:35-66`, `runtime/containers.taut:77-93`

**Root cause:** The optimized list iterator, subscript load, and subscript store directly access the backing array without acquiring the list mutex. Concurrent `append()` can reallocate that array under its mutex. A reader can retain the previous array address or increment an element's reference count after another thread has replaced it.

The immediately adjacent dictionary paths explicitly check `CTRL_ACTIVE_THREADS`. These list paths do not.

**Minimal Python trigger** — scheduling-dependent.

```python
import threading

xs = [1, 2, 3, 4]
t = threading.Thread(target=xs.append, args=(5,))
t.start()
v = xs[0]
t.join()
```

**Recommended fix:** Route shared list reads and writes through `py_list_get` and `py_list_set`. Implement a locked iterator step that acquires an owned element reference before releasing the lock. Restrict raw-array specialization to proven exclusive access.

### P0-02 — Dictionary equality callbacks can deadlock a single thread

**Source:** `runtime/containers.taut:446-463`, `runtime/containers.taut:800-806`, `runtime/fmt.taut:375-390`, `runtime/mem.taut:726-737`, `vm/ops.taut:466-467`

**Root cause:** `py_dict_contains()` acquires the dictionary's non-reentrant mutex. Collision resolution invokes `py_val_eq()`, which can execute arbitrary Python `__eq__` methods while that mutex remains held.

**Minimal Python trigger:**

```python
class K:
    def __hash__(self):
        return 1

    def __eq__(self, other):
        return 0 in d

d = {K(): 1}
print(K() in d)
```

The nested membership operation attempts to acquire the same mutex.

**Recommended fix:** Retain the candidate key, release the mutex before invoking Python equality, then reacquire it and validate the dictionary version and entry identity. Restart the probe if mutation occurred.

### P0-03 — Biased reference counting leaks cross-thread ownership transfers

**Source:** `runtime/mem.taut:872-881`, `runtime/mem.taut:911-932`, `runtime/mem.taut:1093-1124`, `runtime/containers.taut:110-117`, `runtime/objects.taut:992-1005`

**Root cause:** A non-owner decrement subtracts from the shared counter. Reclamation occurs only when `REF_SHARED_MERGED` is already set. No code queues an unmerged object with a negative shared count for reconciliation with its owner.

**Minimal Python trigger:**

```python
import threading

items = [[]]
t = threading.Thread(target=items.pop)
t.start()
t.join()
```

The inner list initially has one owner-local reference. `pop()` transfers that reference to the worker. The worker discards its return value, leaving local count `1`, logical shared count `-1`, and total count `0`. The merged flag remains unset.

**Recommended fix:** Implement the queued-to-merged transition for negative shared counts, including owner notification and owner-exit reconciliation. Alternatively, use an atomic total reference count until biased ownership transfer is complete.

### P0-04 — Full QSBR table silently aliases live threads

**Source:** `abi/core.taut:16`, `runtime/mem.taut:650-683`, `runtime/mem.taut:702-714`, `runtime/mem.taut:766-788`

**Root cause:** After probing all 256 slots unsuccessfully, `tid_slot_idx_c()` returns the initial hash index `h` regardless of its owner. That slot contains both reclamation state and exception state. Thread exit subsequently clears the selected slot unconditionally.

**Minimal Python trigger** — requires successful creation of all workers.

```python
import threading

gate = threading.Barrier(257)
ts = [threading.Thread(target=gate.wait) for _ in range(256)]
for t in ts:
    t.start()
gate.wait()
for t in ts:
    t.join()
```

The parent and workers require 257 simultaneously active registrations.

**Recommended fix:** Return an explicit registration failure or dynamically expand the table. Reserve a unique slot before publishing a worker as active, and verify ownership during deregistration.

### P0-05 — JIT deoptimization repeats already committed mutations

**Source:** `jit/py_tier2_lower.taut:46-57`, `jit/py_tier2_lower.taut:726-730`, `jit/py_tier2_lower.taut:794-808`, `jit/py_tier2.taut:376-380`, `vm/call.taut:884-885`, `vm/call.taut:983`

**Root cause:** Native code writes directly into Python containers. A later failed guard returns a deoptimization flag, causing the VM to execute the entire function again from its beginning. No rollback or continuation is provided.

**Minimal Python trigger:**

```python
def f(a, i):
    a[0] += 1
    return a[i]

for _ in range(4):
    f([0], 0)

a = [0]
print(f(a, -1), a)
```

Expected `1 [1]`. The native store commits `1`, the unsigned index guard rejects `-1`, and interpreter replay increments the element again.

The OSR implementation has the same underlying problem at `jit/py_osr.taut:687-693` and `jit/py_osr.taut:964-969`.

**Recommended fix:** Initially prohibit deoptimization after externally observable stores unless all subsequent guards have been proven. Implement bytecode-PC continuation with reconstructed locals, stack, iterator state, and ownership.

### P0-06 — Specialized multiplication and native arithmetic violate arbitrary-precision integers

**Source:** `vm/vm.taut:155-164`, `vm/vm.taut:494-497`, `runtime/bigint_complex.taut:893-900`, `jit/py_tier2_lower.taut:624-628`, `jit/py_osr.taut:596-600`

**Root cause:** The generic multiplication helper promotes large operands to arbitrary precision. Quickened `OP_MUL_INT` directly multiplies two signed 48-bit values in a 64-bit host integer. Tier-2 and OSR explicitly emit wrapping 64-bit arithmetic.

**Minimal Python trigger:**

```python
def square(x):
    return x * x

square(2)
print(square(1 << 40))
```

The correct result is `1208925819614629174706176` (`2**80`). Both operands fit SmallInt48, while their product exceeds signed 64-bit capacity.

For native compilation:

```python
for _ in range(4):
    square(2)

print(square(1 << 40))
```

The wrapping native multiplication produces zero.

**Recommended fix:** Reuse `py_int_mul_safe` in the VM specialization. Emit checked arithmetic with overflow exits for native addition, subtraction, multiplication, negation, and integer powers.

### P0-07 — Native integer list stores silently truncate to 48 bits

**Source:** `jit/py_tier2_lower.taut:794-808`, `jit/py_tier2_oop.taut:305-314`, `runtime/val.taut:44-60`

**Root cause:** Native list and instance-field stores mask the result with `281474976710655` and attach the SmallInt48 tag. There is no check that the incoming integer fits the signed payload.

**Minimal Python trigger:**

```python
def put(a, x):
    a[0] = x
    return a[0]

for _ in range(4):
    put([0], 1)

a = [0]
print(put(a, 1 << 48))
```

Expected `281474976710656`. The emitted masking operation produces zero.

**Recommended fix:** Guard the signed 48-bit range before every immediate integer store. Box larger values through the runtime and preserve the normal reference ownership protocol.

### P0-08 — Positive arbitrary-precision integers are false

**Source:** `runtime/fmt.taut:13-15`, `runtime/bigint_complex.taut:74-85`, `runtime/bigint_complex.taut:144-147`, `runtime/builtins.taut:331-334`

**Root cause:** `py_val_truthy()` reads offset `48` of `KIND_INT_MP`. That field stores the sign, with zero representing a positive number. The magnitude length is stored at `OFF_OB_SIZE`.

**Minimal Python trigger:**

```python
x = 1 << 80
print(bool(x))
print(x or 7)
```

Expected `True` and `2**80`. Pivot's truthiness branch selects `False` and `7`.

**Recommended fix:** Call the already implemented `py_bigint_truthy(v)`.

### P0-09 — Equal numeric dictionary keys produce different hashes

**Source:** `runtime/fmt.taut:78-91`, `runtime/fmt.taut:204-207`, `runtime/containers.taut:447-463`

**Root cause:** `True` hashes to `2`, while integer `1` uses multiplicative hashing. Equality treats them as equal integers. Dictionary probing checks hash equality before invoking value equality.

**Minimal Python trigger:**

```python
d = {True: "a", 1: "b"}
print(len(d), d[True])
```

Expected `1 b`. The two keys occupy distinct entries.

**Recommended fix:** Centralize numeric hashing across booleans, integers, floats, complex numbers, and other numerically equal types. Enforce `a == b` implies `hash(a) == hash(b)`.

### P0-10 — Lambda capture order swaps parameter values

**Source:** `compiler/compile.taut:154-162`, `compiler/compile.taut:219-225`, `compiler/compile.taut:246-250`, `compiler/compile.taut:984-986`, `compiler/compile.taut:1405-1417`, `vm/vm_helpers.taut:795-803`

**Root cause:** Lambda discovery appends captured parameters in discovery order. The compiler subsequently encodes captured parameters as a bitmask, losing the mapping between local slots and cell indices. The VM initializes cells in ascending parameter-slot order.

**Minimal Python trigger:**

```python
def outer(a, b):
    f = lambda: b
    g = lambda: a
    return f(), g()

print(outer(10, 20))
```

Expected `(20, 10)`. The compiler creates cell order `[b, a]`, while the VM populates it with `[10, 20]`.

The same representation excludes captured parameter slots numbered 30 and above.

**Recommended fix:** Store an explicit local-slot-to-cell-index mapping in the code object. Freeze symbol and cell layout before emitting any bytecode.

### P0-11 — Module attribute inline caches survive reassignment

**Source:** `vm/vm.taut:270-278`, `vm/vm.taut:810-823`, `runtime/attr_ops.taut:421-423`

**Root cause:** The cache stores the module pointer and attribute value. Cache hits check only module identity. Module assignment updates its dictionary without invalidating the cache or changing a checked version.

**Minimal Python trigger:**

```python
import sys

sys.answer = 1

def read():
    return sys.answer

print(read())
sys.answer = 2
print(read())
```

Expected `1` then `2`. The second load reuses the cached `1`.

**Recommended fix:** Guard against the module dictionary's mutation version. Establish explicit ownership for cached values and synchronize cache publication and invalidation across threads.

### P0-12 — Generator suspension loses active context managers

**Source:** `vm/vm.taut:63-68`, `vm/vm.taut:656-667`, `vm/vm.taut:1329-1342`, `vm/vm.taut:1393-1394`, `runtime/objects.taut:756-785`

**Root cause:** The VM preserves the exception-handler stack across `yield`, but recreates an empty context-manager stack on every resume. The previous `with_buf` is freed even when execution suspends.

**Minimal Python trigger:**

```python
import threading

lock = threading.Lock()

def g():
    with lock:
        yield 1

list(g())
print(lock.locked())
```

Expected `False`. The resumed `OP_END_WITH` sees `with_sp == 0` and never performs the release.

**Recommended fix:** Persist the context-manager stack in generator and coroutine frames, including owned exit callables. Unwind exactly once on exhaustion, exception, or closure.

---

## 3. P1 — High Spec-Compliance / Runtime / Perf Findings

### Compiler and JIT

| ID | Source and root cause | Minimal Python trigger | Recommended fix |
|---|---|---|---|
| **P1-01** | `jit/py_tier2_lower.taut:510-517`, `jit/py_tier2_lower.taut:719`, `jit/py_tier2.taut:337-342` — `None`, boolean constants, and comparisons become native integers. Return boxing loses their Python types. | `f = lambda: None` followed by `print([f() is None for _ in range(5)])`. Native calls return integer zero. | Preserve distinct `None` and boolean result types throughout inference, IR, and boxing. |
| **P1-02** | `jit/py_tier2.taut:256-259`, `jit/py_tier2.taut:322-323`, `runtime/types.taut:149-150`, `runtime/bigint_complex.taut:118-129` — the integer entry guard accepts arbitrary-precision values, then narrows them to 64 bits. | `f = lambda x: x` followed by `print([f(1 << 80) for _ in range(5)])`. | Reject values outside signed 64-bit range before native entry. Apply the same checks to constants. |
| **P1-03** | `jit/py_tier2_lower.taut:610-623`, `jit/py_tier2_lower.taut:8-38` — true division emits `K_OP_FDIV` without a zero-divisor guard. | `f = lambda x: 1 / x` followed by `[f(x) for x in (1, 1, 1, 0)]`. Python requires `ZeroDivisionError`. | Emit a zero check, including negative zero, with a Python exception exit. |
| **P1-04** | `jit/py_tier2_lower.taut:821-836`, `jit/py_tier2_lower.taut:950-962` — builtin specialization is selected by name, ignoring Python global bindings. | `abs = lambda x: 99` then `f = lambda x: abs(x)` and `print([f(-2) for _ in range(5)])`. | Resolve and guard the actual callable identity and namespace versions. |
| **P1-05** | `jit/py_tier2_lower.taut:459-465`, `jit/py_tier2_lower.taut:521-527` — native locals start at numeric zero, with no unbound-state check. | See below. | Perform definite-assignment analysis or maintain an initialized-slot bitmap. |
| **P1-06** | `jit/py_osr.taut:823-828`, `jit/py_osr.taut:971-997`, `vm/vm.taut:205-210` — OSR writes its final iterator cursor into the environment, but the caller discards it without updating the Python iterator. | `it = iter(range(100))` then `for i in it: pass` followed by `print(next(it, -1))`. Expected `-1`. | Commit iterator position on successful OSR completion and retain resumable positions on deoptimization. |

**P1-05 trigger:**

```python
def f(flag):
    if flag:
        x = 42
    return x

for _ in range(4):
    f(1)

print(f(0))  # Must raise UnboundLocalError
```

### P1-07 — JIT instance guards ignore class and MRO changes

**Source:** `jit/py_tier2_oop.taut:79-93`, `jit/py_tier2_oop.taut:213-225`, `jit/py_tier2_lower.taut:872-877`, `runtime/attr_ops.taut:425-428`

**Root cause:** Shape construction checks for descriptors once. Subsequent validation checks class identity, instance dictionary shape, and field types. Installing a descriptor on the class or a base class leaves these checks satisfied.

```python
class A:
    pass

class B(A):
    pass

b = B()
b.x = 1

def read(o):
    return o.x

for _ in range(4):
    read(b)

A.x = property(lambda self: 99)
print(read(b))  # Must return 99
```

**Recommended fix:** Track class and MRO dependency versions in shape descriptors. Invalidate specialized field access when any participating class changes.

### Python semantics and object model

| ID | Source and root cause | Minimal Python trigger | Recommended fix |
|---|---|---|---|
| **P1-08** | `front/lexer.taut:86-96` — decimal fractions are accumulated using repeated binary floating-point multiplication. The literal `0.3` is constructed as `3 * 0.1`. | `print(0.3 == 0.1 + 0.2)` must print `False`. | Use correctly rounded decimal-to-binary conversion. |
| **P1-09** | `vm/ops.taut:93-100` — floating-point floor division uses `floor(a/b)` and modulo uses subtraction of the rounded product. | `print(1.0 // 0.1, 1.0 % 0.1)` should produce `9.0` and approximately `0.09999999999999995`. | Implement a shared floating-point divmod helper with remainder, sign, and quotient correction. |
| **P1-10** | `runtime/builtins.taut:734-753`, `runtime/types.taut:139-159` — builtin `divmod()` converts floating-point operands through `py_as_int`, which returns zero for floats. | `divmod(7.0, 3.0)` should return `(2.0, 1.0)` instead of raising division by zero. | Dispatch using numeric operand types and reuse the corrected divmod helper. |
| **P1-11** | `runtime/fmt.taut:232-234`, `runtime/fmt.taut:484-490` — mixed integer/float comparisons narrow the integer to binary64. | `print(9007199254740993 == 9007199254740992.0)` must print `False`. | Implement exact integer-versus-float comparison using exponent and significand decomposition. |
| **P1-12** | `compiler/compile.taut:565-594`, `vm/ops.taut:157-164`, `runtime/containers.taut:198-225` — augmented assignment emits ordinary binary operations. List addition creates a new object. | `a = []; b = a; a += [1]; print(b)` must print `[1]`. | Introduce in-place opcodes with `__iadd__` and equivalent protocol dispatch before binary fallback. |
| **P1-13** | `compiler/compile.taut:1338-1354`, `compiler/compile.taut:1366-1378` — generator expressions eagerly construct lists. Comprehension targets write into the enclosing scope. | `x = 9; g = (x for x in [1, 2]); print(x, next(g))` should print `9 1`. | Lower generator expressions into resumable frames and isolate comprehension bindings. |
| **P1-14** | `front/parser_stmt.taut:189-202`, `compiler/compile.taut:937-969` — `/` and bare `*` markers are discarded before signature construction. | `f = lambda x, /: x` followed by `f(x=1)`. Also `g = lambda *, x: x` followed by `g(1)`. Both must raise `TypeError`. | Retain positional-only and keyword-only boundaries in the AST and code object. The lambda parser has the same omission at `front/parser_expr.taut:153-167`. |
| **P1-15** | `vm/call.taut:942-947`, `vm/call.taut:955-983` — keyword binding overwrites populated slots, and missing required arguments are never checked after defaults. | `f = lambda x: 42; f(1, x=2)` and `f()` must each raise `TypeError`. | Reject duplicate assignments and validate all required slots before frame creation. |
| **P1-16** | `runtime/fmt.taut:40-65`, `runtime/objects.taut:179-185` — truthiness recursively coerces invalid `__bool__` results and suppresses callback exceptions. | `class C: __bool__ = lambda self: 1` followed by `bool(C())`. Python requires `TypeError`. | Make truth testing fallible, enforce exact boolean returns, validate `__len__`, and propagate exceptions. |

The ordinary signed integer floor-division and modulo corrections at `runtime/attr_ops.taut:456-471` correctly account for differing operand signs. I found no defect in the requested `-7 // 3` and `-7 % 3` cases along that path.

### P1-17 — `__getattribute__` failures incorrectly invoke `__getattr__`

**Source:** `runtime/object_model.taut:215-242`, `runtime/objects.taut:179-185`

**Root cause:** Every error from the custom getter falls through to `__getattr__`. The reentrant call helper clears the original exception, preventing proper exception-type discrimination.

```python
class C:
    def __getattribute__(self, name):
        raise ValueError("broken")

    def __getattr__(self, name):
        return 42

print(C().x)
```

Expected `ValueError`. The fallback returns `42`.

**Recommended fix:** Preserve the original exception object and invoke `__getattr__` exclusively for `AttributeError`.

### P1-18 — Descriptor resolution violates precedence and `super()` binding

**Source:** `runtime/object_model.taut:48-76`, `runtime/attr_ops.taut:324-367`

**Root cause:** Data-descriptor detection checks only `__set__`, ignoring `__delete__`. The `super()` implementation separately handles selected built-in descriptor kinds and returns arbitrary user descriptors without invoking `__get__`.

```python
class D:
    def __get__(self, obj, owner):
        return 7

    def __delete__(self, obj):
        pass

class A:
    x = D()

class B(A):
    pass

b = B()
b.__dict__["x"] = 1
print(b.x, super(B, b).x)  # Expected 7 7
```

**Recommended fix:** Share one descriptor-binding implementation across instance, class, and `super()` lookup. Recognize both assignment and deletion descriptor slots.

### Exceptions, generators, and async

### P1-19 — `break` and `continue` bypass `finally`

**Source:** `compiler/compile.taut:684-695`, `compiler/entry.taut:15-38`, `compiler/entry.taut:46-62`

**Root cause:** Return compilation traverses the `finals` stack. Loop transfers emit unconditional jumps directly to their targets, bypassing cleanup instructions and handler removal.

```python
for i in range(1):
    try:
        break
    finally:
        print("cleanup")
```

**Recommended fix:** Lower all nonlocal control transfers through the same unwind mechanism, including `break`, `continue`, and `return`. Record cleanup depth at loop entry.

### P1-20 — Explicit exception causation is discarded

**Source:** `front/parser_stmt.taut:660-666`, `compiler/compile.taut:833-838`, `vm/vm.taut:1275-1291`

**Root cause:** The parser stores `raise ... from ...` in `s.b`. The compiler never evaluates that expression and emits only zero- or one-argument raise instructions.

```python
try:
    raise ValueError("outer") from KeyError("inner")
except ValueError as e:
    print(e.__cause__)
```

The expected `KeyError` cause is lost. Side effects inside the cause expression are also skipped.

**Recommended fix:** Implement two-operand raise lowering and call the existing `py_exc_set_chain` helper at `runtime/objects.taut:105-117`, including explicit `from None` suppression.

### P1-21 — Nested exception handlers destroy outer exception state

**Source:** `runtime/mem.taut:791-809`, `vm/vm.taut:1281-1289`, `vm/vm.taut:1304-1307`

**Root cause:** Each thread has a single handled-exception slot. Entering an inner handler overwrites the outer exception, and leaving clears the slot.

```python
try:
    raise ValueError("outer")
except ValueError:
    try:
        raise KeyError("inner")
    except KeyError:
        pass
    raise
```

The bare raise must re-raise the outer `ValueError`. The implementation finds no active handled exception.

**Recommended fix:** Implement a stack of handled exceptions associated with execution frames, restoring previous state on every exit and suspension path.

### P1-22 — `yield from` drops non-`None` sends and fails to forward throws

**Source:** `compiler/compile_match.taut:404-415`, `vm/vm.taut:670-706`, `vm/vm_helpers.taut:388-412`

**Root cause:** Non-generator delegates always advance using `py_iter_next_builtin`, discarding the sent value. Throw injection targets the outer frame without dispatching to an active delegate.

```python
def g():
    yield from [1, 2]

it = g()
next(it)
print(it.send(99))
```

Python raises `AttributeError` because the delegated list iterator has no `send`. Pivot advances to `2`.

A separate throw case:

```python
def child():
    try:
        yield 1
    except ValueError:
        yield 2

def parent():
    yield from child()

it = parent()
next(it)
print(it.throw(ValueError()))  # Expected 2
```

**Recommended fix:** Represent the active delegation explicitly in the suspended frame. Implement the complete `next`, `send`, `throw`, and `close` forwarding protocol.

### P1-23 — Generator `close()` discards the generator's return value

**Source:** `vm/vm_helpers.taut:414-418`, `vm/call.taut:249-253`

**Root cause:** The stepping helper returns the completion value correctly. The public `close()` wrapper decrements it and unconditionally returns `None`.

```python
def g():
    try:
        yield 1
    except GeneratorExit:
        return 42

it = g()
next(it)
print(it.close())  # Python 3.14 returns 42
```

**Recommended fix:** Transfer the completion value to the caller. Return `None` for normal `GeneratorExit` termination.

### P1-24 — Invalid awaitables silently succeed

**Source:** `compiler/compile.taut:1212-1215`, `runtime/stdlib_asyncio.taut:537-564`

**Root cause:** The event loop treats arbitrary unrecognized values as immediate successful results. A custom `__await__()` returning an iterator is similarly treated as a completed value unless it is a native coroutine.

```python
import asyncio

async def f():
    return await 42

print(asyncio.run(f()))
```

Expected `TypeError`. The scheduler sends `42` back into the coroutine.

**Recommended fix:** Validate awaitability and drive the returned `__await__` iterator until completion, propagating its return value and exceptions.

### Memory management and runtime

| ID | Source and root cause | Minimal Python trigger | Recommended fix |
|---|---|---|---|
| **P1-25** | `runtime/stdlib_os_posix.taut:631-647`, `runtime/stdlib_os_posix.taut:1246-1256` — `gc.collect()` returns constant zero, enable/disable are no-ops, and `isenabled()` always returns true. Reference counting cannot reclaim self-cycles. | `import gc; gc.disable(); a = []; a.append(a); del a; print(gc.isenabled(), gc.collect())` | Implement tracked-container traversal, cycle detection, coordinated collection, and genuine GC state. |
| **P1-26** | `runtime/objects.taut:149-165`, `runtime/mem_destroy.taut:320-324` — function construction retains globals, defaults, closure, and name. Function destruction releases only the dictionary at offset `128`. | `make = lambda: (lambda x=[]: x)` followed by `for _ in range(1000): make()` | Release every owned field. Define ownership explicitly for optional annotations, module state, and closures. |
| **P1-27** | `runtime/builtins_ext.taut:192-196` — `compile()` simply returns its source argument without parsing or producing a code object. | `compile("if", "x.py", "exec")` must raise `SyntaxError`. | Invoke the real compiler with mode validation and return a managed code object. |
| **P1-28** | `runtime/builtins_ext.taut:278-294`, `vm/vm.taut:55-56`, `vm/vm.taut:1396` — `locals()` and argumentless `vars()` return the process-wide current globals dictionary. | `f = lambda x: locals(); print(f(3).get("x"))` should print `3` in a fresh module. | Maintain thread-local execution frames and materialize local snapshots from fast locals and closure cells. |
| **P1-29** | `runtime/containers.taut:1225-1235`, `vm/vm.taut:617-625` — all `__next__` failures become normal iterator exhaustion. | See below. | Return a fallible iterator result and consume only `StopIteration`. |
| **P1-30** | `runtime/builtins.taut:857-878` — `sorted()` reads `reverse` but ignores `key` entirely. | `print(sorted([1, 2], key=lambda x: -x))` must print `[2, 1]`. | Share the keyed stable sorting implementation with `list.sort()` and propagate key-function errors. |

**P1-29 trigger:**

```python
class Broken:
    def __iter__(self):
        return self

    def __next__(self):
        raise ValueError("broken iterator")

for x in Broken():
    pass
```

The loop silently ends instead of propagating `ValueError`.

---

## 4. P2 — Medium Edge Cases & Architectural Debt

| ID | Source and root cause | Minimal Python trigger | Recommended fix |
|---|---|---|---|
| **P2-01** | `front/lexer.taut:41-46`, `front/lexer.taut:740-765` — numeric underscores are consumed and discarded without placement validation. | `print(1__2)` must be rejected with `SyntaxError`. | Validate separator placement during scanning, including prefixes, fractions, and exponents. |
| **P2-02** | `front/parser_stmt.taut:603-604`, `compiler/compile_match.taut:101-106` — singleton patterns use equality instead of identity. | See below. | Emit `CMP_IS` for `None`, `True`, and `False` patterns. |
| **P2-03** | `runtime/builtins.taut:755-765` — rounding uses half-away-from-zero or `floor(x + 0.5)` semantics. | `print(round(2.5), round(-2.5))` must print `2 -2`. | Implement ties-to-even rounding with correct precision and integral dispatch. |
| **P2-04** | `runtime/bigint_complex.taut:473-477` — every negative modular exponent is rejected. | `print(pow(3, -1, 11))` must print `4`. | Compute the modular inverse using extended Euclid before exponentiation. |
| **P2-05** | `runtime/containers.taut:1045-1051` — dictionary iterators snapshot keys and lose mutation detection. | `d = {1: 1}; it = iter(d); d[2] = 2; next(it)` must raise `RuntimeError`. | Store the originating dictionary and expected structural mutation state in the iterator. |
| **P2-06** | `vm/taut_bridge.taut:205-216`, `vm/taut_bridge.taut:255-256`, `vm/taut_bridge.taut:311-315` — generated native extension wrappers convert `Text` through NUL-terminated strings and impose a 1 MiB input scan limit. | With `tests/taut_auto` importable, `import auto_vec; print(auto_vec.greet("a\x00b"))` loses the suffix beginning at NUL. The target function is at `tests/taut_auto/auto_vec.taut:59-61`. | Add length-aware Unicode conversion in both directions. |
| **P2-07** | `compiler/compile.taut:101-138`, `compiler/compile.taut:140-173` — constant, name, local, and cell registration repeatedly scan growing arrays. Compiling N distinct bindings requires O(N²) comparisons. | `exec("\n".join(f"x{i}={i}" for i in range(1000)))` | Maintain symbol-to-index maps alongside ordered bytecode tables. |
| **P2-08** | `runtime/coll_methods.taut:213-241` — keyed sorting uses insertion sort, producing O(N²) work for reverse-ordered keys. | `list(range(1000, 0, -1)).sort(key=int)` | Use a stable O(N log N) sort over decorated key/value records. |
| **P2-09** | `runtime/stdlib_asyncio.taut:367-373` — positive `asyncio.sleep()` calls synchronously sleep the scheduler thread. | See below. | Maintain a timer heap and suspend individual tasks until their deadlines. |
| **P2-10** | `runtime/objects.taut:1010-1023`, `runtime/mem.taut:574-591` — an OS thread-creation failure returns handle zero, yet `Thread.start()` reports success and leaves the active-thread counter incremented. | `threading.Thread(target=lambda: None).start()` when OS thread creation fails. | Check the handle, roll back the state and retained reference, and raise `RuntimeError`. |

**P2-02 trigger:**

```python
match 1:
    case True:
        print("incorrect")
    case _:
        print("correct")
```

**P2-09 trigger:**

```python
import asyncio

async def main():
    await asyncio.gather(
        asyncio.sleep(0.1),
        asyncio.sleep(0.1),
    )

asyncio.run(main())
```

The scheduler serializes the two blocking waits. The performance consequence follows directly from the scheduling code and was not benchmarked.

---

## 5. Top-3 Highest-ROI Engineering Improvements

### 1. Establish a single semantic implementation for every optimization tier

- Route VM specializations through checked numeric helpers until native operations have equivalent guards.
- Preserve Python result types, unbound locals, and arbitrary-precision integer semantics in IR.
- Require guard dependencies for global bindings, class versions, descriptors, and container layouts.
- Permit deoptimization only at points where the interpreter can resume without repeating effects.

This directly addresses P0-05 through P0-08, P0-11, and P1-01 through P1-07.

### 2. Complete the free-threaded ownership and reclamation protocol

- Eliminate unsynchronized shared-container accesses.
- Prevent Python callbacks under non-reentrant container locks.
- Implement biased-refcount reconciliation and unique thread registration.
- Define ownership tables for every object layout and generate corresponding destruction and traversal routines.
- Implement cycle collection coordinated with active execution threads.

Prioritize these changes before further zero-GIL performance optimization.

### 3. Introduce explicit scope analysis and a unified resumable execution frame

Separate symbol analysis from bytecode emission. Make each frame own its local-to-cell mapping, exception stack, cleanup stack, delegation state, and suspension state.

Use the regression cases above as differential specifications against CPython 3.14t across interpreted, quickened, Tier-2, and OSR execution. Include exception types, side effects, identity, and resource cleanup in the comparisons.

**Overall assessment:** Pivot has substantial implementation breadth, but its execution tiers and runtime protocols currently disagree on fundamental Python behavior. The highest-value next milestone is semantic consistency and reliable object lifetime management across those tiers.