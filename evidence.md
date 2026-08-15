---
layout: default
title: "Claims, Evidence, and Uncertainty"
description: "Evidence classifications and non-claims for the personal GPT memory system case study."
lang: en
permalink: /evidence/
---

# Claims, Evidence, and Uncertainty

The private implementation history and raw conversational evidence are not published. The table below makes the resulting evidence boundary explicit.

## Documented local observations

| Claim | Local evidence retained by the author | Public-use boundary |
|---|---|---|
| The system was a running local project, not only a concept | Code, tests, project records, and Git history | Does not establish effectiveness for other users |
| It used local Qwen embeddings and llama.cpp for semantic indexing | Pre-deletion project documentation and implementation history | Embeddings produced vectors; they were not new model weights |
| It separated ordinary threshold results, shadow results, scope, and duplicate suppression | Retrieval implementation and tests | Local thresholds are not general optima |
| It stored formed memory, formation evidence, and explicit formation relations | Data model, formation implementation, and tests | Relations depended on model judgment and may be wrong |
| A full `subject`/`edge` loop completed successfully | Fresh-scope retrieval check after a formation event | Proves the transition worked, not that answers improved |
| The final identity version used per-task ledgers and passed 31 tests | Final pre-deletion code and test output | Unit tests are not a longitudinal user study |
| The project occupied about 5.53 GB and had five memory MCP processes before cleanup | Read-only system inventory performed before deletion | Describes one machine at one moment |
| The deletion removed 19 tracked files and 5,130 tracked lines | Local Git deletion commit | Excludes model files, runtimes, and caches |
| A later inspection of local Codex memory found summaries, persistent entries, extracted inputs, and supporting task records | Read-only inspection on the author's machine | Does not reveal ChatGPT web memory internals or long-term quality |

## Design judgments made by the author

| Judgment | Reason | Counter-risk |
|---|---|---|
| Retrieval, context visibility, and participation should be distinguished | A returned candidate may do no work in a later judgment | Participation still depends on fallible interpretation |
| Semantic similarity should not automatically create knowledge-formation relations | Similarity cannot prove truth, use, or inheritance | Requiring visible evidence may miss implicit influence |
| Current memory and formation evidence should be separate | Daily use needs compression; review needs sources | Source retention increases privacy and governance costs |
| Daily production often needs the current conclusion more than its full history | Always-present history adds noise and maintenance | A wrong current conclusion can become harder to challenge |
| Skills are often better formed after repeated practice | Practice exposes stable inputs, failures, and exceptions | Waiting for repetition can delay useful standardization |
| The custom system was disproportionate for this user's daily production | Infrastructure burden grew without outcome evidence | Other environments may value auditability enough to justify it |

## Open questions

- Do explicit supersession relations improve long-term correction?
- Does formation evidence receive enough real use to justify storage and privacy costs?
- Does pre-reasoning retrieval improve use of unknown relevant memory without adding distraction?
- Can repeated practice provide a reliable threshold for converting knowledge into a Skill?
- Will compact official memory reliably downgrade obsolete beliefs over long periods?

## Explicit non-claims

This case does not claim to reproduce undisclosed product internals, establish human-like subjective memory in a model, introduce a state-of-the-art memory architecture, or demonstrate general behavioral improvement.
