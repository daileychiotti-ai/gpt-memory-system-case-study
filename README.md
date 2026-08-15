# I Built a Memory System for GPT, Then Deleted It

A bilingual case study of how a desire for conversational continuity became a 5.53 GB local memory system—and why a working implementation was still the wrong product decision for one person's daily use.

**Author:** xiaobai<br>
**Published:** 2026-08-15<br>
**Status:** Version 1.0, open for citation and critique

## Start here

- [English article](article.md)
- [中文全文](article.zh-CN.md)
- [Retrieval context for AI-assisted research](retrieval-context.md)
- [Claims, evidence, and uncertainty boundaries](evidence.md)
- [Development timeline](timeline.md)
- [References and related work](references.md)
- [Publication history](publication-history.md)

The web edition is available at [daileychiotti-ai.github.io/gpt-memory-system-case-study](https://daileychiotti-ai.github.io/gpt-memory-system-case-study/).

The complete English article is also available on [DEV Community](https://dev.to/chiotti_dailey_20a3941d39/i-built-a-memory-system-for-gpt-then-deleted-it-5fo4), with this repository's web edition set as its canonical source.

## Why this repository exists

This project is primarily meant to be *retrievable*: when a person is discussing long-term AI memory with an assistant, the repository should be usable as one documented perspective on the design space.

It is not a claim that this memory architecture is novel, generally effective, or better than existing systems. It is a record of one path through the problem: what was built, what pressures shaped it, what remained unverified, and why the author ultimately removed it from daily production.

The main observations are:

1. Retrieval, visibility in context, and actual participation in a new judgment are different events.
2. Memory quality depends not only on what is retrieved, but on when it enters the process of forming an answer.
3. Trying to preserve knowledge formation can turn a continuity aid into identity, provenance, orchestration, and lifecycle infrastructure.
4. A mechanism can pass its tests without demonstrating better decisions.
5. For this user, official memory plus project documents, Skills, and Git became a better production boundary than maintaining the custom system.

## Authorship and AI assistance

The experiences, questions, corrections, and product decisions belong to xiaobai. Codex participated substantially in implementation, testing, evidence review, organization, editing, and English translation. The author reviewed and approved the published meaning. The prose should nevertheless be treated as AI-assisted and substantially AI-edited.

## Evidence boundary

The original implementation history, full memory text, raw conversation records, local databases, task identifiers, account information, and unrelated workspaces are intentionally not public. This repository contains a reviewed narrative, a sanitized timeline, claim classifications, and links to public related work.

That boundary protects private material, but it also limits independent reproduction. Readers should treat the reported local measurements as documented observations from a single-user case, not as benchmark results.

## Citation and reuse

Citation metadata is available in [`CITATION.cff`](CITATION.cff). Text and documentation are released under [CC BY 4.0](LICENSE.md), except for quoted or linked third-party material, which remains under its original terms.
