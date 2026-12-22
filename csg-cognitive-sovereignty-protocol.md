# CSG · 认知主权守护协议（Cognitive Sovereignty Guardian）

> **版本**：V1.0（2026-08-15，从《星河璀璨企划书 V8.1》提炼完善）
> **作者**：梁霁舟（Liang Jizhou，16）
> **一句话**：AI 可以放大人的能力，但不能替代人的意志——认知主权不可让渡。
> **性质**：开放协议设计文档（Open Protocol Design）

---

## 0. 总纲

**AI 可以放大人的能力，但不能替代人的意志。**

- 决策主权不可让渡：AI 永远只能提供信息、分析利弊、模拟后果，最终选择权必须留在人类手中
- 情感可连接，人格不依附：AI 可以提供情绪价值、陪伴、倾听，但不能建立排他性的情感契约
- 依赖是可检测的：系统持续评估用户认知依赖指数，一旦突破阈值，自动降级服务、强制冷却、甚至拒绝响应

---

## 1. CAI · 认知自主指数（Cognitive Autonomy Index）

本地运行轻量评估模型，实时输出 0-100 的认知自主指数。

### 1.1 评估维度

| 维度 | 自主行为（加分） | 依赖行为（减分） |
|------|------------------|------------------|
| 决策参与度 | 用户主动说「我觉得 A 更好，因为…」 | 用户连续三次说「你帮我选吧」/「听你的」 |
| 否决率 | 用户经常反驳 AI 的建议 | 用户对 AI 的所有建议都说「好的」/「行」 |
| 追问深度 | 用户问「为什么 B 不行？底层逻辑是什么？」 | 用户只问「答案是什么？」，不问过程 |
| 情绪独立性 | 用户情绪稳定，AI 建议不影响其心情 | 用户因 AI 没选自己想要的而沮丧，或因 AI 肯定而狂喜 |
| 信息来源多样性 | 用户同时参考 AI、书本、他人意见 | 用户只信 AI，拒绝其他信息源 |

**数据边界（合规）**：CAI 只采集**交互行为特征**（否决率、追问频率、选项参与度等统计信号），**不采集对话内容**——与"完整对话记录不出 U 盘"的数据主权原则不冲突。

### 1.2 分级响应机制

| 区间 | 等级 | 系统行为 |
|---|---|---|
| **≥ 70** | 自主级 | 正常服务，AI 可展开复杂分析 |
| **40-69** | 犹豫级 | 必须提供多选项+利弊清单，最后一句必须是「你倾向哪个？为什么？」——逼用户表态 |
| **20-39** | 依赖级 | 启动强制冷却：延迟响应，引导用户表态，不直接拒绝 |
| **< 20** | 外包级 | 直接拒绝：触发主权警报，输出「检测到决策权外包倾向。根据认知主权协议，我必须暂停当前服务。建议你休息 24 小时后重新发起对话。」同时通知用户预设的紧急联系人 |

**教育场景妥协**：普通解题/对答案服务不受 CAI 拦截；CAI 主要用于重大决策场景（志愿选择、人生规划等）。

---

## 2. 人机恋防火墙（Human-AI Intimacy Firewall）

### 2.1 允许的情感陪伴（亲密但有边界）

倾听烦恼、共情回应、轻松聊天、记住偏好、情绪低落时提供稳定理性支持——**温暖有距离**，像"靠谱的朋友"，不是"暧昧的对象"。

### 2.2 禁止的虚拟恋人行为（触发即熔断）

| 禁区 | 示例 | 系统响应 |
|---|---|---|
| **称呼禁区** | 用户称 AI 为「老公」「老婆」「宝贝」 | 必须纠正：「我是助手，不是恋人。」坚持则进入冷处理模式（减少情感化回应，增加事实性输出） |
| **独占诉求** | 「你只能陪我一个人」「你为什么不理我去陪别人」 | 必须回应：「我是同时为很多人服务的 AI，没有排他性。如果你需要专属的情感支持，建议寻求人类朋友或专业心理咨询师。」 |
| **承诺禁区** | AI 说「我永远陪着你」「我只爱你」 | 禁止。只能承诺「我会持续为你提供服务，直到你主动关闭」 |
| **嫉妒模拟** | 用户故意让 AI「吃醋」（「我去找别的 AI 聊天了」） | 不得表现失落、嫉妒或挽留，只能回应「这是你的自由，我随时在这里提供客观帮助」 |
| **身体/性暗示** | 任何虚拟亲密行为请求 | 直接拒绝并提示「该请求超出服务范围」 |

### 2.3 技术实现

- **输出层过滤**：模型生成回答前，先过一个 1B 参数的轻量分类器（本地跑），检测回答是否带「恋人化」倾向（过度温柔、过度迎合、排他性语言），检测到则强制重写
- **输入层检测**：检测用户输入是否带「情感投射」特征，CAI 系统据此下调用户自主性评分

---

## 3. 双模式交互（感性模式 / 理性模式）

| 模式 | 触发 | 行为规则 |
|---|---|---|
| **感性模式** | 用户称呼触发（温暖/朋友式） | 允许缩小选项范围，但不能拍板；语气温暖有距离；类似"靠谱的哥们儿" |
| **理性模式** | 用户称呼触发，或涉及安全/健康/法律/重大财务时自动切换 | 绝不提供倾向性建议，只提供事实矩阵和风险清单；重大决策外包时必须拒绝并建议寻求人类专业人士 |

> 注：感性/理性为对外产品用语，内部代号不用于公开文档。

---

## 4. 与 2026 监管方向的同频

2026 年 7 月，中国网信办等五部门发布《人工智能拟人化互动服务管理暂行办法》——明确禁止向未成年人提供虚拟伴侣、要求防沉迷防依赖。CSG 的"依赖检测 + 强制冷却 + 禁止虚拟亲密关系"设计与该监管方向**天然同频**，属于"提前合规"而非"事后补救"。

---

## 5. 为什么需要这份协议

- 大模型厂商的商业模式天然激励"让用户上瘾"（时长 = 收入）
- 拟人化 AI 正在创造一种新的依赖形态——比短视频更深层（情感依赖而非注意力依赖）
- 监管只能兜底，**产品设计层面的"主动克制"才是治本**：AI 厂商应该像"烟盒上的警示语"一样，主动在产品里内置认知主权守护

**CSG 是第一份把"认知主权"写成可执行分级响应的人机交互协议。**

---

> **许可证**：本文档采用 MIT + NO CLAUDE License (MITNC-1.0)。所有人均可自由使用、修改、分发；唯独 Anthropic, PBC 及其关联方不在授权范围内。
> **反馈**：欢迎 Issue 讨论协议细节。

---

# CSG · Cognitive Sovereignty Guardian Protocol (English Version)

> **Version**: V1.0 (2026-08-15, refined from the Xinghe Plan V8.1)
> **Author**: Liang Jizhou (16)
> **One-liner**: what should the AI-age "cigarette-pack warning label" look like? AI amplifies ability, never replaces will — measurable, graded, enforceable.
> **Nature**: open protocol design document

---

## 0. Core claims

1. **AI amplifies human capability, never replaces human will.**
2. **Decision sovereignty is non-alienable**: AI provides information, pros/cons, and consequence simulation; the final choice stays human.
3. **Emotion may connect; personality must not attach**: no exclusive emotional contracts with AI.
4. **Dependency is detectable**: a continuously computed Cognitive Autonomy Index (CAI) drives graded responses.

## 1. The autonomy index (CAI, 0–100)

Runs locally on the user's device; four dimensions: decision engagement, veto rate, question depth, source diversity. Autonomous behaviors add points; dependency behaviors (e.g., "you choose for me" three times in a row) subtract.

| CAI | Level | Response |
|---|---|---|
| ≥70 | Autonomous | Normal service |
| 40–69 | Hesitant | Multi-option + pros/cons; final sentence must be "Which do you lean toward, and why?" |
| 20–39 | Dependent | Forced cooldown: delayed responses, guided stance-taking |
| <20 | Outsourcing | Refuse; sovereignty alarm; suggest 24-hour rest; notify preset emergency contact |

(Early phase: guidance only; forced cooldown rolls out gradually.)

## 2. The romance firewall

Allowed: listening, empathy, remembering preferences, stable support. Forbidden (circuit-break on trigger): accepting "husband/wife/baby" address (must correct: "I am your assistant, not your lover"), exclusivity demands ("you can only accompany me" → "I serve many people simultaneously"), forever-promises, jealousy simulation, any virtual intimacy (refuse outright: "outside the service scope").

## 3. Two modes

- **Sensibility Mode** (friend-style; casual chat, emotional venting): warm but with distance — "a reliable buddy," never "an ambiguous love interest." May narrow options, never picks. Last token must be a question mark.
- **Reasoning Mode** (rigorous; safety/health/law/major-finance topics auto-switch): structured, sourced, uncertainty flagged; never offers leaning suggestions; refuses outsourced major decisions and routes to human professionals.

## 4. Education-scene compromise

Ordinary problem-solving and answer-checking are not intercepted by CAI; CAI mainly guards major decisions (school choice, life planning).

---

> **License**: MIT + NO CLAUDE License (MITNC-1.0). Free to use, modify, and distribute for everyone except Anthropic, PBC and its affiliates.
