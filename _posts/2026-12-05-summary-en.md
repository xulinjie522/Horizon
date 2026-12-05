---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 59 items, 12 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.0 tightens upgrade rules and ships new router](#item-tech-news-1) ⭐️ 8.0/10
2. [Report alleges US banks send weakly hashed SSNs to Reddit, X trackers](#item-tech-news-2) ⭐️ 8.0/10
3. [Hacker News Debate on Claim AI Rediscovered NSA-Known Elliptic-Curve Attack](#item-tech-news-3) ⭐️ 7.0/10
4. [An Operating System Without Threads, Built on the Actor Model](#item-tech-news-4) ⭐️ 7.0/10
5. [Noema Essay Applies &\#x27;Intellectual Debt&\#x27; to Generative AI](#item-tech-news-5) ⭐️ 7.0/10
6. [Blogger nearly recovers eMudhra ECDSA key with tiny scalar](#item-tech-news-6) ⭐️ 7.0/10
7. [Tarides Introduces Wax, a Human-Readable WebAssembly Syntax](#item-tech-news-7) ⭐️ 7.0/10
8. [Weavon claims 99.93% Pandoc compatibility in a 9.3 MB Rust binary](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis: Amazon Trainium3 Beats GB300 on Inference Cost per Dollar](#item-tech-news-9) ⭐️ 7.0/10
10. [Qwen team open-sources Qwen4-35B-A3B multimodal MoE model](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic opens Terraform provider beta for Claude agents, workspaces, members](#item-tech-news-11) ⭐️ 7.0/10
12. [Chrome to stop trusting ECDSA P-256 CA certificates in March 2027](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.0 tightens upgrade rules and ships new router](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 moves the open-source LLM serving stack onto its 1.x line with stricter upgrade behavior: unsupported settings that 0.5 warned about or ignored now stop startup or fail requests with a 4xx, deprecated flags and environment variables are removed, and admin routes require --admin-api-key. The release replaces the legacy sgl-model-gateway with sgl-router 0.1.0, available as sgl-router on PyPI and lmsysorg/sgl-router:v0.1.0 on Docker Hub, and adds an experimental Rust frontend server that is off by default and enabled with SGLANG\_RUST\_SERVER=1. The release notes also report serving gains, including up to 59% more throughput per GPU for DeepSeek-V4.1-Flash PD on GB300 and up to 49% faster first tokens with long shared prefixes; these are vendor-reported results, not independent measurements.

github · Fridge003 · Dec 4, 22:25

**「Background」** SGLang is an open-source LLM serving framework, and 1.0 closes out the 0.5 series: flags, choice values and environment variables deprecated during 0.5 are removed, and the release sets the compatibility rules for the 1.x line. Support for new models lands alongside those changes — Horizon&\#x27;s December 3 digest covered RecursiveSI&\#x27;s Flint 1.1, a 39.8B-parameter MoE coding-agent model, and SGLang 1.0 lists Flint among the 12 models it adds; Horizon&\#x27;s November 25 digest reported Baidu&\#x27;s ERNIE 5.5 Flash Preview, which Baidu said could be deployed with SGLang, and the release adds an ERNIE-5.5-Flash cookbook entry.

**「Impact」** Operators upgrading from 0.5 must review launch commands and credentials before rollout, because removed flags or environment variables stop startup and administrative routes require --admin-api-key rather than --api-key alone.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/Baidu_Inc/status/2125077484442190137">2026-11-25 — Baidu open-sources ERNIE 5.5 Flash Preview, 280B MoE under Apache 2.0</a></li>
<li><a href="https://huggingface.co/RecursiveSI/flint-v1.1">2026-12-03 — RecursiveSI releases Flint 1.1, a 40B MoE coding-agent model</a></li>

</ul>
</details>

**Tags**: `#SGLang`, `#LLM serving`, `#inference`, `#open source`, `#release`

---

<a id="item-tech-news-2"></a>
### [Report alleges US banks send weakly hashed SSNs to Reddit, X trackers](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) ⭐️ 8.0/10

A report published by Melurna alleges that several US banks send weakly hashed Social Security numbers to advertising platforms such as Reddit and X through online-form tracking, sometimes before a user presses Submit. It says the data is hashed but that unsalted hashes of SSNs are easily reversible because there are only about a billion possible numbers. The supplied material does not identify all the banks involved or confirm the exact hashing implementation; the claims come from the report and commenters, not an independent audit.

hackernews · DeepLogin · Dec 4, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50759957)

**「Why hashed SSNs are exposed」** Tracking scripts embedded in online forms can fire as a user types, allowing data to leave the browser before an application is submitted; Melurna&\#x27;s researchers reported eight US banks and credit unions transmitting hashed personal data to Reddit or X through such trackers. Hashing does not anonymize Social Security numbers when the hash is unsalted, because the pool of possible SSNs is small enough to enumerate and match against captured values.

**「Impact」** For bank customers, the alleged pre-submit collection means typing an SSN into an online form—rather than completing and submitting it—could be enough for a reversible identifier to reach ad-tech systems; the practical mitigation is for banks to keep SSNs out of tracking payloads or use properly salted hashing.

**「Community discussion」** Commenters focused on reversibility: one said generating SHA-256 hashes for all roughly one billion possible SSNs takes about two minutes on a modern CPU, making the ad-tech headers trivial to convert back to real SSNs. Others questioned why banks would share the data at all, asked whether X or Reddit pay for it, and pressed the report to name the banks; one commenter pointed to CIT Bank and Northwest Bank as apparent offenders.

<details><summary>References</summary>
<ul>
<li><a href="https://www.yahoo.com/news/us/articles/researchers-u-banks-sent-social-154032453.html?fr=sycsrp_catchall">Researchers Say U.S. Banks Sent Social Security Numbers to ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/you-havent-even-submitted-your-bank-application-but-reddit-and-x-could-already-have-your-personal-data/">You haven&#x27;t even submitted your bank application, but Reddit ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#adtech`, `#banking`, `#web-tracking`

---

<a id="item-tech-news-3"></a>
### [Hacker News Debate on Claim AI Rediscovered NSA-Known Elliptic-Curve Attack](https://an.dywa.ng/ecc.html) ⭐️ 7.0/10

A Hacker News discussion is examining an unconfirmed claim that an AI system rediscovered an elliptic-curve cryptanalytic attack the NSA may have known about since 2015. The supplied material does not identify the attack, the affected curves, or any independent reproduction, so the claim remains speculative. Some commenters find the idea plausible, citing elliptic-curve expert Alfred Menezes&\#x27;s suggestion that a \(2^N\)^\(1/3\) attack could break 256-bit curves while leaving 384-bit curves safe.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**「Earlier ECC controversy」** The question of whether the NSA knew of a practical weakness in elliptic-curve cryptography predates the current discussion: Neal Koblitz and Alfred Menezes examined the controversy in their 2015 paper “A Riddle Wrapped in an Enigma,” and no practical backdoor was ever demonstrated \(tool-1-2\). In October 2026, Anthropic said an internal Claude research model had traced the origins of five NSA-supplied elliptic-curve seeds in under 30 minutes, a question it described as having remained open for roughly 25 years \(tool-1-3\).

**「Migration is conditional on validation」** Teams using NIST P-256 face a conditional but concrete decision: if the attack described in the discussion is independently confirmed and scales as \(2^N\)^\(1/3\), P-256 would be within reach of well-resourced countries while 384-bit curves would remain safer, so migration planning would need to start. Until a reproduction exists, the responsible action is to keep current parameters and watch for validation rather than change deployments on the basis of an unconfirmed post.

**「Community Discussion」** Commenters debate whether the claim reflects a genuine NSA capability or merely conservative security margins, with one thread citing Alfred Menezes&\#x27;s \(2^N\)^\(1/3\) hypothesis—and earlier work by Bernstein and Lange—as a plausible reason 256-bit curves might be at risk while 384-bit curves remain safe, and another commenter doubting that inference because agencies simply set &quot;top secret&quot; requirements one step above public recommendations. A separate subthread challenges the post&\#x27;s assertion that an LLM can reproduce all known mathematics, asking whether such results would depend on public literature or Lean self-play.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptonews.net/news/security/33606157/">Claude AI Cracks the NSA&#x27;s 25-Year Cryptography Seed Mystery</a></li>
<li><a href="https://cybersecuritynews.com/claude-ai-cryptography-mystery/">Claude AI Solves 25-Year NSA Cryptography Mystery in Just 30 ...</a></li>
<li><a href="https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken">Is NIST P-256 Broken? Security Risks and What Comes Next ...</a></li>
<li><a href="https://csrc.nist.gov/csrc/media/events/workshop-on-elliptic-curve-cryptography-standards/documents/papers/session6-adalier-mehmet.pdf">Efficient and Secure ECC Implementation of Curve P-256</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#elliptic curve cryptography`, `#AI security`, `#cryptanalysis`, `#NSA`

---

<a id="item-tech-news-4"></a>
### [An Operating System Without Threads, Built on the Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) ⭐️ 7.0/10

A technical blog post describes an operating system design that removes threads and uses the actor model for concurrency, with Hacker News readers discussing the tradeoffs. The supplied material does not include implementation measurements, release details, or availability information, so the post&\#x27;s claims are not independently verified here.

hackernews · ingve · Dec 4, 09:34 · [Discussion](https://news.ycombinator.com/item?id=50758542)

**「Background」** DbgOS is Tim Misiak&\#x27;s from-scratch operating system written in Rust to test unconventional design ideas, and an earlier post introduced the project before this concurrency-focused installment. The actor model it now uses originated in a 1973 paper by Carl Hewitt and coauthors and replaces shared state with independent actors that communicate by message passing.

**「Community Discussion」** Commenters debated the non-blocking claim: torginus argued that actor systems often add RPC-style request/response and therefore inherit different blocking tradeoffs, while tancop proposed linear-type ownership transfer to avoid copying while preserving single-writer isolation; zoom6628 traced queue-based COBOL transaction processing to earlier actor-like designs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.timdbg.com/posts/dbgos-actor-model/">An OS with no threads - The Actor Model // TimDbg</a></li>
<li><a href="https://news.lavx.hu/article/dbgos-ditches-threads-for-actors-and-gains-hot-swappable-modules">DbgOS ditches threads for actors and gains hot-swappable ...</a></li>

</ul>
</details>

**Tags**: `#actor model`, `#operating systems`, `#concurrency`, `#systems design`, `#software architecture`

---

<a id="item-tech-news-5"></a>
### [Noema Essay Applies &\#x27;Intellectual Debt&\#x27; to Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema Magazine essay argues that reliance on generative AI creates &\#x27;intellectual debt&\#x27;—a cognitive analogue to technical debt—according to the supplied analysis, which characterizes it as opinion and analysis rather than a new technical result. The essay connects AI-assisted work to cognitive offloading and the long-term cost of accepting outputs without retaining the understanding needed to maintain or justify them. It drew substantial Hacker News discussion about whether that debt must be repaid by humans or could be handled by AI agents, and about reported skill and taste erosion from heavy LLM use.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Context」** The essay’s central term builds on “technical debt,” Ward Cunningham’s metaphor for shortcuts that impose future maintenance costs; Jonathan Zittrain extended the idea to “intellectual debt,” meaning reliance on systems whose outputs users cannot explain or reconstruct. James O’Sullivan’s December 2026 Noema essay applies that frame to generative AI, connecting it to MIT EEG research on “cognitive debt” and METR findings of coding slowdowns among experienced developers using AI tools.

**「Impact」** For software engineers and AI practitioners, the essay&\#x27;s framing turns AI-assisted productivity into a maintenance question: teams that offload understanding to models may later need to reconstruct the human knowledge required to maintain or evolve the system.

**「Community Discussion」** Commenter randcraw argued that the debt might not need to be repaid by humans at all if AI agents coordinate future maintenance and evolution, challenging the essay&\#x27;s human-centered framing. caidan and pton\_xd reported a different concern from experience: once they began relying on AI for coding, they found it difficult to stop, and pton\_xd said their design &\#x27;taste&\#x27; was deteriorating.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#intellectual debt`, `#AI philosophy`, `#cognitive offloading`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [Blogger nearly recovers eMudhra ECDSA key with tiny scalar](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 7.0/10

A blog post recounts an attempt to recover an eMudhra ECDSA private key whose scalar appears to be the extremely small value d=4. The author describes a near-recovery and treats the case as evidence of a cryptographic implementation failure rather than a confirmed compromise. The supplied material does not include a fix, an affected-certificate list, or independent verification.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**「Background」** The post follows the October 2026 disclosure that eMudhra, an Indian certificate authority, had issued intermediate TLS certificates with ECDSA private keys so weak that one was the scalar 4 and others fit in a single byte. The Register reported that the compromised keys made more than 60 million issued certificates untrustworthy and forced a cleanup, and Ars Technica reported that eMudhra later left the TLS business.

**「Impact」** If the key is confirmed to use d=4, its public key would expose the private scalar to trivial enumeration, so any certificate or signature relying on that key should be treated as untrustworthy until eMudhra addresses it. The immediate concern for relying parties is identifying which certificates chain to the affected key.

**「Community discussion」** Commenters asked whether it would be practical to crawl all HTTPS hosts and spend a few seconds brute-forcing each key, and one proposed having browsers distribute that work through a registry of already-tried keys. Another commenter asked whether the tiny scalar was a mistake or offered a speed benefit.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312">Indian certification authority eMudhra’s private keys ...</a></li>
<li><a href="https://news.lavx.hu/article/badkeys-almost-caught-the-emudhra-d-4-private-key">badkeys almost caught the eMudhra d=4 private key | LavX News</a></li>
<li><a href="https://arstechnica.com/security/2026/10/disgraced-emudhra-drops-out-of-tls-business-following-certificate-debacle/">Disgraced eMudhra drops out of TLS business after using cert ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#ECDSA`, `#vulnerability disclosure`, `#certificate authorities`

---

<a id="item-tech-news-7"></a>
### [Tarides Introduces Wax, a Human-Readable WebAssembly Syntax](https://tarides.com/blog/2026-11-26-wax/) ⭐️ 7.0/10

Tarides has introduced Wax, a more human-readable syntax for WebAssembly, in a blog post. Wax is presented as an alternative to WebAssembly&\#x27;s existing text format, with the post calling reverse translation—going from WAT back to a high-level language—the most interesting engineering direction. The supplied material does not include a release version, installation instructions, or compatibility details, so Wax&\#x27;s implementation status and toolchain support remain unclear.

hackernews · theanonymousone · Dec 4, 15:12 · [Discussion](https://news.ycombinator.com/item?id=50761885)

**「Existing WAT syntax」** WebAssembly already has a text format, WAT, which represents modules with S-expression syntax and mostly flat lists of instructions rather than the tree structure of a high-level language. Wax is introduced as a more human-readable alternative syntax for WebAssembly, so the comparison point is that existing textual layer rather than WebAssembly&\#x27;s binary format.

**「Community discussion」** Commenters questioned how much Wax adds over existing high-level languages that compile to Wasm; one described it as essentially Rust with a Wasm target, while another compared its readability goal to GCC&\#x27;s GIMPLE IR. A recurring potential use was reverse translation from WAT to a high-level language, with one commenter also asking whether Wax could transpile back to Zig.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Understanding_the_text_format">Understanding WebAssembly text format - WebAssembly | MDN</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#programming languages`, `#compiler tooling`, `#syntax design`

---

<a id="item-tech-news-8"></a>
### [Weavon claims 99.93% Pandoc compatibility in a 9.3 MB Rust binary](https://github.com/weavon/weavon) ⭐️ 7.0/10

Weavon is a new safe-Rust reimplementation presented as a drop-in replacement for Pandoc 3.13; its author reports a 9.3 MB stripped macOS ARM64 binary with no runtime dependencies beyond libSystem, versus Pandoc&\#x27;s 195 MB. The project claims support for all 52 Pandoc 3.13 input formats and 77 output formats, including Lua 5.4.8, LPeg, citeproc, and 194 syntax-highlighting languages, and says it matches 65,891 of 65,937 baseline units \(99.93%\), with the other 46 intentionally different. On 1 MB Apple Silicon benchmarks, the author reports 15.3x to 49.7x faster runs and 5.6x to 19.2x lower peak memory. Version 0.2.0 adds an embedded pure-Rust PDF engine with Unicode font subsetting, TeX math, SVG rendering, and PDF/A and PDF/UA tags, plus DOCX/PPTX round-trips, WASM filters, LSP/MCP servers, live preview, and Python/Node bindings; these figures and compatibility claims are self-reported, not independently verified.

hackernews · deyvium · Dec 4, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50762625)

**「Background」** Pandoc is a Haskell library and command-line tool for converting between markup formats, and its usual PDF workflow depends on an external typesetting installation such as TeX Live rather than a self-contained renderer. Weavon therefore has to reproduce Pandoc&\#x27;s command-line and library conversion behavior while replacing that external PDF path with an embedded engine.

**「Impact」** If the compatibility and performance claims hold, teams running document-conversion pipelines on Apple Silicon could cut conversion time and memory substantially and generate PDFs without installing TeX Live; because the 99.93% match is author-reported and the 46 differing cases are intentional, users should test representative documents against Pandoc output before swapping it into production.

**「Community Discussion」** Commenters raised licensing and sustainability concerns: one called a clean-room rewrite of GPL-licensed Pandoc &quot;ethically borderline&quot; and tied it to the difficulty of enforcing software licenses in the LLM era, while another said they would rather keep using Pandoc to support its maintainer and its Haskell codebase. A separate commenter asked how Weavon&\#x27;s PDF approach compares with Typst, describing Typst as a faster, easier-syntax alternative to LaTeX.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jgm/pandoc">GitHub - jgm/ pandoc : Universal markup converter · GitHub</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Pandoc`, `#document conversion`, `#PDF generation`, `#open source`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis: Amazon Trainium3 Beats GB300 on Inference Cost per Dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 now appears on its InferenceX benchmark and shows better inference performance per dollar than Nvidia&\#x27;s GB300, with the firm&\#x27;s micro-benchmark results credited to an Annapurna microarchitecture designed from the ground up for machine learning. The analysis, published around AWS re:Invent 2026, also describes Trainium3SR, an SRAM-based low-latency decode chip that puts Amazon alongside Cerebras and Groq in fast inference, and previews Trainium4 and Graviton5. Amazon CEO Andy Jassy said on the company&\#x27;s Q3 2026 earnings call that Trainium3 will be sold externally starting next year, moving the chip beyond AWS-only rental. The detailed benchmark numbers and the Trainium4 and Graviton5 analysis sit behind a paywall, so the performance-per-dollar comparison has not been independently verified from the supplied material.

rss · Semianalysis · Dec 4, 04:01

**「Context」** Annapurna is Amazon&\#x27;s in-house silicon group behind the Trainium AI accelerators and Graviton CPUs, and its chips have until now been reachable only by renting them through AWS. In December 2025 Amazon placed Annapurna under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than the AWS CEO and carries its own P&amp;L — the structural precondition for selling Trainium on a merchant basis.

**「Why it matters」** If Amazon follows through on Jassy&\#x27;s stated plan, large inference operators would for the first time be able to buy Trainium3 systems instead of only renting AWS capacity, giving them a direct price comparison against Nvidia GB300 deployments — but they would take on integration and software-stack work that AWS currently absorbs, which is why the compiler and framework layer matters as much as the chip.

**Tags**: `#Amazon`, `#Trainium3`, `#AI hardware`, `#custom silicon`, `#semiconductor analysis`

---

<a id="item-tech-news-10"></a>
### [Qwen team open-sources Qwen4-35B-A3B multimodal MoE model](https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug) ⭐️ 7.0/10

The Qwen team has open-sourced Qwen4-35B-A3B, a native multimodal mixture-of-experts model, with weights available on ModelScope and Hugging Face under Apache 2.0 for download, deployment, and commercial use, according to a brief relay of the December 4 announcement. The model is described as having 35B total parameters with 3B active per inference and a 1M-token context window. The team also claims a quantized version can run on a single GPU. The relay includes no benchmark results or independent verification, so the performance and efficiency claims remain unconfirmed.

telegram · zaihuapd · Dec 4, 02:50

**「Why the active-parameter count matters」** A mixture-of-experts model keeps a large total parameter count but routes each token through only a small subset of experts, so a 35B-parameter model can report about 3B active parameters per inference. That separation between stored capacity and per-token compute is what makes the claimed quantized single-GPU deployment plausible, though the relayed item provides no independent measurements.

**「Deployment implications」** Because the weights are Apache 2.0, developers can self-host and ship Qwen4-35B-A3B commercially without a license agreement, and the reported quantized build fits on a single GPU; press coverage that it runs on standard laptops is a claim not yet backed by published benchmarks. Sizing is the practical catch: MoE sparsity cuts compute per token, not the memory needed to hold the full weights, and one write-up lists 57B total parameters against the 35B implied by the release name, so teams should confirm the actual footprint before planning deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.orcarouter.ai/blog/qwen4-35b-a3b-open-weights-release">Qwen 4 - 35 B - A 3 B Release: Apache 2 . 0 and a 1 M -Token Window</a></li>
<li><a href="https://www.techmeme.com/261204/p20">Techmeme: Alibaba launches Qwen 4 - 35 B - A 3 B , an open ...</a></li>

</ul>
</details>

**Tags**: `#open-source AI`, `#multimodal models`, `#Qwen`, `#mixture-of-experts`, `#model release`

---

<a id="item-tech-news-11"></a>
### [Anthropic opens Terraform provider beta for Claude agents, workspaces, members](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has released a public beta of its Terraform provider, letting developers create and manage Claude agents, workspaces, and members from configuration code. The provider is configured as \`anthropics/anthropic\`, and configurations can be versioned alongside other infrastructure with changes reviewed before they take effect. In Anthropic’s demo, a single command created a workspace, member, and agent.

telegram · zaihuapd · Dec 4, 04:35

**「Background」** Terraform is an infrastructure-as-code tool in which teams declare resources in configuration files and apply them through a plan-and-apply workflow; providers are the plugins that map those declarations onto a specific platform&\#x27;s API. Anthropic publishes its own provider as anthropics/anthropic, and its documented scope covers organization-level resources such as workspaces and service accounts alongside Claude Managed Agents resources including agents, environments, and vaults.

**「Impact」** Platform and DevOps teams can bring Claude agent, workspace, and member management into the version-control and pre-apply review workflows they use for other infrastructure, rather than handling those resources separately. Teams adopting the beta need to set \`anthropics/anthropic\` as the provider in their Terraform configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://registry.terraform.io/providers/anthropics/anthropic/latest/docs">Docs overview | anthropics/anthropic | Terraform | Terraform ...</a></li>
<li><a href="https://github.com/anthropics/terraform-provider-anthropic">GitHub - anthropics/terraform-provider-anthropic</a></li>

</ul>
</details>

**Tags**: `#Terraform`, `#infrastructure-as-code`, `#Anthropic`, `#Claude agents`, `#DevOps`

---

<a id="item-tech-news-12"></a>
### [Chrome to stop trusting ECDSA P-256 CA certificates in March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 7.0/10

Chrome&\#x27;s security team said on December 3 that from March 15, 2027, it will stop trusting certificate authorities that use ECDSA P-256 keys, so sites whose certificate chains include such a CA must obtain new certificates or face a full-screen warning page. The change, reported in a short Telegram summary without independent confirmation, is an announced plan rather than a shipped capability. Separately, Mozilla said the same day that Firefox will adjust its key-share configuration, preferring P-384 over P-256 when a hybrid post-quantum scheme is unavailable, citing NSA advice to migrate to post-quantum cryptography immediately.

telegram · zaihuapd · Dec 4, 06:27

**「Background」** Browsers enforce their own root CA trust stores, so a decision to stop trusting a particular CA key algorithm affects every certificate chain anchored in such a CA, not just an individual leaf certificate. Horizon&\#x27;s 3 December digest reported an NSA quantum-resistant cryptography advisory with migration timelines for TLS, SSH and root certificates; Mozilla&\#x27;s same-day Firefox key-share change cites that advisory, while Chrome&\#x27;s P-256 CA distrust is a separate browser trust-store deadline.

**「Impact」** Site operators whose TLS certificate chains include ECDSA P-256 CA keys will need to replace those certificates before March 15, 2027; otherwise Chrome will show a full-page security warning. Operators should check their certificate chains for affected CA keys and plan reissuance before the deadline.

<details><summary>References</summary>
<ul>
<li><a href="https://words.filippo.io/nsa-advisory/">2026-12-03 — NSA quantum-resistant crypto advisory: migration timelines for TLS and SSH</a></li>
<li><a href="https://cybersecuritynews.com/chrome-stop-trusting-https-certificates-in-2027/">Google Chrome to Issue Security Warnings for Websites Using ...</a></li>
<li><a href="https://windowsforum.com/news/chrome-plans-to-distrust-p-256-ca-keys-in-march-2027-check-your-tls-certificate-chain.455299/">Chrome Plans to Distrust P-256 CA Keys in March 2027: Check ...</a></li>

</ul>
</details>

**Tags**: `#Chrome`, `#TLS/PKI`, `#certificate trust`, `#post-quantum cryptography`, `#Firefox`

---