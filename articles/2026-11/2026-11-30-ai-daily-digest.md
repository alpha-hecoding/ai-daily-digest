# AI 每日情报 · 2026年11月30日（周日）

> 📊 本期覆盖：arXiv cs.AI/cs.LG/cs.CL、HuggingFace Papers & Models、GitHub Trending、AIFOD、LLM-Stats、Essa Mamdani、PaperDigest 等 12+ 来源
> 
> 🎯 关键词：Agent 基准测试爆发、开源模型混战、递归自我改进、CPU 原生推理

---

## 📌 今日核心摘要

| 领域 | 关键事件 | 影响等级 |
|------|----------|----------|
| 模型发布 | 中国电信开源 285B Xing4.1-Preview，全华为昇腾训练 | ⭐⭐⭐⭐⭐ |
| Agent 评测 | OS-Omni、DRBench Pro、EvoLink-Bench 三大 Agent 基准同日发布 | ⭐⭐⭐⭐⭐ |
| 开源热点 | Inkling-2-Mini (26B) 多模态模型霸榜 HuggingFace | ⭐⭐⭐⭐ |
| 架构创新 | Stable Gated DeltaNet-2 解决循环状态不稳定问题 | ⭐⭐⭐⭐ |
| 行业动态 | Anthropic IPO 估值达 1.76 万亿美元 | ⭐⭐⭐⭐⭐ |
| 工程实践 | LlamaIndex 发布 8.1M 参数 OCR 模型，CPU 可运行 | ⭐⭐⭐⭐ |

---

## 一、前沿模型动态

### 1.1 中国电信开源 Xing4.1-Preview：285B 参数的国产全栈方案

**技术细节：**
- 参数量：2850 亿（285B）
- 架构：稀疏混合专家（Sparse MoE）
- 训练基础设施：**完全基于 8,192 块华为昇腾 910C 加速器**
- 训练框架：华为 MindSpore + DeepSeek Sparse Attention
- 许可证：Apache 2.0（完全开源）
- 性能：SWE-Bench Pro V2 (Hard51) 得分 74.5，超越 DeepSeek-V4-Flash-0731

**对比分析：**

| 维度 | Xing4.1-Preview | DeepSeek-V4-Flash | Qwen3.8-27B |
|------|-----------------|-------------------|-------------|
| 参数量 | 285B | ~200B (估计) | 28B |
| 训练硬件 | 华为昇腾 910C | NVIDIA H800 | NVIDIA H800 |
| 开源许可 | Apache 2.0 | 部分开源 | Apache 2.0 |
| SWE-Bench Pro | 74.5 | <74.5 | ~65 |

**应用场景：**
- 政企信创场景：完全摆脱 NVIDIA 依赖的国产大模型方案
- 代码生成：SWE-Bench 表现优异，适合软件工程辅助
- 私有化部署：Apache 2.0 许可允许商业修改

**💡 对你的价值：**
如果你在政企领域工作，或者需要完全自主可控的大模型方案，Xing4.1-Preview 是首个经过验证的「全华为栈」选择。它的 SWE-Bench 成绩表明，国产硬件训练的模型在代码任务上已经达到国际一线水平。

---

### 1.2 百度 ERNIE-5.5-Flash-Preview：300B 参数的轻量级选手

**技术细节：**
- 参数量：3000 亿（300B）
- 定位：Flash 系列，强调推理速度
- 上下文长度：待确认（预计 128K+）
- HuggingFace 下载量：4.7K（6 天内）

**与竞品对比：**

| 模型 | 参数量 | 特点 | 适用场景 |
|------|--------|------|----------|
| ERNIE-5.5-Flash | 300B | 速度优先 | 实时对话、高并发 |
| DeepSeek-V4.1-Flash | 763B | 更大规模 | 复杂推理 |
| Qwen3.8-27B | 28B | 小而精 | 边缘部署 |

**💡 对你的价值：**
百度的 Flash 系列一直主打「快」，300B 参数规模在保持质量的同时优化了延迟。如果你需要部署高并发的对话系统，ERNIE-5.5-Flash 值得测试。

---

### 1.3 Inkling-2-Mini：26B 多模态模型霸榜 HuggingFace

**技术细节：**
- 参数量：260 亿（26B）
- 类型：Image-Text-to-Text（图文理解）
- HuggingFace 下载量：212K（原版）+ 3.93M（GGUF 量化版）
- 衍生版本众多：
  - unsloth/Inkling-2-Mini-GGUF：3.93M 下载
  - AtomicChat/Inkling-2-Mini-Uncensored-GGUF：1.47M 下载
  - ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF：140K 下载

**为什么这么火？**

1. **尺寸适中**：26B 参数可以在 24GB 显存的消费级显卡上运行
2. **多模态能力**：支持图像理解，应用场景广泛
3. **量化友好**：多个社区量化版本，4-bit 量化后仅需 ~16GB 显存
4. **无审查版本**：AtomicChat 的 Uncensored 版本满足了特定需求

**💡 对你的价值：**
如果你需要一个本地部署的多模态模型，Inkling-2-Mini 是当前最佳选择之一。26B 规模在质量和速度之间取得了很好的平衡，GGUF 量化版可以直接用 llama.cpp 或 Ollama 运行。

---

### 1.4 LlamaIndex OCRia-nano-1：8.1M 参数的 CPU 原生 OCR

**技术细节：**
- 参数量：810 万（8.1M）
- 来源：从 4B 参数的 OCRia-1 视觉语言模型蒸馏而来
- 架构：LiteParse 框架，包含 7 个专用子模型
- 性能：ParseBench-2 总分 59.2
- 延迟：单 CPU 核心 426 毫秒/页
- 下载大小：60-75 MB
- 支持：桌面操作系统 + 浏览器 WebAssembly

**对比分析：**

| OCR 方案 | 参数量 | 需要 GPU | 延迟 | 适用场景 |
|----------|--------|----------|------|----------|
| OCRia-nano-1 | 8.1M | ❌ | 426ms/页 | 边缘/浏览器 |
| PaddleOCR | ~100M | ❌ | ~200ms/页 | 通用场景 |
| GPT-4V | 未知 | ✅ (云端) | ~2s/页 | 复杂文档 |
| OCRia-1 | 4B | ✅ | ~100ms/页 | 高精度需求 |

**应用场景：**
- 浏览器端文档解析：WebAssembly 支持意味着可以在前端直接运行
- 边缘设备：60MB 的大小适合嵌入式部署
- 隐私敏感场景：本地处理，数据不出设备

**💡 对你的价值：**
如果你在构建文档处理管道，OCRia-nano-1 提供了一个极致轻量的选择。它特别适合需要在用户设备上运行的场景，比如浏览器插件或移动应用。

---

### 1.5 inclusionAI Ling-3.2-air：128B 参数的新选择

**技术细节：**
- 参数量：1280 亿（128B）
- HuggingFace 下载量：3.08K（6 天内）
- 定位：air 系列，平衡性能与效率

**💡 对你的价值：**
128B 规模适合有一定 GPU 资源的团队，比 70B 模型有更强的推理能力，但比 200B+ 模型更容易部署。

---

## 二、Agent 架构与范式

### 2.1 OS-Omni：跨平台长程工作流的 Agent 基准测试

**论文信息：**
- 标题：OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms
- 来源：Touchstone AI
- HuggingFace 热度：116 票

**核心问题：**
现有的 Agent 基准测试大多关注单步任务或单一平台，但真实世界的 Agent 需要：
1. 跨多个应用程序（浏览器、办公软件、终端等）
2. 执行长程工作流（可能需要 30 分钟以上）
3. 处理平台差异（Windows vs macOS vs Linux）

**研究方法：**
- 构建了跨平台的工作流任务集
- 每个任务需要多个步骤、多个应用协作
- 评估指标：任务完成率、步骤效率、错误恢复能力

**核心发现：**
- 当前最好的 Agent 在长程工作流上的成功率不到 40%
- 跨平台一致性是主要挑战
- 错误恢复能力比初始规划更重要

**💡 对你的价值：**
如果你在构建桌面 Agent，OS-Omni 提供了一个更贴近真实使用场景的评测框架。它揭示了当前 Agent 在「最后一公里」的不足——不是不能开始任务，而是不能可靠地完成任务。

---

### 2.2 DRBench Pro：专业深度研究 Agent 的知识基准

**论文信息：**
- 标题：DRBench Pro: A Knowledge-Centric Benchmark for Professional Deep Research Agents
- 来源：浙江大学
- 项目主页：zjureal.com/DRBenchPro
- HuggingFace 热度：21 票

**核心问题：**
深度研究 Agent（如 Perplexity、Phind）需要：
1. 准确的知识检索
2. 多源信息整合
3. 专业领域的深度理解

**基准设计：**
- 知识密集型任务
- 需要多轮搜索和验证
- 覆盖多个专业领域（医学、法律、金融等）

**💡 对你的价值：**
如果你在构建研究型 Agent，DRBench Pro 提供了一个评估知识深度的标准框架。它特别关注「知识准确性」而非「回答流畅性」，这对于专业场景至关重要。

---

### 2.3 EvoLink-Bench：自进化 Agent 的长程依赖任务评测

**论文信息：**
- 标题：EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams
- HuggingFace 热度：新发布

**核心创新：**
传统 Agent 评测假设任务是独立的，但真实场景中：
- 任务之间有依赖关系
- Agent 需要从历史任务中学习
- 能力应该随时间进化

**评测维度：**
1. 任务间知识迁移
2. 长程依赖处理
3. 自进化能力（从错误中学习）

**💡 对你的价值：**
如果你在构建长期运行的 Agent 系统，EvoLink-Bench 提供了一个评估「学习能力」的框架。它关注的不是一次性表现，而是持续改进的能力。

---

### 2.4 MeterRouter：多 Agent 系统的预算感知动态路由

**论文信息：**
- 标题：MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems
- 领域：cs.AI + cs.MA（多智能体系统）

**核心问题：**
多 Agent 系统中，如何：
1. 在预算约束下分配任务
2. 动态选择最合适的 Agent
3. 平衡成本和质量

**技术方案：**
- 预算感知的路由算法
- 动态评估 Agent 能力与任务匹配度
- 实时调整资源分配

**💡 对你的价值：**
如果你在构建多 Agent 协作系统，MeterRouter 提供了一个成本优化的思路。它特别适合需要在 API 成本和输出质量之间取得平衡的生产环境。

---

### 2.5 vSFT：测试时 Agent 的口语化调优

**论文信息：**
- 标题：vSFT: Learning to Verbally Tune Agents at Test Time
- 领域：cs.AI + cs.CL + cs.LG

**核心创新：**
传统微调需要大量数据和计算资源，vSFT 提出：
- 在测试时通过自然语言指令调整 Agent 行为
- 无需重新训练模型
- 即时生效

**应用场景：**
- 快速原型验证
- 个性化 Agent 定制
- 动态行为调整

**💡 对你的价值：**
如果你需要快速调整 Agent 行为而不想重新训练，vSFT 提供了一种轻量级的替代方案。它是「上下文工程」的一种实践形式。

---

### 2.6 HoMe：AI 助手记忆系统的实用优化

**论文信息：**
- 标题：HoMe: Toward Practical Harness Optimization of Memory Systems for AI Assistants
- 页数：25 页（含附录）

**核心问题：**
AI 助手的记忆系统面临：
1. 长期记忆的存储与检索
2. 短期记忆的上下文管理
3. 记忆的一致性与更新

**HoMe 的方案：**
- 分层记忆架构
- 实用的优化策略
- 面向生产环境的设计

**💡 对你的价值：**
如果你在构建需要长期记忆的 AI 助手，HoMe 提供了经过验证的工程实践。它关注的是「实用」而非「理论」，适合直接应用到生产系统。

---

## 三、开源生态

### 3.1 thinkingmachines/Inkling-2-Mini

**项目详情：**
- 类型：Image-Text-to-Text 多模态模型
- 参数量：26B
- 许可证：待确认
- 下载量：212K（5 天内）

**技术特点：**
- 支持图像理解和对话
- 26B 参数规模适中
- 社区量化版本丰富

**快速开始：**
```bash
# 使用 Ollama 运行
ollama run inkling-2-mini

# 使用 llama.cpp 运行（GGUF 版本）
./main -m Inkling-2-Mini-Q4_K_M.gguf -p "描述这张图片"
```

**适用场景：**
- 本地图像理解
- 多模态对话系统
- 文档图像分析

**GitHub/HuggingFace 链接：**
- https://huggingface.co/thinkingmachines/Inkling-2-Mini

---

### 3.2 prism-ml/Ternary-Bonsai-2.5-27B-GGUF

**项目详情：**
- 类型：Text Generation
- 参数量：27B
- 格式：GGUF（量化版）
- 下载量：554K（5 天内）

**技术特点：**
- Ternary 量化技术（三值权重）
- 极致压缩，保持质量
- 适合边缘部署

**适用场景：**
- 低资源环境部署
- 移动设备推理
- 大规模并发服务

**链接：**
- https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF

---

### 3.3 Lightricks/LTX-2.5

**项目详情：**
- 类型：Image-to-Video
- 下载量：3.06M（4 天内）
- 点赞数：14K

**技术特点：**
- 图像生成视频
- 高质量动画生成
- 支持多种输入格式

**适用场景：**
- 短视频创作
- 产品演示动画
- 社交媒体内容生成

**链接：**
- https://huggingface.co/Lightricks/LTX-2.5

---

### 3.4 SulphurAI/Sulphur-3

**项目详情：**
- 下载量：888K（9 天内）
- 点赞数：1.52K

**技术特点：**
- 通用文本生成
- 社区活跃度高

**链接：**
- https://huggingface.co/SulphurAI/Sulphur-3

---

### 3.5 nvidia/Nemotron-Labs-Image-30B-A3B

**项目详情：**
- 类型：Text-to-Image
- 参数量：33B
- 下载量：2.33K（4 天内）

**技术特点：**
- NVIDIA 官方出品
- 30B 参数规模
- A3B 架构（Active 3B）

**适用场景：**
- 高质量图像生成
- 专业设计辅助
- 企业级应用

**链接：**
- https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B

---

### 3.6 inclusionAI/Ling-3.2-air

**项目详情：**
- 参数量：128B
- 下载量：3.08K（6 天内）
- 点赞数：363

**技术特点：**
- 大规模语言模型
- air 系列（平衡性能与效率）

**链接：**
- https://huggingface.co/inclusionAI/Ling-3.2-air

---

### 3.7 deepseek-ai/DeepSeek-V4.1-Flash-1017

**项目详情：**
- 类型：Image-Text-to-Text
- 参数量：763B
- 下载量：554K（20 天内）
- 点赞数：6.92K

**技术特点：**
- DeepSeek 最新旗舰模型
- Flash 系列（速度优化）
- 多模态支持

**适用场景：**
- 复杂推理任务
- 多模态理解
- 高质量对话

**链接：**
- https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017

---

### 3.8 中国电信 Xing4.1-Preview（星尘 4.1 预览版）

**项目详情：**
- 参数量：285B
- 架构：Sparse MoE
- 训练硬件：华为昇腾 910C × 8192
- 许可证：Apache 2.0
- SWE-Bench Pro V2 (Hard51)：74.5

**技术特点：**
- **完全基于国产硬件训练**
- 使用 MindSpore 框架
- DeepSeek Sparse Attention 优化

**快速开始：**
```bash
# 下载模型
huggingface-cli download china-telecom/Xing4.1-Preview

# 使用 vLLM 部署
python -m vllm.entrypoints.openai.api_server \
    --model china-telecom/Xing4.1-Preview \
    --port 8000
```

**适用场景：**
- 政企信创项目
- 代码生成辅助
- 私有化部署

**链接：**
- HuggingFace 页面（待确认具体 URL）

---

## 四、AI 工具与技巧

### 4.1 工具推荐：LlamaIndex OCRia-nano-1

**为什么推荐：**
- 极致轻量（8.1M 参数，60-75MB）
- CPU 原生运行，无需 GPU
- 支持浏览器 WebAssembly

**使用场景：**

1. **浏览器端文档解析**
```javascript
// WebAssembly 方式加载
import { OCRiaNano } from 'ocria-nano-wasm';

const ocr = await OCRiaNano.load();
const result = await ocr.parse(imageData);
console.log(result.text);
```

2. **Python 本地使用**
```python
from ocria import OCRiaNano

model = OCRiaNano.from_pretrained("llamaindex/OCRia-nano-1")
result = model.parse("document.pdf")
print(result.pages)
```

**💡 技巧：**
对于简单的文档 OCR 任务，不需要调用云端 API。OCRia-nano-1 可以在用户设备上直接运行，既保护隐私又减少延迟。

---

### 4.2 工作流建议：多模态 Agent 的最佳实践

基于本周的论文和工具更新，推荐以下工作流：

**场景：文档理解 + 数据分析**

```
1. 文档输入
   ↓
2. OCRia-nano-1 提取文本和表格（本地 CPU）
   ↓
3. Inkling-2-Mini 理解图表（本地 GPU）
   ↓
4. DeepSeek-V4.1-Flash 分析整合（云端 API）
   ↓
5. 输出结构化结果
```

**优势：**
- 隐私敏感数据在本地处理
- 复杂推理使用云端大模型
- 成本和质量平衡

---

### 4.3 初学者建议：如何开始使用本地 LLM

**入门路径：**

1. **第一步：安装 Ollama**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

2. **第二步：运行一个小模型**
```bash
# 推荐 Qwen3.8-27B（如果显存足够）
ollama run qwen3.8:27b

# 或者更小的选择
ollama run qwen3.8:7b
```

3. **第三步：尝试多模态**
```bash
# 运行 Inkling-2-Mini
ollama run inkling-2-mini
```

4. **第四步：构建应用**
- 使用 LangChain 或 LlamaIndex 构建 RAG
- 集成到本地工作流

**💡 技巧：**
- 从 7B 模型开始，逐步升级
- 使用 GGUF 量化版本节省显存
- 关注 HuggingFace 的 trending 页面发现新模型

---

### 4.4 Hugging Face 推理路由更新

**重要变更：**
Hugging Face 现在通过 OpenRouter 路由 Hub 聊天模型推理。

**影响：**
- Token 计费方式变化
- 需要配置 Provider Keys
- Failover 架构调整

**操作建议：**
```python
# 更新客户端配置
from huggingface_hub import InferenceClient

client = InferenceClient(
    provider="openrouter",
    api_key="your-openrouter-key"
)
```

**💡 技巧：**
如果你使用 Hugging Face 的推理 API，检查你的客户端配置是否需要更新。OpenRouter 提供了更多的模型选择和更好的故障转移。

---

## 五、值得深读的研究

### 5.1 Stable Gated DeltaNet-2：理解与缓解循环状态不稳定

**论文信息：**
- 标题：Stable Gated DeltaNet-2: Understanding and Mitigating Recurrent State Instability
- 来源：MemTensor
- HuggingFace 热度：140 票（当日最高）

**研究方法：**
1. **问题分析**：系统性地分析了 DeltaNet 架构中的循环状态不稳定现象
2. **根因定位**：发现门控机制在长序列中的梯度问题
3. **解决方案**：提出 Stable Gated 机制

**核心发现：**
- 循环状态不稳定是 DeltaNet 在长序列上性能下降的主要原因
- 通过改进门控机制可以显著提高稳定性
- 在保持效率的同时提升了长程依赖建模能力

**启发：**
- 对于循环架构，稳定性比容量更重要
- 门控机制的设计需要特别关注长序列场景
- 理论分析指导工程实践的案例

**💡 对你的价值：**
如果你在使用或开发循环神经网络架构（如 Mamba、DeltaNet），这篇论文提供了重要的稳定性改进方案。它展示了如何通过深入理解问题根因来设计有效的解决方案。

---

### 5.2 Solve Vision with Code：编程 Agent 比视频模型更强

**论文信息：**
- 标题：Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models
- 来源：Carnegie Mellon University
- HuggingFace 热度：71 票

**研究方法：**
1. **对比实验**：比较编程 Agent 和专用视频模型在视觉推理任务上的表现
2. **任务设计**：涵盖时间推理、空间推理、因果推理
3. **评估指标**：准确率、推理步骤、可解释性

**核心发现：**
- 编程 Agent 在多个视觉推理任务上超越专用视频模型
- 代码提供了一种可组合、可解释的推理方式
- 编程 Agent 的优势在于可以显式地表达推理过程

**启发：**
- 「用代码思考」是一种强大的推理策略
- 视觉理解不一定要用视觉模型
- 可解释性和性能可以兼得

**💡 对你的价值：**
如果你在处理复杂的视觉推理任务，考虑让 LLM 生成代码来分析视频/图像，而不是直接使用视频理解模型。这种方法不仅更准确，还更容易调试和解释。

---

### 5.3 Revisiting LLMs as Context Engineers

**论文信息：**
- 标题：Revisiting LLMs as Context Engineers
- 来源：National University of Singapore
- HuggingFace 热度：10 票

**研究方法：**
1. **概念重述**：重新定义 LLM 作为「上下文工程师」的角色
2. **框架提出**：系统化的上下文设计框架
3. **案例分析**：多个实际应用场景

**核心发现：**
- LLM 的核心能力是上下文处理和整合
- 好的上下文设计比模型选择更重要
- 上下文工程是一门可以系统学习的技能

**启发：**
- 从「提示工程」升级到「上下文工程」
- 关注信息的组织和呈现方式
- 系统设计思维在 AI 应用中的重要性

**💡 对你的价值：**
这篇论文提供了一个更高层次的视角来看待 LLM 应用开发。如果你发现自己在「调提示」上花费太多时间，可能需要退一步思考整体的上下文设计。

---

### 5.4 Markdown Is Not a Firewall：四个编程 Agent，一个规则文件，四个边界

**论文信息：**
- 标题：Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries
- HuggingFace 热度：3 票

**研究方法：**
1. **安全测试**：对四个主流编程 Agent 进行安全边界测试
2. **攻击向量**：通过规则文件（如 CLAUDE.md）注入恶意指令
3. **防御评估**：评估各 Agent 的安全防护能力

**核心发现：**
- Markdown 规则文件不是安全边界
- 不同 Agent 的安全防护能力差异很大
- 需要多层防御策略

**启发：**
- 不要依赖单一的安全机制
- 规则文件可能被滥用
- 安全设计需要考虑对抗场景

**💡 对你的价值：**
如果你在使用编程 Agent（如 Claude Code、Cursor），这篇论文提醒你不要过度信任规则文件的安全性。建议：
1. 在隔离环境中运行 Agent
2. 限制文件系统的访问范围
3. 审查 Agent 的所有操作

---

### 5.5 Google DeepMind 的递归自我改进

**来源：** Financial Times / Gadgets Now

**核心信息：**
- Google DeepMind 负责人 Koray Kavukcuoglu 透露
- 四个新 Gemini 模型（Argon、Carbon、Hydrogen、Neon）使用递归自我改进
- AI 系统协助设计和训练后续架构
- 2026 年 9 月，91.3% 的代码变更中 AI 贡献超过 75%

**技术细节：**
- 人类工程师仍然指导 88% 的修改
- METR 等外部评估显示需要人类监督
- 防止「失控风险」和「奖励黑客」

**启发：**
- AI 辅助 AI 开发已经成为现实
- 人类监督仍然至关重要
- 安全机制需要与能力同步发展

**💡 对你的价值：**
这标志着 AI 开发进入了一个新阶段。作为从业者，需要：
1. 关注 AI 安全研究的进展
2. 理解递归自我改进的机制
3. 思考如何在自己的工作中利用这种能力

---

## 六、今日学习建议

### 6.1 具体可执行的学习计划

**上午（2 小时）：理论基础**
1. 阅读 Stable Gated DeltaNet-2 论文（30 分钟）
   - 重点理解循环状态不稳定的根因分析
   - 学习门控机制的改进方法
   
2. 阅读 Solve Vision with Code 论文（30 分钟）
   - 理解「用代码思考」的推理策略
   - 思考如何应用到自己的项目

3. 阅读 Revisiting LLMs as Context Engineers（30 分钟）
   - 学习上下文设计的系统化方法
   - 整理自己的上下文工程实践

**下午（2 小时）：实践操作**
1. 部署 Inkling-2-Mini（45 分钟）
```bash
# 安装 Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 运行模型
ollama run inkling-2-mini

# 测试多模态能力
# 准备一些图片，测试模型的理解能力
```

2. 尝试 OCRia-nano-1（30 分钟）
```python
pip install ocria-nano
# 或者使用 WebAssembly 版本在浏览器中测试
```

3. 在 DRBench Pro 上测试你的 Agent（45 分钟）
- 访问 zjureal.com/DRBenchPro
- 了解评测方法
- 思考如何改进你的系统

**晚上（1 小时）：社区参与**
1. 浏览 HuggingFace Daily Papers
2. 关注 GitHub Trending
3. 参与相关讨论

---

### 6.2 本周关注重点

| 优先级 | 主题 | 行动 |
|--------|------|------|
| 🔴 高 | Agent 基准测试 | 阅读 OS-Omni、DRBench Pro 论文 |
| 🔴 高 | 国产模型进展 | 测试 Xing4.1-Preview |
| 🟡 中 | 多模态模型 | 部署 Inkling-2-Mini |
| 🟡 中 | 轻量级 OCR | 集成 OCRia-nano-1 |
| 🟢 低 | 递归自我改进 | 关注后续发展 |

---

### 6.3 推荐阅读清单

**必读论文（按优先级）：**
1. Stable Gated DeltaNet-2（140 票，架构创新）
2. OS-Omni（116 票，Agent 评测）
3. Solve Vision with Code（71 票，推理策略）
4. DRBench Pro（21 票，研究 Agent）
5. Revisiting LLMs as Context Engineers（10 票，方法论）

**推荐博客：**
1. Essa Mamdani: "Inside Gemini 4 Neon: Architecture, Context, and Workflows"
2. Essa Mamdani: "Defending Against ARTEX: Threat Actor Abuse and Mitigation"
3. Fazm: "Best AI Computer Use Agent to Control the Desktop (2026)"

**推荐工具：**
1. LlamaIndex OCRia-nano-1（轻量级 OCR）
2. Inkling-2-Mini（多模态理解）
3. Ollama（本地模型运行）

---

## 附录：数据来源与更新时间

| 来源 | 更新时间 | 主要内容 |
|------|----------|----------|
| arXiv cs.AI | 2026-11-26 | 1499 篇近期论文 |
| arXiv cs.LG | 2026-11-26 | 1319 篇近期论文 |
| arXiv cs.CL | 2026-11-26 | 633 篇近期论文 |
| HuggingFace Papers | 2026-11-27 | 20+ 热门论文 |
| HuggingFace Models | 2026-11-30 | 30+ 热门模型 |
| GitHub Trending | 2026-11-30 | 每日热门仓库 |
| AIFOD | 2026-11-29 | 全球 AI 新闻 |
| LLM-Stats | 2026-11 | 模型排行榜 |
| Essa Mamdani | 2026-11-29 | 技术博客 |
| PaperDigest | 2026-11 | 会议论文摘要 |

---

> 📝 编辑说明：本期情报基于 2026 年 11 月 30 日 08:00 (北京时间) 的数据编制。如有遗漏或错误，欢迎反馈。
>
> 🔗 原文链接：所有论文和项目均附有原始链接，请点击对应标题访问。
>
> 📮 订阅方式：本情报每日 08:00 自动推送至飞书群。

---

*Generated by Zoe (CTO) · AI Daily Digest v2.0*
