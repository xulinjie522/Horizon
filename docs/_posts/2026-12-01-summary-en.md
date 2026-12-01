---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 55 items, 13 important content pieces were selected

---

**Technology News**
1. [CIRG: Anthropic Lattice Findings Don&\#x27;t Undermine Mainstream Post-Quantum Standards](#item-tech-news-1) ⭐️ 8.0/10
2. [Debugging hidden TCP throttling from cgroup memory pressure in Linux](#item-tech-news-2) ⭐️ 8.0/10
3. [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](#item-tech-news-3) ⭐️ 7.0/10
4. [Dario Amodei Essay on Pacing Frontier AI Draws Debate](#item-tech-news-4) ⭐️ 7.0/10
5. [Roc releases 0.1.0 after eight years](#item-tech-news-5) ⭐️ 7.0/10
6. [PocketRL claims 7B RLVR training on a single RTX 5090](#item-tech-news-6) ⭐️ 7.0/10
7. [DataCo supply chain dataset reportedly synthetic, used in 336 papers](#item-tech-news-7) ⭐️ 7.0/10
8. [Mistral releases 1.24B open-weight multimodal embedding model](#item-tech-news-8) ⭐️ 7.0/10
9. [IBM releases Granite Vision 5.0 4B for visual document understanding](#item-tech-news-9) ⭐️ 7.0/10
10. [ASML, TSMC reportedly plan larger EUV masks to double exposure throughput](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic bars new frontier models from next-gen R&amp;D for 14 days, delays pretraining](#item-tech-news-11) ⭐️ 7.0/10
12. [Apple signs news deals to let Siri AI cite reporting](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [China Imposes Export Licensing on Some Legged Robots](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [CIRG: Anthropic Lattice Findings Don&\#x27;t Undermine Mainstream Post-Quantum Standards](https://cirg.org/statements/1/?dedupe) ⭐️ 8.0/10

The Cryptography Incident Review Group published an initial assessment concluding that Anthropic&\#x27;s lattice-cryptography results do not undermine mainstream unstructured-lattice post-quantum systems. Anthropic released four theory papers, one of which presents a quantum algorithm that solves some of the mathematical problems behind ML-KEM and ML-DSA at a faster asymptotic rate, but only for key sizes far beyond real-world use; at realistic key lengths it remains much slower than existing methods, and Anthropic said attempts to turn it into a practical attack failed and that it still regards both standards as among the strongest public-key algorithms available. The work, produced with an unreleased Claude model, has no real-world consequences for today&\#x27;s security systems, and drafts were shared with outside cryptographers and the U.S. government. CIRG&\#x27;s statement nonetheless urges NIST and other bodies to prioritize standardizing additional public-key cryptosystems built on diverse designs, even at some cost in efficiency.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** Lattice-based cryptography underlies NIST&\#x27;s ML-KEM and ML-DSA post-quantum standards, so claims about faster attacks on lattice problems draw close scrutiny. Horizon&\#x27;s Nov. 29 digest reported unconfirmed claims that leading AI labs might have found an algorithm capable of breaking RSA and other public-key cryptosystems in polynomial time, with no paper or named lab then identified; CIRG&\#x27;s assessment now addresses Anthropic&\#x27;s specific lattice papers, which the source says yield only an asymptotic quantum speedup at key sizes far beyond practical use.

**「Impact」** Organizations migrating to post-quantum cryptography are advised by Anthropic to continue the move using hybrid schemes and systems that can be switched quickly, rather than treating ML-KEM or ML-DSA as compromised. CIRG&\#x27;s recommendation points standards bodies toward adding public-key options from diverse designs, which would affect what algorithms implementers can eventually choose from, while commenters note TLS currently offers few post-quantum options.

**「Community Discussion」** Commenters described the outcome as less alarming than early rumors suggested, and one reader questioned why the episode required assembling roughly 21 top cryptographers, forming an incident response group and debating responsible disclosure. Another commenter, quoting CIRG&\#x27;s own text, characterized the result as a &quot;galactic algorithm&quot; with no practical impact.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/d41586-026-03875-6">2026-11-29 — Unconfirmed reports: top AI labs may have found RSA-breaking algorithm</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-2"></a>
### [Debugging hidden TCP throttling from cgroup memory pressure in Linux](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A CDN77 blog post walks through how cgroup memory pressure can silently throttle nginx&\#x27;s TCP sockets, and how to investigate and mitigate it. As one reader quotes from the article, memory reclaim records how many pages it scanned and how many it freed per cgroup; once roughly 2 MB worth of pages have been scanned the kernel turns that into a ratio, and if less than about 40% of what it walked was freed, every socket in that cgroup is throttled for one second. The article notes that systemd places each service, including nginx, into its own cgroup and sets default controllers, which is how an application can end up subject to this behavior without any obvious configuration. The write-up is a practitioner debugging account rather than a kernel change announcement, so the described behavior reflects the author&\#x27;s investigation on their setup.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Background」** Linux’s TCP stack can throttle sockets when TCP memory is under pressure. When the cgroup memory controller is loaded—as it is by default on most distributions—the kernel also checks whether the socket’s own cgroup is under memory pressure, adding a per-cgroup condition to that throttling path. The \`cgroup.memory=nosocket\` boot parameter disables socket memory accounting.

**「Impact for operators」** For nginx deployments under systemd with the memory controller enabled, socket-level throttling can appear as unexplained latency or throughput drops even when the host has plenty of free memory, since the quoted reclaim calculation does not factor in free memory. A commenter points to the boot parameter \`cgroup.memory=nosocket\` as the current workaround, which stops socket memory from being counted against the cgroup&\#x27;s limit — reasonable, they argue, because socket memory is usually negligible, but it does mean that usage is no longer capped.

**「Community discussion」** Readers welcomed the write-up as a rare concrete translation of networking concepts into Linux implementation detail, with one calling out the systemd cgroup setup as a useful nugget. One commenter questioned why memory pressure is detected from a scanned-versus-freed page ratio rather than from the machine&\#x27;s actual free memory, and another warned that the cgroup memory controller also charges filesystem caches and tmpfs, so using it purely as a guard against application leaks can degrade cache-dependent performance well before any OOM kill.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://docs.kernel.org/admin-guide/kernel-parameters.html">The kernel ’s command-line parameters — The Linux Kernel ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#TCP`, `#cgroups`, `#nginx`, `#debugging`

---

<a id="item-tech-news-3"></a>
### [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

QuixiAI&\#x27;s nvdriver is a clean-room, open-source Rust Linux kernel driver project for Nvidia GPUs, posted to GitHub and discussed on Hacker News. It is early-stage and unproven: the supplied item gives no supported GPU models, kernel versions, feature coverage, or performance results, and does not establish that it works. Hacker News discussion focused on whether undocumented hardware behavior can be replicated cleanly and whether a clean-room approach avoids legal problems.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「What already existed」** NVIDIA has shipped open-source Linux kernel modules since 2022, but those modules pair with a proprietary user-space stack, and the long-standing community alternative has been Nouveau, with a Rust-based Nova driver also in development. nvdriver positions itself differently: it describes itself as a clean-room, reverse-engineered drop-in replacement for NVIDIA&\#x27;s proprietary kernel driver, and Phoronix reports the project claims user-space compatibility with libcuda.so, nvidia-smi, PyTorch, cuDNN and llama.cpp. Commenters on the submission questioned the distinction, arguing the remaining proprietary pieces are largely in user space rather than the kernel driver.

**「Impact」** For developers and Nvidia GPU owners looking for an open kernel driver, nvdriver cannot yet be evaluated as a replacement: the supplied information gives no compatibility list or evidence of a working feature set, so any use would require independent testing against a specific GPU and kernel version.

**「Community discussion」** Commenters split on feasibility: one former AMD GPU-driver developer argued that undocumented low-level controls and “chicken bits” make a clean-room driver extremely hard, while another contended that frontier LLMs are effective at hill-climbing toward parity with an existing driver. A separate thread questioned what nvdriver adds beyond Nvidia&\#x27;s existing open-gpu-kernel-modules and asked whether the remaining proprietary pieces are in user space rather than the kernel.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>
<li><a href="https://www.phoronix.com/news/NVDRIVER-0.1">AI Generated, Reverse Engineered NVDRIVER ... - Phoronix</a></li>
<li><a href="https://github.com/NVIDIA/open-gpu-kernel-modules">GitHub - NVIDIA / open - gpu - kernel - modules : NVIDIA Linux open GPU ...</a></li>
<li><a href="https://www.techpowerup.com/352763/steamos-is-getting-native-nvidia-gpu-driver-support">SteamOS is Getting Native NVIDIA GPU Driver Support | TechPowerUp</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#Rust`, `#Linux kernel`, `#Nvidia`, `#GPU drivers`

---

<a id="item-tech-news-4"></a>
### [Dario Amodei Essay on Pacing Frontier AI Draws Debate](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei published &quot;We Must Pace the Frontier, Part 2,&quot; an essay on pacing frontier AI development. The supplied item does not include the essay body, so its specific recommendations, conditions, or commitments cannot be verified, and no concrete policy or product change is established. The piece is a policy and analysis argument rather than a shipped capability or independently measured result.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Amodei, Anthropic’s CEO, had already framed “pacing” as slowing the rate of capability improvement rather than pausing AI development altogether. In September 2026 he publicly called for an AI slowdown, and OpenAI CEO Sam Altman said he agreed that the frontier needs to be paced. Part 2 continues that argument as the debate turns on safety and competitive incentives.

**「Slower Anthropic releases, uncertain for rivals」** Amodei said Anthropic has already slowed pretraining of its next model, so developers and enterprises planning upgrades around Anthropic&\#x27;s release cadence should expect longer gaps between frontier versions rather than a predictable schedule. The proposal is framed as a three-step plan to bring other labs into a shared pace, so whether competing model providers face the same constraint depends on whether they adopt it; commenters in the discussion argue that startups training their own custom models would be the most exposed if pacing became a norm.

**「Community Discussion」** Commenters split on whether voluntary pacing is credible: one argued that if a linked claim were true, startups training their own custom models would be crippled, while another said non-US labs should keep moving as fast as possible. Others said previous pause announcements were followed shortly by new model releases and asked who actually sets the frontier pace, with one commenter questioning the existential-risk framing and requesting a plausible narrative.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an... | The Guardian</a></li>
<li><a href="https://www.lesswrong.com/posts/iWPDPWAPCGiSMiFA2/we-must-pace-the-frontier">We Must Pace The Frontier — LessWrong</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>
<li><a href="https://www.businessinsider.com/dario-amodei-essay-pacing-frontier-part-2-speed-limits-rsi-2026-11">8 Takeaways From Dario Amodei&#x27;s New AI Essay - Business Insider</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#frontier models`, `#AI competition`, `#industry policy`

---

<a id="item-tech-news-5"></a>
### [Roc releases 0.1.0 after eight years](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc has published version 0.1.0, its first tagged release after eight years of development, giving users of the functional programming language a pre-1.0 build to evaluate. The release is a 0.1.0 version rather than a 1.0 stability milestone, so it remains an early-stage language release.

hackernews · DrDeadCrash · Nov 30, 12:15 · [Discussion](https://news.ycombinator.com/item?id=50698834)

**「Background」** Roc&\#x27;s design began in 2018 under creator Richard Feldman, and the project rewrote its compiler in Zig, completing that rewrite in 2026, according to release coverage. Its stated goals are to compile faster than Go, run nearly as fast as Rust, and provide reliability guarantees that Feldman says no mainstream language offers today.

**「Impact」** Developers can now evaluate Roc at a tagged 0.1.0 release, but because it is not a 1.0 release, teams should treat language stability and long-term compatibility as open questions rather than settled guarantees.

**「Community discussion」** A two-year Roc user praises its compilation speed, hot reloading, and error handling and reports building Joy, a full-stack web framework, on the language; another commenter says a screenwriting application uses Roc and credits its design with making fast code easier without fighting the language. A separate commenter highlights Roc’s union-based error handling, in which callers handle chosen errors and propagate the rest, while another says they remain reluctant to adopt a language in its infancy without knowing whether it can support sophisticated software such as web servers or GUI applications.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=a7qEOtkkDb8">A Preview of Roc 0.1.0 by Richard Feldman - YouTube Roc 0.1.0 released: functional language&#x27;s first numbered ... The Roc Programming Language Roc 0.1.0: Functional Language Release After 8 Years Roc 0.1.0：八年、两次编译器重写，和一份不吹牛的基准表 A Preview of Roc 0.1.0 by Richard Feldman - daily.dev</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#Roc`, `#functional programming`, `#error handling`, `#language design`

---

<a id="item-tech-news-6"></a>
### [PocketRL claims 7B RLVR training on a single RTX 5090](https://arxiv.org/abs/2611.37942) ⭐️ 7.0/10

PocketRL, a newly posted arXiv preprint and open-source codebase, proposes a memory-efficient RLVR training method that its authors say can train a 7B model on one RTX 5090 and a 27B model on four GPUs without CPU offloading. The approach combines ActGRA, which projects each layer’s gradient and optimizer state onto a QR-fitted basis derived from the layer’s input activations, with 16-bit weights plus an extra half-byte per weight to preserve rounding error and prevent small updates from being lost. The authors claim an 84% reduction in memory for 7B training, a competitive 7B run in under 8 hours for $4.71, and more than a 77% lower cost per 27B training step than similar codebases. These figures come from the abstract and have not been independently verified.

reddit · r/MachineLearning · progenitor414 · Nov 30, 19:18 · [Discussion](https://www.reddit.com/r/MachineLearning/comments/1y9h20n/r_pocketrl_training_a_7b_language_model_with/)

**「Why RLVR memory is the bottleneck」** RLVR post-training optimizes a model against automatically checkable rewards rather than a learned reward model, and it is now a common way to post-train large language models. Its memory footprint — weights, gradients, optimizer states and activations, all held alongside the weights used for inference — is what makes long RLVR runs expensive. Earlier memory-saving approaches projected each layer&\#x27;s gradient onto randomly chosen bases; PocketRL&\#x27;s authors argue that a basis fitted to the layer&\#x27;s input activations retains substantially more of the gradient, which is the premise behind their ActGRA method.

**「Impact」** Researchers considering RLVR experiments on consumer hardware could use the released codebase to attempt 7B training on a single RTX 5090 instead of a multi-GPU setup, but the reported 84% memory reduction and $4.71 run cost should be reproduced on their own workloads before being used for hardware or budget planning.

**Tags**: `#reinforcement learning`, `#LLM training`, `#memory efficiency`, `#consumer GPUs`, `#quantization`

---

<a id="item-tech-news-7"></a>
### [DataCo supply chain dataset reportedly synthetic, used in 336 papers](https://www.kaggle.com/code/deadlytoxin/dataco-is-synthetic-proofs) ⭐️ 7.0/10

A Reddit post and linked Kaggle notebook report that the widely used DataCo SMART Supply Chain dataset is largely synthetic, contradicting its Mendeley description as supply-chain data from DataCo Global. The analysis claims about 90% of the data comes from two demonstration datasets, that 13 columns are deterministically derived from IDs or other columns via modulo or piecewise functions, and that 18 columns contain repeated row blocks; examples include order date as a function of Order Id. The post says 336 papers and 108 Kaggle notebooks use the dataset, mostly for genuine prediction attempts. These claims come from the post and notebook and were not independently verified in the supplied material.

reddit · r/MachineLearning · fib\_nm · Nov 30, 10:37 · [Discussion](https://www.reddit.com/r/MachineLearning/comments/1y94zzp/a_popular_supply_chain_dataset_turned_out_to_be/)

**「Where the dataset came from」** The dataset was published on Mendeley Data in 2019 as &quot;DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS&quot; \(V5, doi 10.17632/8gx2fvg2k6.5\) by Constante, Silva and Pereira, with a description stating it contains supply-chain records from a company called DataCo Global and is intended for machine-learning and R analysis. A copy under the same name was posted to Kaggle, which is the version most notebooks load. The Reddit analysis challenges that stated provenance directly, arguing the records are largely taken from demonstration datasets rather than drawn from company operations.

**「Impact on dataset users」** Researchers and Kaggle users who trained models on DataCo should treat reported performance as suspect: the post identifies columns such as order date and actual shipping days as deterministic functions of IDs and other columns, so models can learn artifacts or leakage rather than supply-chain behavior. Anyone reusing the dataset should drop or recompute the 13 derived columns, inspect the 18 repeated row blocks, and validate results against the two demonstrational source datasets before relying on published findings.

<details><summary>References</summary>
<ul>
<li><a href="https://data.mendeley.com/datasets/8gx2fvg2k6/5">DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS</a></li>
<li><a href="https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis">DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS - Kaggle</a></li>
<li><a href="https://github.com/richardpavay/DataCo-Supply-Chain-Analysis">richardpavay/DataCo-Supply-Chain-Analysis - GitHub</a></li>

</ul>
</details>

**Tags**: `#dataset integrity`, `#synthetic data`, `#machine learning research`, `#research reproducibility`, `#supply chain dataset`

---

<a id="item-tech-news-8"></a>
### [Mistral releases 1.24B open-weight multimodal embedding model](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) ⭐️ 7.0/10

Mistral has published Mistral-Multimodal-Embed-1B \(codename Clipstral\) on Hugging Face, a 1.24B-parameter open-weight dual encoder that maps images, videos, and multilingual text into a shared 1,024-dimensional space for text-to-image, text-to-video, visual search, zero-shot classification, and dataset curation such as deduplication. The model card says the vision transformer handles native image sizes and aspect ratios with accuracy stable from 224 to 1036 px, while a lightweight 4-layer spatio-temporal encoder attends jointly to patch tokens across 16 frames per clip; the text tower uses a 131k-entry multilingual tokenizer and has no fixed context limit, and the card claims large image and video collections can be indexed on a single NVIDIA H100. The repository is described as self-contained, bundling weights, tokenizer, image processor, and custom inference code, but the supplied card excerpt provides no benchmark numbers or independent evaluation, so the performance and efficiency claims remain vendor assertions.

reddit · r/LocalLLaMA · pmttyji · Nov 30, 17:03 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1y9dfa1/mistralaimistralmultimodalembed1b_hugging_face/)

**「Background」** Multimodal embedding models like this one are dual encoders: separate vision and text towers map inputs into a single vector space, so retrieval becomes a nearest-neighbor lookup rather than a generation task. That design is what allows one 1,024-dimensional index to serve text-to-image, text-to-video, and reverse queries; Mistral&\#x27;s announcement further claims the strongest image and video retrieval among open-weight multimodal models with up to 4B parameters, a claim the supplied model-card excerpt does not back with benchmark numbers.

**「Deployment impact」** Teams building visual search or dataset-curation pipelines can consolidate image and video retrieval into a single 1,024-dimensional index rather than maintaining separate per-modality models, and because video adds only a 4-layer encoder on top of the per-frame vision transformer, the model card states that large image and video collections can be indexed on a single NVIDIA H100. The same card contrasts Clipstral with Qwen3-VL-Embedding and EmbeddingGemma 2, which it says rely on task-tuned instruction prefixes, so anyone migrating from those models should confirm whether their existing prompt-and-prefix scheme still applies — and note that the supplied excerpt gives no benchmark numbers, leaving comparative retrieval quality unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-multimodal-embed/">Mistral Multimodal Embed, aka Clipstral | Mistral</a></li>
<li><a href="https://huggingface.co/mistralai/mistral-multimodal-embed-1B">mistralai/mistral-multimodal-embed-1B · Hugging Face</a></li>
<li><a href="https://mistral.ai/news/mistral-multimodal-embed/">Mistral Multimodal Embed , aka Clipstral | Mistral</a></li>
<li><a href="https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B">mistralai/ Mistral - Multimodal - Embed -1B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#multimodal embeddings`, `#Mistral`, `#open-weight models`, `#video retrieval`, `#vision-language`

---

<a id="item-tech-news-9"></a>
### [IBM releases Granite Vision 5.0 4B for visual document understanding](https://huggingface.co/ibm-granite/granite-vision-5.0-4b) ⭐️ 7.0/10

IBM has released Granite Vision 5.0 4B, an open 4B vision-language model for visual document understanding, on Hugging Face. It extracts chart data as CSV, writes summaries, or generates Python code that recreates charts; converts complex tables into structured formats; captures fields from forms and invoices; and describes figures and diagrams, with chart extraction supporting 12 languages. It ships alongside Granite Docling v2, in 2B and 500M sizes for full-page conversion, and Granite Embedding Vision 748M for searching documents across text and images. IBM positions Granite Vision as a complement to Docling converters rather than a standalone page parser, and the supplied model page excerpt provides no benchmark results.

reddit · r/LocalLLaMA · jacek2023 · Nov 30, 14:58 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1y9a5lp/ibmgranitegranitevision504b_hugging_face/)

**「What Granite Vision is for」** Granite Vision 5.0 4B is positioned as a component in a document-processing pipeline rather than a general-purpose assistant: a converter such as Docling first parses a page&\#x27;s text, layout and reading order, and the vision-language model then reads the visual elements — charts, complex tables, form and invoice fields — that plain text extraction tends to lose. IBM ships it with Granite Docling v2 \(in 2B and 500M sizes\) for full-page conversion and Granite Embedding Vision for searching across text and images, so the three models are intended to be combined rather than used in isolation.

**「Integration and validation」** Teams with existing Docling pipelines can keep Docling for page parsing and add the 4B Granite Vision model specifically for charts, tables, forms, and figure descriptions, rather than replacing their converter. Because the supplied model card excerpt reports no benchmark scores, adopters should test chart-to-CSV and table extraction on their own documents before production use.

**Tags**: `#vision-language models`, `#document understanding`, `#IBM Granite`, `#open models`, `#Docling`

---

<a id="item-tech-news-10"></a>
### [ASML, TSMC reportedly plan larger EUV masks to double exposure throughput](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 7.0/10

ASML and TSMC are reportedly working to enlarge EUV photomasks from 6-inch squares to 6-inch by 12-inch rectangles, the first change to the mask size standard in more than 30 years. The format is intended for processes after 2nm, and a simple size-based estimate puts exposure throughput at up to twice the current level. The companies plan to set up a pilot line for large masks by 2031 and to make the new exposure equipment practical by 2033; this is an early-stage plan, not a shipped capability.

telegram · zaihuapd · Nov 30, 06:42

**「Background」** In EUV lithography, the photomask carries the circuit pattern that is projected onto the wafer, so the mask&\#x27;s physical size sets how much area can be exposed in one shot. The 6-inch square format has gone more than 30 years without a specification change, which is why ASML and TSMC are framing the proposed 6-inch by 12-inch format as a first-of-its-kind update rather than a refinement. The new size is aimed at processes after 2nm, with a pilot line targeted by 2031 and practical equipment by 2033.

**「Impact」** Chipmakers and mask suppliers would need new exposure and mask-handling infrastructure for the larger format, so the reported 2033 target means current post-2nm production planning cannot yet count on the throughput gain.

**Tags**: `#EUV lithography`, `#semiconductors`, `#ASML`, `#TSMC`, `#photomask`

---

<a id="item-tech-news-11"></a>
### [Anthropic bars new frontier models from next-gen R&amp;D for 14 days, delays pretraining](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Anthropic CEO Dario Amodei said in a blog post that each model the company trains that advances the frontier will be kept out of research on successor models for its first 14 days — described as a speed limit on AI &quot;recursive self-improvement,&quot; where a model&\#x27;s gains are fed back into building the next one. He also said pretraining of the next-generation model has slipped from November to January, a delay of at least six weeks, to strengthen safety safeguards, and that no safety incident prompted it; if progress is still unsatisfactory in January, the delay will be extended. The company has also postponed full internal deployment of one frontier model and recently paused public release of new frontier models. The account comes from a brief secondhand summary of the post, without technical detail on the safeguards or independent confirmation.

telegram · zaihuapd · Nov 30, 15:15

**「Background」** Anthropic&\#x27;s measures target recursive self-improvement — the scenario in which a model&\#x27;s improved capabilities are fed back into building its successor, potentially compressing the development cycle for each generation of frontier models. Amodei set out the policy in an essay titled &quot;We Must Pace the Frontier, Part 2&quot; published in November 2026, the sequel to an earlier piece in the same series on pacing frontier development.

**「Impact」** Teams inside Anthropic and outside customers waiting on its next frontier model should plan for open-ended timing rather than a fixed date: the public release pause and the internal deployment hold stand alongside Amodei&\#x27;s statement that the pretraining delay could run past January, so availability is contingent on the company judging its safeguards sufficient.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://finance.yahoo.com/technology/article/anthropic-delays-training-of-its-latest-model-for-6-weeks-as-part-of-safety-push-160751461.html">Anthropic delays training of its latest model for 6 weeks as part of...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#frontier models`, `#AI governance`, `#model training`

---

<a id="item-tech-news-12"></a>
### [Apple signs news deals to let Siri AI cite reporting](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 7.0/10

Apple said on November 30 that it has signed commercial agreements with the Associated Press, BBC, CNN, The Guardian, ABC Australia, South Korea&\#x27;s Chosun Ilbo and Canada&\#x27;s The Globe and Mail allowing Siri AI to use their past reporting and breaking news to answer current-events questions. Answers are to include links to the original articles. Apple also said it plans to add more partners, including regional news organizations, as Siri AI becomes available to more users; the announcement provided no rollout date, Siri version or technical details.

telegram · zaihuapd · Nov 30, 16:15

**「Why news licensing matters for an assistant」** AI assistants&\#x27; answers about current events depend on access to timely reporting, because material fixed in a model&\#x27;s pre-training data goes stale and cannot supply breaking-news coverage. Apple&\#x27;s agreements with AP, BBC, CNN, The Guardian, ABC, Chosun Ilbo and The Globe and Mail are intended to give Siri AI licensed reporting to draw on, with links back to the original articles. The source says Apple plans to add partners, including regional outlets, as Siri AI is opened to more users, but gives no timeline or terms.

**「Referral channel for signed publishers」** The agreements tie Siri AI&\#x27;s current-events answers to licensed partner reporting with links back to the original articles, giving the named outlets — AP, BBC, CNN, The Guardian, ABC Australia, Chosun Ilbo and The Globe and Mail — a referral channel from Apple&\#x27;s assistant. Apple said it will keep adding global and regional publishers as Siri AI expands beyond the devices that received it in September 2026, which gives outlets not yet covered a concrete reason to negotiate terms before that rollout widens.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Siri">Siri - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/">Apple partnerships expand access to news content in Siri AI ... - Apple</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Siri`, `#AI assistants`, `#news media`, `#content licensing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Imposes Export Licensing on Some Legged Robots](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

China’s Commerce Ministry said on Monday, Nov. 30, that exports of certain advanced legged robots and related components and software with military or dual-use applications will require a license.

telegram · zaihuapd · Nov 30, 15:45

**「Background」** China already runs a dual-use export licensing system: under rules tied to a 2022 Commerce Ministry announcement, items listed in the ministry&\#x27;s catalogue of dual-use items and technologies must obtain a licence before being shipped abroad, which is the mechanism the new legged-robot controls extend to that category.

**「Impact」** The licensing requirement directly affects Chinese robotics manufacturers and exporters, which must obtain government approval before selling those items overseas.

<details><summary>References</summary>
<ul>
<li><a href="https://bbs.fobshanghai.com/thread-9122033-1-1.html">bbs.fobshanghai.com/thread-9122033-1-1.html</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#robotics`, `#China trade policy`, `#dual-use technology`, `#national security`

---