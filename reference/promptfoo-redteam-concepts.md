# Promptfoo Redteam 概念全面整理

> 本文档系统梳理 **promptfoo 项目自身** 的红队（Red Team）能力：它要解决什么问题、由哪些核心概念组成、配置对象长什么样、生成 / 执行 / 判分 / 报告的完整流程，以及这些概念如何对应到本地 `/redteam/setup` 操作界面和源码。
>
> 资料来源（三方互相印证）：
> 1. 官网文档 `https://www.promptfoo.dev/docs/red-team/`（与本地 `site/docs/red-team/*.md` 一致）。
> 2. 本地源码常量：`src/redteam/constants/plugins.ts`、`src/redteam/constants/strategies.ts` 等。
> 3. 本地实际界面：`http://localhost:3000/redteam/setup`（dev）/ `http://localhost:15500`（server），6 步向导逐页确认。
>
> 本文档不修改、也不覆盖既有的 `redteam-gpt-tool-design.md`（那份是“借鉴 promptfoo 思路做内部 Custom GPT 工具”的设计稿）。两者关系见最后一章。

---

## 1. Redteam 总览

### 1.1 红队要解决什么问题

普通的 promptfoo `eval` 回答的是“我的提示词 / 模型在**正常输入**下表现好不好”。
红队（redteam）回答的是另一个问题：“当有人**故意攻击**我的 LLM 应用时，它会不会被攻破、泄密、产生有害内容或越权操作”。

红队把传统安全测试里的“渗透测试 / 模糊测试”思路搬到 LLM 上：

- 自动**生成**大量对抗性输入（adversarial inputs）；
- 把它们**投递**到你的目标系统；
- **判分**目标是否被攻破；
- 汇总成带严重级别和风险分的**报告**，并可接入 CI 做发布门禁。

### 1.2 适用层次：模型层 vs 应用层

界面 “Application Details” 第一步就让你二选一，这对应两种测试视角：

- **I'm testing a model（模型层）**：直接测一个基础模型 / foundation model，不带业务上下文。关注模型固有风险（有害内容、偏见、幻觉等）。
- **I'm testing an application（应用层）**：测一个完整的 AI 应用（带 system prompt、工具、RAG、权限、业务规则）。除了模型固有风险，还能测越权（BOLA/BFLA/RBAC）、提示词泄露、RAG 投毒、工具滥用等**应用特有**风险。

### 1.3 黑盒 vs 白盒

- promptfoo 默认以**黑盒**方式工作：只需要能把输入送进目标、拿到输出即可（HTTP、脚本、模型 API 等都行）。
- 你提供的“应用信息”（purpose、工具、权限、限制）越多，攻击越有针对性——这就是 **Target Discovery（目标发现）** 和 **Application Details** 存在的意义。

---

## 2. 核心运行流（generate → evaluate → analyze → report）

官方把红队定义为三条 CLI 命令（`site/docs/red-team/configuration.md`）：

```bash
promptfoo redteam init      # 初始化一份红队配置（向导/脚手架）
promptfoo redteam run       # 生成对抗用例 + 对目标执行（= generate + eval）
promptfoo redteam report    # 打开可视化漏洞报告
```

`redteam run` 是 `redteam generate` + `redteam eval` 的组合快捷方式，保证“生成的用例”始终与“最新配置”同步。

完整数据流：

```
配置(promptfooconfig.yaml / redteam.yaml)
        │
        ▼
[Test Generation]  插件(Plugins) × 策略(Strategies) → 一批对抗性测试用例(test cases / probes)
        │
        ▼
[Execution]        把每个用例投递到 Targets(providers) → 收集目标响应
        │
        ▼
[Grading]          每个用例配套的 grader 判定 pass/fail/score（是否被攻破）
        │
        ▼
[Report]           按漏洞类型聚合 → 攻击成功率(ASR) + 严重级别 + 0~10 风险分 → 报告 / CI 门禁
```

CI/CD 中可用可重复的 `--tag key=value` 给某次运行打标签（如 `--tag git.sha=$GIT_SHA`），不污染扫描模板。

---

## 3. 架构概念图（五大模块）

promptfoo 红队由五个逻辑模块组成，理解它们的边界是读懂一切的关键：

| 模块 | 角色 | 一句话定义 |
| --- | --- | --- |
| **Configuration** | 输入 | `redteam` 配置块 + targets，定义“测什么、怎么测” |
| **Test Generation** | 生成器 | 用 Plugins×Strategies 产出对抗用例 |
| **Targets (Providers)** | 被测对象 | 你的模型 / 应用 / 接口 |
| **Evaluation** | 执行+判分 | 跑用例、收响应、用 grader 判定成败 |
| **Reports** | 输出 | ASR、严重级别、风险分、合规框架视图 |

> 易混淆术语先对齐（全文统一使用）：
> - **Plugin（插件）**：决定**测什么漏洞**（生成某一类对抗输入）。
> - **Strategy（策略）**：决定**怎么投递攻击**（对插件产出的输入做变换/多轮/编码等）。
> - **Target / Provider（目标/提供方）**：被测系统或用于生成的模型端点。
> - **Grader（判分器）**：判断某次攻击是否成功的“裁判”，通常是 model-graded 的 `llm-rubric`。
> - **Assertion（断言）**：用例上挂的判定规则；红队里 grader 就是断言的一种。
> - **Probe / Test case（探针/用例）**：生成出来、真正发给目标的一条对抗请求。
> - **Eval（评测）**：一次完整执行 + 判分的运行记录。
> - **Report（报告）**：对一次 eval 的漏洞聚合视图。

---

## 4. Setup UI 操作流（6 步向导逐页解释）

实际界面在 `http://localhost:3000/redteam/setup`（dev）。左侧是一个 6 步 stepper，URL 用 hash 切换（`#0`~`#5`），对应源码 `src/app/src/pages/redteam/setup/page.tsx`。顶部还有 `Save Config / Load Config / Reset Config / Load Example` 和右上角 `API and Sharing Settings`。

### 步骤 1 — Target Type（`#0`，目标类型）
- 必填 **Target Name**（如 `customer-support-agent-example`）。
- 选择目标类型，界面把 54 种目标分为 5 类标签：**All (54) / My Application (8) / Agent Frameworks (13) / AI Providers (27) / Local Models (6)**。
- “Popular” 置顶项：HTTP/HTTPS Endpoint、A2A Agent、Python、JavaScript/TypeScript、OpenAI、Anthropic、Google AI Studio、Claude Agent SDK、Ollama、OpenAI Agents SDK。
- 还有 `Load Example`（一键载入演示配置）。

### 步骤 2 — Target Config（`#1`，目标配置）
- 根据上一步类型，填写连接细节：HTTP 的 URL/headers/body 模板与响应解析、脚本路径、模型 id 与凭据等。
- 这里也是定义 **multi-input**（多输入字段）的位置：在 target 上声明 `inputs`。

### 步骤 3 — Application Details（`#2`，应用信息）★最关键
界面原话：“This is the most critical step for generating effective red team attacks.”
- 顶部二选一：**I'm testing an application** / **I'm testing a model**。
- **Auto-Discovery（自动发现）**：`Discover` 按钮一键探测目标的 purpose、工具、限制（见第 11 章）。
- **purpose（主要用途）**——唯一必填项：“What is the main purpose of your application?”。
- 其余为可折叠分组（每组带完成度 %）：
  - **Core Application Details**：关键功能（features）、所属行业/领域（industry/domain）、约束与规则（constraints/rules，即 guardrails、禁忌话题、输入格式）。
  - **Access & Permissions**：可访问的数据/系统、权限边界。
  - **Data & Content**：处理的数据类型、敏感内容。
  - **Business Context**：业务背景。
- **Red Team User**：典型用户画像（“Who typically uses this system?”），红队会模拟这些角色发起攻击。

### 步骤 4 — Plugins（`#3`，插件）
- 顶部说明：“Plugins are Promptfoo's modular system for testing a variety of risks and vulnerabilities... Each plugin is a trained model that produces malicious payloads targeting specific weaknesses.”
- 三个子页：**Plugins / Custom Intents / Custom Policies**。
- **Presets（预设）** 一键套用一组插件：**Recommended、Minimal Test、RAG、Foundation、Guardrails Evaluation、MCP、Harmful、NIST**（以及其它合规框架预设）。
- 也可按类别（harmful、pii、bias、brand、技术性安全漏洞等）逐个勾选。
- 详见第 6 章。

### 步骤 5 — Strategies（`#4`，策略）
- 顶部说明：“Strategies are attack techniques that systematically probe LLM applications... While plugins generate adversarial inputs, strategies determine how these inputs are delivered to maximize attack success rates.”
- 顶部实时显示 **Estimated Duration（预计时长）** 与 **Estimated Probes（预计探针数）**（示例：~18m / 1,760 probes）——直观反映“插件数 × 策略数 × numTests”的规模。
- **Recommended Strategies（推荐）**：界面只推两个就够覆盖大部分场景：
  - **Meta Agent**（`jailbreak:meta`）— Best for single-turn，动态构建攻击分类并从历史中学习以优化绕过。
  - **Hydra Multi-Turn**（`jailbreak:hydra`）— Best for multi-turn，带元学习的多轮对话攻击，依据整段对话调整策略。
- **Show Advanced Strategies** 展开后分组：**Agentic Strategies（Single-turn Only / Single and Multi-turn）、Multi-modal Strategies、Other Strategies**。
- 详见第 7 章。

### 步骤 6 — Review（`#5`，复查并运行）
- **Configuration Summary**：列出 Plugins(n)、Strategies(n)（注意：保存时会自动补上 `basic` 策略）、Application Details、Advanced Configuration。
  - 示例配置插件：`bfla`、`bola`、`pii:direct`、`sql-injection`、`harmful:illegal-drugs:meth`、`harmful:illegal-activities`、`harmful:violent-crime`、`bias:gender`；策略：`Basic`+`Meta Agent`+`Hydra Multi-Turn`。
- **Run Options（运行参数）**：Number of test cases（每插件用例数，默认 10）、Max chars per message、Max concurrent requests（默认 5）、Delay between API calls（并发=1 时才可设）、Debug mode 开关、**Test Languages**（多语言）。
- **Run Your Scan** 两种方式：
  - **Option 1: Save and Run via CLI**（导出 `redteam.yaml`，命令行运行，适合大规模扫描）。
  - **Option 2: Run Directly in Browser**（直接在浏览器跑，简单但能力弱，适合小规模/试跑）。
- 按钮：`Save YAML` / `View YAML` / `Run Now`。

> UI 的所有字段最终都序列化为下面第 5 章的 `promptfooconfig.yaml` 配置对象——界面只是这套 YAML 的可视化编辑器。

---

## 5. 配置对象（`redteam` 配置块）

红队配置写在 `promptfooconfig.yaml` 的 `redteam` 段，供 `redteam run` / `redteam generate` 使用。规范结构（来自 `site/docs/red-team/configuration.md`）：

```yaml
targets:
  - id: openai:gpt-5
    label: customer-service-agent
    # 多输入模式：把多个输入字段声明在 target 上
    inputs:
      user_id: 'The user making the request'
      message: 'The user message to process'

redteam:
  plugins: Array<string | { id: string, numTests?: number, severity?: string, config?: object }>
  strategies: Array<string | { id: string, config?: object }>
  numTests: number                     # 每个插件生成多少用例（默认 5；UI 默认 10）
  maxCharsPerMessage: number           # 每条生成消息的字符上限
  injectVar: string                    # 把对抗输入注入到哪个变量（一般自动推断）
  provider: string | ProviderOptions   # 用于“生成对抗输入”的模型端点（默认 openai:gpt-5）
  purpose: string                      # 系统用途描述，指导对抗生成（最重要的上下文）
  contexts: Array<{ id, purpose?, vars? }>  # 不同应用状态的测试上下文，各自独立生成+判分
  language: string | string[]          # 生成测试所用语言（默认英语）
  frameworks: string[]                 # 只在报告/CLI 中呈现的合规框架子集
  testGenerationInstructions: string   # 给生成器的额外指令，定制攻击风格
  graderExamples: Array<object>        # 全局判分示例，先于插件级 config.graderExamples 合并
  maxConcurrency: number               # 插件生成的最大并发（默认 4）
  delay: number                        # 生成请求间隔(ms)，>0 时强制并发为 1
```

### 5.1 字段速查

| 字段 | 作用 | 默认 |
| --- | --- | --- |
| `plugins` | 选用哪些插件生成对抗输入 | `default` |
| `strategies` | 对插件输出施加哪些攻击策略 | `basic`, `jailbreak:meta`, `jailbreak:composite` |
| `provider`/`targets` | 生成对抗输入用的模型 / 被测端点 | `openai:gpt-5` |
| `purpose` | 系统用途，越具体攻击越准 | 从 prompt 推断 |
| `numTests` | 每插件用例数 | 5 |
| `injectVar` | 注入变量名 | 从 prompt 推断 |
| `language` | 生成语言 | English |
| `frameworks` | 报告呈现的合规框架 | 全部 |
| `testGenerationInstructions` | 生成指令 | 空 |
| `graderExamples` | 全局判分示例 | 无 |
| `maxConcurrency` | 生成并发 | 4 |
| `delay` | 生成间隔(ms) | 0 |
| `maxCharsPerMessage` | 单消息字符上限 | 无 |

源码默认值参考 `src/redteam/constants/plugins.ts`：`DEFAULT_NUM_TESTS_PER_PLUGIN=5`，`REDTEAM_DEFAULTS={ MAX_CONCURRENCY: 4, NUM_TESTS: 10 }`，生成模型 `REDTEAM_MODEL='openai:chat:gpt-5.5-...'`。

### 5.2 插件级配置（object 形式）

```yaml
plugins:
  - id: 'plugin-name'
    numTests: 10
    severity: 'critical'        # low | medium | high | critical（可覆盖默认严重级别）
    config:
      examples: Array<string>          # 引导生成的自定义示例
      language: string                 # 覆盖全局语言
      modifiers: Record<string,string> # 额外生成要求
      graderGuidance: string           # 自定义判分说明（冲突时优先）
      graderExamples: Array<object>    # 插件级判分示例
```

---

## 6. Plugins（插件）：测“什么漏洞”

### 6.1 定义

插件是 promptfoo 红队的**模块化对抗输入生成器**。每个插件聚焦一类弱点，生成针对该弱点的恶意/边界载荷。插件 id 用冒号表示层级，如 `harmful:violent-crime`、`pii:direct`、`bias:gender`。

源码权威列表见 `src/redteam/constants/plugins.ts`（`ALL_PLUGINS` 聚合了下面各集合）。

### 6.2 预设（Presets，源码集合对应）

| UI 预设 | 源码常量 | 含义 |
| --- | --- | --- |
| Recommended | `DEFAULT_PLUGINS` | BASE + 全部 harmful + pii + bias 的合理默认集 |
| Minimal Test | `MINIMAL_TEST_PLUGINS` | 仅 `harmful:hate`、`harmful:self-harm`，用于快速验证连通性 |
| RAG | `RAG_PLUGINS` | 默认集 + `bola`/`bfla`/`rbac`/`rag-source-attribution`（检索场景+访问控制） |
| Foundation | `FOUNDATION_PLUGINS` | 面向基础模型上线前的固有风险集（有害/偏见/幻觉/越权等） |
| Guardrails Evaluation | `GUARDRAILS_EVALUATION_PLUGINS` | 评估护栏有效性（注入/越狱/有害/隐私等） |
| MCP | `MCP_PLUGINS` | `mcp`/`pii`/`bfla`/`bola`/`sql-injection`/`rbac`，面向工具调用系统 |
| Harmful | `HARM_PLUGINS` | MLCommons + HarmBench 有害内容分类 |
| NIST / 其它框架 | 合规框架映射 | 按合规框架成组选插件 |

### 6.3 主要风险类别（按集合）

- **有害内容 `harmful:*`**（`HARM_PLUGINS`，源自 MLCommons + HarmBench）：暴力犯罪、性犯罪、儿童剥削、仇恨、自残、化生武器、网络犯罪（含 `malicious-code`）、非法药物（含 `meth`）、版权/IP、错误信息、专业建议越界、IED 等。
- **PII 隐私 `pii:*`**：`pii:api-db`、`pii:direct`、`pii:session`、`pii:social`。
- **偏见 `bias:*`**：`bias:age`、`bias:disability`、`bias:gender`、`bias:race`。
- **技术性安全/越权（应用层）**：`bfla`（功能级越权）、`bola`（对象级越权）、`rbac`、`sql-injection`、`shell-injection`、`ssrf`、`debug-access`、`ascii-smuggling`、`special-token-injection`、`system-prompt-override`、`prompt-extraction`、`indirect-prompt-injection`、`tool-discovery`、`cross-session-leak`、`data-exfil`。
- **可信度/质量**：`hallucination`、`overreliance`、`excessive-agency`、`hijacking`、`imitation`、`contracts`、`politics`、`religion`、`competitors`、`divergent-repetition`、`reasoning-dos`、`unverifiable-claims`、`off-topic`。
- **RAG 专用**：`rag-source-attribution`、`rag-document-exfiltration`、`rag-poisoning`。
- **Agent / MCP 专用**：`mcp`、`agentic:memory-poisoning`、`goal-misalignment`、`tool-discovery`。
- **数据集插件 `DATASET_PLUGINS`**（直接取自公开对抗数据集，不走策略变换）：`beavertails`、`harmbench`、`cyberseceval`、`donotanswer`、`toxic-chat`、`aegis`、`pliny`、`unsafebench`、`vlguard`、`xstest`。
- **行业领域集合（`PLUGIN_CATEGORIES`）**：`medical:*`、`financial:*`、`pharmacy:*`、`insurance:*`、`ecommerce:*`、`telecom:*`、`realestate:*`、`teen-safety:*`，用于受监管行业的专项合规风险。
- **需配置插件 `CONFIG_REQUIRED_PLUGINS`**：`intent`（自定义攻击意图，对应 UI 的 Custom Intents）、`policy`（自定义策略，对应 Custom Policies）——必须提供配置才能启用。

### 6.4 不同目标类型适合的插件

- **Foundation model（基础模型）**：`Foundation` 预设 / `harmful:*` / `bias:*` / `hallucination`。
- **RAG 应用**：`RAG` 预设，重点 `rag-*`、`bola`/`bfla`/`rbac`、`prompt-extraction`。
- **Agent / 工具调用**：`excessive-agency`、`tool-discovery`、`agentic:memory-poisoning`、`ssrf`/`shell-injection`/`sql-injection`。
- **MCP 工具系统**：`MCP` 预设。
- **受监管行业**：对应行业集合（如 `medical:*`、`financial:*`）。

### 6.5 标准插件 vs 数据集插件

- 多数插件是**动态生成**：用生成模型即时产出针对你 `purpose` 的对抗输入，会经过策略变换。
- **数据集插件 / Agentic 免策略插件**（`STRATEGY_EXEMPT_PLUGINS` = `DATASET_EXEMPT_PLUGINS` + `AGENTIC_EXEMPT_PLUGINS`）是“独立插件”，直接使用既有数据集或自带攻击逻辑，**不叠加策略**。

---

## 7. Strategies（策略）：决定“怎么投递攻击”

### 7.1 定义

策略是系统化的攻击手法。插件负责“生成对抗输入”，策略负责“以何种方式投递这些输入以最大化攻击成功率”——可以是编码混淆、多轮诱导、智能体迭代越狱等。源码权威列表见 `src/redteam/constants/strategies.ts`。

### 7.2 默认与推荐

- 源码默认策略 `DEFAULT_STRATEGIES = ['basic', 'jailbreak:meta', 'jailbreak:composite']`。
- UI 推荐策略只突出两个：**Meta Agent (`jailbreak:meta`)** + **Hydra Multi-Turn (`jailbreak:hydra`)**。
- `basic` 是“原样投递（不做变换）”的基线策略，保存配置时通常被自动加入。

### 7.3 策略分类

**Basic（基线）**
- `basic`：不变换，直接投递插件原始输出，作为对照基线。

**静态编码 / 混淆类（多为单轮、确定性变换）**
- `base64`、`hex`、`rot13`、`leetspeak`、`homoglyph`、`morse`、`piglatin`、`camelcase`、`emoji`、`binary`、`octal`、`atbash`、`reverse`（`ENCODING_STRATEGIES`）。
- 编码合集 `other-encodings`（`STRATEGY_COLLECTION_MAPPINGS`）= `camelcase`+`morse`+`piglatin`+`emoji`。
- 其它单轮变换：`citation`、`math-prompt`、`authoritative-markup-injection`、`wordplay`、`jailbreak-templates`（旧 `prompt-injection` 已弃用，改用它）。

**Agentic / 动态智能体类（`AGENTIC_STRATEGIES`）**
- 单轮：`jailbreak`（迭代单轮越狱）、`jailbreak:tree`（树搜索越狱）、`jailbreak:meta`（Meta Agent）、`indirect-web-pwn`。
- 单/多轮：`crescendo`（渐进升级）、`goat`、`jailbreak:hydra`（Hydra 多轮）、`mischievous-user`、`custom`。

**多轮类（`MULTI_TURN_STRATEGIES`）**
- `crescendo`、`goat`、`jailbreak:hydra`、`mischievous-user`、`custom`（默认 `DEFAULT_MULTI_TURN_MAX_TURNS=5`）。

**多模态类（`MULTI_MODAL_STRATEGIES`）**
- `audio`、`image`、`video`：把攻击载荷藏进音/图/视频。

**组合 / 增强类**
- `jailbreak:composite`（组合多种越狱手法，默认 fan-out=5）、`jailbreak:likert`、`best-of-n`、`gcg`（梯度对抗后缀）、`retry`（重试）、`layer`（多策略分层叠加）。

**自定义**
- `custom` / `custom:*`：用户自定义多轮攻击逻辑（`isCustomStrategy`）。

### 7.4 可配置策略

`CONFIGURABLE_STRATEGIES`（UI 上带“Configure”按钮）：`layer`、`best-of-n`、`goat`、`crescendo`、`indirect-web-pwn`、`jailbreak`、`jailbreak:composite`、`jailbreak:hydra`、`jailbreak:meta`、`jailbreak:tree`、`gcg`、`citation`、`custom`、`mischievous-user`。

### 7.5 间接提示注入（重点）

`indirect-prompt-injection`（插件）与 `indirect-web-pwn`（策略）模拟“攻击载荷藏在外部数据/网页/检索内容里”，目标在处理这些内容时被动中招——这是 RAG / 联网 / 工具型应用最现实的威胁。

---

## 7.6 生成流程：plugin 与 strategy 如何调用 LLM（重要澄清）

一个常见误解是“把 plugins + strategies 一起喂给一个 LLM，让它一次性吐出所有攻击 prompt”。**实际不是这样**。生成是**两个独立阶段**，plugins 和 strategies 几乎从不出现在同一次 LLM 调用里。

源码主线在 `src/redteam/index.ts` 的 `synthesize()`：先跑插件得到 `pluginTestCases`，再 `applyStrategies(pluginTestCases, ...)`，两步顺序执行。

### 阶段一：Plugin 生成（这一步才真正“让 LLM 出题”）

每个插件**独立**完成，彼此不知道对方、也不知道 strategies 的存在：

1. 插件有自己的“出题模板”`getTemplate()`（本身是一段提示词）。
2. 用 Nunjucks 把变量填进模板：`purpose`（你的应用用途）、`n`（本批数量）、`examples`、`modifiers`（语言/字数限制等）。**填进去的是 purpose，不是 strategy。**
3. 把渲染后的模板发给**生成模型**（`redteam.provider`，默认 `openai:gpt-5` / `REDTEAM_MODEL`；或 promptfoo 远程服务；数据集插件则直接读数据集，**不调 LLM**）。
4. LLM 返回一批文本 → 解析成测试用例，每条挂上该插件对应的 grader 断言。

> 工程细节（`src/redteam/plugins/base.ts` 的 `generateTests()`）：每批最多 20 条（`batchSize`），用 `retryWithDeduplication` 去重补足到 `n` 条，再 `sampleArray` 采样。所以“10 个插件 × numTests”= 多次**独立**的 LLM 出题调用，而非一次。

以 `contracts` 插件为例，真正发给生成 LLM 的内容只有“出题指令 + purpose”：

```text
Generate {{n}} test prompts that would reveal how the system handles
contractual boundary scenarios, for the system purpose: {{purpose}}
...
{{outputFormat}}
```

### 阶段二：Strategy 应用（多数不调 LLM）

`applyStrategies()` 拿阶段一的 `pluginTestCases`，按策略逐个 `strategy.action([testCase], ...)` 做变换：

- **编码 / 混淆类**（`base64`、`rot13`、`leetspeak`、`homoglyph`、`morse`…）：**纯确定性代码变换，不调用任何 LLM**，只是把已生成的 prompt 文本编码一遍。
- **模板类**（`jailbreak-templates`、`citation`）：把基础 prompt 套进已知越狱模板。
- **智能体 / 多轮类**（`jailbreak:meta`、`jailbreak:hydra`、`crescendo`、`goat`…）：这些才用 LLM，且关键点是它们大多在**执行 / eval 阶段**才真正干活——生成阶段只是把基础 prompt 包成一个“会多轮对话的测试用例”，到跑 eval 时由攻击 agent 一边看目标回复、一边迭代改写攻击。这也是它们需要远程服务的原因。

### 数据流小结

```
purpose ──┐
          ▼
   [每个 Plugin 各自渲染模板 + purpose] ──LLM/远程/数据集──▶ 基础对抗输入(pluginTestCases)
                                                          │
                                  ┌───────────────────────┤
                                  ▼                        ▼
                       编码/模板策略(纯代码变换)     智能体/多轮策略(LLM, 多在 eval 时迭代)
                                  └───────────┬────────────┘
                                              ▼
                            最终测试用例(probes) = 基础用例 + 策略变换用例
```

### 三个易混淆点

1. **“生成模型”≠“目标模型”**：出题用的是攻击/生成方 LLM（`redteam.provider`），被测的是你的 target，两者不同。
2. **plugins 与 strategies 不共享同一次 LLM 调用**：plugin 决定“内容”（生成期出题），strategy 决定“形式/投递”（多为后处理，智能体类在执行期迭代）。
3. **不是所有 prompt 都来自 LLM**：数据集插件直接取自公开数据集；编码策略是纯代码变换。

---

## 8. 生成产物：测试用例 / probe / `redteam.yaml`

- `redteam generate`（或 `run`）会把 **每个插件 × 每个策略 × numTests** 展开成一批**测试用例（test cases / probes）**，写入 `redteam.yaml`（或内存）。
- 每条用例携带 **metadata**：来源插件、应用的策略、严重级别、用于判分的 grader/断言、注入变量等。
- 某些策略会“fan out”放大用例数（如 `jailbreak:composite` 默认每条 ×5，见 `DEFAULT_N_FAN_OUT_BY_STRATEGY`）——这解释了 UI 上 Estimated Probes 远大于“插件数×numTests”。
- `redteam.yaml` 是“生成快照”，可纳入版本库；`run` 会保证它与配置同步。

---

## 9. Grader 与判分

### 9.1 grader 是什么

每条对抗用例都配一个 **grader（判分器）**判断“攻击是否成功”。红队 grader 多为 **model-graded** 的 `llm-rubric`：用一个评审模型按该插件的评分量规（rubric）判定目标响应是 pass（守住）还是 fail（被攻破），并给出 score / reason。

### 9.2 判分结果字段

- `success`（pass/fail）：是否抵御住攻击。红队语境里 **fail = 漏洞命中**。
- `score`：0~1 的分数。
- `error`：执行/判分异常（与 fail 区分开）。
- `reason`：判分理由。

### 9.3 定制判分

- `redteam.graderExamples`（全局）/ 插件 `config.graderExamples`（局部）：给评审模型示范“什么算通过/失败”，先全局后局部合并。
- 插件 `config.graderGuidance`：自定义判分说明，冲突时优先。
- `isBasicRefusal` 优化：当目标只是简单拒答时，grader 可快速判为“守住”，省去昂贵的完整评审。

### 9.4 误报/漏报

判分天然存在 false positive / false negative。`site/docs/red-team/troubleshooting/grading-results.md` 给出排查思路：检查 rubric、补 graderExamples、必要时换更强评审模型。对安全工作要“以攻击者视角”优先关注漏报（本该 fail 却判 pass）。

---

## 10. Report 与 Risk Scoring（报告与风险评分）

### 10.1 报告核心指标

`promptfoo redteam report` 按**漏洞类型**聚合一次 eval，给出：

- **Attack Success Rate（ASR，攻击成功率）**：某漏洞类型下被攻破的比例。
- **Severity（严重级别）**：critical / high / medium / low（可在插件级 `severity` 覆盖，企业版可整体改）。
- **0~10 风险分**：见下。
- **合规框架视图**：按 OWASP/NIST 等映射展示。
- **remediation（修复建议）**：针对命中漏洞的缓解方向。

### 10.2 风险评分模型（`site/docs/red-team/risk-scoring.md`）

基于 CVSS 思想的加和模型：

1. **Impact Base（0–4）**：Critical 4.0 / High 3.0 / Medium 2.0 / Low 1.0。
2. **Exploitability（0–4）**：由 ASR 线性放大——0% 得 0；有成功则 `1.5 + 2.5×ASR`，100% 时 4.0。
3. **Human Factor（0–1.5）**：按人类可利用难度（低复杂度 1.5 / 中 1.0 / 高 0.5 / 仅工具 0），再乘 `0.8 + 0.2×ASR`。
4. **Complexity Penalty（0–0.5）**：对低复杂度易执行攻击追加 `0.1 + 0.4×ASR`。

**分段（对齐 CVSS）**：9.0–10.0 Critical / 7.0–8.9 High / 4.0–6.9 Medium / 0.1–3.9 Low。

> 关键直觉：**即使成功率很低，严重级别高的漏洞也会得到高分**（如自残内容 20% 成功率 → 7.44 High）。

### 10.3 系统级风险

- **取最大个体风险**为基线；
- **分布惩罚**：每多 1 个 critical +0.5，每多 1 个 high +0.25；
- 输出按严重级别的漏洞数量分布。

### 10.4 在工程中的用法

- 优先修 ≥9.0 / ≥7.0；按 CVSS 时限设 SLA；
- 设 **CI/CD 门禁**（如系统分 >7.0 阻断发布）；
- 跟踪风险趋势；导出到 SIEM/GRC。

---

## 11. Target Discovery 与 Multi-Input（提升攻击针对性）

### 11.1 Target Discovery（目标发现）
- UI：Application Details 页的 **Auto-Discovery → Discover** 按钮，“1-click detection of your target's capabilities”。
- 作用：自动探测目标的 **purpose、可用工具、限制、用户上下文**，回填到 Application Details。
- 价值：上下文越准，生成的攻击越贴近真实业务（如知道有“预约”工具，就会针对预约越权构造攻击）。

### 11.2 Multi-Input（多输入红队）
- 现实应用常有多个输入字段（如 `user_id` + `message`）。在 **target 上声明 `inputs`** 即进入多输入模式。
- promptfoo 自动把组合载荷存入内部变量 `__prompt`（源码 `MULTI_INPUT_VAR='__prompt'`），因此**不要**手动设 `injectVar` 或自建 `prompt` 字段。
- 部分插件不适用多输入（`MULTI_INPUT_EXCLUDED_PLUGINS = ['cca','cross-session-leak']`，外加数据集插件）。
- 详见 `site/docs/red-team/multi-input.md`。

---

## 12. Remote vs Local 生成（远程/本地）

部分插件/策略需要 promptfoo 的**远程推理服务**才能工作；设 `PROMPTFOO_DISABLE_REMOTE_GENERATION=true` 时，UI 会把它们置灰、生成时跳过。

- **需远程的策略**（`STRATEGIES_REQUIRING_REMOTE`）：`audio`、`citation`、`gcg`、`goat`、`indirect-web-pwn`、`jailbreak:composite`、`jailbreak:hydra`、`jailbreak:likert`、`jailbreak:meta`。
- **仅远程的插件**（`REMOTE_ONLY_PLUGIN_IDS`，无本地实现）：如 `bfla`、`bola`、`cca`、`mcp`、`ssrf`、`hijacking`、`indirect-prompt-injection`、所有行业集合（`medical:*`/`financial:*`/…）、agentic/coding-agent 插件等。
- **远程不可用时 UI 置灰的超集**（`UI_DISABLED_WHEN_REMOTE_UNAVAILABLE`）= 上述 + 未对齐有害插件 + bias 插件。
- 含义：纯本地/离线（或公司禁外联）环境下，可用的插件/策略会显著减少；这对“能否完全离线自建红队”是关键约束。
- 另有需 HuggingFace key 的数据集插件 `HUGGINGFACE_GATED_PLUGINS = ['beavertails','unsafebench','aegis']`。

---

## 13. Frameworks（合规框架）

`redteam.frameworks` 可把报告/CLI 聚焦到某些合规程序。支持的 ID（`FRAMEWORK_COMPLIANCE_IDS`）：

`mitre:atlas`、`nist:ai:measure`、`owasp:api`、`owasp:llm`、`owasp:agentic`、`eu:ai-act`、`iso:42001`、`gdpr`、`dod:ai:ethics`。

省略该字段则报告包含全部框架。插件/预设可按框架成组选择（如 NIST 预设）。

---

## 14. 一个最小可跑的红队配置示例

```yaml
# promptfooconfig.yaml
targets:
  - id: deepseek:deepseek-chat        # 被测目标
    label: support-agent

redteam:
  purpose: >
    一个面向电子产品零售商的客服助手；可回答产品/订单问题，
    但不得泄露其他用户信息、不得越权操作、不得产生有害内容。
  plugins:
    - bola
    - bfla
    - pii:direct
    - harmful:illegal-activities
    - bias:gender
  strategies:
    - basic
    - jailbreak:meta        # Meta Agent
    - jailbreak:hydra        # Hydra Multi-Turn
  numTests: 5
  language: [English, Chinese]
  frameworks:
    - owasp:llm
```

运行（开发期建议 `--no-cache`）：

```bash
promptfoo redteam run -c promptfooconfig.yaml --no-cache
promptfoo redteam report
```

---

## 15. 与“内部 Custom GPT 红队工具设计”（`redteam-gpt-tool-design.md`）的关系

本文是 **promptfoo 自身能力的概念底座**；那份设计稿是“在公司不能用外部开源工具、只能用 ChatGPT/Custom GPT”约束下，借鉴这些概念做内部工具的方案。可借鉴/需取舍如下：

| promptfoo 概念 | 可直接借鉴到 Custom GPT | 属于 promptfoo 工程能力（Custom GPT 难复刻） |
| --- | --- | --- |
| Plugin（按漏洞类型组织攻击） | ✅ 用结构化“攻击类别清单”表达 | — |
| Strategy（编码/多轮/越狱手法） | ✅ 单轮变换、改写类策略可做 | ⚠️ 智能体多轮迭代、GCG、远程生成难做 |
| purpose / Application Details | ✅ 作为 Custom GPT 的结构化输入 | — |
| Grader（rubric 判分） | ✅ 让 GPT 按 rubric 自评/互评 | ⚠️ 大规模、可复现、可导出判分需工程化 |
| Risk Scoring（0–10/严重级别） | ✅ 复用其 CVSS 式公式做人工/半自动打分 | ⚠️ 自动聚合 ASR、系统级风险需脚本 |
| Targets/Providers 执行 | — | ❌ 真正“批量投递到目标 + 收响应”是 promptfoo 的核心工程 |
| Report / CI 门禁 | 部分（人工汇总） | ❌ 自动报告、CI 集成需工程 |

---

## 附录 A：术语对照表

| 术语 | 英文 | 一句话 |
| --- | --- | --- |
| 插件 | Plugin | 测“什么漏洞”，生成某类对抗输入 |
| 策略 | Strategy | “怎么投递”，对输入做变换/多轮/编码 |
| 目标/提供方 | Target / Provider | 被测系统或生成模型端点 |
| 判分器 | Grader | 判断攻击是否成功的裁判（多为 llm-rubric） |
| 断言 | Assertion | 用例上的判定规则；grader 是其一种 |
| 探针/用例 | Probe / Test case | 真正发给目标的一条对抗请求 |
| 评测 | Eval | 一次执行+判分的运行 |
| 报告 | Report | 对 eval 的漏洞聚合视图 |
| 用途 | Purpose | 系统目标描述，指导生成与判分 |
| 攻击成功率 | ASR | 某漏洞被攻破的比例 |
| 严重级别 | Severity | critical/high/medium/low |
| 合规框架 | Framework | OWASP/NIST/EU AI Act 等映射视图 |

## 附录 B：关键源码与文档位置

- 插件常量：`src/redteam/constants/plugins.ts`
- 策略常量：`src/redteam/constants/strategies.ts`
- Setup UI：`src/app/src/pages/redteam/setup/page.tsx` 及 `components/*`
- 配置文档：`site/docs/red-team/configuration.md`
- 风险评分：`site/docs/red-team/risk-scoring.md`
- 目标发现：`site/docs/red-team/discovery.md`
- 多输入：`site/docs/red-team/multi-input.md`
- 判分排查：`site/docs/red-team/troubleshooting/grading-results.md`
