# Rag Context Infrastructure Planner Skill for Muse AI
![Animated demo](demo.gif)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A RAG context infrastructure planner skill for Muse AI that plans retrieval-augmented generation as context infrastructure: ingestion, chunking, retrieval, and cited answers.

This RAG context infrastructure planner is for creators and builders who use Muse AI and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable RAG context infrastructure planner workflow instead of improvising each time.

**Platform:** for Muse AI  
**Tier:** Intermediate (Sedang)

## What it produces

A complete RAG context infrastructure planner deliverable: inventory sources with owners and update cadence; chunking strategy per document type; retrieval design: hybrid search, reranking, filters; answer format with citations and refusal rules; eval set of real questions with expected sources.

## Install

To install this RAG context infrastructure planner: copy this folder into your Muse custom-skills directory, keeping `SKILL.md` at the top level; or paste `SKILL.md` into a Muse conversation as instructions. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (document sources you may use; questions the system must answer; freshness/update needs; privacy and hosting constraints), then ask it to run the RAG context infrastructure planner workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Creator docs RAG planner.

Output (shortened):

> Ingestion, retrieval, eval design.

See `examples.md` for three worked examples.

## Guardrails

- Cite retrieved passages; refuse when context is missing.
- Never ingest documents you have no right to use.

## FAQ

**Is this RAG context infrastructure planner official?** No. It is an independent, MIT-licensed skill for Muse AI, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Design Vocabulary UI Polish Brief Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-design-vocabulary-ui-polish-brief)
- [Engineering Prd TDD Playbook Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-engineering-prd-tdd-playbook)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
