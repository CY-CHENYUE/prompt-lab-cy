# 2026 提示词工程业界共识（调研归档）

> 本文是 prompt-lab-cy 的 first principles 依据。SKILL.md 已内置核心结论；本文是给好奇心强的用户准备的"为什么这样做"完整证据。
>
> 多源调研于 2026-05-25 完成，来源覆盖 Andrej Karpathy / Ethan Mollick / Logan Kilpatrick / Riley Goodside（X）+ Anthropic 官方 metaprompt cookbook + prompt-master / prompt-architect（GitHub 标杆 skill）+ Linux Foundation AGENTS.md 标准 + TACL 论文。2026-06-12 扩充第九节（执行型任务与执行契约）。

---

## 一、范式转移：Prompt Engineering → Context Engineering

**Andrej Karpathy 在 X 上定调**（[原推](https://x.com/karpathy/status/1937902205765607626)）：

> "+1 for 'context engineering' over 'prompt engineering'. Context engineering is the delicate art and science of filling the context window with just the right information for the next step."

**含义**：写好提示词的 70% 功夫在"决定 context 里放什么"，不在"怎么措辞"。

---

## 二、大 V 共识（X / 演讲 / 论文）

| 人物 | 身份 | 核心观点 |
|---|---|---|
| **Andrej Karpathy** | OpenAI 创始团队 / 前 Tesla AI 负责人 | Context engineering > prompt engineering |
| **Ethan Mollick** | Wharton 教授 / AI 应用大 V | 「Best prompters can't code—they **teach** the AI」「**You can also just ask the AI to prompt you**」 |
| **Logan Kilpatrick** | 前 OpenAI / 现 Google AI Studio | 「Prompting AI = effective communication with humans」，不要神秘化。底层技能是 reading / writing / speaking |
| **Riley Goodside** | Scale AI Staff Prompt Engineer（世界第一个 prompt engineer 职位） | 「**Use this format in your response**」仍是 #1 技巧。Format specification > persona stacking |

**关键洞察**：
- Mollick 的「ask the AI to prompt you」直接验证了**主动问询是被用户欢迎的**，不是负担
- Logan 把 prompt engineering 拉回到「有效沟通」这个本质 —— 不要被术语迷惑
- Riley 持续强调「format spec」比花哨技巧重要

---

## 三、Anthropic 官方 metaprompt 的真实结构（最重要参考）

[Anthropic cookbook](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/metaprompt.ipynb) 里的 `metaprompt.ipynb` 是**官方亲手写的"从任务描述生成提示词"的元提示词**，跟我们的 skill 做的是完全同一件事。它的设计原则：

### 1. **Multi-shot examples 主导**（不是规则手册）

「The Metaprompt is a long multi-shot prompt filled with **half a dozen examples** of good prompts for solving various tasks. These examples help Claude to write a good prompt for your task.」

**含义**：写一个用来"生成提示词"的 meta prompt 时，**范例的数量和质量 > 规则的数量**。AI 模仿范例的概率远高于遵守规则。

### 2. **三段式输出结构**

Anthropic metaprompt 生成的内容固定有三段：

1. **`<Inputs>`** —— 先声明输入变量名（不是具体内容）
2. **`<Instructions Structure>`** —— **先规划结构再写指令**（Plan before write）
3. **`<Instructions>`** —— 最后才写实际指令

### 3. **Input-before-Direction 物理布局原则**

Anthropic 官方原话：

> "Input variables expected to take on **lengthy values** should come **BEFORE** directions on what to do with them."

**含义**：长输入数据要放在指令之**前**，让模型生成前最后一眼看到的是 directive（短小、关键），而不是被大块 input 数据淹没。

**实战布局**：
```
# 任务（顶 - 最高 attention）
# 背景 / 约束 / 示例（中间，参考资料）
# 输入数据（长，让模型完整读取）
# 输出指令（底，紧贴生成位置 - 次高 attention）
```

这和 Lost-in-the-Middle 原则**不矛盾**，是补充：
- Lost-in-the-Middle 说**关键指令**放头尾
- Anthropic 说**长输入数据**要在指令之**前**
- 综合：任务说明在头部（最重要的"是什么"），输出指令在尾部（最关键的"怎么输出"），长输入夹在两者之间

---

## 四、prompt-master 标杆设计（GitHub 上的对标 Skill）

[prompt-master by nidhinjs](https://github.com/nidhinjs/prompt-master) 是 GitHub 上最相关的同类 Claude Skill，slogan：

> "Most prompt generators make prompts longer. This skill makes them sharper."

> "The best prompt is not the longest. It's the one where every word is load-bearing."

### 设计核心

1. **9 维度 Intent Extraction**（silently）：
   - task, input, output, constraints, context, audience, memory, success criteria, examples
2. **Clarifying Questions**：「**Max 3 if critical info missing, never more**」
3. **Tool Detection + Silent Routing**：检测目标 AI 模型，但 routes silently（用户看不到框架名）
4. **Internal templates**：13 个内部模板，按场景选
5. **Token Audit**：strip non-functional language

### 我们借鉴的关键点

| prompt-master 设计 | 我们的应用 |
|---|---|
| 9 维度 intent extraction | SKILL.md 的「9 维度 checklist」 |
| Max 3 clarifying questions | 「阶段 3 上限 ≤3 问，回数字即可」 |
| Silent routing | 我们不暴露"5 属性 / 范例编号"等内部概念给用户 |
| Token Audit | 「最小可用」原则，反对 persona stacking |

---

## 五、prompt-architect 借鉴点

[prompt-architect by ckelsoe](https://github.com/ckelsoe/prompt-architect) 是另一个标杆 Skill，主打"vague → structured"。

### 关键设计

- **5 quality dimensions evaluation**（clarity / specificity / context / completeness / structure）
- **Framework recommendation**：用 AI 推荐 7 个框架（CO-STAR / RISEN / RISE / TIDD-EC / RTF / CoT / CoD）
- **Guided dialogue**：交互式澄清（不一次问完）

我们借鉴：**guided dialogue 思想**（但用一次性 ≤3 问替代多轮交互，降低延迟）。

---

## 六、跨厂商标准：AGENTS.md（2025-12 → Linux Foundation）

**2026 行业实际走向最关键的信号**：

- **诞生**：OpenAI 2025-08 为 Codex CLI 原创
- **采纳**：Anthropic Claude Code 等多家工具适配
- **治理**：2025-12 捐给 Linux Foundation Agentic AI Foundation
- **规模**：6 万+ 开源仓库采用
- **格式**：纯 Markdown + H2 sections + **「use whatever headings make sense」**

**含义**：跨厂商一致选了 Markdown + 灵活 headings，这是行业用脚投票的结果。我们的 spec 模板默认 Markdown 不是个人偏好，是 vendor-neutral 标准。

---

## 七、好提示词的 5 个本质属性（self-check 用，不是必填栏）

经多源交叉验证，2026 共识的本质属性 —— SKILL.md 用作输出前的质量标尺：

### 1. Specific（明确）
- 消除歧义。可量化、可验证。
- ✓ "5 bullets, each ≤15 words" / ✗ "be concise"

### 2. Complete Context（完整背景）
- 模型独立工作所需信息齐全
- Karpathy context engineering 核心

### 3. Output Contract（输出契约）= 2026 #1 Best Practice
- Format / Length / Required sections / Uncertainty handling
- Simon Willison 形容：「管理实习生 — 把 spec 写清楚」

### 4. Critical-at-Edges（首尾置顶）
- 关键指令在头尾，绝对不放中间
- **Lost-in-the-Middle 是 transformer 架构物理事实**
- 2026 新研究：U 型 attention 在模型初始化时就已存在
- 所有主流 LLM（LLaMA / Mistral / Qwen / Claude / GPT / Gemini）都有

### 5. Minimum Viable（最小可用）
- 写到刚够用即停。不堆砌。
- 2026 实测甜区：150-300 字
- Anthropic Context Rot 现象：token 越多，关键信息越被淹没

---

## 八、API 参数 vs 提示词

2026 共识：以下参数应该通过 API 调用层传，**不要写在提示词里**：

| 参数 | 作用 | 提供方 |
|---|---|---|
| `text.verbosity` | 控制输出长度 | OpenAI GPT-5.x |
| `reasoning_effort` | 控制推理深度 | OpenAI o3 / GPT-5.x |
| `budget_tokens` | Extended thinking 推理 token 上限 | Anthropic Claude |
| `thinking` | 启用 extended thinking | Anthropic Claude |
| Deep Think 开关 | 启用深度推理 | Google Gemini 2.5 |

提示词里写"请回答简短一些 / 请详细推理"是无效的或会被忽略。

---

## 九、任务形态三分：One-shot / 批量 / 执行型（2026 新维度）

2026 一个 prompt 的运行模式分三类：

| 模式 | 特征 | 必须含 |
|---|---|---|
| **One-shot 生成** | 产一段内容即结束 | task / input / output / 基本 directive |
| **批量处理** | 多条输入一次跑完 | + **stopping rules** / 异常处理（SKILL.md 范例 4） |
| **执行型 agent** | 自主改文件 / 跑命令 / 多轮迭代 | + **执行契约**：验证证据 / 写入边界 / 迭代策略 / 完成+暂停条件（SKILL.md 范例 5） |

**为什么执行型必须带执行契约**：会动手的 agent 拿到的不是"一段要生成的内容"，而是"一段无人盯着的自主工作时间"。spec 里少任何一件护栏，agent 就只能自己即兴定义——

- 少**验证**：它自己宣布"做完了"，没有证据
- 少**边界**：它可能顺手重构无关文件、动到不该动的配置
- 少**迭代上限**：失败后无新证据地反复重试，烧时间烧 token
- 少**完成+暂停**：不知道何时该停，也不知道何时该把高风险决定交还给人

契约四件套与三段式的关系：结果定义本来就在 `# 任务` 段，红线本来就在 constraints 维度，所以契约只补真正缺的四件——**验证**（怎么证明做完）/ **边界**（只许动哪）/ **迭代**（失败怎么办、几轮封顶）/ **完成+暂停**（何时停、何时问人）。

配套三条设计纪律（融进流程，不另起格式）：

1. **小事自己定、大事停下问**：答案会改变成本 / 风险 / 方向 / 归属的才问用户（阶段 2 问询试金石）；凭证 / 付费 / 生产数据 / 不可逆操作直接写进暂停条件
2. **模糊形容词拆成验收证据**："高级 / 专业 / 有质感"对 agent 是噪音，拆成截图对照 / 检查命令 / 走通流程才可执行
3. **先摸底再动手**：陌生 / 专业领域让 agent 先读项目文档与现有约定，确认现状再改，不许凭想象定规则

---

## 十、引用资料

### 大 V 原文
- [Andrej Karpathy on X · Context Engineering](https://x.com/karpathy/status/1937902205765607626)
- [Ethan Mollick on X · "Ask AI to prompt you"](https://x.com/emollick/status/1646150736651202563)
- [Logan Kilpatrick on X · "Prompting = communication"](https://x.com/OfficialLoganK/status/1740099060357374356)
- [Riley Goodside · The Gradient interview](https://thegradientpub.substack.com/p/riley-goodside-the-art-and-craft)
- [Simon Willison · prompt engineering](https://simonwillison.net/tags/prompt-engineering/)
- [Simon Willison · Engineering practices for coding agents](https://www.youtube.com/watch?v=owmJyKVu5f8)

### 官方文档
- [Anthropic · Metaprompt Cookbook (ipynb)](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/metaprompt.ipynb)
- [Anthropic · Prompt Generator (Console)](https://www.anthropic.com/news/prompt-generator)
- [Anthropic · XML Tags Guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags)
- [OpenAI · GPT-5 Prompting Guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide)
- [OpenAI · GPT-5.5 Outcome-First Guide](https://simonwillison.net/2026/apr/25/gpt-5-5-prompting-guide/)
- [Google · Gemini Prompt Design Strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)

### 标杆 Skills
- [prompt-master · GitHub (nidhinjs)](https://github.com/nidhinjs/prompt-master)
- [prompt-master/SKILL.md](https://github.com/nidhinjs/prompt-master/blob/main/SKILL.md)
- [prompt-architect · GitHub (ckelsoe)](https://github.com/ckelsoe/prompt-architect)

### 跨厂商标准
- [AGENTS.md · 官方 spec](https://agents.md/)
- [AGENTS.md · OpenAI Codex Guide](https://developers.openai.com/codex/guides/agents-md)

### 论文 / 研究
- [Lost in the Middle · TACL Paper · MIT Press](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long)
- [Lost in the Middle at Birth · 2026 RoPE 新研究](https://arxiv.org/pdf/2603.10123)
- [Meta-Prompting · arxiv 2401.12954](https://arxiv.org/pdf/2401.12954)
- [Context Engineering Handbook · GitHub](https://github.com/davidkimai/Context-Engineering)
