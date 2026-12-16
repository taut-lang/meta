# 全生态验证器逃逸与失效率深度审计（Verifier-First Root-Cause Audit）

> **审计基线**：基于 `codex`（`gpt-6.3-astra` · `xhigh` · 只读静态源码审计）对 `taut-lang` 全生态 **8 个仓库（10 份独立报告，~2.3M tokens）** 检出的 **75+ 个 P0 与 140+ 个 P1 实证缺陷**。  
> **核心原则（用户指示）**：**优先查清“验证器是否失效、验证器能否覆盖该类缺陷”，修验证器与门禁永远优先于逐个打补丁。**

---

## 一、全局统计与核心结论

| 仓库 / 报告 | 检出 P0 / P1 / P2 | A 类：验证器/审计器自身失效 | B 类：升级验证器/门禁可整类根治 | C 类：外部规范（需差分预言机） |
|---|---:|---:|---:|---:|
| `taut` 编译器/验证器/运行时（`01a`） | 8 / 9 / 5 | **6 P0 + 4 P1 + 2 P2** | 2 P0 + 5 P1 | — |
| `taut` 标准库与生态包（`01b` + `PR #321`） | 4 (+4) / 11 (+10) / 6 | **1 P1** (`taut-evolve` 脱节) | **4 P0 + 9 P1** | 1 P1 (JSON Schema 规范细节) |
| `kova` 后端（`02` + `Wave 20`） | 15 (+5) / 14 (+5) / 5 | **5 P0 + 3 P2** (Track-C/Proof/TV/Lean 审计) | **15 P0 + 14 P1** | — |
| `taut-kit`（`08`） | 4 / 16 / 14 | **1 P0 + 5 P1** (`verifykit` 自身漏洞) | **3 P0 + 11 P1** | — |
| `keel` 微内核（`07`） | 2 / 7 / 8 | **2 P1** (ModelCheck 反转 + 19 条剥离注释) | **1 P0 + 4 P1** | **1 P0 + 1 P1** (`hal.S` 汇编 + 硬件 RAM 地址) |
| `gantry` Go 编译器（`05`） | 14 / 23 / 5 | **1 P0** (`mir/cert.taut` 接受伪造区间) | **10 P0 + 11 P1** | **3 P0 + 12 P1** (Go 规范求值序/切片/Map) |
| `wasmvm` Wasm 运行时（`03`） | 4 / 12 / 4 | **1 P2** (`spectest.taut` 误放错误类别) | **3 P0 + 6 P1** | **1 P0 + 6 P1** (Wasm/WASI 外部语义) |
| `carve` C/C++ 编译器（`04`） | 12 / 17 / 9 | — | **4 P0 + 5 P1** | **8 P0 + 12 P1** (ISO C/C++/SysV/AAPCS64 ABI) |
| `pivot` Python 3.14t（`06`） | 12 / 30 / 10 | — | **8 P0 + 10 P1** | **4 P0 + 20 P1** (Python 3.14 语义/协议) |

**三大残酷但极其有价值的真相：**
1. **确实存在 14 处“验证器/审计器自身失效”（A 类）**：验证器跑了、报了 `PROVED / PASS`，但数学上是错的、或在审核阶段被绕过了。这是最高优先级的系统性风险。
2. **超过 60% 的 P0 缺陷属于“验证器本可整类封杀，但存在 6 个结构性盲区”（B 类）**：主要是①用裸 `Int` + 静默截断/兜底分支代替 `where`/穷尽枚举、②形式化证明与生产调用方脱节（证明了纯函数但调度器绕过它或传参不满足前提）、③Kova Track-C 停在发射前且链接器无后置校验、④并发/GC/协议状态机没接单源 DPOR/线性状态机。
3. **剩余 ~20–25% 属于外部语言/硬件规范（C 类）**：任何静态验证器都无法凭空推导出 Python `hash(True)==hash(1)` 或 SysV 位域打包规则，这类问题只能靠**严格差分预言机 + 跨编译器 ABI 对拍**机械化封死。

---

## 二、A 类（最高优先级）：14 处验证器/审计器自身失效清单

> **原则：在修任何业务/后端 Bug 之前，先让这些验证器彻底恢复 Fail-Closed，并给每一条配上“必须报红”的对抗负测！**

| 编号 | 失效的验证器/审计器 | 具体位置与失效机理 | 当前状态 / 修复动作 |
|---|---|---|---|
| **VF-01** | `taut` L0 同余与 `proof_kernel` | `crates/taut-prove/src/l0/{mod,eval}.rs`, `proof_kernel.rs`：`implies_mod_eq` 用 `rem_euclid`，把 `ensures x % 1 == 1` 误证为 `Proved`，且忽略负被除数截断余数符号。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-02** | `taut` L0 区间/同余域 | `crates/taut-prove/src/l0/{mod,eval}.rs`：`i128` 饱和算术把溢出端点当精确值，误证 `n*n*n == n*n*n*2` (`n=10^13`)。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-03** | `taut` Layer-3 依赖类型核 | `crates/taut-prove/src/dep_kernel.rs:495-506`：`Prop` 大消去仅查自由变量语法出现，放过 `mk : (n:Nat) -> P ((λ_,0) n)` 破坏证明无关性。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-04** | `taut` L0 + SMT BV 位运算 | `l0/eval.rs:335`, `smt/bv.rs:135`：窄无符号 `~(0 as UInt8)` 误按 `-1` / 64 位 `bvnot` 建模，误证 `((~(0 as UInt8)) as Int) < 0`。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-05** | `taut` LLVM 翻译校验器 (TV) | `taut-llvm/src/translation_validation/`：把 LLVM trap 分支转为前提假设，且表达式相等捷径跳过 trap 比对，误判 `ProvedEquivalent`。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-06** | `taut` Kova 翻译校验器 (TV) | `taut-kova/src/translation_validation.rs:282`：MIR 符号模型漏掉移位计数 trap，导致没抓出 Kova 后端漏发移位检查 (`01a P0-05`)。 | **✅ CLOSED (`taut#328`, `0fd93579`, 24/24 ALL-PLATFORM CI GREEN + `codex R1` 3 P1 closed — 18/18 `VF-*` ALL CLOSED!)** |
| **VF-07** | `taut` L0 Opacity + `sep_logic` + 核统计 + 量化/泛型别名 | `l0/mod.rs` 展开未 `reveal` 的 `@verify.opaque`；`sep_logic.rs` 丢弃分支资源状态且分数 `GhostCell` 缺 `alloc_id`；`proof_kernel` 计数虚高且 L3 离线导出退化为字符串 `"goal"` 替换；`db.rs` 增量缓存竞态；`--validate-lowering` `0 proved` fail-open；量化域界限/泛型别名展开与捕获避免替换漏洞。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + 31 轮 Codex 对抗加固)** |
| **VF-08** | `taut` `mir_linear` 跨 `await` 检查 | `crates/taut-verify/src/mir_linear.rs:1444`：`ExprKind::Await` 直穿未拦存活 `@linear`，取消丢帧导致线性资源静默泄漏 (`DEF-156`)。 | **✅ CLOSED (`taut#327`, `da4c185c`, 24/24 ALL-PLATFORM CI GREEN + `codex R5 APPROVE`, `E0862`)** |
| **VF-09** | `taut-kit/verifykit` 全部审计器 | `verifykit/{lean4_audit,pins,receipt}.taut`：公理审计只数行数不核定理集合、忽略跨行 `[propext,\n sorryAx]`、`Lean.trustCompiler`/`Lean.ofReduceBool` 因 `.` 分词永不命中、`pins.taut` 哈希漏掉 `@verify.*`/`pure` 修饰符且忽略 `proof_ref`！ | **✅ CLOSED (`taut-kit#7`, `d732a71f`, 4/4 CI GREEN + `codex APPROVE`)** |
| **VF-10** | `kova/scripts/verify_lean4.py` | `scripts/verify_lean4.py:62-109`：明确允许 `Lean.trustCompiler` 与 `Lean.ofReduceBool`，且按行数计数而非唯一义务 ID 集合。 | **✅ CLOSED (`kova#34`, `163d179a`, 14/14 CI GREEN + `codex APPROVE`)** |
| **VF-11** | `keel/tools/verify_lean4` + `model_check` | `verify_lean4/main.taut:102-143` 把 19 条 `sorry` 义务删成注释而不核对替换定理类型；`verify/model_check.taut:410` 的 `T1Reply` 迁移方向与 `kernel/ipc.taut` 完全相反！ | **✅ CLOSED (`keel#8`, `b8ced7fc`, 3/3 CI GREEN + `codex APPROVE`)** |
| **VF-12** | `gantry/mir/cert.taut` 证明核 | `mir/cert.taut:133-142`：盲信前端传来的循环区间 `[0,0]`，未独立校验证书来源与 SSA 定义，放过 `(i) = 1` 越界写 (`05 P0-02`)！ | **✅ CLOSED (`taut-lang/gantry#16`, `57d3d01f`, 4/4 CI GREEN + `codex APPROVE`; 354/354 `$GOROOT/test`, 90/90 Lean 4, 60/60 pins)** |
| **VF-13** | `kova` Track-C + `opt_proofs.taut` + Alive2 TV | ① `post_ra_verify` 止步于发射前，未覆盖 `emit_a64`/`emit_x64`（漏掉 `M_SYM_ADDR`、零溢写 peephole、`XMM14` 冲突、Win64 `XMM14-15`、`M_TAILCALL` 覆写 `ctx(0)`）；② `opt_proofs.taut` 存在循环证明 (`returns_twice`)、前提比实现强 (`dom_prop` `4096..2^30` vs `!=0`)、忽略 `poison` (`select.i1`)；③ `tv_32..34` 未隔离新 pass。 | **✅ CLOSED (`taut-lang/kova#35`, `ab4e2c03`, 14/14 CI GREEN + `codex R8 APPROVE`; 257/257 `live=0`, 78/78 pins, 156/156 Z3 peepholes, 4,262/4,262 Lean 4, 265,132×2 TestFloat, 3-stage DDC)** |
| **VF-14** | `wasmvm/cmd/wasmvm/spectest.taut` | `spectest.taut:854-956`：把任意错误（包括链接错误）都算作 `assert_trap`/`assert_exception` 通过，且混同 decode/validate、link/instantiate 阶段。 | **✅ CLOSED (`taut-lang/wasmvm#4`, `0b13d0e6`, 3/3 CI GREEN + `codex APPROVE`; 84/84 AOT `live=0` & Kova, Core 3.0 258/258, 8/8 modelcheck)** |
| **VF-15** | `taut` `db.rs` 增量缓存竞态 & `--validate-lowering` 空通过 | `taut-verify/src/db.rs` 无跨进程原子落盘；`taut-cli` `--validate-lowering` 在 `tv.proved == 0` 时静默通过。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN + `codex R31 APPROVE`)** |
| **VF-16** | 并发模型粒度失真（多 `load_acq` 撕裂快照盲区） | `keel` M3 `verify/model_check_m3.taut:394` 将 `MpscCommitClaim` 建模为单步原子读，未将生产代码 `core/ring.taut:360-362` 的 3 条独立 `kmem_load_acq` 拆成可交错微步，导致漏检满环并发撕裂快照 `(head=0, tail=15, claim=17)` 误报终态 `InvalidSlot`；同时 `RingIdx` 缺少 `where self <= RING_CURSOR_MAX` 精化约束，导致 R3 `<= RING_CURSOR_MAX` 越界逃逸编译期检查。 | **项目侧 ✅ CLOSED (`taut-lang/keel#9`, `ce9f4cb`, 3/3 CI GREEN + `codex R5 APPROVE`; Model 11 151 态安全+65 态反例、71/71 pin、24/24 模型、317/317 Lean 4)**；编译器侧真实原子 MIR 自动交错 DPOR 已纳入 Phase 2 路线图 |
| **VF-17** | Rust 侧 L0 抽象域与 TV 化简器缺少 Z3 自洽性差分对拍 | `taut#323` R16 检出 `exprs_patterns.rs:1244` 克隆 `L0Env` 继承外层同名 `int_kinds`（导致 `R { x = y }` 误证非负），以及 LLVM TV 5 处 fail-open（丢弃向量 `nsw`/`exact` 毒值标志、非函数数据全局误分派、`ptrtoint` 伪句柄编号碰撞、方法名解析遮蔽、手写 `bvshl(1,64)->1` 化简捷径）。根因是 Rust 侧验证器缺少 L0-vs-Z3 健全性交叉测试与 TV 化简规则 Z3 自检。 | **✅ CLOSED (`taut#323`, `6a8595a4`, 24/24 CI GREEN — 补齐全部必红负测 + L0-vs-Z3 Soundness Cross-Check + TV 移位化简 Z3 自检)**；持续 CI Fuzzer 纳入 Phase 2 |
| **VF-18** | `kova/mod_asm` 汇编器编码孤岛 | `kova/mod_asm` 此前未接入 Z3 `QF_BV` 编码-解码往返证明与 `llvm-mc` 逐字节对拍，导致 Wave 21 引入 `mov xN, xzr` 回归。 | **✅ CLOSED (`taut-lang/kova#36`, `84820a02`, 14/14 CI GREEN + `codex R7 APPROVE` — Wave 22 `kova 1.3.4` + `libkova.a` 已安装，8/8 `pack-check`、0 bitfield 重叠、`mod_asm` Z3 `QF_BV` + `llvm-mc` 字节差分)** |

---

## 三、B 类（次高优先级）：6 项结构性验证器/门禁升级（整类封杀 ~46 个 P0）

与其手工修补 46 个分散在 8 个仓的 Bug，不如把以下 **6 项通用验证能力** 固化进 `taut` 编译器、`kova` 与 `taut-kit`，让同类 Bug 今后在编译期/CI 期**彻底不可能再出现**：

### 升级 1 · 窄化转型 & 静默截断/兜底门禁（可覆盖 ~14 个 P0）
- **逃逸根因**：几乎所有仓都在热路径/边界上写了 `if x >= CAP { return / 0 }`、`callee & 65535`、`as UInt8` 静默截断，或对裸 `Int` opcode/AST 枚举写 `else { 0 }` 兜底（命中 `taut-compiler`、`taut-gpu`、`coro_kit`、`gantry`、`pivot`、`wasmvm`、`kova`、`carve`、`PR #321`）。
- **验证器方案**：
  1. 统一 `D-08` 语义（**彻底移除 `--strict-overflow` 双模式**）：默认严格检查整数溢出与窄化/变号 `as` 转型（L0/Z3 证明通过即 0 开销消去，未证明确定性 trap），显式 opt-out 用 `as?`（返回 `Result`）、`.wrapping_*` 或 `wrapping { ... }` 块，编译期零剩余 trap 用 `@verify.checkfree`，封堵 `PR #321 P0.4`、`pivot P0-07`、`kova P0-05`、`taut-kit P1-11`；
  2. 对编译器/内核/运行时中的关键容量常量（`SuspendState < 60`、`GcRootSlot < 48`、`QsbrSlot < 256`、`GpuDim`）统一改为 **`@distinct ... where` + `Result`**，严禁超界静默截断；
  3. 禁止对 IR/AST/Opcode 分派使用裸 `Int` + 静默 `else { 0 }`，改用闭集 `enum` + 穷尽 `match`（无无条件兜底返回成功值）。

### 升级 2 · “证明-生产单源绑定”与跨边界门禁（可覆盖 ~10 个 P0）
- **逃逸根因**：`keel` 证明了 `classify_user_exit_action` 但第一次探针没调它；`taut-evolve` 证明了 `field_pair_compat_code` 但运行时引擎没调它；`kova` 证明了 `A64SpillCache` 但零溢写 peephole 绕过失效接口；`taut-db/postgres` 读到 `'E'` 直接返回绕过 `'Z'`；`std/net/http` 缺 `ops.Drop`。
- **验证器方案**：
  1. 用 **`@linear` 令牌 + `@verify.gate`/`@verify.requires_gate`** 锁死多步协议与必须执行的校验（`PgError -> ReadyForQuery`、`SQLiteTx`、`SpillCache`、`UserExitProbe`、`VerifiedLensToken`），让“漏掉一步 / 绕过门禁”成为编译期 **`E0821`/`E0763`** 错误；
  2. `verifykit` / `taut verify-proofs` 升级为**强绑定校验**：① 禁止把 `sorry` 删成注释（必须在 Lean 中直接按原命题类型校验替换证明）；② 校验唯一声明集合、禁止 `Lean.trustCompiler`/`Lean.ofReduceBool`、多行公理严格解析；③ `@verify.pin` 哈希必须包含完整签名 + `@verify.*`/`pure` 修饰符 + `requires`/`ensures`；
  3. `audit_hygiene.py` 移除对 `taut-db`/`taut-gpu` 的 `H10` 豁免，新增 **`H16` 静态检查**：凡持有 OS FD / 句柄的结构体必须实现 `ops.Drop`。

### 升级 3 · Kova 后发射（Post-Emit）Track-C + 扩展 Alive2 TV + 链接器后置校验器（可覆盖 ~18 个 P0）
- **逃逸根因**：Kova 的 `post_ra_verify` 只验 MIR、不验真正发射出的机器指令流与原生链接器；Alive2 Z3 没建模 `poison`、`OP_INVOKE`、`FLAG_READONLY` 返回别名、窄 `i8` `ptr_add` 与 `sext`/`zext`。
- **验证器方案**：
  1. **Post-Emit Machine Track-C**：对 `emit_a64`/`emit_x64`/`emit_rv64` 发射的真实字节流做符号反汇编校验——校验 `A64SpillCache` 写集合、`XMM6–15` Win64 非易失保存/恢复、`M_TAILCALL` epilogue 不覆写传出参数寄存器（含 `ctx(0)` `X20`/`R13`）、`XMM14` 临时寄存器不撞源操作数；
  2. **扩展 KIR 差分 + Alive2 TV**：把 `ir/interp` 与每个优化 Pass 逐个做差分对拍，并将 `poison`、`invoke` 参数、`readonly` 返回指针、`sext`/`zext` 索引、窄 `ptr_add` 加入强制 Z3 TV 与模糊测试生成器；
  3. **Fail-Closed Post-Link Verifier**：链接器落盘前强制校验——每条 `TextReloc`/`DataReloc` 被恰好消费一次且目标可达、`RELOC_TAIL_PC` 只能写入 `B` 绝不能写入 `BL`、Debug COFF 与普通 COFF 数据段/重定位集合 100% 一致。

### 升级 4 · 单源并发/活性模型检测（Source-DPOR + 弱公平性）（可覆盖 ~11 个 P0）
- **逃逸根因**：`async_net` 饿死、`ConnPool` 耗尽、`taut-rt` 公平计数与阻塞池饥饿、`gantry` select/channel/panic、`pivot` NoGIL list/dict/biased-RC、`keel` IPC 均缺少“直接执行生产转移函数”的 DPOR + 活性模型。
- **验证器方案**：
  1. 规定每个并发原语/池/调度器的 `@verify.model_check` **必须直接调用生产纯转移函数**（禁止手写副本模型）；
  2. 为 `AsyncExecutor`、`BlockingPool`、`DbPool`、`gantry` channel/select、`pivot` biased-RC 补齐 **安全 + 弱公平活性（无永久饿死）+ Source-DPOR** 检验。

### 升级 5 · `gantry`/`carve` MIR 内存安全与根完整性校验器（可覆盖 ~8 个 P0）
- **逃逸根因**：`gantry` 漏发字符串边界检查、漏登记 GC 根（>48、channel 缓冲、pointer-key map、defer 参数包、内部指针）；`carve` 对 3 字节 struct 发 8 字节读写。
- **验证器方案**：
  1. `gantry` MIR 后置校验器：强制验证①每条字符串/切片/数组访存均由边界守卫或独立验证的 SSA 区间证书支配（修 `mir/cert.taut`）；②所有跨 safepoint 存活的受管指针均有合法根覆盖（超容直接编译报错）；
  2. `carve` MIR 后置校验器：强制验证所有聚合体 load/store 宽度 `<= object_byte_size` 且对齐合法。

### 升级 6 · 跨层级/跨编译器差分预言机强制门禁（覆盖剩余 C 类外部规范 + 后端等价）
- `wasmvm`：先修 `spectest.taut`（VF-14），再建立 5 层（栈解释 / 寄存器解释 / ARM64 JIT / AMD64 JIT / Kova）严格差分套件；
- `carve`：**跨编译器 ABI 对拍**（Clang 编译调用方 × Carve 编译被调方，双向覆盖小/中/大聚合体、HFA、可变参、虚函数返回）；
- `gantry` / `pivot` / `taut-compiler` / `taut-gpu`：分别与 Go 1.27 / CPython 3.14t / Rust 参考前端 / 标量数值参考建立自动化差分门禁。

---

## 四、按“先验证器、后修复”重排后的执行优先级

1. **阶段 0（立即执行 · 修复失效验证器 VF-01..VF-14）**：
   - `881ce7bf`（在途）：清零 `VF-01..VF-05` + `VF-07`（`taut` L0/BV/`dep_kernel`/`sep_logic`/LLVM-TV/`db.rs`）+ 全套必红负测；
   - 紧接 `DEF-149/150`：修 `VF-06`（`taut-kova` TV 移位 trap）+ `VF-08`（Gate 1 PR-B `E0862` 跨 `await` `@linear` + Rust 侧反射/窄 `@distinct` `as?`）；
   - 同步推进 **`taut-kit/verifykit`（VF-09）**、**`kova` 验证器（VF-10 + VF-13 + Post-Emit Track-C + Post-Link Verifier）**、**`keel`（VF-11）**、**`gantry/mir/cert.taut`（VF-12）**、**`wasmvm/spectest.taut`（VF-14）**。
2. **阶段 1（固化 B 类 6 项结构性门禁）**：让上述 6 大整类漏洞在 CI 中**自动报红复现**。
3. **阶段 2（在强验证器保护下清零各仓具体 Bug）**：所有修复必须由新验证器与负测机械背书，确保永不回退。
