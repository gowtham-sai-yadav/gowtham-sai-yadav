<div align="center">

# Gowtham Sai G

**AI Research Engineer at LH2 AI Labs** · I build at the edge of AI and real-world systems

[![Portfolio](https://img.shields.io/badge/Portfolio-gowthamsai.in-94A6FF?style=flat-square&labelColor=0b0e16)](https://gowthamsai.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/gowtham-sai-yadav)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/gowthamsaiyadav)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:gowthamyadav023@gmail.com)

</div>

---

I like the gap between a research idea and something people will actually pay for: work out what the customer needs first, then build it so it holds up. That has meant ML training fixes, evaluation infrastructure, fintech product, a storage engine, and once a ₹55L college fest.

- 🔭  **Now at LH2 AI Labs:** I build the pipelines that turn real codebases into benchmark and RL tasks frontier AI labs buy to train and evaluate coding agents. **250+ Terminal-Bench tasks** so far, plus SWE-bench Pro, DeepSWE, and SWE-sweep
- 🔧  **5 merged PRs across [HuggingFace](https://github.com/huggingface/trl/pulls?q=is%3Apr+author%3Agowtham-sai-yadav), EleutherAI, and Unsloth**, including a silent training-corruption bug in GRPO that I found, reported, and fixed
- ⚙️  For fun I write systems software: a storage engine in Go, developer tools, and application security
- 🎓  CS undergrad at **BITS Pilani**, studying alongside the job
- 🌐  More about me at **[gowthamsai.in](https://gowthamsai.in)**

## Open Source

| Contribution | What it was |
| :-- | :-- |
| **[trl#6534](https://github.com/huggingface/trl/pull/6534)** `merged` | GRPO silently accepted a reward function returning the wrong number of rewards, broadcasting one value across every completion and poisoning training. Filed [issue #6533](https://github.com/huggingface/trl/issues/6533) with a repro, shipped the guard plus a regression test, replicated it in RLOO on review. |
| **[trl#6503](https://github.com/huggingface/trl/pull/6503)** `merged` | Defaulted GRPO to the importance-sampling-corrected KL gradient. A maintainer pushed back, so I reproduced their script, found my own "no-op" claim was wrong, and said so. |
| **[trl#6477](https://github.com/huggingface/trl/pull/6477)** `merged` | Completed the `GRPOConfig.loss_type` docs across all 8 loss types. |
| **[lm-evaluation-harness#3950](https://github.com/EleutherAI/lm-evaluation-harness/pull/3950)** `merged` | The 67-subject TMMLU+ benchmark stopped loading on `datasets>=4`. Repointed it at a parquet-native mirror, proving parity by diffing git blob hashes across 267 files. |
| **[unslothai/notebooks#306](https://github.com/unslothai/notebooks/pull/306)** `merged` | Added a SmolLM3 (3B) conversational fine-tuning notebook. |

## Featured Projects

| Project | What it is |
| :-- | :-- |
| **[entangle](https://github.com/gowtham-sai-yadav/entangle)** | Hand a live coding-agent session to another machine, or another person, with every file path rewritten so it resumes. Three-word code, end-to-end encrypted, no server in the middle. Claude Code, Codex, opencode. 28 stars, 17 releases, [writeup](https://gowthamsai.in/blog/claude-code-sessions-between-machines/). `Go` |
| **[swe-benchmark-pipeline](https://github.com/gowtham-sai-yadav/swe-benchmark-pipeline)** | Turn any Python repo into a reproducible environment, a code knowledge layer, and execution-validated benchmark tasks for AI coding agents. `Python` |
| **[Viveka](https://github.com/gowtham-sai-yadav/viveka-env)** | An RL environment that teaches agents to pause and confirm before an irreversible action, graded by a 6-component deterministic reward with no LLM-as-judge. Top 9 of 70,000+ at the Meta × Scaler OpenEnv hackathon. `Python · GRPO/TRL` |
| **[gravel](https://github.com/gowtham-sai-yadav/gravel)** | An embeddable LSM-tree key-value storage engine written from scratch: skip-list memtable, WAL with crash recovery, SSTables, bloom filters, leveled compaction. ~295K writes/sec. `Go` |

## Experience

- **LH2 AI Labs**, AI Research Engineer (Aug 2026–now, full-time): end-to-end pipelines for Terminal-Bench, SWE-bench Pro, DeepSWE, and SWE-sweep tasks, the data frontier AI labs buy to train coding agents. 250+ Terminal-Bench tasks, tasks hardened against models that cheat, 50+ merged PRs in my first three months. Client-facing: I work out requirements with the clients' engineering teams and hand the work over.
- **Scaler AI Labs**, AI Engineer intern (Jan–May 2026): delivered 5 LLM agent environments to frontier-lab clients (Asana MCP at a perfect 1.0 across 52 tasks, HelloSign at 92.94% client QA), a distributed MCP server at sub-200ms p99, and Pulse, an LLM extraction pipeline live for a 20,000-user org.
- **Wealthy**, SDE-1, promoted from intern (Aug 2024–Aug 2025): owned the internal CRM used by 7,700+ partners behind ₹4,000+ Cr AUM; cut API latency 32% and lifted conversion 37%, which for a distribution business is revenue.

## Tech

![My tech stack](https://skillicons.dev/icons?i=go,python,pytorch,java,cpp,ts,react,nextjs,tailwind,fastapi,django,spring,nodejs,graphql,postgres,redis,mongodb,docker,aws,kubernetes,nginx,linux,git)

## Stats

<div align="center">

![Gowtham's GitHub stats](https://github-readme-stats.vercel.app/api?username=gowtham-sai-yadav&show_icons=true&hide_border=true&count_private=true&title_color=94a6ff&icon_color=94a6ff&text_color=9ba3b7&bg_color=0b0e16)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=gowtham-sai-yadav&layout=compact&hide_border=true&title_color=94a6ff&text_color=9ba3b7&bg_color=0b0e16)

</div>

---

<div align="center"><i>I like building things that don't exist yet. If it sounds hard, I'm probably already working on it.</i></div>
