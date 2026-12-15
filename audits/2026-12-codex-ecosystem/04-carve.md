# Carve — Source-Verified Compiler Review

**Revision** `fb1aa5f7ae1a969890c3e752805045f810ed574c`

**Review method** — Strictly read-only source and Git inspection. No compiler, build, test, benchmark, or profiler was executed. All results below are derived from traced source paths. The supplied RSS figure remains independently unmeasured.

## 1. Executive Verdict

- **Carve has release-blocking silent miscompilations in ordinary C expressions.** One affects an actual assignment in the bundled SQLite amalgamation.
- **Aggregate ABI interoperability is unreliable.** SysV AMD64 and AAPCS64 classification, partial-register transfers, indirect calls, virtual returns, and variadic functions have independently identifiable defects.
- **C++ lifetime and exception handling are incomplete in ways that silently change observable behavior.** Local arrays, temporary destruction, backward jumps, and multi-register-returning calls are affected.
- **The reported 1.6 GiB RSS has credible structural causes.** Particularly significant are whole-translation-unit AST retention during lowering, oversized expression and instruction records, and accumulation of complete IR before serialization. Static inspection establishes these costs, but cannot apportion the measured peak.
- **The recurring architectural problem is silent recovery.** Several paths substitute zero, an ordinary scalar, or an incomplete calling convention when correct lowering is unavailable.

---

## 2. P0 — Critical Silent Miscompilation / ABI / Crash Findings

### P0-01 — Ordinary struct member access evaluates its base twice

**Source** `ir/lower_init.taut:1029-1045`, `ir/lower_expr.taut:312-315,330-348,668-675,1115-1129`

```c
struct S { int x; };

int f(struct S *a) {
    int i = 0;
    a[i++].x = 7;
    return i;
}
```

**Expected** — Writes `a[0].x` and returns 1.

**Root cause** — `try_lower_bitfield_lval` emits the base expression before determining whether the member is a bitfield. For ordinary members it returns `None`, and the caller emits `lower_lval_addr` again. The resulting IR increments `i` twice and addresses `a[1]`.

**Confirmed SQLite exposure** — `tests/external/sqlite3/sqlite3.c:98382` contains exactly this pattern.

```c
pOrderBy->a[nOrderBy++].iOrderByCol = (u16)i;
```

`iOrderByCol` is an ordinary `u16` field at `tests/external/sqlite3/sqlite3.c:11010`. The mutated counter subsequently controls allocation and iteration at lines `98394-98399`.

**Fix** — Resolve field metadata without emitting IR. Lower each lvalue once into an address plus optional bitfield metadata shared by loads, assignments, and increments.

---

### P0-02 — Small aggregate transfers access beyond object boundaries

**Source** `ir/lower.taut:933-954,1288-1291,1339-1346`, `ir/lower_call.taut:379-385`, `ir/lower_cxx.taut:376-383,406-412`, `backend/kova/kir_emit.taut:539-547,724-727,756-761`

```c
struct S { char a[3]; };

struct S f(const struct S *p) {
    return *p;
}
```

**Root cause** — Aggregate transfer widths use the equivalent of:

```text
size in {1, 2, 4, 8} ? size : 8
```

Consequently, returning a three-byte object emits an eight-byte load. Receiving a three-byte result can emit an eight-byte store into a three-byte stack slot.

The pair-register path similarly performs two eight-byte loads for aggregates of 9–15 bytes. The KIR emitter additionally declares eight-byte alignment for those accesses.

**Impact** — Out-of-object reads, adjacent stack-object corruption, and invalid alignment assumptions.

**Fix** — Implement bounded aggregate packing and unpacking. Copy exactly `byte_size` bytes through suitably aligned, zero-initialized register-sized scratch storage, or generate correctly sized partial loads and stores.

---

### P0-03 — SysV AMD64 and AAPCS64 aggregate register classification is incorrect

**Source** `sema/checker.taut:448-473`, `layout/cabi.taut:145-177,202-233`, `ir/lower.taut:124-133,145-169`

```c
/* SysV AMD64 */
struct M { double x; int y; };
struct M id(struct M v) { return v; }

/* AAPCS64 */
struct F { float v[4]; };
struct F pass(struct F v) { return v; }
```

| Case | Required ABI | Carve classification |
|---|---|---|
| SysV `M` | SSE + INTEGER | Two integer registers |
| AAPCS64 `F` | Four FP registers | Two integer registers |

**Root cause** — `detect_hfa` recognizes only flat sequences of scalar floating-point fields. Remaining aggregates are classified primarily by size.

SysV requires independent classification of each eightbyte. AAPCS64 homogeneous aggregates require recursive treatment of arrays and nested aggregates.

**Fix** — Implement target-specific recursive classifiers producing an ordered list of register classes, offsets, widths, and alignment requirements.

---

### P0-04 — Large aggregate calling conventions lose target-specific ABI information

**Source** `layout/cabi.taut:172-177,228-233`, `ir/lower.taut:116-117,168-169,1266-1270,1293-1301`, `ir/lower_cxx.taut:367-375`, `backend/kova/kir_emit.taut:161-184,390-409`

```c
struct B { long long a[3]; };

extern struct B make(int);
extern void take(struct B);

void f(void) {
    take(make(1));
}
```

**Root cause** — Large return values become an ordinary leading pointer parameter. Large by-value arguments become ordinary pointers to temporary copies. The emitted KIR signature loses the distinction between these cases and normal pointer parameters.

- **AAPCS64** requires the indirect result address in `x8`, preserving `w0` for `make`'s integer argument.
- **SysV AMD64** requires this 24-byte by-value argument in the caller's stack argument area.

**Fix** — Preserve explicit indirect-result and by-value aggregate attributes through KIR, including target-specific placement, size, and alignment. Diagnose unsupported combinations until the backend can represent them.

---

### P0-05 — Indirect calls pass aggregate addresses as scalar arguments

**Source** `ir/lower_call.taut:161-162,194-211`, `ir/lower_expr.taut:60-74`, `ir/lower.taut:91-106,154-157`, `ir/lower_builtins.taut:801-843`

```c
struct P { long long a, b; };

int f(int (*g)(struct P), struct P p) {
    return g(p);
}
```

**Root cause** — The indirect-call path converts fixed arguments with `lower_coerce` and `scalar_ir_ty`. Aggregate expressions are represented internally by addresses, and the scalar type fallback returns `I64`.

The callee expects two integer register values. The indirect caller supplies one address value.

**Fix** — Derive a complete ABI signature from the function-pointer type and reuse the direct-call argument packing implementation.

---

### P0-06 — Virtual calls lose multi-register aggregate return values

**Source** `sema/checker_expr.taut:659-662`, `ir/lower_call.taut:112-119,388-422`, `ir/lower_cxx.taut:1352-1369`, `ir/lower.taut:945-954`

```cpp
struct P { long long a, b; };

struct B {
    virtual P get() = 0;
};

P f(B *b) {
    return b->get();
}
```

**Root cause** — Virtual-call lowering materializes `SRet` and single-integer aggregate results. It falls through to `(r0, sf.ret_type)` for `DirectPairInt` and homogeneous FP returns.

Ordinary aggregate lowering subsequently interprets that first register as an object address. The second return register is never collected.

**Impact** — Invalid memory access or corrupted return values.

**Fix** — Extract the direct-call result reconstruction logic into a shared routine used by direct, indirect, and virtual calls.

---

### P0-07 — Variadic functions have incompatible caller and callee ABIs across translation units

**Source** `ir/lower.taut:175-181,1273-1278`, `ir/lower_call.taut:277-326`, `ir/lower_expr.taut:794-817`, `preproc/headers.taut:99-106`

```c
/* caller.c */
int first(int, ...);
int f(void) { return first(1, 42); }
```

```c
/* callee.c */
#include <stdarg.h>

int first(int n, ...) {
    va_list ap;
    va_start(ap, n);
    int r = va_arg(ap, int);
    va_end(ap);
    return r;
}
```

**Root cause** — ABI selection depends on `sf.has_body`.

- A declaration without a body uses native variadic arguments.
- A definition receives a hidden pointer to a compiler-private packed buffer.

The caller supplies `42` as an integer argument, while the callee expects a buffer address.

**Fix** — Implement target-native variadic definitions, register-save areas, stack traversal, and `va_list` representations. Restrict any private convention to proven internal calls with explicit adapters.

---

### P0-08 — Struct bitfield allocation produces incorrect SysV layout

**Source** `layout/layout.taut:330-338,352-364,389-393`, `sema/checker_decls.taut:333-336,488-495`

```c
struct S {
    unsigned b : 1;
    char c;
};

int f(void) { return sizeof(struct S); }
```

**Root cause** — Opening the bitfield allocation unit immediately advances `cur_byte` by the entire underlying integer size. Closing it before an ordinary member preserves that full-unit consumption.

| SysV AMD64 | Required | Carve |
|---|---:|---:|
| Offset of `c` | 1 | 4 |
| `sizeof(struct S)` | 4 | 8 |

**Fix** — Maintain a target-specific bit allocation cursor separately from the storage unit used for field accesses. Advance ordinary fields from the occupied extent and apply the required record alignment afterward.

---

### P0-09 — Valid static initializers silently become incorrect data

**Source** `front/parser_expr.taut:348-355`, `sema/const_eval.taut:289-300,354`, `ir/lower_init.taut:12-18,187-209,413-431`, `ir/lower.taut:1135-1151`

```c
double d = -1.5;
int i = 1.5;
```

**Root cause**

- `-1.5` parses as unary minus applied to a floating literal. The integer constant evaluator cannot evaluate that literal, and serialization silently accepts `None`, preserving the zero-filled buffer.
- A direct floating literal targeting an integer reaches the double-bit serialization branch. The four-byte destination receives the low four bytes of the IEEE representation.

On the reviewed little-endian targets these examples serialize as zero instead of `-1.5` and `1`.

**Fix** — Introduce typed constant values and perform destination-type conversion before serialization. Make unsupported constant serialization return a diagnostic-bearing `Result`.

---

### P0-10 — C11 atomic increment lowers to ordinary memory operations

**Source** `sema/checker.taut:422-430`, `ir/lower_expr.taut:890-910`, `ir/lower.taut:270-290,314-333`

```c
_Atomic int n;

int f(void) {
    return n++;
}
```

**Root cause** — Semantic analysis preserves `is_atomic`, but increment lowering emits a normal load, arithmetic operation, and store. Neither `lc_load_ty` nor `lc_store_ty` observes the atomic qualifier.

The required sequentially consistent atomic read-modify-write operation is absent.

**Fix** — Route implicit atomic loads, stores, increments, and compound assignments through the atomic operations already used by explicit builtins in `ir/lower_builtins.taut:230-253`.

---

### P0-11 — Exception handling disappears for multi-register returns and raw function pointers

**Source** `ir/lower_eh.taut:84-89,187-195,205-213`, `ir/lower_builtins.taut:837-843`

```cpp
struct P { long long a, b; };

P fail() { throw 1; }

int f() {
    try { fail(); }
    catch (...) { return 1; }
    return 0;
}
```

An independent trigger is:

```cpp
int g(void (*p)()) {
    try { p(); }
    catch (...) { return 1; }
    return 0;
}
```

**Root cause** — `emit_call_or_invoke` explicitly selects an ordinary call whenever `len(ret_tys) > 1`, even with an active exception handler. Raw function-pointer lowering emits `CallIndirect` directly.

Both paths omit the local unwind edge needed for catches and cleanup.

**Fix** — Support multi-result invokes with return extraction on the normal edge. Route raw indirect calls through the exception-aware indirect-call implementation.

---

### P0-12 — Automatic arrays of C++ objects skip construction and destruction

**Source** `sema/checker_stmt.taut:244-259`, `ir/lower.taut:609-655`, `ir/lower_coro.taut:871-875`, `ir/lower_cxx.taut:1174-1193`

```cpp
int n;

struct X {
    int value;
    X()  { ++n; }
    ~X() { ++n; }
};

int f() {
    n = 0;
    { X a[2]; }
    return n;
}
```

**Expected** — 4.

**Root cause** — Local constructor resolution handles direct struct and union types. An array enters ordinary storage allocation instead. RAII registration also accepts only direct record types.

No element construction or destruction is emitted for this declaration.

**Fix** — Recursively lower array element lifetimes. Construct in increasing index order, track successfully constructed elements, and destroy in reverse order on normal and exceptional exits.

---

## 3. P1 — High Conformance / RSS Bloat / Correctness Findings

### P1-01 — Compound arithmetic ignores usual arithmetic conversions

**Source** `ir/lower_expr.taut:1141-1144`, `ir/lower_int128.taut:859-887`

```c
int f(void) {
    int x = -3;
    x /= 2u;
    return x;
}
```

**Defect** — Correct 32-bit unsigned division yields `2147483646`. Carve coerces the RHS to the destination type and selects signed division, yielding `-1`.

`int x = 3; x *= 0.5;` independently exposes premature floating-to-integer conversion.

**Fix** — Compute the binary operation in its promoted common type, then convert once to the destination type. Handle shift operand promotions separately.

### P1-02 — Constant evaluation loses unsigned widths and signedness

**Source** `sema/const_eval.taut:289-331`, `sema/checker_decls.taut:598-621`

```c
enum {
    A = (-1 < 1u),
    B = ((~0u >> 31) == 1)
};
```

**Defect** — Correct values are `A=0`, `B=1`. The evaluator operates on signed host `Int` values, applies `~` across the host width, and performs signed comparisons and right shifts. These expressions fold to `1` and `0`.

**Fix** — Carry integer width, rank, and signedness through constant evaluation. Share conversion rules with runtime lowering.

### P1-03 — Narrow unsigned bitfields fail integer promotion

**Source** `sema/checker_expr.taut:504-506`, `sema/types.taut:823-834`, `ir/lower_expr.taut:669-671,1028-1053`

```c
struct S { unsigned b : 3; };

int f(struct S s) {
    return s.b < -1;
}
```

**Defect** — A three-bit unsigned field promotes to `int`. The expression must always be false. Carve retains `unsigned int`, converting `-1` to `UINT_MAX` and selecting an unsigned comparison.

**Fix** — Make integer promotion expression-aware so bitfield width participates before ordinary type conversion.

### P1-04 — `long double` contradicts target data layout

**Source** `layout/target.taut:113-115`, `options/predefined.taut:232`, `sema/types.taut:469`, `ir/lower.taut:96,282-285`

```c
int f(void) {
    return sizeof(long double) == __SIZEOF_LONG_DOUBLE__;
}
```

**Defect** — Linux AMD64 and AArch64 target descriptions advertise 16 bytes. Semantic analysis hardcodes eight bytes with eight-byte alignment, and lowering uses `F64`.

**Fix** — Derive storage, alignment, precision, and calling convention from the target descriptor. Reject unsupported extended floating-point operations explicitly.

### P1-05 — Fixed outer dimensions conceal variable-length inner arrays

**Source** `sema/checker.taut:274-299`, `sema/types.taut:715-721`, `ir/lower.taut:538-563`, `ir/lower_expr.taut:581-595`, `sema/const_eval.taut:208-212`

```c
int f(int n) {
    int a[2][n];
    return sizeof a;
}
```

**Defect** — The inner VLA has zero static size. The outer array computes `2 * 0` while losing the runtime-bound marker. Lowering takes the fixed-size path, allocates its eight-byte fallback, and computes `sizeof a` as zero.

For `n=3`, the required size is 24 bytes.

**Fix** — Propagate variably modified type information recursively. Evaluate and save dimension bounds once at declaration, then reuse them for allocation, indexing, and `sizeof`.

### P1-06 — Explicit function-template specializations match unrelated arguments

**Source** `front/parser.taut:1077-1080`, `front/parser_cxx.taut:1124-1125`, `sema/cxx_templates.taut:1287-1316`

```cpp
template<class T> int tag() { return 1; }
template<> int tag<int>() { return 2; }

int f() { return tag<double>(); }
```

**Defect** — Declarator parsing discards the specialization argument list. Instantiation compares only substituted function parameter types. With zero parameters, the comparison succeeds vacuously.

`tag<double>()` consequently selects the `int` specialization body.

**Fix** — Preserve explicit specialization arguments in the declaration AST. Match the primary template identity and complete canonical template argument list.

### P1-07 — Ordinary overloads incorrectly suppress better template candidates

**Source** `sema/checker_expr.taut:690-734`, `sema/cxx_classes.taut:423-435`

```cpp
int pick(double) { return 1; }

template<class T>
int pick(T x) { return 2; }

int f() { return pick(0); }
```

**Defect** — The ordinary `double` overload is viable through conversion. Template deduction runs only when ordinary resolution fails, excluding the exact `int` match.

**Expected** — 2. The current resolution path selects 1.

**Fix** — Combine ordinary candidates with deduced template specializations, compare per-argument conversion sequences, and apply non-template preference only after conversion ranking ties.

### P1-08 — C++ temporaries are destroyed prematurely

**Source** `ir/lower_cxx.taut:241-250`, `ir/lower_call.taut:240-246,342-352`, `ir/lower_expr.taut:789-791`

```cpp
int n;

struct X {
    int value;
    ~X() { ++n; }
};

void use(const X&) {}

int f() {
    n = 0;
    return (use(X{}), n);
}
```

**Defect** — The temporary bound to the reference parameter is registered in a call-local cleanup scope, which is destroyed immediately after `use` returns.

The temporary must survive until the full expression finishes. Correct return value is 0. The emitted cleanup sequence makes it 1.

**Fix** — Track temporary cleanup at full-expression boundaries, with separate handling for lifetime extension.

### P1-09 — Backward `goto` skips same-block destructors

**Source** `ir/lower_cxx26.taut:607-611,667-681`, `ir/lower.taut:821-829`

```cpp
int n;
struct X { int k; ~X() { ++n; } };

int f() {
    n = 0;
    int i = 0;
L:  ;
    X x;
    if (i++ == 0) goto L;
    return n;
}
```

**Defect** — Labels record lexical depth only. Jumping backward across `x`'s declaration retains the same depth, so no destructor is emitted before re-entry.

Correct return value is 1. The current cleanup decision leaves it 0.

**Fix** — Record the active-object cleanup position at each label, including declaration order within the block. Destroy entries exited by the jump.

### P1-10 — C++ template lookahead corrupts ordinary shift expressions

**Source** `front/parser_cxx.taut:56-62,114-119,288-318`, `front/parser_expr.taut:183-188,507-529`

```cpp
int f(int a, int b, int c) {
    return a < b >> (c);
}
```

**Defect** — At template depth one, lookahead subtracts two for `>>` and accepts negative depth when followed by `(`. Parsing consumes `< b`, mutates `>>` into a residual `>`, then exits without restoring the consumed tokens.

The remaining expression becomes `a > (c)`.

For `(1, 8, 1)`, the correct result is true and the resulting expression is false.

**Fix** — Require balanced template delimiters, consult name lookup, and make tentative parsing fully reversible, including split-token state.

### P1-11 — Preprocessor integer parsing breaks hexadecimal digits and unsigned `#if`

**Source** `preproc/pp_expr.taut:119-141,246-247,435-449`

```c
#if 0xB != 11
#error hex parsing failed
#endif

#if 0x8000000000000000 < 0
#error unsigned comparison failed
#endif
```

**Defect** — The literal scanner skips `b/B` as potential suffix characters before hexadecimal-digit processing. It also sets unsignedness exclusively from `u/U`, losing the unsigned classification required by large unsuffixed hexadecimal literals.

**Fix** — Parse the maximal digit sequence first. Validate the suffix separately and determine the preprocessing integer type from magnitude, radix, and suffix.

### P1-12 — Wide string prefixes are discarded

**Source** `front/tokens.taut:771-807`, `sema/checker_expr.taut:26-29`, `sema/checker_expr_helpers.taut:25-28`, `ir/lower.taut:195-217`

```c
int f(void) {
    return sizeof L"A";
}
```

**Defect** — The lexer recognizes `L`, `u`, and `U` syntactically but retains only the `u8` distinction. Semantic analysis constructs an ordinary character array.

On Linux AMD64, the required result is 8. The current type calculation gives 2.

**Fix** — Preserve literal encoding through lexing, concatenation, semantic typing, interning, and target-specific code-unit serialization.

### P1-13 — Bundled `std::vector::push_back` invalidates an aliased argument

**Source** `preproc/cxx_headers.taut:376-379,411-425,646-647`

```cpp
#include <vector>

void f() {
    std::vector<int> v(1, 7);
    v.push_back(v[0]);
}
```

**Defect** — The initial capacity is exactly one. `push_back(const T&)` calls `reserve`, which relocates elements, destroys the originals, and frees their storage. It subsequently constructs the new element from the dangling reference.

**Fix** — On reallocation, construct the appended element while the original argument remains valid, then relocate existing elements with appropriate exception cleanup.

---

### P1-14 — Whole-unit representation overlap drives SQLite compilation memory

**Source**

- `cmd/carve/main.taut:133-195,224-245`
- `front/ast.taut:300-326,545-549`
- `sema/types.taut:314-336,496-505`
- `ir/lower.taut:1029-1045,1191-1220,1388-1424`
- `ir/carve_ir.taut:172-186`
- `backend/kova/kir_emit.taut:72-75,194-199`

**Trigger** — The bundled `tests/external/sqlite3/sqlite3.c`, approximately 140,456 lines. A reduced scaling example is thousands of distinct functions resembling:

```c
int f1(int x) { return x + 1; }
int f2(int x) { return x + 1; }
/* Continue with distinct names. */
```

The following representation costs are directly visible.

| Phase | Verified memory cost |
|---|---|
| Lexing | Every token carries text, filename, location, and literal metadata. |
| Parsing | Complete token sequence overlaps the growing AST. |
| AST | Every expression contains eight `List` fields, including template, lambda, initializer, and generic-selection payloads. |
| Semantic analysis | `CheckedUnit` retains the complete AST, symbol tables, type tables, and three dense integer arrays indexed by expression ID. |
| Lowering | The complete checked unit remains available while all lowered functions accumulate in `IrModule`. |
| IR | Every instruction contains six `List` fields, including switches, calls, and catch metadata. |
| KIR emission | A complete textual module is assembled while the IR module is available. |

**Important distinction** — The driver already separates preprocessing, parsing, checking, and lowering into staged functions. The source does not establish that every earlier representation survives until final serialization.

The clearly established overlap is **checked AST plus accumulating IR**, followed by **IR plus textual KIR**.

**Fix**

1. Separate frequently used expression and instruction fields from variant-specific payloads.
2. Use sparse storage for generic selections and direct-call targets.
3. Retain translation-unit declarations and summaries while processing eligible C function bodies in independently releasable arenas.
4. Stream or chunk KIR emission after reachability decisions.

### P1-15 — Unnecessary list copying and repeated preprocessing work

**Source** `preproc/preproc.taut:157-185,265-283`, `ir/carve_ir.taut:328-336`, `ir/opt_kir.taut:792-816`

```c
#define X 1
int a[] = { X, X, X, X, X, X, X, X };
```

**Confirmed cost** — Every object-like macro expansion constructs a replacement list, then copies the complete unprocessed tail into a new work list. Function-like macro expansion performs the same tail reconstruction.

A sequence of `N` expansions in one work list creates quadratic token-copy work. The object-like path also constructs `repl` at lines `160-167` before independently computing `sub`.

Two further copy-on-write pressure points deserve attention.

- `emit_in` extracts a block, appends to its instruction list, then writes the block back.
- Optimization retains `m.funcs` while constructing a separate `kept_fns` collection of transformed functions.

The adjacent Taut runtime at `../taut/packages/taut-rt/core/list_core.taut:28-35,53-67` confirms the distinction between unique-list reuse and shared-list copying.

**Limit of evidence** — Runtime uniqueness decisions and actual copied byte counts cannot be determined from these source expressions alone. The preprocessing tail copies are independently explicit.

**Fix** — Replace macro tail reconstruction with a token cursor and expansion stack. Mutate block instruction sequences through unique ownership and consume optimizer inputs incrementally.

### P1-16 — BSS unnecessarily retains its complete zero-filled payload

**Source** `ir/lower.taut:1135-1166`, `backend/kova/kir_emit.taut:99-107`

```c
char buffer[67108864];
```

**Defect** — Lowering allocates and fills a 64 MiB byte buffer, identifies it as BSS, then retains that buffer in `IrGlobal.data`. The KIR BSS serializer uses only the symbol name, size, and alignment.

This example proves a standalone 64 MiB unnecessary payload. It does not establish that SQLite contains an equivalent allocation.

**Fix** — Represent zero-initialized storage symbolically. Allocate serialized bytes lazily for nonzero initializers and relocations.

### P1-17 — Literal interning occurs too late to prevent repeated semantic allocations

**Source** `front/tokens.taut:193-204,895,930-941`, `sema/checker_expr.taut:26-29`, `sema/types.taut:647-657,715-722`, `ir/lower.taut:195-217`

```c
const char *s[] = {
    "same", "same", "same", "same"
};
```

**Defect** — Pointer types have a cache, but `make_array` unconditionally appends a new semantic type. Each checked string literal constructs another array type, even for identical element types and lengths.

Literal bytes are deduplicated later during IR lowering. Identifier tokens also carry individual `Text` values without an explicit identifier-interning layer in this lexer path.

**Fix** — Canonicalize fixed array types by element type and length. Intern identifiers and filenames into compact IDs early, while keeping VLA bounds and source-dependent types distinct.

---

## 4. P2 — Medium Edge Cases & Architectural Debt

### P2-01 — Comment stripping precedes physical line splicing

**Source** `preproc/preproc.taut:548-550`, `preproc/pp_lex.taut:139-143,315-320`

```c
int f(void) {
    // skipped \
    return 1;
    return 2;
}
```

**Defect** — The backslash disappears during comment stripping before line splicing can extend the comment. Carve preserves `return 1` although the required result is 2.

**Fix** — Apply physical line splicing before comment replacement, preserving source-location mapping.

### P2-02 — `__VA_OPT__` tests raw arguments

**Source** `preproc/preproc.taut:262-265`, `preproc/pp_lex.taut:596-602,622-623`

```c
#define EMPTY
#define F(...) 0 __VA_OPT__(+1)

int k = F(EMPTY);
```

**Defect** — `EMPTY` expands to no preprocessing tokens. The correct initializer is 0. `va_nonempty` examines `va_raw`, causing the optional `+1` to survive.

**Fix** — Determine optional-token presence from the appropriately expanded variadic argument sequence.

### P2-03 — Token pasting executes `##` supplied by macro arguments

**Source** `preproc/pp_lex.taut:698-714,718-744`

```c
#define S(x) #x
#define W(x) S(x)

const char *p = W(a ## b);
```

**Defect** — The second substitution pass searches the entire expanded output for `##`, including tokens introduced by actual arguments. The expected string is `"a ## b"`. The implementation pastes the argument tokens into `ab`.

**Fix** — Preserve the origin of replacement-list paste operators and execute only those operators.

### P2-04 — Macro expansion limits silently return incomplete output

**Source** `preproc/preproc.taut:78-92,178-185,275-283`

```c
#define X +1
#define A X X X X X X X X
#define B A A A A A A A A
#define C B B B B B B B B

int n = 0 C C C C C C C C;
```

**Defect** — This expansion requires more than 4,096 replacement steps, including intermediate macros. Once the limit is exceeded, the code copies the unresolved work tail into the output. Recursive expansion beyond depth 64 likewise returns unchanged tokens.

**Fix** — Produce an explicit expansion-limit diagnostic containing the macro expansion chain. Terminate preprocessing for that translation unit.

### P2-05 — Union bitfield width validation is missing in C

**Source** `sema/checker_decls.taut:241-249,333-336`, `layout/layout.taut:273-283,416-429`

```c
union U {
    unsigned int x : 33;
};
```

**Defect** — The semantic check allows widths up to 64. Struct layout subsequently validates the underlying unit width. Union layout copies the requested width directly into a four-byte field description.

This declaration requires a diagnostic in C with 32-bit `unsigned int`.

**Fix** — Validate declared bitfield width against the underlying type before dispatching to struct or union layout, accounting separately for C++ rules.

### P2-06 — Global `_Generic` selection caches an untyped placeholder

**Source** `sema/types.taut:496-505`, `sema/checker.taut:744-756,866-874`, `sema/checker_expr_helpers.taut:177-204`, `sema/const_eval.taut:346-351`

```c
int x = _Generic(1.0, int: 1, double: 2);
```

**Defect** — Expression types initially default to `int`. Global initializer constant evaluation occurs before full expression checking. Generic selection reads that placeholder and caches the selected branch.

The initializer is consequently recorded as 1 instead of 2.

**Fix** — Represent unchecked types explicitly and prevent generic-selection caching until the controlling expression has been typed.

### P2-07 — Bundled `<assert.h>` prevents required reconfiguration

**Source** `preproc/headers.taut:349-361`

```c
#define NDEBUG
#include <assert.h>
#undef NDEBUG
#include <assert.h>

int f(void) {
    int n = 0;
    assert(++n);
    return n;
}
```

**Defect** — The entire header is enclosed in a permanent include guard. The second inclusion cannot redefine `assert` after `NDEBUG` changes.

Correct return value is 1. The disabled assertion remains active as a no-op, giving 0.

**Fix** — Guard declarations independently and unconditionally `#undef` and redefine `assert` on each inclusion.

### P2-08 — Multi-file driver uses the first input's language for every source

**Source** `options/cli_parse.taut:501-522`, `cmd/carve/main.taut:631-636,660-665`

```c
/* a.c */
int a;
```

```cpp
/* b.cpp */
#ifndef __cplusplus
#error wrong language
#endif
int b;
```

**Trigger** — A mixed-language compilation with `-c a.c b.cpp`, without an explicit language override.

**Defect** — Effective language and default standard are inferred from `input_files[0]`. The resulting options object is reused unchanged for every input.

**Fix** — Resolve language and default standard per source file while preserving explicit driver overrides.

### P2-09 — Multi-file object compilation silently skips dependency generation

**Source** `cmd/carve/main.taut:88-105,631-657,695-699`

```c
/* a.c */
#include "a.h"
int a;

/* b.c */
#include "b.h"
int b;
```

**Trigger** — `-c -MMD a.c b.c`.

**Defect** — The multi-file object loop returns before reaching `emit_depfile_if_requested`. Neither source receives its expected dependency file. The dependency writer additionally discards filesystem errors.

**Fix** — Emit dependencies inside the per-translation-unit loop and propagate write failures through the driver's result type.

---

## 5. Top-3 Highest-ROI Engineering Improvements

| Rank | Improvement | Primary findings addressed |
|---|---|---|
| **1** | Unified target-aware ABI lowering | P0-02 through P0-08, P0-11, P1-04 |
| **2** | Typed expressions, constants, and cleanup semantics | P0-01, P0-09 through P0-12, P1-01 through P1-09, P2-06 |
| **3** | Compact representations and bounded compilation lifetimes | P1-14 through P1-17 |

### 1. Centralize ABI classification and call lowering

Create one canonical ABI description per function signature containing register classes, byte ranges, alignment, indirect-result placement, by-value storage, variadic convention, and return reconstruction.

Use that description for definitions, declarations, direct calls, indirect calls, virtual calls, and exception-aware calls.

This removes multiple independently diverging implementations. Future validation should include cross-compiler caller/callee combinations, since compiling both sides with the same incorrect convention can conceal interoperability defects.

### 2. Make semantic information authoritative through lowering

Introduce three explicit representations.

- **Typed lvalues** carrying address, qualifiers, and optional bitfield information.
- **Typed constant values** carrying integer width, signedness, floating-point format, and relocation information.
- **Cleanup positions** tracking active objects, array construction progress, and full-expression temporary lifetimes.

Replace silent unsupported-case fallbacks with diagnostics. Prioritize P0-01 immediately because it has a direct SQLite source occurrence.

### 3. Reduce peak memory by changing object lifetimes

Recommended implementation order:

1. Remove duplicated member-base lowering and unnecessary BSS payloads.
2. Compact AST and IR records, moving uncommon payloads into separate storage.
3. Intern identifiers, filenames, and canonical fixed-array types.
4. Eliminate preprocessing tail reconstruction and reduce shared-list mutation.
5. Introduce per-function allocation and release boundaries for eligible C bodies.
6. Stream KIR output after global reachability analysis.

When profiling is permitted, collect phase-boundary RSS, live expression and instruction counts, allocated list capacity, copy-on-write bytes, and serialized KIR size for the same SQLite input.

**Bottom line** — Fix P0-01 before relying on SQLite execution results, and treat aggregate ABI interoperability as a separate release blocker. The memory findings justify substantial representation work, but attributing specific percentages of the reported 1.6 GiB peak requires measurements beyond this read-only review.