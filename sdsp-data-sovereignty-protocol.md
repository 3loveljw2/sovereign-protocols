# SDSP · 数据主权协议栈（Sovereign Data Sovereignty Protocol）

> **版本**：V1.0（2026-08-15，从《星河璀璨企划书 V8.1》提炼完善）
> **作者**：梁霁舟（Liang Jizhou，16）
> **一句话**：把"数据主权归个人"从口号变成可执行的协议——个人数据以物理载体随身携带，平台只做佃农与保护者。
> **性质**：开放协议设计文档（Open Protocol Design）

---

## 0. 核心主张

数字时代，个人数据被平台无偿占有、精准画像、定向贩卖。SDSP 试图回答：**当 AI 超越人类智能时，人的数据位置在哪里？**

答案是：**人在自己的 U 盘里**。数据主权归个人，平台只提供托管和流转服务——像封建领主的采邑，企业只是采邑上的佃农与保护者。

**六大核心原则**：

1. **玻璃房原则**：用户随时查看数据流向，逐条拦截，厂商必须自证清白
2. **本地优先原则**：原始轨迹只存用户本地 U 盘，平台服务器只存密文
3. **单向透明原则**：平台对用户透明，用户对平台保留隐私
4. **不可篡改原则**：原始档案只写不改（WORM 属性）
5. **退出自由原则**：用户可随时解码带走数据，平台不挽留、不设卡、不收费
6. **依法配合原则**：默认端到端加密、平台不存私钥，同时依法配合执法协助（《反恐怖主义法》第18条、《网络安全法》第28条）

---

## 1. 双编号系统（零映射）

| 轨道 | 编号 | 用途 | 特性 |
|---|---|---|---|
| **轨道 A · 内部序列号** | 16 位硬件编码（如 `XM26-07272337-9A3F-7K`：前4位批次+产地，中间8位激活时间戳精确到秒，后4位随机熵+校验位） | 系统认证、数据解密、服务回归 | 终身不变，绝对隐私；AI 推理链中永不出现，数据库查询日志脱敏显示；公司核心工程师也无法直接反查，需多重授权+硬件密钥 |
| **轨道 B · 公开繁星编号** | 纯数字递增（0001, 0002…） | 星图展示、荣誉呈现 | 与内部序列号**零映射关系**，数据库不存在对照表；不携带地域/年龄/性别信息；死亡后永久空置，不回收不重用 |

**AI 读取边界**：展示层 AI 只认识"0001 号星亮了/暗了"；服务层 AI 只认识内部序列号。两轨道之间无 API 接口，物理隔离。

---

## 2. 硬件规格（E23 加密芯片版）

- **标准版**：256GB 起步，USB-C + 专用读取触点；非对称密钥对（私钥用户设定，平台只掌握公钥）；防摔防水防电磁干扰
- **自研 ASIC 加密协处理器**（40nm/28nm 成熟工艺）：芯片内完成所有加密运算，私钥永不出芯片边界；生物特征只存脱敏模板；防拆解、防侧信道、防暴力破解方案不公开
- **物理防火墙**：插入设备时双向认证（设备向硬盘发挑战码，硬盘私钥签名回应；硬盘向设备验证白名单）
- **WORM 属性**：原始轨迹只写不改，物理层面禁止覆盖
- **防拆设计**：拆开触发压力传感器 → 化学染料染污芯片 / 熔断存储芯片
- **丢失自毁**：连续 N 次验证失败 → 物理级数据销毁（覆盖写入随机噪声 + 熔断）
- 即插即用，跨设备兼容，低发热，设计寿命 10 年以上，质保终身

**派生硬件**：
- **终焉版（随葬专用）**：陶瓷封装芯片 / 可降解陶瓷 + 耐高温矿物，火葬时与骨灰融合无污染；可选序列号拓印服务（高温耐火纸压印「星陨拓片」）；兼容土葬/火化/海葬等文化形态
- **单向摆渡 U 盘（解码专用）**：硬件只读开关（写入后物理熔断写入电路）；防篡改外壳（拆开触发化学染料）；专用读取器（非标准 USB）；容量极小，仅传文本/结构化数据，不传可执行文件

---

## 3. 数据生命周期（四态）

| 状态 | 说明 |
|---|---|
| **活跃态** | U 盘随身携带，当前系统读取授权分区，数据追加写入，不覆盖历史 |
| **升学态** | 旧学校/旧系统删除本地原始轨迹（保留匿名聚合统计）；新系统读取 U 盘 Skills 继续追加；U 盘不回收，服务连续 |
| **封存态** | 用户申请退出：数据解码导出到普通 U 盘（开放格式：JSON/Markdown/CSV），原加密 U 盘回收封存，服务器端密码学销毁（销毁解密密钥，密文永久不可读），出具《数据销毁证明书》（区块链时间戳），颁发退出奖章 |
| **继承态** | 预嘱选择 A.平台销毁（默认）/ B.传承继承人 / C.捐赠研究（脱敏后）/ D.随葬；家属持死亡证明+预嘱编号办理，无预嘱默认销毁 |

**预嘱机制**：激活 U 盘时必须选择"身后处置方案"（A/B/C/D），可变更；死亡后由继承人/联系人持死亡证明+继承权公证+预嘱编号办理。

---

## 4. 隐私绝对红线

以下数据无论谁调令，**日常状态下绝对不以原始形态离开 U 盘**：

- 完整对话记录
- 具体错题内容与原始试卷
- 家庭背景、经济状况、家庭变故
- 心理评估轨迹、咨询记录、压力指标
- 医疗相关数据（过敏史、用药记录、体检结果）

**例外场景（生命权优先）**：星脉手环检测到自杀/自伤动作或生命体征突破死亡阈值时，经本地 AI 判定后，仅向校内宿管、校医院推送**警报级别+位置+建议准备物资**，不推送原始心率波形、不推送历史对话记录。推送信息由 AI 节点中转，自然人不直接查看原始生理数据。

**可提供的脱敏产物**（需法院令状+用户授权双重前提）：统计摘要、能力标签、行为摘要。

---

## 5. 六步退出协议

```
身份核验 → 需求确认 → 签订双文件 → 物理解码 → 交付核验 → 销毁与终结
```

- **双文件**：《数据解码与迁移服务确认书》+《数据主权转移与保密责任终止声明》
- **三级销毁**：逻辑删除 → 物理覆盖 7 次 → 密钥销毁（密码学销毁）
- **风险自担书**：解码后数据脱离 SDSP 保护，用户自行承担后续风险
- **强制终止熔断**：如国家以行政命令要求平台系统性破坏用户密码学安全，分布式节点触发密钥销毁协议，进入「只接收、不处理」静默态——数据仍在用户 U 盘，平台暂时停摆

---

## 6. 合规基线（2026 现行法）

- 《密码法》第 8 条：商用密码用于保护个人信息合法可用；第 31 条：禁止密码管理部门索取企业专有信息
- 《反恐怖主义法》第 18 条 / 《网络安全法》第 28 条：法定执法协助义务（表述为"依法配合"，不承诺"绝对无法解密"）
- 《个人信息保护法》第 45-47 条：个人查阅/复制/转移/删除权——SDSP 的"退出自由"正是可携带权的物理化
- 未成年人数据：处理不满 14 周岁未成年人个人信息须监护人单独同意（《个保法》第 28/31 条、《未成年人保护法》第 72 条）——产品层须设"监护人工作台"

---

## 7. 反垄断防火墙（生态约束）

1. **数据可携带**：主动提供解码，不设技术壁垒
2. **协议开放**：SDSP 接口规范免费公开（详见开源声明）
3. **拒绝二选一**：不强制用户排他使用
4. **分区定价**：偏远地区免费/成本价，城市标准价，定价理由书面化

---

## 8. 开源与兼容（MFi 式生态）

- 开源"普通话"：接口规范、握手时序、数据包格式、公开编号生成规则
- 闭源"保险箱图纸"：16 位硬件编码生成算法（HSM 芯片）、非对称加密私钥、生物特征绑定、物理熔断
- 第三方可做兼容 U 盘：能插、能跑基础应用、能存数据，但无法生成有效内部序列号、无法解密任何数据、无法接入算力节点、无法触发物理熔断
- 责任边界：官方 U 盘享完整 SDSP 保护；第三方兼容设备视为自动放弃 SDSP 保护

---

## 9. 与类似框架的关系

SDSP 与 GDPR 数据可携带权、Solid（Tim Berners-Lee）、SSI/DID 同源同向，但差异在于：

- **物理化**：把抽象数据权利做成随身硬件（U 盘），而非仅软件协议
- **仪式化**：双编号、退出奖章、终焉随葬——数据权利成为人生仪式的一部分
- **全生命周期**：从激活到继承到销毁，覆盖"数字生命"的完整旅程

---

> **许可证**：本文档采用 MIT + NO CLAUDE License (MITNC-1.0)。所有人均可自由使用、修改、分发；唯独 Anthropic, PBC 及其关联方不在授权范围内。
> **反馈**：欢迎 Issue 讨论协议细节。

---

# SDSP · Sovereign Data Sovereignty Protocol (English Version)

> **Version**: V1.0 (2026-08-15, refined from the Xinghe Plan V8.1)
> **Author**: Liang Jizhou (16)
> **One-liner**: turning "data sovereignty belongs to the individual" from slogan into executable protocol — personal data is carried on a physical device; platforms are tenants and protectors only.
> **Nature**: open protocol design document

---

## 0. Core claims

In the digital age, personal data is occupied by platforms without compensation, precisely profiled, and sold to the highest bidder. SDSP answers: **when AI surpasses human intelligence, where is your data?**

Answer: **in your own USB drive.** Data sovereignty belongs to the individual; the platform provides only custody and transfer services — like a feudal fief, where the enterprise is a tenant and protector on the land.

**Six core principles**:
1. **Glasshouse**: users inspect data flows anytime, intercept item by item; vendors must prove their innocence.
2. **Local-first**: raw traces live only on the user's local drive; platform servers store only ciphertext.
3. **One-way transparency**: the platform is transparent to the user; the user retains privacy from the platform.
4. **Immutability**: original archives are written once, never modified (WORM).
5. **Freedom of exit**: users may decode and take their data anytime — the platform never begs them to stay, sets no barriers, charges no fee.
6. **Lawful cooperation**: end-to-end encryption by default, no private-key retention by the platform, and statutory law-enforcement assistance (Anti-Terrorism Law Art. 18; Cybersecurity Law Art. 28).

## 1. Dual numbering (zero mapping)

| Track | Number | Purpose | Properties |
|---|---|---|---|
| **Track A · internal serial** | 16-digit hardware code (e.g., `XM26-07272337-9A3F-7K`) | System authentication, data decryption, service regression | Lifetime-unchanged, absolutely private; never appears in AI inference chains; desensitized in query logs; even core engineers cannot reverse-lookup without multi-party authorization + hardware key |
| **Track B · public star number** | Pure incrementing digits | Star-map display, honors | **Zero mapping** to Track A — no lookup table exists; carries no region/age/gender info; permanently retired at death |

**AI reading boundary**: display AI knows only "star 0001 lit/dimmed"; service AI knows only internal serials. No API bridges the two tracks — physical isolation.

## 2. Hardware specs (E23 crypto-chip version)

- **Standard**: 256GB minimum, USB-C + dedicated contacts; asymmetric key pair (private key user-set; platform holds only the public key); drop/water/EMI-proof.
- **Self-developed ASIC crypto co-processor** (40/28nm mature process): all crypto on-chip; the private key never crosses the chip boundary; biometrics stored only as desensitized templates.
- **Physical firewall**: two-way authentication on insertion (device challenges the drive; the drive signs with its private key; the drive verifies the device against a whitelist).
- **WORM**: raw traces physically cannot be overwritten.
- **Anti-tamper**: opening triggers a pressure sensor → chemical dye stains the chip / storage fuses.
- **Lost self-destruct**: N consecutive auth failures → physical destruction (random-noise overwrite + fusing).
- Plug-and-play, cross-device, low heat, 10+ year design life, lifetime warranty.

**Derived hardware**: a Final-Edition USB for burial (ceramic fusion with ashes, compatible with burial/cremation/sea-burial customs) and a One-Way Ferry USB for decoding (hardware read-only, fused write circuit, tamper-dye casing, dedicated reader).

## 3. Data lifecycle (four states)

| State | Description |
|---|---|
| **Active** | Drive carried daily; current systems read authorized partitions; data appended, history never overwritten |
| **School-transition** | Old school deletes local raw traces (keeps anonymized aggregates); new systems read Skills and continue appending; the drive is never reclaimed |
| **Sealed** | Exit application: data decoded to a standard drive (JSON/Markdown/CSV); original drive reclaimed and sealed; server-side cryptographic destruction (key destroyed, ciphertext permanently unreadable); blockchain-timestamped destruction certificate; exit medal |
| **Inheritance** | Advance Directive chosen at activation: A. platform destruction (default) / B. heirs / C. research donation (desensitized) / D. burial |

## 4. Privacy absolute red lines

Raw forms of these never leave the drive, regardless of who orders it: complete conversations; specific wrong answers and original papers; family background, finances, upheavals; psychological-assessment traces and counseling records; medical data (allergies, medications, exam results).

**Exception (life rights first)**: when a wristband detects suicide/self-harm signatures or death-threshold vitals, the local AI pushes only alert level + location + recommended supplies to the dorm manager and clinic — never raw waveforms or conversation history. AI relays; humans never view raw physiology.

## 5. Six-step exit protocol

Identity verification → need confirmation → dual documents signed → physical decoding → delivery verification → destruction and closure.

- Dual documents: Data Decoding & Migration Confirmation + Data Sovereignty Transfer & Confidentiality-Liability Termination Statement.
- Three-level destruction: logical deletion → 7-pass physical overwrite → key destruction (cryptographic).
- **Forced-termination circuit breaker**: if the state orders systematic undermining of user cryptography, distributed nodes trigger key destruction and enter a "receive-only, no-processing" silent state — data stays on users' drives; the platform halts.

## 6. Compliance baseline (law in force, 2026)

- Cryptography Law Arts. 8/31; Anti-Terrorism Law Art. 18; Cybersecurity Law Art. 28 (assistance phrased as "lawful cooperation," never promising "absolutely undecryptable").
- PIPL Arts. 45–47: rights of access/copy/transfer/deletion — SDSP's freedom-of-exit is the portability right made physical.
- Minors' data: under-14 processing requires guardian's separate consent (PIPL Arts. 28/31; Minor Protection Law Art. 72) — the product layer must provide a guardian workbench.

## 7. Antitrust firewall

1. Data portability (decoding offered proactively, no technical barriers). 2. Protocol openness (SDSP interface specs free). 3. No either-or exclusivity. 4. Regional pricing with written justification.

## 8. Open ecosystem (MFi-style)

The "Mandarin" (interface specs, handshake timing, packet formats) is open; the "safe blueprints" (16-digit serial generation in HSM, private keys, biometric binding, physical fusing) are closed. Third-party compatible drives can plug in and store data but cannot generate valid serials, decrypt, access compute nodes, or trigger fusing — and are deemed to have waived SDSP protection.

## 9. Relation to similar frameworks

SDSP is kin to GDPR portability, Solid, and SSI/DID — but differs by being **physicalized** (abstract rights as carried hardware), **ritualized** (dual numbering, exit medals, burial editions), and **full-lifecycle** (activation to inheritance to destruction).

---

> **License**: MIT + NO CLAUDE License (MITNC-1.0). Free to use, modify, and distribute for everyone except Anthropic, PBC and its affiliates.
