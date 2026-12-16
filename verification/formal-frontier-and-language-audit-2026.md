# Taut 语言收敛盘点与 2025–2026 形式化前沿完整调研报告

> **基线**：`taut/main` @ `d00d3bfb`（`taut#329` 已合并：`type` 默认名义 distinct + 上下文 `alias` + `--warn-redundant-checks`），含已确认排期的 Wave L-1（5 项）与 Wave L-2a/L-2b（5 项 + `From`/`TryFrom` 统一），死守 `D-01` **35 个硬关键字**。

---

## 第一部分：基于当前语言收敛设计的全量盘点

### 1.1 收敛后的语言全貌核对

| 维度 | 最终设计 | 关键字增量 | 证明核 TCB 增量 |
|---|---|---|---|
| **名义与别名** | `type` 默认零成本名义 distinct；上下文 `alias` 透明别名（已合并 `d00d3bfb`） | 0 | 0 |
| **模块化 Trait 实现** | `impl XTrait for Type {}` 跨文件聚合包内固有方法 + `D-61` Liskov 检查（Wave L-1） | 0 | 0 |
| **后缀关键字链式家族** | `x.await` · `x.as(T)`/`x.as?(T)`/`x.as!(T)`/`x.wrapping_as(T)` · `x.match(Pat)`/`x.match { ... }` · `T.type`/`x.type -> comptime TypeInfo`（Wave L-1） | 0（全复用 `await`/`as`/`match`/`type`） | 0 |
| **前端精简糖** | 目标类型推导 `.Variant` · 具名字段枚举变体 + 变体级 `where` · 可选链 `?.`/`?[`（Wave L-2a） | 0 | 0 |
| **类型与契约统一** | `ops.From[T]`/`TryFrom[T]` 统一 `.as`/`.as?`/`.as!` 与 `?` 单跳错误提升 · 非逃逸闭包单态化 + 带契约函数类型（Wave L-2b） | 0 | 0 |

---

### 1.2 精简建议（Pruning —— 坚决砍掉历史双轨与冗余）

遵循“**同一件事只保留一种最正交的写法**”，在 Wave L-1/L-2 与 7 仓生态收敛完成后，明确列出 **6 处必须裁撤/收敛的冗余**：

1. **移除 `std.core.ops.Into[T]`（[std/core/ops.taut:71](file:///Users/lijie/source/taut-lang/taut/std/core/ops.taut#L71-L73)）**
   - *理由*：Rust 同时保留 `From` 与 `Into` 是因为 `.into()` 缺乏后缀 `x.as(T)` 语法；在 Taut 中 `x.as(T)` 直接左到右解析 `impl From[S] for T`。保留 `Into[T]` 只会平白增加 trait 重复与孤儿规则冲突。**只留 `From[T]` + `TryFrom[T]`**。
2. **7 仓收敛完成后，立即将 3 组过渡语法警告升为硬错误并删除旧分支**：
   - `@distinct type`（`W0452` → 硬错误）
   - 前缀 `await expr`（`W0453` → 硬错误，仅保留 `expr.await`）
   - 中缀 `x as T` / `x as T?`（`W0454` → 硬错误，仅保留链式四件套；`import a as b` 保留）
3. **退场过程式布局/反射自由函数**：
   - 待生态切换至 `T.type.size` / `T.type.align` / `T.type.name` / `T.type.offset_of(f)` / `x.type.*` 后，将旧过程式 `comptime size_of[T]()`、`align_of[T]()`、`offset_of[T, f]()`、`type_name[T]()`、`type_info[T]()` 标为 deprecated 并按版本周期清理，消灭 OOP/过程式双轨。
4. **盘点并退场旧 `mutate` 块包装**：
   - 目前带 `where` 不变量的 `record` 的 `inout self` 方法已自动在所有出口（含早 `return`）检查不变量恢复；核查 `std/` 与 `packages/` 中残余的 `mutate { ... }`，若无不可替代语义则弃用移除。
5. **去 `@verify` 化属性瘦身**：
   - 将 `@verify.opaque`、`@verify.trigger`、私有 `pure`、帧 `modifies`、`record where` 投影全部下沉为编译器自动推断（仅作高级调优逃生舱保留）；
   - 对外只保留 **6 个高意图架构属性**：`@verify.checkfree`（零 trap SLA）、`@verify.gate` / `@verify.requires_gate`（安全支配门禁）、`@verify.sealed`（封闭多态去虚化）、`@verify.pin`（Lean 4 锚定）、`@verify.model_check`（协议状态空间检测）、`@verify.taint`（零开销信息流污点）。
6. **名义 `type` 转换入口去冗余**：
   - 统一鼓励 `80.as(Port)` / `n.as?(Port)` / `port.as(Int)` 作为首选语义入口，`.raw()` 仅保留用于 `extern "C"` / `@ffi.export` 边界显式拆包。

---

### 1.3 优化调整建议（Refinement —— 上线前必须封死的 5 个细节边缘）

1. **【关键文法防坑】`.Variant` 与“跨行 `.method()` 链式调用”的解析歧义**
   - [exprs.rs:488-493](file:///Users/lijie/source/taut-lang/taut/crates/taut-syntax/src/parser/exprs.rs#L488-L493) 允许跨换行继续 `.method()` 链式解析：
     ```taut
     foo()
     .Idle   // 若不区分大小写，会被误解析为 foo().Idle 字段访问！
     ```
   - *精准规则*：在跨行链式预读时，**若换行后 `.` 紧跟首字母大写的 `PascalCase` 标识符（枚举变体），绝不续接为上一行的字段/方法访问**（Taut 字段与方法严格遵循 `snake_case`，枚举变体严格 `PascalCase`），同时 `.Variant` 仅在期望枚举类型明确的位置（实参、返回值、带标注 `let`/字段、`==`/`!=`、`match`/`.match(...)`）生效，未知期望类型直接 fail-closed 报错。
2. **浮点数与整数互转的显式舍入语义（严防静默 NaN / 精度丢失）**
   - `.wrapping_as(T)` 严格限定**仅补码整数**（非整数直接编译报错）；
   - `Int32 -> Float64` / `Int16 -> Float32` 数学无损，允许 `x.as(Float64)`；
   - `Int64 -> Float64`（`|x| > 2^53` 会舍入）与 `Float -> Int`（存在 NaN/Inf/小数截断）：`x.as(Int)` 仅在编译期可证无损且有限时通过，否则 `E0413`；显式有损浮点转型走 `.trunc_as?(Int)` / `.round_as?(Int)` / `.floor_as?(Int)` 或 `x.as!(Int)`，杜绝 IEEE-754 静默 UB。
3. **`x.match(Pat)` 对具名字段枚举简写的防误绑守卫（`E0306`）**
   - Wave L-2a 引入具名字段变体后，必须同时拦截 `x.match(OutcomeUnknown { exited, .. })` 中的隐式变量绑定简写（要求写 `exited: true` 或 `exited: _`），否则会悄悄重新打开“误把字段名当新变量绑定”的洞。
4. **`x.type.*` 静态求值卫生性与泛型元素访问**
   - 明确 `x.type.*` 绝不在运行期求值 `x`、不消耗 `@linear` 变量、且编译期拒绝 `impure_fn().type.*`（根除 C `sizeof(f())` 副作用陷阱）；
   - 顺手在 `TypeInfo` 上暴露 `elem` / `type_args`（如 `arr.type.elem.size`），避免写 `arr[0].type.size` 时触发对下标 `0` 的误解。
5. **`impl XTrait for Type {}` 的一致性与可见性铁律**
   - 仅聚合与 `impl XTrait for Type {}` 处于**同一包**的固有 `impl Type` 方法（防止跨包孤儿劫持），且当 `XTrait` 与 `Type` 均为 `pub` 时强制被聚合方法满足可见性要求。

---

## 第二部分：2025–2026 形式化语言、工具链与前沿研究完整调研

### 2.1 主流形式化语言与验证工具最新进展与路线图（2025–2026）

| 生态 / 工具 | 定位与核心范式 | 2025–2026 关键突破与里程碑 | 未来计划 / 演进重心 | 对 Taut 的直接启示 |
|---|---|---|---|---|
| **Lean 4**<br>（v4.19 → v4.34–v4.36，Lean FRO） | 依赖类型定理证明器 + 函数式/命令式语言 | • **转向 6 个月滚动路线图**（Year 4 Part 1: 2026.9–2027.2）<br>• **`grind` + `funCC`**（v4.27+）：函数值同余闭包、共享 E-Graph、异步 IDE 模式 `grind +locals`<br>• **`bv_decide` + `SymM` 预处理器**（v4.34）：位向量→CaDiCaL SAT→**LRAT** 独立证书核验，支持结构体拆分/枚举/UF CEGAR/反例<br>• **`vcgen`（取代 `mvcgen`）+ `sym =>`**（v4.30+）：原生命令式 WP 验证条件生成与符号化简<br>• **并行 Elaboration**（v4.19+）、稳定 **Module System**（v4.27）、**外部核核验 `lake check --paranoid` + `nanoda`**、v4.34 修复 AI 对抗测试发现的内核路径 | 全面承接 AI 数学与 Vericoding 基础设施；Verso Blueprints 依赖图文档；`CSLib` 与 C++ 标准库 Lean Manifests 规模化形式化 | 1. 加速内化 `simp`/`grind+funCC`/`bv_decide+LRAT+SymM` 到 `taut-prove`<br>2. 把 `taut-prove::proof_kernel` 与 Pure-Taut `taut-kernel` 做成 **双实现 `--paranoid` 交叉核验 + AI 对抗 Fuzz** |
| **Verus**<br>（Rust SMT 系统验证器） | Rust + SMT（Z3）+ 幽灵状态/存储协议 | • **VerusBelt（PLDI 2026）**：首次在 Iris/Rocq 中机械化证明 Verus 扩展类型系统（cells/invariants/resource algebras/lifetimes/并发）的语义可靠性<br>• **Atmosphere（SOSP 2025）**：Rust+Verus 实用验证操作系统内核；Asterinas `CortenMM` 落地<br>• **AutoVerus（OOPSLA 2025）/ VeriStruct / KVerus / MS PDD Kit**：LLM 自动合成循环不变量与证明修复<br>• `verus-analyzer`、`verusfmt`、**`verus-spec-check`**（规约完备/可靠审计） | 降低真实工程演进中的“证明震荡（proof churn）”；深化 AI 代理 + Verus 闭环 | 1. `CoreTautSoundness.lean` 对标 VerusBelt 补全 Perceus RC + `Suspend` 取消 + `taint` 非干涉<br>2. 对标 **`verus-spec-check`** 建 Taut 规约空洞/变异测试门禁 |
| **F\* & Pulse / PulseCore**<br>（PLDI 2025 → 2026） | 依赖类型 + 并发分离逻辑（CSL）DSL | • **PulseCore（PLDI 2025）**：F\* 内嵌非直谓并发分离逻辑（动态不变量、高阶幽灵状态、later credits 步进索引），累计 **31,000+ 行**验证代码（OCaml 5 风格任务池、DICE 安全启动）<br>• 用类 Rust 语法写 Pulse 提取到 C / Rust / OCaml | 优化符号执行 + 分离逻辑堆求解与 Z3 协同；扩展异步/消息传递/效应处理器的分离逻辑库 | Taut Layer-3 `import std.proof` 的分离逻辑自动化可借鉴其堆帧符号执行思路，但死守 `D-13` 隔离 |
| **Creusot**（v0.14–v0.16）<br>& **Charon + Aeneas** | Rust 演绎验证（Why3/Z3）与纯函数式翻译（→ Lean 4 / Rocq） | • **Creusot**：Pearlite 契约 + **预言变量（Prophecies `^y`）** 推理可变借用 + `unsafe` 指针验证 + `rust-analyzer` 集成<br>• **Charon（LLBC）+ Aeneas**：把 Rust 可变借用翻译为纯函数式模型进 Lean 4，深度应用于**以太坊 zkEVM（Plonky3、RISC Zero）**并结合 AI tactic prover | 扩大生产密码学/标准库/协议栈的 Lean 4 自动证明覆盖 | 反衬 Taut **MVS + `inout` 独占定律**的结构性优势：95% 日常代码天然无可变借用别名，无需预言变量或外部翻译层即可直出纯数学 VC |
| **Kani & AWS `verify-rust-std`** | Rust MIR 位精确有界模型检测（CBMC） | • AWS + Rust Foundation 标准库验证计划（34,000 函数，多工具：Kani/ESBMC/VeriFast/Flux）<br>• **`Autoharness`**：在 MIR 层自动生成全符号输入验证驱动，CI 每次提交自动跑 **16,000–16,700 个 harness** | 持续扩大 `core`/`alloc`/`std` 自动化无 UB 验证覆盖 | **直接引入 `taut check --autoharness`**：对 `std/` 和 `packages/` 无测试 `pub fn` 自动生成满足 `where`/`requires` 的符号驱动批量验 0 trap / 0 UB |
| **Flux**（Rust 精化类型）<br>& **Quint**（现代 TLA+） | 液态精化类型（Liquid Fixpoint） / 现代可执行 TLA+ | • **Flux**：在 Rust 所有权/强更新之上叠加 `i32{v: v > 0}` 与 **Liquid Fixpoint** 自动不变量推断，大幅降低标注量<br>• **Quint**：类 TS 语法 + REPL + 随机仿真器 + 模型检测，成 AI 辅助协议建模热门目标 | Flux 推进真实 Rust 工程低标注验证；Quint 推进“协议先仿真后编码”与 AI 协同 | Taut 天然融合两者优势（`type` `where` 精化 + `@verify.model_check` 同源生产代码）；核心可借鉴 Flux 的 **Liquid Fixpoint** 自动推断消除手写 `invariant` |
| **Dafny**<br>（AWS / MSR，2025–2026） | 自动活跃验证语言（Boogie/Z3）→ 多目标编译 | • **全面转向 Vericoding 中间语言**（*DafnyPro*、*DafnyCOMP*）：LLM 生成已证 Dafny → 编译至 Go/Rust/Python/C#/Java<br>• **DTest**：用验证引擎自动衍生边界单测与死代码检测<br>• 探索交互式证明模式与可调自动化以抑制 SMT 脆弱性 | 解决 SMT 脆弱性与 AI 编程可信落地 | 吸收 **DTest 思路**：用 L0/Z3 反例与可达性分析自动生成回归用例与死分支检测 |
| **Rocq 9.0–9.3**（原 Coq）<br>+ **Iris** + **Diaframe 2.0** + **RefinedC** | 交互式定理证明 + 高阶并发分离逻辑自动化 | • 2025.3 正式更名 **Rocq 9.0**，加速迭代至 9.3；`rocq-iris` 同步跟进<br>• **Diaframe 2.0**：基于**双向溯因（bi-abduction）与线性逻辑编程**自动求解 Iris 目标，覆盖无锁队列上下文精化与逻辑原子性<br>• **RefinedC**：基于无回溯 **Lithium** 逻辑编程自动化验证底层 C | 自验证信任链硬化、AI 证明工程探索、无锁并发全自动证明 | Taut Layer-3 `std.proof` 并发原语证明自动化可吸收 **Diaframe 2.0 双向溯因**，显著降低无锁结构证明门槛 |
| **SPARK Ada** / **Frama-C 34** / **Idris 2 v0.8** / **Isabelle2026** | 航电安全 / C 静态分析 / QTT 依赖类型 / HOL 证明器 | • **SPARK**：*GNAT Foundry: Intersection*（AI 辅助将遗留/AI 代码提升至 SPARK Silver/Gold，适配 DO-178C/ISO 26262 + MC/DC）<br>• **Frama-C 34.0 "Selenium"**：C23 对齐、Ivette 现代 Web UI、Eva+WP+MetAcsl+LTest/LUncov<br>• **Idris 2 v0.8.0**：RefC 唯一变量即时释放（近 Perceus）、改进构造子下终止检查<br>• **Isabelle2026**：原生 Apple Silicon + cvc5 Alethe 证明重建 | 传统高安全领域全面引入 AI 辅助规约提升与自动化覆盖分析 | 1. 借鉴 Frama-C **Eva（抽象解释）+ WP（演绎）深度耦合**<br>2. 借鉴 SPARK **分级认证（Bronze/Silver/Gold）**，与 Taut `--trust-report` 的可信锥分层完美对应 |

---

### 2.2 五大跨领域前沿研究支柱（2025–2026 PLDI / POPL / OOPSLA / CAV / SOSP）

1. **支柱一 · Vericoding 范式迁移与“规约变异测试”成为头号瓶颈**
   - Martin Kleppmann、DARPA **PROVERS**（*Pipelined Reasoning of Verifiers Enabling Robust Systems*）、Harmonic **Aristotle**（IMO 金牌后已商用切入 C/Verilog CI 持续验证）、DeepSeek-Prover / AlphaProof / Leanstral 共同确立了 2026 年的新定律：**“人拥有规约，AI 拥有实现与证明，确定性小核拥有最终裁判权”**。
   - **暴露出的头号新风险**：AI 可以轻松证明一个**空洞/过弱甚至前提矛盾的规约**（*Garbage-in, Mathematically-Proved-Garbage-out*）。2025–2026 前沿最核心的对策就是 **Specification Mutation Testing（规约变异测试）+ 前置条件非空洞性检查（Vacuity Check）**。
2. **支柱二 · CHC（约束 Horn 子句）与 IC3/PDR 自动不变量合成**
   - **CHC** 已成为程序验证、循环不变量推理与终止分析的通用 IR；Z3 内置的 **Spacer**（IC3/PDR + MBP 模型投影）与 **Quic3**（量化数组不变量）、**SygSpacer**（语法引导）、**Liquid Fixpoint** 正结合 LLM 假设模板（*Quokka* / *Clause2Inv*），把“手写循环不变量”彻底自动化——且合成器本身**不在 TCB 内**，合成结果由独立小核验真。
3. **支柱三 · 可证 SMT 证书（Alethe / CPC / Eunoia / LRAT）与稳定性工程（Mariposa / Cazamariposas）**
   - `cvc5` 推进 **Alethe** + **CPC / Eunoia** 无空洞细粒度证明，由 **Carcara** / **Ethos** 独立复核；SAT 侧由 **CaDiCaL + LRAT** 独立复核；
   - **Mariposa** 与诊断工具 **Cazamariposas** 将“SMT 证明脆弱性（改变量名或升级求解器就超时）”从玄学变成可量化、可精确定位到单条量词/trigger 的工程学科。
4. **支柱四 · 证明式 E-Graph 与等价饱和（`egglog` / Verified E-Graphs / Versioned E-Graphs）**
   - `egglog`（Datalog + 等价饱和）正向 **POPL/PLDI 验证 E-Graph** 与 **版本化 E-Graph（支持条件分支/归纳证明）** 演进——不仅用于 ML/张量图和底层编译器优化，更开始承担**机械化代数等价替换与可核验证书生成**。
5. **支柱五 · 组合式编译验证（VeriISLE · Alive2 · DimSum）**
   - 行业已放弃“全手动从头写一个 CompCert”的沉重路线，转向三条高杠杆路径：
     - **VeriISLE（Cranelift / OOPSLA）**：用 SMT 对照正式 ISA 语义（ARM ASL / x86-64）验证声明式指令选择与窥孔改写规则链；
     - **Alive2 / `backend-tv`**：按每次编译做有界翻译验证（Refinement Check），实战捕获大量 LLVM UB 与优化器 bug；
     - **DimSum（Rocq/Iris）**：去中心化多语言组合精化，允许独立验证跨语言/跨 FFI 边界。

---

## 第三部分：Taut 形式化与编译器能力的 7 项高杠杆加强建议

> **定位判断**：Taut 已经在「MVS 无别名一阶 VC + 同源生产模型检测 + 零 GC 原生自举后端 Kova + `QF_BV` 翻译验证 + 反能力剧场门禁」上形成了全球稀缺的结构性护城河。以下 **7 项加强（0 新增硬关键字、0 TCB 膨胀）** 将直接把 Taut 推向 2026 全球形式化系统语言天花板：

### Tier 1 · 最高 ROI（直接解决真实痛点与 Vericoding 核心壁垒）

| 优先级 | 加强项 | 对应前沿技术 | 解决的具体问题 | 工程成本 & TCB 影响 |
|---|---|---|---|---|
| **S1** | **`taut check --spec-mutate` + 自动 Vacuity Check** | `verus-spec-check` / 规约变异测试 / Dafny `DTest` | 根治 AI 与人工写出“永远成立的弱 `ensures`”或“前提自相矛盾的 `requires` 假绿”（如先前 `cap_attenuate_rights` 反思）；自动检验每条 `requires` 可满足（SAT）且每条 `ensures` 能杀死变异体 | 中低（~400 行 CLI/AST 变异驱动）；**0 TCB 增量** |
| **S2** | **Z3 Spacer CHC（`HORN`）自动循环不变量合成** | CHC / Spacer / Quic3 / Flux Liquid Fixpoint | 消灭日常代码中 **80% 手写 `invariant`**！当 L0 与基础归纳无法直接闭合循环时，自动导出 `(set-logic HORN)` 请 Z3 内置 Spacer 合成不变量，再交由 L0/零依赖证明核复核 | 中（复用已有 Z3，无新外部依赖）；**0 TCB 增量**（Spacer 仅作提示生成器） |
| **S3** | **Lean 4 原生引擎内化（补齐 `funCC` + `SymM`）与双实现 `--paranoid` 核审计** | Lean 4 `simp` / `grind+funCC` / `bv_decide+LRAT+SymM` / `nanoda` | 在已排期 P1–P3 基础上吸收 `funCC` 与 `SymM`；打通 `taut-prove::proof_kernel`（Rust）与 `packages/taut-kernel`（Pure-Taut）**双核交叉复核**，并加入 AI 对抗 Fuzz 压测证明核本身 | 中（已有两套内核骨架）；**反而大幅缩小 TCB 风险** |
| **S4** | **Kova `VeriISLE` 规则表验证 + 局部证明式 E-Graph 等价替换** | Cranelift VeriISLE / `egglog` / Alive2 | ① 对 Kova 的 AArch64/x86_64/RISC-V 窥孔与指令选择规则用 `QF_BV` 对照 ISA 语义自动验错；② 借助局部 E-Graph + `QF_BV` TV 兑现**“形式化等价替换为更高效实现”**（位域打包、模幂、SIMD 向量化、边界消去），持续反超 C/Rust 性能 | 中高（分步进 Kova）；**0 TCB 增量**（全程受 `QF_BV` TV 兜底） |

### Tier 2 · 中长期护城河深化（生态规模化与顶级可信根）

| 优先级 | 加强项 | 对应前沿技术 | 解决的具体问题 |
|---|---|---|---|
| **S5** | **`taut check --autoharness`（标准库零样板全覆盖）** | AWS Kani `Autoharness`（16,700 harnesses/commit） | 对 `std/` 与 `packages/` 中所有 `pub fn` 自动构造满足 `where`/`requires` 的符号输入，批量证明 0 trap / 0 溢出 / 0 越界，结果直出 `--trust-report` |
| **S6** | **`Mariposa` 归因定位升级 + `cvc5` Alethe/Carcara 95%+ 覆盖** | `Cazamariposas` / `cvc5` Alethe + Carcara | 把已有 `audit_mariposa_stability.py` 升级为“不稳定量词/trigger 精确报错器”，并在 CI 用独立 Carcara 核验 L1 证书，彻底消除证明脆断 |
| **S7** | **`CoreTautSoundness.lean` 升级至 VerusBelt + DimSum 级别（+ `std.proof` Diaframe 溯因）** | VerusBelt（PLDI 2026）/ DimSum / Diaframe 2.0 | 补全 Perceus RC 复用安全、`MirTerminator::Suspend` 取消线性守恒、`@verify.taint` 非干涉定理、跨 C-FFI 组合精化机械证明；在严格隔离的 `import std.proof` 内引入双向溯因简化无锁并发原语证明 |

---

## 第四部分：已确认的总体推进次序与 Pure-Taut 原生实现准则

> **用户已确认准则（2026-12-16 锁定）**：
> 1. §1.2（6 项精简）、§1.3（5 项边缘规则）与 §3（S1–S7 前沿加强）**全部采纳**；
> 2. **原生内建于 `taut` + Pure-Taut 优先（对齐 `D-75`）**：后续所有形式化升级（S1–S6 及 Phase A/B/C）全部**原生内建在 `taut` 仓库与工具链内**（`taut check` / `taut verify` / `taut build`），**禁止做成外部脚本或第三方外挂工具**；凡属新形式化引擎与核验器（`--spec-mutate` 变异驱动、`--autoharness`、LRAT / Alethe 独立核验、`simp`/`grind+funCC`/`bv_decide` 核心求解模块、`VeriISLE` 与局部 E-Graph 优化、Mariposa 稳定性归因），优先直接用 **Pure Taut** 实现在 `packages/taut-kernel/`、`packages/taut-compiler/verify/` 与 `kova` 中（自身接受 Taut 验证与 `@verify.pin`，Stage-0 Rust 仅留薄桥接层直至 Stage-3 全自举接管）。

1. **当前在轨（本周内收口）**：合并 `taut#330`（`DEF-177~181`）→ 重跑并合并 `carve#16` 与 `pivot#11` → 落地 **Wave L-1**（5 项）→ 落地 **Wave L-2a + L-2b**（5 项 + `From`/`TryFrom` 统一 + 移除 `Into[T]`）→ 重装本机 `taut`。
2. **生态一次性大收敛**：7 仓统一迁移至新语言表面（含 OOP + 名义 `type` + 链式语法）+ 撤掉 3 组旧过渡语法 + `keel/arch` 70/30 形式化升级 + `USize`/`ISize`。
3. **形式化跃升波次（整合 S1–S7 与原 Phase A/B/C）**：
   - **第一批（立竿见影）**：`--trust-report` + 4 项零语法低成本增益 + **S1（Vacuity Check + `--spec-mutate`）** + **S5（`--autoharness` 雏形）**；
   - **第二批（自动化引擎跃迁）**：**S2（Z3 Spacer CHC 自动循环不变量）** + **S3（Lean 4 `simp`/`grind+funCC`/`bv_decide+LRAT+SymM` 内化 + Rust/Pure-Taut 双核 `--paranoid` 交叉核验）**；
   - **第三批（后端极致与顶级元理论）**：**S4（Kova VeriISLE + 证明式 E-Graph 性能优化）** + **S6（Mariposa 归因 + Carcara）** + **S7（VerusBelt/DimSum 级 `CoreTautSoundness.lean`）** + Gate 2（分布式底座）并推进 `dast-os-v3`。
