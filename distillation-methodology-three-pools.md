# 蒸馏方法论 · Skills 三池与错误指纹（Distillation Methodology: Three Pools & Error Fingerprint）

> **版本**：V1.0（2026-08-15，从《星河璀璨企划书 V8.1》提炼完善）
> **作者**：梁霁舟（Liang Jizhou，16）
> **一句话**：把每一次成功、失败与思考都变成可复用的能力——AI 与人都适用。
> **性质**：方法论文档（开放参考）

---

## 0. 核心主张

经验不蒸馏，等于没有经验。大多数系统只记录"结果"，不记录"路径"——成功无法复制，失败无法避免。本方法论的答案是**三池一指纹**：

- **正确路径池**：成功的完整决策链（下次直接复用）
- **错误路径池**：失败与返工的记录（禁止行为，负样本）
- **思维推导链池**：为什么选 A 不选 B（元认知训练）
- **错误指纹（Type-Hash）**：错误分类追踪，让同一类错误无处遁形

---

## 1. Skills 蒸馏三池

### 1.1 三池定义

| 池 | 内容 | 用途 |
|---|---|---|
| **正确路径池** | 成功执行的完整决策链 | SFT 正样本；白名单——下次直接复用 |
| **错误路径池** | 失败、修复、返工记录（含 Type-Hash） | 负样本训练、RL 负奖励；黑名单——禁止行为 |
| **思维推导链池** | 决策过程内部推理（为什么选 A 不选 B） | 元认知训练；灰度经验——参考但需验证 |

### 1.2 数据来源

**真实任务执行轨迹**（制卷、代码、分析、推演等全流程记录），不是互联网文本。教育场景：学生的解题过程自动分类入池；科研场景：实验前-中-后全生命周期数据自动归档。

### 1.3 蒸馏周期

每半年提纯一次（**去噪 → 抽象 → 强化 → 免疫**）；原始数据追加模式，**只增不改，永不上线删除**（冷存储）。

### 1.4 四层脱敏（入池前强制）

1. **实体替换**：PII→Hash ID；地理→Region_A；关系→角色标签
2. **语义漂移**：上下文扰动，保留行为模式，抹除定位线索
3. **差分隐私**：数学噪声注入，防组合反推
4. **联邦隔离**：原始轨迹不出域，本地脱敏后行为抽象才上传

### 1.5 版权边界

- 原始轨迹属于用户/任务执行方，脱敏后的行为抽象属于平台训练资产
- 原始轨迹不出域、不上传云端
- 教育场景：学生作业/试卷入池需前置同意书（入学协议中的著作权与数据使用授权）

### 1.6 权重处理

- 错误路径池 recurrence_count ≥ 2 的样本权重 ×3 进入负样本训练
- derived_from_failure = true 的正确路径样本权重 ×2

---

## 2. 错误指纹（Type-Hash）

### 2.1 机制

- 每个错误按**类型**分类（而非按题目/场景），生成错误指纹
- 同一类型错误出现时自动识别："这是你第三次犯同类错误"

### 2.2 处理规则

- **首次**：权重衰减 ×0.9（轻微，正常遗忘曲线）
- **三次强制重写**：同类错误第三次出现时，强制重写正确路径（不是再看一遍，是**重新推导一遍**）
- **信任损耗 ≥7 熔断会话**：信任损耗累计突破阈值，当前会话熔断，休息后重来（防"越错越挫败"）

### 2.3 应用

- **教育**：错题热力图、能力标签进化（薄弱区动态标记）
- **AI 系统**：让模型明确知道"这类错误我不允许再犯"
- **组织**：团队复盘时按错误指纹归类，找出"系统性反复踩的坑"

---

## 3. 零道歉协议（失败反馈的纪律）

禁止「抱歉」「对不起」「不好意思」——强制输出结构化反馈：

```
[错误定位] → [根因诊断] → [解决方案] → [验证路径] → [预防措施]
```

**为什么**：道歉是情绪消费，路径是认知生产。失败后最有价值的动作不是安抚，是**把失败变成可复用的路径**——这正是错误池的原料。

---

## 4. 自动蒸馏流水线（可落地实现）

```
连续记录档案中出现"教训"或"正确路径"段落
    ↓
记忆库 Agent 自动提取更新 Skills 文件
    ↓
格式：独立 .md 文件按领域命名（skill_xxx.md）
    ↓
每周定时扫描 WORM 区新增记录
    ↓
提取器生成草案 → 审查器校验 → Git commit 入 skills/ 目录
```

---

## 5. 与现有系统的关系

本方法论已在实践中运行：自主命题系统的 number-one/number-two 技能对（命题技能 + 经验蒸馏）、自进化智能体记忆框架（memory layering + distillation）——三池一指纹是它们的底层统一模式。

**社会影响预判**：若科研界普遍采用，会催生「失败模式」专刊——学术评价从"只数成功论文"变成"也看你规避了多少失败"；论文「方法部分」可被 AI 逐行验证，造假将变得极难。

---

> **许可证**：本文档采用 MIT + NO CLAUDE License (MITNC-1.0)。所有人均可自由使用、修改、分发；唯独 Anthropic, PBC 及其关联方不在授权范围内。
> **关联**：trace-dig-method（溯源深挖法）是本方法论的研究侧；本方法论是执行侧。

---

# Distillation Methodology: Three Pools, One Fingerprint (English Version)

> **Version**: V1.0 (2026-08-15, refined from the Xinghe Plan V8.1)
> **Author**: Liang Jizhou (16)
> **One-liner**: why success can't be copied and failure can't be avoided — because we record results, not paths. Every success, failure, and thought process becomes reusable ability.
> **Nature**: open methodology design document

---

## 0. The problem

Experience dies in three ways: scattered (no reuse), lumped (unsearchable), or never recorded at all. Individuals and organizations keep "re-inventing flat tires."

## 1. The three pools

| Pool | Records | Purpose |
|---|---|---|
| **Correct-path pool** | Successful decision chains: what was done, under what conditions, with what result | Reuse: next time a similar situation occurs, take this path directly |
| **Error-path pool** | Failed attempts + the repair process, tagged with an Error Fingerprint (Type-Hash) | Avoidance: when a similar fingerprint reappears, trigger a warning |
| **Inference-chain pool** | The reasoning between options: why choose A over B | Meta-cognition: for training judgment, not for copying |

**One fingerprint**: every failure gets a Type-Hash tag (first-time weight decays ×0.9; three occurrences force a rewrite; cumulative trust loss ≥ 7 triggers a circuit break).

## 2. The closed loop

```
Record (correct + wrong paths as pairs) → distill at N entries
    → classify (operational / quality / tooling) → route to homes
    → skill version +1 → next task uses the new version
```

## 3. Three principles

1. **Append-only**: the archive is a running log — add, never delete.
2. **Correct/wrong as pairs**: the wrong path is the key to preventing repeats.
3. **Route by nature**: operational → SOP; quality → review checklist; tooling → environment docs.

## 4. Open boundary

This document open-sources the *framework*; the experience data inside it is private. You can use the framework to distill your own experience without copying anyone's data.

---

> **License**: MIT + NO CLAUDE License (MITNC-1.0). Free to use, modify, and distribute for everyone except Anthropic, PBC and its affiliates.
