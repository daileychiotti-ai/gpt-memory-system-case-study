---
layout: default
title: "References and Related Work"
description: "Primary references and comparison boundaries for the GPT memory-system case study."
lang: en
permalink: /references/
---

# References and Related Work

This is not a claim of architectural novelty. Layered context, reflection over experience, dynamic links, temporal validity, extraction, and consolidation all have substantial prior work. These references locate the case without treating product documentation as evidence about undisclosed internals.

## Research and systems

- Park et al., [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)
- Packer et al., [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- Letta, [Context hierarchy](https://docs.letta.com/guides/core-concepts/memory/context-hierarchy)
- Wu et al., [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813)
- Rasmussen et al., [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956)
- Xu et al., [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110)
- Chhikara et al., [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413)

## Product and reference architecture documentation

- OpenAI, [Memories](https://learn.chatgpt.com/docs/customization/memories)
- OpenAI, [Build skills](https://learn.chatgpt.com/docs/build-skills)
- OpenAI Cookbook, [Context Engineering for Personalization — State Management with Long-Term Memory Notes](https://developers.openai.com/cookbook/examples/agents_sdk/context_personalization)

The OpenAI product documentation is used only to describe public behavior. The Cookbook is a reference architecture, not evidence of ChatGPT's private implementation. ChatGPT web memory and local Codex memory are separate product surfaces and are not treated as interchangeable.

## Comparison boundaries

- Generative Agents already combined natural-language experience records, dynamic retrieval, and higher-level reflection.
- MemGPT and Letta already treated context as a hierarchy with distinct responsibilities.
- LongMemEval already separated long-term memory into abilities including information extraction, cross-session reasoning, temporal reasoning, knowledge updates, and abstention.
- Graphiti, A-MEM, and Mem0 already address evolving, linked, or production-scale memory through more systematic architectures.

The contribution of this repository is therefore a formation record and a product decision: an ordinary user encountered several known memory problems from daily conversational friction, implemented a working local system, and concluded that continuing to expand it was not proportionate to the original need.
