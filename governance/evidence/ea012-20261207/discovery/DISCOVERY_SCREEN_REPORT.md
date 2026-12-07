# EA-012 增量发现与初筛报告（2026-11-30 至 2026-12-07 UTC）

- **任务 ID**：`EA-012`
- **基线提交**：`4e09dc20e4a744e15c047060677aea5575a4692c`（存量 266 事件、814 来源、6 专题、4 方向）
- **扫查时间窗**：`2026-11-30` 至 `2026-12-07 UTC`（证据采集截止 `2026-12-07T13:15Z`）
- **扫查类型**：`full`（6 核心渠道 + 6 分类定向补漏）

## 1. 六核心渠道覆盖状态

| 渠道 ID | 状态 | 采集范围与说明 |
|---|---|---|
| `hf-papers` | `complete` | 快照 + `2026-11-30` 至 `2026-12-07` 按日接口共 9 次请求，去重得 165 篇论文（存档 `discovery/hf-papers.json`） |
| `hacker-news` | `complete` | Firebase top 30 快照 + Algolia `created_at_i > 2026-11-30T00:00:00Z, points > 100` 全量检索（310 条高热帖，AI 相关 140 条，存档 `discovery/hacker-news.json`） |
| `import-ai` | `complete` | Gmail IMAP 正常，拉取最新 5 期无截断；窗口内覆盖 `Import AI 483`（2026-11-30，存档 `discovery/import-ai.txt`） |
| `the-batch` | `complete` | Gmail IMAP 正常，拉取最新 5 期无截断；窗口内覆盖 `2026-12-03` 期（存档 `discovery/the-batch.txt`） |
| `reddit-search` | `partial` | 通过 Web 检索覆盖 `r/LocalLLaMA`、`r/MachineLearning`、`r/singularity` 窗口内热点（搜索引擎索引限制，不代表全平台遍历） |
| `x-search` | `partial` | 通过 Web 检索覆盖主要 AI 实验室官方发布（搜索引擎索引限制，不从标题推断互动量） |

## 2. 高优先级 `confirm` 候选清单（21 项，五维总分 10–15/15）

> 注：初筛总分（`verifiability / novelty / spillover / durability / sourceQuality`，每维 0–3，满分 15）仅决定核实优先级，不预设最终 L 等级或影响分。

| 编号 | 日期 | 分类 | 候选事件摘要 | 初筛总分 | 去重对照 / 关键待核实点 |
|---|---|---|---|---:|---|
| **C01** | 2026-12-02..05 | `safety` | **OpenAI 与 Anthropic 未发布模型独立发现经典互联网加密数学弱点；NSA 紧急呼吁立即迁移后量子密码（PQC），9 大科技巨头联合背书并加速 2027 上半年迁移** | 15 | 无重复；强 L2 潜力，核对 NSA 12/2 原文、12/3 9 家声明、12/5 双实验室声明与 12/6 路透限制报道 |
| **C02** | 2026-11-30 | `capability` | **Anthropic 公布内部 Claude 模型发现的 283 页格密码“银河级”准多项式量子算法论文（CIRG 同日初评确认理论突破、无近期实用威胁）** | 13 | 与 C01 靶向对象不同（后量子格密码理论 vs 现有经典加密），建议独立成条并核对 PDF 与 CIRG 声明 |
| **C03** | 2026-11-30 | `safety` | **Anthropic CEO Dario Amodei 发布《We Must Pace the Frontier, Part 2》，将下一代模型预训练推迟至少 6 周并抽调逾百名核心技术人员转入安全团队** | 13 | 无重复；核对官方长文及第三方报道，区分实际排期与政策主张 |
| **C04** | 2026-11-30 | `governance` | **OpenAI 发布《People must remain in control of the future》超智能共享原则，提出动态能力上限与安全证明门禁，并披露 9 月曾暂停前沿训练** | 12 | 无重复；与 C03 同日发布，核对官方公告与外部评论 |
| **C05** | 2026-12-04 | `capability` | **OpenAI 在 `openai/math` 发布 6 篇预印本与部分 Lean 4 形式化证明，宣称内部模型借 Khovanov 同调证伪四维光滑庞加莱猜想** | 13 | 对照 `alpoge-claude-riemann-hypothesis-proof-2026`；重点核实未同行评审与 Lean 覆盖范围局限，不提前高估 L2 |
| **C06** | 2026-12-06 | `capability` | **IAS/普林斯顿学者 Bhatt 与 Kollár 托管匿名 450 万行 Lean 4 代码，宣称形式化证明正/混合特征奇点消解（含 LLM 生成的概述 PDF）** | 11 | **边界待核**：需核查 AI 是否参与核心证明抑或仅生成概述；若 AI 仅作概述撰写需如实评估收录边界或 hold |
| **C07** | 2026-12-02 | `capability` | **Google DeepMind 开源 *Formal Papers*（43 个 GitHub 仓库 / `PaperLib`），用 Gemini 4 将近 2.8 万篇数学与计算机论文转为 Lean 4 代码** | 12 | 无重复；核对仓库说明及“Expect Mistakes”语义偏差警示 |
| **C08** | 2026-12-01 | `capability` | **Google DeepMind 开源单卡细胞响应基础模型 CellGemma（Apache 2.0，基于 Gemma 4 E4B），预测药物/CRISPR 对约 2 万个基因表达的响应** | 12 | 无重复；核对官方发布页、癌症虚拟筛选实验细节与独立报道 |
| **C09** | 2026-12-01 | `product` | **AWS re:Invent 发布首个自研开源权重前沿模型 Amazon Ergo（1.1T MoE / 55B 激活）与 SRAM 伴随推理系统 Trainium3SR（Turbo 模式 2,200 tok/s）** | 14 | 无重复；核对 AWS 官方公告、Hugging Face 权重许可与 Bedrock 定价 |
| **C10** | 2026-12-01..03 | `product` | **AWS AI Factories 扩展支持在客户自有数据中心本地运行 Claude 与 OpenAI 模型，OpenAI 同步扩大 Bedrock 合作并上线 Cyber 模型** | 12 | 无重复；可与 C09 独立或合并为 AWS re:Invent 基础设施项（待用户确认） |
| **C11** | 2026-12-01 | `capability` | **DeepSeek 以 Apache 2.0 开源面向华为昇腾（Ascend 950DT）的生产级推理栈 DeepInfer，公布 V4.1 Flash 高并发生产指标** | 12 | 无重复；核对 GitHub 仓库与 TechNode 等第三方核实 |
| **C12** | 2026-12-03 | `product` | **MiniMax 发布 2.74T 参数多模态 MoE 模型 MiniMax M4（66B 激活 / 1M 上下文）并上线 API，计划安全评估后开放权重** | 12 | 无重复；区分“已开放 API”与“权重待评估后发布”阶段 |
| **C13** | 2026-12-04 | `product` | **阿里巴巴 Qwen 团队以 Apache 2.0 开源 Qwen4 世代首个模型 Qwen4-35B-A3B（35B 总参 / 3B 激活 / 原生 1M 上下文）** | 12 | 无重复；核对 Hugging Face 模型卡与技术规格 |
| **C14** | 2026-12-02 | `product` | **Google 发布 Gemini 4 Live 与 Live Translate（0.39 秒超低延迟实时语音与主动视频理解，支持 70+ 语种与 2,000+ 音色）** | 11 | 对照 `google-gemini-4-neon-2026`；为独立音频原生/实时产品线 |
| **C15** | 2026-12-03 | `product` | **Google DeepMind 发布开源医疗工具调用模型 MedGemma 2（26B MoE 与端侧离线 E4B，原生支持 FHIR/SQL 与临床指南溯源）** | 11 | 无重复；核对 Google Research 官方博客与权重仓库 |
| **C16** | 2026-12-03 | `product` | **欧盟 OpenEuroLLM 联盟以 Apache 2.0 发布首个全透明欧洲基础模型 Prelude 9B（公开权重、10T 数据、检查点与训练日志，覆盖 35 语种）** | 11 | 无重复；注意当前为 Base 模型、Instruct 尚未发布 |
| **C17** | 2026-12-02 | `governance` | **欧盟《人工智能法案》新禁令正式生效：全欧盟禁止非自愿“脱衣”AI 应用及 CSAM 生成工具，并强制存量生成式 AI 执行第 50(2) 条水印标记** | 14 | 强 L2-GOVERNANCE 潜力；需核实欧盟官方公报/欧委会原文确认确切生效条款与日期 |
| **C18** | 2026-12-01..04 | `governance` | **英伟达因内控重大缺陷推迟提交季度 10-Q 财报（紧随 12/1 美国国会就对华芯片走私严厉质询黄仁勋“故意视而不见”）** | 13 | 紧接 `nvidia-ceo-transition-2026` 与 `nvidia-jensen-huang-reinstatement-2026`；核对 SEC 12b-25/8-K 文件、WSJ 与 NPR |
| **C19** | 2026-12-02..06 | `governance` | **中国国家广电总局（NRTA）启动 AI 生成微短剧专项治理，禁止“看剧返现”成瘾激励并强制上线前审核** | 11 | 核对官方通知原文与权威报道，避免单一二手转述 |
| **C20** | 2026-12-03 | `commerce` | **前 Google 首席科学家 Jeff Dean 联合 Sanjay Ghemawat、Quoc Le、Oriol Vinyals 创立的 Discovery Loop 完成 12 亿美元种子轮融资** | 13 | 无重复；核对官方公告与领投机构/媒体报道 |
| **C21** | 2026-12-02 | `commerce` | **NVIDIA 与 SpaceX 宣布太空计算合作，推出基于 Vera Rubin 与 Starship 的 *Kyber Galaxy* 轨道 AI 数据中心架构** | 11 | 对照 `spacex-44b-nvidia-chip-financing-2026`（11/20 债务融资），本项为 12/2 官方硬件/发射架构合作发布 |

## 3. 观察池 `watch`（初筛 7–9 分，暂不默认入 Confirm）
- **Aikido Security 3.7 亿美元 C 轮（估值 40 亿美元，12/3）** & **DatologyAI 1 亿美元 B 轮（估值 10 亿美元，12/7）**（常规大额融资，若用户希望一并纳入可加入）
- **Meta FAIR 开源 Mini-Frontier-Lab（12 月）**（29 项 LLM 训练代理基准，前沿代理基准通过率 3.4%）
- **MI6 局长 Blaise Metreweli 多哈论坛 AI 灾难风险警告** & **英国商业大臣拒绝单独立法（12 月初）**（政策表态/演讲为主）
- **哈佛商学院消费者 AI 付费率工作论文（12 月初）**（2.9% 美国消费者付费，数据截至 2026 年 4 月）
- **Microsoft MAI Transcribe 2.5（12/6）**、**Mistral Vibe 编程代理（12/5）**、**Cloudflare Clairic 开源权重（12/1）**、**OpenAI 营收/融资承压传闻（12/4）**、**美国空军 SBIR 合同引入 Agility Digit 人形机器人（12 月初）**、**高盛报告首见 AI 替代美国就业迹象（12/3）**

## 4. 已去重 / 窗口外 `skip` 项
- `aws-quick-docs-sheets-slides-2026`（11/30，EA-011 已发布）
- `nuvacore-200m-series-a-2026`（11/30，EA-011 已发布）
- `anthropic-claude-code-sabotage-controversy-2026`（11/28，EA-011 已发布）
- `google-hardwaredx-datacenter-2026`（11/17，EA-011 已发布）
- `zai-glm-5-4-2026`（11/23，EA-005 已发布）
- `california-ag-openai-suit-2026`（11/16，已发布）
- 旧金山高院民间团体请求冻结前沿 AI 诉讼（11/12，窗口外）
- Calif 借助 Codex 发现 OpenJDK Java4Shell 漏洞（11/17 补丁与 CISA 警报，窗口外）
