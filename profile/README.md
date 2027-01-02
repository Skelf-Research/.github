<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Skelf-Research/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/Skelf-Research/.github/main/profile/assets/wordmark-light.png" alt="Skelf Research" width="440">
  </picture>
</p>

<p align="center"><b>Make the next AI or systems decision with evidence.</b><br>
Independent applied research from St Andrews, Scotland: reproducible experiments and software you can inspect.</p>

<p align="center">
  <a href="https://www.skelfresearch.com">skelfresearch.com</a> ·
  <a href="https://docs.skelfresearch.com">Docs</a> ·
  <a href="https://huggingface.co/skelfresearch">Datasets on Hugging Face</a> ·
  <a href="mailto:contact@skelfresearch.com">contact@skelfresearch.com</a>
</p>

---

**Skelf Research** investigates questions about reliability, performance and correctness in AI and systems work. We fix a threshold before we measure, test against a real baseline, and publish what we find, including the negative results. The tools we build to do that are open source, and they live here.

### What we build

| project | what it does | |
|---|---|---|
| **[polymathy](https://github.com/Skelf-Research/polymathy)** | Turn search results into answer-ready chunks: a Rust web service that makes a search backend into an answer engine. | [site](https://polymathy.skelfresearch.com) · [docs](https://docs.skelfresearch.com/polymathy) |
| **[slorg](https://github.com/Skelf-Research/slorg)** | A search engine that drafts an answer and a knowledge graph before it queries the web. | [site](https://slorg.skelfresearch.com) · [docs](https://docs.skelfresearch.com/slorg) |
| **[mdcrawl](https://github.com/Skelf-Research/mdcrawl)** | Turn web pages into clean Markdown for LLMs: a self-hosted API with caching and sitemap or site crawls. [Python client](https://github.com/Skelf-Research/mdcrawl-python). | |
| **[memwell](https://github.com/Skelf-Research/memwell)** | Self-hosted memory for agents: vector, keyword and hybrid search over collections. [Python client](https://github.com/Skelf-Research/memwell-python). | [docs](https://skelf-research.github.io/memwell-docs/) |
| **[placeprobe](https://github.com/Skelf-Research/placeprobe)** | Ask a vision model where a photo was taken: location and landmark guesses with reasoning and confidence. Self-hosted; strips GPS data from uploads. | |
| **[embedcache](https://github.com/Skelf-Research/embedcache)** | Stop recomputing embeddings: generate them locally and cache them, with no API keys. | [site](https://embedcache.skelfresearch.com) · [docs](https://docs.skelfresearch.com/embedcache) |
| **[memista](https://github.com/Skelf-Research/memista)** | A lightweight vector search library for Rust. | [site](https://memista.skelfresearch.com) · [docs](https://docs.skelfresearch.com/memista) |
| **[savanty](https://github.com/Skelf-Research/savanty)** | Describe an optimisation problem in English and get a solution a constraint solver guarantees. | [site](https://savanty.skelfresearch.com) · [docs](https://docs.skelfresearch.com/savanty) |
| **[compere](https://github.com/Skelf-Research/compere)** | Better rankings from fewer votes, using pairwise comparisons. | [site](https://compere.skelfresearch.com) · [docs](https://docs.skelfresearch.com/compere) |
| **[l0l1](https://github.com/Skelf-Research/l0l1)** | A co-pilot for SQL: validates queries, detects PII and learns your patterns. | [site](https://l0l1.skelfresearch.com) · [docs](https://docs.skelfresearch.com/l0l1) |
| **[perishable](https://github.com/Skelf-Research/perishable)** | Ship AI features without shipping your API keys. | [site](https://perishable.skelfresearch.com) · [docs](https://docs.skelfresearch.com/perishable) |
| **[anouk](https://github.com/Skelf-Research/anouk)** | Build AI-powered browser extensions in minutes, not days. | [site](https://anouk.skelfresearch.com) · [docs](https://docs.skelfresearch.com/anouk) |
| **[direktor](https://github.com/Skelf-Research/direktor)** | Turn articles into narrated videos with a text-to-video pipeline. | [site](https://direktor.skelfresearch.com) · [docs](https://docs.skelfresearch.com/direktor) |

Our lab work on model weights, GPU kernels and RL environments is at **[Skelf Labs](https://github.com/skelf-labs)**: [gpuemu](https://github.com/skelf-labs/gpuemu) catches GPU kernels that are silently wrong, without a GPU, and [waremax](https://github.com/darg-labs/waremax) is a deterministic warehouse simulator and RL benchmark.

### Contribute

Every repo above is open to contributions, and each has issues ready to pick up.

- **Pick an issue:** start with a [`good first issue`](https://github.com/search?q=org%3ASkelf-Research+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues). Comment on it to claim it.
- **Report what breaks:** a bug report with a minimal reproduction is a real contribution, and so is a benchmark that disagrees with ours.
- **Ask or propose:** say hello or float an idea in [Discussions](https://github.com/orgs/Skelf-Research/discussions).

**Pick a track.** Each link opens the open good first issues for that part of the org:

- **Rust services and libraries** (polymathy, embedcache, memista): [good first issues](https://github.com/search?q=repo:Skelf-Research/polymathy+repo:Skelf-Research/embedcache+repo:Skelf-Research/memista+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **Python services and clients** (mdcrawl, memwell, placeprobe, savanty, compere, l0l1, direktor): [good first issues](https://github.com/search?q=repo:Skelf-Research/mdcrawl+repo:Skelf-Research/mdcrawl-python+repo:Skelf-Research/memwell+repo:Skelf-Research/memwell-python+repo:Skelf-Research/placeprobe+repo:Skelf-Research/savanty+repo:Skelf-Research/compere+repo:Skelf-Research/l0l1+repo:Skelf-Research/direktor+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **JavaScript and TypeScript** (anouk, slorg, perishable): [good first issues](https://github.com/search?q=repo:Skelf-Research/anouk+repo:Skelf-Research/slorg+repo:Skelf-Research/perishable+is:issue+is:open+label:%22good+first+issue%22&type=issues)
- **No code: awesome lists and docs**: [list entries](https://github.com/search?q=repo:Skelf-Research/awesome-agent-memory+repo:Skelf-Research/awesome-embedding-infrastructure+repo:Skelf-Research/awesome-llm-web-crawling+repo:Skelf-Research/awesome-open-answer-engines+is:issue+is:open+label:%22good+first+issue%22&type=issues) · [documentation issues](https://github.com/search?q=org:Skelf-Research+is:issue+is:open+label:documentation&type=issues)
- **Integrations** (LangChain, LlamaIndex and MCP adapters, container images, model endpoints): [integration issues](https://github.com/search?q=org:Skelf-Research+is:issue+is:open+label:integration&type=issues)

**Finished one? Try a second project.** These pairs really fit together:

- **polymathy + embedcache:** embedcache already serves the content-processor API polymathy calls. [polymathy#13](https://github.com/Skelf-Research/polymathy/issues/13) wires them into one `docker compose up`.
- **embedcache + memista:** embedcache makes embeddings locally, memista stores and searches them.
- **mdcrawl + memwell:** both have the same LangChain, LlamaIndex and MCP integration issues, so what you learn on one carries over.
- **a server + its Python client:** [mdcrawl](https://github.com/Skelf-Research/mdcrawl) with [mdcrawl-python](https://github.com/Skelf-Research/mdcrawl-python), [memwell](https://github.com/Skelf-Research/memwell) with [memwell-python](https://github.com/Skelf-Research/memwell-python). An API change usually needs a client change too.

More in the [contributing guide](https://github.com/Skelf-Research/.github/blob/main/CONTRIBUTING.md) and [standing out as a contributor](https://github.com/Skelf-Research/.github/blob/main/STANDING-OUT.md).

### Open data

The data behind our papers is on Hugging Face:

| dataset | what's in it |
|---|---|
| [**principle-bench**](https://huggingface.co/datasets/skelfresearch/principle-bench) | A four-axis trustworthiness benchmark for LLM-as-judge in principle-based regulation (SeT-LLM @ KDD 2026) |
| [**minimal-core-benchmark**](https://huggingface.co/datasets/skelfresearch/minimal-core-benchmark) | 77 constraint-satisfaction and optimisation problems across seven domains, each in plain English with a machine-checkable spec and an exact oracle |
| [**on-device-auction-audit**](https://huggingface.co/datasets/skelfresearch/on-device-auction-audit) | Information and incentive misalignment when ad auctions move on device |

How we work, and every public claim with its source and limits: [methods](https://www.skelfresearch.com/methods/) · [evidence register](https://www.skelfresearch.com/evidence/).

<sub>Skelf Research Ltd · SC809174 · St Andrews, Scotland. Have a decision you need evidence for? See our [services](https://www.skelfresearch.com/services/).</sub>

## Contributors

Shipped a merged PR here? Add yourself to the [talent hub](https://github.com/Skelf-Research/talent) so clients and employers can find your work.

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/ShahadatTest"><img src="https://github.com/ShahadatTest.png?size=96" width="48" height="48" alt="ShahadatTest" title="ShahadatTest"></a>
<a href="https://github.com/sabizzy"><img src="https://github.com/sabizzy.png?size=96" width="48" height="48" alt="sabizzy" title="sabizzy"></a>
<a href="https://github.com/AhmadBilalDSA"><img src="https://github.com/AhmadBilalDSA.png?size=96" width="48" height="48" alt="AhmadBilalDSA" title="AhmadBilalDSA"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/Pybsama"><img src="https://github.com/Pybsama.png?size=96" width="48" height="48" alt="Pybsama" title="Pybsama"></a>
<a href="https://github.com/brevitywithorion"><img src="https://github.com/brevitywithorion.png?size=96" width="48" height="48" alt="brevitywithorion" title="brevitywithorion"></a>
<a href="https://github.com/riyagoyal08010-glitch"><img src="https://github.com/riyagoyal08010-glitch.png?size=96" width="48" height="48" alt="riyagoyal08010-glitch" title="riyagoyal08010-glitch"></a>
<a href="https://github.com/volkan-creator"><img src="https://github.com/volkan-creator.png?size=96" width="48" height="48" alt="volkan-creator" title="volkan-creator"></a>
<a href="https://github.com/h1a2r3s4h"><img src="https://github.com/h1a2r3s4h.png?size=96" width="48" height="48" alt="h1a2r3s4h" title="h1a2r3s4h"></a>
<a href="https://github.com/abhicris"><img src="https://github.com/abhicris.png?size=96" width="48" height="48" alt="abhicris" title="abhicris"></a>
<a href="https://github.com/Aadithya-kl"><img src="https://github.com/Aadithya-kl.png?size=96" width="48" height="48" alt="Aadithya-kl" title="Aadithya-kl"></a>
<a href="https://github.com/tavily-integrations"><img src="https://github.com/tavily-integrations.png?size=96" width="48" height="48" alt="tavily-integrations" title="tavily-integrations"></a>
<a href="https://github.com/maxlongartist"><img src="https://github.com/maxlongartist.png?size=96" width="48" height="48" alt="maxlongartist" title="maxlongartist"></a>
<a href="https://github.com/jwalith4418-Mj"><img src="https://github.com/jwalith4418-Mj.png?size=96" width="48" height="48" alt="jwalith4418-Mj" title="jwalith4418-Mj"></a>
<a href="https://github.com/VENKATESH7569"><img src="https://github.com/VENKATESH7569.png?size=96" width="48" height="48" alt="VENKATESH7569" title="VENKATESH7569"></a>
<a href="https://github.com/Song-d-s"><img src="https://github.com/Song-d-s.png?size=96" width="48" height="48" alt="Song-d-s" title="Song-d-s"></a>
<a href="https://github.com/Shiva-Chunbuk"><img src="https://github.com/Shiva-Chunbuk.png?size=96" width="48" height="48" alt="Shiva-Chunbuk" title="Shiva-Chunbuk"></a>
<a href="https://github.com/shubhansh13"><img src="https://github.com/shubhansh13.png?size=96" width="48" height="48" alt="shubhansh13" title="shubhansh13"></a>
<a href="https://github.com/qiaobochi040726-source"><img src="https://github.com/qiaobochi040726-source.png?size=96" width="48" height="48" alt="qiaobochi040726-source" title="qiaobochi040726-source"></a>
<a href="https://github.com/isa-2004"><img src="https://github.com/isa-2004.png?size=96" width="48" height="48" alt="isa-2004" title="isa-2004"></a>
<a href="https://github.com/ShashankS1011"><img src="https://github.com/ShashankS1011.png?size=96" width="48" height="48" alt="ShashankS1011" title="ShashankS1011"></a>
<a href="https://github.com/Lazarus-coder"><img src="https://github.com/Lazarus-coder.png?size=96" width="48" height="48" alt="Lazarus-coder" title="Lazarus-coder"></a>
<a href="https://github.com/JoseFernandoMunguiaZertuche"><img src="https://github.com/JoseFernandoMunguiaZertuche.png?size=96" width="48" height="48" alt="JoseFernandoMunguiaZertuche" title="JoseFernandoMunguiaZertuche"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/search?q=org%3ASkelf-Research+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or say hello in [Discussions](https://github.com/orgs/Skelf-Research/discussions).

<!-- contributors:end -->
