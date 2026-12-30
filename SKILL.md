---
name: muse-skill-rag-context-infrastructure-planner
description: A RAG context infrastructure planner skill for Muse AI that plans retrieval-augmented generation as context infrastructure: ingestion, chunking, retrieval, and cited answers.
---

# Rag Context Infrastructure Planner Skill for Muse AI

## Purpose

A RAG context infrastructure planner skill for Muse AI that plans retrieval-augmented generation as context infrastructure: ingestion, chunking, retrieval, and cited answers.

Use it when: You need a repeatable RAG context infrastructure planner workflow instead of improvising each time.

It produces: A complete RAG context infrastructure planner deliverable: inventory sources with owners and update cadence; chunking strategy per document type; retrieval design: hybrid search, reranking, filters; answer format with citations and refusal rules; eval set of real questions with expected sources.

## Inputs to gather

- Document sources you may use
- Questions the system must answer
- Freshness/update needs
- Privacy and hosting constraints

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Inventory sources with owners and update cadence

Do this concretely for the user's case: inventory sources with owners and update cadence. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Chunking strategy per document type

Do this concretely for the user's case: chunking strategy per document type. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Retrieval design: hybrid search, reranking, filters

Do this concretely for the user's case: retrieval design: hybrid search, reranking, filters. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Answer format with citations and refusal rules

Do this concretely for the user's case: answer format with citations and refusal rules. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Eval set of real questions with expected sources

Do this concretely for the user's case: eval set of real questions with expected sources. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete RAG context infrastructure planner deliverable: inventory sources with owners and update cadence; chunking strategy per document type; retrieval design: hybrid search, reranking, filters; answer format with citations and refusal rules; eval set of real questions with expected sources.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete RAG context infrastructure planner deliverable: inventory sources with owners and update cadence; chunking strategy per document type; retrieval design: hybrid search, reranking, filters; answer format with citations and refusal rules; eval set of real questions with expected sources.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Cite retrieved passages; refuse when context is missing.
- Never ingest documents you have no right to use.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
