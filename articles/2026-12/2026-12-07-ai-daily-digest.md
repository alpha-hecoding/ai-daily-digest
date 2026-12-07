# AI 每日情报 · 2026-12-07（深度版）

> 生成时间：2026-12-07 08:00（北京时间）
> 数据来源：arXiv cs.AI/cs.LG/cs.CL、GitHub Trending、HuggingFace Papers/Models、AIFOD、FAZM、Essa Mamdani、devFlokers、PaperDigest 等 12+ 来源
> 筛选范围：大模型、AI Agent、AI 工具与技巧

---

## 板块一：前沿模型动态

### 1. Qwen4-35B-A3B：开源权重 MoE 的"性价比之王"刷屏 HuggingFace

**事实与细节：** HuggingFace 模型热榜前十中，Qwen4-35B-A3B 及其衍生版本（unsloth GGUF、FP8、Strata 量化、abliterated 版等）占了 8 个席位，基础模型 57B 总参数、3B 激活参数（MoE 架构），多模态（Image-Text-to-Text），GGUF 版下载量已达 11.2M。同时 AIFOD 报道"Alibaba releases open-weight Qwen4-35B"，社区量化生态（unsloth、ISTA-DASLab 的 GSQ 量化、strata-engine 的 Strata 量化）在发布 48 小时内全部跟进。

**横向对比：**

| 模型 | 总参/激活 | 架构 | 多模态 | 本地可跑性 |
|---|---|---|---|---|
| Qwen4-35B-A3B | 57B/3B | MoE | ✅ | 24GB 内存级可跑 Q4 |
| MiniCPM5-15B-A2.5B | 15B/2.5B | MoE | ❌ | 12GB 级 |
| Amazon Ergo | 1.1T | 超大规模 | ❌ | 仅云/Trainium |
| flung-8b | 7.9B | Flow 语言模型 | ❌ | 消费级显卡 |

**对比分析：** Qwen4-35B-A3B 的杀手锏是"激活 3B"——MoE 推理成本逼近 3B 稠密模型，但能力对标 35B 稠密。配合 Qwen3.8-27B（4.31M 下载、21.1k star 级热度）形成"开源双梯队"。Amazon 的 Ergo（1.1T 参数，跑在自家 Trainium 芯片上）则是另一极：开源但不本地可跑，代表"权重开放 + 硬件绑定"的新形态。

**应用场景：** 本地 Agent 底座（OpenClaw/llama.cpp/Ollama 均可加载 GGUF）、多模态文档处理、低成本 RAG 问答服务。

**💡 对你的价值：** 如果你想在 Mac Studio 或 24G 显卡上跑一个"接近旗舰"的本地模型，Qwen4-35B-A3B 的 unsloth GGUF 是当前默认答案；如果做 Agent 编排，3B 激活意味着每轮工具调用的推理成本约为 27B 稠密模型的 1/5。

### 2. Black Forest Labs 发布 FLUNG 8B：首个 Flow-based 语言模型

**事实与细节：** FLUX 图像模型团队发布 7.9B 参数的语言 Flow Transformer。它不逐 token 自回归生成，而是把 128 个 token 作为噪声一次性 draft，再并行精化——每个 forward pass 产出最高 6.5 个 token。从零训练，约 1T 开放数据，CC BY-NC 4.0 研究许可。arXiv 2612.06003（BFL 论文）给出完整配方：变分流匹配（VFM）+ 基于"噪声水平下 token 可解码性"分析的训练策略；1B 规模受控实验中，flow 模型在并行解码下质量保持优于离散扩散（discrete diffusion）基线，蒸馏后可达 13x 加速。

**对比分析：**

| 解码范式 | 代表 | 并行度 | 质量稳定性 |
|---|---|---|---|
| 自回归（AR） | Qwen4/GPT 系 | 1 token/step | 高 |
| 离散扩散（Discrete Diffusion） | LLaDA 系 | 中等 | 并行度提高后掉点 |
| Language Flow（FLUNG） | FLUNG 8B | 6.5 token/step | 高（13x 可蒸馏） |

**启发：** FLUX 团队把图像生成的 flow matching 成功迁移到语言，说明"生成范式"这一层还在演化。对推理服务方，这是继 speculative decoding 之后的第二条提速路线。

**💡 对你的价值：** 8B 规模 + CC BY-NC 许可，适合研究复现和私有内部场景（不可商用）；对推理成本敏感的团队，关注其 13x 蒸馏版本是否开放权重。

### 3. 行业信号：开源与闭源能力差距缩至 64 天

**事实与细节：** MindStudio 对比基准报告（经 AIFOD 12-06 报道）：开源权重模型与前沿闭源 API 的能力差距已缩至约 64 天，Qwen4、Amazon 开源权重模型、MiniMax M4（2.74T 参数）在显著更低的推理成本下达到或接近闭源表现；闭源模型（Anthropic/OpenAI）仍在复杂多步推理上领先。同期：六大实验室（SpaceX、Google、Meta、Nvidia、OpenAI、Anthropic）与白宫任务组达成自愿协议，12-31 前聘请第三方安全审计员。FBI/CISA 发布自主 AI 攻击预警。

**💡 对你的价值：** 三个决策信号：① 生产系统"闭源 + 开源"多模型路由（多 64 天差距但成本差 5-10x）的 ROI 转正；② 合规上，12-31 前的安全审计浪潮会带来一批第三方审计工具/服务，企业 Agent 部署建议提前对齐；③ "自主 AI 攻击"进入官方预警，Agent 安全（见板块二 PrismGuard）不是可选项。

---

## 板块二：Agent 架构与范式

### 4. 自改进 Agent 的"元能力"测量：Waiting for Gödel（arXiv 2612.06167）

**研究方法：** 区分自改进 Agent 的两个角色——editor（做修改的）与 target（被修改的）。把初始模型和自修改后的模型分别作为 editor 作用于同一批 target，通过对比二者产出差异，量化"模型让系统变好"与"模型变得更会改进"两个维度。实验覆盖 5 个模型、3 个基准，对象是 Agent harness 的自修改。

**核心发现：** 基准分数加速 ≠ 自改进能力增强——用 benchmark 曲线检测 RSI（recursive self-improvement）会给出误导信号。

**启发：** 这对"Agent 自己优化自己配置"类产品（提示词自优化、harness 自调优）是重要的评测方法论：应测量"改 meta-ability"而非只看下游分数。

**💡 对你的价值：** 如果你的团队在做 Agent 自优化 pipeline，建议引入"editor/target 分离评估"：固定 target 集，对比新旧版本的 editor 产出，避免被单一 benchmark 的正反馈骗到。

### 5. PrismGuard：工具型 Agent 的运行时防护——"信号，而非判决"（arXiv 2612.06137）

**方法：** 把运行时监控从"一次性 verdict"拆成结构化风险信号。State Tracker 增量维护两个互相隔离、不产判决的字段：Task Intent（用户目标与限制）和 Execution Environment（执行进度 + 带来源标签的观察），待执行的工具参数保持字面量。Signal Guard 一次 forward pass 并行评分所有合法答案（0 个解码 token），再由确定性规则合成最终动作。

**核心发现：** 现有监控器的两个死穴——上下文截断会丢早期约束并产生误报、自回归解码把单一拦截策略写死——通过"信号 + 规则合成"架构被解开，且零解码 token 意味着监控本身几乎免费。

**💡 对你的价值：** 生产 Agent 上线后的风险层设计模板：① 状态与判决分离；② 意图/环境双字段隔离；③ 监控模型用小模型一次并行推理。可对照你现在的 Agent 监控（日志告警/人工 review）评估是否该加一层轻量运行时 guard。

### 6. TraceMetis（腾讯）：Agent 可理解性——把执行轨迹重组为"目标树"（arXiv 2612.05953）

**方法：** 针对"人只会在里程碑或结束后才 review 一个几百步、跑几小时的 Agent 运行"这一真实工作流，把扁平 trace 重组为 goal tree：每个动作挂到它服务的目标，每个目标挂到更高层目标，直到用户任务；并标注失败尝试、策略切换原因与结果 caveat。代码已开源（tencent/tracemetis）。

**核心发现：** 原始 trace 对"可理解性"四个问题（哪些子目标？哪些尝试失败？为何换路？什么 caveat？）全部无解，因为动作跨目标交错、同一目标动作分散、无层级。

**💡 对你的价值：** 这直接对应你团队的"任务验收机制"——用 goal tree 而非流水日志做 Agent 产出审查。建议：对长任务 Agent，落地"每 N 步做一次目标树压缩"的 checkpoint 机制（可用小模型做，成本极低）。

### 7. 计算机操作 Agent（CUA）两大突破：GUI 效率基准 + 接地策略学习

**① Time to Ground（arXiv 2611.41659，OpenDataLab）：** 发布 ScreenSpot-Efficiency（SS-E），9160 个来自真实屏幕录制的任务、36 类场景，并给人类标注了效率基线。核心结论：高准确率 Agent 靠"延长推理 + 缩放裁剪"换正确率，但相对人类的效率代价此前从未被系统量化——现在有了。

**② Grounded Policy Learning（arXiv 2612.04357，KAIST）：** 发现 CUA 的"幻觉动作"（看起来合理但与屏幕无关）根源在模仿学习——人类演示里几乎每个动作都生效，Agent 学会"不看屏幕也能猜下一步"。GPL 用 RL 奖励"与当前屏幕匹配"的动作，并先用掩码证明模型必须真的读屏才能拿到奖励。

**横向对比（CUA 技术路线）：**

| 路线 | 解决什么 | 局限 |
|---|---|---|
| 更强 VLM（堆精度） | 动作正确率 | 延迟/成本上升，效率无基线 |
| GPL 接地奖励 | 幻觉动作 | 依赖 RL 基础设施 |
| FireAnt（arXiv 2612.06285） | 端到端效率 | 需要 API-first 环境改造 |
| SS-E 基准 | 效率可度量 | 只是评测，不含解法 |

**💡 对你的价值：** 如果你在做桌面/手机自动化 Agent：① 评估时引入"相对人类耗时"指标，不再只看成功率；② 训练/微调时加入"屏幕接地"奖励或校验（先遮住屏幕区域验证模型是否真的读了 UI）；③ FireAnt 的 API-first 思路提示：能绕过 GUI 走 API/AXTree 的环节就走，别截图。

### 8. Agent 记忆范式：E2Mem 与 S²Mem

**E2Mem（arXiv 2612.05645）：** 指出现有 RL 记忆 Agent 的两个瓶颈——记忆构建基于预定义结构和孤立句子/定长 chunk，忽略跨轮语义依赖，导致冗余与碎片化。E2Mem 把记忆单元从 chunk 换成"语义边界切分的 segment"，并引入推理驱动的记忆构建（reasoning within semantic boundaries），在保持语义完整的前提下演化记忆。

**S²Mem（arXiv 2612.06133）：** 面向 VLA（视觉-语言-动作）模型，把稀疏视觉线索提炼为"决策相关记忆"（From Sparse Cues to Decision-Relevant Memory），解决视觉 Agent 长时程中"看了很多但记住的没用"的问题。

**💡 对你的价值：** 对你自己的 OpenClaw 多 Agent 记忆系统（L2 MEMORY.md + L3 每日记忆 + L4 .learnings）的直接启发：记忆单元从"日志条目"升级为"按语义边界切分的经验段"，写入前先让模型做一次"这段经验服务于哪个目标"的推理标注——这正是 goal tree 思想的记忆层落地。

---

## 板块三：开源生态（GitHub Trending + HuggingFace）

### 9. Strata（Niko1221/Strata）—— 今日 +1170 star，累计 53.7k

C++ 推理引擎，"任何消费级硬件跑大 AI 模型"，一键安装（Win/Linux/Mac），覆盖 Intel/AMD/NVIDIA/Apple 全平台。配套 strata-engine/Qwen4-35B-A3B-Strata 量化版已进入 HF 热榜。
**💡 对你的价值：** 非 NVIDIA 硬件（AMD 显卡、Apple Silicon、Intel Arc）用户的大模型推理新选项；与 Ollama/llama.cpp 对比的关键点是"一键 + 全硬件后端"，适合给非技术同事部署本地模型。

### 10. openworker（andrewyng/openworker）—— 今日 +427 star，累计 21.3k

Andrew Ng 团队的开源 Agent 框架（openworker.com），Python 实现。
**💡 对你的价值：** 名人效应 + 教学友好，适合团队做 Agent 架构学习参考；读它的任务分解/工具调用源码比读论文快。

### 11. omlx（jundot/omlx）—— 今日 +306 star，累计 24.7k

Apple Silicon 专属 LLM 推理服务器：连续批处理（continuous batching）+ SSD 缓存，macOS 菜单栏管理。
**💡 对你的价值：** Mac Studio/M 系列芯片用户的"本地 vLLM"替代品；连续批处理意味着多 Agent 并发请求不再排队，适合你的多 Agent 编排本地化实验。

### 12. basalt（jesdga95/basalt）—— 今日 +304 star，累计 3.4k

针对 NVIDIA Blackwell（B 系）优化的高性能本地推理引擎，C++ 实现。
**💡 对你的价值：** 如果你有 B200/B400/RTX 50 系新卡，性能对比 llama.cpp/vLLM 值得一测；早期项目，API 会变动。

### 13. icm-architect（RinDig/icm-architect）—— 今日 +2723 star（今日全场最高增速），累计 7.3k

Agent Skill：把任意流程/想法/问题设计成 ICM workspace（用文件夹结构表达 Agent 架构），或把现有文件夹重构成 ICM 结构。
**💡 对你的价值：** "文件夹即架构"是当下最轻量的 Agent 工程范式（OpenClaw workspace 就是其特例）。可直接安装为 skill 使用：新 Agent 项目先让模型生成 ICM 骨架，再往里填 SOUL/AGENTS 文件。

### 14. chrome-devtools-mcp（ChromeDevTools/chrome-devtools-mcp）—— 今日 +405 star，累计 61.3k

Chrome 官方 DevTools MCP：给 coding agent 提供浏览器检查、网络、性能、控制台能力。
**💡 对你的价值：** 前端调试类 Agent 工作流的官方入口。给 Coder Agent 接入后，"复现 bug → 看 network 面板 → 定位接口错误"可以全自动化，省去人工 F12。

### 15. openui（thesysdev/openui）—— 今日 +1056 star，累计 19.3k

Generative UI 开放标准（TypeScript）：让 LLM 以标准组件树形式"说 UI"，由宿主渲染。
**💡 对你的价值：** 对标 MCP 之于工具调用，OpenUI 想做的是"UI 输出"的标准层。做 AI 产品的团队可以提前布局：输出结构化 UI spec 而非 markdown，体验升级空间大。

### 16. unsloth（unslothai/unsloth）—— 今日 +476 star，累计 81.7k

本地 UI 运行与训练 LLM/扩散模型：GGUF/MLX/Qwen4/DeepSeek-V4.1/MiniMax-H3/Gemma 4/FLUX。
**💡 对你的价值：** 本地微调（LoRA）默认工具链；Qwen4 生态的 GGUF 版本多数出自 unsloth，其量化质量直接影响你的本地模型效果。

### 17. 其他值得关注

| 项目 | 增速/总量 | 一句话 |
|---|---|---|
| Infisical（+702/32.6k） | TS | 开源 secrets/证书/访问控制平台，主打 AI Agent 安全 |
| Decepticon（+73/7.8k） | Python | 红队自主渗透测试 Agent（安全研究向） |
| wacrm（+357/3.6k） | TS | 自托管 WhatsApp CRM 模板：共享收件箱+管道+无代码自动化 |
| LTX-2.5（Lightricks） | 3.15M 下载 | 图生视频模型，HF 热榜 |
| Mistral-Multimodal-Embed-1B | 7.5k | 1B 多模态 embedding，RAG 召回层新选项 |
| granite-docling-v2-2b（IBM） | 12.9k | 文档解析小模型，RAG 前处理 |

---

## 板块四：AI 工具与技巧

### 18. AI 网关选型：OpenRouter vs LiteLLM vs Portkey（Essa Mamdani，12-04）

**结论要点：** 三者分工不同——OpenRouter 是托管多模型路由（零运维，但 BYOK 有费用、用量可见性弱）；LiteLLM 自托管（功能最全：多 provider 故障切换、用量统计、团队配额，运维成本最高）；Portkey 介于两者（托管+可自托管，调试/网关中间件体验好）。

**给你的具体操作：**
1. 多 Agent 团队先上 LiteLLM 自托管：`pip install litellm` + proxy 配置，按 agentId 分 key、分模型、分预算；
2. 需要故障切换时配置 fallback 链（例：Qwen → GLM → DeepSeek）；
3. 用量看板按 session/agent 维度聚合，每周对比 token 成本。

**💡 对你的价值：** 你的团队（Zoe/Coder/Idea/Doc 多 Agent）正是网关的甜点场景：统一入口 + 按 Agent 配额 + 故障切换，比每个 Agent 各自接 API 省 30% 以上运维。

### 19. Agent 沙箱选型：E2B vs Daytona vs Modal（Essa Mamdani，11-30）

**结论要点：** E2B 冷启动最快（ms 级），适合短平快的代码执行沙箱；Daytona 强在 session 暂停/恢复（长时任务不丢上下文）；Modal 面向 GPU 任务（跑模型推理/评测）。价格模型各异：E2B 按秒、Daytona 按实例时长、Modal 按 GPU 时长。
**💡 对你的价值：** 给 Coder Agent 配沙箱的策略：日常代码执行用 E2B 类（快、便宜），长跑评测/模型实验用 Modal，需要"断点续跑"的长 Agent 用 Daytona。

### 20. 网页抓取 API 给 Agent 用：Firecrawl vs Jina vs Apify vs Crawl4AI（Essa Mamdani，12-06）

**结论要点：** 比较维度是 JS 渲染、干净 markdown 产出（直接影响 token 成本）、反爬成功率、每千页成本。Firecrawl 反爬最强但最贵；Jina Reader 免费额度友好、干净度好；Crawl4AI 自托管免费、可控性最强；Apify 生态最全（按 actor 付费）。
**给你的具体操作：** 高价值站点（反爬严）→ Firecrawl；日常文章抓取 → Jina Reader 免费 API；批量结构化抓取 → 自托管 Crawl4AI。
**💡 对你的价值：** 本任务（每日情报）就是典型受益场景：把 12 个来源中抓取质量差的（JS 渲染重、反爬严的）换成 Firecrawl/Jina，token 消耗和失败率都会降。

### 21. 可观测性：Langfuse vs Braintrust vs Phoenix（Essa Mamdani，11-30）

**结论要点：** 三家都能 trace 工具调用、定位浪费 token 的环节。Langfuse 开源自托管 + eval 回归套件最完整；Braintrust 的评测/回归工作流最强（离线 eval 驱动迭代）；Phoenix（Arize）偏 RAG/嵌入分析。
**💡 对你的价值：** 多 Agent 团队上 Langfuse 自托管作为 trace 基座，配 Braintrust 做提示词/模型变更前的回归 eval——"改动前先跑 eval 集"应成为 Coder 的交付标准之一。

### 22. 初学者今日建议：把"文件夹即架构"用起来

结合 icm-architect（今日最热）+ OpenClaw workspace 实践，三步上手：
1. 给一个新 Agent 建目录：`SOUL.md`（身份/性格）、`AGENTS.md`（操作规程）、`TOOLS.md`（环境备忘）、`memory/`（日记）、`shared-context/`（协作区）；
2. 先写 AGENTS.md 的"启动流程"（读哪些文件）和"硬禁止项"（NEVER 列表）——面向最弱模型也要能执行；
3. 跑一周后，把 .learnings/ 里重复 ≥3 次的纠正提升为 AGENTS.md 规则（这就是你的 L4→L2 记忆循环）。

---

## 板块五：值得深读的研究

### 23. Not Every Token Deserves Softmax（arXiv 2612.06276，NVIDIA 系 + Albert Gu 团队）

**方法：** 提出 Ark（Attention Routing Kernels）——每层、每组 KV、每个 token 由一个学习式 router 选择走哪条记忆路径：需要指数核（softmax）的 token 进 KV cache，其余压进固定大小的循环状态（linear attention）；每个 query 同时读两条记忆。训练用线性时间的循环路径 + 路由损失联合优化。

**核心发现：** softmax 与 linear attention 是"记忆权衡"的两端且 kernel 都固定，无法按输入自适应；Ark 用路由把两端按 token 动态组合，长序列内存从线性增长变为"部分线性 + 部分常数"。

**启发：** 长上下文 Agent（小时级任务、超长 trace）的成本瓶颈不在模型能力而在 KV cache 内存。这类"按 token 路由记忆"的架构可能比单纯堆 context window 更能降本。

**💡 对你的价值：** 关注其开源实现；若落地，多 Agent 长会话的显存占用可大幅下降——你的 6h contextTTL 压缩策略可能因此部分"物理化"到模型层。

### 24. RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably（arXiv 2612.06002，EACL 2026）

**方法：** 对交互式 Agent 做 RLVR（可验证奖励强化学习）全程跟踪，用三个 rubric 评估推理 trace 可靠性：① 是否接地于当前观察 ② 推理与所选动作是否一致 ③ 与交互历史的时间一致性。代码开源（tracerigor）。

**核心发现：** 任务胜率提升的同时，trace 可靠性不升反降或不稳定——Agent"赢了比赛但推理过程不可审计"。

**启发：** 如果 trace 要给人看（审计、复盘、教学），"结果对"不等于"过程对"。评估体系必须加 trace 维度。

**💡 对你的价值：** 对应你的任务验收机制：验收证据不只要"测试通过"，还应抽查 Agent 的关键决策链（为什么选这条路径）；把"trace 可读性"写进 Coder 的交付检查单。

### 25. DR Tulu 2：用"模拟搜索环境"给 Deep Research Agent 做 RL（arXiv 2612.02821，Ai2）

**方法：** DR-Anything 框架：给定文档集 + 少量种子，用 Deep Research Agent 合成"问题 + 验证器"，并扩展本地搜索语料（加入 Agent 大概率会查询的网页），把真实 web 搜索替换为本地检索。搜索等待时间 233 倍缩短，训练吞吐大幅提升。在通用 web 搜索、金融、科学三个领域构建环境，训练出 DR Tulu 2。

**核心发现：** Deep Research 类 Agent 的 RL 瓶颈不是模型而是环境（真实搜索慢且贵、任务合成难）；环境合成 + 本地检索是规模化关键。

**💡 对你的价值：** 想训练自己的"深度调研 Agent"？路径已明确：不用碰真实搜索 API，先合成"语料 + 问题 + 验证器"三元组做本地 RL。对你们团队的"情报收集"任务也是模板：把每日情报的抓取-筛选-成文做成带验证器（板块结构/字数/证据链接）的训练目标。

### 26. Recurloop Transformer：深度与 token 双维度循环（arXiv 2612.03907）

**方法：** 在固定参数量下做"叠加计算"：垂直深度循环（同层权重跨步复用）+ 水平跨 token 循环（每个位置的终态传给下一 token）。直接组合会在"token 身份 vs 携带历史"间产生表征冲突（实测输给朴素 Looped 基线）；Recurloop 用门控 RMS 重缩放反馈 + 非对称双流复用 + 周期性刷新解决冲突。

**核心发现：** 参数冻结下的效率极限比想象中高，但双流叠加需要精心设计的状态管理，不是免费午餐。

**💡 对你的价值：** 本地推理的"同参数更强"路线（类似 looped transformer 在 Qwen 上的社区改造，HF 热榜有 Looped-Qwen4-35B-A3B）——如果你用本地模型，looped 变体值得 A/B 测试。

### 27. 快速过目（今日 arXiv 其他相关）

- **MedLean（2612.06157）**：MLLM 时代用形式化验证做医疗安全世界模型——"安全 world model"概念进入医疗垂直。
- **HeadStart（2612.06227）**：验证器引导的并行草稿投机解码——推理提速又一解。
- **Watermarking vs UQ（2612.06243）**：水印会干扰 LLM 不确定性量化——做置信度门控（何时升级到大模型）时别在有水印的模型上直接套。
- **Second Opinions or Echoes?（2612.05742）**：多阶段 LLM 评审中的"共错"测量——多模型交叉验证不是独立的，会共享错误，设计 review 流程时要选异构模型。
- **CommonsWire（2612.05772）**：50 种语言、版权干净的新闻开放语料——低资源语言/多语 RAG 的数据底座。

---

## 板块六：今日学习建议（可执行）

1. **跑一次 Qwen4-35B-A3B 本地 A/B**（30 分钟）：`llama.cpp`/Ollama 拉 unsloth Q4 GGUF，用你现有 Agent 任务集（如每日情报的筛选环节）对比 27B 稠密版：正确率 + 延迟 + 内存。产出记录到 `.learnings/LEARNINGS.md`。
2. **给长任务 Agent 加 goal-tree checkpoint**（1 小时）：参考 TraceMetis 思路，在 Agent 每 20 步调用小模型做一次"当前目标树 + 失败尝试 + 下一步"压缩，存到 handoff 文件；对比有没有该机制时的 review 时间。
3. **部署一个 LiteLLM 网关**（半天）：按板块 18 的步骤给 Zoe/Coder/Idea/Doc 四个 Agent 配统一入口 + 按 Agent 配额 + fallback 链；跑一天后导出用量报告。
4. **读两篇论文**（每天 40 分钟）：今天优先 2612.06003（FLUNG，生成范式）+ 2612.06002（RLVR trace 可靠性，与验收机制直接相关）；各写 3 条 takeaway 到 `memory/2026-12-07.md`。
5. **试装 icm-architect skill**（20 分钟）：选一个待启动的 Agent 项目，用 ICM 生成骨架文件夹结构，感受"文件夹即架构"的表达力，对比你当前手工组织的 workspace。

---

## 今日三条主线总结

1. **开源追赶进入"可部署"阶段**：Qwen4-35B-A3B + Strata/omlx/basalt 本地推理引擎矩阵 + 64 天差距报告——"本地跑旗舰级 Agent"从口号变成今天就能做的部署选项。
2. **Agent 工程从"能跑"转向"可审计"**：TraceMetis（goal tree）、PrismGuard（运行时信号）、RLVR trace 可靠性、E2Mem（语义记忆）——同一天的四篇论文都在回答同一个问题：长时程 Agent 如何被人信任。
3. **生成范式与解码范式仍在松动**：FLUNG（flow 生成 6.5 token/step）、Ark（token 级记忆路由）、Recurloop（双维循环）、投机解码新变体——推理成本曲线的下降还没到头。
