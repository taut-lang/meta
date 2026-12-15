# Taut 生态 9 仓库架构健康与防腐化体检报告（2026-12-14）

> 审计范围：`/Users/lijie/source/taut-lang/{taut, kova, p9ir, keel, carve, gantry, pivot, wasmvm, taut-kit}`（全量只读实证扫描，零主观臆测）。

---

## 1. 全景健康度总览（9 仓库分级）

| 仓库 | 代码规模（核心语言） | 健康评级 | 架构亮点（保持） | 核心腐化/膨胀信号（必须早治） |
|---|---|---|---|---|
| **`taut-kit`** | `7,589` `.taut`（30 文件，`0` >700 LOC） | **A（良好但被闲置）** | 9 个纯 Taut 库极干净、86 条 Lean 4 证明 | **生态实际接入率 `0 / 4`**；`kova_sdk` 缺 `libkova` 动态加载器与 `.kbc` v1 构建器，导致下游仍复制胶水 |
| **`keel`** | `7,386` `.taut` + `582` `.S`（`0` Py/Sh/C） | **A-（精干）** | 模块极克制，最大内核文件仅 787 LOC，`0` 非 Taut 脚本 | `hal.S` 仍走 `clang -c`（已具备切 `kova as` 条件）；含死补丁 `namespace_user_rodata_syms`；M3 前缺每任务独立页表与 `.ex_table` |
| **`p9ir`** | `23,827` `.taut`（32 文件，`0` >1,500 LOC） | **A-（清晰，待瘦身）** | `OpSpec` 声明式语义抬升 + 200/200 Alive2 Z3，零编码器重复 | 约 **14%（`3,354` LOC）** 与 `kova/mod_asm` 重叠（`lexer`/`parser`/`ast`/`preproc`），待 `D-68` Phase 2 删减 |
| **`kova`** | `112,294` `.taut`（175 非测试，0 C 运行时） | **B+（分层极严，局部堆砌）** | **0 循环依赖**、`mod_coro` 100% 归零、`mod_asm` 零编码器重复（342 次直调 `target.*`） | **11 文件贴近 1,550 红线**（3 个已超 1,500）；`cli_compile` 与 `libkova` 重复；`opt/pipeline.taut` Stage 2+3 整段重复两份；`post_ra_verify` 锁步脆弱；`bindings/libkova.{h,rs,abi.json}` 过时孤儿 |
| **`carve`** | `56,431` `.taut`（82 文件，0 C/Py 产线代码） | **B（功能强，开始贴边膨胀）** | 零产线 C 胶水、58 `@distinct`、230 Lean 4 证明 | **12 个按里程碑命名的文件**（`*_m3..m9*`）；**2,974 LOC** C++ STL 头文件硬编码为 `.taut` 字符串拼接；复制 `setup-taut-kova`/`check_pins`/`verify_lean4`/`cli_os`；4 文件贴 1,458–1,497 LOC |
| **`gantry`** | `61,199` `.taut`（82 文件） | **B-（横向贴顶蔓延）** | 41 `@distinct` + 18 `@ffi.repr`，0 裸句柄字段 | `mir/` 膨胀至 **24 文件 / 24,269 LOC**，**12 文件卡在 1,455–1,492 LOC**；真实 MIR lowering 与临时 Go stdlib 拦截（`builder_stdlib`/`builder_go_spec`/`json_rt` 等 ~5k LOC）混杂；复制 CI/校验/`cli_os` |
| **`pivot`** | `52,354` `.taut`（74 文件） | **B-（里程碑切片化）** | 0 旧名/旧语法残留、66 `@distinct` | **`17` 个里程碑命名文件**（`*_m2/m3/m9/m10*`，含 46 行碎片 `stdlib_m9_extra.taut`）；`runtime/` 占全仓 55%（34 文件 / 29k LOC）；复制 CI/校验/`libkova` 加载器 |
| **`taut`** | `477,264` `.rs` + `57,133` `std/` + `13k` C11 + `123k` `.ll` | **B-（核心强，历史债最重）** | 唯一 `taut-kova` 是 100% MIR-only；`H1–H16` 与 `D-70` 健全 | **28,737 LOC 旧 AST 后端**（`taut-llvm`/`taut-codegen`/`taut-wasm`，`std/` 有 ≥76.9% 函数仍回退 AST！）+ **13,734 LOC 4 套重复类型推导**；**3 套运行时并存**（C11 + Pure-Taut + 123k 入库 `.ll`）；`std/` 含 34.2% Tier-2 框架；**`taut-dist` 含个人硬编码路径**；`CheckerCtx` 46.7k LOC 巨石；47 个 `.rs` 卡在 2,000–2,249 LOC |
| **`wasmvm`** | `43,688` `.taut` + `1,719` C + `578` Py | **C（急需止血重构）** | 性能与 Wasm 规范测试优秀 | **已在 `taut@main` 编译失败**（6 处未迁移的 `pub linear record`）；**无 `.github/` CI**；**8 个超大文件**（`arm64_jit.taut` **6,258 LOC**、`runner.taut` 3,216、`interp.taut` 3,169）；`wx_shim.c`（1,250）+ `shared_mem.c`（469）重复已有 `std.os.{vmem,net,args}` / `std.sync.futex` |

---

## 2. 四大系统性腐化根因（必须先于新功能止血）

### 根因 A（最高维护税）：`taut` 内部 **28.7k 行旧 AST 后端 + 13.7k 行重复类型推导**
- **`taut-kova`** 已证明 **100% 纯 MIR 后端完全可行**（`0` 处 `ExprKind::`/`Stmt::` 匹配，`885` 处 `MirInst::`）。
- 但 **`taut-llvm`**（`18,562` LOC AST emitter）、**`taut-codegen`**（`6,498` LOC AST emitter）、**`taut-wasm`**（`3,677` LOC AST emitter）仍背着全套旧 AST 后端；`taut-llvm/mir_lower.rs`（`2,122` LOC）与 `taut-codegen/mir_lower.rs`（`1,879` LOC）几乎整文件复制，且对任何带 `Record`/`Enum`/`Option`/`Result`/`List`/`Bytes`/`Tuple`/闭包/`Float32` 签名的函数都直接 bail-out 回退 AST（实测 `std/` ≥**76.9%**、`apps/taut-ai-bench/` ≥**74.2%** 回退 AST）。
- 同时，`taut-lower/types*.rs`（`3,016`）、`taut-llvm/fn_gen_infer.rs`（`1,684`）、`taut-codegen/fn_lower.rs`（`1,107` 逐行克隆）、`taut-kova/types*.rs`（`2,872`）在 `VerifiedHir` 之外各自维护 **4 套类型推导/方法解析**。
- **直接后果**：每次语言升级（`@distinct`、`D-60`、`DEF-80`、`DEF-96`）都必须改 4–5 份代码，且极易引发跨后端语义漂移。

### 根因 B（跨仓复制漂移）：**`taut-kit` 零实际接入，~7,400+ LOC 基础设施在 4–5 个仓库各自复制分叉**
1. `.github/actions/setup-taut-kova/action.yml`：在 `carve`（518）、`gantry`（570）、`pivot`（564）、`taut-kit`（556）中存在 **4 份独立分叉副本**（`2,208` LOC）。
2. `tools/check_pins/main.taut` + `tools/verify_lean4/main.taut`：在 `carve`/`gantry`/`pivot` 重复 **2,446 LOC**（其中 `verify_lean4` 有 182 行逐字相同），与 `taut-kit/verifykit` 及编译器内置 `taut verify-proofs --pins` 重叠。
3. `libkova` 动态加载器 + `.kbc` v1 编码器：4 份实现（`carve` 164、`gantry` 238、`pivot` 289+560、`wasmvm` C+2,395），根源在于 `taut-kit/kova_sdk` 缺统一 `libkova_ffi` 与 `.kbc` v1 builder。
4. `cli_os.taut` 裸 `_NSGetArgc`/`__p___argc` 解析：在 `carve`、`gantry`、`p9ir`、`keel`、`wasmvm` 复制 5 份，现已完全被 `std.os.args.argv()`（`taut#260`）取代。

### 根因 C（结构与卫生安全债）：**紧急卫生项 + `std/` 1.0 冻结倒计时 + 三套运行时**
1. **`crates/taut-dist`（8,988 LOC 孤儿 crate）含个人硬编码本地路径**：`crates/taut-dist/src/openai_responses.rs:94-95` 硬编码 `"/Users/lijie/source/dast.ai/dast-os/.data/secrets/local.env"`，且仍挂在核心 `Cargo.toml` `default-members` 与 `release.yml`。
2. **`std/` 仍有 34.2%（19,565 LOC）Tier-2 领域框架**（`nn`/`ai`/`gpu`/`ui`/`db`/`web`/`evolve`/`interop`）：必须在 1.0 冻结前按 `D-69` Phase 2 迁往 `packages/*`，否则 `taut api check` 会永久锁死膨胀的 `std` API 面。
3. **三套运行时维护税**：`taut-rt-src/c/`（`13,035` LOC C11）+ `packages/taut-rt{,-core}/`（`18,258` LOC Taut）+ 入库 Git 的 `123,256` LOC 生成 `.ll` 文件（`crates/taut-rt-src/ir/*.ll`）。
4. **`wasmvm` 断链与巨石文件**：6 处 `pub linear record` 已无法在 `taut@main` 编译；无 CI；8 个文件超 1,500 LOC（最高 `arm64_jit.taut` 6,258 LOC）；`1,719` LOC C 胶水重复已有 `std`。

### 根因 D（贴上限横向膨胀 + 里程碑命名）：**文件上限倒逼机械切分而非领域建模**
- `taut`：`47` 个 `.rs` 卡在 `2,000–2,249`（`H15` 2,250 上限），`CheckerCtx` 单个 god-struct 挂载 `46,716 LOC / 37 文件`。
- `kova`：`11` 文件贴近 `1,550` 上限，`cli_compile.taut` vs `libkova.taut` 双套管线，`opt/pipeline.taut:415-555` Stage 2+3 整段重复两份且连跑两次 `optimize_mem_func`，`post_ra_verify.taut` 锁步匹配脆弱（Wave 15B / 18 反复踩坑），`bindings/libkova.{h,rs,abi.json}` 过时孤儿。
- `pivot`（17 个 `*_m2/m3/m9/m10*` 文件）、`carve`（12 个 `*_m3..m9*` 文件 + 2,974 行字符串拼接头文件）、`gantry`（12 个 `mir/builder_*.taut` 卡在 `1,455–1,492` LOC 且与临时 stdlib 拦截混杂）。

---

## 3. 建议分阶段“先止血、后推进”执行路线图

> 原则：**先止血（Phase A）→ 消重与核心收敛（Phase B）→ 再全面推进新功能与“验证即优化三连击”（Phase C）**。当前在途收尾项（`kova#28`、`carve#13`、`gantry` M10、`pivot` M10）先干净落盘，不中途折腾。

### Phase A — 紧急止血 & 低风险高 ROI 清理（1–2 天，立竿见影）
1. **A1 (`kova#29`)**：修复 `DEF-107`（P0 AArch64 `a64_step_zero_gpr_mask` `ldp` 静默误编译 + Lean 4 & G1 Z3 永久证明）+ 顺带清理 `bindings/libkova.{h,rs,abi.json}` 孤儿文件、合并 `opt/pipeline.taut` 重复 Stage 2+3 分支、拆开 `emit_a64`/`isel`/`aarch64` 超 1,500 行文件，统一 `cli_compile` 与 `libkova` 编译/DWARF 入口。
2. **A2 (`taut` 紧急卫生 + `D-69` Phase 2)**：
   - 立即删除 `taut-dist` 硬编码个人路径并将其移出核心 `default-members`/`release.yml`（或归档至外部工具仓），修正 2 处残留 `spindle` 链接与 `AGENTS.md` §1 依赖表漂移；
   - 执行 **`D-69` Phase 2**，将 `19.6k LOC` Tier-2 框架迁出 `std/` 至 `packages/*` 并更新 `api/taut0.7.txt`。
3. **A3 (`wasmvm` 止血复健)**：
   - 修复 6 处 `D-62` `@linear pub record` 编译恢复；补齐 `.github/workflows/ci.yml`；
   - 用 `std.os.{vmem,net,args}` + `std.sync.futex` 裁掉 `shared_mem.c`（469→0）和大部分 `wx_shim.c`（1,250→<350）；
   - 将 `arm64_jit.taut`（6,258 LOC）等 8 个巨石文件按领域拆分到 `<= 1,500 LOC`，替换 `scripts/bench_*.py`。

### Phase B — 架构去重与单一事实源收敛（核心降本增效，做完后迭代提速 2–3×）
1. **B1 (`taut-kit` 真正落地 + 删 ~5,000 LOC 跨仓复制)**：
   - 为 `taut-kit/kova_sdk` 补齐共享 `libkova` FFI 动态加载器 + `.kbc` v1 二进制构造器；
   - `carve`/`gantry`/`pivot`/`wasmvm`/`keel`/`p9ir` 统一引用 `taut-kit/.github/actions/setup-taut-kova@<sha>`、改用 `std.os.args.argv()` 删掉全部 `cli_os.taut`、用 `taut verify-proofs --pins` + `verifykit` 瘦身 `check_pins`/`verify_lean4`。
2. **B2 (`taut` 消除 28.7k 旧 AST 后端与 13.7k 重复类型推导 — 最关键长期投资)**：
   - 补强 `MirType`/`MirProgram` 语义元数据（已由 `taut-kova` 验证可行）并补全 `VerifiedHir`；
   - 分两步把 **`taut-llvm`** 与 **`taut-codegen`** 统一收敛为 **100% MIR-only**（彻底删除 `18.6k + 6.5k = 25.1k LOC` 旧 AST emitter 与重复 `fn_gen_infer.rs`/`fn_lower.rs`），把 `taut-lower` 剩余启发式解析迁入 `VerifiedHir`；
   - 拆分 `CheckerCtx` 子状态、收紧 `H15` 上限（`2,250 → 1,800 → 1,500`）并规划退场入库 `.ll` 冗余。
3. **B3 (`D-68` Phase 2 + 前端去里程碑命名)**：
   - `p9ir` 复用 `kova/mod_asm` Plan 9 前端（净减 ~2,800–3,000 LOC）；`keel` 切 `kova as`（零 `clang -c`）并删 `namespace_user_rodata_syms`；
   - `pivot` 按领域重组 17 个 `*_mN*` 文件、`carve` 整理 12 个 `*_mN*` 文件并将 2,974 行 C++ 头文件外置为真实头文件、`gantry` 将 `mir/builder_*` 与临时 `stdlib_shims/` 明确分层；
   - `kova` 将 `post_ra_verify.taut` 从锁步匹配重构为值集合等价验证，合并 `autovec_*` 共享仿射归纳变量分析。

### Phase C — 在干净底座上全速推进“验证即优化三连击”与语言/OS 进化
- **Proof-Driven Optimization 三连击**（因 B2 收敛为 100% MIR-only，只需写 1 份 MIR 传递而非改 4–5 套后端！）：
  1. 接通 `proved_nonzero_divs` + `proved_safe_shifts`；
  2. 向 KIR / LLVM IR 下传 `range`（非负除法右移化、DCE、窄位宽）与 `pure`/`noalias`（跨调用 LICM/去重载）；
  3. 配合循环 0-bounds/0-ovf 全面打通 Kova 热循环自动向量化。
- 继续推进 `D-66`（显式 `inout`）+ `DEF-102`、`keel` M3 隔离（独立页表 + `.ex_table`）及 12-runtime Wasm 静机基准。
