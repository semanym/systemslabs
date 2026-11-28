# SystemsLabs

> **亲手击穿运行时、亲眼目睹不变量失守、现场修复看曲线回稳。**
> *Break the runtime, watch the invariant fail, fix it live.*

**在线访问 / Live Site**：[https://semanym.github.io/systemslabs/](https://semanym.github.io/systemslabs/)（默认中文，支持右上角切换英文或直接访问 [`?lang=en`](https://semanym.github.io/systemslabs/?lang=en)）

`MIT 协议` · `15 套交互应用` · `43 个交互仿真` · `12 场 SRE 故障演练` · `148 项确定性单测` · `7 篇深度技术长文` · `零外部 CDN` · `100% 离线单文件 HTML` · `中文 / EN`

---

## 项目简介

**SystemsLabs** 是一本零外部依赖的静态交互式系统与 AI 工程实验书，整合了 **12 套核心系统与 AI 工程实验室**、**3 套量化性能建模与故障决策演练室**，以及 **7 篇脱敏生产级排障长文**，面向系统、数据库、内核、分布式、GPU/ML、性能容量与 SRE 工程师。

每个实验室背后都是浏览器内运行的真实离散步进状态机（无外链脚本、无远程字体、无第三方框架、无统计埋点），并内置一键破坏开关——亲手关掉 Go GC 混合写屏障制造悬垂指针、切分 5 节点 Raft 集群观察旧 Leader 回滚、篡改 System Prompt 第 1 个 Token 触发 RadixAttention 缓存雪崩、在 `EPOLLET` 下故意漏读制造连接永久挂死、用 UUIDv4 主键砸爆 B+Tree 页分裂、把高频原子计数器塞进同一条 64B 缓存行引爆伪共享、在 2 核容器塞 8 个线程触发 CFS 限流、手撕 9 块 Reed-Solomon 分片中的任意 3 块、引爆 ReDoS `(a+)+b`、关掉 `1/√dₖ` 缩放看 Softmax 梯度塌缩、触发 CUDA 32 路 Bank 冲突，或把 USL 推过拐点 `N*`——让抽象机制成为肉眼可见的排障直觉。

> **English Note:** SystemsLabs is a zero-CDN, single-file offline interactive systems & AI engineering book (12 core labs, 3 performance/SRE/decision studios, and 7 deep technical field guides). The portal and all 15 interactive apps default to Chinese (`zh-CN`) with full English support via the top-bar `EN` toggle or [`?lang=en`](https://semanym.github.io/systemslabs/?lang=en), persisted across pages via `localStorage`.

---

## 展品目录

### 01 · 核心系统与 AI 工程实验室（12 套）

| 实验室 | 路径 | 包含仿真器 | 核心不变量与单测 |
| :--- | :--- | :--- | :--- |
| **GoRuntimeLab** | `labs/goruntimelab.html` | 1. GMP 调度器与工作窃取<br>2. 三色标记写屏障与 `GOMEMLIMIT` 死亡螺旋<br>3. 亚稳态故障与重试风暴 | 8 项单测（`schedtick % 61`、`handoffp`、10ms sysmon 抢占、关闭写屏障悬垂指针、重试雪崩与退避自愈） |
| **DistSysLab** | `labs/distsyslab.html` | 1. LSM-Tree、Bloom Filter 与写放大<br>2. Raft 选主、网络分区与日志回滚收敛<br>3. 一致性哈希、虚拟节点与热点分片雪崩 | 10 项单测（Bloom 探测跳过、L0 写停顿、Raft §8 NOOP 与愈合回滚、VNodes 标准差、Zipf 热点加盐） |
| **LLMEngineLab** | `labs/llmenginelab.html` | 1. PagedAttention CoW 与 Radix 前缀缓存击穿<br>2. 静态批处理 vs 连续批处理 vs Chunked Prefill<br>3. 投机解码与无损残差重采样验证 | 8 项单测（PagedAttention 显存碎片、首 Token 改动缓存雪崩、16k 输入 Chunked Prefill 削平 ITL 毛刺、`norm(max(0, p-q))` 无损校验） |
| **KernelNetLab** | `labs/kernelnetlab.html` | 1. TCP CUBIC vs BBR（深缓冲膨胀与随机丢包）<br>2. SYN / Accept 双队列与 `TIME_WAIT` 端口池<br>3. `select/poll` vs `epoll` (LT/ET) vs `io_uring` | 8 项单测（CUBIC 6×BDP 排队膨胀 vs BBR 锚定 BDP、`syncookies` 抗 SYN 洪泛、Accept 溢出静默丢 ACK、`EPOLLET` 未抽干死锁、`io_uring` 双环降系统调用） |
| **DBInternalsLab** | `labs/dbinternalslab.html` | 1. B+Tree 页分裂、填充率与范围扫描<br>2. MVCC 快照隔离与 Write Skew 写偏斜<br>3. Join 优化器代价与过期统计信息计划翻车 | 10 项单测（UUIDv4 50% vs 顺序 94% 填充率、可重复读写偏斜 vs `FOR UPDATE / SSI`、过期统计触发 20× Nested Loop 与 `ANALYZE` 修复） |
| **CPUArchLab** | `labs/cpuarchlab.html` | 1. 64B 缓存行、MESI 一致性与伪共享<br>2. 2-bit 分支预测器与 15 周期流水线冲刷<br>3. Store Buffer、x86 TSO 与 ARM64 弱内存序 | 7 项单测（相邻计数器 MESI `M↔I` RFO 风暴 vs `alignas(64)`、无序数组分支惩罚 vs 无分支 `CMOV`、Dekker `r1=0, r2=0` 重排与 `MFENCE / LDAR`） |
| **OSSchedVMLab** | `labs/osschedvmlab.html` | 1. Linux CFS 容器配额限流冻结<br>2. 48 位四级页表虚拟内存与 2MB 大页 TLB<br>3. S3-FIFO vs LRU/LFU 缓存淘汰 | 9 项单测（8 线程 200ms/100ms 配额冻结 vs `GOMAXPROCS=2` 与 `20ms` 周期、9-9-9-9-12 逐位遍历与 >10× 大页 TLB 命中、S3-FIFO 抗扫描污染） |
| **StorageEncodingLab** | `labs/storageencodinglab.html` | 1. DEFLATE（LZ77 + 哈夫曼）与香农熵边界<br>2. Hamming SECDED 与 `GF(2⁸)` Reed-Solomon `RS(6+3)`<br>3. HyperLogLog 与 Count-Min Sketch | 12 项单测（100% 无损 DEFLATE 往返、112/112 单比特自愈、全部 `C(9,3)=84` 种 3 盘损毁无损恢复、HLL 百倍省内存与 CMS 保守更新） |
| **CRDTClockLab** | `labs/crdtclocklab.html` | 1. 向量时钟与并发分叉冲突检测<br>2. OR-Set（Add-Wins）与 RGA 协同文本 CRDT<br>3. 流行病 Gossip（Push vs Push-Pull） | 10 项单测（逐分量 max 合并、因果/并发精确判定、OR-Set 半格代数律、RGA 6 种合并顺序逐字节一致、25% 丢包下 Gossip 100% 收敛） |
| **ParserRegexLab** | `labs/parserregexlab.html` | 1. 回溯正则 ReDoS vs Thompson 线性 NFA<br>2. 子集构造（`NFA → DFA`）状态映射<br>3. Pratt 绑定力表达式与 AST 解析器 | 10 项单测（回溯/NFA 100% 等价、`(a+)+b` 与 Russ Cox `a?ⁿaⁿ` 指数爆炸 vs 线性 NFA、DFA 状态子集步进、Pratt 右结合幂运算与一元优先级） |
| **MLMathLab** | `labs/mlmathlab.html` | 1. 优化器竞速（SGD vs Momentum vs AdamW）<br>2. 缩放点积自注意力、因果掩码与 RoPE<br>3. LoRA 与 Jacobi SVD 低秩奇异值谱 | 14 项单测（病态峡谷与鞍点逃逸、数值差分梯度校验、关掉 `1/√dₖ` 梯度塌缩、因果掩码与温度单调性、指令微调 `r=2` 捕获 >80% 能量） |
| **GPUComputeLab** | `labs/gpucomputelab.html` | 1. 32 线程 SIMT Warp 分支发散与活跃掩码<br>2. 128B 全局内存合并访存（SoA vs AoS）<br>3. 共享内存 32 路 Bank 冲突与 `[32][33]` 填充 | 15 项单测（奇偶 50% / 4 路 25% 效率 vs 无分支 100%、步长 1 vs 32 的 32 倍事务差距、`gcd(s,32)` 冲突定律与 `[32][33]` 彻底消除） |

### 02 · 性能建模、SRE 演练与决策工作室（3 套）

| 工作室 | 路径 | 核心模块 | 核心不变量与单测 |
| :--- | :--- | :--- | :--- |
| **PerfQueueLab** | `labs/perfqueuelab.html` | 1. 通用可扩展性定律（USL）与倒退悬崖<br>2. 排队论曲棍球杆（Kingman VUT & Erlang-C 池化）<br>3. Roofline 屋顶线（带宽墙 vs 算力屋顶） | 12 项单测（`β > 0` 过拐点 `N*` 吞吐倒退、Kingman `ρ/(1−ρ)` 方差放大与 16 节点共享池胜出、Roofline 脊点 `I*` 与 Batch 跃迁） |
| **SRE Warbook** | `labs/warbook.html` | 12 场 Staff 级 SEV-0/SEV-1 生产故障演练（运行时、缓存、数据存储、服务网格、限流与网络协议） | 7 项单测（确定性状态图推演、指标变化计算、诊断权衡评分与复盘裁决） |
| **DecisionLab** | `labs/decisionlab.html` | 1. 凯利公式与非遍历性<br>2. 贝叶斯基率谬误与告警疲劳<br>3. 噪声重复囚徒博弈锦标赛<br>4. 37% 最优停止与多臂老虎机 | 8 项单测（集合均值与中位数命运分化、贝叶斯后验精确度、宽容策略 GTFT 胜出、UCB1 / Thompson 遗憾界） |

### 03 · 深度技术长文（7 篇）

| 长文标题 | 路径 | 配套实验室 | 核心主题 |
| :--- | :--- | :--- | :--- |
| **长程自主 Coding Agent 的可靠性工程** | `essays/long-horizon-agent-reliability.html` | `LLMEngineLab` | 复合可靠性数学（`0.95¹⁰ = 59.9%`）、`O(N²)` Prefill 与前缀缓存击穿、上下文腐烂、MEA 外置状态机与对抗证伪 |
| **高并发 Go 服务的三个隐形杀手** | `essays/go-runtime-metastable-failure.html` | `GoRuntimeLab` | GMP 抢占与长尾延迟、混合写屏障与 `GOMEMLIMIT` GC CPU 颠簸、亚稳态重试风暴与线上排障速查表 |
| **高并发 Linux 网络栈的三个生产陷阱** | `essays/linux-network-stack-field-guide.html` | `KernelNetLab` | 深缓冲 CUBIC Bufferbloat vs BBR BDP、SYN/Accept 静默丢 ACK 与 `TIME_WAIT` 耗尽、`EPOLLET` 挂死与 `io_uring` SQ/CQ |
| **MySQL/Postgres 事务隔离与查询引擎的三个生产盲区** | `essays/database-internals-field-guide.html` | `DBInternalsLab` | UUIDv4 vs UUIDv7 页分裂与写放大、MVCC 快照隔离写偏斜（`REPEATABLE READ ≠ 串行化`）、过期统计信息触发 20× Nested Loop 翻车 |
| **写给 Go/C++ 工程师的现代 CPU 微架构实战** | `essays/cpu-microarchitecture-field-guide.html` | `CPUArchLab` | 64B 缓存行 MESI 伪共享与 `perf c2c`、15 周期分支冲刷与 `CMOV`、Store Buffer 在 x86 TSO 与 ARM64（`LDAR`/`STLR`）下的重排差异 |
| **从 Raft 强一致到 CRDT 最终一致** | `essays/raft-to-crdt-clocks-gossip.html` | `DistSysLab` & `CRDTClockLab` | Raft 跨洲 RTT 与离线物理边界、Lamport/向量时钟与 DVV 因果序、半格代数 OR-Set/RGA 离线零冲突合并、Push-Pull Gossip |
| **高密度存储与高吞吐系统的数学基石** | `essays/storage-coding-sketches-scalability.html` | `StorageEncodingLab` & `PerfQueueLab` | 香农熵与 DEFLATE 压缩边界、1.5× `GF(2⁸)` Reed-Solomon 纠删码、1.5 KB HyperLogLog 与 Count-Min、USL/Kingman/Roofline 定律 |

---

## 目录结构

```text
systemslabs/
├── index.html                                    # 中文默认双语门户 + 15 张手绘 SVG 预览 + 主题筛选与 `/` 搜索
├── 404.html                                      # GitHub Pages 404 兜底页，直达全部 15 套应用与 7 篇长文
├── favicon.ico                                   # 离线图标
├── labs/                                         # 15 套独立离线单文件交互实验室与演练室
├── essays/                                       # 7 篇独立离线中文深度技术长文
├── LICENSE                                       # MIT 协议
└── README.md
```

---

## 本地预览

无需任何构建步骤，在仓库根目录启动任意静态文件服务器即可：

```bash
python3 -m http.server 8080
# 浏览器打开 http://127.0.0.1:8080
```

URL 查询参数支持（用于分享或直达特定语言/主题）：
- 默认中文：`https://semanym.github.io/systemslabs/` 或 `?lang=zh&theme=dark`
- 切换英文：`https://semanym.github.io/systemslabs/?lang=en&theme=light`

---

## 开源协议

基于 [MIT License](./LICENSE) 发布。
