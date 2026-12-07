---
title: "The Bitter Lesson for AI Agent Memory: Why Simple Search Beats Specialized Memory Systems"
date: 2026-12-07
description: "Hatchery's research shows that letting AI agents run SQL queries over their own event logs beats specialized memory systems like Mem0 and Supermemory on every major benchmark — at a fraction of the cost. Here is what this means for product teams, developers, and anyone building AI agents."
tags: ["AI agents", "AI memory", "machine learning", "LLM", "product engineering", "research"]
featured: true
seoTitle: "AI Agent Memory: Why Simple Search Beats Specialized Systems"
seoDescription: "Hatchery's research shows agentic SQL search over event logs beats Mem0, Supermemory and other memory systems on every benchmark at a fraction of the cost. What it means for builders."
canonical: "https://shamylmansoor.com/blog/bitter-lesson-agent-memory-search-vs-specialized-systems/"
dateModified: "2026-12-07"
---

AI agents have an anterograde amnesia problem. Every session starts fresh, with no memory of past conversations, decisions, or context. The standard fix has been to build specialized memory systems — vector stores, knowledge graphs, fact extractors — that compress experience into retrievable fragments. But research published on December 2, 2026 by Arjun Kumar at Hatchery suggests this entire approach may be wrong. Letting an agent run SQL queries and full-text search over its own raw event logs beats or matches every specialized memory system tested, at a fraction of the cost, and the advantage scales with model intelligence.

## In Brief

- Hatchery's system, called Tardigrade, lets agents search raw event logs via SQL and FTS5 full-text search instead of using specialized memory stores
- On the DolphinBench benchmark (600 tasks), Tardigrade scored 85.7% at $4.73, beating Graphon (84.0% at $11.84) and Mem0 (70.7% at $96.21) — a twentieth of Mem0's cost
- The approach sets the Pareto frontier on cost and accuracy across DolphinBench, LongMemEval V1 and V2, and all four BEAM context sizes up to 10 million tokens
- Stronger models benefit more from raw-log search: moving from GPT-6 Luna to GPT-6.1 Sol lifted DolphinBench accuracy from 87.2% to 93.8%
- Offline "dreaming" and wiki-style consolidation helped smaller models but added no benefit on frontier models — stronger models reconstruct what they need from raw logs better than any pre-compressed store
- The finding echoes Rich Sutton's "Bitter Lesson": general methods that leverage computation outperform systems built with handcrafted domain knowledge

## The Problem With How We Build Agent Memory

Current agent memory systems follow a familiar pipeline. When a conversation happens, an extraction model distills each turn into atomic facts. Those facts get embedded into a vector store. At query time, the system retrieves the top-k most similar facts and injects them into the agent's context window.

Products like [Mem0](https://mem0.ai/) and [Supermemory](https://supermemory.ai/) exemplify this approach. Mem0 sends every new turn to an extraction model that produces standalone facts, which are embedded into a vector store. Supermemory batches turns asynchronously and encodes extracted facts into temporal graphs. The assumption underlying all of these systems is the same: you must compress raw experience into a smaller representation at ingest time, because you cannot afford to search through everything later.

Hatchery's research challenges this assumption directly. The problem, Kumar argues, is that ingest-time compression is lossy in ways that matter. When you extract "the user lives in Lisbon" from a conversation, you drop the surrounding context — the tone, the timing, the adjacent topics, the exact wording. You also have to guess what will be relevant to future queries, and you will always guess wrong for some queries. A fact that seemed irrelevant at ingest time might be exactly what the agent needs three sessions later.

The alternative is simple: keep everything, and let the agent search through it when it needs to.

## What Hatchery Actually Tested

Hatchery built a system called Tardigrade that gives agents two tools: SQL queries and FTS5 full-text search over an immutable event log. Every turn, every tool call, every observation gets appended to a SQLite database. When the agent needs to recall something, it writes SQL queries to filter and aggregate past events, or uses full-text search to find relevant passages.

The experimental setup was straightforward. Tardigrade was compared against six memory systems on four benchmark suites:

- **DolphinBench**: 600 tasks testing multi-session conversational recall, evaluated with GPT-5.6 Luna as the agent and GPT-5.6 Sol as the judge
- **LongMemEval V1** (Small and Medium): Tests long-context memory across sessions
- **LongMemEval V2**: A harder version with more complex reasoning over past interactions
- **BEAM**: Tests memory at four context sizes — 100K, 500K, 1M, and 10M tokens

The comparison included built-in memory (bare in-context learning), Mem0, Supermemory, Graphon, Hindsight, and Honcho. Each system was given the same tasks and evaluated on accuracy and total run cost.

## The Results: Raw Logs Win on Cost and Accuracy

On DolphinBench, Tardigrade scored 85.7% at $4.73 total cost. Graphon, the next best on accuracy, scored 84.0% at $11.84 — nearly triple the cost for lower accuracy. Mem0 scored 70.7% at $96.21, a twentieth of Tardigrade's accuracy-to-cost ratio. Supermemory reached 83.0% but at $71.18, fifteen times Tardigrade's cost.

On LongMemEval V1, Tardigrade scored 94.6% on the Small variant and 92.2% on Medium, leading all systems on both. On all four BEAM context sizes up to 10 million tokens, the raw-log approach maintained its lead.

On LongMemEval V2, the harder benchmark, Tardigrade scored 79.8%, close behind AgentRunbook-C at 81.2% — which also uses agentic search, but with grep over files rather than SQL over events. The fact that both top systems use agentic search over raw data, just with different implementations, reinforces the core finding.

| System | DolphinBench Score | Cost | Cost Ratio vs. Tardigrade |
|--------|-------------------|------|--------------------------|
| Tardigrade (raw logs) | 85.7% | $4.73 | 1x |
| Graphon V1 | 84.0% | $11.84 | 2.5x |
| Supermemory | 83.0% | $71.18 | 15x |
| Hindsight | 69.5% | $84.65 | 18x |
| Mem0 | 70.7% | $96.21 | 20x |
| Honcho | 68.5% | $142.85 | 30x |

*Source: Hatchery, DolphinBench 600 tasks, GPT-5.6 Luna high effort, GPT-5.6 Sol judge. Graphon V1 and Supermemory figures are self-reported by their respective vendors.*

## Why Stronger Models Make Simple Search Even Better

One of the most significant findings is how raw-log search scales with model intelligence. Holding the memory system constant and varying the model, Hatchery found that accuracy improved consistently across every benchmark.

On DolphinBench, moving from GPT-6 Luna to GPT-6.1 Terra to GPT-6.1 Sol lifted accuracy from 87.2% ($2.47) to 90.5% ($20.32) to 93.8% ($36.38). At every model tier, raw-log search beat bare 500K in-context learning at roughly a tenth of the cost.

The advantage grows with context size. Moving from GPT-6 Luna to GPT-6.1 Sol added 6.4 points on BEAM-100K, 9.9 points on BEAM-1M, and 13.8 points on BEAM-10M (53.2% to 67.0%). Stronger models are better at writing SQL queries, and this translates directly into recall scores.

This is the Bitter Lesson at work. As models get smarter, they get better at the general skill of searching raw data. Specialized systems that pre-compress information into handcrafted formats cannot benefit from model improvements in the same way — their bottleneck is the quality of the compression, not the quality of the search.

## When Pre-Compressed Memory Still Helps: Smaller Models

The research does not claim that specialized memory is useless. On Continual Learning Bench's database exploration suite — 40 stateful SQL episodes with a mid-run schema migration — raw logs alone roughly doubled the stateless baseline on frontier models, lifting mean reward from 0.422 to 0.768 on Opus 5.5 and from 0.282 to 0.727 on GPT-6.1 Terra.

But adding offline "sleep-time" wiki consolidation helped smaller and mid-tier models significantly. Sonnet 5.5 gained +0.227 from wiki consolidation. Haiku 5.5 gained +0.134. GPT-6 Luna gained +0.118.

The benefit shrank on stronger models: +0.039 on GPT-6.1 Sol, and it disappeared entirely on the strongest — -0.004 on GPT-6.1 Terra and -0.011 on Opus 5.5. Wikis act as a scaffold for weaker models that struggle to search effectively. Stronger models reconstruct what they need from the raw event log better than any pre-compressed store.

This has a practical implication: if you are deploying agents on smaller or cheaper models, some form of memory consolidation may still be worth the engineering effort. If you are using frontier models, it may be actively counterproductive — it adds cost without adding accuracy.

## The Architecture: Memory as a Hierarchy Over Raw Events

Kumar proposes a design that mirrors a computer's memory hierarchy rather than biological memory:

- **L0 (Hot Cache)**: Materialized views of frequent queries, sized by access frequency. Zero hops to retrieve. This is where you cache "the user lives in Lisbon" so you don't search the event log every time you need to set a timezone.
- **L1 (Index)**: High-scent pointers into the event log — summaries of logical episodes, table names, FTS5 search snippets. One hop to retrieve.
- **L2 (Event Log)**: The lossless, immutable source of truth. Unlimited capacity. Two or more hops, but nothing is lost.

The key insight is that L0 and L1 are optimizations, not the primary store. The event log remains the ground truth. When a cached value is contradicted by a new event, the cache is invalidated and linked to the new event. When a query cannot be answered from the cache, the agent falls through to the index, then to the raw log.

This is analogous to how modern transformer architectures handle context. Linear attention layers compress past tokens into a fixed-size state matrix before future queries are known — a lossy compression. Full self-attention keeps the complete KV history and waits for a query to attend over it. Hybrid models like Kimi K3 use linear attention for speed, backed by full attention layers for exact recall. The memory hierarchy proposes the same trade-off for agent memory across sessions.

## Why This Matters for Product Teams

For CTOs and product teams building AI agents, this research has several practical implications:

**Stop over-engineering memory.** If you are spending engineering time building custom fact extraction pipelines, graph schemas, or embedding strategies for agent memory, the return on that investment may be lower than simply storing raw events and giving your agent SQL access. The specialized approach costs more to build, more to run, and performs worse on benchmarks.

**Budget for inference, not memory infrastructure.** Tardigrade's $4.73 cost on DolphinBench was almost entirely inference cost — the agent generates SQL queries and reads results. Mem0's $96.21 cost included both inference and the overhead of running a separate extraction model on every turn, maintaining a vector store, and running similarity searches. The raw-log approach shifts spending from infrastructure to inference, which is where model improvements deliver compounding returns.

**Model choice matters more than memory design.** Because raw-log search scales with model intelligence, the single biggest lever for agent recall quality is the model running the search. A frontier model with raw-log access will outperform a mid-tier model with a sophisticated memory system. This aligns with what OpenAI's own jagged frontier data showed about [AI agent success rates varying by task type](/blog/openai-jagged-frontier-ai-agent-research-acceleration/) — the model's reasoning ability is the bottleneck, not the surrounding infrastructure.

**Latency is the real trade-off.** The one place where pre-compressed memory still wins is latency. If your agent needs to respond in under a second and searching raw logs takes three SQL queries across 10 million tokens, a cached fact is faster. For user-facing applications where response time is critical, a hybrid approach — cache the common cases, fall through to raw logs for everything else — is more defensible than a pure compression pipeline.

## What This Means for Educators and EdTech Builders

For STEAM educators and EdTech product teams, the implications are worth considering. If you are building AI tutoring or learning assistant systems, the temptation is to create structured memory stores that track "what the student knows" in a knowledge graph. This research suggests that a simpler approach — logging every interaction and letting the agent search that log — may produce better results, especially as models improve.

The finding that weaker models benefit from pre-compressed memory while stronger models do not has an equity dimension. Schools or institutions running agents on cheaper, smaller models may need memory consolidation to get acceptable performance. Organizations that can afford frontier models can skip the memory engineering entirely and get better results from raw-log search.

This connects to broader questions about [AI coding tools and developer skill atrophy](/blog/ai-coding-tools-developer-skill-atrophy/) — when infrastructure compensates for model limitations, you build dependencies that become unnecessary when models improve. Designing systems that rely on the model's growing capability rather than on fixed scaffolding is more future-proof, even if it means accepting lower performance today.

## For Pakistani Technology Teams

For Pakistani startups and technology teams building AI products, the cost implications are significant. Memory infrastructure — vector databases, embedding pipelines, extraction models — represents real cloud spend. Hatchery's data shows that the most expensive memory systems performed the worst. A startup in Karachi or Islamabad that simply logs agent events to a SQLite database and gives the agent SQL access can outperform teams using Mem0 at twenty times the cost.

This is consistent with what we have seen in building [LearnOSTEAM](/work/learnosteam) and other products: the simplest architecture that works is usually the right one. When you add complexity, you add failure modes, maintenance burden, and cost. The Bitter Lesson keeps reminding us that computation and general methods win over domain-specific engineering — and agent memory appears to be the latest case where this holds.

## What to Watch Next

- **Replication on open models.** Hatchery's benchmarks used proprietary frontier models (GPT-5.6, GPT-6, Opus 5.5). Whether open-source models like Llama or Mistral show the same scaling advantage with raw-log search remains an open question. If they do, the cost case for raw-log memory becomes even stronger.
- **Production deployments.** Benchmark results do not always translate to production. Real-world agent workloads involve multi-turn conversations, tool use, and interleaved human-agent collaboration. The memory hierarchy proposal (L0/L1/L2) needs implementation and testing in production environments.
- **Latency optimization.** The raw-log approach trades infrastructure cost for inference cost. For real-time applications, someone needs to build the caching layer (L0) that makes raw-log search practical without reintroducing the compression problem.
- **Integration with agent orchestration.** If you are using a framework like [Google's open-source AX orchestrator](/blog/google-ax-open-source-ai-agent-orchestration-kubernetes/) for running agents at scale, how does raw-log memory fit into the orchestration layer? The event log could naturally serve as both the execution record and the memory store, but this integration has not been demonstrated.
- **The Letta sleep-time compute paper.** Hatchery references [Letta's findings](https://arxiv.org/abs/2410.19265) that offline pre-computation helps most when queries are predictable, and that test-time compute over raw context wins when queries are hard to predict. This converging evidence from independent teams strengthens the case against ingest-time compression.

## The Broader Pattern

Rich Sutton wrote in [The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) in 2019: "The biggest lesson that can be read from 70 years of AI research is that general methods that leverage computation are ultimately the most effective, and by a large margin." The lesson was learned in computer chess, then in computer Go, then in computer vision, then in natural language processing. Each time, researchers built systems that leveraged human domain knowledge, and each time, those systems were eventually surpassed by simpler approaches that relied on search, learning, and more computation.

Agent memory appears to be the next domain where this lesson applies. The specialized systems — Mem0's fact extraction, Supermemory's temporal graphs, Graphon's knowledge structures — represent human-knowledge approaches to the memory problem. The raw-log approach is the general method: keep everything, let the model search, and rely on computation rather than handcrafted structure.

If the pattern holds, the memory systems we are building today will look like computer-chess engines from the 1980s — clever, domain-specific, and ultimately unnecessary. The models will get smarter, the search will get cheaper, and the raw event log will be enough.

## Sources

- [The bitter lesson for agent memory — Arjun Kumar, Hatchery, December 2, 2026](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
- [The Bitter Lesson — Rich Sutton, March 13, 2019](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)
- [Mem0](https://mem0.ai/) — AI agent memory platform
- [Supermemory](https://supermemory.ai/) — AI agent memory platform
- [Letta sleep-time compute paper](https://arxiv.org/abs/2410.19265)
- [Anthropic on agent memory](https://www.anthropic.com/research/building-effective-agents) — referenced by Hatchery as context for memory system taxonomy
