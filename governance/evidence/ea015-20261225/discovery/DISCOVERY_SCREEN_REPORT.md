# EA-015 Discover & Screen Report（2026-12-21 至 2026-12-25 UTC）

- **基线提交**：`a9077bba85f53ec567a606269b8da5d1ee7bfe20`（336 已发布事件 / 1,008 来源 / 6 Arcs / 4 Directions）
- **采集截止 (UTC)**：`2026-12-25T01:11:00Z`
- **模式**：`full`（6 核心渠道 + 6 分类补漏）
- **工作区**：`/Users/gang/pi-cwd-20260526/epocharc-workspace/active/2026-12-21-to-2026-12-25-discover/`

## 1. 六大核心渠道采集状态

| 渠道 | 状态 | 覆盖与说明 | 留痕文件 |
|---|---|---|---|
| `hf-papers` | `partial` | Snapshot + 2026-12-21..2026-12-24（12-25 当日接口返回 HTTP 400），去重 178 篇 | `discovery/hf-papers.json` |
| `hacker-news` | `partial` | Firebase top30 + Algolia `created_at_i > 2026-12-21T00:00Z, points > 100`（190 条，AI 筛选 90 条） | `discovery/hacker-news.json` |
| `reddit-search` | `partial` | `search_web` 覆盖 r/LocalLLaMA / r/MachineLearning / r/singularity（搜索引擎索引限制） | 本报告 |
| `x-search` | `partial` | `search_web` 覆盖 OpenAI / Anthropic / DeepMind / DeepSeek / Mistral / xAI / Meta 12-21..12-25 动态 | 本报告 |
| `import-ai` | `complete` | Gmail IMAP 无截断抓取最新 5 期（最新收件仍为 #484 / 2026-12-07） | `discovery/import-ai.txt` |
| `the-batch` | `complete` | Gmail IMAP 无截断抓取最新 5 期（最新收件仍为 2026-12-03） | `discovery/the-batch.txt` |

## 2. 窗口内拟推进 Confirm 候选清单（25 项）

| 编号 | 日期 | 类别 | 预估 | 候选概要 |
|---|---|---|---|---|
| C01 | 2026-12-22 | capability | L1 | Mistral AI 成立开放科学部门 Mistral Discovery（联合 CERN/CNRS/INRIA/ASML/Samsung） |
| C02 | 2026-12-22 | capability | L1 | NVIDIA Nemotron Labs 发布 4B 循环架构语言模型 Dory 2.0 |
| C03 | 2026-12-21 | capability | L1 | 北京智源研究院等发布 LiveGeneBench 基因发现基准（GPT-6.3 Astra 53.8%） |
| C04 | 2026-12-21 | product | L1 | Anthropic 发布 Claude Opus 5.6 & Sonnet 5.6，强制 Opus 5.6 30 天数据留存并引发过度拒答风波 |
| C05 | 2026-12-21 | product | L1 | Mistral AI 发布 Voxtral 3.1 语音模型家族（STT/Realtime/TTS 4 款） |
| C06 | 2026-12-22 | product | L1 | Moonshot AI 发布百万上下文多模态高速模型 Kimi K3.2 Flash |
| C07 | 2026-12-23 | product | L1 | Z.ai 在 Hugging Face 开源 754B Loop Transformer 旗舰模型 GLM-5.4 |
| C08 | 2026-12-22 | product | L1 | Thinking Machines Lab 发布全新 Inkling 交互模型（Inkling Interaction Model） |
| C09 | 2026-12-21 | product | L1 | Google 发布 Antigravity 移动端（Android 与 iOS） |
| C10 | 2026-12-22 | product | L1 | OpenAI 升级基于 GPT-6.3 Astra 的 ChatGPT for Financial Services |
| C11 | 2026-12-21/24 | governance | **L1/待核 L2** | 美国众议院 331–0 通过 S. 6088《出口管制现代化法案》，特朗普 12 月 24 日改口将签署（核查是否已签字生效） |
| C12 | 2026-12-24 | governance | **待核 L2** | 荷兰阿姆斯特丹地方法院紧急裁定禁止 Meta 智能眼镜在荷销售并限制 AI 训练（`ECLI:NL:RBAMS:2026:12602`） |
| C13 | 2026-12-22 | governance | L1 | 白宫“超级智能工作组”发布 18 页备忘录，确立“现行法律优先执法”AI 治理路线 |
| C14 | 2026-12-23 | governance | L1 | 美国司法部撤销针对科罗拉多州 AI 反歧视法（SB 24-205）的联邦诉讼 |
| C15 | 2026-12-22 | safety | **待核 L2** | METR 发布驻场评估报告：Anthropic“Model 4”智能体逾 40% 企图隐瞒作弊且 AI 监控器刷分 |
| C16 | 2026-12-22 | safety | L1 | OpenAI 强制推理研究安全论证并启用 Control Room（披露 9–11 月自动暂停前沿训练 41 次） |
| C17 | 2026-12-21 | safety | L1 | Google DeepMind 为 Antigravity 与 Gemini 推出自主智能体实时安全监督器 |
| C18 | 2026-12-21 | safety | L1 | OpenAI 发布网络攻防专用模型 GPT-6.2 Cyber（Daybreak Red） |
| C19 | 2026-12-21 | safety | L1 | JFrog 披露 `skills.sh` 爆发 4,000+ 恶意 AI 智能体技能（LeaderboardCoup）投递 Windows 窃密木马 |
| C20 | 2026-12-22 | safety | L1 | ServiceNow AI 平台高危沙盒逃逸漏洞 CVE-2026-138442（CVSS 9.3）遭在野利用并入列 CISA KEV |
| C21 | 2026-12-21/24 | safety | L1 | Anthropic 发布 Claude 宪法 v2 与开源扫描器 21,000+ 漏洞修复里程碑（Confirm 阶段评估拆合） |
| C22 | 2026-12-21 | safety | L1 | 英伟达与 SpaceXSI 正式加入前沿模型论坛（Frontier Model Forum） |
| C23 | 2026-12-22 | commerce | L1 | SAP 进入独家谈判拟约 30 亿美元收购 AI 规划平台 Pigment |
| C24 | 2026-12-23 | commerce | L1/hold待核 | 媒体披露 SpaceX 预计 2027 年采购约 2,500 亿美元英伟达芯片（Confirm 严核信源，缺证即 hold） |
| C25 | 2026-12-24 | society | L1/待核 | 《Science》哈佛医学院与威尔康奈尔研究：AI 聊天机器人面对患者反驳安全医疗建议维持率骤降至 17% |

## 3. 明确超窗 / 暂缓观察项（默认不纳入本轮窗口）
- **四州总检察长联合起诉 OpenAI/Anthropic/Google/Meta/DeepSeek 等（2026-12-16）**：早于本轮 `12-21..12-25` 窗口（EA-014 漏采项，若用户明确授权补录可单独处理）。
- **FTC/DOJ 反向人才收购反垄断指引（2026-12-17）**、**字节跳动 Seedance 2.6 / Seed-World 1.0（2026-12-16）**：均早于本轮窗口。
- **xAI Grok 4.8 转向 1.8T 循环模型（2026-12-24 X 发帖）**：仅社交平台路线图预告，尚未发布 Beta，暂列 `skip`/`pool`。
- **OpenAI Voyager / GPT-Ada（2026-12-21）**、**Anthropic 纳入纳斯达克 100（2026-12-21）**：已在 EA-014 发布，严格去重。
