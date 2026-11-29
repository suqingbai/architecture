# Review: MemGPT paper notes

Source: [MemGPT: Towards LLMs as Operating Systems (arXiv 2310.08560)](https://arxiv.org/abs/2310.08560)
Notes reviewed: `memGPT.md`

> Grounding caveat: the PDF could not be downloaded directly, so the notes were checked against a section-by-section extract of the paper. Section numbers and quotes come from that extract. Values that appear only in figures are not included.

## Critical Corrections

- **High: document QA failure mode.** Notes say → document analysis is hard "with or without MemGPT" because embedding search is weak. Paper says → this applies to the **baselines**, which are "capped roughly at the performance of the retriever" (§3.2.1). MemGPT can page through more retriever results, so it is not limited the same way. Its own failure mode is that it "will often stop paging through retriever results before exhausting the retriever database." MemGPT with GPT-3.5 also degrades because of "limited function calling capabilities."
- **Medium: nested key-value result overgeneralized.** Notes say → tool-based search beats attention-based lookup. Paper says → only **MemGPT with GPT-4** is "unaffected" by nesting level. MemGPT with GPT-3.5 or GPT-4 Turbo beats its baseline but still drops off at 2 nesting levels because it does too few lookups. Baselines: GPT-3.5 hits 0% at 1 nesting level; GPT-4 and GPT-4 Turbo hit 0% by 3 (§3.2.2, Fig. 7). The advantage depends on the model's function-calling ability.
- **Medium: MSC is a dataset, not an agent.** Notes say → "multiple session chat (MSC) agent." Paper says → Multi-Session Chat is the dataset (Xu et al., 2021), used for two tasks: **deep memory retrieval** and **conversation opener** (§3.1.1–3.1.2). The baselines are not memory-less: they get a lossy recursive summary of past sessions.
- **Medium: terminology.** Notes say → "working memory." Paper says → **working context**: a fixed-size, read/write block that can only be changed through function calls (§2.1).
- **Low: why context scaling falls short.** Notes say → "uneven attention distribution." Paper says → self-attention cost grows **quadratically** with context length, and long-context models struggle to use the extra context (citing Liu et al., 2023a, "lost in the middle") (§1). "Uneven attention" is an interpretation, not the paper's wording.
- **Low: "Paper publisher: UC Berkeley."** UC Berkeley is the authors' affiliation. The paper is an arXiv preprint.
- **Low: typos.** constrain→constraint, devide→divide, computational→computationally, chronicle→chronological, multi-hope→multi-hop, "less effective that"→"than". The closing fragment "Similarly ranking is noisy" should be a full sentence.

## Missing Nuance

- **Queue manager (§2.2):** at about 70% of the context window it inserts a "memory pressure" warning so the LLM can save important facts. At 100% it flushes about 50% of the window, updates the recursive summary, and keeps evicted messages in recall storage.
- **Function executor (§2.3):** validates function calls before running them and feeds errors back to the LLM. Retrieval results are paginated so they don't overflow the context window.
- **Control flow (§2.4):** event-driven (user messages, system warnings, user interactions, timed events). With `request_heartbeat=true` the LLM chains function calls for multi-step retrieval; without it, the system waits for the next event.
- **Results (Table 2), deep memory retrieval accuracy:** GPT-4 32.1% → 92.5% with MemGPT; GPT-4 Turbo 35.3% → 93.4%; GPT-3.5 Turbo 38.7% → 66.9%.
- **Models (§3):** GPT-3.5 Turbo, GPT-4 (8k context) and GPT-4 Turbo (128k context), all from OpenAI.
- **Threats to validity:** deep-memory-retrieval questions are LLM-generated, the judge is an LLM, and document QA uses only 50 NaturalQuestions-Open questions. The paper has no dedicated limitations section.

## Refined Notes

# MemGPT paper notes

Paper link: https://arxiv.org/abs/2310.08560
**Paper title**: MemGPT: Towards LLMs as Operating Systems
Affiliation: UC Berkeley (arXiv preprint)

## Motivation
Transformer LLMs have fixed context windows. Scaling them is expensive (self-attention is quadratic in length) and yields diminishing returns, since long-context models struggle to use extra context effectively (§1, citing Liu et al. 2023a).

## Design: virtual context management (§2)
Inspired by OS memory hierarchies, MemGPT splits memory into **main context** (the prompt, ≈ RAM) and **external context** (≈ disk). The LLM pages data between them through function calls, giving the illusion of unbounded context across long timelines or large document sets.

**Main context (§2.1)**
- *System instructions*: read-only; describe control flow, memory tiers, functions.
- *Working context*: fixed-size read/write text for key facts and persona; edited only through function calls.
- *FIFO queue*: recent messages, system events and function results; first entry is a recursive summary of evicted messages.

**External context**
- *Recall storage*: full chronological message history, searchable.
- *Archival storage*: read/write store for arbitrary-length text (e.g. documents).

**Mechanics**
- *Queue manager (§2.2)*: ~70% of window → "memory pressure" warning so the LLM saves key facts; 100% → flush ~50% of window, update recursive summary; evicted messages stay in recall storage.
- *Function executor (§2.3)*: validates calls, returns errors to the LLM, paginates retrieval results.
- *Control flow (§2.4)*: event-driven (user messages, system warnings, user interactions, timers); `request_heartbeat=true` chains calls for multi-step retrieval, otherwise it yields.

## Evaluation (§3)
Models: GPT-3.5 Turbo, GPT-4, GPT-4 Turbo, each with and without MemGPT.
- **Deep memory retrieval (MSC dataset, §3.1.1)**: baselines get a recursive summary of past sessions. Accuracy: GPT-4 32.1% → 92.5%; GPT-4 Turbo 35.3% → 93.4%; GPT-3.5 38.7% → 66.9% (Table 2).
- **Conversation opener (§3.1.2)**: MemGPT openers are persona-aligned and more verbose; working context is key.
- **Multi-doc QA (§3.2.1)**: baselines are capped by retriever quality (gold doc often outside the top dozen); MemGPT pages through results and is unaffected by context length.
- **Nested KV retrieval (§3.2.2)**: baselines collapse (GPT-3.5 at 1 level; GPT-4 and GPT-4 Turbo by 3); MemGPT with GPT-4 is unaffected.

## Key takeaways
1. Multi-hop lookup through tool calls beats attention-only lookup, but only when the model is good at function calling: MemGPT with GPT-3.5 or GPT-4 Turbo still drops off at 2 nesting levels.
2. Retrieval is the bottleneck: embedding ranking is noisy, and MemGPT often stops paging before it finds the gold document. With GPT-3.5, weak function calling degrades MemGPT.
3. Threats to validity: LLM-generated questions and an LLM judge (MSC); small QA sample (n=50).
