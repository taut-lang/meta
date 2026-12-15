# Taut-Lang 全生态终态蓝图：项目矩阵、统一门户网站、工程底座拉平与可复用 Taut 扩展库规划

> **定位**：基于统一的高性能形式化系统语言 **Taut** 与零 LLVM 验证后端 **Kova**，构建覆盖 **系统编程、C/C++、Go、Python、WebAssembly、Plan 9 汇编、AI & GPU 加速** 的**全栈可验证计算生态**。  
> **实施策略**：先确认本蓝图与本地网站预览版 → 审核通过后分解至 `taut-lang.github.io` 与各子项目独立迭代。

---

## 一、终态全生态项目矩阵（Languages × Capabilities × Platforms）

```mermaid
flowchart TB
  subgraph L4["应用与领域框架（Domain Stacks & Bridges）"]
    AI["taut-ai<br/>AI 算子 / Autograd / GGUF / 分布式训练"]
    WEB["taut-web<br/>契约 Web / SQLite / Redis"]
    DESK["taut-desktop<br/>Native GUI + WebView IPC"]
    GAME["taut-game<br/>零 GC SoA ECS / PBR / 物理"]
    PYB["taut-python<br/>CPython 零拷贝双向桥"]
  end

  subgraph L3["多语言编译器与运行时（全部纯 Taut + Kova，零 LLVM）"]
    ANVIL["Anvil<br/>ISO C89–C23 / C++98–C++26<br/>--verify-c / Contracts"]
    PLUMB["Plumb<br/>Go 1.24–1.28<br/>零 Go/LLVM 依赖"]
    SPINDLE["Spindle<br/>无 GIL Python 3.13t/3.14t+<br/>Tier-2 JIT / CPython C-API"]
    WASMVM["WasmVM<br/>WebAssembly 3.0<br/>WASI P1/P2/P3"]
    P9IR["p9ir<br/>Plan 9 .s → KIR<br/>Z3 Alive2 验证"]
  end

  subgraph L2["核心语言与通用底座（Shared Pure-Taut Foundation）"]
    TAUT["Taut 核心语言 & 编译器<br/>零 GC / MVS / L0·L1·DPOR·Lean 4 / 4层覆盖率"]
    LIBS["8 个通用纯 Taut 扩展库<br/>diag · cli-kit · lsp-kit · testkit · benchkit · verifykit · fmt-lint · kova-sdk"]
  end

  subgraph L1["统一代码生成与形式化后端（Kova）"]
    KOVA["Kova 后端 & 零 cc/ld 链接器<br/>KIR Block-Param SSA · NEON/AVX2 · Track-C · 3,461+ Lean 4 · Alive2 Z3"]
  end

  subgraph L0["全平台硬件目标"]
    CPU["CPU: AArch64 · x86_64 · RISC-V 64/32 · ARM32 · Xtensa · Wasm32"]
    GPU["GPU / AI: Metal · CUDA · Vulkan SPIR-V · WebGPU WGSL · CPU SIMD"]
    OS["OS: macOS · Linux · Windows (x64/ARM64) · Bare-Metal · Browser"]
  end

  L4 --> L3
  L4 --> TAUT
  L3 --> TAUT
  L3 --> LIBS
  LIBS --> TAUT
  TAUT --> KOVA
  L3 --> KOVA
  KOVA --> CPU
  KOVA --> GPU
  KOVA --> OS
```

### 全项目能力总表（终态规划 vs 当前实测基线）

| 项目 / 仓库 | 定位与覆盖语言 | 核心独特优势 | 目标平台矩阵 | 形式化 & 验证覆盖 | AI / GPU 角色 |
|---|---|---|---|---|---|
| **[`taut`](https://github.com/taut-lang/taut)** | 核心系统/AI/GPU 编程语言 | 零 GC（MVS + Perceus + Biased-RC）、原生渐进式形式化、单源 C11 运行时、4 后端（Kova/LLVM/JIT/MIR） | macOS / Linux / Windows / Wasm32 + Metal / CUDA / Vulkan / WebGPU | L0 + L1 Z3 + L2 DPOR + L3 依赖类型核 + 15 条 `CoreTautSoundness` Lean 4 + `--validate-lowering` | `std.gpu` HAL、`std.nn.gguf`、`std.ai` 零拷贝推理原语 |
| **[`kova`](https://github.com/taut-lang/kova)** | 零 LLVM 多架构优化后端与原生链接器 | 编译比 LLVM 快 **1.9×–11.6×**，Wave 13 在 `xor`/`saxpy`/`sum_i64`/`deflate`/`crypto` 已反超 LLVM/Clang `-O3`；原生零 `cc`/`ld` 链接 | AArch64 / x86_64 / RV64 / RV32 / ARM32 / Xtensa / Wasm32 + Metal / CUDA / SPIR-V / WGSL | 常开 Track-C 后置校验 + 44+ Alive2 `2^64` + **3,461+ 生产直连 Lean 4** + 37+ 源码锚点 | 所有前端（Taut/Anvil/Plumb/Spindle/WasmVM）的共同 SIMD/FMA/GPU 发射引擎 |
| **[`anvil`](https://github.com/taut-lang/anvil)** | 独立 ISO C89–C23 & C++98–C++26 编译器 | **北极星：全部已定案 C23/C++26 提案 + 自编完整 `libc++`/`libc++abi`/`libunwind` + 公开全测试集通过 + 编译与运行全面超越 Clang/LLVM**；零 LLVM；当前编译快 Clang **1.27×–4.35×**、`bench_gemm` & `rw05` 已反超 Clang `-O3`；内置 `--verify-c` 与严格 `-std=`/`-f*` 隔离 | macOS ARM64 / Linux x64·ARM64 / Windows x64·ARM64 / RV64 / Wasm32 / Freestanding | `c-testsuite` **220/220 (100%)** → GCC `c-torture` / `g++.dg` / 上游 `libc++` 套件 + **128 直连 Lean 4** + `--verify-c` | 编译 CPython C 扩展（NumPy/PyTorch 内核）与 C/C++ AI 库进入 Spindle/Taut |
| **[`plumb`](https://github.com/taut-lang/plumb)** | 独立 Go 1.24–1.28 编译器 | **北极星：`llgo2/test/std`（13/13）与 `$GOROOT/test`（161/161）全面通过 + 编译与运行性能全面超越官方 Go 与 `llgo2`**；零本地 `go` / LLVM 依赖；前端无栈协程（`taut-coro-kit`）+ TLAB GC + `p9ir` Plan 9 `.s` + Anvil 零胶水 C 互操作；当前 `llgo2/test/std` **12/13**、`$GOROOT/test` **110/161**、核心 5/5 胜 Go（C 回调 **3.43×**） | macOS / Linux x64·ARM64 / Windows x64 (`stdcall` + PE-COFF) | `$GOROOT/test` + `llgo2/test/std` + **64 直连生产 Lean 4**（三色 GC / SwissTable / 通道不丢唤醒）+ 43 源码锚点 | 与 Taut/Kova 共享底层，支持云原生 AI 服务与控制面零胶水调用内核 |
| **[`spindle`](https://github.com/taut-lang/spindle)** | 无 GIL 高性能 Python 3.13t/3.14t+ 运行时 | **北极星：全面兼容 Python 3.14t 标准（`Lib/test` + C-API 源码编译）+ 性能超越 CPython/PyPy/Codon + 生态无缝整合 + 超越 Mojo**；默认 0 注解自动 Tier-1→Kova Tier-2 分层 JIT + 可选 `@spindle.kernel`/`@spindle.struct` + 零胶水 `import .taut`；当前 4 核无 GIL **28.7×**、`nbody` **49.3×**、PEP 3149 ABI 隔离 + Anvil 编 C 扩展 | macOS ARM64 / Linux x64·ARM64 / Windows x64 (`.spindle-314t-*.{so,pyd}`) | PEP 703 偏向 RC / 双锁排序 / QSBR / C3 MRO **119 直连 Lean 4** + 8 模型检测 + CPython 3.14 差分套件 | **Python AI 生态入口**：无 GIL 编排 + 自动向量化 JIT + 零拷贝直调 `taut-ai`、`.taut` 与 Anvil C 扩展 |
| **[`p9ir`](https://github.com/taut-lang/p9ir)** | Plan 9 `.s` → Kova KIR 直接翻译器 | 覆盖 Go 1.20–1.28 五架构标准库汇编，消除手写汇编黑盒 | amd64 / 386 / arm64 / arm / riscv64 | **200/200 Alive2 Z3 `unsat`** + 3-Layer `p9verify`（954 指令 × 34,536 向量差分，已反哺修复上游 36+ 真 bug） | 加速 Plumb 里的密码学 / SIMD / 数学标准库汇编内核 |
| **[`wasmvm`](https://github.com/taut-lang/wasmvm)** | 高性能 WebAssembly 3.0 + WASI P1/P2/P3 引擎 | CoreMark **52,503**（反超 Wasmtime 与 Node V8，内存仅 V8 的 1/17）；Tier-1 秒开 + Kova Tier-2 满血算力 | macOS / Linux / Windows / 嵌入式边缘 | 14,510+ 证明 + Core 3.0 259/259 + WASI P1 72/72 + Threads 15/15 | 沙箱化跨平台插件与边缘/浏览器端安全 AI 推理载体 |
| **[`taut-ai`](https://github.com/taut-lang/taut-ai)** & **[`packages/taut-python`](https://github.com/taut-lang/taut/tree/main/packages/taut-python)** | AI 算子、GPU 加速与 CPython 双向桥 | 形式化张量形状/边界证明；统一 Metal/CUDA/Vulkan/WebGPU 调度；CPython 零拷贝加速 **55×–2,541×** | CPU SIMD + Apple Metal + NVIDIA CUDA + Vulkan + WebGPU | 张量维度/步长静态证明 + 数值精度差分检验 | 横贯 **Taut 原生 + Spindle Python + CPython (`taut-python`) + 浏览器 AI Demo** 的统一 AI 引擎 |
| **`taut-web` / `taut-desktop` / `taut-game`** | 领域应用框架 | 契约驱动 Web、原生桌面 WebView IPC、零 GC SoA ECS 游戏与 3D 物理 | 桌面 / 服务端 / 浏览器 | 路由/迁移契约、`@mem.no_heap` 帧预算验证 | 展示 Taut 全栈生产落地能力 |
| **`setup-taut` / `homebrew-tap` / `taut-vscode`** | 分发、CI Action 与 IDE 插件 | 一键安装全生态工具链、统一 GitHub Action 与多语言 IDE 体验 | macOS / Linux / Windows / VS Code / Zed | — | — |

---

## 二、为什么必须“双轴整合”而非孤立子站？（四大横向专题）

如果只按仓库列 7 个孤立卡片，用户完全看不出 **“为什么同一个团队要做 Taut + Kova + Anvil + Plumb + Spindle + WasmVM + p9ir”**。总体网站必须把**横向贯通能力**作为一级导航：

1. **专题 A：跨语言原生形式化验证（Cross-Language Verification Hub）**
   - 串联 **Taut（L0/L1/DPOR/L3/Lean 4）→ Anvil（`--verify-c` + C++26 Contracts）→ Kova（Track-C + 3,461 Lean 4 + Alive2 `2^64`）→ `p9ir`（200+ Z3 + 3-Layer `p9verify`）→ Plumb/Spindle/WasmVM（直连生产 Lean 4 + 源码锚点）**；
   - 公开真实 **Defect Ledger（形式化与校验器抓到的 36+ 真实 Bug 案例库）**、**四层覆盖率规范（Codecov LCOV + SARIF + 四象限 + 双栏 HTML）**、以及 **何时用 SMT vs 何时用 Lean 4 的 6 条工程边界**。
2. **专题 B：跨语言 AI & GPU 加速（Unified AI & GPU Stack）**
   - 展示同一套 Kova GPU/SIMD 底座如何同时服务 **4 条 AI 路径**：
     - 纯 Taut 零 GC AI（`taut-ai` + `std.gpu` + `std.nn.gguf`）；
     - **CPython 用户**零改造提速（`packages/taut-python`：`xor` 2,541×、`saxpy` 266×、`sum_i64` 201×）；
     - **Spindle 无 GIL Python**（多核 28.7× + 自动 Tier-2 JIT + `@spindle.kernel` + Anvil 编译 C 扩展）；
     - **浏览器 / 边缘端**（Taut Wasm AI Demo + WasmVM 沙箱推理）。
3. **专题 C：同构在 Kova KIR 上的零边界互操作（Zero-LLVM Polyglot Stack）**
   - 展示 **Python（Spindle）↔ Taut ↔ C/C++（Anvil）↔ Go（Plumb）↔ Plan 9 `.s`（p9ir）↔ Wasm 3.0（WasmVM）** 共享 Kova KIR、PEP 3118 零拷贝内存、无 GIL 并发互调以及跨语言编译/运行性能优势。
4. **专题 D：实时数据驱动的基准与合规中心（Live Scoreboard & Benchmarks）**
   - 聚合所有仓库 CI 产出的 `site/metrics.json`（带 commit SHA、硬件环境、严格遵循 `D-53` 绝不混加异构证明层），一张页面横向对比：
     - **性能**：Kova vs LLVM/Clang、Anvil vs Apple Clang、Plumb vs Go、Spindle vs CPython 3.14t、WasmVM vs Wasmtime/V8、`taut-python` vs CPython；
     - **合规性**：`c-testsuite`（220/220）、`$GOROOT/test`、`llgo2/test/std`、Wasm Core 3.0（259/259）、`p9verify`（954×34,536）；
     - **测试 & 形式化双覆盖率**：每仓实时动态行/分支覆盖率 + 安全证明率（0 `unknown`）+ Lean 4 定理数（0 `sorry`）。

---

## 三、总体网站 + 独立子站联邦架构（兼顾整合体验与独立迭代）

### 3.1 URL 拓扑与解耦发布模型

| 路径 | 归属仓库 | 定位 | 独立迭代机制 |
|---|---|---|---|
| `/` | `taut-lang/taut-lang.github.io` | **统一总入口**：生态全景、场景选型器、四大横向专题入口、统一上手向导、统一多语言 Playground 入口、实时聚合基准与证明看板 | 通过 `scripts/sync_ecosystem_manifests.py` 定时/事件拉取各子站 `site/manifest.json` + `site/metrics.json` 重建聚合视图，**不耦合各子站业务代码** |
| `/get-started/` | `taut-lang.github.io` | **统一 30 秒上手向导**：按角色（系统/AI/C++/Go/Python/Wasm）一键给出安装命令与最小可运行示例 | 片段从各仓 `site/manifest.json` 的 `quickstart` 抽取并经各仓 **DocTest 实跑验证** |
| `/capabilities/` | `taut-lang.github.io` | 四大横向专题：`verification` / `ai-gpu` / `polyglot-interop` / `platforms` | 总站维护叙事骨架，具体数据与代码样例引用各子站校验通过的片段 |
| `/playground/` | `taut-lang.github.io` → 嵌入 `/taut/playground/` + 扩展模式 | **统一多语言演练场**（Phase 1：Taut + KIR + 形式化检查 + 浏览器 AI Demo；Phase 2：通过 Wasm 编译的 Anvil `--verify-c` / p9ir / Plumb / Spindle 子模式切换！） | Wasm 产物由各自仓库 CI 独立编译发布，门户提供统一语言切换壳 |
| `/benchmarks/` & `/verification/` | `taut-lang.github.io` | **全生态实时基准 + 形式化 & 覆盖率仪表盘** | 100% 由各仓 `site/metrics.json` 驱动，附带 commit SHA 与复现命令 |
| `/taut/` · `/kova/` · `/anvil/` · `/plumb/` · `/spindle/` · `/p9ir/` · `/wasmvm/` | 各自仓库 `site/` | **独立子站**：各自语言文档、教程、规范、API、changelog、专属测试与基准细节 | 各自随功能 PR 同步更新 `docs/` + `site/`，在各自 CI 跑 **DocTest** + 独立部署 GitHub Pages；顶部共用同一套轻量 `eco-nav` 生态切换条 |

### 3.2 子站与总站的“契约接口”（每个项目仓仅需维护两个标准 JSON）
1. **`site/manifest.json`**（人工维护、CI 校验 Schema）：项目一句话定位、核心优势 3 条、支持的语言/平台标签、30 秒上手命令与代码（**被该仓 DocTest 实跑校验**）、子站文档导航索引。
2. **`site/metrics.json`**（CI 自动生成、禁止手改）：`commit_sha`、`updated_at`、分层形式化计数（`l0_fast` / `l1_smt` / `lean4_direct` / `lean4_metatheory` / `model_checks` / `unknown` / `pins`）、公开测试集通过率、动态测试覆盖率（`line_pct` / `branch_pct`）、同机基准数据。

> **为什么这套联邦架构最稳？**
> - 修改 Anvil 的 C++20 文档或跑出新基准，只需要在 `anvil` 仓提 PR（自带 DocTest 校验 + 自动更新 `anvil/site/metrics.json`），总站自动同步最新数据，**零跨仓手工复制粘贴，绝不出现文档代码跑不通或数字过期**。

---

## 四、统一 README 黄金模板（所有 14 个仓库拉齐）

每个仓库根目录 `README.md` 必须做到 **60 秒内让外部开发者看懂价值并跑出第一个结果**：

1. **Hero 区块**：一句话核心定位 + 规范 Badge 行（`CI 4-Platform` · `Test Coverage (Codecov)` · `Formal Safety (0 unknown)` · `Lean 4 (0 sorry)` · `Zero LLVM` · `Website & Playground`）。
2. **Why `<Project>`?（3–5 条可量化差异化优势）**：直接给硬数据（速度倍率、内存倍率、形式化抓到的真实 bug、零外部依赖），不说空话。
3. **30-Second Quickstart（全部代码块由 DocTest 在 CI 实跑！）**：安装（`brew` / 一行脚本 / `taut`）→ 编译/运行最小真实样例 → 体验核心杀手锏（如 `anvil --verify-c`、`spindle` 无 GIL 多线程、`plumb test`）。
4. **Honest Benchmarks & External Compliance**：明确机器环境、竞品版本、校验和一致声明，以及诚实的已知短板/路线边界（`D-53`）。
5. **Verification & Coverage Transparency**：分层列出 L0/L1/ModelCheck/Direct Lean 4/Source Pins/Test Coverage + 一键复现命令。
6. **Platform Support Matrix & Ecosystem Links**：清晰 OS × Arch 支持表 + 链接回总门户 `https://taut-lang.github.io/` 及上下游协作项目（如 `Spindle` 明确链接 `Anvil`、`Kova`、`Taut`）。

---

## 五、全生态工程底座拉平计划（7 大能力齐平）

| 能力维度 | 现状参差 | 拉平目标（所有核心仓统一标准） |
|---|---|---|
| **1. 文档测试（DocTest）** | 仅部分手写脚本抽查，README / `docs/` 代码块容易随 API 演进失效 | 统一 **`taut doctest`**（由共享库 `taut-testkit` 驱动）：自动提取 `README.md` / `docs/**/*.md` / `site/` 与源码 `///` 文档注释中的 ` ```taut ` / ` ```c ` / ` ```cpp ` / ` ```go ` / ` ```python ` 代码块，按属性（`ignore`/`compile_fail`/`verify_fail`）在 CI 实跑验收 |
| **2. 单元测试 + 验收测试** | 各仓各自手写 `tools/run_tests`、`tools/run_e2e`（代码大量重复） | 统一使用 `taut test` + 共享 **`taut-testkit`**（统一超时、512 MiB RSS 护栏、差分 Oracle 比对、外部权威套件按 SHA 自动缓存拉取） |
| **3. 形式化验证体系** | `kova`（3,490 Lean 4 已进 Linux CI）、`plumb`（64 直出）、`spindle`（119 直出）、`anvil`（128 直出）均已**删镜像直连生产** | 全部仓库强制 **3 层验证 + 零镜像直连生产 `--export-lean4` + `0 sorry` `#print axioms` CI 实跑 + Marmot 源码锚点（由共享 `taut-verifykit` 统一执行）** |
| **4. 格式化与 Lint（Fmt / Lint）** | `taut fmt` 已有，但缺少统一可扩展 Lint 引擎；Anvil/Plumb/Spindle 各自语言前端的 fmt/lint 工具链未齐平 | 沉淀 **`taut lint`**（规则引擎 + `--fix` + SARIF）与共享 **`taut-fmt-lint`**；同时为 `plumb fmt`/`vet`、`anvil-format`/`anvil-tidy`、`spindle fmt`/`lint` 复用同一套诊断与格式化基础设施 |
| **5. LSP & 编辑器插件** | 仅 `taut-cli lsp` + `packages/taut-vscode` 完善；`kova`/`anvil`/`plumb`/`spindle` 均无 LSP | 提炼纯 Taut **`taut-lsp-kit`**（JSON-RPC 2.0、增量文档、错误恢复、Hover/Goto/Completion/Diagnostic/InlayHint/CodeAction/ProofGoals），一次建设复用到 `kova-lsp`、`anvil-lsp`、`plumb-lsp`、`spindle-lsp` 与统一的 **Taut-Lang VS Code / Zed 扩展套件** |
| **6. 四层测试 + 形式化覆盖率** | **已在 Taut PR #242 (`ef709f3f`) 落地并安装**（`taut test --coverage` + `taut coverage`） | 全仓统一接入 `taut coverage`：Codecov（纯动态 `lcov`）+ GitHub SARIF 行内标红 + PR Sticky Comment 四象限 + 双栏 HTML Artifact + `--diff-base` 门禁 |
| **7. 多平台 CI & 指标发布** | 4 平台 CI 已成型，但各仓 workflow 存在大量重复 YAML | 统一抽取到 `taut-lang/setup-taut` 复合 Action + Reusable Workflows（4 平台矩阵 + 缓存 + 自动生成并校验 `site/metrics.json`） |

---

## 六、提炼 9 个通用纯 Taut 扩展库（统一多包仓库 `taut-lang/taut-kit` — 已定案）

抽离 **9 个零外部依赖的纯 Taut 通用库**，**统一归集在单一多包仓库 [`taut-lang/taut-kit`](https://github.com/taut-lang/taut-kit)**（统一版本发布、统一 CI 门禁、零跨仓同步成本，各项目经 `taut.toml` git 依赖按子包引用，同时保持 `std/` 精简稳定符合 `ADR-0008`）：

| 库名 | 职责与核心能力 | 直接受益仓库 |
|---|---|---|
| **`taut-diag`** | 源码 `SourceMap`/`Span`、多标签彩色终端错误渲染（rustc/ariadne 风格）、**SARIF v2.1.0 序列化**、LSP `Diagnostic` 转换 | 全部 7 个编译器/引擎 |
| **`taut-cli-kit`** | 声明式 CLI 参数/Flag 矩阵解析、子命令路由、`--help`/`--version` 生成、终端表格与进度条 | 全部 CLI 工具 |
| **`taut-testkit`** | 统一 E2E/验收/差分测试框架、跨平台进程 `timeout` + 512 MiB RSS 监控、**Markdown/源码 DocTest 提取执行器**、外部套件 SHA 缓存下载器 | 替代 `anvil`/`plumb`/`spindle`/`p9ir` 重复的 `tools/run_*` |
| **`taut-benchkit`** | 统一预热/中位数/IQR/峰值 RSS 采集、竞品校验和比对、自动输出 Markdown 表与标准 `site/metrics.json` | 替代各仓重复的 `tools/bench` |
| **`taut-verifykit`** | 统一 Marmot 式语义 Token-Hash `check-pins`（含 `--self-test`）、纯 Taut Lean 4 审计器（`0 sorry` + `#print axioms` + `--export-lean4` 驱动）、`D-53` 证明汇总 | **立刻统一替代 4 份重复的 `tools/check_pins` 与 `tools/verify_lean4`** |
| **`taut-coro-kit`** | **前端无栈协程四阶段通用分析与布局库**（`MaySuspend+StaticParam` 传播、跨挂起点反向活性、按状态分区的 Disjoint-State 帧槽位复用省 40–70% 内存、精确 `ptrdata` 前缀生成；支持 Pull 与 Push-based 模型） | **Taut、Plumb、Anvil、Spindle 四大前端共享（取代低层 `kova/mod_coro` 拆分器）** |
| **`taut-lsp-kit`** | 通用 LSP 3.17 JSON-RPC 2.0 传输层、VFS 文档增量同步、Semantic Tokens / Hover / Definition / Completion / CodeAction / ProofGoals 协议骨架 | `anvil-lsp`、`plumb-lsp`、`spindle-lsp`、`kova-lsp` |
| **`taut-fmt-lint`** | Wadler-Lindig Pretty-Printer 文档组合子、声明式 Lint 规则注册与 `--fix` 文本补丁应用器 | `taut lint`、`plumb fmt/vet`、`anvil-tidy`、`spindle lint` |
| **`taut-kova-sdk`** | 强类型纯 Taut Kova KIR/KBC Builder、`libkova` 动态/静态统一绑定封装、跨平台目标三元组与原生链接器封装，以及从 `wasmvm` 提炼的 **Tier-1 + 后台 Kova Tier-2 分层 JIT/OSR 调度器** | `anvil`、`plumb`、`spindle`、`p9ir`、`wasmvm` |

---

## 七、生态五层边界、五条互通总线、统一无栈协程与 `wasmvm` 五大角色（已定案）

### 7.1 五层严格分工（彻底杜绝重复造轮子）
1. **Layer 1 — `taut` 语言核 & 精简 `std/`**：语言本体 + L0–L3 形式化验证 + Lean 4 桥 + 4 层 `taut coverage` + 基础 `std/`（含极薄公共协议 `std/gpu/common`、`std/nn/dlpack`、`std/nn/gguf`）。
2. **Layer 2 — `kova` 语言无关后端基础设施**：KIR SSA + AEGraph/Loop/MemOpt/AutoVec + Track-C + Alive2 Z3 + 3,490 Lean 4 + 可插拔共享模块（`mod_gc` 精确栈图、`mod_simt` GPU、`mod_wasm`、`libkova.{a,dylib}` + C/Rust/Python 外部嵌入绑定）+ **核心通用 `musttail`（Track-C 校验）与跨过程逃逸/HALO/SROA**。
3. **Layer 3 — `taut-lang/taut-kit` 共享纯 Taut 工程底座**：9 大通用库（含 `taut-coro-kit` 与 `taut-verifykit`）。
4. **Layer 4 — 多语言前端 & 互操作桥**：`anvil`（全生态唯一 C/C++ 前端，同时赋能 Plumb `cgo`、Spindle C 扩展、未来 `taut-bindgen import-c`）、`plumb`（Go + `p9ir` Plan 9 `.s`）、`spindle`（独立 Python 3.14t 无 GIL 运行时）、`packages/taut-python`（面向存量 CPython 3.10–3.14 的零头文件双向桥，同一份 `.taut` 扩展双吃 CPython 与 Spindle）、`packages/taut-bindgen`（7 语言导出）、`wasmvm`。
5. **Layer 5 — 垂直领域包 & 外部生态**：`packages/{taut-ai, taut-web, taut-desktop, taut-game, taut-evolve, taut-math-proofs, taut-vscode}` 与外部 C/C++/Go/PyPI 生态。

### 7.2 全生态五条标准化互通总线
1. **总线 ① C-ABI + `taut-bindgen` + Anvil 头文件前端**：零外部 Clang/GCC 依赖打通全语言源码/ABI 互调。
2. **总线 ② KIR / `.kbc` 跨语言 LTO（生态内超快车道）**：Taut / Anvil / Plumb / Spindle / P9IR 共享同一 KIR，`kova` 链接层支持多前端 `.kbc` 合并内联与逃逸消除，击穿 FFI 墙。
3. **总线 ③ DLPack + PEP 3118 Buffer**：`std.nn.dlpack`、`taut-python` `PyBufferView`、`spindle` `memoryview`、`taut-ai`、`std.gpu` 全走 0 拷贝张量/显存描述符。
4. **总线 ④ Wasm Component (WIT) + `wasmvm`**：浏览器 Playground、`taut-vscode`、服务端/AI Agent 安全微沙箱共享同一安全载体。
5. **总线 ⑤ 统一 `D-53` 形式化验证 & 覆盖率回执**：多语言混合工程输出同一份可机检的 JSON / SARIF / HTML 报告。

### 7.3 统一前端无栈协程架构（废弃低层 `kova/mod_coro` 拆分器）
- **四语言全部统一在前端 MIR 拆无栈状态机**（彻底避开 LLVM `CoroSplit` 语义丢失与 phase-ordering 灾难）：
  - **Taut**：**MVS + Push-based 无栈协程**——无自引用指针（零 `Pin`）→ 99.99% 原生栈 `TrySync` 零分配 → 结构化 `await`/`select` 值内嵌 Frame Fusion（0 分配 + `O(1)` `musttail` 调度）→ 线性类型（`E0821`）编译期证明零悬垂回调 → detached 链式任务借 Perceus RC=1 原地复用近零分配。
  - **Plumb（Go）& Spindle（Python）**：沿用 `llgo2` 实证路线（`MaySuspend+StaticParam` + `TrySync` + `Frame Fusion` + `Loop Strip-Mining` 三级防饿死抢占 + 精确 `ptrdata` 帧），一套机制通吃 Native / Wasm（零 Asyncify）/ 32–256 KB 裸机 MCU。
  - **Anvil（C++20）**：前端 Sema/MIR 按 ISO C++20 规范拆状态机 + Kova `musttail` 零栈增长对称转移 + HALO。
- **Kova 后端**：废弃旧的 `mod_coro/coro_split.taut` 原型拆分器，改为在 Ring-0/Opt 核心提供模型中立的 `musttail`（+ Track-C 校验）与跨过程逃逸/堆转栈（HALO）/SROA。

### 7.4 `wasmvm` 五大深度生态角色
1. **全生态多语言零风险微沙箱**：Taut/Anvil/Plumb 均可编至 Wasm32，在 `libwasmvm`（2.67 MiB RSS / 10.9 ms 热启 / CoreMark 52,503）里近原生速度隔离运行第三方插件与 UDF。
2. **AI Agent 超轻可验证代码执行沙箱**：联合 `taut-ai`，以远轻于 Docker/V8 的成本提供 14,510 条形式化证明保护的本地/边缘 Agent 执行沙箱。
3. **孵化全生态通用分层 JIT 引擎**：`wasmvm` 落地“Tier-1 秒开 + 后台 Kova Tier-2 异步 OSR 升级 + `.twc` 缓存”后，直接抽入 `taut-kova-sdk` 复用到 **Spindle Python JIT**。
4. **门户 Playground + `taut-vscode` + WIT 跨语言通用二进制载体**。
5. **端到端形式化验证高性能 VM 标杆**（14,510 Taut 前端证明 + 3,490 Kova Lean 4 后端证明，性能反超 Wasmtime 与 Node V8）。

---

## 八、历史遗留、旧实现更新与去重清理台账（强制随阶段清零）

| 清理项 | 所在仓库与具体路径 | 遗留/重叠原因 | 目标清理动作与验收标准 |
|---|---|---|---|
| **CL-01** | `taut`: `std/interop/python/` + `std/interop/python_shim.c`（23.5 KB） | 早期 C shim 原型，与零头文件纯 Taut `packages/taut-python` 及 `spindle` 重叠 | 审计并迁移全部调用点 → PR 删除 `std/interop/python/` 与 `python_shim.c`，更新文档指向 `packages/taut-python`（CPython 桥）与 `spindle`（独立 3.14t） |
| **CL-02** | `kova`: `mod_coro/coro_split.taut` + `mod_coro/coro.taut` | 早期单基本块低层 IR 拆分器原型（0/4 前端使用），与“前端统一无栈协程 + Kova 核心 `musttail`/HALO”定案冲突 | 在 Kova 引入 Ring-0 `musttail` + HALO/SROA 后，PR 标记废弃并清理 `mod_coro` 旧拆分器及关联死代码 |
| **CL-03** | `taut`: `crates/taut-lower/src/async_cfg.rs` vs `crates/taut-kova/src/lower.rs:43` | `async fn` 状态机仅在 `taut-lower`（LLVM 路径）实现，`taut-kova` 尚未接入 | 将前端无栈状态机降级前移至共享 MIR（对齐 MVS Push-based / `TrySync`），消除 LLVM/Kova 双轨差异 |
| **CL-04** | `taut`: `std/{ai,web,ui,db}` vs `packages/{taut-ai,taut-web,taut-desktop,taut-game}` | 历史演进导致 `std/` 中遗留部分上层应用代码，边界略模糊 | 审计去重：仅保留极薄底层协议/HAL（`std/gpu/common`、`std/nn/dlpack`、`std/nn/gguf`）在 `std/`，其余冻结/迁出至 `packages/*`（遵守 `ADR-0008`） |
| **CL-05** | `taut`: `packages/taut-bindgen/c_*.taut` | 自带轻量 C99 头文件解析子集，与 `anvil` 完整 C/C++ 前端重叠 | Anvil M5 暴露库 API 后，让 `taut-bindgen import-c` 复用 Anvil 前端 AST 并删除重复 C 解析代码 |
| **CL-06** | `kova`/`anvil`/`plumb`/`spindle`: 独立 `tools/{check_pins,verify_lean4,bench,run_*}` | 4 个仓各自复制多份高度相似的 Pin/Lean4/Bench/E2E 脚手架 | `taut-lang/taut-kit` Phase 1 发布后，逐仓切换为依赖 `taut-verifykit`/`taut-testkit`/`taut-benchkit` 并删除重复脚手架 |
| **CL-07** | `spindle`/`anvil`/`plumb`: 独立 `proofs/*_lean_core.taut` 镜像文件 | 早期镜像模型与生产源码脱节风险 | **已全部删除清零**（Spindle PR #2、Anvil PR #5、Plumb PR #6）；纳入 `taut-verifykit` 永久门禁禁止回流 |
| **CL-08** | `taut-lang.github.io`: 旧版根路径 Taut 单站页 & 临时 `preview/` 目录 | 升级统一生态总门户时需保持旧外链不断裂且不留临时目录 | 将旧 Taut 页面规范迁入 `/taut/`（保留必要重定向桩），将定案门户与蓝图提正至根目录并彻底删除临时 `preview/` 目录 |

---

## 九、定案实施路线（并行推进）

1. **Wave A（当前执行中）**：
   - **Kova Wave 15A（PR #17）+ Wave 15B（PR #18）**：清零 `llgo2`/`wasmvm` 报告的全部 `K1–K11` 与 `P1–P7` 并原子重装本地 `kova`/`libkova`/`taut`；
   - **Anvil PR #5 收尾合并**：修复 `00204.c` `fa_hfa13` 后 4/4 全绿合并；
   - **同步定案到交互式 HTML 蓝图（`preview/blueprint.html`）+ 审计 `CL-01`/`CL-04` 遗留清理清单**。
2. **Wave B（紧接启动）**：
   - 创建并初始化统一多包仓库 **`taut-lang/taut-kit`**（Phase 1：`taut-verifykit` + `taut-testkit`（含 DocTest）+ `taut-benchkit` + `taut-diag` + `taut-coro-kit`）；
   - 执行 **CL-01**（Taut PR 清理 `std/interop/python` + `python_shim.c`）与 **CL-08**（发布统一门户 v2 至 `taut-lang.github.io` 并清理 `preview/`）；
   - 全生态接入 `taut coverage` 四层覆盖率 + 标准化 `README.md` + 独立 `site/`（`manifest.json` + CI `metrics.json`）。
3. **Wave C（能力深化与历史清零）**：
   - Kova Ring-0 `musttail`（Track-C 校验）+ 跨过程 HALO/SROA 落地 → 执行 **CL-02**（清理旧 `mod_coro` 拆分器）与 **CL-03**（Taut `async fn` 共享 MIR MVS Push-based 降级）；
   - Plumb M7（接入 `taut-coro-kit` 无栈协程 + `llgo2/test/std` 13/13）& Anvil M5（C++20 协程/模块 + `libc++` 自编 + 暴露库 API 执行 **CL-05**）& Spindle M2（复刻 `wasmvm` 分层 JIT + 零胶水 `import .taut`）。

---

## 十、已定案：Lean 4 形式化验证核、等价校验器与双 Stage0 差分自举路线（2026-12-15 用户确认）

为彻底消除“数学模型 vs 编译器实现”的语义鸿沟、支撑“通过形式化相等替换成更高效实现以超越 C/Rust/Go”的北极星，同时**零妥协生产编译速度与迭代效率**，采用**搜索/优化（Pure-Taut）与校验/种子（Lean 4）彻底解耦**的三阶段演进路线：

1. **阶段 1（近期，零中断）— Lean 4 独立验证核（`taut verify-proofs --solver lean-kernel`）**：
   - 将 `proof_kernel`（Farkas / EUF / BV）与 Layer-3 `dep_kernel` 的核心检查规则在 Lean 4 中落地为 0 `sorry` / 0 `native_decide` 可编译离线校验器，消除证明核与 `--export-lean4` 的翻译裂缝。
2. **阶段 2（中期，Pure-Taut 自举稳定后）— Lean 4 翻译校验器与等价替换校验器（~5k–12k LOC）**：
   - 覆盖 `Core-HIR/MIR` 类型 + `@linear` + `@verify.gate` + Ghost 擦除 + VCGen，以及 `MIR → Opt-MIR → KIR` 与激进优化/SIMD/GPU/无锁等价替换的 Witness 校验，在零增加 TCB 的前提下放开极致硬件性能优化。
3. **阶段 3（远期，1.0 之后）— Lean 4 极简无优化 Micro-Stage0 自举种子 + 双 Stage0 长期差分对照**：
   - 用 Lean 4 实现极简、保语义、无复杂优化的 Core-Taut → Core-KIR 自举种子；
   - **强制双轨对照纪律（用户明确指令）**：即使 Lean Micro-Stage0 完成后，仍**保留旧 Stage0 作为独立差分对照实现**，直到 Lean Stage0 与旧 Stage0 在全生态仓库、行业合规套件及真 3 阶段 DDC 自举（`S1 == S2A == S2B`）上全面验证可信后，再评估旧 Stage0 的退出。

---

## 十一、已定案：低端 MCU `@embed`、双层 Target 解耦与极简 `@verify.*` 人因演进（2026-12-15 用户确认）

1. **沙箱化 `@embed` + 32 位低端 MCU `keel-bare`（`RamFS` 可选）**：
   - `taut` 编译器（**✅ 已合并 `taut-lang/taut#324`, `39b3488f`, 24/24 CI GREEN + `codex R8 APPROVE`**）：新增零新关键字的编译期静态只读资源嵌入 `@embed("path")` / `@embed("dir/")`（直接脱糖为 `D-55` `.rodata` `Span[UInt8]` / 静态有序资源表、Flash XIP 0 B SRAM、防 `..`/符号链接逃逸 `E0870`–`E0872`、SHA-256 纳入 `.tautmeta`），同步落地默认契约摘要、自动 E-matching 触发器推断、自动终止性推断、简化 `@verify.model_check` 与 `taut check --report-traps`；
   - `keel` M4（**✅ 已合并 `taut-lang/keel#10`, `ee66f1b`, 3/3 CI GREEN + `codex R4 APPROVE`**）：`core/ramfs.taut` 设为可选模块（`RamFS = 0 B`），落地 32 位 `keel-mcu32`（ARM Cortex-M4 Flash `4.57 KB` / SRAM `2.50 KiB`，RISC-V 32 Flash `5.35 KB` / SRAM `2.50 KiB`，均通过链接脚本 `MEMORY` 硬上限与真实 QEMU 启动、10/10 QEMU、77/77 pin、28/28 模型、343/343 Lean 4 证明），并完成 `core/types.taut` 14 个 `@distinct ... where` 升级与 `.rodata` XIP ROMFS（预留 1 行 `@embed` 切换口）；`kova` 后续补齐 `RV32C` / `Thumb-2` 与 `-Os`。
2. **双层 Target 职责收敛**：
   - 底层硬件规格（ISA / 128 位 `FEAT_*` / ABI / ELF·Mach-O·COFF·UF2 / `.ktpk` Target Pack）由 `kova` 维护单一真源并通过 `libkova` / `kova targets --json` 暴露给全生态共用；
   - `taut` 仅保留极薄的语言/前端/多后端 Overlay（`@target` 条件编译、运行时/GPU `build-tags`、以及 `--backend llvm` 专属 `llvm-target`/`cflags`）。
3. **极简 `@verify.*` 人因升级（人类 95% 代码 ≈ 0 `@verify.*`）**：
   - **自动化消除求解器调参注解**：默认优先契约摘要验证（自动取代 90% 手工 `@verify.opaque`/`reveal`）、自动量词 E-matching 触发器推断（取代 `@verify.trigger`）、默认终止性/归纳推断（取代手工 `@verify.total`）、IDE/LSP + `taut check --report-traps` 残留检查可视化（日常取代满屏 `@verify.checkfree`）；
   - **类型系统下沉**：优先以包私有 `@linear` 能力参数替代旁路 `@verify.gate`/`requires_gate`；
   - **保留并简化核心 3 锚点**：`@verify.checkfree`（<1% 裸机/热点 0-trap 红线）、轻量化 `@verify.model_check`（协议/并发交织）、CLI 托管的 `@verify.pin` + Lean 4（极小 TCB / AI 协作证明核）。
4. **`kova/mod_asm`（`kova as`）精准形式化（Wave 22）**：
   - 复用 Kova `QF_BV` Z3 编码位域验证 + `decode(encode(inst)) == inst` + `llvm-mc` 字节级差分对拍，杜绝立即数静默截断与寄存器编码错位（并恢复 AArch64 `mov xN, xzr` 别名）；
   - 强制 `pass1_size(inst) == emit(inst).len()` 两遍尺寸不变量 + `elf_verify`/`link_verify` 后置校验；
   - 新增 `kova as --verify-abi` 复用 Post-Emit 解码器校验裸机 `.S` HAL 的 callee-saved 寄存器保存/恢复与栈 16B 对齐（词法/宏展开保持差分测试，不做重型证明）。
5. **全生态 OOP 风格收敛（同时消除 `p_advance(inout p Parser)` 与只读 `p_check(p Parser, ...)` 等过程式写法）与全面 `@distinct` 名义强类型化（无论是否带 `where`）（2026-12-15/16 用户明确指示）**：
   - **白盒盘点现状（剔除原语首参）**：7 个生态仓共残留 **2,155 个** C 风格前缀过程式类型操作函数（`595` 个 `inout` 修改型 + **`1,560` 个只读 `self` 型**，如 `p_check(p Parser, k TokKind)`、`p_peek(p Parser)`、`lc_*`、`cu_*`），分布为：`kova`（**602** = 49 inout + 553 只读）、`carve`（**546** = 350 + 196）、`gantry`（**470** = 24 + 446）、`wasmvm`（**351** = 154 + 197）、`pivot`（85 = 17 + 68）、`keel`（85 = 0 + 85）、`taut-kit`（16 = 1 + 15）；同时 `@distinct` 覆盖明显不足（`kova` 仅 13、`wasmvm` 仅 15）。
   - **两条统一硬规范（适用于所有新代码 + 本轮在途 PR 合入后的全生态收敛迁移）**：
     1. **类型拥有的方法（只读 `self`、修改 `inout self` 及构造器 `Type.new(...)`）一律收敛入 `impl Type`**：彻底消灭 `p_peek(p Parser)` / `p_check(p Parser, k)` / `p_advance(inout p Parser)` / `make_*(...)` 自由函数（利用 Taut 同包多文件 `impl Type` 拆分，保持单文件 `<= 1,450 LOC`；仅无状态纯数学/编码算法与跨类型泛型入口保留为模块自由函数）；
     2. **全面 `@distinct` 名义强类型化（0 字节运行时开销，Pass 4.4 完全擦除）**：**无论是否存在静态上界 `where`**，凡逻辑域不同的索引/句柄/ID/偏移/寄存器/槽位/端口/阶段码均不得用裸 `Int` 混传——无固定上界的 ID（如 `ExprId` / `StmtId` / `DeclId` / `TypeId` / `BlockId` / `ValId` / `FuncIdx` / `LocalIdx`）至少声明 `@distinct type ExprId = Int where self >= 0`（或纯名义 `@distinct`）防跨类误传；有已知上界/对齐/范围的同步补齐完整 `where` + `T.try_from` 入口一次校验。
   - **迁移优先级与自动化护栏**：待本轮在途 PR 全部合入且新版 `taut`（统一 `D-08` + 极简 `@verify.*` + `@embed`）安装后，按 `kova`（602）→ `carve`（546）→ `gantry`（470）→ `wasmvm`（351）→ `pivot`/`keel`（85/85）顺序分仓重构，并在各仓 CI 增加静态规则同时拦截新增只读/可变前缀式 `(ctx Type)` / `(inout ctx Type)` 自由函数回流。

---

## 十二、已定案：Taut 编译器形式化引擎 Phase 2 — “去 `@verify` 化、能力不减” 3 项核心强化（2026-12-15 用户确认）

总体方向坚持**去 `@verify.*` 化（人类 95% 日常代码零验证注解、靠默认语义与类型系统自动覆盖）但形式化能力不减反增**，由 `VF-01..VF-18` 逃逸复盘反推固化以下 3 项编译器底层能力（排期在 Gate 1 PR-B 之后落地）：

1. **Proof-Carrying L0（零信任 L0 → 微小独立证明核）+ CI `L0-vs-Z3` Soundness Fuzzer**（解决 `VF-01`/`02`/`04`/`17`）：
   - L0 抽象解释器永远作为不可信预言机（untrusted oracle）：凡 L0 宣称 `Proved`，必须输出显式前提-推导证书交 `<1,500` 行零依赖 `proof_kernel` 独立重验（不过则降级给 Z3 并在 debug/CI 报警）；
   - 在 `taut` CI 常驻 `L0-vs-Z3` 差分模糊测试（覆盖字段遮蔽、窄无符号位运算、负数截断取模、浮点精度、记录/位域初始化），杜绝一切 Rust 侧 L0 误证。
2. **真实原子 MIR 自动细粒度交错 DPOR + 多原子读撕裂快照检查**（解决 `VF-16`）：
   - 轻量静态检查：MIR 层识别同一函数内对多地址执行 `>= 2` 次独立 `atomic_load` / `kmem_load_acq` 并合入联合守卫却无重读校验/版本戳的撕裂快照风险；
   - 本质增强：扩展 Shared-MIR `explore_concurrent_dpor`，直接对含真实原子读写/CAS 的生产 MIR 函数自动在每条原子指令间插入抢占点，无需手写人工拆步的 `@verify.model_check` 影子状态机即可自动捕获 `(head=0, tail=15, claim=17)` 类并发交错反例。
3. **原生 `taut verify-proofs` 强审计 & `modelcheck` 生产绑定**（解决 `VF-09`/`10`/`11`）：
   - 将 `verifykit` 强审计规则（唯一声明双射、多行公理解析、禁 `Lean.trustCompiler`/`Lean.ofReduceBool`、禁删 `sorry` 为注释、`@verify.pin` 完整签名/修饰符/前后置哈希）收编进 `taut` 原生 CLI，消灭下游各仓自写审计脚本；
   - `taut modelcheck` 增加生产调用绑定检查，防“影子模型与生产实现漂移”。
4. **冗余 `@distinct ... where` 运行时检查降级告警（`W0451`，保留显式 `requires` 业务策略）**：
   - 运行时 `if` 守卫若已由 `@distinct ... where` 域不变量蕴含为死分支，发出可关闭的告警 **`W0451`**（绝不硬报错，同时继续 0 成本折叠死分支）；
   - 显式 `requires`（含独立业务策略，如 `age >= 18`）保持静默；泛型参数、未求值 `comptime`、`unsafe`/FFI 边界自动豁免。
5. **真目标字宽 `USize`/`ISize`（绑定 `TargetSpec.pointer_width`）与 `keel` 地址/指针迁移（2026-12-15 用户确认排期）**：
   - **Taut 编译器**：打通 Verifier 整数范围（32 位目标 `0..=u32::MAX` / `i32::MIN..=i32::MAX`）、MIR 类型尺寸、LLVM MIR codegen 与 Kova 后端，使 `USize`/`ISize` 真正随 `TargetSpec.pointer_width` 变为 32/64 位（不再硬编码为 64 位 `UInt64`）；
   - **Keel 内核重构（落地后同步推进）**：`VirtAddr` 与寄存器字宽迁至真 `USize`，`PhysAddr` 按架构 profile 区分（无 PAE 32 位 MCU 为 `UInt32`，带 PAE/LPAE/Sv32 与 64 位架构为 `UInt64`），同时将 `core/types.taut` 与 `profiles/mcu32/boot.taut` 中的 `as UInt64` 指针偏移算术统一替换为类型安全的 `Ptr.add(n)` / `MutPtr.add(n)`。
6. **`type` 默认名义强类型（退休 `@distinct`）+ `alias` 上下文关键字作透明别名/精化子类型（2026-12-16 用户确认定案与排期）**：
   - **语义切分**：`[pub|pub(pkg)] type Name = Base [where ...]` 默认即为 0 字节名义独立类型（原 `@distinct`，严禁与底层类型混传、带 `where` 自动合成 `T.try_from`），正式退休 `@distinct` 属性；`[pub|pub(pkg)] alias Name = Base [where ...]` 作为声明位**上下文关键字**（0 新增硬关键字，守住 `D-01` 35 个硬关键字，不影响 `let alias` 与 `import ... as alias`）表示透明同类型别名或精化子类型（可直接传字面量与直接参与底层运算）。
   - **排期顺序（避免二次返工）**：紧跟 **Gate 1 PR-B** 之后、**全生态 7 仓 OOP & 强类型大迁移之前**落地（附过渡期清晰诊断与迁移工具），使 7 个下游仓一次性直接迁到 `type`/`alias` + `impl Type` 新规范。
