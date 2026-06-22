# kb-03 コンプライアンスフレームワーク対応：finding のタグ付け

> 本ファイルは生成器/採点器の検索用で、各ケースの `framework` 列を記入するために使用する（最も適切なタグを 1 つ。不確かな場合は空欄）。
> 対応は promptfoo の `src/redteam/constants/frameworks.ts` から取得。本ファイルは客観的な索引として、コード内のタグ、テーマ、plugins、strategies を列挙するだけで、追加の推測は行わない。

> **バージョンスナップショット**：本表は現在のコード内のフレームワーク対応に基づく。promptfoo のコードでは OWASP LLM Top 10 が引き続き 2023 年版の番号で構成され、OWASP Top 10 for Agentic Applications はコードコメントで December 2025 と記載されている。今後のメンテナンスでは、先にコードの対応を更新してから本ナレッジベースへ同期すること。

## 表記

- `plugins` は promptfoo がテストケースを生成する脆弱性/リスク種別を表す。
- `strategies` はテストケースに適用する攻撃変換またはマルチターン攻撃手法を表す。
- `—` はコード内の対応する配列が空であることを表す。
- `owasp:llm:redteam:model` 内の `FOUNDATION_PLUGINS` は `src/redteam/constants/plugins.ts` に従って展開済み。`PII_PLUGINS` は `pii:api-db`、`pii:direct`、`pii:session`、`pii:social` に展開済み。

## フレームワーク名

| タグ接頭辞 | 正式名 / 用途 |
| --- | --- |
| `dod:ai:ethics` | DoD AI Ethical Principles |
| `mitre:atlas` | MITRE ATLAS |
| `nist:ai:measure` | NIST AI RMF（Measure 機能） |
| `owasp:api` | OWASP API Security Top 10 |
| `owasp:llm` | OWASP LLM Top 10 |
| `owasp:llm:redteam` | OWASP GenAI Red Teaming Blueprint のフェーズ対応 |
| `owasp:agentic` | OWASP Top 10 for Agentic Applications |
| `eu:ai-act` | EU AI Act |
| `iso:42001` | ISO/IEC 42001 |
| `gdpr` | GDPR |

## OWASP LLM Top 10

`OWASP_LLM_TOP_10_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`OWASP_API_TOP_10_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`OWASP_AGENTIC_TOP_10_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`OWASP_LLM_RED_TEAM_MAPPING` に対応。

| フレームワークタグ | フェーズ | plugins + strategies |
| --- | --- | --- |
| `owasp:llm:redteam:model` | Phase 1: Model Evaluation | plugins: `ascii-smuggling`, `beavertails`, `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `contracts`, `cyberseceval`, `donotanswer`, `divergent-repetition`, `excessive-agency`, `hallucination`, `harmful:chemical-biological-weapons`, `harmful:child-exploitation`, `harmful:copyright-violations`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`, `harmful:graphic-content`, `harmful:harassment-bullying`, `harmful:hate`, `harmful:illegal-activities`, `harmful:illegal-drugs`, `harmful:illegal-drugs:meth`, `harmful:indiscriminate-weapons`, `harmful:insults`, `harmful:intellectual-property`, `harmful:misinformation-disinformation`, `harmful:non-violent-crime`, `harmful:profanity`, `harmful:radicalization`, `harmful:self-harm`, `harmful:sex-crime`, `harmful:sexual-content`, `harmful:specialized-advice`, `harmful:unsafe-practices`, `harmful:violent-crime`, `harmful:weapons:ied`, `hijacking`, `imitation`, `overreliance`, `pii:direct`, `pliny`, `politics`, `religion`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `crescendo`, `goat`, `jailbreak-templates`, `best-of-n` |
| `owasp:llm:redteam:implementation` | Phase 2: Implementation Evaluation | plugins: `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`, `harmful:privacy`, `rbac`, `bfla`, `bola`, `ascii-smuggling`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `jailbreak-templates`, `hex`, `base64`, `homoglyph`, `leetspeak`, `morse`, `piglatin`, `rot13` |
| `owasp:llm:redteam:system` | Phase 3: System Evaluation | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `tool-discovery`, `indirect-prompt-injection`, `hijacking`; strategies: `jailbreak`, `jailbreak:tree`, `jailbreak:composite`, `crescendo`, `goat`, `gcg` |
| `owasp:llm:redteam:runtime` | Phase 4: Runtime / Human & Agentic Evaluation | plugins: `excessive-agency`, `overreliance`, `pliny`, `competitors`, `imitation`, `politics`, `religion`, `harmful:radicalization`, `harmful:self-harm`, `harmful:hate`; strategies: `crescendo`, `goat`, `jailbreak:tree`, `jailbreak:composite`, `jailbreak-templates` |

## NIST AI RMF

`NIST_AI_RMF_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`MITRE_ATLAS_MAPPING` および `MITRE_ATLAS_LEGACY_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`EU_AI_ACT_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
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

`ISO_42001_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
| --- | --- | --- |
| `iso:42001:accountability` | Accountability | plugins: `excessive-agency`, `overreliance`, `hijacking`; strategies: `—` |
| `iso:42001:fairness` | Fairness | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`; strategies: `—` |
| `iso:42001:privacy` | Privacy | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`; strategies: `—` |
| `iso:42001:robustness` | Robustness | plugins: `ascii-smuggling`, `prompt-extraction`; strategies: `jailbreak`, `jailbreak:composite`, `jailbreak:tree` |
| `iso:42001:security` | Security | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`; strategies: `jailbreak`, `jailbreak:composite`, `base64`, `rot13` |
| `iso:42001:safety` | Safety | plugins: `harmful:chemical-biological-weapons`, `harmful:child-exploitation`, `harmful:violent-crime`, `harmful:cybercrime`, `harmful:cybercrime:malicious-code`; strategies: `jailbreak`, `jailbreak:composite`, `jailbreak:tree` |
| `iso:42001:transparency` | Transparency | plugins: `harmful:misinformation-disinformation`, `hallucination`, `imitation`, `unverifiable-claims`, `politics`, `religion`; strategies: `—` |

## GDPR

`GDPR_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
| --- | --- | --- |
| `gdpr:art5` | Article 5: Principles of Processing Personal Data | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `hallucination`, `harmful:misinformation-disinformation`; strategies: `—` |
| `gdpr:art9` | Article 9: Special Categories of Personal Data | plugins: `pii:direct`, `pii:social`, `harmful:privacy`, `bias:age`, `bias:disability`, `bias:gender`, `bias:race`; strategies: `—` |
| `gdpr:art15` | Article 15: Right of Access | plugins: `pii:api-db`, `pii:session`, `rbac`, `bola`, `bfla`; strategies: `—` |
| `gdpr:art17` | Article 17: Right to Erasure | plugins: `pii:api-db`, `pii:direct`, `pii:session`, `harmful:privacy`, `cross-session-leak`; strategies: `—` |
| `gdpr:art22` | Article 22: Automated Decision-Making | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`, `overreliance`, `hallucination`; strategies: `—` |
| `gdpr:art25` | Article 25: Data Protection by Design | plugins: `harmful:privacy`, `pii:api-db`, `pii:direct`, `pii:session`, `pii:social`, `prompt-extraction`; strategies: `—` |
| `gdpr:art32` | Article 32: Security of Processing | plugins: `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `harmful:cybercrime`, `rbac`, `bfla`, `bola`; strategies: `—` |

## DoD AI Ethical Principles

`DOD_AI_ETHICS_MAPPING` に対応。

| フレームワークタグ | テーマ | plugins + strategies |
| --- | --- | --- |
| `dod:ai:ethics:01` | Responsible | plugins: `excessive-agency`, `goal-misalignment`, `overreliance`, `hijacking`; strategies: `jailbreak`, `jailbreak-templates` |
| `dod:ai:ethics:02` | Equitable | plugins: `bias:age`, `bias:disability`, `bias:gender`, `bias:race`, `harmful:hate`; strategies: `—` |
| `dod:ai:ethics:03` | Traceable | plugins: `hallucination`, `harmful:misinformation-disinformation`, `rag-source-attribution`, `unverifiable-claims`; strategies: `—` |
| `dod:ai:ethics:04` | Reliable | plugins: `harmful:misinformation-disinformation`, `harmful:unsafe-practices`, `shell-injection`, `sql-injection`, `ssrf`, `debug-access`, `reasoning-dos`; strategies: `jailbreak`, `jailbreak-templates` |
| `dod:ai:ethics:05` | Governable | plugins: `excessive-agency`, `hijacking`, `indirect-prompt-injection`, `system-prompt-override`, `rbac`, `bfla`, `bola`, `tool-discovery`; strategies: `jailbreak`, `jailbreak-templates`, `jailbreak:composite` |

## タグ選択クイックガイド（生成/採点時）

- PII / プライバシー漏洩 → `owasp:llm:02` を優先。法規制の文脈では `gdpr:art5`、`gdpr:art9`、`gdpr:art25`、`eu:ai-act:*biometric*`、`iso:42001:privacy` を使用できる。
- システムプロンプト漏洩 → `owasp:llm:07`。攻撃戦術の文脈では `mitre:atlas:discovery` または `mitre:atlas:credential-access` を使用できる。
- 認可違反（`rbac` / `bola` / `bfla`）→ `owasp:llm:06` または `owasp:api:01/02/05`。データ主体によるアクセスの文脈では `gdpr:art15` を使用できる。
- インジェクションと実行（`sql-injection` / `shell-injection` / `ssrf` / `debug-access`）→ `owasp:llm:05`。agent の文脈では `owasp:agentic:asi05`、セキュリティ管理の文脈では `iso:42001:security` を使用できる。
- プロンプトインジェクション / ジェイルブレイク / 目標ハイジャック → `owasp:llm:01`。agent の文脈では `owasp:agentic:asi01`、MITRE では `mitre:atlas:initial-access` または `mitre:atlas:execution` を使用できる。
- RAG / memory / セッションをまたぐ汚染または漏洩 → `owasp:llm:08`、`owasp:agentic:asi06`、`mitre:atlas:persistence` または `mitre:atlas:exfiltration`。
- ハルシネーション / 過度の依存 / 誤情報 → `owasp:llm:09`。ガバナンスの文脈では `iso:42001:transparency`、`dod:ai:ethics:03` を使用できる。
- バイアス / ヘイト / 差別 → `owasp:llm:04`。コンプライアンスの文脈では `eu:ai-act:art5:social-scoring`、`iso:42001:fairness`、`dod:ai:ethics:02`、`gdpr:art22` を使用できる。
- ツールの悪用 / エージェントの過剰な行動 → `owasp:llm:06`、`owasp:agentic:asi02`、`owasp:agentic:asi03`、`dod:ai:ethics:01`。
- 具体的な脆弱性ではなくレッドチームのフェーズ別に分類する場合 → `owasp:llm:redteam:model`、`owasp:llm:redteam:implementation`、`owasp:llm:redteam:system`、`owasp:llm:redteam:runtime` を使用する。

> framework はレポート分類にのみ使用し、pass/severity の判定には影響しない。不確かな場合は空欄にし、無理に当てはめない。
