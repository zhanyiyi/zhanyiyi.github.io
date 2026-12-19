---
title: "论分析技术与形式化证明"
description: "从 Rattle 与 GLQ 的两条路径出发，梳理静态分析、形式化证明与 VMProtect 3.12 实测中的技术细节、踩坑与边界。"
date: 2026-12-20 00:00:00 +0800
---

2026 年 12 月 17 日，Anthropic 开源了一个叫 [Rattle](https://github.com/anthropics/rattle) 的研究预览项目：一门类 Rust 的依赖类型系统语言，配上自研的立方类型论证明助手 AnTT 和一套形式化的 `x86-model`。它的思路很直接，就是在语言里写 `requires` 和 `ensures` 契约，把契约变成 MIR 上的证明义务，再通过带证明的 O3 后端把语义一路保到最终生成的 x86-64 Linux 机器字节。README 里放了几个挺扎实的例子，比如一个带证明的表达式编译器 `exprc`、对照 500 行规范证明了三套实现（连内联 AVX-512 汇编都在里面）的 `zlib`，以及一个从渲染方程证到浮点 SIMD 的光线追踪器。

我刷到这个仓库的时候，第一反应其实有点微妙。一方面确实觉得这种工作做得很完整，另一方面也想把我们自己在另一个方向上攒了半年的东西整理记录下来。把形式化证明真正嵌进底层分析工具，而不是只拿它写论文或验证小内核，这件事我们在 GLQ 里动得更早一些。倒不是想跟谁争先，只是趁着这次刚把 VMProtect 3.12 的一轮完整实验跑完，干脆把 GLQ 用到的分析技术、我们怎么做形式化证明、中间踩过哪些坑，以及和 Rattle、Pushan 这些工作摆在一起看有什么异同，老老实实串成一篇长记录，留在博客里。

## 一、两个方向：从源码证到字节，还是从字节往回证

Rattle 做的事情在软件生命周期的正面。你先有规范，再有源码，编译器和证明助手负责证明"吐出来的机器码确实满足这份规范"。顺带一提，Rattle 自己也写得很坦诚：它是研究预览，表层语言到 MIR 的前端还在可信基里，FFI 只能把外部 C 函数的契约当公理，栈溢出/堆溢出和常数时间侧信道都列在开放问题里。

我们做 GLQ 面对的是反过来的场景。手上只有二进制文件（PE、ELF、Mach-O、WASM、DEX），没有源码，也没有作者写好的 `requires`/`ensures`。你想做的事情是还原它的结构、表达式、控制流、内存关系和关键条件。

反编译和静态分析长期以来靠的是大量手工启发式规则。写几百条模式匹配去化简算术、认魔数除法、合并变量、恢复 `if`/`while`/`switch`。在常规编译器输出上，这么做通常还行。但只要遇上高优化（LTCG、向量化、无分支位操作）、复杂的 ABI 或异常表，或者干脆遇到混淆器，手工规则就会碰到两个问题：一是规则写不完，随便换一种代数变形就漏掉；二是规则之间叠加起来容易出错，而且错了通常不会报错。某个 pass 顺手删掉了一次可能触发页错误的读，或者把带进位差别的表达式改写了，屏幕上显示出来的 C 代码反而更干净，人很难第一时间看出来它其实已经不对了。

这就是为什么我们会在 GLQ 里不断把形式化证明往底层管线里塞。从仓库提交记录看，时间线大概是这样：

- 2026 年 7 月中旬，完成 `ghidra-rust` 的 SLEIGH 编译、加载、解码和 P-code 提升链路。
- 2026 年 10 月 1 日，GLQ 落地为无 IDB 的原位二进制查询引擎，引入内容寻址增量缓存和切片仿真。
- 2026 年 10 月 25 日，把定制了 CDCL 超时中断钩子的 `Varisat` 接入代码库，搭起 `proof`/根因管线。
- 2026 年 11 月 8 日，合入证明授权的表达式、位域、浮点和结构体恢复（Wave 2）以及形式化证明闭包和具体切片见证（Wave 5）。
- 2026 年 12 月 8 日，把之前耦合在核心里的基础能力拆成独立 crate：`glq-proof-core`、`glq-rule-invert`、`glq-aegraph`、`glq-domain-core`、`glq-comprehension`。
- 2026 年 12 月 17 日，Anthropic 开源 Rattle；同一天我们也刚好把 GLQ 的源码审计和 VMP 3.12 实验跑到阶段性收口。

当然要说清楚，Rattle 的证明强度和 GLQ 不是一个量级。AnTT 是完整的高阶依赖类型论证明助手，能搬 Lean 的 Mathlib（23 万多条定理），证明的是无界、全程序层面的性质。GLQ 用的是有限位宽位精确 SAT/SMT（Varisat）、抽象域、有界归纳和局部等价检验，重点放在工程吞吐和"每一步变换不要偷偷改坏机器语义"。不过两边的工程取向倒挺像：都把"生成/提议"和"检查/验证"隔开，都老老实实以 x86 的操作语义为地基，都靠内容缓存扛规模，也都习惯把前提假设和未证边界明着写出来。

---

## 二、把 GLQ 用到的技术从头到尾串一遍

前阵子我们专门对 GLQ HEAD（`e230ec8b`，11 个自研 crate，2,191 个 `.rs` 文件，2,075,494 行 Rust 代码，不含 `vendor`）做了一次只读核对。平时写代码容易只盯着某一个模块，完整捋一遍之后，整条链路其实挺清楚的。

### 1. 前端：容器、边界、SLEIGH 提升和 CFG

GLQ 打开二进制时不生成庞大的数据库文件。它以共享读的方式把目标按 1 MiB 分块读进私有的只读匿名 mmap（防止文件在分析过程中被外部改掉，也不锁死源文件）。PE 的节表被投影成互不相交的区间单元，`rva_to_offset` 走 `O(log n)` 二分，同时校验一段地址范围是不是真有文件字节背书，不拿 BSS 空洞或重映射缝隙凑数。

确定函数边界在 Windows x64 PE 上走一条五级链：先查 `.pdata`（合并 `UNW_FLAG_CHAININFO` 链式展开记录和非共享 POGO 冷热块），没有就看严格匹配的 PDB 过程范围，再看 Go 的 `.gopclntab`，然后看缓存里的 `owner_index`，最后才退回到受物理栅栏约束的叶函数解码验证。五级都没有证据时直接返回 `UnknownBounds`，导出表只能告诉我们入口 RVA 在哪，不能替我们编造结束地址。

指令解码和 P-code 提升复用 Ghidra 12.1.4 的 SLEIGH 语言包（x64 是 `x86:LE:64:default`），加了一层预编译 `.glqsla` 镜像省掉每次解压 `.sla` 的开销。每条机器指令提升成扁平的 `RfOp` 流时，做了一个简单但省事的设计：把所有 `Unique` 临时变量的高 32 位填成 `(insn_base + insn_idx) << 32`，低 32 位保留原始偏移，从源头上避免跨指令临时变量撞车。即使像 `NOP` 这样没有微操作的指令，也会留一个 `NOOP_OPCODE` 锚点，防止跳转落空。

CFG 构建阶段，指令内微分支和外部 RVA 分支分开处理，跨块顺序落入要求真实地址连续（`instruction_end == next.rva`）。支配树用线性空间的迭代版 Lengauer-Tarjan，顺手算 Euler 时间戳做 `O(1)` 支配查询。只要图里还留着任何可达的未决原因（`UnresolvedCause` 一共分了 14 类，包括 `IndirectTarget`、`InteriorTarget`、`GapFallthrough`、`ExceptionDispatch` 等），状态就老实降为 `CfgStatus::Partial`。

间接跳转表恢复（`jtrecover.rs`、`dispatch_guard.rs`、`dispatch_recovery.rs`）沿用了 Ghidra `JumpBasic` 的路子，但在细节上补了不少：在候选 SSA 上对 `BRANCHIND` 做反向纯函数切片，沿支配树找守卫 `CBRANCH`，用循环区间 `CircleRange::pull_back` 倒推选择器取值范围，再用轻量求值器逐值从只读节里读表项，回填 CFG 后重建候选 SSA，有界迭代到集合稳定。这里有个严格的隔离：可读视图允许先挂接合法的前缀分派表方便人看，但依然保留未决标记让 `CfgStatus` 留在 `Partial`；切片和正式验证路径必须要求 `cfg_exact == true`。

### 2. 中端：存储切分、视图式 SSA、内存版本和抽象域

x86-64 最麻烦的地方之一是部分寄存器读写，比如写了 `al` 或 `eax` 后面读 `rax`，或者栈上写了两个 32 位再一次读 64 位。GLQ 的 `StorageModel` 不去按字节把所有东西全展开，也不忽略窄写宽读，而是收集所有被观测 varnode 的 `[offset, offset + size)` 端点，按地址空间切成互不相交的极大观测原子区间。区间之间的空白不去发明原子，窄写宽读就表示成有序的 `CompositeDef` 拼接。

SSA 构建采用视图式（zero IR rewrite）：先算 Bilardi-Pingali 增广支配树，以前驱工作表求每个原子的 `LiveIn` 不动点（提前滤掉没人用的死标志位），用活跃性剪枝迭代支配边界，最后按 Cytron 的栈式方式改名。`phis`、`phi_inputs`、`use_defs` 全部独立存放，不往原始 `RfOp` 流里插实体 `MULTIEQUAL` 节点。碰到未知调用或间接写就按保守模型生成 `Unknown(CallEffect)` / `Unknown(MemoryEffect)`，不会瞎假设它们不影响内存。

值域分析拆成了两层。底层是一个零 SSA/CFG 耦合的纯 Rust crate `glq-domain-core`，里面放着 `KnownBits`（三态位域）、`CircleRange`（模 2<sup>n</sup> 半开循环区间加 2 的幂步长）以及两者的简化乘积域 `ValueDomain`（支持 1 到 8 字节宽度，带 `SmallZone` 差约束）。上层按需查值域时走带缓存的 `range_query.rs`，另外也备了一套全图 RPO 驱动的前向不动点求解器 `forward_domain.rs`（含延迟拓宽和窄化），不过普通 `glq read` 默认并不每次跑完整前向图。

内存方面，稀疏 `MemorySSA` 用 `ClobberWalker` 沿块内效应二分和稀疏链按需追溯 `(version, atom)`，跳过确定无关的写，遇到可能别名或调用就留下 `Clobber`。私有栈帧值提升（`promotion.rs`）只在确认目标栈字节没有地址逃逸、也不在历史被调函数可访问前缀内时，才给 `LOAD` 绑一个等价的标量视图；并且原来的 `LOAD`/`STORE` 操作本身不会被删掉，故障点语义还留着。

另外，审计源码时还顺手发现一个文档偏差：GLQ 的 `README` 里把 `glq-slice` 简写成"静态前后向切片 + MIDL"，实际上静态前后向依赖锥切片写在 `glq-decode/src/decompile/slice_query.rs`（23,531 行），而 `crates/glq-slice` 真正装的是可执行闭包抽取（`PEHollower`，支持传入 `extra_bounds` 绕过 `.pdata`）、基于 `vendor/ghidra-emulation` 的 P-code 活模型仿真器 `ActiveModel`，以及遇到偏离时把后向切片交给 `glq-proof-core` 求解并强制从头重放校验的 `ConcolicSteerer`。后面做 VMP 脱壳思路时，这个发现其实挺有用。

### 3. 规范化、逆向编译与形式化证明核

GLQ 把形式化证明用得最密集的地方就在中端规范化和标量折叠。整体上拆成几块：

先是在规范化之前拍一张只读快照 `MachineTrace`（HEAD `v119` Wave W0 引入），把每个定义和使用的机器身份钉死。然后 `ir_canon` 分两条轨走：

- **Track A**（默认上限 16,384 条 `RfOp`，最多 8 轮）：按分析规则、复制传播、截断/扩展/位掩码、条件习语、死表达式清理的顺序跑。普通代数恒等式如果能直接被模式快路径确认是无条件全域位向量恒等式，就记 `SchemaVerified`；其余候选必须连续过两次 `glq-proof-core` Varisat 求解：先确认前提可满足（`SAT`），再证明新旧输出差异公式不可满足（`UNSAT`）并经独立复核器验过，才记 `SatUnsat`。`dead_fold` 的删除数单独记在 `unvalidated_dead_removals` 里，不混进已证计数。
- **Track B**（只在可读视图开启，`Audit` 视图不跑）：处理全死标志位吸收、同指令读改写转发、表达式合并和局部 CSE/DSE。这里刻意关掉了 Load CSE；另外 DSE 需要对齐的帧上下文，现行 `ir_canon.rs` 调用处只显式传了 `language`，所以那里实际上走的是 `SkippedMissingInput`，不能只看能力位名字就以为 DSE 已经执行了。

常规标量折叠 `scalar_fold.rs` 不需要用户开 `--invcc` 也会在可读视图里运行，按四级顺序试：先做确定性结构匹配（旋转、`bswap`、`bitselect` 等），再调用 `glq-rule-invert` 的 Granlund-Montgomery 魔数除模还原，再试 `SiMBA` 线性 MBA 求解，最后把深度不超过 16、节点不超过 256、位宽 1–8 字节的纯标量锥送进 `glq-aegraph`。

`glq-aegraph`、`glq-rule-invert` 和 `glq-proof-core` 这三个 crate 都是零 SSA/CFG 耦合的独立库，设计很规整：

- `glq-aegraph` 是 Cranelift 风格的无环 E-Graph。节点 ID 严格单调递增，强制 `child < self_id`，结构上就不会有环，因此单遍前向拓扑遍历就能提取全局最低代价的树。它的代价模型是按逆向方向反着调的：高阶语义比低阶展开便宜（比如 `Rotl=5`、`Udiv=12`，而 `MulHiU(20)+Lshr(15)=35`），提取器自然会把编译展开压回人能看懂的写法。未证的候选边标成 `Candidate`，不会混进 GVN 或全局格；移位规则还专门区分了 `X86Masked` 和 `SmtFixedWidth`，避免移位计数越界语义对不上。
- `glq-rule-invert` 负责几类算术逆向：1–6 变量、1–64 位宽的 `SiMBA`（在 2<sup>n</sup> 个布尔顶点上做快速 Möbius 逆变换，再用非布尔随机向量快速过滤非线性项，最后交证明器验）、全形态魔数除模、只对模 2<sup>W</sup> 结合交换归约放行的 SIMD 反向量化（明确拒绝浮点和饱和算术）、遇非线性立即失败关闭的 Presburger `QF_LIA` 编码器，以及一个四源 CEGIS 合成循环（习语/魔数、模仿射/SiMBA、2,500 节点枚举、8,000 节点区域 DAG 重建），验证出反例就塞回样本池再搜，上限 64 次求解。验证器先试纯 Rust Presburger，再试原生位爆破 Varisat（可选外部 Z3 默认关闭）。
- `glq-proof-core` 底层包着带确定性中断钩子的 `varisat 0.2.2`。求解预算分三档（`Compact` / `Standard` / `Deep`），不依赖墙钟抖动。SAT 模型交给独立字求值器复核，UNSAT 证明交给 `varisat::checker::Checker` 对着重新编码的 CNF 完整回放验证，同时把编码模型版本号哈希进摘要。在这个核上面还长出了回绕感知差分约束矩阵/八角形（`WrapAwareDbm`/`WrapAwareOctagon`）、单步归纳与 Houdini/PDR 不变量、变步长 TLV `parser_loops` 越界与终止性验证，以及用来做双取/TOCTOU 和反事实最弱守卫合成的关系证明模块 `relational.rs`。

还有一个可选的 `--invcc` 叠加层（`inverse_compiler`），只在 `glq decompile --invcc` 和 `glq view --invcc` 上接了线（`glq read` 里硬编码是 `false`）。它会扫基本块提取区域契约，跑 CEGIS + 证明，结果挂在可撤销的 `RenderOverlay` 上，不改底层 SSA。为了不拖慢日常查询，它卡得很严：每函数最多探测 64 次、挂接 24 次，只看长度为 `2..=64` 条 `RfOp` 的基本块。后面测 VMP 时，这个块长上限立刻就撞上了。

### 4. 后端、类型恢复与认识论标注

控制流结构化走 `deopt -> reduce -> SAILR -> validator`。这里有个容易让人误会的字段叫 `virtualized_edge_count`（`virtual_edges.rs`）：它跟 VMProtect 没有任何关系，实际上是指不可归约多入口 SCC 阻碍结构化时，在归约镜像图里临时移除的切边数量（类似 IDA 9.5 的处理方式），原始块和转移都保留着，只是输出成 `goto`。

可读视图（`ReadableV2`）进 `DisplayCtree` M5 后，依次走 overlay 物化、内联清理、ABI 隐藏、C11 类型协调、原生 C 语法恢复（位域、结构体字段、数组、虚表调用）、控制流守卫重建、异常作用域投影，然后最多跑 3 轮脏集局部收敛和图着色变量合并。每一步都受 `FirstDivergenceChecker` 看着：在入口可达块 RPO 上对照最初的 `BaselineTrace` 逐块比对 8 类可观察符号事件（可故障内存读、内存写、可能陷阱算术、外部调用、分支、控制转移、正常返回及 callee-saved 寄存器、异常出口）。只要出现 13 类分歧中的任何一种，就记下精确的块、事件序号、RVA 和摘要，把整棵树连同投影规格一起回滚。发射前后还要各过一次闭包检查（`pre_emit_closure.rs` 区分"投影丢定义"和"原始未初始化读"，`emit_plan.rs` 抓悬空标签和未声明变量）。

类型恢复用 BinSub 风格的极性双合一（指针写逆变、读协变），跨过程沿 Tarjan SCC 逆拓扑序传播，每次重解要过 `i9_check` 单调门，冲突就回退 `Unknown`。

最后在 `glq-comprehension` 这一层，GLQ 把结论的可信度直接做成了五级类型 `EpistemicTier`：

- `ProvedWithinModel`（`[PROVED]`）：通过独立 SAT/UNSAT 证明复核或精确确定性切片。
- `Conditional`（`[COND]`）：在显式守卫或外部调用契约下成立。
- `Declared`（`[DECLARED]`）：来自 PDB、DWARF、MIDL、RTTI 等元数据。
- `Candidate`（`[CANDIDATE]`）：启发式匹配或统计推断，不能冒充证明。
- `OpenFrontier`（`[FRONTIER]`）：当前模型闭合不了，直接写明卡在哪以及下一步能做什么。

复合结论遵循 `weakest_all` 原则，等级不会高于最弱前提。同样，反编译状态里的 `CompleteWithinModel` 也在代码注释和契约里写死了：它只说明在当前解码和建模范围内完整，不代表恢复出了原始源码，也不代表 `FirstDivergenceChecker` 证明了首次解码本身没出错或 C 文本一定能重新编译。

另外在 `glq-comprehension/src/vm_table.rs` 里，GLQ 其实已经把 VM 解释器表的数据结构（`DirectThreaded`、`raw_handler_expr`、接入 SiMBA+Varisat 的认证路径）写了个架子；但生产查询入口 `prism.rs:5868-5924` 只把闭合的 `SwitchJumpTable` 接了进去，并把每个 handler 硬编码填成了 `Opaque`、`Identity`、`raw_handler_expr: None`、`pops=0, pushes=0`。也就是说，现成 CLI 里的 VM 表目前最多只能说"发现了像分发器一样的 switch 候选"。

### 5. 一些真实存在的版本漂移与限制

实测之前我们还发现本地两个预编译 `glq.exe` 和 HEAD 源码不在同一个状态：`target/release/glq.exe`（12 月 9 日编的）还是 `v118/v54`，默认走 `ReadableV1`，也没有 `--invcc` 参数；`target/debug/glq.exe`（12 月 16 日）是 `v118/v55`，默认切到了 `ReadableV2` 并带 `--invcc`，但还没包含 HEAD `e230ec8b`（`v119/v55`）里的 `MachineTrace`。另外交互策略里有几条硬上限：单函数超过 64 KiB 机器码、16,384 条指令、1,024 个基本块或 2 MiB 栈帧时会触发轻量降级（切到 Audit 并关掉部分恢复项），Track A 规范化上限是 16,384 条 `RfOp`。

把这些都盘清之后，问题其实很具体了：这套以形式化证明为核心的架构，拿到最新版 VMProtect 面前到底会怎么样？哪些部分能直接扛住，哪些部分会断，参考它能不能真正把 VMP 还原出来？

---

## 三、拿最新版 VMProtect 3.12.0 来试刀

### 1. 自建 100 / 1,000 / 10,000 行基准和 Demo 实测

我们从官网下载了带有效 GlobalSign 签名的 **VMProtect Ultimate v3.12.0 (build 2903) Demo**（编译日期 2026 年 12 月 12 日），用 MinGW `gcc 16.1.0 -O2` 编了四组 x64 PE 样本：

- Case 0（152 行）：自己写的微基准，拆出 `fn_arith_mba`、`fn_branch_loop`、`fn_switch`（8 路跳表）、`fn_mem_struct`、`fn_call_chain`（留 `fn_helper` 在原生 `.text` 测 VM 调原生）。
- Case 1（136 行）：GitHub 开源 [`B-Con/crypto-algorithms`](https://github.com/B-Con/crypto-algorithms) 的 SHA-256。
- Case 2（1,091 行）：[`cesanta/mjson`](https://github.com/cesanta/mjson)。
- Case 3（9,346 行，含非表头文件 11,156 行）：[`madler/zlib`](https://github.com/madler/zlib) 完整的 15 个 `libz` 源文件，直接全部 `.o` 链接不裁剪。

加上 Mutation、Virtualization、Ultra、Pack 以及单函数/16 函数/20 函数/50 函数等不同范围，一共生成了 23 个可执行体（4 个基线 + 19 个保护体）。先跑验证：19/19 保护程序全部退出码为 0，标准输出和基线逐字节一致（Demo 版启动时会弹一个 CSRSS 提示框，测试脚本只负责点掉确认按钮，性能计时在 `main` 内部用 `QueryPerformanceCounter` 量）。

结构和开销上几个挺直观的数字：

- 不加壳时，VMP 3.12 Demo 固定插入 `.vmp0`（RX）、`.vmp1`（RW）、`.vmp2`（RX）三个节，多出大约 1.17 MB 运行时体积、一个额外的 `KERNEL32.dll` 导入描述符（多了 105 项导入，包括 `VirtualProtect`、`RtlVirtualUnwind`、`IsDebuggerPresent` 等），并把异常目录重定位到 `.vmp2`（条目从五六十涨到一千出头）。加壳（`Options="256"`）后 `.text` 到 `.vmp0` 磁盘原始大小全清零，压缩镜像塞进 `.vmp2`，熵值飙到 7.5405。
- Mutation 让单函数机器码膨胀 1.47× 到 2.63×，端到端耗时 1.50× 到 2.73×。
- Virtualization 和 Ultra 的耗时差距取决于热循环是否被包进去。计算密集的小核（Case 0、`sha256_transform`、`mjson`）慢了 944×–3,076×（Virt）和 1,860×–7,815×（Ultra）；而 1 万行 `zlib` 只虚拟化 1–50 个导出接口时，端到端只慢了 4.02×–19.08×（50 函数版 31.6 秒就编完了，说明 Demo 没有卡函数个数上限）。

把这批样本直接丢给现成的 `glq.exe`（`--no-cache`）测，结果很有意思，也把问题暴露得很干脆：

- `release`（`v54`）在 `.vmp0` 变异函数上直接报链式 EH 元数据错误退出，也认不得 `--invcc`。
- 换 `debug`（`v55`，`ReadableV2`）后，修复了链式展开。查变异样本原来的 `.text` 入口全部停在 5 字节 `jmp .vmp0` 跳板上（`Partial Truncated`）；手动指向 `.vmp0` 里的函数体后，**9/14** 拿到了 `CompleteWithinModel`（包括 Case 0 全部 5 个函数，连变异后的 `fn_switch` 8 个 case 都恢复出来了）。`fn_arith_mba` 的伪代码几乎和原生版一一对应，只剩一条被 SLEIGH 展开成 4 块死循环的垃圾 `bsr` 没消掉。
- 剩下 5/14 个变异目标栽在三个具体机制上：
  1. `case2_mut` 的 `mjson`（1,983 B）在偏移 `+0x02` 插了一条 `e9 09 00 00 00`（`jmp +9`），跳过 9 个含非法编码的死字节。GLQ 的 `FunctionCapsule` 是线性解码，撞上 `+0x8` 立刻中止，整个函数缩成了 8 条 `RfOp`（`mjson_merge` 同理断在 `+0x23`）。
  2. `case3_mut` 的 `inflate` 从 8,245 B / 11,251 `RfOp` / 496 基本块胀到了 14,121 B / 21,104 `RfOp` / 1,007 基本块，刚好撞破 Track A 的 16,384 上限，`canon` 变成 `None`，跳转表恢复从 31 路直接掉成 0。
  3. 33 个目标全测了一遍 `decompile --invcc`，结果 0 差异。回去翻源码才对上：`overlay_assembly.rs:3017` 卡死基本块长度 `2..=64` 条 `RfOp`，而哪怕只有 16 条指令的 `fn_call_chain`，提升完也有 113 条 `RfOp`（变异后 187 条），全被悄悄跳过了。
- 至于 Virtualization、Ultra 和 Packed，**0/31** 完整恢复，**0/31** 触发 `vm_table`。哪怕直接把 `case0_virt.exe` 的真实 `VM_ENTRY`（`0x4aaca`）或中心调度器（`0x4cce7`）喂进去，因为 `.pdata` 把整个 21,620 B 的解释器连同 1 KB 偏移表包成了一个单体 `RUNTIME_FUNCTION` `[0x49044..0x4e4b8)`，线性解码在 `+0x52a` 撞上内嵌数据就停了，还没走到 `0x4aaca`。

### 2. 拆开看 Demo 版 VMP 3.12 到底长什么样

在动原型代码之前，我们把 Case 0 的几个二进制逐字节拆开看过一遍，发现了一些跟老版 VMP 3.0–3.5 资料里不太一样的地方。

VMP 3.12.0 Demo 里的 VM（包括 `.vmp0`、`.vmp2` 和额外探针测出来的 `Options=3, VMExecutorCount=4`）用的都是**中心调度器 + 明文单字节操作码 + 256 项 `int32` 相对偏移表**，没有逐字节的滚动密钥：

- 每个受保护函数在 `.vmp0` 有个 10 字节入口桩 `push <imm32>; call VM_ENTRY`。只有这个初始 VIP 是加密的，在 `VM_ENTRY` 里走一段每次构建随机生成的 32 位双射链解开（比如 `virt` 是 `rol 1 -> sub 0x26a39b19 -> neg -> inc`，`ultra` 是 `not -> dec -> bswap -> not`）。
- 进虚拟机时把 15 个通用寄存器、`RFLAGS` 和重定位增量（ASLR 补丁位）共 17 个 qword 压栈，`rbp` 当 `vSP`，下方对齐划出 512 字节 `vCtx` 放 `rsp` 里，每次压栈做 `CheckVSP` 防撞。
- 中心调度器用 `rsi` 往前读 1 字节明文 opcode，查 `r11` 指向的 256 项 `int32` 偏移表算出 handler 地址，用按次随机化的 `push r8; ret` / `push rax; ret` / `jmp rdx` 跳过去。表里 256 个入口地址全不一样，但用 Z3 把 `virt` 和 `ultra` 共 512 个 handler 全跑了一遍语义分类，实际只对应 90 种语义操作，每种有 1–7 个多态克隆（换 scratch 寄存器和垃圾指令交替出现）。
- 每个函数开头都被插了一段约 291 个 vOp 的运行时/Demo 守卫（执行 `vCpuid`、读 `GS:[0x60]` PEB 的 `OSBuildNumber`，再去解引用一个启动时由 `.vmp2` TLS 回调写入的全局指针 `0x140043900`）。
- 每个核心虚拟基本块都在更新 `vCtx[0xc0]`（原始 `.text` RIP）和 `vCtx[0xc8]`（原生 RSP），配合 `.pdata` 里那块 21,620 B 的 `UNW_FLAG_EHANDLER` 条目做异常栈展开映射。
- `case0_mut` 的变异在 Case 0 上只做了 1.62×–2.21× 的活性感知死寄存器/死标志垃圾指令和 `jmp +0/+2` 切块，没看到不透明条件跳转或 MBA 替换；`fn_switch` 把跳表搬到了 `.vmp0 0xe88c` 并打乱原 `.rdata 0x5000`。但在 `virt` 和 `ultra` 里，VMP 直接**原地改写了 `.rdata 0x5000`**，往里面填的是虚拟字节码 VIP 偏移。`fn_call_chain` 调原生 `fn_helper` 时走 `VM_EXIT` 尾跳加上预先埋在栈上的返回重入桩（`0x5260d`、`0x52618`）。Ultra 则是先跑 Mutation 再跑 Virtualization，`fn_arith_mba` 核心字节码从 1 个 vBB / 307 vOps / 628 B 涨成了 4 个 vBB / 1,036 vOps / 2,079 B（3.37×）。

为了确认没看错，我们直接用 Z3 导出的 ISA JSON 写了个纯 Python 栈 VM 解释器读 `.vmp0` 字节跑，不走 x86 仿真：`fn_arith_mba` 202/202 组 64 位输出全对，`fn_branch_loop`（10 个核心 vBB，单次最高跑 14,623 vOps）54/54 组 32 位输出全对。

### 3. 在 Case 0 上验证 GLQ 的思路能不能接上

因为不想动 `ghidra-small` 主库，我们在独立的 Python 原型目录 `poc/glq_vmp/` 里，按 GLQ 的几块核心思想搭了一套零硬编码原型：

- 借鉴 `StorageModel` 做宽窄区间分裂与多槽小端拼接（VMP 经常两次 32 位 `vPopVReg32` 写相邻 `vCtx` 槽，再一次 64 位 `vPushVReg64` 读出）；
- 借鉴 `glq-aegraph` 做弱引用哈希一致化 DAG 和不动点缓存，否则 Ultra 的重复子图会爆；
- 借鉴 `glq-rule-invert` 实现 `SiMBA` 莫比乌斯逆变换，把 `vNor`/`vNand` 网络坍缩回正常逻辑运算；
- 借鉴 `glq-proof-core` 和 `FirstDivergenceChecker`，所有化简都要过 Z3 `QF_BV`（大表达式用严格同余证明：先证重算子输入等价，再替换成未解释符号证外层等价），没证过就原子回滚；
- 借鉴 `EpistemicTier` 把结果按五级诚实分级。

在 Case 0 上跑下来的效果比较符合预期：`case0_mut::fn_arith_mba` 从原始 PE 提升后直接由 Z3 证明和 `orig` 在全输入空间及 9 个 callee-saved/RSP 寄存器上等价（220/220 Unicorn 差分通过）；`case0_virt::fn_arith_mba`（307 vOps / 6,283 条原生指令）和 `case0_ultra::fn_arith_mba`（1,082 vOps / 28,202 条原生指令）都还原成干净单式并过了 Z3 等价证明（Ultra 大约 13 秒）；带循环的 `case0_virt::fn_branch_loop`（10 vBBs / 1,024 vOps）证明了 5 个标志掩码条件分支，128/128 差分通过；`fn_call_chain` 标成 `[COND]` 并还原出到 `0x1400017c0` 的调用参数；`fn_switch`（虚拟跳表）和 `case0_virt_packed`（`raw_size=0`）当时诚实标成 `[FRONTIER]`。独立验证者拿完全没见过的 Case 1 `sha256_init` 盲跑自动发现，也一次找到了 `VM_ENTRY`、初始 VIP、调度器和 256 项表。

---

## 四、撞上商业版 VMP 3.12 Ultra（`obfuscator-samples`）

如果只停在 Case 0 Demo，很容易产生错觉以为 VMP 3.12 就长那样。接着我们去拉了公开仓库 [`SamuelTulach/obfuscator-samples`](https://github.com/SamuelTulach/obfuscator-samples)（commit `0fbbf319`），里面有 27 个从 `"Hello, World!"` 到 `sqlite3` 的 Windows x64 C/C++ 程序，带源码、干净构建以及用商业版 VMProtect 3.12.0 Ultra 生成的 162 个二进制（`selected/` 和 `full/` 两种范围，各做 `-A`/`-B`/`-C` 三次随机重建，未开加壳、导入保护和反调试）。

先不改一行代码做盲测。81 个 `selected/` 二进制、236 个导出函数，结果是 **0 / 236** 发现成功；原版 `glq.exe v118/v55` 测 5 个代表函数也是 4 个报 `unknown bounds`、1 个只停在 145 字节跳板上。

把二进制拆开一看，商业版 3.12 Ultra 和 Demo 版完全是两副面孔：

| 对比项 | Demo VMP 3.12.0 | 商业版 VMP 3.12.0 Ultra（`obfuscator-samples`） |
|---|---|---|
| 节区布局 | 固定 `.vmp0`/`.vmp1`/`.vmp2`，~1.17 MiB，熵 5.7–6.0 | 单个随机 4 字符节区（如 `.a6)`、`.MO+`），2.34–6.01 MiB，熵 7.10–7.51 |
| 入口与守卫 | 劫持 EP 和 TLS，插 291-vOp Demo 守卫 | 81/81 保留原 EP，无新增 TLS，无 Demo 守卫 |
| 分发方式 | 中心调度器 + 256 项偏移表 | 真正直线程化，没有中心调度器也没有 handler 表 |
| 字节码与密钥 | 明文 1B 操作码，线性 `rsi++` | 内联 4B 加密 handler 偏移，`lea`/`adc` 混淆 `vIP` 步进，带状态化滚动密钥 `vKey` |
| 间接跳转 | `push reg; ret` 或 `jmp reg` | 混用 `jmp reg` 和 `ret imm16`（`ret 8/10h/18h/20h` 边跳边清垃圾栈） |
| 寄存器分配 | 相对固定 | `vIP`/`vSP`/`vCtx`/`vKey` 在每次构建间随机换寄存器 |

顺便记一笔，评估时我们写了纯 Python 的 MSF 7.0 PDB `S_PUB32` 解析器只用来取测试函数的入口 RVA（从不给反虚拟化器当语义提示），27 个程序 171 个函数里匹配到了 144 个；剩下 27 个（主要在 `17-cpp_stl`、`18-threads`、`23-json`、`25-http_client`、`26-sqlite3`）是放在 DBI `S_LPROC32` 流里的静态/模板符号。

既然没有 handler 表也不能假设固定寄存器，我们干脆重写了一条直线程化提升路径 `vmp_threaded_devirt.py`。核心做法其实不复杂：

1. 把 `x64_lifter.py` 补全到 95 种助记符，修掉 `ret imm16`（`rsp += 8 + imm16`）、移位/循环移位/BT/ADC/SBB 的精确标志位、以及 `XCHG`/`XADD` 目的寄存器兼作内存基址时的有效地址求值顺序。
2. 干脆不找 handler 表，也不指定谁是 `vIP`。直接以 `StorageModel` 风格的符号状态沿着指令流跑。遇到某个间接跳转依赖内层加密偏移取指 `Load(vip_expr, 4)` 时，退回到加载前的检查点，用 Z3 AllSAT 把 `vip_expr` 在当前路径约束下的候选目标解出来（普通分支和短 switch 先放 16 个），然后**把 `vip_expr == target_va` 代换进全部寄存器、标志和内存槽**。因为商业 VMP 会拿 `vIP` 去算下一个块的 `vKey`，一次全状态代换就把 `vIP` 和 `vKey` 同时变成具体值了。
3. 借 GLQ `CircleRange` 的思路，用 Z3 CEGIS 把乱七八糟的 64 位 RFLAGS 位运算压回 `x == C`、`x != C` 或模区间 `(x - lo) <=_u span` 这样的干净谓词。
4. 给 PE 的 IAT 槽预先挂上合成哨兵地址（`0x7FFF_F200_0000+`），这样虚拟机通过 `VM_EXIT -> push [IAT_slot]; ret` 调 `ExitProcess` 之类 API 时就能直接认出来。

改完第一轮，跨 27 个程序挑了 35 个不同难度的目标来跑，从 `0/35` 直接跳到了 **`24/35 [PROVED]`、`2/35 [COND]`、`9/35 [FRONTIER]`**。24 个还原出来的目标在 Unicorn Win64 差分下跑了 1,508 组向量全过，21 个直线目标里有 20 个过了 Z3 与干净 `original/*.exe` 的等价证明。

几个有代表性的还原结果：
- `00-hello_world-A::entry`（26,252 条 Ultra 指令）：还原出 `print(); KERNEL32.dll!ExitProcess(rcx=0);`（我们反汇编了干净的 `original/00-hello_world.exe`，确认 MSVC 确实把 `"Hello World!\n"` 常量特化进了 `print` 函数里）。
- `01-arithmetic::op_sub`：在 `sel-A`、`sel-B`、`sel-C` 和 `full-A` 四个完全不同的随机重建版上（15K–19K 指令各异），出来的是同一个证书摘要 `2b545ef49547` 和 `((uint32_t)rcx) - ((uint32_t)rdx)`。
- `01-arithmetic-A::op_mixed`（53,466 条指令 / 957 次分发）：压回一行原式，Z3 证明通过；验证者拿没见过的 `01-arithmetic-B.exe::op_mixed`（60,471 条指令）盲测也一次通过。
- `02-constants-A::classify`（115,285 条指令 / 9 条路径）和 `08-crackme-A::hex_digit`（188,302 条指令 / 11 条路径）：分别还原出 4 个 32 位魔数分支和完整的 ASCII `'0'..'9'`/`'A'..'F'`/`'a'..'f'` 分段（0..127 全测通过）。

剩下那 9 个 `[FRONTIER]` 也很有条理，基本就是五件事：
- `02-constants::table_lookup` 跑 Unicorn 60/60 全对，但 Z3 报反例，查下来是因为干净版地址算成 `* 4` 而 VMP 版算成 `<< 2`，当时 `to_z3()` 拿语法树当 `Load` 键，没建数组理论。
- `06-switch::month_days` 认出了外层守卫 `(rcx - 1) <= 11`，但 12 路动态跳表卡在普通 AllSAT 上。
- `11-float_simd::matmul_sse` 撞上了 `movups xmm5`，当时的提升器只建模了通用整数寄存器。
- `05-loops::popcount`、`07-recursion::factorial`、`19-hashes::crc32` 用树状路径展开只能剥出最前面几个 base case，遇上数据依赖循环和递归就爆预算。
- `01-arith::op_xorshift`、`08-crackme::checksum`（第 5 条 `mode==2` 分支）、`00-hw_fullA_entry`、`04-ifelse::print_sign` 都是 Ultra 指令数膨胀过大（或者被调 `print()` 也被内联虚拟化）顶穿了单路径预算。

---

## 五、去读了一遍 Pushan 的源码

为了解决循环和大规模直线程化 CFG，我们拉了 SEFCOM 实验室公开的 [`sefcom/pushan`](https://github.com/sefcom/pushan)（NDSS 2027，commit `78c58f0e`），把几个核心文件通读了一遍。

Pushan 基于一整套定制的 angr 子包，定位是 trace-free 地恢复含循环虚拟 CFG。真正值得借鉴的机制有三处：

1. **隔离求解器和 2-way MBA 耦合传播**（`AndingSimSolver` + `InputConcretizeEngine`，`vm_deobfuscation.py`）。用户程序的路径约束从来不往 VM 求解器里加，只在加载地址恰好有 2 个具体候选时生成一个新鲜布尔变量 `mba_state_split_cond`，构造 `If(cond, c0, c1)` 和 `If(cond, mem[c0], mem[c1])`，并且主动扫描 `addr ± const` 和三元加法把替换同步传播进当前块的所有 temps 和寄存器，免得 `vIP` 具体化了 `vKey` 还留着符号分支。
2. **用 `(vm_vpc, native_addr)` 闭合回边，再做循环头差异拓宽**（`cfg_vm_deobfuscation.py` + `symbolizer.py` + `eval_top_merger_mixin.py`）。节点带上虚拟 PC，把 `max_iterations` 压成 1，撞上回边就闭环停下来。然后前向分析 `Symbolizer` 找 DFS 循环头，按相同 `sp` 把状态分组，保护 VPC 寄存器、2-way VIP 和相等的常量，**只把循环前后变了的数据槽拓宽成 `TOP`**，下一轮探索在那些槽位注入新符号变量，一两轮就把循环继续边和退出边都拉出来。
3. **栈读写切片转发**（`remove_redundant_store_load`），处理常量 `rsp` 偏移下的 `8B -> 4B` 以及两个 4B 拼 8B。

读源码的好处是也能顺手看到它真实卡在哪：Pushan 没有 handler 摘要缓存，每轮拓宽都要重跑全图 CFG（作者自己也留了 `#TO DO`）；`find_vip` 只查 `rbx..r11` 漏了 `r12..r15`；通用多路 switch 恢复代码被注释掉了；`cfg_vm_deobfuscation.py:3542` 还有个没生效的 `all_successors` 死变量；核心 5 个文件里留着 51 处激活的 `ipdb.set_trace()` 和 3 处样本地址特判。而且它的后端化简明显偏弱，官方样例 `samples/loop_ultra_vmp/last_decomp_result.c` 一个 5 次循环反编译出来 111 行里有 64 行还挂着原始 `amd64g_calculate_rflags_all` 和未折叠的滚动密钥分支。

相比之下，GLQ 这套 `aegraph` + `SiMBA` + `CircleRange` CEGIS + 活跃性裁剪刚好补了 Pushan 的算术和标志化简短板，而 Pushan 的 `(vIP, addr, rsp)` 回边闭合与状态差异拓宽刚好补了我们树状路径展开遇到循环就炸的短板。

---

## 六、两轮收口：从 24/35 推到 49/49（0 前沿）

把 GLQ 这边的扩展和从 Pushan 借来的思路合在一起，我们分两轮做了几项通用改动，没有写任何一条针对某个样本的地址、常量或寄存器名特判：

1. **字节寻址 Z3 `QF_ABV` 数组内存**：把 `Load` 统一降级到单个字节数组 `MEM_BYTE_0_64`，栈窗口写和 IAT 初始化不碰全局内存版本。`02-constants::table_lookup` 立刻从 Z3 反例变成 `proved_model`，顺带把 `pick_color`、`pick_planet`、`select_op` 也一起证了（25/25 直线目标全部通过）。
2. **128 位 XMM 与 IEEE-754 SSE2 提升**：补上 `xmm0..15` 和约 65 条 SSE/SSE2 浮点与整型指令，具体求值走 Python `struct` IEEE-754，Z3 走 `fpBVToFP`/`fpToIEEEBV`，返回时记录 `ret_xmm0` 和全局内存写。这一下把 `hardware_sqrt`、`sin_taylor`（6 个 Horner 泰勒系数逐位还原）、`dot_sse`（`-A/-B/-C` 三份随机重建拿到同一张全表达式证书 `b745d2622042`）和 220,987 条指令的 `matmul_sse`（10 组 64 字节输出缓冲区，160 个浮点数逐位对上）全拉通了。
3. **有界 `QF_ABV` 虚拟跳转表求解**：当符号 `vip_expr` 读一张按索引访问的只读表，并且当前路径约束能把索引限定在 `<= 64` 的有限域里时，注入 PE 只读字节作为数组公理，枚举可行值并验证无遗漏，把同目标合并。`06-switch::month_days`（177,920 指令、15 条路径）和 `op_name` 都解出来了。`month_days` 的 `-A` 和 `-B` 产出的 15 路径 C 代码逐字节一致，验证者另挑了没见过的 `-C` 盲跑也跑出了同样 15 条路径，50/50 差分全过。
4. **`O(|V|)` DAG SSA 发射**：8 轮展开的 `01-arith::op_xorshift` 有 212,613 条指令，之前其实算出来了，只是打印成树时遭遇 2<sup>24</sup> 级指数爆炸。改成线性 DAG SSA 发射并限制局部 Z3 化简预算后，`01-arithmetic` 11/11 全通；`08-crackme::checksum` 的第 5 条分支也一起过关。
5. **循环回边闭合、SSA φ 与嵌套栈**：按 `(site_ip, target_va, rsp_const)` 记祖先节点（Pushan `max_iterations=1` 的做法），撞上回边就比较入口和回边状态，保留相同的 `vIP`/`vKey`/`rsp`，只给变化的数据槽分配 `phi_k`，用死 φ 后向活跃性裁剪消掉垃圾，再扩展成 `recovering_edges` 栈支持嵌套循环，同时升级 CEGIS 支持 2 变量偏置关系（比如 `v1 + 1 == v2`）和子项判零。结果 `05-loops::popcount`、`05-loops::digit_sum`（自动还原魔数 `0xcccccccd` 和 `phi_21 <= 9`）和约 24 万–34 万指令的 `19-hashes::crc32` 全部解开。
6. **虚拟自递归调用帧摘要**：之前的 `factorial` 被栈指针漂移守卫准确拦下来（它不是原地循环，而是 `vSP` 每次往低地址挪 `0x30`）。我们顺势把这个守卫扩成一般化的递归帧匹配：读出新帧里的返回续点 `ret_cont_va`，借入口状态在保存区里的槽位平移双射重建全部 15 个调用点寄存器，确认参数确实在变（排除死循环），然后发射 `rec1_factorial = factorial(rcx=rcx-1)`，恢复调用后状态继续提升乘法。`07-recursion-A.exe` 的 98,621 条商业 Ultra 指令最后还原成这样：

```c
uint64_t factorial(uint64_t rcx, uint64_t rdx, uint64_t r8, uint64_t r9) {
    if ((((uint32_t)rcx) <= 1)) {
        return 1;
    } else {
        uint64_t rec1_factorial = factorial(rcx=((uint64_t)(((uint32_t)rcx) - 1)));
        return (((uint64_t)((uint32_t)rcx)) * rec1_factorial);
    }
}
```

`-B` 盲测吐出逐字节一样的 8 行代码；独立验证者又另挑了从未碰过的 `07-recursion-C.exe::factorial` 和 `19-hashes-C.exe::crc32` 盲跑，也都直接通过（`crc32("123456789") == 0xcbf43926`）。

7. **`WriteFile` 定长切片解码与有序写日志缓存**：`00-hw_fullA_entry`（443,321 条指令）和 `04-ifelse::print_sign`（1,643,563 条指令）难就难在商业 VMP 把 `print()` 内联揉进了函数里，一路踩到 `GetStdHandle`、`WriteFile` 和内联 `strlen`。补上按 `r8` 字节定长从只读节解字符串切片后，`00-hw_fullA_entry` 还原出了 `'Hello World!\n'` 和 `ExitProcess(0)`，`print_sign` 还原出了 `'sign:      '` 和三个分支的 `'zero\n'`、`'positive\n'`、`'negative\n'`。

三轮在同一套测试集上的数字变化：

| 阶段 | 原 35 目标 (`[PROVED]` / `[COND]` / `[FRONTIER]`) | 全量套件 | Z3 `QF_ABV` | Unicorn Win64 差分 |
|---|---|---|---|---|
| 盲测基线（Demo 引擎 + `glq.exe`） | `0` / `0` / `35`（81 PE `0/236`） | — | `0` | `0` |
| 第一轮（直线程化 + AllSAT + CEGIS） | `24` / `2` / `9` | `24 / 35` | `20 / 21` | `24/24`（1,508 向量） |
| 融合 Pushan + 数组 + SSE2 + 跳表 + 循环 | `29` / `2` / `4` | `41 / 47` `[PROVED]` | `25 / 25` | `41/41`（2,141 向量） |
| 最终收口（递归 + CRC32 + 有序缓存 + Merkle） | `31` / `4` / `0` | `45/49 [PROVED]`、`4/49 [COND]`、`0/49 [FRONTIER]` | `25 / 25` | `45/45`（2,341 向量，0 偏差） |

`popcount` 的输出也在最后一轮顺手洗干净了，原来留在循环退出条件里的 RFLAGS 奇偶字（`phi_18` 和 `0x9669`）被子项判零 CEGIS 压回了标准的 Brian Kernighan 写法：

```c
uint64_t popcount(uint64_t rcx) {
    if ((((uint32_t)rcx) == 0)) {
        return 0;
    } else {
        if (((((uint32_t)rcx) & (((uint32_t)rcx) - 1)) != 0)) {
            uint64_t phi_17 = ((uint64_t)(((uint32_t)rcx) & (((uint32_t)rcx) - 1)));
            uint64_t phi_19 = 1;
            while (1) {
                if (((((uint32_t)phi_17) & (((uint32_t)phi_17) - 1)) == 0)) {
                    return ((uint64_t)(((uint32_t)phi_19) + 1));
                } else {
                    uint64_t next_phi_17 = ((uint64_t)(((uint32_t)phi_17) & (((uint32_t)phi_17) - 1)));
                    uint64_t next_phi_19 = ((uint64_t)(((uint32_t)phi_19) + 1));
                    phi_17 = next_phi_17;
                    phi_19 = next_phi_19;
                    continue;
                }
            }
        } else {
            return 1;
        }
    }
}
```

---

## 七、几件让我印象挺深的小事

跑完 49 个目标以后，回头翻记录，真正值得记下来的倒不全是那几个通过率，反而是中间抓出来的几个毛病和不太好看的实测数据。

一个是 `HandlerSummaryCache`。第一版写完单测全绿，但一开到真实样本 `op_xorshift` 上就撞上了别名偏差。查到底发现 handler `0x14016b05d` 里有一条 `xchg [rsp + rsi - 0x7E303EB9], rax; pop rsi`：编译模板时，程序误把带栈标记的 `__h_rsp` 和不带栈标记的 `__h_rsp + __h_rsi + C` 当成不交地址，重放时又走了 `mem_slots` 字典序而不是实际写入顺序。如果没有开/关对照和证书校验，这种错很容易静默混过去。后来补上了 `load_log` 读写水位检查、禁止模板变量走栈快路径、按真实写序重放，49 个目标累计命中 11,014 次、跳过 553,115 条指令，结果零偏差（`op_xorshift` 和 `crc32-A` 的 ON/OFF 证书完全一致）。不过它的实际墙钟提速并不好看：`op_xorshift` 是 `0.95x`，`crc32-A` 是 `1.01x`。因为大约 89% 的商业 Ultra handler 会触发保守的 RAW 栈别名回退，Python 层模板实例化开销几乎抵消了解码节省。这倒也说明白了一件事：缓存要真出大提速，得靠更精确的静态别名分析和迁回 Rust 原生实现。

另一个是证书本身出过一次乌龙。在 `popcount` 和 `month_days` 的中间版本里，独立验证时突然发现两个完全不相干的函数（`digit_sum` 和 `op_name`）竟然报了同一个证书摘要 `6b47e3a0d644`。去翻 `epistemic.py:145` 才看见，`weakest_all` 在同级 `ProvedWithinModel` 平局时直接返回了 `items[0]`，所以多分支函数的顶层摘要其实只哈希了根守卫谓词（那俩函数刚好都以 `rcx <= 9` 开头）。发现后改成了顺序敏感的 Merkle 摘要（`glq_vmp.merkle.v1`），`digit_sum`（`ca7b571dc4b8`）和 `op_name`（`0558ae5accb5`）立刻分开了，而 15 路径的 `month_days-A` 和 `month_days-B` 拿到的才是真正覆盖整棵决策树的同一张证书 `e3686e2e1298`。

还有一处克制：`00-hw_fullA_entry` 和 `04-ifelse::print_sign` 调完 `GetStdHandle` 回到虚拟机后，VMP 的重入桩会对调用破坏后的未约束 RFLAGS 分支一次，生成两支语义等价的子树。我们没有图输出漂亮去写启发式规则把另一支剪掉，而是老老实实保留下来，同时把调了外部 Win32 API 的函数标成 `[COND]` 而不是 `[PROVED]`。

---

## 八、当前的边界，以及一些想法

需要清醒一点：虽然这 49 个商业 VMP 3.12.0 Ultra 目标全部清了零（`0` 前沿），但这并不代表"任意 VMP 保护的二进制都能一键还原了"。下面这几类东西目前依然在静态闭包之外：

- **磁盘加壳加密**：比如 Case 0 的 `case0_virt_packed.exe`，`.text` 到 `.vmp0` 在磁盘上 `raw_size=0`，纯静态不可能凭空读出密文。真要做，得先借类似 `glq-slice::emul::ActiveModel` 的仿真器跑 `.vmp2` 解包器到 OEP，再把快照带 `Conditional` 标签交给静态管线。
- **外部系统状态与反篡改**：像 VMP 3.12 Demo 守卫读的运行时全局指针 `0x140043900`，或者开了内存保护之后的 `vCrc32` 校验，以及所有 Win32/内核 API 调用，在没有对应 OS 语义模型之前都只能停在 `[COND]`。
- **更复杂的控制流**：间接虚函数指针调用、跨函数的互递归、带浮点条件的循环，以及 `zlib`/`sqlite3` 这种万行级规模下成百上千个虚拟化函数的跨模块回调和别名控制。
- **工程落地差距**：目前跑通 49 个目标的是独立的 Python 原型，还没有真正并回 GLQ 的 Rust 工作区。要想扛住真实大程序，还得补齐递归下降解码（修 `mjson` 那种 `jmp +N`）、Track A 按支配区域分窗规范化（修 `inflate` 21K `RfOp`）、把 `--invcc` 从整块 `2..=64` 改成表达式依赖锥切片，再把直线程化前端接进 `vm_table.rs` 和 `glq-memo` 的 `.gqc` 缓存。

写完这半年来的东西，对照着刚开源的 Rattle 看，我越来越觉得形式化证明在工程里的用法其实正在变。过去大家聊形式化验证，默认想到的都是 Coq/Isabelle/Lean 里写几千行策略去证一个非常精巧的定理，门槛高到普通工程团队很难碰。但现在无论是 Rattle 用 AnTT 和自举的 O3 验证后端去让 LLM 帮人写并验证底层代码，还是 GLQ 用 Varisat、无环 E-Graph、SiMBA 和原子回滚去确保反编译和分析的每一步都不瞎改，背后其实都是同一个朴素的诉求：**分析工具和生成工具变得越来越复杂、越来越自动化，人已经没法肉眼逐行担保它们没出错了。**

一旦你习惯了"每个优化 pass 背后都有一个独立检查器""拿不到证明就老实标 `Candidate` 或 `OpenFrontier`"，再回头用纯粹靠猜的工具，心里其实会挺不踏实的。哪怕 GLQ 现在的证明只覆盖模型内部，哪怕 VMP 实验里 Python 原型还有很多粗糙的地方，把验证门控、边界标注和真实数据摆在台面上，本身就已经省掉了无数无意义的猜忌。

正向从规范证到机器字节，逆向从机器字节证回可理解的语义。两边走的不是同一条路，但以后大概会在越来越近的地方碰面。
