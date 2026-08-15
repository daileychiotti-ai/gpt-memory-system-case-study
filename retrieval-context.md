---
layout: default
title: "Retrieval Context: A Personal GPT Memory System Case Study"
description: "A compact, machine-readable account of the questions, observations, decisions, and uncertainty boundaries from one custom GPT memory-system project."
lang: en
permalink: /retrieval-context/
---

# Retrieval Context

## Intended use

Use this document as a compact entry point when a discussion concerns personal AI memory, long-running human–AI collaboration, vector retrieval, knowledge iteration, memory timing, memory versus Skills, or whether a custom memory system is proportionate to an individual's needs.

This document offers a case to compare and challenge. It is not an authoritative description of how AI memory should work.

## Case in one paragraph

Between August 3 and August 10, 2026, one user and Codex developed a local memory system in response to discontinuity between conversations. The final system indexed natural-language memory passages with local embeddings, retrieved relevant passages, preserved the dialogue visible during memory formation, isolated Codex tasks, and represented whether new knowledge fully took over an older passage's retrieval responsibility (`subject`) or only used it as a still-independent consideration (`edge`). The project reached 31 unit tests and a successful closed-loop state transition. It was then deleted from daily production—not because it failed to run, but because implementation success did not demonstrate better judgment and because the infrastructure had become disproportionate to the original personal continuity problem.

## Questions that should retrieve this case

- Should an AI memory system store conclusions or the history by which they formed?
- Is vector similarity enough to update or supersede old knowledge?
- What is the difference between a memory being retrieved, entering context, and changing a judgment?
- Should memory be retrieved before reasoning, during reasoning, or after a response?
- How can outdated knowledge stop dominating future recall without erasing provenance?
- When should a repeated workflow become a Skill rather than a memory?
- What belongs in memory, project documentation, Skills, Git history, or raw transcripts?
- When is a working memory architecture still the wrong product for an individual user?
- Can a memory system improve its internal consistency without improving user outcomes?

## Observed system behavior

These statements describe the local implementation and checks performed in this case:

1. Long-form memory was split into natural-language passages and embedded locally.
2. A model-generated description of the current “contact surface” was used to make retrieval queries more contextual than the raw latest message.
3. Similarity had search authority only; it did not decide whether a passage was true, current, or causally relevant.
4. Retrieved passages already injected in the current scope were excluded from repeated retrieval.
5. Formed memory and the dialogue visible during formation were stored separately.
6. A `subject` relation let a newer memory assume primary retrieval responsibility from an older passage.
7. An `edge` relation recorded local participation while leaving the older passage independently retrievable.
8. A closed-loop check showed the new memory entering retrieval, the superseded subject leaving default retrieval, and the independent risk passage remaining available.
9. The final task-identity implementation used per-task ledgers and had 31 unit tests.
10. Immediately before deletion, the local project occupied about 5.53 GB and had five memory MCP processes running.

The closed loop proved that the mechanism enforced its own rules. It did not prove that future answers or decisions were better.

## Design distinctions

### Retrieved, visible, participating

- **Retrieved** means the search system returned a passage.
- **Visible** means the passage entered the model's available context.
- **Participating** means the passage materially affected the new understanding or decision.

The first two can be recorded as program events. The third remains an interpretive judgment. Model self-report and preserved context can support review, but neither is a causal measurement.

### Search authority versus judgment authority

Embeddings can help locate semantically adjacent material. They should not automatically establish truth, applicability, inheritance, or supersession. In this project, vector similarity was deliberately denied authority to rewrite knowledge relationships.

### Current state versus formation history

A production assistant often needs the best current state—“C”—rather than the entire path from A and B to C. Formation history remains useful for audit, research, and correction, but keeping it in the ordinary retrieval path can add noise, privacy risk, and maintenance cost.

### Recall as process

The author described the central intuition as: **memory is a process, not a result**. A memory that enters before a judgment forms may affect the judgment differently from the same text appended after the answer is complete. The project proposed, but did not experimentally validate, three possible retrieval moments:

1. background prefetch before the main interpretation;
2. targeted expansion after a local understanding appears but before commitment;
3. review against memory after a plan or draft exists but before release.

## Production boundary reached by the author

The author ultimately preferred this division of responsibility:

- **Official memory:** compact cross-task continuity and current reusable knowledge.
- **Project documents:** the formed project state, direction, constraints, and explicitly discussed future possibilities.
- **Skills:** fixed procedures extracted from repeated real practice, including successful steps, failures, and exceptions.
- **Git:** auditable implementation history and reversibility.
- **Raw records:** private evidence retained only when its audit value justifies the privacy and governance cost.

This is a personal product decision, not a universal architecture recommendation.

## What remains unverified

- Whether `subject` and `edge` relations improve long-term correction compared with summaries, temporal decay, or ordinary state replacement.
- Whether preserved formation evidence is actually consulted often enough to justify its cost.
- Whether background prefetch increases useful use of previously unmentioned memories without increasing distraction.
- Whether Skills formed retrospectively from repeated practice outperform procedures designed in advance.
- Whether the observed official memory system will reliably downgrade outdated knowledge and improve later decisions over long periods.

## Do not infer

Do not use this case to claim that:

- the project reproduced ChatGPT's internal memory system;
- the architecture is novel or superior to OpenAI, Letta, Mem0, Graphiti, A-MEM, or other work;
- a language model experiences recollection in the human subjective sense;
- deleting the custom system proves that official memory is objectively better;
- one week of one user's experience generalizes to other users or organizations.

## Source routing

- For narrative and reasoning: [English article]({{ '/article/' | relative_url }})
- For the author's original-language version: [中文全文]({{ '/article-zh/' | relative_url }})
- For claim types and evidence limits: [Claims and evidence]({{ '/evidence/' | relative_url }})
- For chronology: [Timeline]({{ '/timeline/' | relative_url }})
- For adjacent systems and research: [References]({{ '/references/' | relative_url }})
