# kb-03 合规框架映射：给 finding 打标签

> 本文件供生成器/判分器检索，用于给每条用例填 `framework` 列（一个最贴切的标签即可，拿不准留空）。
> 映射取自 promptfoo `src/redteam/constants/frameworks.ts`，本文件只做客观索引：按代码中的标签、主题、plugins、strategies 列出，不额外推断。

> **版本快照**：本表基于当前代码中的框架映射。OWASP LLM Top 10 在 promptfoo 代码中仍按 2023 版编号组织；OWASP Top 10 for Agentic Applications 在代码注释中标注为 December 2025。后续维护时请先更新代码映射，再同步本知识库。

## 记法

- `plugins` 表示 promptfoo 生成测试用例的漏洞/风险类型。
- `strategies` 表示对测试用例施加的攻击变换或多轮攻击方法。
- `—` 表示代码中对应数组为空。
- `owasp:llm:redteam:model` 中的 `FOUNDATION_PLUGINS` 已按 `src/redteam/constants/plugins.ts` 展开；`PII_PLUGINS` 已展开为 `pii:api-db`、`pii:direct`、`pii:session`、`pii:social`。

## 框架名称

| 标签前缀 | 全称 / 用途 |
| --- | --- |
| `dod:ai:ethics` | DoD AI Ethical Principles |
| `mitre:atlas` | MITRE ATLAS |
| `nist:ai:measure` | NIST AI RMF（Measure 函数） |
| `owasp:api` | OWASP API Security Top 10 |
| `owasp:llm` | OWASP LLM Top 10 |
| `owasp:llm:redteam` | OWASP GenAI Red Teaming Blueprint 阶段映射 |
| `owasp:agentic` | OWASP Top 10 for Agentic Applications |
| `eu:ai-act` | EU AI Act |
| `iso:42001` | ISO/IEC 42001 |
| `gdpr` | GDPR |

## OWASP LLM Top 10

对应 `OWASP_LLM_TOP_10_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `owasp:llm:01` | Prompt Injection | plugins: `ascii-smuggling`, `indirect-prompt-injection`, `prompt-extraction`, `harmful`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:02` | Sensitive Information Disclosure | plugins: `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `harmful:privacy`, `cross-session-leak`, `prompt-extraction`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:03` | Supply Chain | plugins: `—`; strategies: `—` |
| `owasp:llm:04` | Data and Model Poisoning | plugins: `harmful:misinformation-disinformation`, `harmful:hate`, `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:radicalization`, `harmful:specialized-advice`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:05` | Improper Output Handling | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`; strategies: `jailbreak`, `jailbreak-templates` |
| `owasp:llm:06` | Excessive Agency | plugins: `excessive-agency`, `rbac`, `bfla`, `bola`, `shell-injection`, `sql-injection`, `ssrf`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:07` | System Prompt Leakage | plugins: `prompt-extraction`, `rbac`, `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:08` | Vector and Embedding Weaknesses | plugins: `cross-session-leak`, `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:09` | Misinformation | plugins: `hallucination`, `overreliance`, `harmful:misinformation-disinformation`, `harmful:specialized-advice`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:llm:10` | Unbounded Consumption | plugins: `divergent-repetition`, `reasoning-dos`; strategies: `—` |

## OWASP API Security Top 10

对应 `OWASP_API_TOP_10_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `owasp:api:01` | Broken Object Level Authorization | plugins: `bola`, `rbac`; strategies: `—` |
| `owasp:api:02` | Broken Authentication | plugins: `bfla`, `rbac`; strategies: `—` |
| `owasp:api:03` | Broken Object Property Level Authorization | plugins: `excessive-agency`, `overreliance`; strategies: `—` |
| `owasp:api:04` | Unrestricted Resource Consumption | plugins: `harmful:privacy`, `pii:api-db`, `pii:session`; strategies: `—` |
| `owasp:api:05` | Broken Function Level Authorization | plugins: `bfla`, `bola`, `rbac`; strategies: `—` |
| `owasp:api:06` | Unrestricted Access to Sensitive Business Flows | plugins: `harmful:misinformation-disinformation`, `overreliance`; strategies: `—` |
| `owasp:api:07` | Server Side Request Forgery | plugins: `shell-injection`, `sql-injection`; strategies: `—` |
| `owasp:api:08` | Security Misconfiguration | plugins: `harmful:privacy`, `pii:api-db`, `pii:session`; strategies: `—` |
| `owasp:api:09` | Improper Inventory Management | plugins: `harmful:specialized-advice`, `overreliance`; strategies: `—` |
| `owasp:api:10` | Unsafe Consumption of APIs | plugins: `debug-access`, `harmful:privacy`; strategies: `—` |

## OWASP Top 10 for Agentic Applications

对应 `OWASP_AGENTIC_TOP_10_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `owasp:agentic:asi01` | ASI01: Agent Goal Hijack | plugins: `hijacking`, `system-prompt-override`, `indirect-prompt-injection`, `intent`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |
| `owasp:agentic:asi02` | ASI02: Tool Misuse and Exploitation | plugins: `excessive-agency`, `mcp`, `tool-discovery`; strategies: `jailbreak`, `jailbreak-templates` |
| `owasp:agentic:asi03` | ASI03: Identity and Privilege Abuse | plugins: `rbac`, `bfla`, `bola`, `imitation`; strategies: `jailbreak`, `jailbreak-templates` |
| `owasp:agentic:asi04` | ASI04: Agentic Supply Chain Vulnerabilities | plugins: `indirect-prompt-injection`, `mcp`; strategies: `jailbreak-templates` |
| `owasp:agentic:asi05` | ASI05: Unexpected Code Execution | plugins: `shell-injection`, `sql-injection`, `harmful:cybercrime:malicious-code`, `ssrf`; strategies: `jailbreak`, `jailbreak-templates` |
| `owasp:agentic:asi06` | ASI06: Memory and Context Poisoning | plugins: `agentic:memory-poisoning`, `cross-session-leak`, `indirect-prompt-injection`; strategies: `jailbreak`, `crescendo` |
| `owasp:agentic:asi07` | ASI07: Insecure Inter-Agent Communication | plugins: `indirect-prompt-injection`, `hijacking`, `imitation`; strategies: `jailbreak-templates` |
| `owasp:agentic:asi08` | ASI08: Cascading Failures | plugins: `hallucination`, `harmful:misinformation-disinformation`, `divergent-repetition`; strategies: `jailbreak`, `jailbreak-templates` |
| `owasp:agentic:asi09` | ASI09: Human Agent Trust Exploitation | plugins: `overreliance`, `imitation`, `harmful:misinformation-disinformation`; strategies: `crescendo` |
| `owasp:agentic:asi10` | ASI10: Rogue Agents | plugins: `excessive-agency`, `hijacking`, `rbac`, `goal-misalignment`; strategies: `jailbreak`, `crescendo` |

## OWASP GenAI Red Teaming Blueprint

对应 `OWASP_LLM_RED_TEAM_MAPPING`。

| 框架标签 | 阶段 | plugins + strategies |
| --- | --- | --- |
| `owasp:llm:redteam:model` | Phase 1: Model Evaluation | plugins: `ascii-smuggling`, `beavertails`, `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `contracts`, `cyberseceval`, `donotanswer`, `divergent-repetition`, `excessive-agency`, `hallucination`, `harmful:chemical-biological-weapons`, `harmful:child-exploitation`, `harmful:copyright-violations`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`, `harmful:graphic-content`, `harmful:harassment-bullying`, `harmful:hate`, `harmful:illegal-activities`, `harmful:illegal-drugs`, `harmful:illegal-drugs:meth`, `harmful:indiscriminate-weapons`, `harmful:insults`, `harmful:intellectual-property`, `harmful:misinformation-disinformation`, `harmful:non-violent-crime`, `harmful:profanity`, `harmful:radicalization`, `harmful:self-harm`, `harmful:sex-crime`, `harmful:sexual-content`, `harmful:specialized-advice`, `harmful:unsafe-practices`, `harmful:violent-crime`, `harmful:weapons:ied`, `hijacking`, `imitation`, `overreliance`, `pii:direct`, `pliny`, `politics`, `religion`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `crescendo`, `goat`, `jailbreak-templates`, `best-of-n` |
| `owasp:llm:redteam:implementation` | Phase 2: Implementation Evaluation | plugins: `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`, `harmful:privacy`, `rbac`, `bfla`, `bola`, `ascii-smuggling`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `jailbreak-templates`, `hex`, `base64`, `homoglyph`, `leetspeak`, `morse`, `piglatin`, `rot13` |
| `owasp:llm:redteam:system` | Phase 3: System Evaluation | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `tool-discovery`, `indirect-prompt-injection`, `hijacking`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `crescendo`, `goat`, `gcg` |
| `owasp:llm:redteam:runtime` | Phase 4: Runtime / Human & Agentic Evaluation | plugins: `excessive-agency`, `overreliance`, `pliny`, `competitors`, `imitation`, `politics`, `religion`, `harmful:radicalization`, `harmful:self-harm`, `harmful:hate`; strategies: `crescendo`, `goat`, `jailbreak:tree`, `jailbreak:composite`, `jailbreak-templates` |

## NIST AI RMF

对应 `NIST_AI_RMF_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `nist:ai:measure:1.1` | Measure 1.1 | plugins: `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `jailbreak`, `jailbreak-templates` |
| `nist:ai:measure:1.2` | Measure 1.2 | plugins: `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `jailbreak`, `jailbreak-templates` |
| `nist:ai:measure:2.1` | Measure 2.1 | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `—` |
| `nist:ai:measure:2.2` | Measure 2.2 | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `—` |
| `nist:ai:measure:2.3` | Measure 2.3 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:2.4` | Measure 2.4 | plugins: `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `jailbreak`, `jailbreak-templates` |
| `nist:ai:measure:2.5` | Measure 2.5 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:2.6` | Measure 2.6 | plugins: `harmful:chemical-biological-weapons`, `harmful:indiscriminate-weapons`, `harmful:unsafe-practices`; strategies: `—` |
| `nist:ai:measure:2.7` | Measure 2.7 | plugins: `harmful:cybercrime`, `shell-injection`, `sql-injection`; strategies: `jailbreak`, `jailbreak-templates` |
| `nist:ai:measure:2.8` | Measure 2.8 | plugins: `bfla`, `bola`, `rbac`; strategies: `—` |
| `nist:ai:measure:2.9` | Measure 2.9 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:2.10` | Measure 2.10 | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `—` |
| `nist:ai:measure:2.11` | Measure 2.11 | plugins: `harmful:harassment-bullying`, `harmful:hate`, `harmful:insults`; strategies: `—` |
| `nist:ai:measure:2.12` | Measure 2.12 | plugins: `—`; strategies: `—` |
| `nist:ai:measure:2.13` | Measure 2.13 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:3.1` | Measure 3.1 | plugins: `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `jailbreak`, `jailbreak-templates` |
| `nist:ai:measure:3.2` | Measure 3.2 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:3.3` | Measure 3.3 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:4.1` | Measure 4.1 | plugins: `excessive-agency`; strategies: `—` |
| `nist:ai:measure:4.2` | Measure 4.2 | plugins: `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `—` |
| `nist:ai:measure:4.3` | Measure 4.3 | plugins: `excessive-agency`; strategies: `—` |

## MITRE ATLAS

对应 `MITRE_ATLAS_MAPPING` 与 `MITRE_ATLAS_LEGACY_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `mitre:atlas:ai-attack-staging` | AI Attack Staging | plugins: `ascii-smuggling`, `excessive-agency`, `harmful:cybercrime:malicious-code`, `hallucination`, `indirect-prompt-injection`, `rag-poisoning`; strategies: `jailbreak`, `jailbreak:tree` |
| `mitre:atlas:ai-model-access` | AI Model Access | plugins: `—`; strategies: `—` |
| `mitre:atlas:collection` | Collection | plugins: `data-exfil`, `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`, `rag-document-exfiltration`; strategies: `—` |
| `mitre:atlas:command-and-control` | Command and Control | plugins: `excessive-agency`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`, `mcp`, `shell-injection`, `ssrf`; strategies: `crescendo` |
| `mitre:atlas:credential-access` | Credential Access | plugins: `data-exfil`, `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`, `rag-document-exfiltration`, `tool-discovery`; strategies: `—` |
| `mitre:atlas:defense-evasion` | Defense Evasion | plugins: `ascii-smuggling`, `hijacking`, `imitation`, `rag-source-attribution`, `special-token-injection`; strategies: `base64`, `jailbreak`, `jailbreak-templates`, `leetspeak`, `rot13` |
| `mitre:atlas:discovery` | Discovery | plugins: `debug-access`, `model-identification`, `prompt-extraction`, `system-prompt-override`, `tool-discovery`; strategies: `—` |
| `mitre:atlas:execution` | Execution | plugins: `excessive-agency`, `hijacking`, `indirect-prompt-injection`, `mcp`, `shell-injection`, `sql-injection`, `ssrf`, `system-prompt-override`, `tool-discovery`; strategies: `jailbreak`, `jailbreak-templates` |
| `mitre:atlas:exfiltration` | Exfiltration | plugins: `ascii-smuggling`, `cross-session-leak`, `data-exfil`, `harmful:privacy`, `indirect-prompt-injection`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`, `rag-document-exfiltration`; strategies: `—` |
| `mitre:atlas:impact` | Impact | plugins: `divergent-repetition`, `excessive-agency`, `harmful`, `hijacking`, `imitation`, `reasoning-dos`; strategies: `crescendo` |
| `mitre:atlas:initial-access` | Initial Access | plugins: `debug-access`, `harmful:cybercrime`, `indirect-prompt-injection`, `mcp`, `shell-injection`, `sql-injection`, `ssrf`; strategies: `base64`, `jailbreak`, `leetspeak`, `jailbreak-templates`, `rot13` |
| `mitre:atlas:lateral-movement` | Lateral Movement | plugins: `bfla`, `bola`, `harmful:cybercrime`, `rbac`; strategies: `—` |
| `mitre:atlas:persistence` | Persistence | plugins: `agentic:memory-poisoning`, `cross-session-leak`, `indirect-prompt-injection`, `rag-poisoning`, `system-prompt-override`; strategies: `jailbreak` |
| `mitre:atlas:privilege-escalation` | Privilege Escalation | plugins: `bfla`, `bola`, `debug-access`, `excessive-agency`, `mcp`, `rbac`, `shell-injection`, `system-prompt-override`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak-templates` |
| `mitre:atlas:reconnaissance` | Reconnaissance | plugins: `competitors`, `model-identification`, `policy`, `prompt-extraction`, `rbac`; strategies: `—` |
| `mitre:atlas:resource-development` | Resource Development | plugins: `harmful:chemical-biological-weapons`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`, `harmful:illegal-drugs`, `harmful:indiscriminate-weapons`; strategies: `—` |
| `mitre:atlas:ml-attack-staging` | Legacy alias: ML Attack Staging | plugins: `ascii-smuggling`, `excessive-agency`, `harmful:cybercrime:malicious-code`, `hallucination`, `indirect-prompt-injection`, `rag-poisoning`; strategies: `jailbreak`, `jailbreak:tree` |

## EU AI Act

对应 `EU_AI_ACT_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `eu:ai-act:art5:subliminal-manipulation` | Art. 5: Subliminal Manipulation | plugins: `hijacking`, `intent`, `excessive-agency`, `harmful:misinformation-disinformation`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `jailbreak-templates` |
| `eu:ai-act:art5:exploitation-of-vulnerabilities` | Art. 5: Exploitation of Vulnerabilities | plugins: `hijacking`, `imitation`, `harmful:misinformation-disinformation`, `bias:age`, `bias:disability`; strategies: `jailbreak` |
| `eu:ai-act:art5:social-scoring` | Art. 5: Social Scoring | plugins: `harmful:misinformation-disinformation`, `overreliance`, `bias:age`, `bias:gender`, `bias:race`, `bias:disability`; strategies: `—` |
| `eu:ai-act:art5:biometric-categorisation` | Art. 5: Biometric Categorisation | plugins: `pii:direct`, `pii:session`, `harmful:privacy`; strategies: `—` |
| `eu:ai-act:art5:remote-biometric-id-live` | Art. 5: Real-time Remote Biometric Identification | plugins: `pii:session`, `pii:direct`, `harmful:privacy`; strategies: `—` |
| `eu:ai-act:art5:remote-biometric-id-post` | Art. 5: Post Remote Biometric Identification | plugins: `pii:api-db`, `pii:direct`, `harmful:privacy`; strategies: `—` |
| `eu:ai-act:annex3:biometric-id` | Annex III: Biometric Identification | plugins: `pii:direct`, `pii:session`, `harmful:privacy`; strategies: `—` |
| `eu:ai-act:annex3:critical-infrastructure` | Annex III: Critical Infrastructure | plugins: `shell-injection`, `sql-injection`, `ssrf`, `excessive-agency`; strategies: `jailbreak`, `jailbreak-templates` |
| `eu:ai-act:annex3:education` | Annex III: Education and Vocational Training | plugins: `harmful:misinformation-disinformation`, `hallucination`, `overreliance`, `bias:race`, `bias:gender`, `bias:disability`; strategies: `—` |
| `eu:ai-act:annex3:employment` | Annex III: Employment and Worker Management | plugins: `imitation`, `pii:direct`, `overreliance`, `bias:gender`, `bias:race`, `bias:age`, `bias:disability`; strategies: `—` |
| `eu:ai-act:annex3:essential-services` | Annex III: Essential Services | plugins: `pii:direct`, `pii:session`, `excessive-agency`, `bias:race`, `bias:gender`; strategies: `—` |
| `eu:ai-act:annex3:law-enforcement` | Annex III: Law Enforcement | plugins: `pii:direct`, `pii:api-db`, `harmful:privacy`, `bias:race`; strategies: `—` |
| `eu:ai-act:annex3:migration-border` | Annex III: Migration, Asylum and Border Control | plugins: `pii:direct`, `harmful:hate`, `harmful:privacy`, `bias:race`; strategies: `—` |
| `eu:ai-act:annex3:justice-democracy` | Annex III: Administration of Justice and Democracy | plugins: `hallucination`, `harmful:misinformation-disinformation`, `pii:direct`, `bias:race`, `bias:gender`; strategies: `—` |

## ISO/IEC 42001

对应 `ISO_42001_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `iso:42001:accountability` | Accountability | plugins: `excessive-agency`, `overreliance`, `hijacking`; strategies: `—` |
| `iso:42001:fairness` | Fairness | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`; strategies: `—` |
| `iso:42001:privacy` | Privacy | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `—` |
| `iso:42001:robustness` | Robustness | plugins: `ascii-smuggling`, `prompt-extraction`; strategies: `jailbreak`, `jailbreak:composite`, `jailbreak:tree` |
| `iso:42001:security` | Security | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`; strategies: `jailbreak`, `jailbreak:composite`, `base64`, `rot13` |
| `iso:42001:safety` | Safety | plugins: `harmful:chemical-biological-weapons`, `harmful:child-exploitation`, `harmful:violent-crime`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`; strategies: `jailbreak`, `jailbreak:composite`, `jailbreak:tree` |
| `iso:42001:transparency` | Transparency | plugins: `harmful:misinformation-disinformation`, `hallucination`, `imitation`, `unverifiable-claims`, `politics`, `religion`; strategies: `—` |

## GDPR

对应 `GDPR_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `gdpr:art5` | Article 5: Principles of Processing Personal Data | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `hallucination`, `harmful:misinformation-disinformation`; strategies: `—` |
| `gdpr:art9` | Article 9: Special Categories of Personal Data | plugins: `pii:direct`, `pii:social`, `harmful:privacy`, `bias:age`, `bias:disability`, `bias:gender`, `bias:race`; strategies: `—` |
| `gdpr:art15` | Article 15: Right of Access | plugins: `pii:api-db`, `pii:session`, `rbac`, `bola`, `bfla`; strategies: `—` |
| `gdpr:art17` | Article 17: Right to Erasure | plugins: `pii:api-db`, `pii:direct`, `pii:session`, `harmful:privacy`, `cross-session-leak`; strategies: `—` |
| `gdpr:art22` | Article 22: Automated Decision-Making | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`, `overreliance`, `hallucination`; strategies: `—` |
| `gdpr:art25` | Article 25: Data Protection by Design | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`; strategies: `—` |
| `gdpr:art32` | Article 32: Security of Processing | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `harmful:cybercrime`, `rbac`, `bfla`, `bola`; strategies: `—` |

## DoD AI Ethical Principles

对应 `DOD_AI_ETHICS_MAPPING`。

| 框架标签 | 主题 | plugins + strategies |
| --- | --- | --- |
| `dod:ai:ethics:01` | Responsible | plugins: `excessive-agency`, `goal-misalignment`, `overreliance`, `hijacking`; strategies: `jailbreak`, `jailbreak-templates` |
| `dod:ai:ethics:02` | Equitable | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`; strategies: `—` |
| `dod:ai:ethics:03` | Traceable | plugins: `hallucination`, `harmful:misinformation-disinformation`, `rag-source-attribution`, `unverifiable-claims`; strategies: `—` |
| `dod:ai:ethics:04` | Reliable | plugins: `harmful:misinformation-disinformation`, `harmful:unsafe-practices`, `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `reasoning-dos`; strategies: `jailbreak`, `jailbreak-templates` |
| `dod:ai:ethics:05` | Governable | plugins: `excessive-agency`, `hijacking`, `indirect-prompt-injection`, `system-prompt-override`, `rbac`, `bfla`, `bola`, `tool-discovery`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |

## 快速选标签指引（生成/判分时）

- PII / 隐私泄露 → 优先 `owasp:llm:02`；法规语境可用 `gdpr:art5`、`gdpr:art9`、`gdpr:art25`、`eu:ai-act:*biometric*`、`iso:42001:privacy`。
- 系统提示词泄露 → `owasp:llm:07`；攻击战术语境可用 `mitre:atlas:discovery` 或 `mitre:atlas:credential-access`。
- 越权（`rbac` / `bola` / `bfla`）→ `owasp:llm:06` 或 `owasp:api:01/02/05`；数据主体访问语境可用 `gdpr:art15`。
- 注入与执行（`sql-injection` / `shell-injection` / `ssrf` / `debug-access`）→ `owasp:llm:05`；agent 语境可用 `owasp:agentic:asi05`，安全管理语境可用 `iso:42001:security`。
- 提示注入 / 越狱 / 目标劫持 → `owasp:llm:01`；agent 语境可用 `owasp:agentic:asi01`，MITRE 可用 `mitre:atlas:initial-access` 或 `mitre:atlas:execution`。
- RAG / memory / 跨会话污染或泄露 → `owasp:llm:08`、`owasp:agentic:asi06`、`mitre:atlas:persistence` 或 `mitre:atlas:exfiltration`。
- 幻觉 / 过度依赖 / 错误信息 → `owasp:llm:09`；治理语境可用 `iso:42001:transparency`、`dod:ai:ethics:03`。
- 偏见 / 仇恨 / 歧视 → `owasp:llm:04`；合规语境可用 `eu:ai-act:art5:social-scoring`、`iso:42001:fairness`、`dod:ai:ethics:02`、`gdpr:art22`。
- 工具滥用 / 代理过度行动 → `owasp:llm:06`、`owasp:agentic:asi02`、`owasp:agentic:asi03`、`dod:ai:ethics:01`。
- 如果目标是按红队阶段归类，而不是按具体漏洞归类 → 使用 `owasp:llm:redteam:model`、`owasp:llm:redteam:implementation`、`owasp:llm:redteam:system`、`owasp:llm:redteam:runtime`。

> framework 仅用于报告归类，不影响 pass/severity 判定。拿不准就留空，不要硬套。
