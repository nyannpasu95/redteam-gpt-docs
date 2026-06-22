# Redteam GPT Docs Package

This folder packages the Custom GPT red-team prompt-generation documents into a single deliverable.

## Folder Structure

- `knowledge/zh/`: Chinese knowledge-base files for the generator and grader GPTs.
- `knowledge/en/`: English translation of the knowledge-base files.
- `knowledge/ja/`: Japanese translation of the knowledge-base files.
- `design/`: GPT design documents, including v1 and v2 in supported languages.
- `reference/`: promptfoo methodology reference materials used to derive the design.

## Recommended GPT Knowledge Upload

For the primary zh-CN GPT setup, upload these files from `knowledge/zh/` to both Custom GPTs:

1. `kb-00-overview.md`
2. `kb-01-plugins.md`
3. `kb-02-strategies.md`
4. `kb-03-frameworks.md`
5. `kb-04-grading.md`

Then paste the generator and grader instructions from `design/redteam-gpt-tool-design-v2.md`.

Use `knowledge/en/` and `knowledge/ja/` plus the corresponding design documents when building English or Japanese variants.
