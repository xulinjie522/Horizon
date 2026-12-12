---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 50 items, 14 important content pieces were selected

---

**Technology News**
1. [Researcher Discloses Compromise of Global Passport and Visa Systems](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI releases GPT-6.3 Astra with native audio and persistent mode](#item-tech-news-2) ⭐️ 8.0/10
3. [Trail of Bits reports unpatched critical orjson vulnerabilities](#item-tech-news-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 fixes critical orjson authentication bypass](#item-tech-news-4) ⭐️ 8.0/10
5. [Jank renamed ClojureNative after official Clojure dialect welcome](#item-tech-news-5) ⭐️ 7.0/10
6. [arXiv preprint scales evolution strategies for LLM fine-tuning](#item-tech-news-6) ⭐️ 7.0/10
7. [IBM reportedly restricts communications on HashiCorp incident](#item-tech-news-7) ⭐️ 7.0/10
8. [Substack article alleges Dario Amodei backs TRACE Act to restrict open LLMs](#item-tech-news-8) ⭐️ 7.0/10
9. [Cryptography Researchers Issue Statement on AI and Cryptanalysis Access](#item-tech-news-9) ⭐️ 7.0/10
10. [Guide: running Qwen4-35B-A3B on an RTX 3060 at up to 195 tok/s](#item-tech-news-10) ⭐️ 7.0/10
11. [Reddit post summarizes pending US bills restricting open AI models](#item-tech-news-11) ⭐️ 7.0/10
12. [Nvidia to Keep Ownership of Some Overseas AI Chips to Curb Smuggling](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [Fed Officials Warn Inflation Progress Has Stalled After Quarter-Point Rate Hike](#item-finance-news-1) ⭐️ 8.0/10
2. [PBOC and Macau AMCM to launch mainland-Macau cross-border payment link on Dec. 14, 2026](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Discloses Compromise of Global Passport and Visa Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) ⭐️ 8.0/10

A security researcher has published a write-up on Eaton Works, dated 10 December 2026, describing how they compromised passport, visa and immigration systems. The available excerpt of the post contains no technical specifics — no named vendors, affected countries, record counts or demonstrated access — so the scope, novelty and severity of the claimed compromise cannot be independently assessed from the material supplied. Discussion around the post links to BBC, CNN and Sky News coverage of a breach, and one commenter quoted what appeared to be a passport record listing &quot;His Royal Highness&quot; as the surname and &quot;The Duke of Sussex&quot; as the given name, suggesting the exposed data included application-form fields for high-profile individuals. None of that reporting has been verified here, and it is separate from the technical claims in the researcher&\#x27;s post.

hackernews · matteason · Dec 11, 08:17 · [Discussion](https://news.ycombinator.com/item?id=50850084)

**「Context」** The disclosure is a conference talk and accompanying writeup by Eaton Works, presented at Black Hat Europe 2026, covering border-control and immigration systems in Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia and Ghana. Such research is typically published after vendors are notified, and the timing and scope of any notification determine how affected governments can respond; the available material does not describe a notification timeline or confirm that any of the systems have been patched.

**「Who is affected」** The UK government said it was urgently investigating the researcher&\#x27;s claims, and passport details of royals, politicians and business leaders — including Prince Harry and Meghan — were allegedly posted online after immigration systems in six countries were accessed. That leaves the people whose records allegedly appeared online dealing with identifiers already published, while the official response remains an investigation rather than confirmed notification or document replacement.

**「Community Discussion」** Commenters pushed back on the idea that national-security systems are simply built by inexperienced firms: one argued that government contracting rules push agencies toward the lowest bidder and that individual contractors have limited control over awards, while acknowledging workarounds carry personal political risk. Another thread argued that responsible-disclosure norms and threats of prosecution bind only domestic researchers, leaving a window in which foreign adversaries can exploit an unpatched flaw, and that a researcher should be free to publish when a vendor stalls.

<details><summary>References</summary>
<ul>
<li><a href="https://eaton-works.com/2026/12/10/god-mode-at-the-border/">God Mode at the Border: Compromising Global Passport, Visa ...</a></li>
<li><a href="https://news.sky.com/story/uk-urgently-investigating-breach-appearing-to-expose-passports-of-royals-and-world-leaders-13622572">UK &#x27; urgently investigating &#x27; breach appearing to expose... | Sky News</a></li>
<li><a href="https://edition.cnn.com/2026/12/11/world/harry-meghan-passports-cyber-security-intl-hnk">Passport details of Harry and Meghan, Sam Altman and other leading...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/11/uk-urgently-investigating-claims-passport-details-royals-world-leaders-exposed">UK urgently investigating claims passport details of... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#vulnerability-disclosure`, `#government-systems`, `#national-security`, `#responsible-disclosure`

---

<a id="item-tech-news-2"></a>
### [OpenAI releases GPT-6.3 Astra with native audio and persistent mode](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 8.0/10

OpenAI says GPT-6.3 Astra is available starting today in ChatGPT and Codex for Plus, Pro, Business, Edu and Enterprise users and through the API, with API pricing unchanged at $8 per million input tokens and $40 per million output tokens. The release adds native audio and video understanding, a persistent mode that can work on one request for hours or more than a day, 3x the usage allowance for Plus, Pro and Business, and 25% faster API serving. OpenAI reports that in a 24-hour limit, Astra raised a math-research benchmark from 67.3% to 78.5% and KernelGen from 60.8% to 76.5%. Those benchmark and capability figures are vendor claims and have not been independently verified.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** Persistent mode is the release&\#x27;s long-running-agent feature: OpenAI says the model can keep working on a single request for hours or more than a day, repeatedly questioning assumptions and learning from failures. The benchmark examples apply that mode to a 24-hour limit, so the reported gains describe sustained agentic work rather than a single response.

**「Impact」** API customers can switch at the same per-token price and get 25% faster serving; however, one early user reports that persistent mode is expensive and not always better, so teams should reserve it for long-running problems that benefit from it.

**「Community discussion」** Commenters praised Astra&\#x27;s writing clarity, audiovisual output and intent understanding, and one called direct audio-token processing the release&\#x27;s most significant feature; another said the lack of usable reasoning traces is a dealbreaker. An early user also reported that persistent mode is expensive and not always better, making it suitable only for problems that benefit from long runs.

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#large language models`, `#model release`, `#multimodal AI`

---

<a id="item-tech-news-3"></a>
### [Trail of Bits reports unpatched critical orjson vulnerabilities](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits reports critical, unpatched vulnerabilities in the orjson Python/C JSON parsing library and says it could not get the maintainer to release a patched version. Users handling JSON from untrusted sources should remove orjson or switch to Trail of Bits&\#x27; meteorjson fork, and should also check whether their dependencies rely on orjson. The link-post cites orjson as the 155th most popular PyPI package with 227 million monthly downloads and dependents including vLLM, AutoGPT, Streamlit, and DSPy, but it provides no CVE identifiers or vulnerability details.

rss · Simon Willison · Dec 11, 08:30

**「Why orjson&\#x27;s reach matters」** orjson is a Python/C JSON parsing library that, according to the gitranks figures cited in the post, ranks 155th among PyPI packages with 227 million monthly downloads. Because it commonly arrives as a transitive dependency — vLLM, AutoGPT, Streamlit and DSPy are named as dependents — many teams may be parsing untrusted JSON with it without having selected it directly, which is why the advice includes auditing what your software depends on rather than only removing a direct import.

**「Who is exposed and what to do」** Applications that parse untrusted JSON with orjson need to act, since that is the library&\#x27;s typical use case and no upstream patch exists: Trail of Bits reports the flaws allow code execution and JSON cache poisoning capable of forging an admin token. The practical response is a dependency audit — orjson is pulled in indirectly by vLLM, Streamlit, DSPy and others, so removing it from your own requirements is not enough — followed by replacement or migration to the meteorjson fork, which Trail of Bits is offering through May 31, 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://appdevelopermagazine.com/orjson-vulnerabilities-go-unpatched/">Orjson Vulnerabilities Go Unpatched..Orjson Vulnerabilities ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerabilities`, `#python`, `#open-source`, `#json`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 2026.12.2 fixes critical orjson authentication bypass](https://lwn.net/Articles/1113166/) ⭐️ 8.0/10

Home Assistant 2026.12.2 has been released to fix a critical bug in the orjson module that could allow a remote attacker to bypass authentication and access a system. The release replaces the affected library with a temporary branch maintained by a security firm, according to an accompanying Telegram summary. Users are advised to update both Core and Supervisor to 2026.12.2; remote access through Nabu Casa is disabled for all unpatched systems and can be re-enabled temporarily if needed. An update does not appear to be available for sites installed with the deprecated core or supervised methods.

rss · LWN.net · Dec 11, 14:45

**「Background」** Trail of Bits published a blog post dated Dec. 10 titled &quot;Unpatched critical vulnerabilities in orjson&quot;; the Home Assistant fix followed the next day. The issue is in that third-party JSON module rather than in a Home Assistant-specific component, which is why the remediation also changes the library.

**「Impact」** Users who depend on Nabu Casa remote access will lose that connectivity until they install 2026.12.2, though the account page allows temporary re-enabling. Administrators on deprecated core or supervised installations should verify an upgrade path, because the source says an update does not appear to be available for those methods.

**Tags**: `#Home Assistant`, `#security vulnerability`, `#authentication bypass`, `#orjson`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Jank renamed ClojureNative after official Clojure dialect welcome](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

The Jank programming language is being renamed ClojureNative, according to an announcement published on December 11, 2026. Maintainer Jeaye said the project was welcomed as the official native Clojure dialect, an honor he described as too significant to pass up despite his affection for the jank name. The supplied material does not include release timing, migration guidance, or technical compatibility details.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「What jank is and where the rename lands」** jank is a Clojure dialect that targets LLVM rather than the JVM, keeping Clojure&\#x27;s functional, value-oriented model while interoperating with C++ instead of Java; its project documentation describes it as still pre-release, having moved to alpha status in January 2026 but &quot;not ready for use yet.&quot; The rename is being applied ahead of the project&\#x27;s upcoming beta, with a migration across packages, tooling, and infrastructure expected to span several weeks.

**「Impact」** Developers following or contributing to the project will need to look for it under the ClojureNative name, but the supplied material gives no details on repository, package, API, or documentation changes, so the practical migration burden is unclear.

**「Community discussion」** Commenters broadly welcomed the rename, with several saying they liked the jank name but saw ClojureNative as a worthwhile tradeoff for official Clojure status. One contributor praised maintainer Jeaye&\#x27;s mentorship and described the project as highly innovative.

<details><summary>References</summary>
<ul>
<li><a href="https://news.lavx.hu/article/clojure-creator-rich-hickey-blesses-jank-rename-to-clojurenative-ahead-of-beta">Clojure creator Rich Hickey blesses jank rename to ...</a></li>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank-lang/jank: jank is the native Clojure dialect ... Would you believe it&#x27;s jank? - Jeaye Wilkerson (Clojure/Conj ... Jank brings Clojure&#x27;s functional model to C++ via LLVM jank: Clojure to Native - 2026 Update - Jin&#x27;s AI Companion Clojure/Conj 2026 - wal.sh</a></li>

</ul>
</details>

**Tags**: `#Clojure`, `#ClojureNative`, `#native compilation`, `#programming languages`, `#open source`

---

<a id="item-tech-news-6"></a>
### [arXiv preprint scales evolution strategies for LLM fine-tuning](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

An arXiv preprint proposes scaling evolution strategies \(ES\) as an alternative to reinforcement learning for fine-tuning large language models, with discussion centering on parallelism, memory savings and convergence tradeoffs. The supplied material does not include the paper&\#x27;s abstract or training hardware details, so concrete performance and memory claims remain unverified.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Reinforcement learning methods such as PPO and GRPO are established approaches for post-training large language models. Evolution strategies instead search by evaluating parameter perturbations without backpropagation, which makes them attractive for massively parallel training. The preprint presents its work as the first successful attempt to scale ES to full-parameter fine-tuning of billion-parameter models without dimensionality reduction.

**「Impact」** For teams considering fine-tuning, the practical question is whether ES can reduce interconnect and VRAM requirements enough to run on ordinary clusters or consumer GPUs; the preprint&\#x27;s missing hardware details leave that comparison unresolved.

**「Community Discussion」** Commenters argued that ES could be attractive for fine-tuning because it is highly parallelizable and may avoid optimizer-state memory, with one saying it fits agentic reinforcement learning where gradient construction already relies on sampling. Others cautioned that ES is compute-heavy, that the authors did not specify hardware requirements, and that the minimum number of parallel perturbations was not explored.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... [2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies LLM Fine-Tuning: ICML 2026 Paper ... ES-at-Scale: Evolution Strategies at Scale - GitHub</a></li>

</ul>
</details>

**Tags**: `#evolution-strategies`, `#LLM-fine-tuning`, `#reinforcement-learning`, `#training-efficiency`, `#arXiv`

---

<a id="item-tech-news-7"></a>
### [IBM reportedly restricts communications on HashiCorp incident](https://twitter.com/GergelyOrosz/status/2131474363119800642) ⭐️ 7.0/10

A Hacker News submission linking to a tweet reports that IBM has restricted communications about an incident involving HashiCorp. The supplied material provides no official statement, technical details, affected products, scope, or confirmation of the incident. The report, if accurate, would affect teams running HashiCorp infrastructure; commenters said they were considering OpenTofu and OpenBao migrations and rotating secrets as precautions.

hackernews · rdl · Dec 11, 20:17 · [Discussion](https://news.ycombinator.com/item?id=50858627)

**「Background」** The reported communications restriction follows HashiCorp&\#x27;s HCSEC-2026-64 security update, which Horizon&\#x27;s December 9 and December 10 digests described as an investigation into unauthorized access to HashiCorp CI systems tied to HCP Terraform; those summaries said the exposure scope and affected customers had not been specified. BleepingComputer also reported that HashiCorp, an IBM subsidiary, had confirmed a Terraform cloud breach and suspended HCP Terraform services.

**「Practical consequence」** Teams consuming HashiCorp releases through CI pipelines should treat this as a credential-exposure question rather than a public-relations one: a write-up on the CI compromise describes malicious activity in HashiCorp&\#x27;s build systems and a review of build, signing, and distribution credentials \(HCSEC-2026-64\), while a separate analysis notes that signing-key rotation is invisible from outside, leaving version pinning and signature verification as the checks downstream users can actually perform. Commenters on the thread report rotating every secret in their environment as a precaution and planning OpenTofu/OpenBao migrations, but the material available here does not establish the scope of any exposure or what IBM&\#x27;s communication restriction covers.

**「Community discussion」** Commenters treated the reported silence as a reason for caution, with one saying their team had rotated every secret in its environment and planned to migrate once it could retrieve its state. Others recommended OpenTofu and OpenBao as alternatives, with one describing OpenBao as a solid Vault alternative with a preferable license.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">2026-12-09 — HashiCorp Publishes CI Security Update; Community Reports Stolen Release Keys</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">2026-12-10 — HashiCorp identifies unauthorized access to CI systems tied to HCP Terraform</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/">HashiCorp confirms Terraform cloud breach, suspends services</a></li>
<li><a href="https://semgrep.dev/blog/2026/hashicorp-stolen-signing-keys/">HashiCorp Key Theft: What a Key Rotation Won&#x27;t Tell You</a></li>
<li><a href="https://www.msbiro.net/posts/hashicorp-ci-compromise-what-to-do/">HashiCorp CI Compromise: What Leaders Should Take Away</a></li>

</ul>
</details>

**Tags**: `#HashiCorp`, `#IBM`, `#security incident`, `#OpenTofu`, `#OpenBao`

---

<a id="item-tech-news-8"></a>
### [Substack article alleges Dario Amodei backs TRACE Act to restrict open LLMs](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) ⭐️ 7.0/10

A Substack article alleges that Anthropic CEO Dario Amodei supports the TRACE Act as a means to restrict open-weight large language models, and a Hacker News thread has taken up the claim. The supplied material does not include the bill&\#x27;s text, a direct statement from Amodei, or independent confirmation, so both his intent and the legislation&\#x27;s practical scope remain unverified. Commenters link the debate to related December 2026 House proposals described in the thread as imposing KYC checks and weight-release bans on open-weight AI.

hackernews · theorchid · Dec 11, 12:28 · [Discussion](https://news.ycombinator.com/item?id=50852005)

**「Background」** The allegation follows a July 2026 dispute in which Anthropic published a position on open-weight models and CEO Dario Amodei responded that the company does not oppose them but fears Chinese AI, after industry accusations that Anthropic wanted a ban to protect its business \[tool-2-1\]\[tool-2-3\]. The current debate also comes as major vendors stake out AI-policy positions: Microsoft President Brad Smith called on Dec. 8 for bipartisan US legislation in the first half of next year to restrict dangerous AI capabilities \[tool-1-2\].

**「Community discussion」** brunooliv argued that open-weight Chinese models have caught up with what was considered the frontier roughly six months earlier, while vessenes—who said he briefed a Senate working group—called the idea a &quot;terrible law&quot; but described the staffers as &quot;encouragingly negative&quot; and doubted it had broad support. dang linked related December 2026 threads on House bills imposing KYC checks and weight-release bans and on federal frontier-AI oversight, while other commenters asked where to donate to oppose such bills and expressed distrust of Amodei.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/08/tech/microsoft-ai-law">2026-12-09 — Microsoft urges US law in first half of next year to restrict dangerous AI</a></li>
<li><a href="https://www.anthropic.com/news/position-open-weights-models">Our position on open-weights models \ Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/07/27/anthropics-dario-amodei-responds-doesnt-oppose-open-weight-models-but-fears-chinese-ai/">Anthropic’s Dario Amodei responds: doesn’t oppose open-weight ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open-weight models`, `#AI regulation`, `#frontier AI`, `#open-source AI`

---

<a id="item-tech-news-9"></a>
### [Cryptography Researchers Issue Statement on AI and Cryptanalysis Access](https://cryptography-letter.ai/) ⭐️ 7.0/10

A group of cryptography researchers has issued a public statement, posted at cryptography-letter.ai and discussed on Hacker News, about AI&\#x27;s implications for cryptanalysis and access to AI models. The available material does not include the statement&\#x27;s text, specific recommendations, or signatory count, and it reports no technical breakthrough or measured cryptanalytic result. The Hacker News discussion focused on whether access to capable AI models should be opened or restricted for cryptography research.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** The statement follows recent announcements by Anthropic and OpenAI restricting use of their models to investigate the security of widely used cryptography; the letter&\#x27;s framing says those curbs came after AI advances revealed weaknesses in some widely deployed cryptography. It asks the labs to reconsider and to provide safeguarded access for cryptography research.

**「Community discussion」** Commenters disagreed about the statement&\#x27;s stance: one described it as effectively begging for access and argued researchers could pool resources to build their own models, while another said it strengthens the case for protecting open-weight models against pressure to keep AI closed. A different commenter disputed the premise, saying U.S. government and NSA pressure is actually toward restricting cryptography research uses internally, and another noted that more than half of cirg.org&\#x27;s members are signatories.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228">Crypto-wizards beg OpenAI and Anthropic for access to latest ...</a></li>
<li><a href="https://casrai.org/news/cryptographers-controlled-access-frontier-ai-open-letter-december-2026">Cryptographers seek controlled frontier AI access — CASRAI</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#security`, `#open-weight models`, `#national security`

---

<a id="item-tech-news-10"></a>
### [Guide: running Qwen4-35B-A3B on an RTX 3060 at up to 195 tok/s](https://v.redd.it/0viuenv1wv6i1) ⭐️ 7.0/10

A Reddit user published a guide for running Qwen4-35B-A3B on an RTX 3060 12GB with 16GB DDR4, aimed at local-LLM users on low-end hardware. The guide compares Unsloth UD-IQ4\_XS and GSQ-RCO IQ3\_XXS and reports measured prompt processing of 2312–2325 tok/s at 16K context and ordinary decode of 63.34–69.12 tok/s. Adaptive speculative decoding raised decode to 104.70 and 149.08 tok/s, with coding-benchmark peaks of 151.48 and 195.33 tok/s; the author identifies the 195 tok/s peak as DFlash2 speculative decode. The author reports averaging around 75 tok/s for actual agentic coding across multiple requests with a 512K context profile, and notes that these are self-reported results from one i5-12400 system, not independent measurements.

reddit · r/LocalLLaMA · zyxciss · Dec 11, 07:36 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yi5so0/guide_running_qwen435ba3b_at_up_to_195_toks/)

**「Background」** Qwen4-35B-A3B is a mixture-of-experts model: 35B total parameters but only about 3B active per token, which is what makes a 12GB card plausible once weights are squeezed into low-bit GGUF quantizations. Horizon&\#x27;s December 5 digest reported the Qwen team open-sourcing the model under Apache 2.0, describing it as a native multimodal MoE with a claimed 1M-token context, and a December 7 digest had already benchmarked four Qwen4-35B-A3B builds — including Unsloth&\#x27;s UD-IQ4\_XS GGUF under llama.cpp — on a 96GB RTX PRO 6000, where accuracy stayed within a couple of points across formats but memory and long-context speed diverged; that post covered the high end, while this guide targets a 12GB RTX 3060 with 16GB of system RAM. The headline 195 tok/s figure comes from speculative decoding, in which a lightweight draft model proposes several tokens at once and the full model verifies them, so real-world speed depends on how many drafts are accepted.

**「Impact」** Users with a similar 12GB GPU and 16GB single-channel DDR4 setup can use the reported quant choice, build flags, and speculative-decoding configuration as a starting point, but should benchmark their own workloads rather than assume 195 tok/s: the guide shows a wide gap between ordinary decode and speculative peaks, and the rates vary by quant, draft acceptance, and workload.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.nvidia.com/nim/alpamayo/speculative-decoding">DFlash2 Speculative Decoding | NVIDIA NIM for Alpamayo ...</a></li>
<li><a href="https://v.redd.it/41esnpt9iy5i1">2026-12-07 — Qwen4-35B-A3B: BF16, FP8, Strata and GGUF benchmarked</a></li>
<li><a href="https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug">2026-12-05 — Qwen team open-sources Qwen4-35B-A3B multimodal MoE model</a></li>

</ul>
</details>

**Tags**: `#local LLM inference`, `#quantization`, `#speculative decoding`, `#RTX 3060`, `#Qwen`

---

<a id="item-tech-news-11"></a>
### [Reddit post summarizes pending US bills restricting open AI models](https://www.reddit.com/r/LocalLLaMA/comments/1yichxu/pending_legislation_download_while_you_can/) ⭐️ 7.0/10

A Reddit post summarizes two pending US bills that, as described, would add registration and release restrictions for open AI models. The TRACE Act, attributed to Reps. Josh Gottheimer and John Moolenaar and introduced Dec. 9, would require platforms explicitly named as Hugging Face and GitHub to register users who upload or download powerful open models, agents, or cyber tools from China; the post cites Semafor for fines of up to $50,000 for platforms and $10,000 for users. The SAFE AI Act, attributed to Reps. Sara Jacobs, Celeste Maloy and Don Beyer with backing from SB 1047 author Scott Wiener, would ban US release of model weights after a CAISI findings letter, with penalties of $1 million to $10 million per day and emergency orders, and would treat quantization, distillation, fine-tuning and merging as frontier-model work under a $10 million threshold. The post does not link primary bill texts, so the bill status, exact scope and penalty details are unverified.

reddit · r/LocalLLaMA · seoulsrvr · Dec 11, 14:13

**「Background」** Neither bill described in the post is law. Gottheimer&\#x27;s office confirmed in a December 9, 2026 release that he and John Moolenaar introduced the TRACE Act, which would require open-source platforms including Hugging Face and GitHub to register users \(tool-1-1\), and Semafor reported the same day that the proposal centers on verifying the identity of people who upload or download powerful models and hacking tools \(tool-1-3\). The SAFE AI Act, which the post also summarizes, has been circulated by Reps. Sara Jacobs, Celeste Maloy and Don Beyer as a bipartisan discussion draft setting safety requirements for frontier AI \(tool-2-3\); its published text does contain the Section 703 provision on withholding release of model weights pending remediation that the post cites \(tool-2-1\).

**「Impact」** If enacted as described, Hugging Face and GitHub would need registration and compliance controls for covered uploads and downloads, and model developers could face release bans and daily penalties for weights, fine-tunes or merges. Because the source is a Reddit summary without primary links, teams should check the official bill text and status before changing release or download practices.

<details><summary>References</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">RELEASE: Gottheimer , Moolenaar Introduce Bipartisan Legislation to...</a></li>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>
<li><a href="https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf">SAFE AI Act</a></li>
<li><a href="https://www.lawfaremedia.org/article/what-the-blue-wave-means-for-ai-policy">What the Blue Wave Means for AI Policy | Lawfare</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open-source AI`, `#model weights`, `#export controls`, `#compliance`

---

<a id="item-tech-news-12"></a>
### [Nvidia to Keep Ownership of Some Overseas AI Chips to Curb Smuggling](https://www.reuters.com/business/us-lawmakers-grill-nvidia-ceo-classified-intelligence-briefing-2026-12-10/) ⭐️ 7.0/10

Nvidia CEO Jensen Huang told a closed-door US House hearing on December 10 that the company plans to retain ownership of some AI chips delivered to overseas cloud providers and to inspect them regularly, according to Reuters, in an effort to stop them from being diverted to China. The plan was disclosed as US and Singapore authorities investigate whether Megaspeed, a former Nvidia customer, smuggled advanced chips to China. Representative Jim Himes, the top Democrat on the House Intelligence Committee, said the measures came too late and were not strong enough. Nvidia has not published operational details such as which customers would be covered, how inspections would work, or when the arrangement would take effect.

telegram · zaihuapd · Dec 11, 01:56

**「Background」** Nvidia&\#x27;s proposed ownership-and-inspection arrangement follows enforcement action centered on Megaspeed, a Singapore-based former Nvidia customer. Horizon&\#x27;s November 25 digest reported that Singapore&\#x27;s prime minister said the country would not serve as a conduit for evading US chip controls and that authorities were investigating Megaspeed&\#x27;s Nvidia purchases, one day after the US Commerce Department added Megaspeed and six other Southeast Asian firms to its trade blacklist. ABC News also reported that the US Justice Department indicted a Chinese electronics executive accused of conspiring to divert computer servers containing Nvidia AI chips to China.

**「Impact」** If implemented as described, overseas cloud providers buying covered Nvidia systems would keep physical custody of hardware that Nvidia still owns, subjecting them to periodic vendor inspections — a change from ordinary outright sales that customers would need to weigh against export-control compliance obligations. The scope remains unclear, since the report names no affected customers or countries and gives no timeline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — Singapore Says It Won&#x27;t Be a Conduit for Evading US Chip Controls</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-09/us-megaspeed-indictment-chip-smuggling/107477716">US Justice Department indicts CEO over alleged Nvidia chip smuggling</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#chip smuggling`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Officials Warn Inflation Progress Has Stalled After Quarter-Point Rate Hike](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Chicago Fed President Austan Goolsbee and Fed Governor Christopher Waller warned that inflation progress had stalled and backed further rate increases, after the FOMC unanimously raised its key rate by a quarter point to 4%-4.25%.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** That was the committee&\#x27;s second quarter-point increase since September, and participants indicated two more hikes were likely in 2027, with eight of 18 pointing to a possible third.

**Tags**: `#Federal Reserve`, `#inflation`, `#monetary policy`, `#interest rates`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [PBOC and Macau AMCM to launch mainland-Macau cross-border payment link on Dec. 14, 2026](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

The People&\#x27;s Bank of China and Macau&\#x27;s monetary authority announced that a mainland-Macau cross-border payment link will launch on Dec. 14, 2026, providing real-time remittances in renminbi and Macau patacas for current-account transactions.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The service connects the mainland&\#x27;s online interbank payment clearing system with Macau&\#x27;s fast payment system; current-account payments generally cover routine trade in goods and services rather than capital transfers.

**「Impact」** Residents and businesses in the mainland-Macau corridor will initially be able to use the service through the first batch of participating banks named by the authorities.

**Tags**: `#cross-border payments`, `#PBOC`, `#Macau`, `#RMB internationalization`, `#financial infrastructure`

---