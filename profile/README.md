<div align="center">

# Skelf&nbsp;Research

**Independent UK AI research lab — we publish our research as software you can actually run.**

[![Open source](https://img.shields.io/badge/open_source-100%25-6366f1?style=flat-square)](https://github.com/Skelf-Research)
[![License](https://img.shields.io/badge/license-MIT_%2F_Apache--2.0-blue?style=flat-square)](https://github.com/Skelf-Research)
![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=fff)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=fff)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=fff)
![Zig](https://img.shields.io/badge/Zig-F7A41D?style=flat-square&logo=zig&logoColor=fff)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=fff)

[**Website**](https://skelfresearch.com) · [**Docs**](https://docs.skelfresearch.com) · [**Research**](https://skelfresearch.com/research) · [**Hugging&nbsp;Face**](https://huggingface.co/skelfresearch)

</div>

---

We don't write papers and leave the code as an exercise for the reader. Every project below is a **runnable research artefact** — install it, benchmark it, read the source, break it. Systems programming, LLM tooling, retrieval, agent protocols, privacy. All MIT / Apache-2.0.

## ⭐ Featured

> **[gpuemu](https://gpuemu.skelfresearch.com)** &nbsp;·&nbsp; `Rust`
> Your CUDA/Triton kernel passes `torch.allclose` and still ships a silent bug. gpuemu catches the ones that slip through — **10/10 LLM-style kernel bugs, 0 false positives, and no GPU required.**
> [site](https://gpuemu.skelfresearch.com) · [docs](https://docs.skelfresearch.com/gpuemu) · [code](https://github.com/skelf-labs/gpuemu)

> **[tessera](https://tessera.skelfresearch.com)** &nbsp;·&nbsp; `Python`
> Metadata-private messaging: hide *who talks to whom*, not just the payload. Schnorr zero-knowledge proofs + (ε,δ)-differentially-private cover traffic, **no central authority.**
> [site](https://tessera.skelfresearch.com) · [docs](https://docs.skelfresearch.com/tessera) · [code](https://github.com/Skelf-Research/tessera)

> **[sigc](https://sigc.skelfresearch.com)** &nbsp;·&nbsp; `Rust`
> The Quant's Compiler. Take an alpha idea to a deterministic backtest and ship the **same binary** to production — in minutes, not sprints.
> [site](https://sigc.skelfresearch.com) · [docs](https://docs.skelfresearch.com/sigc) · [code](https://github.com/Skelf-Research/sigc)

> **[zviz](https://zviz.skelfresearch.com)** &nbsp;·&nbsp; `Zig`
> Run code you can't trust, at native speed. 132 syscalls run native, 24 are blocked at seccomp, one is argument-filtered. **No userspace kernel, no daemon.**
> [site](https://zviz.skelfresearch.com) · [docs](https://docs.skelfresearch.com/zviz) · [code](https://github.com/Skelf-Research/zviz)

> **[mpl](https://mpl.skelfresearch.com)** &nbsp;·&nbsp; `Rust`
> A typed, measurable, *provable* contract layer between your agents and their tools — with tamper-evident audit trails that map to SOX, GDPR, and the EU AI Act.
> [site](https://mpl.skelfresearch.com) · [docs](https://docs.skelfresearch.com/mpl) · [code](https://github.com/Skelf-Research/mpl)

> **[slorg](https://slorg.skelfresearch.com)** &nbsp;·&nbsp; `Python`
> A search engine that drafts an answer *and a knowledge graph* **before** it queries the web. Open-source, OpenAI-compatible, SearxNG-backed.
> [site](https://slorg.skelfresearch.com) · [docs](https://docs.skelfresearch.com/slorg) · [code](https://github.com/Skelf-Research/slorg)

## 🧭 Explore the stack

<details open>
<summary><b>🔍 Retrieval &amp; memory</b></summary>

| Project | | Links |
|---|---|---|
| **embedcache** | Generate embeddings locally and cache them — no API keys, no rate limits | [site](https://embedcache.skelfresearch.com) · [docs](https://docs.skelfresearch.com/embedcache) · [code](https://github.com/Skelf-Research/embedcache) |
| **memista** | A lightweight vector search library for Rust | [site](https://memista.skelfresearch.com) · [docs](https://docs.skelfresearch.com/memista) · [code](https://github.com/Skelf-Research/memista) |
| **polymathy** | Turn search results into answer-engine chunks | [site](https://polymathy.skelfresearch.com) · [docs](https://docs.skelfresearch.com/polymathy) · [code](https://github.com/Skelf-Research/polymathy) |

</details>

<details open>
<summary><b>🧩 LLM tooling &amp; prompts</b></summary>

| Project | | Links |
|---|---|---|
| **promptel** | A declarative DSL for LLM prompts — write once, run across providers | [site](https://promptel.skelfresearch.com) · [docs](https://docs.skelfresearch.com/promptel) · [code](https://github.com/Skelf-Research/promptel) |
| **blogus** | `package.lock` for AI prompts — version prompts like dependencies | [site](https://blogus.skelfresearch.com) · [docs](https://docs.skelfresearch.com/blogus) · [code](https://github.com/Skelf-Research/blogus) |
| **perishable** | Ship AI features without shipping your API keys | [site](https://perishable.skelfresearch.com) · [docs](https://docs.skelfresearch.com/perishable) · [code](https://github.com/Skelf-Research/perishable) |
| **anouk** | Build AI-powered browser extensions in minutes | [site](https://anouk.skelfresearch.com) · [docs](https://docs.skelfresearch.com/anouk) · [code](https://github.com/Skelf-Research/anouk) |
| **direktor** | AI text-to-video pipeline — turn articles into narrated videos | [site](https://direktor.skelfresearch.com) · [docs](https://docs.skelfresearch.com/direktor) · [code](https://github.com/Skelf-Research/direktor) |

</details>

<details open>
<summary><b>🤝 Agents &amp; decisions</b></summary>

| Project | | Links |
|---|---|---|
| **savanty** | Describe an optimisation problem in English, get a guaranteed solution | [site](https://savanty.skelfresearch.com) · [docs](https://docs.skelfresearch.com/savanty) · [code](https://github.com/Skelf-Research/savanty) |
| **compere** | Intelligent pairwise comparisons — better rankings with fewer votes | [site](https://compere.skelfresearch.com) · [docs](https://docs.skelfresearch.com/compere) · [code](https://github.com/Skelf-Research/compere) |
| **l0l1** | An AI co-pilot for SQL — validation, PII detection, pattern learning | [site](https://l0l1.skelfresearch.com) · [docs](https://docs.skelfresearch.com/l0l1) · [code](https://github.com/Skelf-Research/l0l1) |

</details>

<details open>
<summary><b>⚙️ Systems &amp; performance</b></summary>

| Project | | Links |
|---|---|---|
| **numaperf** | A NUMA-first runtime for latency-critical Rust | [site](https://numaperf.skelfresearch.com) · [docs](https://docs.skelfresearch.com/numaperf) · [code](https://github.com/Skelf-Research/numaperf) |
| **waremax** | Deterministic simulator &amp; RL benchmark for warehouse robotics | [site](https://waremax.skelfresearch.com) · [docs](https://docs.skelfresearch.com/waremax) · [code](https://github.com/skelf-labs/waremax) |

</details>

## 🔬 Skelf Labs

**[Skelf Labs](https://github.com/skelf-labs)** is a neo AI lab working from model weights down to silicon. Open releases there include [gpuemu](https://github.com/skelf-labs/gpuemu) and [waremax](https://github.com/skelf-labs/waremax).

## 🧪 Why we build in the open

- **Reproducible or it didn't happen.** Every claim ships with the code and benchmark that back it.
- **Runnable research.** Each repo is both a paper's worth of ideas and a tool you can `install` today.
- **Permissive by default.** MIT / Apache-2.0, so you can build on any of it without asking.

## 🤝 Get involved

Star what's useful, open an issue, or send a PR — every repo welcomes contributions. Building something with our work, collaborating on research, or funding it? **[contact@skelfresearch.com](mailto:contact@skelfresearch.com)**

<div align="center"><sub><b>Skelf Research Limited</b> · United Kingdom · Advancing AI through open science</sub></div>

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/abhicris"><img src="https://github.com/abhicris.png?size=96" width="48" height="48" alt="abhicris" title="abhicris"></a>
<a href="https://github.com/Aadithya-kl"><img src="https://github.com/Aadithya-kl.png?size=96" width="48" height="48" alt="Aadithya-kl" title="Aadithya-kl"></a>
<a href="https://github.com/tavily-integrations"><img src="https://github.com/tavily-integrations.png?size=96" width="48" height="48" alt="tavily-integrations" title="tavily-integrations"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3ASkelf-Research+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or say hello in [Discussions](https://github.com/orgs/Skelf-Research/discussions).

<!-- contributors:end -->
