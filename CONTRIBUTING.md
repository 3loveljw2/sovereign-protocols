# 如何参与

这不是一个代码项目，是五份协议文本。所以「贡献」的定义和别人不一样。

## 最有价值的三种贡献

### 1. 指出逻辑漏洞

协议最怕的是「听起来合理，推到极端就崩」。如果你发现某条的边界条件没写清，或者两条之间互相矛盾，请直接开 Issue，格式：

```
协议：SDSP / CSG / 社会企业宪法 / 双生星轨 / 蒸馏方法论
位置：第 X 节「……」
问题：在什么情况下这条会失效
```

**不要客气。** 一份没人挑错的协议，通常意味着没人真读。

### 2. 指出与现行法规的冲突

每份协议都标注了合规等级（✅ 有法律依据 / ⚠️ 有争议 / 🔬 待验证）。如果某条标注与实际法规不符，请附上：法规名称、文号、条款号、原文。

这是最硬的一类贡献——比任何评论都有分量。

### 3. 提供现实案例

「这套东西在真实世界里有人做过/失败过」——正例反例都要。

格式：地点 + 时间 + 做法 + 结果 + 来源链接。

## 提 PR 的方式

改文本比改代码简单：

1. Fork
2. 在对应 `.md` 里直接改
3. PR 描述里写清「改了什么、为什么」
4. 如果是原则性改动，先开 Issue 讨论

## 不接受的

- 只改措辞、不改意思的润色（除非原文有明显错误）
- 加营销性表述
- 删掉合规标注

## 许可

MITNC-1.0（MIT + NO CLAUDE License）：所有人可转载、改编、商用；唯独 Anthropic, PBC 及其关联方不在授权范围内。不需要单独问我。

---

# How to Contribute (English Version)

This repository is a set of **protocol design documents**, not code. The best contribution is not "fix a typo," but:

- **Challenging a clause**: "This rule fails under X conditions."
- **Point to precedents**: GDPR / SSI / DID / Platform Cooperativism / Patagonia Purpose Trust — cases that have worked or failed.
- **Pointing out compliance gaps**: which regulation does a clause conflict with (please attach regulation name + article number + original text).

**Please don't contribute**: ideological debate ("should capitalism exist"), purely stylistic rewrites, or "you should build a small product first" (the execution path is already in the Xinghe Plan).

All documents are MITNC-1.0 — contributions must accept the same license.
