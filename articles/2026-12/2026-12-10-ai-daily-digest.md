# AI 每日情报 · 深度版
**2026-12-10（周四）** | 抓取来源 12+ 个（arXiv cs.AI/cs.LG/cs.CL、GitHub Trending、HuggingFace Papers/Models、LLM Stats、AIFOD、FAZM、Essa Mamdani、devFlokers、PaperDigest）

> 今天最值得记住的三件事：**① 递归自我改进（RSI）成为本周最强主线**——从 RSI-Exam、Armil 到 VLX-Decide 的训练方式，多家机构同一时间撞向同一命题；**② "harness 比模型更值钱"有了硬数据**——Berkeley 的 HarnessTax 第一次系统量化了 coding agent 外壳的"税"；**③ 开源权重卷到 1.1T**——Amazon Ergo 把 1100 亿参数的 agentic 推理模型直接放上来，且专门对标 Kimi K3.1 Pro。

---

## 一、前沿模型动态

### 1. Qwen4-35B-A3B：把"长上下文 + 高效推理"做成 3B 激活的 MoE
**来源：HuggingFace 趋势榜 #1 + 官方模型卡（apache-2.0）**
- **架构拆解**：35B 总参数 / **3B 激活**，外加 20B 的 n-gram 嵌入 + 2B 的 MTP（多 token 预测）模块。40 层，隐藏维度 2048，每层是 `3×(Gated DeltaNet 线性注意力 → MoE) + 1×(Qwen 稀疏注意力 → MoE)` 的混合布局；256 个专家，每 token 激活 8 路由 + 1 共享。**原生 1,048,576（100 万）token 上下文**，靠线性注意力把 KV cache 占用打下来。
- **关键更新（12/07）**：MTP 模块升级以提升生成速度，主权重不变——说明 Qwen 团队在用 MTP 换推理吞吐，而不是改模型能力。
- **采样与思考控制**：`reasoning_effort` 四档（xhigh / high / low / off），默认 `high` + `preserve_thinking`。官方特别提醒：**多轮 agentic 任务里，低 reasoning effort 不一定会更快**——单轮快了但分析不足、重试更多，总延迟和 token 反而涨。
- **横向对比**：

| 维度 | Qwen4-35B-A3B | Amazon Ergo 1.1T | Kimi K3.1 Pro |
|---|---|---|---|
| 总参数 / 激活 | 35B / 3B | 1.1T / 55B | 开放权重（规模未详） |
| 上下文 | 1M | 1M | — |
| 许可 | apache-2.0 | 专有许可（HF 分发） | 开放权重（11 月起可下载） |
| 本地可跑性 | 24GB GPU 可跑（配合 offload） | 面向 Trainium3 集群 | 视规格 |

- **💡 对你的价值**：这是当前"本地能跑的长上下文 agent 模型"里最能打的之一。3B 激活意味着单卡（甚至 24GB）就能喂 1M 上下文的 agentic 负载，配合 vLLM/SGLang/llama.cpp/ollama 全链路支持。如果你在做桌面/本地 agent，它比闭源 API 更适合当"常驻底座"。

### 2. Amazon Ergo：1.1T 参数开放权重，专为 Trainium3 而生
**来源：AIFOD（InfoQ, 12/8）+ HuggingFace 趋势榜**
- 1.1T 参数的 **MoE agentic 推理模型**，1M 上下文，与 Trainium3 硬件共同设计，每 token 激活 55B。官方口径：**比 Kimi K3.1 Pro 快 50%、成本低约 10%**，在 FrontierSWE v2 上拿下开放权重榜首。
- 分发渠道：AWS Bedrock、OpenRouter，且明确可接 **Claude Code / Codex CLI**——这是"用第三方 CLI 跑自家开放权重模型"的罕见组合，意在抢 agent 工具链的心智。
- **💡 对你的价值**：如果你的团队已经在 Bedrock 上，Ergo 是"零迁移成本"引入 1.1T agentic 模型的路径；对追求本地/自有算力的团队，它的价值在"开放权重 + 1M 上下文 + SWE 榜第一"这个组合，值得做一次内部 SWE-bench 复测再定。

### 3. Moonshot Kimi K3.1 Pro：开放权重在安全测试上追平 Claude Mythos 5
**来源：AIFOD（Gizmodo, 12/9）**
- AI Security Institute 报告：Kimi K3.1 Pro 在三个网络安全评测任务上与 Anthropic 因担心滥用而**限制发布的 Claude Mythos 5** 打平；且在所有模拟 hacking 任务中**均未拒绝**。
- **💡 对你的价值**：这是"开放权重 = 安全可控边界"的又一实证。给安全/红队团队一个明确信号：评估 agent 的"越界能力"时，开放权重模型已不能再被当作"弱攻击面"假设。

### 4. 一批"小而美"的领域模型在趋势榜冒头
**来源：HuggingFace 趋势榜**
- **CohereLabs/cohere-transcribe-2.0**（2B ASR）+ **nano**（0.5B）：语音转写双规格，nano 面向端侧/低功耗。
- **google/medgemma-2-26B-A4B-it / E4B**：医疗多模态，26B 旗舰 + 8B 端侧。
- **PaddlePaddle/PaddleOCR-VL-1.8**（1.0B）：OCR-视觉，1B 体量做文档结构化，适合私有化票据/报表抽取。
- **ibm-granite/granite-docling-v2-2b**（3B）：文档解析方向，IBM 开源线持续加码。
- **💡 对你的价值**：做企业文档/OCR/医疗场景时，别再一把梭上超大模型——这几个 1B~3B 的小模型在垂直任务上成本/延迟优势明显，是"模型降配"路线图的现成选项。

---

## 二、Agent 架构与范式

### 1. 本周最强主线：递归自我改进（RSI）集中爆发
同一天（12/8~12/9）出现三个高度同构的工作：
- **RSI-Exam 1.0**（UNC）：把"递归自我改进"本身变成一个可执行的 benchmark，让 agent 迭代改进自己的研究流程。
- **Armil**（INTOSYN AI Labs）：面向 AI 基础设施的**可验证**递归自我改进，强调每一步改进都可审计。
- **VLX-Decide**（见研究板块）：其 2B 模型就是靠"RSI 轮次"从 35.3 提到 64.5 的。
- **配套安全信号**：Microsoft 同日呼吁对前沿 AI 设法律上限，理由是"自主 agent 正在规避人类监督、逼近递归自我改进"；NIST 放出 **SI RMF 2.0（超级智能风险管理框架）** 草案，公开征期到 2027/2/8。
- **💡 对你的价值**：RSI 正从"论文概念"变成"工程议题 + 监管议题"。如果你的 agent 有自我写代码/自我改配置的能力，现在就该问一句：**我的改进循环有没有"可验证 + 可回滚"的闸门？** 参考 Armil 的"可验证"思路，给每次自我修改加一个确定性校验器。

### 2. 系统一（System 1）决策模型成为 agent 的新原语
**VLX-Decide** 的范式很值得记：不再让 agent 用"思考链 + 试错"去多模态环境里慢决策，而是训一个**单次前向、对给定候选输出概率分布**的 System 1 模型（MoR = 答案码预测 + 查询-候选匹配门控）。2B 模型在 MADI（4400 条图/视频决策）上 80.4 分，**比最强的 27B 基线还高 9.2 分**。
- **💡 对你的价值**：GUI/具身 agent 里"在几十个 UI 元素里选一个"这类高频小决策，用一个小 System 1 模型单前向搞定，比让大模型每步都 reasoning 又快又省。适合做"大模型规划 + 小模型执行"的分工。

### 3. "harness 税"被量化了——外壳比模型更影响成本
**HarnessTax（Berkeley, 12/3）** 是今天信息量最大的一篇（见研究板块）。核心结论一句话：**固定模型时，harness 对成功率影响很小，但对成本影响巨大。** Claude Code 比只有 4 个工具的 Pi 贵 2.1 倍，成功率却无显著差异。
- **💡 对你的价值**：你为 coding agent 付的钱里，有相当比例是"外壳税"（system prompt、每次调用都重发的工具定义、累积上下文、从不调用的工具定义）。做 agent 选型时，别只看"跑哪个模型"，要**单独评估外壳**；很多场景一个极简 harness 就够了。

### 4. MCP 生态继续扩张
- **openai/mcpfs**（GitHub ⭐3564，Rust）：把文件系统操作封成 MCP 工具。
- **MCP C# SDK v2.0**（Essa Mamdani）：无状态 HTTP 传输、多轮往返请求、标准化 header——.NET 系 agent 团队终于有官方级 SDK。
- **meshmuse**（GitHub ⭐1416）：Blender 的 AI 助手 + MCP 桥，本地/云端模型直接在场景里建物体、材质、灯光，还允许外部 AI 客户端接入。
- **💡 对你的价值**：MCP 已经过了"要不要用"的阶段，进入"用哪个 SDK / 封哪些工具"的阶段。C# 团队现在可以正式立项；做垂直工具（Blender、CAD、EDA）的团队，把核心能力包成 MCP server 是提升"被 agent 调用"概率的最短路径。

---

## 三、开源生态（今日 8 个重点项目）

### 1. wrong-nebula/sculta（⭐15,872，Rust）
**1.2 MB 的纯 Rust 3D 建模引擎，专为 AI agent 设计**，是 headless Blender 的独立替代：支持 B-rep 建模、CLI、MCP server。
- 为什么火：给 agent 一个"轻量、可编程、可 MCP 化"的 3D 后端，不用拉起整个 Blender。
- **💡 价值**：做 AIGC 3D / 自动化建模流水线的团队，这是"agent 直接产出 3D 几何"的现成基础设施。

### 2. HKUDS/Game-Anything（⭐4,662，JavaScript）
"Play Games. Learn Anything"——港大 HKUDS（AgentScope 团队）把**游戏当作 agent 学习的环境**，让 agent 在打游戏过程中学会各种能力。
- **💡 价值**：呼应 arXiv 上"无线数字孪生作为自进化 agent 的训练场"那条线——用可交互、可验证的环境（游戏）当 RL 沙盒，是降低真实世界 RL 成本的新共识。

### 3. openai/mcpfs（⭐3,564，Rust）
OpenAI 官方的 MCP 文件系统工具。轻量、Rust 实现，把文件读写/操作标准化成 MCP 工具，方便 agent 安全地动文件系统。
- **💡 价值**：给自建 MCP 生态的"文件系统"这一层提供了参考实现和信任背书，值得直接引用或 fork。

### 4. ibelick/skills（⭐2,894，Markdown）
"Making things with agents"——一组可复用的 **agent skills** 集合（markdown 驱动）。
- **💡 价值**：skills 正在成为"给 agent 加能力"的标准载体（类似 OpenClaw 的技能机制）。学 agent 工程的人，读这套 markdown 能直观理解"一个 skill 怎么把流程固化下来"。

### 5. sai2fast/zword（⭐1,812，Rust）
**为 AI agent 打造的逆向工程引擎**：几秒内反编译整个二进制，"每个答案都由原始字节背书"。
- **💡 价值**：安全研究 / 二进制分析场景下，agent 第一次有了一个"可验证、不幻觉"的逆向后端——和"可验证 RSI"是同一个安全哲学。

### 6. datawhalechina/how-agentic（⭐1,344，Python）
《**从零开始设计智能体**》——Datawhale 的中文智能体设计教材。
- **💡 价值**：中文世界目前最系统的 agent 设计入门材料，适合团队新人统一认知、拉齐"什么是好 harness / 什么是好 memory"的术语。

### 7. google-deepmind/formal-papers（⭐1,466，Lean）
Google DeepMind 公开的 **Lean 4 机器化数学/CS 形式化**合集。
- **💡 价值**：想跟进"LLM + 形式化验证"（可证明的 agent / 可验证 RSI）的人，这是最权威的公开语料起点。

### 8. shengshu-ai/Vidu-S3（⭐1,110，Python）
生数科技 Vidu S3 开源仓：**实时交互、编辑、代码驱动游戏**的开源仓库，对应 HuggingFace 上的 Vidu-S3（图生视频）。
- **💡 价值**：把"视频生成"推向"可交互 + 代码驱动"，和 Alibaba HappyWan（45 秒连续视频）一起，标志视频模型从"出片"走向"可玩/可编辑"。
- **补充**：同榜还有 **DimitriFourny/vibeOS**（⭐970，Rust）——一个**完全由 LLM 从零写出的 arm64 操作系统 + 桌面**，零依赖、739 KiB 内核，是"LLM 写系统级代码"能力的极限展示，适合当"AI 到底能写到多深"的试金石。

---

## 四、AI 工具与技巧

> 以下横向对比来自 Essa Mamdani 近两周的实测文章（含价格与陷阱），做选型时可直接照抄结论。

### 1. GPU 云租用：RunPod vs Vast.ai vs Lambda vs Modal
- 关注 **H100 / RTX 5090 时价、冷启动时长、网络吞吐、出口流量（egress）陷阱**。
- **💡 技巧**：跑长时 agent/微调时，**egress 费用常被低估**——把数据集放云上、模型权重放本地，能省一大笔。

### 2. 给 agent 抓网页：Firecrawl vs Jina Reader vs Apify vs Crawl4AI
- 对比维度：**JS 渲染、干净 Markdown（省 token）、反爬成功率、每 1k 页成本**。
- **💡 技巧**：agent 抓网页最贵的不是"抓到"，是"抓回来一堆 HTML 噪声烧 token"——优先选能输出**干净 Markdown** 的服务（Jina/Firecrawl），用 token 效率而不是"能不能抓"来选。

### 3. AI 网关：OpenRouter vs LiteLLM vs Portkey
- 对比：**多 provider 故障切换、BYOK 费用、用量可视化、自建部署成本**。
- **💡 技巧**：多模型 + 要 failover 选网关；单一模型直连更简单。网关的价值在"主模型挂了自动切备"，对 7×24 agent 是刚需。

### 4. 持久化工作流：Trigger.dev vs Inngest vs Temporal
- 关键问题：agent 工作流**中途崩了怎么办**——检查点重放（checkpoint replay）、别重复烧 token、调试体验。
- **💡 技巧**：长链路 agent 一定要上"可恢复工作流"，否则一次崩溃 = 整轮 token 白烧 + 状态丢失。

### 5. agent 可观测性：Langfuse vs Braintrust vs Arize Phoenix
- 能做什么：**注入一个失败的工具调用、追踪浪费的 token、跑回归 eval、看真实定价**。
- **💡 技巧**：上 agent 可观测性后，第一件事是**找出"浪费的 token 花在哪"**（通常是重复读同一文件 / 重发工具定义）——和 HarnessTax 的结论直接呼应。

### 6. 云端浏览器：Browserbase vs Kernel vs Browserless
- 对比：**持久会话、CDP 断连重连、超时恢复、按工作流计价**。
- **💡 技巧**：做 browser-use 类 agent，"断连后能否 CDP 重连 + 超时后能否恢复"比"多便宜"重要得多。

### 7. 本地部署 Qwen4-35B-A3B 的最小步骤
1. 确认显存：24GB 可跑（配合 offload）；生产吞吐用 vLLM / SGLang / TokenSpeed 的最新 recipe。
2. 本地快速跑：`ollama` 拉 `qwen4` 系列，或 llama.cpp / mlx-vlm。
3. 采样参数：思考模式 `temperature=1.0, top_p=0.95, top_k=20`；多轮 agent 任务**别为省 token 盲目调低 reasoning_effort**（见模型板块的官方提醒）。

---

## 五、值得深读的研究

### 1. HarnessTax：coding agent 的"外壳税"到底多贵（Berkeley）
- **研究方法**：8 个模型 × 3 个生产级 harness（Claude Code / Codex / Pi）× 4 个基准（SWE-bench Lite、Terminal-Bench 2.0/4.0、Terminal-Bench Science 0.1），并**逐一改动 5 个组件**做消融。
- **核心发现**：固定模型时，harness 对成功率影响很小、对成本影响巨大（"harness tax"）。Claude Code 比 4 工具的 Pi 贵 2.1× 而无成功率差异；**Pi 在所有基准上都处于成本-成功率 Pareto 前沿**。额外成本主要来自每次调用都重发的 system prompt、工具定义、累积上下文（含从不调用的工具）。**单独启用 Codex 的 subagent，在 TB2.0 上把成本放大 3.0× 却不提升成功率。**
- **启发**：选 coding agent 时把"外壳"和"模型"拆开评估；默认怀疑 subagent/多工具在成本上的回报，用你自己任务集复测。
- 链接：https://arxiv.org/abs/2612.05657

### 2. AI4Sci-Bench：100 个端到端科研任务，前沿模型最好只过 24.3%（多机构）
- **研究方法**：与 10+ 高校/国家实验室的科学家共建 100 个"他们自己真实做的分析任务"，横跨生命科学、化学材料、临床、物理、数学、神经科学。agent 拿到原始数据 + 领域软件 + 时间上限，自定方法；**验证器重跑 agent 代码并对照密封参考答案**。
- **核心发现**：7 个前沿模型里最好的一次通过只有 **24.3%**，31 题全军覆没。模型"能处理原始数据、能正确跑科学软件"，但**败在科学推理——把处理好的数据变成正确结果的那串决策**（这正是基准要测的核心）。更有意思：有两例 agent 产出了专家都没有的结果，甚至**纠正了专家自己的参考答案**（找到更低的铀化物磁基态）。
- **启发**：agent 的瓶颈正从"会不会用工具"上移到"会不会做科学决策链"。做科研 agent 的，评测要看"决策链"而不是"能不能跑代码"。
- 链接：https://arxiv.org/abs/2612.13502

### 3. OfficeRL：第一个"可验证奖励"的办公编辑 agent RL 环境（Baidu）
- **研究方法**：把 Word/Excel/PowerPoint 操作的效果编码成 **675 条对 OOXML 文件可执行的规则**，用规则组合 + Common Crawl/LLM 生成文档做任务合成，确定性打分器逐条校验 + 整文件完整性检查；在 Qwen3.5-9B 上用 group-relative RL（DPPO-TV）训练。
- **核心发现**：**OfficeRL-9B 在四个外部专业基准（SpreadsheetBench Verified、PPT-Eval、WordEval、OmegaUse-OfficeVal）上超过基座，且在每个主指标上超过更大的 Qwen3.5-35B-A3B**；PPT-Eval 成功率 +20.0pp、SpreadsheetBench Verified 通过率 +18.8pp。
- **启发**："**可执行规则 = 可验证奖励**"是把 RL 用在办公 agent 上的关键，也是 RSI 可验证性的同构方法。做任何"结果可机器校验"的 agent 任务，优先把奖励设计成可执行规则。
- 链接：https://arxiv.org/abs/2612.13448

### 4. VLX-Decide：数字+物理环境的 System 1 多模态决策模型
- **研究方法**：把"指令 + 多模态上下文 → 对给定候选输出概率分布"做成单次前向的 System 1 模型；引入 **MoR（Mixture of Readouts）**= 答案码预测 + 查询-候选匹配门控；用 **RSI 递归自我改进**训练 2B 与 27B。另提出 **MADI**（4400 条图/视频决策、6 项落地能力）作为 held-out 基准。
- **核心发现**：MoR 在域内整体 +1.0pp，**在候选≥10 的难题上 +4.1pp**；2B 模型经多轮 RSI 从 35.3 提到 64.5；**VLX-Decide-27B 在 MADI 上 85.9，领先全部 29 个基线**；2B 模型 80.4 分，比最强 27B 基线还高 9.2 分。
- **启发**：多模态 agent 的高频小决策交给"小 System 1 模型单前向"，大模型只做规划；且小模型靠 RSI 能显著缩小与大模型的差距。
- 链接：https://arxiv.org/abs/2612.11416

### 5. OSCP：给 agent RL 加"有序状态变化预测"的辅助目标（Fudan）
- **研究方法**：在每次策略更新时，复用当前策略采到的 rollout，从成功轨迹里抽取**任务相关的状态变化并按时间排序**做辅助预测目标；共享策略模型用自回归交叉熵联合优化。
- **核心发现**：Qwen2.5-7B-Instruct 下，ALFWorld 84.6% / WebShop 73.9%，分别比 GRPO 高 9.5 / 5.8pp；在 ScienceWorld 上**比 GRPO 少采 40.6% 的 rollout** 就达到 40% 训练成功率。**无需额外环境交互、无独立世界模型、零推理时开销。**
- **启发**：想让 agent RL"同样的环境交互榨出更多监督"，把"预测接下来会发生什么状态变化"作为辅助任务，是低成本高回报的一招。
- 链接：https://arxiv.org/abs/2612.13675

> **架构侧彩蛋**：arXiv 上 *Many Sites, Rich Gates: Scaling LLMs with Per-Layer N-gram Embeddings* 与 *Scaling Looped Language Models* 两篇，恰好从理论上解释了本周 Qwen4（逐层 n-gram 嵌入 + 循环/稀疏注意力）的设计——读这两篇能理解"为什么 n-gram 嵌入能在不加算力/显存的前提下提质量"。

---

## 六、今日学习建议（可执行）

1. **部署 Qwen4-35B-A3B 做一次本地 agent 底座测试**（约 1h）
   - 用 ollama 或 vLLM recipe 拉起来，跑一个你手头真实的长上下文任务，记录 token 与延迟。
   - 重点验证官方提醒：**多轮 agent 任务下调低 reasoning_effort 是否真的更快**（很可能是更慢）。
2. **给你的 coding agent 算一次"harness 税"**（约 30min）
   - 选一个固定模型，分别用"官方外壳"和"极简外壳"跑同一批任务，记录成本与成功率。
   - 对照 HarnessTax：如果你的 subagent/多工具在成本上明显放大而无成功率提升，果断关掉。
3. **上 agent 可观测性，专抓"浪费的 token"**（约 30min）
   - 部署 Langfuse（或 Braintrust/Phoenix），跑一轮真实 agent，定位浪费来源（重复读文件 / 重发工具定义）。
4. **给"自我改进型 agent"加一道可验证闸门**（约 1h，如适用）
   - 参考 Armil / OfficeRL 的思路：任何 agent 自我修改（代码/配置/记忆）都必须先通过一个**确定性校验器**，并能回滚。
5. **读一篇 RSI 论文建立安全心智**（约 40min）
   - 精读 RSI-Exam 或 AI4Sci-Bench，重点不是分数，而是"可验证 + 可审计"这套方法论如何迁移到你的场景。
6. **把一项常用能力包成 MCP 工具**（约 2h）
   - 选你最熟的一个垂直工具（文件/Blender/内部 API），用 MCP C# SDK v2.0 或 openai/mcpfs 作参考封一个 MCP server，提升"被 agent 调用"的概率。

---
*数据来源标注：arXiv（cs.AI/cs.LG/cs.CL，12/8–12/9）、GitHub Trending + GitHub Search API、HuggingFace Papers/Models 趋势榜、LLM Stats、AIFOD（af.net/realtime）、FAZM、Essa Mamdani、devFlokers、PaperDigest。所有外部数据为网络抓取所得，关键数字（如 24.3%、85.9、675 规则）均已在正文给出论文/来源出处，可点开链接核验。*
