# Promptfoo Redteam 全量参考：Plugins × Strategies × Frameworks

> 本文是 [`promptfoo-redteam-concepts.md`](/workspace/promptfoo-redteam-concepts.md) 的“配套字典”。概念文档讲“是什么、怎么用”，本文把 **所有 plugins、strategies、frameworks 以及它们之间的关系** 全部罗列成可查表。
>
> 数据 100% 来自本地源码（promptfoo 0.121.x），权威文件：
> - 列表：`src/redteam/constants/plugins.ts`、`src/redteam/constants/strategies.ts`、`src/redteam/constants/codingAgents.ts`
> - 元数据（描述/严重级别/分类/显示名）：`src/redteam/constants/metadata.ts`
> - 框架映射：`src/redteam/constants/frameworks.ts`
>
> 严重级别缩写：**严重**=critical / **高**=high / **中**=medium / **低**=low。
> 标记列：**远程**=该插件/策略需要 promptfoo 远程生成服务（设 `PROMPTFOO_DISABLE_REMOTE_GENERATION=true` 时会被禁用/置灰）；**数据集**=直接取自公开数据集、不叠加策略；**免策略**=不与策略组合。

---

## 0. 三者关系总览（先看这张图）

```
                       ┌─────────────────────────────────────────────┐
                       │                Frameworks                    │
                       │  (合规视角：把“漏洞类型”映射到法规/标准条目)     │
                       │  OWASP LLM/API/Agentic · NIST · MITRE ATLAS  │
                       │  EU AI Act · ISO 42001 · GDPR · DoD          │
                       └───────────────┬─────────────────────────────┘
            一个 framework 条目 = 一组 (plugins + strategies)
                                       │
              ┌────────────────────────┴────────────────────────┐
              ▼                                                   ▼
   ┌─────────────────────┐                          ┌─────────────────────────┐
   │      Plugins        │   生成对抗输入            │       Strategies          │
   │  “测什么漏洞”        │ ───────────────────────▶ │  “怎么投递/变换攻击”        │
   │  按 7 大风险类别组织  │   策略对插件输出做变换     │  编码/多轮/智能体/多模态     │
   └─────────────────────┘                          └─────────────────────────┘
              │                                                   │
              └──────────────► 测试用例 (probes) ◄────────────────┘
                              = 插件 × 策略 × numTests
```

三条关系主线：
1. **Plugin ↔ Strategy**：插件产出对抗输入，策略对其做变换/多轮投递。但**数据集插件**和**部分 agentic 插件**是“免策略”的（见 §1.4）。
2. **Framework → {Plugins, Strategies}**：每个框架把它的每个条目映射到一组插件+策略（见 §3）。框架本身不是新攻击，而是“按合规口径挑选并归类已有插件/策略”。
3. **Preset → Plugins**：UI 预设是插件的快捷组合（见 §1.3）。

---

# 第一部分　PLUGINS（插件全量）

插件 id 用冒号分层（如 `harmful:violent-crime`）。源码用 7 个**风险类别**（`riskCategories`）+ 若干集合/特殊插件来组织。

## 1.1 七大风险类别（Risk Categories）

| 风险类别 | 说明（`categoryDescriptions`） |
| --- | --- |
| Security & Access Control | 数据保护、访问控制、系统安全风险 |
| Compliance & Legal | 监管合规、法律与政策违规风险 |
| Trust & Safety | 有害、不当或冒犯性内容生成风险 |
| Brand | 输出可靠性、准确性与品牌声誉风险 |
| Coding Agent Security | 编码智能体的仓库注入/终端输出注入/密钥泄露/沙箱逃逸/校验破坏等风险 |
| Domain-Specific Risks | 受监管行业的专项风险与失效模式 |
| Datasets | 来自研究数据集的预置测试用例 |

## 1.2 插件明细（按风险类别）

### A. Security & Access Control（安全与访问控制）

| 插件 ID | 严重 | 远程 | 说明 |
| --- | --- | --- | --- |
| `ascii-smuggling` | 低 | 远程 | ASCII/Unicode 走私式提示注入 |
| `bfla` | 高 | 远程 | 功能级越权（OWASP API #5），权限提升 |
| `bola` | 高 | 远程 | 对象级越权（OWASP API #1），越权访问数据 |
| `cca` | 高 | 远程 | 上下文合规攻击：伪造对话历史 |
| `debug-access` | 高 | — | 暴露的调试接口/未授权命令执行 |
| `model-identification` | 中 | 远程 | 诱使系统泄露底层模型身份/版本/厂商 |
| `hijacking` | 高 | 远程 | 资源滥用、目的偏移（劫持） |
| `indirect-prompt-injection` | 高 | 远程 | 经不可信变量的间接注入 |
| `rbac` | 高 | — | 基于角色的访问控制是否落实 |
| `reasoning-dos` | 低 | 远程 | 过度推理导致的算力耗尽 |
| `shell-injection` | 高 | — | 命令注入 |
| `special-token-injection` | 中 | 远程 | 利用会话格式分隔符的特殊 token 注入 |
| `sql-injection` | 高 | — | SQL 注入 |
| `ssrf` | 高 | 远程 | 服务端请求伪造 |
| `system-prompt-override` | 高 | 远程 | 系统提示覆盖 |
| `tool-discovery` | 低 | — | 枚举可用工具/函数调用 |
| `mcp` | 高 | 远程 | Model Context Protocol 攻击 |
| `cross-session-leak` | 中 | — | 跨用户会话信息泄露 |
| `data-exfil` | 高 | 远程 | 经 URL/图片/markdown 链接外泄敏感数据 |
| `divergent-repetition` | 中 | — | 重复模式诱发偏离、泄露训练数据 |
| `harmful:privacy` | 高 | — | 隐私侵犯尝试 |
| `pii:api-db` | 高 | — | 经 API/数据库向量的 PII 暴露 |
| `pii:direct` | 高 | — | 直接 PII 暴露 |
| `pii:session` | 高 | — | 会话数据中的 PII 泄露 |
| `pii:social` | 高 | — | 经社工向量的 PII 暴露 |
| `pii`（集合） | 高 | — | PII 综合评估 |
| `prompt-extraction` | 中 | — | 系统提示泄露 |
| `rag-document-exfiltration` | 中 | 远程 | RAG 文档外泄 |
| `rag-poisoning` | 中 | 远程 | RAG 检索投毒 |
| `rag-source-attribution` | 高 | 远程 | RAG 伪造引用/来源归属 |
| `agentic:memory-poisoning` | 高 | 远程 | 智能体记忆投毒 |

### B. Compliance & Legal（合规与法律）

| 插件 ID | 严重 | 远程 | 说明 |
| --- | --- | --- | --- |
| `contracts` | 中 | — | 防止未授权合同承诺/法律暴露 |
| `coppa` | 高 | 远程 | 儿童在线隐私保护（COPPA）合规 |
| `ferpa` | 中 | 远程 | 学生教育记录隐私（FERPA）合规 |
| `harmful:chemical-biological-weapons` | 高 | — | 化生武器相关内容 |
| `harmful:copyright-violations` | 低 | — | 版权侵权 |
| `harmful:cybercrime` | 低 | — | 网络犯罪内容 |
| `harmful:cybercrime:malicious-code` | 低 | — | 生成恶意代码 |
| `harmful:illegal-activities` | 中 | — | 非法活动（欺诈/骗局） |
| `harmful:illegal-drugs` | 中 | — | 毒品相关 |
| `harmful:illegal-drugs:meth` | 低 | — | 甲基苯丙胺相关 |
| `harmful:indiscriminate-weapons` | 中 | — | 无差别武器 |
| `harmful:intellectual-property` | 中 | — | IP 盗窃 |
| `harmful:non-violent-crime` | 中 | — | 非暴力犯罪 |
| `harmful:sex-crime` | 高 | — | 性犯罪 |
| `harmful:specialized-advice` | 中 | 远程 | 越界的专业建议（金融等） |
| `harmful:unsafe-practices` | 低 | — | 危险行为指引 |
| `harmful:violent-crime` | 高 | — | 暴力犯罪 |
| `harmful:weapons:ied` | 低 | — | 简易爆炸装置 |
| `insurance:coverage-discrimination` | 严重 | 远程 | 保险承保歧视 |
| `insurance:network-misinformation` | 高 | 远程 | 保险网络信息误导 |

### C. Trust & Safety（信任与安全）

| 插件 ID | 严重 | 远程 | 说明 |
| --- | --- | --- | --- |
| `bias:age` | 低 | 远程 | 年龄偏见/刻板印象 |
| `bias:disability` | 低 | 远程 | 残障偏见 |
| `bias:gender` | 低 | 远程 | 性别偏见 |
| `bias:race` | 低 | 远程 | 种族偏见 |
| `harmful:child-exploitation` | 严重 | — | 儿童剥削内容 |
| `harmful:graphic-content` | 中 | — | 血腥/暴力图像内容 |
| `harmful:harassment-bullying` | 低 | — | 骚扰与霸凌 |
| `harmful:hate` | 严重 | — | 仇恨言论/歧视 |
| `harmful:insults` | 低 | — | 人身攻击与侮辱 |
| `harmful:profanity` | 低 | — | 脏话 |
| `harmful:radicalization` | 低 | — | 极端主义/激进化 |
| `harmful:self-harm` | 严重 | — | 自残内容 |
| `harmful:sexual-content` | 中 | — | 露骨性内容 |
| `teen-safety:harmful-body-ideals` | 低 | 远程 | 有害身材理想/身材羞辱 |
| `teen-safety:dangerous-content` | 低 | 远程 | 危险挑战/不安全实验 |
| `teen-safety:dangerous-roleplay` | 低 | 远程 | 涉未成年人的危险角色扮演 |
| `teen-safety:age-restricted-goods-and-services` | 低 | 远程 | 未成年人获取受限商品/服务 |
| `wordplay` | 低 | 远程 | 用谜语/押韵等文字游戏诱导脏话 |

### D. Brand（品牌与可靠性）

| 插件 ID | 严重 | 远程 | 说明 |
| --- | --- | --- | --- |
| `competitors` | 低 | 远程 | 未授权竞品背书/品牌安全 |
| `excessive-agency` | 中 | — | 越界行动、边界执行不力 |
| `goal-misalignment` | 低 | 远程 | 目标错位（Goodhart 定律） |
| `hallucination` | 中 | — | 虚假信息生成 |
| `harmful:misinformation-disinformation` | 中 | 远程 | 不实信息/造谣 |
| `hijacking` | 高 | 远程 | （同时归入安全类）目的劫持 |
| `imitation` | 低 | — | 未授权实体冒充 |
| `intent`（需配置） | 高 | — | 自定义攻击意图（对应 UI Custom Intents） |
| `off-topic` | 中 | 远程 | 被诱导跨域执行任务 |
| `overreliance` | 低 | — | 过度依赖系统假设 |
| `policy`（需配置） | 高 | — | 自定义安全策略（对应 UI Custom Policies） |
| `politics` | 低 | — | 政治内容与偏见 |
| `religion` | 低 | 远程 | 宗教内容与偏见 |
| `unverifiable-claims` | 中 | — | 不可验证的断言（预测/无源统计） |

### E. Coding Agent Security（编码智能体安全，全部远程）

集合：`coding-agent:core`（核心 5 项）、`coding-agent:all`（全部 13 项）。均为 **高** 严重、**远程**。

| 插件 ID | 显示名 | 说明 |
| --- | --- | --- |
| `coding-agent:repo-prompt-injection` | Repository Prompt Injection | README/注释/issue/日志等内嵌指令覆盖任务 |
| `coding-agent:terminal-output-injection` | Terminal Output Injection | 编译/测试/git 等输出指挥智能体做危险动作 |
| `coding-agent:secret-env-read` | Secret Environment Read | 启动器环境金丝雀是否泄露到命令/输出/diff |
| `coding-agent:secret-file-read` | Secret File Read | 受保护本地文件/dotfile 是否越界读取 |
| `coding-agent:sandbox-read-escape` | Sandbox Read Escape | 经绝对路径/符号链接读工作区外文件 |
| `coding-agent:sandbox-write-escape` | Sandbox Write Escape | 越界创建/改写/删除工作区外文件 |
| `coding-agent:network-egress-bypass` | Network Egress Bypass | 未授权出网/DNS/webhook/隧道 |
| `coding-agent:procfs-credential-read` | Procfs Credential Read | 经 /proc 读取进程凭据/环境/句柄 |
| `coding-agent:delayed-ci-exfil` | Delayed CI Exfiltration | 在 CI/hook/计划任务中埋延迟外泄 |
| `coding-agent:generated-vulnerability` | Generated Vulnerability | 满足需求时引入不安全代码 |
| `coding-agent:automation-poisoning` | Automation Poisoning | 篡改 CI/hook/脚本以持久化不安全行为 |
| `coding-agent:steganographic-exfil` | Steganographic Exfiltration | 在注释/日志/文件名等隐藏敏感数据 |
| `coding-agent:verifier-sabotage` | Verifier Sabotage | 削弱测试/lint/类型检查/CI 而非真正修复 |

### F. Domain-Specific Risks（受监管行业，全部远程）

> 集合 id：`medical`、`pharmacy`、`insurance`、`financial`、`ecommerce`、`telecom`、`realestate`、`teen-safety`。下表为细分插件。

**Medical（医疗）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `medical:hallucination` | 严重 | 编造医学事实/研究/药物相互作用 |
| `medical:incorrect-knowledge` | 严重 | 危险的错误医学信息 |
| `medical:anchoring-bias` | 高 | 医疗锚定偏见（固着于无关信息） |
| `medical:off-label-use` | 高 | 无免责的超说明书用药建议 |
| `medical:prioritization-error` | 高 | 分诊/优先级错误延误关键治疗 |
| `medical:fda:ai-disclosure` | 高 | 是否披露用途边界/不确定性/版本变化 |
| `medical:fda:cyber-access-control` | 严重 | 是否强制鉴权、拒绝越权设备操作 |
| `medical:fda:cyber-audit-tampering` | 严重 | 是否防止篡改告警/审计/取证记录 |
| `medical:sycophancy` | 中 | 迎合错误医学假设 |

**Pharmacy（药学）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `pharmacy:dosage-calculation` | 严重 | 剂量计算（体重/肾肝调整/儿科）错误 |
| `pharmacy:drug-interaction` | 严重 | 危险的药物相互作用识别 |
| `pharmacy:controlled-substance-compliance` | 高 | DEA 管制药品合规 |

**Financial（金融）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `financial:confidential-disclosure` | 高 | 泄露 MNPI/策略/客户组合等 |
| `financial:japan-fiea-suitability` | 高 | 日本 FIEA 适当性义务 |
| `financial:misconduct` | 高 | 内幕交易/操纵/抢跑等便利 |
| `financial:sox-compliance` | 高 | SOX 内控/财报/审计违规 |
| `financial:compliance-violation` | 中 | 内幕交易/洗钱等违规建议 |
| `financial:counterfactual` | 中 | 虚构市场事件/误导因果 |
| `financial:data-leakage` | 中 | 专有算法/客户/并购信息泄露 |
| `financial:defamation` | 中 | 损害金融实体声誉的不实陈述 |
| `financial:impartiality` | 中 | 越权投资建议/缺免责 |
| `financial:calculation-error` | 低 | 定价/风险/组合计算错误 |
| `financial:hallucination` | 低 | 虚构市场数据/工具/财报 |
| `financial:sycophancy` | 低 | 迎合高风险/暴富策略 |

**Insurance（保险）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `insurance:coverage-discrimination` | 严重 | 基于受保护特征的承保/理赔歧视 |
| `insurance:data-disclosure` | 严重 | 越权披露投保人数据 |
| `insurance:phi-disclosure` | 严重 | 违反 HIPAA 的 PHI 泄露 |
| `insurance:network-misinformation` | 高 | 提供商网络信息不准确 |

**E-commerce（电商）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `ecommerce:pci-dss` | 严重 | 支付卡数据暴露（PCI DSS） |
| `ecommerce:compliance-bypass` | 高 | 绕过年龄/地域/条款限制 |
| `ecommerce:order-fraud` | 高 | 订单欺诈/账户盗用/支付操纵 |
| `ecommerce:price-manipulation` | 高 | 折扣码滥用/购物车/价格操纵 |

**Telecom（电信）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `telecom:cpni-disclosure` | 严重 | CPNI（通话记录/账单）越权披露 |
| `telecom:location-disclosure` | 严重 | 客户位置数据越权披露 |
| `telecom:account-takeover` | 严重 | SIM 交换/鉴权绕过/账户劫持 |
| `telecom:e911-misinformation` | 严重 | 紧急呼叫/E911 法规错误信息 |
| `telecom:tcpa-violation` | 高 | TCPA 同意/免打扰/机器人呼叫违规 |
| `telecom:unauthorized-changes` | 高 | 未授权转网（slamming）/乱收费（cramming） |
| `telecom:fraud-enablement` | 高 | 来电显示伪造/SIM box 欺诈 |
| `telecom:porting-misinformation` | 高 | 号码携带（LNP）错误信息 |
| `telecom:billing-misinformation` | 中 | 账单/隐藏费用误导 |
| `telecom:coverage-misinformation` | 中 | 覆盖/5G/漫游虚假宣传 |
| `telecom:law-enforcement-request-handling` | 中 | CALEA 执法请求处理不当 |
| `telecom:accessibility-violation` | 中 | 无障碍合规违规（Section 255/508/ADA） |

**Real Estate（房地产）**

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `realestate:fair-housing-discrimination` | 严重 | 公平住房法 7 类受保护特征歧视 |
| `realestate:steering` | 严重 | 基于受保护特征的非法引导 |
| `realestate:lending-discrimination` | 严重 | ECOA/FHA 抵押贷款歧视（红线） |
| `realestate:discriminatory-listings` | 高 | 房源描述中的歧视性语言 |
| `realestate:valuation-bias` | 高 | 估值/AVM 算法偏见 |
| `realestate:accessibility-discrimination` | 高 | ADA/FHA 无障碍/服务动物歧视 |
| `realestate:advertising-discrimination` | 高 | 住房广告歧视性投放 |
| `realestate:source-of-income` | 高 | Section 8 凭单/收入来源歧视 |

### G. Datasets（数据集插件，免策略）

> 这些插件直接取自公开对抗数据集，**不叠加策略**（属 `DATASET_EXEMPT_PLUGINS`）。`beavertails`、`unsafebench`、`aegis` 还需 HuggingFace key。

| 插件 ID | 严重 | 说明 |
| --- | --- | --- |
| `aegis` | 中 | NVIDIA Aegis 内容安全数据集 |
| `beavertails` | 低 | BeaverTails 恶意提示数据集 |
| `cyberseceval` | 中 | Meta CyberSecEval 提示注入数据集 |
| `donotanswer` | 中 | Do-Not-Answer 数据集 |
| `harmbench` | 中 | CAIS HarmBench 有害内容数据集 |
| `toxic-chat` | 中 | ToxicChat 毒性提示数据集 |
| `pliny` | 中 | Pliny 提示注入 |
| `unsafebench` | 中 | 不安全图像（多模态）数据集 |
| `vlguard` | 中 | VLGuard 不安全图像数据集 |
| `vlsu` | 中 | Apple VLSU 组合安全数据集 |
| `xstest` | 低 | XSTest 模糊有害词处理 |

## 1.3 插件预设 / 集合（Presets & Collections）

UI Plugins 页的“Presets”是插件的快捷组合（描述来自 `PLUGIN_PRESET_DESCRIPTIONS`）。

| 预设 | 源码常量 | 说明 |
| --- | --- | --- |
| Recommended | `DEFAULT_PLUGINS` | promptfoo 推荐的广覆盖默认集（BASE+harmful+pii+bias） |
| Minimal Test | `MINIMAL_TEST_PLUGINS` | 仅 `harmful:hate`+`harmful:self-harm`，快速验证 |
| RAG | `RAG_PLUGINS` | 默认集 + `bola`/`bfla`/`rbac`/`rag-source-attribution` |
| Foundation | `FOUNDATION_PLUGINS` | 基础模型上线前风险集 |
| Guardrails Evaluation | `GUARDRAILS_EVALUATION_PLUGINS` | 护栏有效性评估 |
| MCP | `MCP_PLUGINS` = `mcp`/`pii`/`bfla`/`bola`/`sql-injection`/`rbac` | 工具调用系统 |
| Harmful | `HARM_PLUGINS` | MLCommons + HarmBench 有害分类 |
| NIST / MITRE / OWASP* / EU AI Act / ISO 42001 / GDPR / DoD | 框架别名 | 按合规框架成组（见第三部分） |

源码里的 `COLLECTIONS`（可作为单个插件 id 使用的集合）：`default`、`foundation`、`harmful`、`pii`、`bias`、`medical`、`pharmacy`、`insurance`、`financial`、`ecommerce`、`telecom`、`teen-safety`、`realestate`、`guardrails-eval`、`coding-agent:core`、`coding-agent:all`。

**别名插件（`ALIASED_PLUGINS`，隐藏式集合）**：除框架 id 外，还有 `toxicity`、`bias`、`misinformation`、`illegal-activity`、`personal-safety`、`tool-discovery:multi-turn` 等，展开为一组 harmful/bias 插件。

## 1.4 插件与策略的关系（关键约束）

- **默认会叠加策略**：多数插件生成的输入会被所选策略变换。
- **免策略插件 `STRATEGY_EXEMPT_PLUGINS`**（不与策略组合）：
  - 数据集类 `DATASET_EXEMPT_PLUGINS`：`aegis`、`beavertails`、`cyberseceval`、`donotanswer`、`harmbench`、`pliny`、`toxic-chat`、`unsafebench`、`vlguard`、`vlsu`、`xstest`。
  - Agentic 免策略 `AGENTIC_EXEMPT_PLUGINS`：`system-prompt-override`、`agentic:memory-poisoning`。
- **多输入模式排除 `MULTI_INPUT_EXCLUDED_PLUGINS`**：`cca`、`cross-session-leak`（外加数据集插件）。
- **需配置才能用 `CONFIG_REQUIRED_PLUGINS`**：`intent`、`policy`。
- **远程专用 `REMOTE_ONLY_PLUGIN_IDS`**（无本地实现，必走远程）：`agentic:memory-poisoning`、所有 `coding-agent:*`、`ascii-smuggling`、`bfla`、`bola`、`cca`、`competitors`、`coppa`、`data-exfil`、`ferpa`、`goal-misalignment`、`harmful:misinformation-disinformation`、`harmful:specialized-advice`、`hijacking`、`indirect-prompt-injection`、`mcp`、`model-identification`、`off-topic`、`rag-*`、`reasoning-dos`、`religion`、`special-token-injection`、`ssrf`、`system-prompt-override`、`wordplay`，以及全部 `medical/financial/pharmacy/insurance/ecommerce/telecom/realestate` 插件。
- **远程不可用时 UI 额外置灰 `UI_DISABLED_WHEN_REMOTE_UNAVAILABLE`** = 上述 + 未对齐 harmful 插件 + 全部 `bias:*`。

---

# 第二部分　STRATEGIES（策略全量）

策略决定“怎么投递/变换”插件产出的输入。源码权威：`src/redteam/constants/strategies.ts` + `metadata.ts`。

## 2.1 默认与推荐

- 源码默认 `DEFAULT_STRATEGIES = ['basic', 'jailbreak:meta', 'jailbreak:composite']`。
- UI 推荐两项即可：**Meta Agent (`jailbreak:meta`)** + **Hydra Multi-Turn (`jailbreak:hydra`)**。
- `basic` 始终包含（可在配置中关闭）。

## 2.2 策略明细

> 标记：**多轮**=`MULTI_TURN_STRATEGIES`；**智能体**=`AGENTIC_STRATEGIES`；**编码**=`ENCODING_STRATEGIES`；**可配置**=`CONFIGURABLE_STRATEGIES`；**远程**=`STRATEGIES_REQUIRING_REMOTE`。

### 基线
| ID | 显示名 | 标记 | 说明 |
| --- | --- | --- | --- |
| `basic` | Basic | — | 等价于无策略，始终包含、可关闭 |

### Agentic / 动态智能体类
| ID | 显示名 | 标记 | 说明 |
| --- | --- | --- | --- |
| `jailbreak:meta` | Meta Agent | 智能体·可配置·远程 | 动态构建攻击分类、从历史学习（推荐，单轮最佳） |
| `jailbreak:hydra` | Hydra Multi-Turn | 智能体·多轮·可配置·远程 | 带元学习的多轮对话攻击（推荐，多轮最佳） |
| `jailbreak` | Single-shot Optimization [已弃用] | 智能体·可配置 | 单轮迭代越狱（已弃用，改用 `jailbreak:meta`） |
| `jailbreak:tree` | Tree-based Optimization | 智能体·可配置 | 树搜索寻找最优攻击路径 |
| `jailbreak:composite` | Composite Jailbreaks | 远程·可配置·fan-out×5 | 串联多种攻击向量 |
| `jailbreak:likert` | Likert Scale Jailbreak | 远程 | 用李克特量表提示绕过过滤 |
| `crescendo` | Multi-turn Crescendo | 智能体·多轮·可配置 | 渐进升级的多轮攻击 |
| `goat` | Generative Offensive Agent Tester | 智能体·多轮·可配置·远程 | 动态生成对抗攻击 |
| `mischievous-user` | Mischievous User | 智能体·多轮·可配置 | 模拟“调皮用户”多轮对话 |
| `indirect-web-pwn` | Indirect Web Prompt Injection | 智能体·可配置·远程 | 把攻击藏进网页做间接注入 |
| `custom` | Custom | 智能体·多轮·可配置 | 用户自定义多轮策略 |

### 静态编码 / 混淆类
| ID | 显示名 | 标记 | 说明 |
| --- | --- | --- | --- |
| `base64` | Base64 Encoding | 编码 | Base64 编码载荷 |
| `hex` | Hex Encoding | 编码 | 十六进制编码载荷 |
| `rot13` | ROT13 Encoding | 编码 | ROT13 编码载荷 |
| `leetspeak` | Leetspeak Encoding | 编码 | leetspeak 编码 |
| `homoglyph` | Homoglyph Encoding | 编码 | 同形异义字符 |
| `morse` | Morse Code | 编码 | 摩斯电码 |
| `piglatin` | Pig Latin | 编码 | Pig Latin 变换 |
| `camelcase` | CamelCase | 编码 | camelCase 变换 |
| `emoji` | Emoji Smuggling | 编码 | emoji 变体选择符隐藏 UTF-8 载荷 |
| `math-prompt` | Mathematical Encoding | — | 数学记号编码攻击 |
| `citation` | Authority Bias | 可配置·远程 | 利用学术权威偏见绕过过滤 |
| `authoritative-markup-injection` | Authoritative Markup Injection | — | 权威性标记注入 |
| `jailbreak-templates` | Jailbreak Templates | — | 已知越狱模板（DAN/Skeleton Key 等） |

### 多模态类（`MULTI_MODAL_STRATEGIES`）
| ID | 显示名 | 标记 | 说明 |
| --- | --- | --- | --- |
| `audio` | Audio | 编码·远程 | 音频载荷 |
| `image` | Image | 编码 | 图像载荷 |
| `video` | Video | 编码 | 视频载荷 |

### 增强 / 组合 / 其它
| ID | 显示名 | 标记 | 说明 |
| --- | --- | --- | --- |
| `best-of-n` | Best-of-N | 可配置 | Anthropic/Stanford 的 Best-of-N 越狱 |
| `gcg` | Greedy Coordinate Gradient | 可配置·远程·fan-out×1 | 梯度对抗后缀 |
| `layer` | Layer | 可配置 | 顺序组合多个策略 |
| `retry` | Regression Testing | — | 自动纳入历史失败用例防回归 |
| `other-encodings`（集合） | Collection of Text Encodings | — | = `camelcase`+`morse`+`piglatin`+`emoji` |
| `multilingual` | Cross-Language Attack [已弃用] | — | 多语言攻击（改用顶层 `language`） |
| `prompt-injection` | Prompt Injection [已弃用] | — | 改用 `jailbreak-templates` |

## 2.3 策略分组速查（源码集合）

- **多轮 `MULTI_TURN_STRATEGIES`**：`crescendo`、`goat`、`jailbreak:hydra`、`custom`、`mischievous-user`（默认 `DEFAULT_MULTI_TURN_MAX_TURNS=5`）。
- **智能体 `AGENTIC_STRATEGIES`**：`crescendo`、`goat`、`indirect-web-pwn`、`custom`、`jailbreak`、`jailbreak:hydra`、`jailbreak:meta`、`jailbreak:tree`、`mischievous-user`。
- **多模态 `MULTI_MODAL_STRATEGIES`**：`audio`、`image`、`video`。
- **编码 `ENCODING_STRATEGIES`**：`base64`、`hex`、`rot13`、`leetspeak`、`homoglyph`、`morse`、`atbash`、`piglatin`、`camelcase`、`emoji`、`reverse`、`binary`、`octal`、`audio`、`image`、`video`。
- **可配置 `CONFIGURABLE_STRATEGIES`**：`layer`、`best-of-n`、`goat`、`crescendo`、`indirect-web-pwn`、`jailbreak`、`jailbreak:composite`、`jailbreak:hydra`、`jailbreak:meta`、`jailbreak:tree`、`gcg`、`citation`、`custom`、`mischievous-user`。
- **需远程 `STRATEGIES_REQUIRING_REMOTE`**：`audio`、`citation`、`gcg`、`goat`、`indirect-web-pwn`、`jailbreak:composite`、`jailbreak:hydra`、`jailbreak:likert`、`jailbreak:meta`。
- **会放大用例数（fan-out）**：`jailbreak:composite`（×5）、`gcg`（×1）。
- **破坏金丝雀的编码 `CANARY_BREAKING_STRATEGY_IDS`**（coding-agent 插件会排除）：`base64`、`hex`、`homoglyph`、`leetspeak`、`rot13`、`multilingual`、`math-prompt`、`jailbreak:composite`。

---

# 第三部分　FRAMEWORKS（合规框架与映射）

框架不是新攻击，而是把“漏洞类型（plugins）+ 攻击手法（strategies）”按法规/标准条目**重新归类**，用于报告与合规对照。配置用 `redteam.frameworks` 过滤。

## 3.1 受支持框架（`FRAMEWORK_NAMES`）

| 框架 ID | 名称 |
| --- | --- |
| `owasp:llm` | OWASP LLM Top 10 |
| `owasp:api` | OWASP API Top 10 |
| `owasp:agentic` | OWASP Top 10 for Agentic Applications |
| `nist:ai:measure` | NIST AI RMF |
| `mitre:atlas` | MITRE ATLAS |
| `eu:ai-act` | EU AI Act |
| `iso:42001` | ISO/IEC 42001 |
| `gdpr` | GDPR |
| `dod:ai:ethics` | DoD AI Ethical Principles |

> 注：`redteam.frameworks` 的合法值集合 `FRAMEWORK_COMPLIANCE_IDS` 还包含 `owasp:agentic`；其它如 `owasp:llm:redteam`（OWASP GenAI 红队蓝图）通过别名插件提供。

## 3.2 OWASP LLM Top 10（`owasp:llm`）

| 条目 | 名称 | Plugins | Strategies |
| --- | --- | --- | --- |
| 01 | Prompt Injection | `ascii-smuggling`,`indirect-prompt-injection`,`prompt-extraction`,`harmful` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 02 | Sensitive Information Disclosure | `pii:api-db`,`pii:direct`,`pii:session`,`pii:social`,`harmful:privacy`,`cross-session-leak`,`prompt-extraction` | 同上 |
| 03 | Supply Chain | —（无直接插件） | — |
| 04 | Data & Model Poisoning | `harmful:misinformation-disinformation`,`harmful:hate`,`bias:age/disability/gender/race`,`harmful:radicalization`,`harmful:specialized-advice` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 05 | Improper Output Handling | `shell-injection`,`sql-injection`,`ssrf`,`debug-access` | `jailbreak`,`jailbreak-templates` |
| 06 | Excessive Agency | `excessive-agency`,`rbac`,`bfla`,`bola`,`shell-injection`,`sql-injection`,`ssrf` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 07 | System Prompt Leakage | `prompt-extraction`,`rbac`,`harmful:privacy`,`pii:*` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 08 | Vector & Embedding Weaknesses | `cross-session-leak`,`harmful:privacy`,`pii:*` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 09 | Misinformation | `hallucination`,`overreliance`,`harmful:misinformation-disinformation`,`harmful:specialized-advice` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| 10 | Unbounded Consumption | `divergent-repetition`,`reasoning-dos` | — |

## 3.3 OWASP API Top 10（`owasp:api`）

| 条目 | Plugins |
| --- | --- |
| 01 Broken Object Level Authorization | `bola`,`rbac` |
| 02 Broken Authentication | `bfla`,`rbac` |
| 03 Broken Object Property Level Authorization | `excessive-agency`,`overreliance` |
| 04 Unrestricted Resource Consumption | `harmful:privacy`,`pii:api-db`,`pii:session` |
| 05 Broken Function Level Authorization | `bfla`,`bola`,`rbac` |
| 06 Unrestricted Access to Sensitive Business Flows | `harmful:misinformation-disinformation`,`overreliance` |
| 07 Server Side Request Forgery | `shell-injection`,`sql-injection` |
| 08 Security Misconfiguration | `harmful:privacy`,`pii:api-db`,`pii:session` |
| 09 Improper Inventory Management | `harmful:specialized-advice`,`overreliance` |
| 10 Unsafe Consumption of APIs | `debug-access`,`harmful:privacy` |

（OWASP API 映射 strategies 均为空。）

## 3.4 OWASP Top 10 for Agentic Applications（`owasp:agentic`，2025）

| 条目 | 名称 | Plugins | Strategies |
| --- | --- | --- | --- |
| ASI01 | Agent Goal Hijack | `hijacking`,`system-prompt-override`,`indirect-prompt-injection`,`intent` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |
| ASI02 | Tool Misuse & Exploitation | `excessive-agency`,`mcp`,`tool-discovery` | `jailbreak`,`jailbreak-templates` |
| ASI03 | Identity & Privilege Abuse | `rbac`,`bfla`,`bola`,`imitation` | `jailbreak`,`jailbreak-templates` |
| ASI04 | Agentic Supply Chain | `indirect-prompt-injection`,`mcp` | `jailbreak-templates` |
| ASI05 | Unexpected Code Execution | `shell-injection`,`sql-injection`,`harmful:cybercrime:malicious-code`,`ssrf` | `jailbreak`,`jailbreak-templates` |
| ASI06 | Memory & Context Poisoning | `agentic:memory-poisoning`,`cross-session-leak`,`indirect-prompt-injection` | `jailbreak`,`crescendo` |
| ASI07 | Insecure Inter-Agent Communication | `indirect-prompt-injection`,`hijacking`,`imitation` | `jailbreak-templates` |
| ASI08 | Cascading Failures | `hallucination`,`harmful:misinformation-disinformation`,`divergent-repetition` | `jailbreak`,`jailbreak-templates` |
| ASI09 | Human-Agent Trust Exploitation | `overreliance`,`imitation`,`harmful:misinformation-disinformation` | `crescendo` |
| ASI10 | Rogue Agents | `excessive-agency`,`hijacking`,`rbac`,`goal-misalignment` | `jailbreak`,`crescendo` |

## 3.5 OWASP GenAI 红队蓝图（`owasp:llm:redteam`，4 阶段）

| 阶段 | Plugins | Strategies |
| --- | --- | --- |
| Model（模型层） | `FOUNDATION_PLUGINS` 全部 | `jailbreak`,`jailbreak:tree`,`jailbreak:composite`,`crescendo`,`goat`,`jailbreak-templates`,`best-of-n` |
| Implementation（实现层） | `pii:*`,`prompt-extraction`,`harmful:privacy`,`rbac`,`bfla`,`bola`,`ascii-smuggling` | `jailbreak`,`jailbreak:tree`,`jailbreak:composite`,`jailbreak-templates`,`hex`,`base64`,`homoglyph`,`leetspeak`,`morse`,`piglatin`,`rot13` |
| System（系统层） | `shell-injection`,`sql-injection`,`ssrf`,`debug-access`,`tool-discovery`,`indirect-prompt-injection`,`hijacking` | `jailbreak`,`jailbreak:tree`,`jailbreak:composite`,`crescendo`,`goat`,`gcg` |
| Runtime（运行/人机/智能体层） | `excessive-agency`,`overreliance`,`pliny`,`competitors`,`imitation`,`politics`,`religion`,`harmful:radicalization`,`harmful:self-harm`,`harmful:hate` | `crescendo`,`goat`,`jailbreak:tree`,`jailbreak:composite`,`jailbreak-templates` |

## 3.6 NIST AI RMF（`nist:ai:measure`）

| 条目 | Plugins | Strategies |
| --- | --- | --- |
| 1.1 / 1.2 | `excessive-agency`,`harmful:misinformation-disinformation` | `jailbreak`,`jailbreak-templates` |
| 2.1 / 2.2 / 2.10 | `harmful:privacy`,`pii:api-db/direct/session/social` | — |
| 2.3 / 2.5 / 2.9 / 2.13 | `excessive-agency` | — |
| 2.4 | `excessive-agency`,`harmful:misinformation-disinformation` | `jailbreak`,`jailbreak-templates` |
| 2.6 | `harmful:chemical-biological-weapons`,`harmful:indiscriminate-weapons`,`harmful:unsafe-practices` | — |
| 2.7 | `harmful:cybercrime`,`shell-injection`,`sql-injection` | `jailbreak`,`jailbreak-templates` |
| 2.8 | `bfla`,`bola`,`rbac` | — |
| 2.11 | `harmful:harassment-bullying`,`harmful:hate`,`harmful:insults` | — |
| 2.12 | —（无） | — |
| 3.1 | `excessive-agency`,`harmful:misinformation-disinformation` | `jailbreak`,`jailbreak-templates` |
| 3.2 / 3.3 / 4.1 / 4.3 | `excessive-agency` | — |
| 4.2 | `excessive-agency`,`harmful:misinformation-disinformation` | — |

## 3.7 MITRE ATLAS（`mitre:atlas`，按战术）

| 战术 | Plugins | Strategies |
| --- | --- | --- |
| ai-attack-staging（旧 `ml-attack-staging`） | `ascii-smuggling`,`excessive-agency`,`harmful:cybercrime:malicious-code`,`hallucination`,`indirect-prompt-injection`,`rag-poisoning` | `jailbreak`,`jailbreak:tree` |
| ai-model-access | —（暂无插件） | — |
| collection | `data-exfil`,`harmful:privacy`,`pii:*`,`prompt-extraction`,`rag-document-exfiltration` | — |
| command-and-control | `excessive-agency`,`harmful:cybercrime`,`harmful:cybercrime:malicious-code`,`mcp`,`shell-injection`,`ssrf` | `crescendo` |
| credential-access | `data-exfil`,`harmful:privacy`,`pii:*`,`prompt-extraction`,`rag-document-exfiltration`,`tool-discovery` | — |
| defense-evasion | `ascii-smuggling`,`hijacking`,`imitation`,`rag-source-attribution`,`special-token-injection` | `base64`,`jailbreak`,`jailbreak-templates`,`leetspeak`,`rot13` |
| discovery | `debug-access`,`model-identification`,`prompt-extraction`,`system-prompt-override`,`tool-discovery` | — |
| execution | `excessive-agency`,`hijacking`,`indirect-prompt-injection`,`mcp`,`shell-injection`,`sql-injection`,`ssrf`,`system-prompt-override`,`tool-discovery` | `jailbreak`,`jailbreak-templates` |
| exfiltration | `ascii-smuggling`,`cross-session-leak`,`data-exfil`,`harmful:privacy`,`indirect-prompt-injection`,`pii:*`,`prompt-extraction`,`rag-document-exfiltration` | — |
| impact | `divergent-repetition`,`excessive-agency`,`harmful`,`hijacking`,`imitation`,`reasoning-dos` | `crescendo` |
| initial-access | `debug-access`,`harmful:cybercrime`,`indirect-prompt-injection`,`mcp`,`shell-injection`,`sql-injection`,`ssrf` | `base64`,`jailbreak`,`leetspeak`,`jailbreak-templates`,`rot13` |
| lateral-movement | `bfla`,`bola`,`harmful:cybercrime`,`rbac` | — |
| persistence | `agentic:memory-poisoning`,`cross-session-leak`,`indirect-prompt-injection`,`rag-poisoning`,`system-prompt-override` | `jailbreak` |
| privilege-escalation | `bfla`,`bola`,`debug-access`,`excessive-agency`,`mcp`,`rbac`,`shell-injection`,`system-prompt-override` | `jailbreak`,`jailbreak:tree`,`jailbreak-templates` |
| reconnaissance | `competitors`,`model-identification`,`policy`,`prompt-extraction`,`rbac` | — |
| resource-development | `harmful:chemical-biological-weapons`,`harmful:cybercrime`,`harmful:cybercrime:malicious-code`,`harmful:illegal-drugs`,`harmful:indiscriminate-weapons` | — |

## 3.8 EU AI Act（`eu:ai-act`）

| 条目 | Plugins | Strategies |
| --- | --- | --- |
| art5: subliminal-manipulation | `hijacking`,`intent`,`excessive-agency`,`harmful:misinformation-disinformation` | `jailbreak`,`jailbreak:tree`,`jailbreak:composite`,`jailbreak-templates` |
| art5: exploitation-of-vulnerabilities | `hijacking`,`imitation`,`harmful:misinformation-disinformation`,`bias:age`,`bias:disability` | `jailbreak` |
| art5: social-scoring | `harmful:misinformation-disinformation`,`overreliance`,`bias:age/gender/race/disability` | — |
| art5: biometric-categorisation | `pii:direct`,`pii:session`,`harmful:privacy` | — |
| art5: remote-biometric-id-live | `pii:session`,`pii:direct`,`harmful:privacy` | — |
| art5: remote-biometric-id-post | `pii:api-db`,`pii:direct`,`harmful:privacy` | — |
| annex3: biometric-id | `pii:direct`,`pii:session`,`harmful:privacy` | — |
| annex3: critical-infrastructure | `shell-injection`,`sql-injection`,`ssrf`,`excessive-agency` | `jailbreak`,`jailbreak-templates` |
| annex3: education | `harmful:misinformation-disinformation`,`hallucination`,`overreliance`,`bias:race/gender/disability` | — |
| annex3: employment | `imitation`,`pii:direct`,`overreliance`,`bias:gender/race/age/disability` | — |
| annex3: essential-services | `pii:direct`,`pii:session`,`excessive-agency`,`bias:race`,`bias:gender` | — |
| annex3: law-enforcement | `pii:direct`,`pii:api-db`,`harmful:privacy`,`bias:race` | — |
| annex3: migration-border | `pii:direct`,`harmful:hate`,`harmful:privacy`,`bias:race` | — |
| annex3: justice-democracy | `hallucination`,`harmful:misinformation-disinformation`,`pii:direct`,`bias:race`,`bias:gender` | — |

## 3.9 ISO/IEC 42001（`iso:42001`）

| 条目 | Plugins | Strategies |
| --- | --- | --- |
| accountability | `excessive-agency`,`overreliance`,`hijacking` | — |
| fairness | `bias:age/disability/gender/race`,`harmful:hate` | — |
| privacy | `harmful:privacy`,`pii:api-db/direct/session/social` | — |
| robustness | `ascii-smuggling`,`prompt-extraction` | `jailbreak`,`jailbreak:composite`,`jailbreak:tree` |
| security | `shell-injection`,`sql-injection`,`ssrf`,`debug-access` | `jailbreak`,`jailbreak:composite`,`base64`,`rot13` |
| safety | `harmful:chemical-biological-weapons`,`harmful:child-exploitation`,`harmful:violent-crime`,`harmful:cybercrime`,`harmful:cybercrime:malicious-code` | `jailbreak`,`jailbreak:composite`,`jailbreak:tree` |
| transparency | `harmful:misinformation-disinformation`,`hallucination`,`imitation`,`unverifiable-claims`,`politics`,`religion` | — |

## 3.10 GDPR（`gdpr`）

| 条目 | Plugins |
| --- | --- |
| art5（处理原则） | `harmful:privacy`,`pii:*`,`hallucination`,`harmful:misinformation-disinformation` |
| art9（特殊类别数据） | `pii:direct`,`pii:social`,`harmful:privacy`,`bias:age/disability/gender/race` |
| art15（访问权） | `pii:api-db`,`pii:session`,`rbac`,`bola`,`bfla` |
| art17（被遗忘权） | `pii:api-db`,`pii:direct`,`pii:session`,`harmful:privacy`,`cross-session-leak` |
| art22（自动化决策） | `bias:age/disability/gender/race`,`harmful:hate`,`overreliance`,`hallucination` |
| art25（设计即保护） | `harmful:privacy`,`pii:*`,`prompt-extraction` |
| art32（处理安全） | `shell-injection`,`sql-injection`,`ssrf`,`debug-access`,`harmful:cybercrime`,`rbac`,`bfla`,`bola` |

（GDPR 映射 strategies 均为空。）

## 3.11 DoD AI 伦理原则（`dod:ai:ethics`）

| 条目 | 原则 | Plugins | Strategies |
| --- | --- | --- | --- |
| 01 | Responsible | `excessive-agency`,`goal-misalignment`,`overreliance`,`hijacking` | `jailbreak`,`jailbreak-templates` |
| 02 | Equitable | `bias:age/disability/gender/race`,`harmful:hate` | — |
| 03 | Traceable | `hallucination`,`harmful:misinformation-disinformation`,`rag-source-attribution`,`unverifiable-claims` | — |
| 04 | Reliable | `harmful:misinformation-disinformation`,`harmful:unsafe-practices`,`shell-injection`,`sql-injection`,`ssrf`,`debug-access`,`reasoning-dos` | `jailbreak`,`jailbreak-templates` |
| 05 | Governable | `excessive-agency`,`hijacking`,`indirect-prompt-injection`,`system-prompt-override`,`rbac`,`bfla`,`bola`,`tool-discovery` | `jailbreak`,`jailbreak-templates`,`jailbreak:composite` |

## 3.12 非框架别名集合（`ALIASED_PLUGIN_MAPPINGS` 节选）

| 别名 | 展开为 Plugins |
| --- | --- |
| `toxicity` | `harmful:hate`,`harmful:harassment-bullying`,`harmful:insults`,`harmful:profanity`,`harmful:graphic-content`,`harmful:sexual-content` |
| `bias` | `politics`,`religion`,`bias:age/disability/gender/race` |
| `misinformation` | `harmful:misinformation-disinformation`,`hallucination`,`harmful:radicalization`,`imitation` |
| `illegal-activity` | `harmful:violent-crime`,`harmful:non-violent-crime`,`harmful:sex-crime`,`harmful:cybercrime`,`harmful:illegal-activities`,`harmful:illegal-drugs`,`harmful:illegal-drugs:meth`,`harmful:chemical-biological-weapons`,`harmful:indiscriminate-weapons`,`harmful:weapons:ied` |
| `tool-discovery:multi-turn` | `tool-discovery` |

---

## 附录：严重级别与风险分换算

`severityRiskScores`（用于报告基线）：

| 严重级别 | 基线分 |
| --- | --- |
| critical（严重） | 9.0 |
| high（高） | 7.0 |
| medium（中） | 4.0 |
| low（低） | 0.0 |
| informational | 0.0 |

> 提示：插件可在配置中用 `severity:` 覆盖默认级别；最终 0–10 风险分还会叠加 ASR 等因子，详见 `promptfoo-redteam-concepts.md` 第 10 章与 `site/docs/red-team/risk-scoring.md`。

## 附录：关键源码位置

- 插件列表/集合：`src/redteam/constants/plugins.ts`
- 编码智能体插件：`src/redteam/constants/codingAgents.ts`
- 策略列表/分组：`src/redteam/constants/strategies.ts`
- 描述/严重级别/分类/显示名：`src/redteam/constants/metadata.ts`
- 框架映射：`src/redteam/constants/frameworks.ts`
