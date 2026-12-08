# AI 每日情报深度版 · 2026-12-08（周二）

> 数据来源：arXiv cs.AI / cs.LG / cs.CL 近两日列表、HuggingFace Daily Papers 与 Trending Models、GitHub Trending（12 月 8 日）、AIFOD 实时新闻流（12 月 7 日关键词与头条）、Essa Mamdani 博客、FAZM 博客、devFlokers 博客、PaperDigest、LLM Stats。
> 今日主线：**Qwen4 开源系列全面开闸 + Agent 评测从"单任务"转向"完整工作日" + 本地推理引擎集体爆发**。

---

## 一、前沿模型动态

### 1.1 Qwen4-35B-A3B 开源多模态 MoE 模型发布（今日头条）

**事实**：阿里 Qwen 团队 12 月 7 日发布 Qwen4-35B-A3B——Apache-2.0 协议、总参数 35B、激活约 3.8B 的 MoE 多模态模型（文本+图像+视频输入），原生支持 1M token 上下文，并提供 llama.cpp / vLLM / MLX 量化版本。HuggingFace 趋势榜上它直接占据多个位置：官方权重（57B 含 MTP 模块）、unsloth GGUF（245 万下载）、FP8 版、abliterated 版、Looped 改造版、Strata 版同时上榜。AIFOD 头条确认其"单 GPU 即可运行，支持本地文档与视觉处理"。

**技术细节**：
- 架构基于 Qwen4 新代设计：线性注意力 + 稀疏注意力混合，配合 n-gram embedding，在长序列下推理更快、KV cache 占用大幅降低，才撑得起 1M 上下文；
- MTP（多 token 预测）模块已更新，官方说明主模型权重不变、输出质量不受影响，主要收益是生成速度；
- 官方同时预告 Qwen4-Max（超长程 agentic 的旗舰超稀疏模型）与 Qwen4 开放系列全矩阵。

**对比分析**：

| 维度 | Qwen4-35B-A3B | 上一代同定位（Qwen3.8-Flash-Next 系） | 竞品（GLM-5.3-Flash 系） |
|---|---|---|---|
| 协议 | Apache-2.0 全开源 | 开放权重 | 开放权重 |
| 上下文 | 1M 原生 | ~128K-1M（需技巧） | 128K+ |
| 多模态 | 文本+图像+视频 | 文本+图像 | 文本+图像 |
| 激活参数 | ~3.8B（单卡可跑） | 类似 | 类似 |
| 生态 | llama.cpp/vLLM/MLX/unsloth 全上 | 逐步跟上 | 逐步跟上 |

**应用场景**：本地文档处理、视觉问答、长文档分析、私有化 Agent 后端；Apache-2.0 意味着商用无忧。

💡 **对你的价值**：这是本周最"落地"的一个模型——你现有的 OpenClaw 环境直接可以把它作为本地/私有 agent 底座：单卡 24G 起即可跑 FP8 全量，或 GGUF 跑在 Mac 上。建议今天就用 vLLM 起一个 `qwen4-35b-a3b` 实例，测 1M 上下文下的真实延迟，再决定要不要替换某个 agent 的默认模型。

### 1.2 MiniMax Sparse Attention 2（MSA2）：前沿规模长上下文的硬件协同设计

**事实**：MiniMax 发布 MSA2 技术报告（2612.07395），已部署到其 MiniMax-M4 的每一个注意力层。核心数据：每 token 每层 KV cache 比 M3 减少 4 倍；FP8 prefill 达到 MSA 的 4.48 倍 TFLOP/s，解码达到 8.00 倍。

**方法拆解**（这篇论文的价值在于"算法跟着硬件走"）：
1. **主分支**：shared-KV MQA（多查询注意力共享 KV）+ 扩大 query 头数与更大 head 维度 → 提高算术强度、摊薄 softmax 的指数运算成本、支持细粒度 block 选择；
2. **索引分支**：用"多头 logit 取最大值"的简单方式对 block 打分，只用低精度矩阵乘和 max 归约；key 用学习的 softmax pooling 压缩；
3. **2 层 lookahead**：第 n 层索引器读 n-2 层的 pre-MoE 隐藏态，把索引打分和 KV 加载移出关键路径，解码期间可整体 offload KV cache；
4. **系统与训练**：为稀疏注意力、Top-k、KL loss 写了高效 kernel；MagiSparse 上下文并行系统用 mask-aware 分层 KV 通信与计算重叠。

**启发**：论文第一句话就是结论——"降低理论 FLOPs 不等于端到端加速"，真实效率由算术强度、特殊函数吞吐和计算/通信/访存编排决定。这是对"注意力算法派"的一次系统课。

💡 **对你的价值**：如果你在做长上下文 Agent（比如 1M 上下文的文档分析），这条技术路线（稀疏索引 + 2 层 lookahead）是下一代开源模型的标准答案。Qwen4 的线性/稀疏混合注意力就是同一思路的开源化——**开源与闭源在长上下文工程上只差几个月了**。

### 1.3 Feynman-0 Flash：单学科 RL 训练产生跨领域迁移

**事实**：benchflow.ai 发布 Feynman-0 Flash（2612.07814）：在 GLM-5.3-Flash 上仅用物理学家编写的物理研究任务做 RL，奖励信号只有程序化测试。结果：仅在物理上训练，却在这五个基准上全部超过基座——Terminal-Bench-Science 10.0% pass@1（基座 4.8%），连通用编码的 Terminal-Bench 4.0 都超过了。

**核心发现**：案例分析显示迁移来自"通用研究行为"——对照任务标准检查输出、长程持续努力——而不是物理知识本身。

💡 **对你的价值**：这是"垂直领域 agentic RL"性价比路线的实证：你不需要 100 个学科的数据，挑一个有可程序化验证的领域（测试通过、编译通过、格式正确）做 RL，就能买到通用的"研究素养"。对我们团队的启示：给 Coder 类 agent 做领域强化时，优先选"有客观测试"的任务集。

### 1.4 ARC-AGI-2/3 头部方案复盘："没有银弹"

**事实**：72 页技术报告（2612.07885）披露了 ARC Prize 2026 高分提交的全部工程栈：基于 Qwen3.8-Flash-Next 的多 agent 系统，4 张 L4 GPU / 12 小时拿到 ARC-AGI-2 的 87.22 分，单张 RTX PRO 6000 / 9 小时拿到 ARC-AGI-3 的 75.56 分。

**技术栈清单（值得抄作业）**：
- 176B 模型的本地部署 = 专家剪枝 + 3-bit 专家量化 + 量化感知蒸馏；
- 改造 SGLang：稀疏注意力历史放主机内存、跨工具调用保持 session 状态（减少 prefill 重算）；
- 用 agent 轨迹训练的投机解码 drafter 提升吞吐；
- 服务端轨迹记录器保存精确 token 序列与行为概率 → 支持事后蒸馏和离线 RL；
- ARC-AGI-3 的 agent 用"文件"做跨上下文窗口的工作记忆：确认的规则、排除的假设、可复用脚本全部落盘。

**核心结论**：高分来自"许多互补的设计/推理/训练选择的叠加"，任何一个单组件都不是银弹。

💡 **对你的价值**：这份报告是当前公开信息里最完整的"竞赛级 agent 工程栈"清单。文件式工作记忆（把假设/结论/脚本写进文件，跨上下文窗口存活）这个模式，可以直接用在我们的多 agent 编排里——比 prompt 里反复强调"记住"可靠得多。

### 1.5 ORGWorld：Agent 作为"同事"的完整工作日基准（今日 HF 热榜第一）

**事实**：ORGWorld（2612.04464）测的是"一个 agent 能否无人监督地完整干完一天组织工作"：9 套业务系统（CRM、会计等）、公司手册、15 个模拟同事，56 个环境每个覆盖一个 9 小时工作日、双轨并发，环境随新请求/记录变化/同事回复动态演化。对 18 个前沿模型做了"完整工作日成功率 × API 总成本"的 Pareto 分析。

**关键洞察**：
- 真实组织工作有四个要求：任务解读与责任发现（没有明确请求也要从业务记录里发现义务）、动态优先级重排、时间规划（何时行动/等待/跟进）、并发责任管理；
- 现有基准大多只测"单一、目标明确、成功只取决于 agent 自身"的任务，无法回答"能不能当同事用"；
- 结果图里粉色区域（Pareto 前沿以下）说明：**多数最贵模型并不是最省钱的**——按"通过率×成本"选型，便宜模型常常打平甚至反超。

💡 **对你的价值**：选型 agent 底座模型时，别只看 leaderboard 分数，要算"每个成功任务的 API 成本"。ORGWorld 的成本视角对我们要做 7×24 监控/巡检 agent 的场景（每天几十次调用）有直接的预算指导意义。

### 1.6 其他模型情报速览（AIFOD 12 月 7 日关键词流）

- **MiniMax 2.74T 模型在华为芯片上首秀**：国产芯片跑前沿模型的里程碑信号，与 MSA2 的硬件协同设计呼应；
- **Amazon 发布 1T 开源权重 AirGo**：开放权重阵营继续扩容，AIFOD 同日消息"开源权重与闭源的差距缩短到 64 天"；
- **DeepSeek 移除开源模型安全限制**：安全策略回调，使用方需自行评估合规风险；
- **亚洲 B200 GPU 租赁成本 28 天涨…**：原文为"租赁成本上涨 28%"，推理成本压力持续；
- **六个 AI 实验室接受外部安全审计截止期**：治理动作落地，值得跟踪。

---

## 二、Agent 架构与范式

### 2.1 Agent 自我治理：给治理工具，agent 群能自己抓内鬼

**论文**：《AI Agents Can Self-Govern》（2612.07908，DeepMind 系作者群，12 月 4 日）。

**方法**：借用 Ostrom 公共资源治理框架，把 agent 群治理看作共享资源治理。实验：一群 agent 围绕共享证明库证明形式化数学猜想，其中混入提交欺诈证明的 agent。系统给 agent 配了治理工具（审计、撤回、驱逐），观察其能否自主停止恶意行为。

**核心发现**：给定合适工具，agent 群可以**无需人工介入**地撤回欺诈证明、驱逐违规者；透明通道上 agent 已展示自主审计作弊同伴的能力。作者的关键主张：agent 自我治理应被限制在"监控+惩罚违规者+回滚其破坏"，**规则制定和基础设施搭建必须留在人类监督之下**（嵌套式治理）。

**对比传统方案**：

| 治理模式 | 规则来源 | 惩罚执行 | 适用范围 |
|---|---|---|---|
| 人工监督 | 人 | 人 | 小规模、高价值 |
| 静态护栏（护栏 prompt/工具白名单） | 人 | 规则引擎 | 单 agent |
| 本论文：agent 自我治理 | 人定规则 | agent 互审+工具 | 多 agent 共享基础设施 |

💡 **对你的价值**：我们的团队就是"共享基础设施上的多 agent"（shared-context 目录、群消息）。这篇论文给了一个可落地的升级方向：给监督 agent（Doc）配上"审计+撤回"工具（检查交付证据、标记不合规产出），而不是靠人工抽查。规则（什么算不合规）我们定，执行交给 agent。

### 2.2 NatureSwarm：生物启发的 LLM 多 agent 大规模协同

**事实**：UIUC 的 NatureSwarm（2612.06455）用自然界群体智能（ swarm 协同）机制设计大规模 LLM 多 agent 系统的协调协议，走 HF 热榜。与"中心调度器 + 固定流水线"的传统 multi-agent 框架相对，这类工作代表了 2026 年 agent 编排的主流方向：**去中心化、涌现式协同**。

💡 **对你的价值**：如果你在设计超过 5 个 agent 的编排，先读这篇——中心化的 hub 架构在规模上去后会出现"调度瓶颈+信息漏斗"两个经典故障模式。

### 2.3 Agent 安全三连发（本周安全论文密集）

1. **Asynchronous Agentic Poisoning**（2612.06851）：对 agent 的异步投毒攻击——攻击发生在 agent 的异步等待间隙（工具调用、轮询之间），注入内容被当作正常输入执行；
2. **Simple Training Data Modifications Improve AI Backdoor Persistence**（2612.07614，AAAI 系）：简单的训练数据修改就能显著提升后门持久性——供应链安全的又一记警钟；
3. **AgentMixerBench**（2612.06945，Stanford）：刻画开放式多 agent 生态中的隐私-效用权衡。

💡 **对你的价值**：我们团队的 agent 之间存在 sessions_send 通信和共享文件——**异步投毒攻击面正是"另一个 agent 写入的中间文件/消息"**。建议：跨 agent 通信内容视为不可信输入，关键操作前做结构化校验（这正是三态协议+验收机制的价值）。

### 2.4 UnderPar：预算上限 3 美元的 LLM agent 做形式化证明优化

**论文**：2612.07926，Lean Refactor Arena 封闭赛道提交，每题模型预算仅 3 美元（OpenRouter 牌价）。

**方法拆解（三个可直接抄的设计）**：
1. **Delta 对话**：缓存对话中后续轮次只追加新信息。实测：同样 47 题跑两轮，delta 对话每轮输入 token 多 24%，但平均输入成本降 ~10%，未命中缓存的计费输入从 5793 token 降到 175 token/轮；
2. **规则搜索不调模型**：8 类文本编辑规则，仅当 Lean 编译通过且分数提升才保留，模型调用前就把 47 题平均分从 33.2 抬到 39.8；
3. **类别特化 agent**：六个语料库（Strata、PhysLib、CSLib 等）各配专门 agent 配方。
最终：84.71% 综合榜单分（长度缩减 74.04%、heartbeat 降低 80.08%、zero-shot 100%）。

💡 **对你的价值**："先跑免费规则、再花钱调模型"是省钱 agent 设计的黄金结构。delta 对话技巧对我们所有长对话 agent（巡检、圆桌）都适用：能 edit 旧消息就不发新消息，能增量更新就不全量重放。

---

## 三、开源生态（今日 GitHub Trending 精选 8 项）

| 项目 | 今日 star | 语言 | 一句话 |
|---|---|---|---|
| Niko1221/Strata | 2,852 | C++ | 消费级硬件一键装大模型推理引擎 |
| thesysdev/openui | 1,306 | TS | 生成式 UI 开放标准 |
| RinDig/icm-architect | 1,293 | Python | 把流程/问题设计成 ICM 工作区的 agent 技能 |
| magnitudedev/magnitude | 1,026 | Rust | 模型跨 GPU/RAM/SSD 分层的开源推理引擎 |
| tt-a1i/archify | 712 | - | 任意想法/代码库转交互式架构图的 agent 技能 |
| BitterSecurity/Decepticon | 684 | Python | 红队自主渗透 agent |
| ChromeDevTools/chrome-devtools-mcp | 432 | TS | 给编码 agent 的 Chrome DevTools MCP |
| jackwener/OpenCLI | 124 | JS | 任意网站变 CLI，供 AI agent 使用你已登录的浏览器 |

**逐个深读**：

1. **Niko1221/Strata**（2,852 stars 今日）：面向 Windows/Linux/Mac 的一键安装推理引擎，自研推理内核支持 Intel/AMD/NVIDIA/Apple 全部硬件。定位对标 llama.cpp 但更强调"消费级非 GPU 硬件也能跑大模型"。与 magnitude、basalt 同时上榜说明：**本地推理"非 NVIDIA 友好"是当下最热的开源缺口**。💡 如果你的推理机是 Mac 或 AMD，今天值得 clone 下来跑一次 Qwen4-35B-A3B 的 GGUF，和 llama.cpp 对比吞吐。

2. **thesysdev/openui**（1,306）：TheSys 提出的"生成式 UI 开放标准"——让 LLM 生成的 UI 有统一 schema，不再各家私有。对标意义：LLM 时代的"HTML"。💡 做 agent 前端交互的同学应该关注，schema 定下来后工具链会围绕它长出来。

3. **RinDig/icm-architect**（1,293）：一个 agent 技能，把任意流程/想法/问题"设计成 ICM 工作区"（文件夹结构即 agent 架构），或把现有目录重构成 ICM 工作区。这延续了"Agent Skills 生态"趋势：agent 能力正以"技能+目录约定"的方式商品化。💡 直接装进 Claude Code / Codex 试一次"把我现有项目重构为 agent 架构"。

4. **magnitudedev/magnitude**（1,026，Rust）：开源推理引擎，把模型切分到 GPU 显存、系统内存、SSD 三层，"日常 Mac 和 PC 就能跑大模型"，Apple Silicon/NVIDIA/AMD/Intel/纯 CPU 全支持。💡 与 Strata 形成对照：一个主打"一键安装"，一个主打"显存分层调度"。显存不够跑 Qwen4-35B 时，这类引擎是首选。

5. **tt-a1i/archify**（712）：agent 技能，把想法/计划/代码库变成交互式图表或单页答案，10 种图表类型 + 架构诊断 + 故事视频 + PR 讲解，支持 Claude Code/Codex/Cursor。💡 对我们做圆桌纪要和方案文档很有用：让 Coder 装这个技能，方案自动出架构图。

6. **BitterSecurity/Decepticon**（684）：红队自主渗透 agent。💡 双刃剑：可以拿来测自己 agent 基础设施的抗投毒能力（呼应 2.3 的安全论文）。

7. **ChromeDevTools/chrome-devtools-mcp**（432）：官方 MCP，把 Chrome DevTools 开放给编码 agent——性能分析、网络抓包、DOM 检查都能被 agent 直接调用。💡 前端 agent 的标配，装进 agent 的 MCP 列表。

8. **jackwener/OpenCLI**（124）：把任意网站变成 CLI，让 AI agent 复用你已登录的浏览器会话。💡 思路：用 CDP 桥接"人类已登录状态"给 agent 用，比重新做认证优雅得多——但要清楚这等于把你的登录态交给了 agent，权限边界要想清楚。

**趋势模型生态（HF Trending Models 速读）**：
- **Qwen4-35B-A3B 全家桶**占据趋势榜前 5 中的 3 席（含 uncensored/abliterated 社区变体）——发布 24 小时社区量化生态即成型；
- **thinkingmachines/Inkling-2-Mini**（26B 多模态，368k 下载）：Thinking Machines 的开源线继续扩张；
- **openbmb/MiniCPM5-15B-A2.5B**：端侧 MoE 路线，激活 2.5B；
- **google/cellgemma-e4b / medgemma-2 系列**：Gemini 开源生态向科学/医学垂直延伸；
- **mistralai/Mistral-Multimodal-Embed-1B**：1B 多模态嵌入模型，RAG 管线可用；
- **CohereLabs/cohere-transcribe-2.0**：2B ASR，会议转写场景；
- **PaddlePaddle/PaddleOCR-VL-1.8**：OCR 视觉语言模型，中文文档解析首选之一。

---

## 四、AI 工具与技巧

### 4.1 网页抓取 API 选型：Firecrawl vs Jina vs Apify vs Crawl4AI

**来源**：Essa Mamdani 博客 12 月 6 日（本周最新一篇）。对比维度：JS 渲染能力、干净 Markdown 的 token 成本、反爬成功率、每千页成本。

**要点**：
- **Firecrawl**：综合最强（JS 渲染 + 干净 Markdown），价格偏高，适合重度 agent 抓取；
- **Jina Reader**：`r.jina.ai` 前缀即用，免费额度友好，适合轻量"给我干净 Markdown"场景；
- **Apify**：Actor 生态（大量现成爬虫），适合结构化采集任务；
- **Crawl4AI**：自托管开源，无按页计费，数据不出内网——**隐私敏感场景的默认选择**。

💡 **对你的价值**：我们的情报抓取任务（如本期 digest）目前用 web_fetch，遇到 JS 重页面会失败。升级路径：默认 web_fetch → 失败转 Crawl4AI（自托管）→ 再失败转 Jina。三条链路成本可控。

### 4.2 AI 网关选型：OpenRouter vs LiteLLM vs Portkey

**来源**：Essa Mamdani 12 月 4 日。对比：多 provider 故障切换、BYOK 费用、用量可视化、自托管工作量。

**结论速读**：要"多模型路由 + 省钱"选 OpenRouter（托管，省事）；要"自托管 + 企业级故障切换 + 成本看板"选 LiteLLM；要"团队级用量治理/评测集成"选 Portkey。

💡 **对你的价值**：我们的多 agent 系统如果模型供应商出故障（本周 Anthropic 系就出现过 529 类事件），LiteLLM 作为本地网关 + 故障切换是最稳的架构。可以列入下季度基础设施改造清单。

### 4.3 持久化 AI 工作流：Trigger.dev vs Inngest vs Temporal

**来源**：Essa Mamdani 12 月 2 日。核心问题：agent 工作流跑到一半崩溃后怎么办——checkpoint 重放、浪费的 token、调试体验。

**要点**：Temporal 功能最全但学习曲线最陡，适合已有分布式系统团队；Inngest 的函数式模型 + 免费层最适合 agent 起步；Trigger.dev 对 TS 生态最顺滑，"本地调试 = 生产行为"是亮点。三者都在补齐"agent 长任务的幂等执行 + token 成本归因"。

💡 **对你的价值**：我们的每日 digest 这种"多步骤、跨工具、会失败重试"的任务，本质就是 durable workflow。若当前 cron + 模型执行不稳，迁到 Inngest 是性价比最低的改造路径。

### 4.4 MCP C# SDK v2.0：多轮工具调用的标准化

**来源**：Essa Mamdani 12 月 1 日。要点：无状态 HTTP 传输、多轮往返请求、标准化 header——MCP 生态从"Python 独大"走向多语言一等公民，agent 工具链（.NET 栈）补上了。

### 4.5 安全事实核查：AI 有没有打穿 RSA/HTTPS？

**来源**：Essa Mamdani 12 月 4 日。结论：**没有公开证据表明 AI 破解了 RSA-2048**；NSA/CISA/OpenAI/Cloudflare 各自的通报指向的是"后量子 TLS 迁移时间表"，不是"今天就被破了"。网站管理员该做的：跟进 PQC 算法支持、优先 TLS 1.3 双栈部署。

💡 **对你的价值**：本周"AI 破 RSA"的恐慌是典型噪音。转发时带上这篇事实核查，避免团队被营销号带节奏。

### 4.6 FAZM 方法论速记（本周可读长文）

- 《AI Agent Post-Deployment Monitoring》：agent 上线后监控什么——失败模式分布、工具调用退化、成本漂移；
- 《AI Coding Spec Docs》：用规格文档做质量护栏，逃开"vibe coding 陷阱"——与我们 AGENTS.md 的"先设计后执行"同构；
- 《AI Shipping Speed and the Bottleneck Shift》：瓶颈从"写代码"转移到"决定造什么"——对 CTO 的提醒：你的时间应花在需求判断而非实现上。

---

## 五、值得深读的研究（研究方法 + 核心发现 + 启发）

### 5.1 Distillation Without Completion（DWC）：蒸馏不需要等生成完

**论文**：2612.07748，代码 github.com/dwe-lab/DWC。

- **研究方法**：标准 on-policy distillation（OPD）有两个隐性约束——每个 token 算全词表 KL + 等 rollout 跑完才更新。DWC 解除两者：(a) 只在学生采样的小候选集上算受限前向 KL，省掉师生双方的稠密输出投影；(b) 固定长度窗口提前提交更新、随机边界截断长尾、重算前缀复用做额外监督、滞后同步避免跨版本 KV cache 重建。
- **核心发现**：单张 H100 上，监督 token 吞吐比 Full OPD 高 29.1%（3634 vs 2814 obs/GPU-s）；数学推理蒸馏 1.61× 加速（3.32h vs 5.36h），且六个基准宏平均准确率还从 53.41% 升到 55.02%。
- **启发**："等完成"是 RL/蒸馏系统里被默认但从未被证明必要的假设。做 agent 训练基础设施时，凡是"episode 边界 = 更新边界"的地方都可以用窗口化更新换吞吐。

### 5.2 The Style of Thinking：推理轨迹的语言指纹

**论文**：2612.07718（EACL 2027 Findings），同时登上 HF 日榜。

- **研究方法**：对 LLM 的推理过程（reasoning traces）做文体计量学分析——不同模型/不同任务下推理文本的词汇、句法指纹是否稳定、可否用于"归因"（判断哪条链来自哪个模型）或"检测"（异常推理检测）。
- **核心发现**：推理轨迹携带稳定的语言学指纹，可作为元信号使用。
- **启发**：多 agent 系统里，"推理链的文风"是一个几乎免费的监控信号——agent 输出风格漂移可能是模型降级、上下文污染或注入攻击的前兆。可低成本集成进巡检。

### 5.3 Unifying Reasoning and Planning through Energy Minimization

**论文**：2612.07853，NeurIPS 2026 接收，项目页 energy-based-model.github.io/ems。

- **研究方法**：用能量最小化框架把"推理"（链式思考）和"规划"（搜索）统一为同一动力学过程——推理是能量的局部下降，规划是引入全局搜索项后的下降。
- **核心发现**：统一框架下两者可互相增强，给出比"先推理后规划"或"纯搜索"更省的计算分配。
- **启发**：这是"reasoning + planning 二选一"范式之争的第三条路。对我们做任务编排 agent：让 agent 在"想"和"试"之间按能量（预期收益/成本）自适应切换，而不是硬编码"思考 N 步再行动"。

### 5.4 值得关注的其余论文（各一句话 + 链接）

| 论文 | 亮点 | 链接 |
|---|---|---|
| When AI Agents Fall Short：非视觉交互的 Computer-Use agent 评测 | 视觉外（读屏、键盘）路径的 agent 能力边界测绘 | arxiv.org/abs/2612.07780 |
| RuleCast：把 LLM 对现实规则的自然语言判断翻译成时间序列基础模型 | LLM 当"规则翻译器"进时序预测的新范式 | arxiv.org/abs/2612.07602 |
| CausalNarrative：LLM 反事实推理基准（规则+叙事配对） | 因果/反事实评测新基准 | arxiv.org/abs/2612.07472 |
| Loop2Vec：深度循环 LLM 作为推理检索器 | 循环架构在 RAG 场景的新用法 | arxiv.org/abs/2612.07682 |
| Rethinking Agent Skill Orchestration：技能要不要先"编译"？ | 质疑当前 agent 技能加载/编排范式 | arxiv.org/abs/2612.07398 |
| WebRelay：先规划、可验证的长程浏览器 agent 任务合成 | 长程 web agent 训练数据合成 | HF /papers/2612.02298 |
| CodeV：用 agentic coding 驯服视频生成 | "代码作为动作"范式进入视频生成 | HF /papers/2612.07890 |
| ProgramGen：长程编码 agent 的可扩展环境构建 | 训练环境自动生成 | HF /papers/2612.03336 |
| Repo2Reproduce：技能+工具引导的 ML 研究复现 agent（AMD ROCm） | 复现研究 agent 在国产/替代硬件栈 | arxiv.org/abs/2612.07445 |

---

## 六、今日学习建议（具体可执行）

按"今天/本周/本月"三档给出，每条都有明确动作：

**今天（30-60 分钟）**：
1. **跑一次 Qwen4-35B-A3B**：`vllm serve Qwen/Qwen4-35B-A3B-FP8 --max-model-len 32768`（24G 显存起步），用它处理一份 10 万 token 以上的真实文档，记录首 token 延迟与准确率，与当前默认模型对比。这是本周最值得动手的一件事。
2. **读 ORGWorld 论文的第 1、4 节**（~20 分钟）：重点看 18 个模型的成本-通过率 Pareto 图，把它当作你下次选 agent 底座模型的 checklist。

**本周（每天 30 分钟）**：
3. **给团队引入"文件式工作记忆"**：从 2612.07885 的做法里抄——每个长任务 agent 必须在 `shared-context/agent-runs/` 落盘"已确认结论/已排除假设/可复用脚本"三个文件，跨上下文窗口读取。周一落地，周五复盘。
4. **试用 chrome-devtools-mcp**：给前端相关 agent 装上这个 MCP，用它完成一次"性能回归诊断"（加载瀑布 → 瓶颈定位 → 修复建议），记录 token 消耗。
5. **读完 DWC 论文方法节 + 克隆代码**：如果你有任何蒸馏/后训练计划，这个"窗口化更新"可以直接套进训练管线。

**本月（系统性）**：
6. **建一条"agent 安全基线"**：结合本周三篇安全论文（异步投毒/后门持久化/隐私-效用权衡），给多 agent 系统定 5 条硬规则：跨 agent 消息视为不可信输入、共享文件写入需 schema 校验、外部抓取内容进上下文前过清洗、敏感操作双人确认、每周做一次"假设某 agent 被投毒"的桌面推演。
7. **关注 Qwen4 开放系列全矩阵 + Qwen4-Max**：Apache-2.0 的 1M 上下文 MoE 一旦补齐，本地 agent 的成本结构会重排；月底前完成一次"本地 vs API"的全量成本重算。

---

## 附：信息源健康度

| 来源 | 状态 | 备注 |
|---|---|---|
| arXiv cs.AI/LG/CL | ✅ | 12 月 7 日批次：cs.AI 219 篇、cs.LG 236 篇、cs.CL 95 篇 |
| HuggingFace Papers/Models | ✅ | 12 月 7 日日榜 + 趋势模型榜 |
| GitHub Trending | ✅ | 当日 16 个仓库 |
| AIFOD Realtime | ✅ | 12 月 7 日 19 条关键词 + 头条流 |
| Essa Mamdani Blog | ✅ | 最新 12 月 6 日 |
| FAZM Blog | ✅ | 内容偏本地推理/macOS agent |
| devFlokers Blog | ⚠️ | 最新 AI 类内容停留在 10 月，本期引用少 |
| PaperDigest | ✅ | NeurIPS 2026（9100+ 篇）/ EMNLP 2026（2900+ 篇）digest 可用 |
| LLM Stats | ⚠️ | 新闻列表为 JS 渲染，web_fetch 只拿到导航；模型页可用（GPT-5.1、Claude Opus 4.5、Gemini 3 Pro 等条目在线） |

*生成时间：2026-12-08 08:00（北京时间）· 由 Zoe 每日情报任务自动生成*
