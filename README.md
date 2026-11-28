# SystemsLabs

> **Break the runtime, watch the invariant fail, fix it live.**
> **亲手击穿运行时、亲眼目睹不变量失守、现场修复看曲线回稳。**

**Live Site / 在线访问**: [https://semanym.github.io/systemslabs/](https://semanym.github.io/systemslabs/)

`MIT License` · `15 Interactive Apps` · `43 Interactive Simulations` · `12 SRE War-Games` · `148 Deterministic Unit Tests` · `7 Deep Technical Essays` · `0 External CDN Dependencies` · `100% Offline Single-File HTML` · `EN / 中文`

---

## Overview / 项目简介

**SystemsLabs** is a static, zero-CDN interactive systems & AI engineering book uniting **12 core systems & AI engineering laboratories**, **3 quantitative performance, SRE & decision studios**, and **7 clean-room production field guides** for systems, database, kernel, distributed systems, GPU/ML, performance, and SRE engineers.

Every simulator runs a real discrete-tick state machine in the browser (no canned videos, no remote fonts, no frameworks, no analytics) and exposes deliberate sabotage switches—turning Go's GC write barrier OFF, splitting a 5-node Raft cluster across a partition, mutating token #1 in a cached system prompt, skipping `EAGAIN` drain on an `EPOLLET` socket, hammering a B+Tree with UUIDv4 keys, packing two hot atomics onto one 64-byte cache line, throttling 8 threads inside a 2-core CFS quota, smashing 3 of 9 Reed-Solomon shards, triggering ReDoS `(a+)+b`, turning off `1/√dₖ` attention scaling, creating 32-way CUDA shared-memory bank conflicts, pushing USL past peak concurrency `N*`, or overbetting 2.2× Kelly—so invariant failure is observable step by step.

**SystemsLabs** 是一本零外部依赖的静态交互式系统与 AI 工程实验书，整合了 **12 套核心系统与 AI 工程实验室**、**3 套性能建模与故障决策演练室**以及 **7 篇生产级深度排障长文**，覆盖 Go 运行时、分布式共识与 CRDT、大模型推理与深度学习数学、GPU/CUDA SIMT、Linux 内核网络与调度、数据库与存储编码、现代 CPU 微架构、正则自动机与语法解析、可扩展性排队论与 Roofline、Staff 级故障指挥演练与决策数学。所有页面均为单文件离线 HTML，支持中英双语与浅色/深色主题切换。

---

## Exhibits / 展品目录

### 01 · Core Systems & AI Engineering Laboratories / 核心系统与 AI 工程实验室

| Lab | Path | Simulators Included | Verified Invariants |
| :--- | :--- | :--- | :--- |
| **GoRuntimeLab** | `labs/goruntimelab.html` | 1. GMP Scheduler & Work-Stealing<br>2. Tri-Color GC Write Barrier & `GOMEMLIMIT` Death Spiral<br>3. Metastable Failure & Retry Storm | 8 unit tests (`schedtick % 61`, `handoffp`, `10ms` sysmon preemption, Write Barrier OFF dangling pointer, retry collapse & recovery) |
| **DistSysLab** | `labs/distsyslab.html` | 1. LSM-Tree, Bloom Filters & Write Amplification<br>2. Raft Leader Election, Partition & Log Convergence<br>3. Consistent Hashing, VNodes & Hot-Shard Cascade | 10 unit tests (Bloom probe reduction, L0 write stall, Raft §8 NOOP & minority rollback on heal, VNode stddev, Zipf key salting) |
| **LLMEngineLab** | `labs/llmenginelab.html` | 1. PagedAttention CoW & Radix Prefix Cache Bust<br>2. Static vs Continuous Batching vs Chunked Prefill<br>3. Speculative Decoding & Lossless Verification | 8 unit tests (PagedAttention fragmentation, token-#1 cache bust, 16k-prompt Chunked Prefill ITL spike cut, residual resampling `norm(max(0, p-q))`) |
| **KernelNetLab** | `labs/kernelnetlab.html` | 1. TCP CUBIC vs BBR (Bufferbloat & Random Loss)<br>2. SYN / Accept Dual Queues & `TIME_WAIT` Port Pool<br>3. `select/poll` vs `epoll` (LT/ET) vs `io_uring` | 8 unit tests (CUBIC 6×BDP queue bloat vs BBR pacing, `syncookies` SYN flood survival, Accept overflow silent ACK drops, `EPOLLET` non-drain hang, `io_uring` SQ/CQ syscall reduction) |
| **DBInternalsLab** | `labs/dbinternalslab.html` | 1. B+Tree Page Splits, Fill Factor & Range Scan<br>2. MVCC Snapshot Isolation & Write Skew<br>3. Join Optimizer Cost & Stale-Stats Regression | 10 unit tests (UUIDv4 50% vs sequential 94% fill factor, Repeatable Read Write Skew anomaly vs `FOR UPDATE / SSI`, stale-stats Nested Loop cliff vs Hash Join & `ANALYZE`) |
| **CPUArchLab** | `labs/cpuarchlab.html` | 1. 64-Byte Cache Lines, MESI Coherence & False Sharing<br>2. 2-Bit Branch Predictor & 15-Cycle Pipeline Flush<br>3. Store Buffers, x86 TSO vs ARM64 Weak Ordering | 7 unit tests (adjacent counter MESI `M↔I` RFO storm vs `alignas(64)` fix, unsorted branch flush penalty vs branchless `CMOV`, Dekker `r1=0, r2=0` reordering & `MFENCE / LDAR`) |
| **OSSchedVMLab** | `labs/osschedvmlab.html` | 1. Linux CFS Container Quota Throttling<br>2. 48-Bit 4-Level Virtual Memory & 2MB HugePages TLB<br>3. S3-FIFO vs LRU/LFU Cache Eviction | 9 unit tests (8-thread 200ms/100ms quota freeze vs `GOMAXPROCS=2` & `20ms` period, 9-9-9-9-12 bit-exact walk & >10× HugePage TLB hit rate, S3-FIFO scan resistance) |
| **StorageEncodingLab** | `labs/storageencodinglab.html` | 1. DEFLATE (LZ77 + Huffman) & Shannon Entropy<br>2. Hamming SECDED & Reed-Solomon `RS(6+3)` over `GF(2⁸)`<br>3. HyperLogLog & Count-Min Sketch | 12 unit tests (100% lossless DEFLATE round-trip, 112/112 Hamming single-bit heals, all `C(9,3)=84` 3-shard RS recoveries, HLL 100× memory cut & CMS conservative update) |
| **CRDTClockLab** | `labs/crdtclocklab.html` | 1. Vector Clocks & Concurrent Sibling Detection<br>2. OR-Set (Add-Wins) & RGA Collaborative Text CRDT<br>3. Epidemic Gossip (Push vs Push-Pull) | 10 unit tests (elementwise max merge, causal vs concurrent comparison, OR-Set semilattice laws, RGA bit-identical convergence across all 6 merge orders, 100% Gossip convergence under 25% packet loss) |
| **ParserRegexLab** | `labs/parserregexlab.html` | 1. Backtracking ReDoS vs Thompson NFA<br>2. Subset Construction (`NFA → DFA`)<br>3. Pratt Precedence & Binding-Power AST Parser | 10 unit tests (100% Backtracking/NFA equivalence, `(a+)+b` & Russ Cox `a?ⁿaⁿ` blowup vs linear NFA, exact DFA state-subset trace, Pratt right-assoc power & unary precedence) |
| **MLMathLab** | `labs/mlmathlab.html` | 1. Optimization Race (SGD vs Momentum vs AdamW)<br>2. Scaled Dot-Product Self-Attention, Causal Mask & RoPE<br>3. LoRA & Jacobi SVD Low-Rank Spectrum | 14 unit tests (ravine & saddle escape, finite-difference gradient match, `1/√dₖ` OFF entropy/gradient collapse, causal mask & temperature monotonicity, >80% FT energy at `r=2`) |
| **GPUComputeLab** | `labs/gpucomputelab.html` | 1. 32-Thread SIMT Warp Divergence & Active Masks<br>2. 128-Byte Global Memory Coalescing (SoA vs AoS)<br>3. Shared Memory 32-Bank Conflicts & `[32][33]` Pad | 15 unit tests (even/odd 50% & 4-way 25% warp efficiency vs branchless 100%, stride-1 vs stride-32 32× transaction penalty, exact `gcd(s,32)` bank-conflict law & `[32][33]` 32× fix) |

### 02 · Performance, SRE & Decision Studios / 性能建模、SRE 演练与决策工作室

| Studio | Path | Interactive Modules | Verified Invariants |
| :--- | :--- | :--- | :--- |
| **PerfQueueLab** | `labs/perfqueuelab.html` | 1. Universal Scalability Law (USL) & Retrograde Cliff<br>2. Queuing Hockey Stick (Kingman VUT & Erlang-C Pooling)<br>3. Roofline Model (Memory-Bandwidth Wall vs Compute Roof) | 12 unit tests (USL peak `N*` & retrograde throughput drop under `β > 0`, Kingman `ρ/(1−ρ)` variance scaling & 16-server pooling win, Roofline ridge point `I*` & batching shift) |
| **SRE Warbook** | `labs/warbook.html` | 12 Staff-Level SEV-0/SEV-1 Incident War-Games spanning Runtime, Cache, Data, Service Mesh, Flow Control & Network Protocols | 7 unit tests (deterministic scenario graph traversal, telemetry state deltas, scoring & postmortem verdicts) |
| **DecisionLab** | `labs/decisionlab.html` | 1. Kelly Criterion & Non-Ergodicity<br>2. Bayes Base-Rate Fallacy & Alert Fatigue<br>3. Noisy Iterated Prisoner's Dilemma<br>4. 37% Optimal Stopping & Multi-Armed Bandits | 8 unit tests (Kelly ensemble mean vs median divergence, Bayesian posterior precision, noisy IPD generous TFT dominance, UCB1/Thompson regret bounds) |

### 03 · Deep-Dive Technical Essays / 深度技术长文

| Essay | Path | Companion Lab(s) | Focus |
| :--- | :--- | :--- | :--- |
| **Reliability Engineering for Long-Horizon Coding Agents** (`长程自主 Coding Agent 的可靠性工程`) | `essays/long-horizon-agent-reliability.html` | `LLMEngineLab` | Compound error math (`0.95^10 = 59.9%`), `O(N²)` prefill & prefix cache invalidation, Context Rot, MEA externalized state machines, adversarial falsification |
| **Three Silent Killers of High-Concurrency Go Services** (`高并发 Go 服务的三个隐形杀手`) | `essays/go-runtime-metastable-failure.html` | `GoRuntimeLab` | GMP preemption & long-tail latency, hybrid write barriers & `GOMEMLIMIT` CPU thrashing, metastable retry storms & on-call triage cheatsheet |
| **Three Production Traps of High-Concurrency Linux Networking** (`高并发 Linux 网络栈的三个生产陷阱`) | `essays/linux-network-stack-field-guide.html` | `KernelNetLab` | Deep-buffer CUBIC Bufferbloat vs BBR BDP pacing, SYN/Accept silent ACK drops & `TIME_WAIT` exhaustion (`EADDRNOTAVAIL`), `EPOLLET` hung sockets & `io_uring` SQ/CQ |
| **Three Production Blind Spots of MySQL & Postgres** (`MySQL/Postgres 事务隔离与查询引擎的三个生产盲区`) | `essays/database-internals-field-guide.html` | `DBInternalsLab` | UUIDv4 vs UUIDv7 B+Tree 50% page splits & write amplification, MVCC Snapshot Isolation Write Skew (`REPEATABLE READ ≠ Serializable`), stale cardinality stats triggering 20× Nested Loop regressions |
| **Modern CPU Microarchitecture for Go & C++ Engineers** (`写给 Go/C++ 工程师的现代 CPU 微架构实战`) | `essays/cpu-microarchitecture-field-guide.html` | `CPUArchLab` | 64-byte cache line MESI false sharing & `perf c2c`, 15-cycle branch misprediction flushes & branchless `CMOV`, Store Buffer reordering across x86 TSO & ARM64 (`LDAR`/`STLR`) |
| **From Raft Strong Consistency to CRDT Eventual Consistency** (`从 Raft 强一致到 CRDT 最终一致`) | `essays/raft-to-crdt-clocks-gossip.html` | `DistSysLab` & `CRDTClockLab` | Raft cross-region RTT & offline boundaries, Lamport/Vector Clocks & DVV causal order, join-semilattice OR-Set/RGA offline convergence, Push-Pull Epidemic Gossip |
| **Mathematical Foundations of High-Density Storage & Throughput** (`高密度存储与高吞吐系统的数学基石`) | `essays/storage-coding-sketches-scalability.html` | `StorageEncodingLab` & `PerfQueueLab` | Shannon entropy & DEFLATE LZ77/Huffman limits, 1.5× `GF(2⁸)` Reed-Solomon erasure coding, 1.5 KB HyperLogLog & Count-Min Sketch, USL/Kingman/Roofline scalability laws |

---

## Directory Layout / 目录结构

```text
systemslabs/
├── index.html                                    # Bilingual EN/ZH landing page + 15 bespoke SVG previews + topic filter & `/` search
├── 404.html                                      # GitHub Pages 404 fallback linking all 15 apps & 7 essays
├── favicon.ico                                   # Offline icon
├── labs/
│   ├── goruntimelab.html                         # GoRuntimeLab (172 KB)
│   ├── distsyslab.html                           # DistSysLab (179 KB)
│   ├── llmenginelab.html                         # LLMEngineLab (197 KB)
│   ├── kernelnetlab.html                         # KernelNetLab (155 KB)
│   ├── dbinternalslab.html                       # DBInternalsLab (123 KB)
│   ├── cpuarchlab.html                           # CPUArchLab (144 KB)
│   ├── osschedvmlab.html                         # OSSchedVMLab (101 KB)
│   ├── storageencodinglab.html                   # StorageEncodingLab (109 KB)
│   ├── crdtclocklab.html                         # CRDTClockLab (99 KB)
│   ├── parserregexlab.html                       # ParserRegexLab (115 KB)
│   ├── mlmathlab.html                            # MLMathLab (110 KB)
│   ├── gpucomputelab.html                        # GPUComputeLab (93 KB)
│   ├── perfqueuelab.html                         # PerfQueueLab (136 KB)
│   ├── warbook.html                              # SRE Warbook (141 KB)
│   └── decisionlab.html                          # DecisionLab (86 KB)
├── essays/
│   ├── long-horizon-agent-reliability.html       # Essay 01 (65 KB)
│   ├── go-runtime-metastable-failure.html        # Essay 02 (64 KB)
│   ├── linux-network-stack-field-guide.html      # Essay 03 (71 KB)
│   ├── database-internals-field-guide.html       # Essay 04 (77 KB)
│   ├── cpu-microarchitecture-field-guide.html    # Essay 05 (70 KB)
│   ├── raft-to-crdt-clocks-gossip.html           # Essay 06 (73 KB)
│   └── storage-coding-sketches-scalability.html  # Essay 07 (73 KB)
├── LICENSE                                       # MIT License
└── README.md
```

---

## Local Preview / 本地预览

Serve the repository root with any static file server (zero build step required):

```bash
python3 -m http.server 8080
# Open http://127.0.0.1:8080
```

URL query overrides for sharing or screenshots:
- `https://semanym.github.io/systemslabs/?lang=en&theme=light`
- `https://semanym.github.io/systemslabs/?lang=zh&theme=dark`

---

## License

Released under the [MIT License](./LICENSE).
