---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 41 items, 7 important content pieces were selected

---

**Technology News**
1. [Tencent HyMath reports open-source Hy4 solved 65 of 140 open mathematical problems](#item-tech-news-1) ⭐️ 8.0/10
2. [Agent memory essay argues for general, information-preserving designs](#item-tech-news-2) ⭐️ 7.0/10
3. [Intel reportedly confirms Hyper-Threading flaw in Alder, Raptor, Meteor Lake CPUs](#item-tech-news-3) ⭐️ 7.0/10
4. [Qwen4-35B-A3B: BF16, FP8, Strata and GGUF benchmarked](#item-tech-news-4) ⭐️ 7.0/10
5. [WhiteMatter lets every Transformer layer mix KV across depths](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic, OpenAI Cite Encryption Weaknesses, Target 2027 PQC Migration](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz and Labor Reach Preliminary Deal to Keep All German Plants](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tencent HyMath reports open-source Hy4 solved 65 of 140 open mathematical problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

For mathematicians and developers assessing open models for formal proof, Tencent&\#x27;s HyMath team reports that its open-source Hy4 model \(800B total, 50B active parameters\) solved 52 of 140 benchmarked open mathematical problems. Pairing Hy4 with the HyProver multi-agent system raised the total to 65, with the extra 13 coming from the Hy4-plus-HyProver configuration; the work uses Lean-based formal verification. These are reported results from a single source, not independently verified, and they cover a fixed 140-problem benchmark rather than open-ended mathematical research.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** The claim depends on Lean, the interactive proof assistant whose kernel mechanically checks every step of a proof: in this setup the model proposes candidate proofs and Lean accepts or rejects them, so a problem counts as solved only when a machine-checkable proof exists. Tencent&\#x27;s Hy4 family was already partly open: Horizon&\#x27;s November 26 digest reported that the company released GGUF-quantized weights for Hy4 flash, a 224B-parameter variant, through its AngelSlim compression toolkit, positioning the family for local deployment ahead of the 800B-total Hy4 and HyProver results described here.

**「Impact」** The result gives researchers a concrete baseline for open-model formal math: 52 solves from Hy4 alone and 65 with HyProver under Lean verification. Any comparison should use the same 140-problem benchmark and Lean harness, because the 13-problem difference comes from adding the multi-agent system rather than from the standalone model.

**「Community discussion」** Commenters debated whether the result reflects model capability or Lean&\#x27;s trial-and-error feedback loop, with one arguing that Lean is &quot;the big star&quot; and another emphasizing Hy4&\#x27;s comparatively small 50B active size and a score of 35 on the Artificial Analysis Intelligence index. One commenter also reported a separate Lean formalization benchmark in which Hy4-Flash scored 32% on a 74-question subset, far behind Astra 6.2 at 74%, while another clarified that the 65 total is 52 solves by Hy4 alone plus 13 with HyProver.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — Tencent open-sources Hy4 flash GGUF weights, runs on 64 GB Mac mini</a></li>

</ul>
</details>

---

<a id="item-tech-news-2"></a>
### [Agent memory essay argues for general, information-preserving designs](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

An essay on Hatchery Build argues that AI agent memory systems should favor general, information-preserving approaches over hand-engineered memory pipelines, applying the “bitter lesson” to agent design. It frames memory as information that reduces future uncertainty by updating a model’s frozen representation of the world with experience, including the user and their preferences. The item presents an argument rather than a product announcement, and it has drawn practitioner debate over raw logs versus processed event representations.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「What the bitter lesson is」** The &quot;bitter lesson&quot; is Richard Sutton&\#x27;s argument that general methods which keep improving as computation scales tend to outperform approaches built on domain-specific, hand-engineered knowledge \(tool-1-1\). That argument has recently been carried from model architectures to agent scaffolding: a paper titled &quot;Freehand: The Bitter Lesson Comes to Agent Harnesses&quot; contends that preset harness decisions, which propped up weaker models, can override better choices frontier models make from the evidence a task reveals \(tool-1-2, tool-1-3\). The essay under discussion applies the same reasoning to how agents store, compress, and retrieve memory.

**「Impact」** For developers building agent memory, the essay’s framing implies testing raw or minimally processed event logs against classified, ontology-based memory before committing to the heavier pipeline; the supplied item does not include a benchmark or production comparison to settle that choice.

**「Community Discussion」** Several commenters focused on information preservation: vintermann generalized the argument to “don’t throw away information until you absolutely have to,” citing OCR and PCA preprocessing examples, while peterbell\_nyc reported that naive memory systems misfire because statements lack temporality and scope and argued for claim-classification and human-review pipelines. nfw2 pushed back on overgeneralizing the essay’s claim, offering a thought experiment in which processed event summaries \(“dreaming”\) could outperform raw logs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Richard_S._Sutton">Richard S. Sutton - Wikipedia</a></li>
<li><a href="https://arxiv.org/pdf/2612.02442">Freehand: The Bitter Lesson Comes to Agent Harnesses</a></li>
<li><a href="https://news.ycombinator.com/item?id=50727922">The bitter lesson ate your AI factory | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#agent memory`, `#LLMs`, `#information theory`, `#machine learning`

---

<a id="item-tech-news-3"></a>
### [Intel reportedly confirms Hyper-Threading flaw in Alder, Raptor, Meteor Lake CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) ⭐️ 7.0/10

Intel has reportedly confirmed a Hyper-Threading flaw affecting Alder Lake, Raptor Lake, and Meteor Lake CPUs, according to the supplied aggregator headline; the item does not include the article body or Intel&\#x27;s errata text, so the severity, affected SKUs, mitigation, and whether the issue is truly “unfixable” remain unverified. A quoted description in the Hacker News thread says that with Hyper-Threading enabled, one logical thread may experience delayed instruction execution when the sibling thread on the same core executes long-latency instructions under certain microarchitectural conditions. Commenters linked Intel errata pages and the original TechPowerUp article, but those links were not fetched or independently checked here.

hackernews · lucamark · Dec 6, 07:53 · [Discussion](https://news.ycombinator.com/item?id=50781892)

**「Background」** Hyper-Threading is Intel&\#x27;s simultaneous multithreading technology, which exposes each physical core as two logical threads that share the core&\#x27;s execution resources. Intel&\#x27;s November 2026 specification updates documented an erratum in which, with Hyper-Threading enabled, one logical thread can experience delayed instruction execution when the other thread on the same core runs long-latency instructions under certain microarchitectural conditions; the affected generations include Alder Lake, Raptor Lake, and Meteor Lake, and Intel reportedly has no fix planned. Coverage of the erratum says its real-world performance impact remains unclear.

**「Impact」** Systems with affected 12th-, 13th-, or 14th-generation Core or some Core Ultra 200U CPUs can see one logical thread’s instructions delayed when the sibling thread on the same core runs long-latency instructions under certain microarchitectural conditions. With no planned fix documented, operators of latency-sensitive workloads should benchmark with Hyper-Threading enabled and consider disabling it where tail latency matters.

**「Community discussion」** Commenters questioned whether the reported behavior is a true hardware bug or a scheduler mismatch, with one arguing that Hyper-Threading is meant to use only idle core resources and asking why mismatched tasks would be co-scheduled. Others contrasted Intel&\#x27;s reported confirmation with its past candor messaging around the FDIV bug and linked errata pages, the original TechPowerUp article, and prior work on long instruction runtimes.

<details><summary>References</summary>
<ul>
<li><a href="https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m">Intel Confirms Unfixable Hyper - Threading Flaw in Alder , Raptor</a></li>
<li><a href="https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html">Intel finds Hyper - Threading bug affecting multiple Core CPU ...</a></li>
<li><a href="https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned">Intel Confirms Hyper - Threading Flaw Across Multiple CPU ...</a></li>
<li><a href="https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned">Intel Confirms Hyper - Threading Flaw Across Multiple... | TechPowerUp</a></li>
<li><a href="https://wccftech.com/intel-discovers-hyper-threading-bug-that-affected-multiple-cpu-generations/">Intel Lists A Hyper - Threading Bug Hitting 12th, 13th, 14th Gen And...</a></li>
<li><a href="https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m">Intel Confirms Unfixable Hyper - Threading Flaw in Alder, Raptor</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#CPU`, `#hyper-threading`, `#hardware reliability`, `#errata`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B: BF16, FP8, Strata and GGUF benchmarked](https://v.redd.it/41esnpt9iy5i1) ⭐️ 7.0/10

A Reddit user benchmarked four Qwen4-35B-A3B builds—BF16 and FP8 under vLLM, Strata 0.2.27 Balanced, and Unsloth&\#x27;s UD-IQ4\_XS GGUF under llama.cpp—on one Ryzen 9 9950X / RTX PRO 6000 96 GB machine, one request at a time. Across 900 BFCL tool-use cases and needle-retrieval tests, the formats stayed close: 65.2–67.0% tool-use accuracy and 129–133 of 135 needles found. The larger differences were in memory and long-context speed: Strata peaked at 26.2 GiB and fit 512K context, but its first token at 519K took 312 s and decode at 245K fell to 173 tok/s, while FP8 used about 88 GiB and returned a first token at 245K in 10.7 s at 256 tok/s. The post is self-reported and its results table is partially truncated.

reddit · r/LocalLLaMA · FantasticNature7590 · Dec 6, 16:09 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yedmpg/which_qwen435ba3b_should_you_run_i_tested_bf16/)

**「Background」** Qwen4-35B-A3B is Qwen&\#x27;s open-source native multimodal mixture-of-experts model, released with weights on ModelScope and Hugging Face under Apache 2.0; Horizon&\#x27;s December 5 digest relayed that it has 35B total parameters with 3B active per inference and a 1M-token context window, and that the team claimed a quantized version could run on a single GPU. The formats compared in this post arrived alongside that base release: Strata&\#x27;s 0.2.27 notes state that the preceding 0.2.26 release first brought Qwen4-35B-A3B into the engine and that 0.2.27 mainly polished those rough edges, while the benchmark&\#x27;s Strata build is separately published on Hugging Face under the MIT license.

**「Impact」** For a 96 GB GPU, FP8 under vLLM looks like the long-context speed choice: 10.7 s to first token at 245K and 256 tok/s decode, versus 38.2 s and 137 tok/s for the 32 GB GGUF, though both BF16 and FP8 used roughly 88 GiB of VRAM. Strata is the fit-for-smaller-memory option at 26.2 GiB peak, but its 312 s first token at 519K and 173 tok/s decode at 245K mean users should test their own context lengths rather than assume the smaller format is interchangeable.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug">2026-12-05 — Qwen team open-sources Qwen4-35B-A3B multimodal MoE model</a></li>
<li><a href="https://www.linuxcompatible.org/story/strata-0227-release-notes-new-fixes-hardware-support-and-qwen4-upgrades/">Strata 0.2.27 Release Notes: New Fixes, Hardware Support and ...</a></li>
<li><a href="https://www.stratat.com/en/releases/v0.2.27">Strata 0.2.27 · Strata</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#quantization`, `#benchmarking`, `#vLLM`, `#llama.cpp`

---

<a id="item-tech-news-5"></a>
### [WhiteMatter lets every Transformer layer mix KV across depths](https://i.redd.it/gwiyct6cbx5i1.png) ⭐️ 7.0/10

WhiteMatter, described in an author-posted Reddit summary and arXiv paper, changes Transformer attention so each layer&\#x27;s keys and values are a learned mix of hidden states from all depths, rather than reading only its own layer&\#x27;s KV cache. The author reports that it matches a standard Transformer with 50% more layers, with 4–8% lower perplexity at equal depth, and still beats matched baselines with half or less KV cache. The trade-off is that a token&\#x27;s shallow layers depend on the deep layers of earlier tokens, preventing fully parallel training and prefill; the proposed cyclic iteration reaches token-by-token quality in 4 parallel passes versus 53 for the Jacobi method, but remains slower than vanilla prefill. Decoding is claimed to match standard Transformer speed and may be faster because of reduced GPU memory use; the supplied material provides no independent validation.

reddit · r/LocalLLaMA · Cy74 · Dec 6, 11:22 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1ye7vwv/let_every_transformer_layer_reach_states_at_all/)

**「Background」** Standard Transformer attention is depth-local: each layer attends using the keys and values produced at its own depth, so information from other depths has to move through the residual stream. WhiteMatter&\#x27;s arXiv preprint \(2608.18486v1, 19 Aug 2026\) targets that setup by learning keys and values as mixes of hidden states from all layers.

**「Impact」** Developers evaluating WhiteMatter would need to benchmark prefill throughput separately from decoding: the reduced KV cache and same-or-faster decoding can lower inference memory pressure, but cyclic prefill still takes four parallel passes and remains slower than vanilla prefill, which the author says is the next target.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2608.18486">WhiteMatter : All - to - All Cross - Layer Connections via KV Mixing</a></li>

</ul>
</details>

**Tags**: `#transformer architectures`, `#KV cache`, `#cross-layer attention`, `#LLM efficiency`, `#machine learning research`

---

<a id="item-tech-news-6"></a>
### [Anthropic, OpenAI Cite Encryption Weaknesses, Target 2027 PQC Migration](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 7.0/10

Anthropic and OpenAI said in a Dec. 5 joint statement that their researchers independently found mathematical weaknesses in some encryption used to protect the internet while testing unreleased models. They said the weaknesses are pre-existing, do not affect NIST post-quantum standards, and pose no imminent threat to the public; the companies reported them to the U.S. government but published no technical details, discovery methods, or timetable. The labs set a target of migrating their own systems to post-quantum cryptography in the first half of 2027, with critical systems completed earlier—an announced plan, not a completed migration or an independently verified finding.

telegram · zaihuapd · Dec 6, 01:12

**「Why the migration matters」** Post-quantum cryptography is the shift from current public-key algorithms to schemes designed to resist attacks by quantum computers; NIST&\#x27;s standards are the reference point for that transition, but replacing deployed internet cryptography is a multiyear engineering effort. The joint statement says the newly found weaknesses are pre-existing and do not affect those NIST standards, while the companies are accelerating their own system migrations.

**「Impact」** For outside organizations, the immediate consequence is limited because the labs say NIST post-quantum standards are unaffected and there is no imminent public threat; their 2027 target applies to their own systems, not a general deadline for customers or the public. Because no technical details were released, external teams cannot yet assess whether their own encryption shares the reported weaknesses or adjust interoperability plans around them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/anthropic-openai-to-finish-post-quantum-migration-by-june-2027">Anthropic , OpenAI Set June 2027 Target for Post - Quantum ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/">Anthropic , OpenAI confirm flaws in cryptography securing the internet</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#AI security`, `#cryptography`, `#Anthropic`, `#OpenAI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz and Labor Reach Preliminary Deal to Keep All German Plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German factories and invest more than €7 billion \(about $7.6 billion\), according to a joint statement. Employees would give up the 35-hour week and work 2.5 additional unpaid hours per week.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The deal follows a standoff in which Mercedes had considered closing two German plants and, in November 2026, froze new domestic investment after warning that its German manufacturing was losing competitiveness. The 35-hour week is part of Germany’s high-wage auto labor model, which the item says is now strained by weaker China profits and high domestic costs.

**「Impact」** For Mercedes-Benz’s German employees, the tentative trade-off is 2.5 additional unpaid hours per week in exchange for keeping all domestic plants open and directing more than €7 billion into them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week , Invest € 7 Billion ... - Bloomberg</a></li>
<li><a href="https://eadaily.com/en/news/2026/12/06/free-labor-and-premium-cuts-mercedes-factories-were-saved-in-germany">Free labor and premium cuts: Mercedes factories were saved in...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week , Invest € 7 Billion ... - Bloomberg</a></li>
<li><a href="https://www.ft.com/content/3472604a-9cec-4ad8-88f4-2fc7cb02e45a?syn-25a6b1a6=1">Mercedes workers agree longer hours to avoid closure of German ...</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#German auto industry`, `#labor agreement`, `#manufacturing investment`, `#work time`

---