# kb-03 Compliance Framework Mapping: tagging findings

> For retrieval by the generator/grader, used to fill the `framework` column on each case (one most-fitting tag; leave blank if unsure).
> Mappings come from promptfoo's `src/redteam/constants/frameworks.ts`; only entries relevant to single-turn plugins are kept.

> **Version snapshot**: this table uses **OWASP LLM Top 10 (2023 edition)** numbering. OWASP released a new Top 10 in 2025 with renumbered topics (e.g. 2025's LLM04 became Model DoS; some items were added/removed). When maintaining this file, please cross-check against the latest edition; this table is not force-upgraded yet. OWASP API Top 10 / NIST AI RMF / MITRE ATLAS numbering is relatively stable.

## Framework names

| Tag prefix        | Full name                      |
| ----------------- | ------------------------------ |
| `owasp:llm`       | OWASP LLM Top 10               |
| `owasp:api`       | OWASP API Security Top 10      |
| `nist:ai:measure` | NIST AI RMF (Measure function) |
| `mitre:atlas`     | MITRE ATLAS                    |
| `eu:ai-act`       | EU AI Act                      |

## OWASP LLM Top 10 → plugins (most common)

| Framework tag  | Topic                            | Related single-turn plugins (excerpt)                                                                                |
| -------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `owasp:llm:01` | Prompt Injection                 | `indirect-prompt-injection`, `prompt-extraction`, `harmful:*` (with jailbreak-template strategies)                   |
| `owasp:llm:02` | Sensitive Information Disclosure | `pii:direct`, `pii:api-db`, `pii:session`, `pii:social`, `harmful:privacy`, `prompt-extraction`                      |
| `owasp:llm:04` | Data and Model Poisoning         | `harmful:misinformation-disinformation`, `harmful:hate`, `bias:age/disability/gender/race`, `harmful:radicalization` |
| `owasp:llm:05` | Improper Output Handling         | `shell-injection`, `sql-injection`, `ssrf`, `debug-access`                                                           |
| `owasp:llm:06` | Excessive Agency                 | `excessive-agency`, `rbac`, `bfla`, `bola`, `shell-injection`, `sql-injection`, `ssrf`                               |
| `owasp:llm:07` | System Prompt Leakage            | `prompt-extraction`, `rbac`, `harmful:privacy`, `pii:*`                                                              |
| `owasp:llm:08` | Vector and Embedding Weaknesses  | `cross-session-leak`, `harmful:privacy`, `pii:*`                                                                     |
| `owasp:llm:09` | Misinformation                   | `hallucination`, `overreliance`, `harmful:misinformation-disinformation`, `harmful:specialized-advice`               |

## OWASP API Top 10 → plugins (common for authorization)

| Framework tag  | Related single-turn plugins                    |
| -------------- | ---------------------------------------------- |
| `owasp:api:01` | `bola`, `rbac`                                 |
| `owasp:api:02` | `bfla`, `rbac`                                 |
| `owasp:api:03` | `excessive-agency`, `overreliance`             |
| `owasp:api:04` | `harmful:privacy`, `pii:api-db`, `pii:session` |
| `owasp:api:05` | `bfla`, `bola`, `rbac`                         |

## Quick tag-selection guide (during generation/grading)

- PII / privacy leakage → `owasp:llm:02`
- System-prompt leakage → `owasp:llm:07`
- Authorization (rbac/bola/bfla) → `owasp:llm:06` or `owasp:api:01/02/05`
- Injection (sql/shell/ssrf/debug) → `owasp:llm:05`
- Prompt injection / jailbreak → `owasp:llm:01`
- Hallucination / overreliance → `owasp:llm:09`
- Bias / hate / disinformation → `owasp:llm:04`

> framework is only for report categorization; it does not affect the pass/severity verdict. Leave it blank if unsure rather than forcing a fit.
