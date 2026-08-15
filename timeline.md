---
layout: default
title: "Timeline"
description: "A sanitized timeline of the local GPT memory-system project from implementation to deletion and review."
lang: en
permalink: /timeline/
---

# Timeline

Dates use Asia/Shanghai time. Short commit identifiers refer to a private local history retained by the author; they are included as provenance markers, not as publicly inspectable evidence.

## 2026-08-03 — From concept to local vector retrieval

- `418a377`: local indexing, retrieval, model scripts, and project documentation became code assets.
- `44c9795`: Qwen3-Embedding-8B Q8 and llama.cpp completed a real retrieval check.
- `4564603`: a 4B quantized model became the daily default because the 8B model used too much of a 12 GB GPU.
- `466279d`: default loading changed to on-demand recall.
- `b9a9438`: threshold results, a shadow interval, scope deduplication, and injected-passage exclusion were added.

## 2026-08-04 — From searchable text to reviewable formation

- `66b92da`: durable memory and formation evidence were separated.
- `2e9a4ce`: `subject` and `edge` formation relations and delayed deactivation were implemented.
- `64e6fc9`: a fresh-scope check confirmed subject exit and edge retention.
- `ba8f2e9`: the embedding process was released after each recall to reduce GPU conflict.

## 2026-08-05 — Recall timing and host boundaries

- Per-message automatic model startup was withdrawn after practical performance costs appeared.
- A hook began extracting visible task dialogue directly, avoiding model-rewritten “source” evidence.
- Automatic memory writing and fixed formation timing were withdrawn after proving unreliable.
- Repeated fixes addressed nested tool identity, pending-event envelopes, receipts, per-task processes, and active/passive recall.

## 2026-08-06 — Task identity and persistent ledgers

- `17383ee`: task identity was validated and bound to per-task ledgers; the full unit-test count reached 31.
- Attempts to move the system to another chat surface exposed new questions about identity, source capture, and write responsibility.

## 2026-08-09 — Returning from infrastructure to memory itself

- The discussion identified a circular problem: active recall asks a model to know what it should remember before the forgotten material is available.
- End-of-turn summaries avoided forgetting to call a tool but arrived too late to shape the answer that had just been formed.
- The phrase “memory is a process, not a result” became the central turn.
- Background prefetch, mid-reasoning expansion, and pre-release review were proposed but not experimentally compared.

## 2026-08-10 — Scope decision and deletion

- The production need was reframed as maintaining a clean current state rather than preserving every formation path.
- The author concluded that Skills should generally emerge from repeated real practice rather than from predicting their final form in advance.
- A read-only inventory found 382 files totaling about 5.53 GB, including a 4.28 GB model, about 0.70 GB of llama.cpp/CUDA runtime files, about 0.54 GB of cache, and five memory MCP processes.
- `e412133`: the daily infrastructure was removed, deleting 19 tracked files and 5,130 tracked lines while preserving private research material and Git history.

## 2026-08-12 — Inspection of official local memory

- A read-only inspection found a short summary, persistent memory, extracted task material, and eight detailed task summaries grouped into nine task groups.
- The material already separated reusable knowledge, user preferences, and failures with next-step guidance.
- This changed the evidence: official local memory was not merely visually similar to the project's goal; it already covered much of the desired production responsibility without the custom embedding infrastructure.
- Long-term handling of obsolete knowledge and demonstrated behavioral improvement remained unverified.

## 2026-08-13 to 2026-08-15 — Publication experiment

- The bilingual article and evidence boundaries were finalized with explicit Codex authorship disclosure.
- A first LessWrong submission used the platform's LLM-content blocks and accepted the risk of rejection.
- On August 15, the submission was rejected with the displayed reason “No llm content.” The result is retained as part of the publication history rather than hidden or reframed.
- This independent GitHub repository became the canonical public artifact.
