---
layout: default
title: "Horizon Summary: 2026-12-11 (EN)"
date: 2026-12-11
lang: en
---

> From 58 items, 16 important content pieces were selected

---

**Technology News**
1. [Cloudflare to withdraw 1.1.1.1 from Belgium on January 2, 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [US bipartisan TRACE Act would impose KYC checks on open-source AI platforms](#item-tech-news-2) ⭐️ 8.0/10
3. [GitLab agent-directed instructions draw prompt-injection concern](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepMind maps kinome signaling with AlphaFold](#item-tech-news-4) ⭐️ 7.0/10
5. [Programming Vehicle Behavior in Games: Physics and Input Mapping](#item-tech-news-5) ⭐️ 7.0/10
6. [Preprint: Vulnerability Flood Exposes 40 Years of Technical Debt](#item-tech-news-6) ⭐️ 7.0/10
7. [QwenLM&\#x27;s Qwen-SVG targets SVG generation; scope disputed](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI paper details textGrain watermark, ~90% detection on unedited GPT-5.4 text](#item-tech-news-8) ⭐️ 7.0/10
9. [Claimed proof of Boolean q-stability conjecture formalized in Lean 4](#item-tech-news-9) ⭐️ 7.0/10
10. [UK AISI: Kimi K3.1 Pro matches Claude Mythos 5 in simulated cyberattacks](#item-tech-news-10) ⭐️ 7.0/10
11. [Kimi Reportedly Prepares First Flash Model With Domestic-Chip Inference Support](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic opens Claude Duet to paid users in 150+ countries](#item-tech-news-12) ⭐️ 7.0/10

**Technology Blog**
1. [Software Factories Should Optimize for Quality, Not Code Volume](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [Trump signs BAAJA law to speed energy permitting](#item-finance-news-1) ⭐️ 8.0/10
2. [Evergrande Real Estate creditors claim 1.06 trillion yuan; cash covers 0.036%](#item-finance-news-2) ⭐️ 8.0/10
3. [中央经济工作会议提出提高养老金，并在年底前发放一次性补助](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare to withdraw 1.1.1.1 from Belgium on January 2, 2027](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 8.0/10

Cloudflare says it will stop offering its 1.1.1.1 public DNS resolver in Belgium on January 2, 2027, after the Brussels French-language Commercial Court ordered Cloudflare, Google, and Cisco to block allegedly infringing sites through their public DNS services at the request of DAZN and The 12th Player. The order carries a €100,000-per-day penalty for noncompliance, and Cloudflare says it has appealed. When the withdrawal takes effect, users whose IP addresses are geolocated to Belgium will no longer be able to use 1.1.1.1 to resolve domain names.

hackernews · janee · Dec 10, 10:10 · [Discussion](https://news.ycombinator.com/item?id=50836021)

**「Precedent: Quad9&\#x27;s exit from France」** Cloudflare&\#x27;s move follows a similar withdrawal in France: Horizon&\#x27;s November 25 digest reported that Quad9 had deactivated its public DNS service there, with queries to 9.9.9.9 returning REFUSED and EDNS Extended DNS Error 18 citing French legal constraints, in a dispute tied to site-blocking orders. Cloudflare itself wrote in November 2026 that Quad9 was not the first public resolver to leave a country over blocking orders, noting that Cisco had previously withdrawn its OpenDNS resolver from France, Portugal, and Belgium \(the last temporarily\) under similar circumstances. Both cases involve court-ordered DNS blocking of alleged copyright-infringing sites rather than a technical failure, which is the pattern Cloudflare is now citing for Belgium.

**「Impact」** Belgian users and network operators that rely on 1.1.1.1 will need to switch to another resolver before January 2, 2027; otherwise queries sent to that service from Belgian IP addresses are expected to fail after the deadline. Operators should confirm whether their DNS settings are assigned manually or automatically, because a country-level withdrawal can affect any device or configuration still pointed at 1.1.1.1.

**「Community Discussion」** Commenters treat the withdrawal as collateral damage from sports-piracy enforcement: one argues illegal football streaming is a major business that European courts are prioritizing, while another suggests the plaintiffs may have wanted a global IP block and that Cloudflare instead chose a country-wide DNS exit. Others raise operational concerns, citing devices with hardcoded 1.1.1.1 that may stop resolving and the added cost of geo-filtering a very high-volume resolver.

<details><summary>References</summary>
<ul>
<li><a href="https://quad9.net/news/blog/quad9-service-deactivation-in-france/">2026-11-25 — Quad9 deactivates public DNS service in France over legal constraints</a></li>
<li><a href="https://blog.cloudflare.com/quad9-withdrawal-from-france/">Quad9’s withdrawal from France: A canary in the coal mine</a></li>

</ul>
</details>

**Tags**: `#DNS resolvers`, `#internet censorship`, `#Cloudflare`, `#copyright enforcement`, `#Belgium`

---

<a id="item-tech-news-2"></a>
### [US bipartisan TRACE Act would impose KYC checks on open-source AI platforms](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 8.0/10

A bipartisan group of US lawmakers introduced the TRACE Act on December 9, a draft bill that would require code and model hosting platforms such as GitHub and Hugging Face to verify and register the identities of users who upload or download certain AI models, agents, and hacking tools. Verification would apply to material tied to &quot;countries of concern&quot; including China, Iran, and North Korea, or to models meeting capability thresholds set by the US Commerce Department. Platforms that fail to comply could face fines of up to $50,000, while individuals could face up to $10,000. The bill is only a proposal; it has not been enacted, and the report comes from an aggregated Telegram account rather than primary reporting.

telegram · zaihuapd · Dec 10, 13:22

**「Background」** The TRACE Act, introduced December 9 but not enacted, would adapt “know your customer” identity verification to open-source model distribution: platforms such as GitHub and Hugging Face would have to identify and register users who upload or download covered AI models and hacking tools. The proposal follows Microsoft President Brad Smith’s December 8 call for Congress to restrict the release of dangerous AI capabilities; Horizon’s December 9 digest reported that his five-point plan included government regulation of the most advanced models. Horizon’s November 30 digest also reported that Hugging Face had removed five malicious GGUF models, an earlier model-supply-chain episode at a platform the bill would cover.

**「Impact on developers and platforms」** If enacted, the bill would make identity verification a precondition for uploading or downloading covered models and hacking tools on hosts such as GitHub and Hugging Face, with noncompliant platforms facing fines of up to $50,000 and individuals up to $10,000. Because the obligations fall on the hosting platforms rather than model authors, developers who publish or fetch open-weight models through anonymous accounts could face new verification steps or need to arrange alternative distribution.

**「Community reaction」** Developers on forums cited in the report expressed concern that identity checks would raise the barrier to individual research and development and restrict the free flow of the open-source ecosystem. These are opinions reported by the source, not established effects of the proposed bill.

<details><summary>References</summary>
<ul>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">RELEASE: Gottheimer , Moolenaar Introduce Bipartisan Legislation...</a></li>
<li><a href="https://www.cnn.com/2026/12/08/tech/microsoft-ai-law">2026-12-09 — Microsoft urges US law in first half of next year to restrict dangerous AI</a></li>
<li><a href="https://maccus.fr/en/gguf-malware-ollama-copy/">2026-11-30 — Hugging Face removes five malicious GGUF models; copy found on Ollama</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#open source`, `#KYC`, `#TRACE Act`, `#AI policy`

---

<a id="item-tech-news-3"></a>
### [GitLab agent-directed instructions draw prompt-injection concern](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) ⭐️ 7.0/10

A blog post argues that GitLab is pushing instructions aimed at AI agents to every instance, framing the distributed text as prompt injection. The submitted item provides no source details on the exact wording, rollout mechanism, or independent confirmation that all instances are affected. The concern applies to operators of AI agents that read GitLab-hosted pages, because agent-directed text may be processed as instructions rather than data.

hackernews · gwehrli · Dec 10, 20:13 · [Discussion](https://news.ycombinator.com/item?id=50843712)

**「Background」** GitLab&\#x27;s documentation defines prompt injection as a malicious instruction hidden in data that makes an AI agent follow unintended commands rather than its original instructions. GitLab&\#x27;s AI catalog documentation also says the platform implements third-party prompt scanning to reduce prompt-injection risk, while noting that scanning is not available for external agents.

**「Impact」** For developers who direct AI agents at GitLab pages, the practical concern is that agent-directed text may be processed as instructions alongside project data, so agent outputs and actions may warrant review or filtering. The post does not show a specific exploit, so this is a risk raised by its framing rather than a demonstrated compromise.

**「Community discussion」** Commenters disagreed over whether GitLab&\#x27;s text is an abuse: one argued that a host paying for agent traffic may reasonably tell agents how to behave, while others said models need to separate instructions from data. A reported experience described hidden LLM instructions on vendor sites skewing an agent-run supplier evaluation, and one commenter linked a GitLab merge request while saying the issue appears fixed; that fix is not independently confirmed in the submitted item.

<details><summary>References</summary>
<ul>
<li>Security threats in agentic systems - GitLab Docs</li>
<li>External agents in the AI Catalog - GitLab Docs</li>

</ul>
</details>

**Tags**: `#prompt injection`, `#AI agents`, `#LLM security`, `#GitLab`, `#web content`

---

<a id="item-tech-news-4"></a>
### [DeepMind maps kinome signaling with AlphaFold](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) ⭐️ 7.0/10

DeepMind has published an AlphaFold-derived map of kinome signaling aimed at researchers studying cellular signaling and drug discovery. The post presents the map as a way to connect protein-structure prediction with kinase interaction networks, but it is a blog announcement rather than a detailed technical report, so accuracy and coverage remain unclear from the supplied material. The map is structural and static, and does not by itself capture the dynamic phosphorylation states and cell-type-specific signaling that shape kinase activity.

hackernews · acossta · Dec 10, 14:04 · [Discussion](https://news.ycombinator.com/item?id=50838361)

**「Background」** Kinases are enzymes that attach phosphate groups to proteins, acting as molecular on/off switches in cell signaling. AlphaFold Kinome is DeepMind&\#x27;s model built on AlphaFold 3 that predicts those kinase-driven switches; external coverage describes more than 150 million predictions across six species, though the scale and accuracy are presented in a DeepMind announcement and related reports rather than an independently validated benchmark.

**「Impact」** For signaling researchers, the map could narrow the search space for kinase interactions and make large-scale hypothesis generation cheaper than testing every candidate experimentally. Any predicted interactions or structures would still need experimental confirmation, particularly where dynamic phosphorylation states matter.

**「Community discussion」** Commenters welcomed the map as a practical way to reduce the search space rather than as a definitive structural answer; one noted that phosphorylation states are easier to check at scale than protein structures. Others argued that a static structural map undersells the dynamic, cell-type-dependent nature of signaling, citing roughly 120,000 phosphorylation sites and more than 500 kinases as the scale of the problem.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/">AlphaFold Kinome: Mapping the internal wiring of the cell</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-04042-7">New AlphaFold model maps hidden chemical signals in cells ...</a></li>
<li><a href="https://alphasignal.ai/news/google-deepmind-s-alphafold-kinome-maps-150-million-hidden-cell-signals">Google DeepMind&#x27;s AlphaFold Kinome Maps 150 Million Hidden ...</a></li>

</ul>
</details>

**Tags**: `#AlphaFold`, `#protein structure`, `#computational biology`, `#AI for science`, `#kinome`

---

<a id="item-tech-news-5"></a>
### [Programming Vehicle Behavior in Games: Physics and Input Mapping](https://wassimulator.com/blog/programming-vehicles-in-games) ⭐️ 7.0/10

A technical article on wassimulator.com explains how games program vehicle behavior by separating vehicle physics from the mapping of player inputs to steering-wheel and pedal positions. It holds that there is no single &quot;correct&quot; way to implement vehicle physics, a point commenters singled out. The article is aimed at game developers, particularly those whose players use keyboards or gamepads rather than dedicated steering-wheel controllers.

hackernews · sph · Dec 10, 12:48 · [Discussion](https://news.ycombinator.com/item?id=50837498)

**「Where the article comes from」** The post is the written companion to Wassim Alhajomar&\#x27;s talk at the Better Software Conference on July 13, 2025, which set out the fundamental principles needed to get a functional vehicle working in a game; the blog page links the recorded talk. As one commenter quotes from the article, its stance is that there is no single &quot;correct&quot; way to implement vehicle physics, which is why the material is framed around principles rather than one reference model.

**「Impact」** Developers targeting keyboard and gamepad players face a distinct input-mapping problem; commenter exDM69 cites Art of Rally, which they helped tune in beta, as a particularly good example built on &quot;bog standard vehicle physics.&quot;

**「Community discussion」** Commenters agreed with the article&\#x27;s point that no single vehicle-physics implementation is correct. One hobbyist said a physically accurate car model was &quot;terrible, unplayable, not fun,&quot; while another building a mountain-biking simulator described struggling with rider balance and low-speed stability; exDM69 focused on translating keyboard and gamepad input into steering and pedal positions.

<details><summary>References</summary>
<ul>
<li><a href="https://wassimulator.com/blog/programming-vehicles-in-games">Programming Vehicles in Games · wassimulator</a></li>
<li><a href="https://www.youtube.com/watch?v=MrIAw980iYg">Wassimulator – Programming Vehicles in Games – BSC... - YouTube</a></li>

</ul>
</details>

**Tags**: `#game-development`, `#vehicle-physics`, `#simulation`, `#input-handling`

---

<a id="item-tech-news-6"></a>
### [Preprint: Vulnerability Flood Exposes 40 Years of Technical Debt](https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf) ⭐️ 7.0/10

A Purdue CERIAS preprint by Gene Spafford, &quot;Don&\#x27;t Blame the Auditor,&quot; argues that the current surge in reported vulnerabilities reflects four decades of accumulated technical debt being uncovered rather than newly created flaws. The paper frames LLM-assisted vulnerability discovery as an audit of existing weaknesses in software and cryptosystems, not as a source of new ones. It is an argumentative preprint rather than a measured result, and no full source text was supplied with the item, so its specific evidence and recommendations could not be checked.

hackernews · u1hcw9nx · Dec 10, 19:17 · [Discussion](https://news.ycombinator.com/item?id=50842801)

**「Technical debt context」** Technical debt is the accumulated cost of shortcuts, deferred fixes, and maintenance that was never done; Spafford’s preprint applies that idea to security, treating many current vulnerabilities as defects in long-lived code and infrastructure rather than as flaws newly created by AI. Its abstract describes the vulnerability surge as an audit of code the industry shipped and postponed fixing.

**「Impact」** If the preprint&\#x27;s framing holds, the binding constraint for security teams shifts from finding flaws to remediating them, particularly in legacy systems where updates are disruptive or infeasible; that is where the practical backlog sits rather than in the discovery stage.

**「Community Discussion」** Commenters broadly agreed that LLMs uncover rather than create vulnerabilities, with david\_shaw arguing that software and infrastructure are becoming more resilient even as disclosure volumes rise and drob518 predicting an S-curve in which discovery rates flatten once low-hanging flaws are fixed. doug\_durham disputed the paper&\#x27;s claim that heavily regulated fields such as aviation, automobiles, and telecommunications remain innovative and profitable, contending that those industries innovate slowly and that AI tooling could deliver similar process benefits while preserving velocity.

<details><summary>References</summary>
<ul>
<li><a href="https://spaf.cerias.purdue.edu/pers/Spafford-DontBlameTheAuditor-preprint.pdf">Don t Blame the Auditor: Why the Vulnerability Flood Is Forty ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#technical debt`, `#vulnerability management`, `#AI security`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [QwenLM&\#x27;s Qwen-SVG targets SVG generation; scope disputed](https://github.com/QwenLM/Qwen-SVG) ⭐️ 7.0/10

The Qwen-SVG GitHub project from QwenLM is aimed at SVG generation and drew Hacker News attention as a potential specialist alternative to diffusion image models. The supplied item provides no model versions, benchmark results, licensing terms, or availability details, so it does not establish whether this is a shipped capability or an announced research effort.

hackernews · theanonymousone · Dec 10, 12:50 · [Discussion](https://news.ycombinator.com/item?id=50837516)

**「Background」** Code-generated visuals have recently been pitched as an editable alternative to bitmap image models: Horizon&\#x27;s November 29 digest covered Simon Willison arguing that SVG, HTML/CSS and similar output from text LLMs beats diffusion images for diagrams, posters and UI components because every element remains directly editable. A specialist SVG model was already on offer in this niche — Horizon&\#x27;s December 2 digest described Baidu&\#x27;s Unlimited-SVG model card, which presents redrawing images as structured, editable SVG files. Qwen-SVG enters that same space, though the supplied item, like the commenters who asked what it actually is, leaves its exact form unresolved.

**「Benchmarking gap」** Because the Qwen-SVG paper reportedly includes no evaluation table, developers considering it for SVG generation cannot rely on published comparisons to judge quality or fit; they will need to benchmark it against their own prompts and existing SVG or image-generation pipelines before adopting it.

**「Community discussion」** One commenter reported that Qwen 4 35B A3B was the first self-hosted model to produce &quot;pretty good, coherent&quot; SVGs for them, and said they wanted a specialist SVG model partly because diffusion outputs often make odd choices with text and layouts. Another commenter said the linked blog, paper, and GitHub did not make clear whether Qwen-SVG is a unified code representation for images, text, and audio, an LLM-centered generation system, or a JavaScript rendering library.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/baidu/Unlimited-SVG">2026-12-02 — Baidu&#x27;s Unlimited-SVG redraws images as editable SVGs</a></li>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">2026-11-29 — Willison: code-driven LLM illustrations beat image-model outputs for editability</a></li>
<li><a href="https://news.ycombinator.com/item?id=50837516">Qwen - SVG | Hacker News</a></li>

</ul>
</details>

**Tags**: `#SVG generation`, `#generative AI`, `#Qwen`, `#code generation`, `#AI models`

---

<a id="item-tech-news-8"></a>
### [OpenAI paper details textGrain watermark, ~90% detection on unedited GPT-5.4 text](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 7.0/10

OpenAI, working with researchers from the University of Pennsylvania and Yale, published a paper describing textGrain, a text watermarking technique that in its tests detected about 90% of unedited GPT-5.4 watermarked text. Detection fell to 47.26% after 20% of the words were randomly deleted, a result the paper reports as higher than SynthID-Text and TextSeal under the same condition. The technique is already in use in the EU for eligible ChatGPT and Codex text output, and API customers can voluntarily turn it on for supported models. These figures come from the paper&\#x27;s own evaluations rather than independent measurement.

telegram · zaihuapd · Dec 10, 06:30

**「Background」** Text watermarking embeds a statistical signal during generation so that model-generated text can later be detected. The textGrain paper describes an unbiased method that uses a continuously adjustable budget for entropy reduction to balance detection power against generation diversity; these are the mechanisms behind the reported detection results.

**「Impact」** For EU ChatGPT and Codex users, eligible outputs now carry the watermark automatically, while API customers receive it only if they opt in on supported models, so provenance coverage will vary by channel. The paper reports that editing weakens detection sharply: randomly deleting 20% of words drops the rate to 47.26%, so the mark should not be treated as reliable for modified text.

<details><summary>References</summary>
<ul>
<li><a href="https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf">textGrain: Entropy-Calibrated Watermarking for Language Model ...</a></li>
<li><a href="https://arxiv.org/abs/2612.12290">[2612.12290] textGrain: Entropy-Calibrated Watermarking for ...</a></li>
<li>Our approach to EU text provenance rules | OpenAI</li>

</ul>
</details>

**Tags**: `#AI watermarking`, `#OpenAI`, `#content provenance`, `#LLM detection`, `#AI deployment`

---

<a id="item-tech-news-9"></a>
### [Claimed proof of Boolean q-stability conjecture formalized in Lean 4](https://arxiv.org/abs/2612.11578) ⭐️ 7.0/10

Adel Javanmard, Vahab Mirrokni and David P. Woodruff claim in an arXiv preprint posted December 7, 2026, to have proved the symmetric q-stability conjecture for Boolean functions for q∈\[1/2,9\] and correlation ρ∈\[-1,1\]. They say the theorem has been formalized in Lean 4, with code released in a google-research GitHub repository, and that neither endpoint q=1/2 nor q=9 can be relaxed. The item provides no independent confirmation or detailed proof outline.

telegram · zaihuapd · Dec 10, 08:30

**「Background」** The symmetric q-stability conjecture asks whether dictators maximize symmetric q-stability among balanced Boolean functions; the supplied MathDB entry describes the conjecture&\#x27;s status as unresolved. The arXiv paper claims a proof across the full correlation range ρ∈\[−1,1\] at both critical endpoints, q=1/2 and q=9, and says those endpoints cannot be widened.

**「Impact」** The immediate consequence is procedural: readers can inspect the google-research Lean 4 artifact to check the claimed theorem, and the authors&\#x27; statement that the endpoints are sharp limits any extension of the result beyond q∈\[1/2,9\] without a different argument.

<details><summary>References</summary>
<ul>
<li><a href="https://mathdb.com/p/365291/symmetric-q-stability-conjecture">Symmetric q-stability conjecture | MathDB</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#boolean functions`, `#theoretical computer science`, `#arXiv`

---

<a id="item-tech-news-10"></a>
### [UK AISI: Kimi K3.1 Pro matches Claude Mythos 5 in simulated cyberattacks](https://x.com/AISecurityInst/status/2130331607638872158) ⭐️ 7.0/10

The UK AI Security Institute \(AISI\) said Tuesday that Moonshot&\#x27;s Kimi K3.1 Pro performed comparably to Claude Mythos 5 across three new simulated offensive-cyber tests, making it the first open-weight model reported to reach that capability level. The tests were run against the API as-is, without jailbreaking or modification, and Kimi reportedly refused none of the hacking tasks. On a test called &quot;Doing Life&quot; Kimi completed 3 of 10 attempts versus 2 for Mythos 5, and on a harder test it succeeded once in 10 tries; neither model breached the &quot;Zero Energy&quot; target. AISI cautioned that the exercises involved no active defenses and a limited number of attempts, so small differences cannot be ruled out — and the claim currently rests on a Telegram aggregation citing AISI and The Next Web, not on an independently verifiable report.

telegram · zaihuapd · Dec 10, 10:00

**「Background」** Kimi K3.1 Pro is an open-weight model, meaning its weights can be downloaded and run locally rather than accessed only through a vendor API; Horizon&\#x27;s Nov. 27 digest relayed a Reddit report of the full model running on a 16-node NVIDIA GB10 cluster. AISI&\#x27;s own blog describes the evaluation as using its newly introduced “cyber ranges,” the setting in which the institute compared the model with Claude Mythos 5.

**「Impact」** The reported finding that Kimi declined none of the simulated hacking tasks undercuts the assumption that refusal behavior alone limits misuse risk in open-weight models, which users can run and fine-tune outside vendor controls. Organizations that treat model refusals as a mitigating control for cyber-offense risk would need to test that assumption directly rather than rely on vendor safety claims.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K 3 . 1 Pro performs comparably to Claude Mythos ... | AISI Work</a></li>
<li><a href="https://i.redd.it/ejdm6g1q204i1.png">2026-11-27 — Reddit user reports full Kimi-K3.1-Pro on 16-node GB10 cluster</a></li>

</ul>
</details>

**Tags**: `#AI 安全`, `#网络安全`, `#开放权重模型`, `#模型评估`, `#Kimi`

---

<a id="item-tech-news-11"></a>
### [Kimi Reportedly Prepares First Flash Model With Domestic-Chip Inference Support](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

LatePost reported that Moonshot AI&\#x27;s Kimi is preparing to release its first lightweight Flash model, with a trial version already available. Its active parameter count is a fraction of the flagship K3.1 Pro, which has 2.8 trillion total parameters and 104 billion active parameters, while targeting inference speed and cost comparable to similar DeepSeek models and aiming to retain core K3 capabilities. The model has completed inference adaptation for Alibaba&\#x27;s T-Head and other domestic chips and can also run efficiently on Nvidia H-series GPUs, according to the report, freeing more B-series compute for training the next flagship model. No official confirmation, benchmarks, or full specifications were provided.

telegram · zaihuapd · Dec 10, 10:49

**「Background」** Kimi&\#x27;s Flash model is a lighter derivative of K3.1 Pro; Moonshot&\#x27;s Hugging Face page describes K3.1 Pro as an open-weight, natively multimodal 3T-class agentic model, and the report puts it at 2.8 trillion total and 104 billion activated parameters. Horizon&\#x27;s Nov. 27 digest reported that Moonshot expected longer gaps between major releases and a possible K4 delay to mid-2027 under compute constraints, the pressure the new report says H-series inference for Flash is meant to ease by reserving B-series chips for training.

**「Impact」** If released as described, organizations running Kimi inference on domestic accelerators would gain a model option that uses far fewer active parameters per token than K3.1 Pro, while Nvidia H-series capacity could handle Flash inference and leave B-series systems for training. Deployment teams would still need to validate compatibility with specific T-Head accelerators and software stacks, which the report does not identify.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/us-chip-curbs-distillation-crackdown-threaten-chinese-ai-model-development-2026-11-26/">2026-11-27 — 智谱与月之暗面旗舰模型据报延期</a></li>
<li><a href="https://huggingface.co/moonshotai/Kimi-K3.1-Pro">moonshotai/Kimi-K3.1-Pro · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#Kimi`, `#Moonshot AI`, `#lightweight LLM`, `#domestic AI chips`, `#inference optimization`

---

<a id="item-tech-news-12"></a>
### [Anthropic opens Claude Duet to paid users in 150+ countries](https://x.com/claudeai/status/2131090969177334183) ⭐️ 7.0/10

Anthropic said it has ended the research preview of Claude Duet and made the workplace agent available to Pro, Max, Ultra, and Team subscribers in more than 150 countries without a waitlist. Anthropic says Duet can inspect connected tools such as email and calendars and begin tasks without waiting for a user instruction. The announcement provides no technical details, permission controls, or limitations.

telegram · zaihuapd · Dec 10, 18:51

**「Background」** Claude Duet was previously a research preview available in the US, with access opened in waves from a waitlist. Anthropic’s product page lists Duet in the Pro, Max, Ultra, and Team plans and says it uses the same usage limits as the rest of Claude, so the change is mainly the removal of the preview/waitlist gate and the expansion beyond the US.

**「Impact」** For eligible subscribers in those markets, the change removes the preview gate and lets the agent act on connected email and calendar data; users should treat those connections as granting task-initiation access, although Anthropic did not detail the controls in this announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/claude-duet">Introducing Claude Duet | Claude by Anthropic</a></li>
<li><a href="https://i6eal.de/en/newsroom/anthropic-claude-duet-research-preview-us-pro-max/">Anthropic opens Claude Duet research preview to US Pro and Max ...</a></li>
<li><a href="https://fingerprint.com/blog/how-to-detect-claude-duet/">How to Detect Claude Duet</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude Duet`, `#AI agents`, `#product launch`, `#availability`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Factories Should Optimize for Quality, Not Code Volume](https://seangoedecke.com/software-factories-should-have-a-low-output-volume/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 11, 00:00

**「Background」** A software factory, as Sean Goedecke defines it, is an agentic system that handles the whole engineering loop—requirements, changes, review, testing, and shipping—so engineers maintain the factory rather than write every change themselves. He questions the common assumption that such factories should therefore produce a torrent of code.

**「Solution」** Goedecke argues that the volume-centric framing is misplaced. He concedes a temporary surge may make sense for megaprojects, such as a large rewrite, or some greenfield work, but asks whether companies will really run such projects monthly. In his experience, high-impact features can require only around two thousand lines, and many bugfixes are far smaller—sometimes just removing code. Good products, he says, are not those with the most features but those with a small, curated set that is highly polished; the real bottlenecks are taste, design, user understanding, and judgment, none of which more code volume addresses. His ideal factory would generate extensively internally, then iterate toward a small set of targeted diffs that solve the right problem—under most circumstances producing one small but genuinely good pull request per day. Most big-tech work, he contends, is stewardship of successful projects, where the right software is far more valuable than merely more software.

**「Takeaway」** For Goedecke, the goal of agentic software factories should be better-chosen code, not more code: spending millions of tokens to maximize output would be a catastrophic mistake because product quality is bounded by judgment and taste.

**Tags**: `#AI-assisted software engineering`, `#software factories`, `#code review`, `#engineering metrics`, `#product quality`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs BAAJA law to speed energy permitting](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 8.0/10

President Trump signed the Bipartisan American Affordability and Jobs Act \(BAAJA\), a law intended to speed federal permitting for energy and infrastructure by shortening environmental reviews and limiting lawsuits. The White House estimates it will cut average household electricity bills by $178 to $251 a year, while Rhodium Group projects savings of $50 to $78 annually by 2040.

rss · CNBC Finance · Dec 10, 15:04

**「Background」** Federal permitting—the approvals and environmental reviews required before construction—has been criticized for years-long delays, and about 70% of U.S. transmission lines are at least 25 years old as power demand rises.

**「Impact」** The law could benefit transmission developers and miners by speeding reviews, while data centers would be required to pay the full cost of infrastructure built to serve them.

**Tags**: `#permitting reform`, `#energy policy`, `#infrastructure`, `#electricity grid`, `#critical minerals`

---

<a id="item-finance-news-2"></a>
### [Evergrande Real Estate creditors claim 1.06 trillion yuan; cash covers 0.036%](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 8.0/10

At Evergrande Real Estate&\#x27;s first bankruptcy creditors&\#x27; meeting, the administrator preliminarily found about 1.06 trillion yuan in claims from 7,481 known creditors, against only 384 million yuan in cash—enough to cover about 0.036%.

telegram · zaihuapd · Dec 10, 07:00

**「Background」** The first creditors’ meeting is an early procedural step in the liquidation, where the administrator reports on claims and assets before the company can be formally declared bankrupt.

**「Impact」** The 7,481 known creditors face highly uncertain recovery, because 98.2% of the company&\#x27;s 370.76 billion yuan in receivables are related-party claims and the administrator has not determined how much can be collected.

**Tags**: `#Evergrande`, `#China property`, `#bankruptcy liquidation`, `#creditor claims`, `#insolvency`

---

<a id="item-finance-news-3"></a>
### [中央经济工作会议提出提高养老金，并在年底前发放一次性补助](https://weibo.com/1784473157/5374643030723419) ⭐️ 7.0/10

中央经济工作会议于12月9日至10日在北京举行，会议提出“适当提高”城乡居民基础养老金和退休人员基本养老金，并在年底前向几类困难群众发放一次性生活补助。官方报道未披露调整幅度、执行时间或补助金额。

telegram · zaihuapd · Dec 10, 14:37

**「Background」** China’s Central Economic Work Conference is the country’s annual top-level meeting for setting economic policy priorities; the 2026 government work report had proposed raising the monthly minimum basic pension for urban and rural residents by 20 yuan, a benefit received by about 170 million people.

**「Who is affected」** Higher basic pension payments would directly raise monthly income for the retirees and urban and rural residents who receive them, and the year-end one-time subsidies would add a separate cash payment for the disadvantaged groups named in the proposal. When the government announced comparable increases in 2025, it said more than 300 million elderly people would benefit.

<details><summary>References</summary>
<ul>
<li><a href="https://3zhizhu.cn/2026-pension-three-changes/">2026 年 养 老 金 迎来3大新变化： 城 乡 居 民 基 础 养 老 金 再涨20...</a></li>
<li>财政部：适当提高退休人员基本养老金 - 新闻频道- 央广网</li>

</ul>
</details>

**Tags**: `#China economic policy`, `#pensions`, `#Central Economic Work Conference`, `#social welfare`, `#fiscal policy`

---