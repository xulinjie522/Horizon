---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 48 items, 18 important content pieces were selected

---

**Technology News**
1. [WireGuard mailing list weighs post-quantum plans and a possible v2](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH Post-Quantum Cryptography Page and Compatibility Reports](#item-tech-news-2) ⭐️ 8.0/10
3. [Tencent, Alibaba, ByteDance Shift Nvidia Budgets to Domestic Chips](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA quantum-resistant crypto advisory: migration timelines for TLS and SSH](#item-tech-news-4) ⭐️ 7.0/10
5. [Essay urges Anthropic and OpenAI to release internal models](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia and SpaceX reportedly partner on space datacenters](#item-tech-news-6) ⭐️ 7.0/10
7. [Amber Eye: a Slay the Spire engine aiming at top-level play](#item-tech-news-7) ⭐️ 7.0/10
8. [Mastodon 5.0 Released With UI and Moderation Changes](#item-tech-news-8) ⭐️ 7.0/10
9. [UiPath paper claims ReAct agent ReAPO matches GEPA prompt optimization at quarter cost](#item-tech-news-9) ⭐️ 7.0/10
10. [Looped DeepSeek-V4.1 claims faster 552B inference and 1.75-bit Mac support](#item-tech-news-10) ⭐️ 7.0/10
11. [RecursiveSI releases Flint 1.1, a 40B MoE coding-agent model](#item-tech-news-11) ⭐️ 7.0/10
12. [Outlook outage may cut Microsoft cloud growth; CNBC sees ~$500M hit](#item-tech-news-12) ⭐️ 7.0/10
13. [CAS AIR reports domestic-record 1 Tbps laser downlink](#item-tech-news-13) ⭐️ 7.0/10
14. [Xiaomi Releases Xiaomi-Robotics-U1 Multiview Embodied Model](#item-tech-news-14) ⭐️ 7.0/10
15. [OpenAI models can run in customer data centers via AWS AI Factories](#item-tech-news-15) ⭐️ 7.0/10

**Financial News**
1. [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](#item-finance-news-1) ⭐️ 9.0/10
2. [China to require licenses for exports of large humanoid robots from Dec. 29](#item-finance-news-2) ⭐️ 7.0/10
3. [US population may post first annual decline in 2026, think tanks estimate](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [WireGuard mailing list weighs post-quantum plans and a possible v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) ⭐️ 8.0/10

A WireGuard mailing-list post discusses post-quantum WireGuard and a possible &quot;WireGuard v2,&quot; but the available material provides no protocol details, timeline, or confirmation that either has shipped. The thread reads as an early discussion rather than a release announcement, so WireGuard users and implementers have no new version or compatibility information to act on.

hackernews · cpach · Dec 2, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50736464)

**「Background」** WireGuard is a free and open-source VPN protocol designed to be lighter and better performing than IPsec and OpenVPN. The mailing-list thread’s post-quantum focus comes amid active scrutiny of lattice-based cryptography: Horizon’s December 1 digest reported that the Cryptography Incident Review Group assessed Anthropic’s lattice results as not undermining mainstream unstructured-lattice post-quantum standards.

**「Impact」** Because no specification or release is confirmed, operators should not assume post-quantum protection is available in WireGuard itself; the discussion points instead to existing measures and separate VPN-provider work, such as the IVPN material linked in the comments.

**「Community Discussion」** Commenters welcomed the tone and continued stewardship of WireGuard, with one saying the statement made them feel the project remains in good hands. A commenter who said they work at IVPN linked the provider&\#x27;s quantum-resistant VPN work for review, another argued Tailscale needs to adopt post-quantum support, and a separate user said they rely on WireGuard&\#x27;s pre-shared-key option for public-facing servers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/WireGuard">WireGuard - Wikipedia</a></li>
<li><a href="https://cirg.org/statements/1/?dedupe">2026-12-01 — CIRG: Anthropic Lattice Findings Don&#x27;t Undermine Mainstream Post-Quantum Standards</a></li>

</ul>
</details>

**Tags**: `#WireGuard`, `#post-quantum cryptography`, `#VPN`, `#network security`, `#open source`

---

<a id="item-tech-news-2"></a>
### [OpenSSH Post-Quantum Cryptography Page and Compatibility Reports](https://www.openssh.org/pq.html) ⭐️ 8.0/10

OpenSSH&\#x27;s post-quantum cryptography page is documentation/guidance rather than a release announcement, and the supplied item includes no page text, so it does not establish which post-quantum algorithms are enabled, which OpenSSH versions support them, or any rollout timeline. It points SSH users and operators to the project&\#x27;s post-quantum material, but it is not confirmation of a shipped capability or a changed default.

hackernews · pmontra · Dec 2, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50734745)

**「Background」** OpenSSH has supported post-quantum key agreement since version 9.0 in 2022, when it became the default, to protect against &quot;store now, decrypt later&quot; attacks. OpenSSH 10.4 added hybrid Ed25519 + ML-DSA44 host and client keys that require both signatures to verify, and OpenSSH 10.6 added hybrid ML-DSA-44/Ed25519 signature support, so key type and server version determine whether a post-quantum key works.

**「Impact」** Operators testing post-quantum SSH keys should verify both endpoint versions and be prepared to regenerate keys after upgrading: a commenter reported that a macOS build shipping OpenSSH\_10.5p1 could generate an mldsa44-ed25519 key but failed against servers running OpenSSH 10.6, while installing OpenSSH 10.6 and regenerating the key worked. That is a single anecdotal report, not a documented compatibility matrix.

**「Community Discussion」** Commenters focused on migration friction: one reported that Tinyssh implements DJB&\#x27;s NTRU Prime but not Kyber/Dilithium, and that legacy terminal emulators in a VAX/VMS environment did not implement NTRU Prime. Another linked an older SSH key-upgrade guide, while a separate comment joked about the timing of quantum computers rather than addressing compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://brnrd.eu/security/2026-08-13/ml-dsa44-ed25519-hybrid-in-openssh.html">ML-DSA44 Ed25519 hybrid in OpenSSH | brnrd - Bernard Spil</a></li>
<li><a href="https://www.c-sharpcorner.com/article/openssh-10-6-adds-post-quantum-signatures-what-server-admins-need-to-know">OpenSSH 10.6 Adds Post-Quantum Signatures: What Server Admins ...</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#post-quantum cryptography`, `#SSH`, `#cryptographic migration`, `#interoperability`

---

<a id="item-tech-news-3"></a>
### [Tencent, Alibaba, ByteDance Shift Nvidia Budgets to Domestic Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent, Alibaba and ByteDance are reportedly moving part of their 2027 Nvidia chip and compute budgets to domestic alternatives after the US tightened restrictions on renting high-end compute in overseas data centers. Tencent had planned to spend at least 30 billion yuan on Nvidia chips next year and now intends to redirect up to half of that budget to domestic suppliers, including Huawei and Enflame. Alibaba is increasing procurement from its in-house T-Head unit, while ByteDance is expanding in-house work and continuing to buy from Huawei and Cambricon, according to the report.

telegram · zaihuapd · Dec 2, 05:34

**「Earlier US curbs on overseas compute」** The reallocation follows US restrictions on renting high-end compute in overseas data centres. Horizon&\#x27;s 27 November digest reported that Nvidia had told manufacturing partners to pause AI-server shipments to Malaysia, Singapore, Thailand and Indonesia after Washington required regional cloud providers to obtain export licences within 90 days and verify that customers do not include restricted Chinese entities. Horizon&\#x27;s 25 November digest separately reported Singapore&\#x27;s pledge not to act as a conduit for evading US chip controls, alongside the blacklisting of Megaspeed and six other Southeast Asian firms — closing transshipment routes Chinese cloud providers had used to reach advanced Nvidia hardware.

**「Impact」** The reallocation favors Huawei, Enflame, Cambricon and in-house designs, but domestic capacity is constrained by tighter advanced-process foundry access and limited domestic expansion, so the intended spending shift may not yield equivalent domestic compute in the near term. The report also says Tencent&\#x27;s total spending is expected to fall next year and Alibaba may lower its 20 GW data-center long-term target.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-24/singapore-won-t-be-conduit-to-skirt-us-chip-curbs-wong-says">2026-11-25 — 黄循财：新加坡不会成为规避美国芯片管制的通道</a></li>
<li><a href="https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370">2026-11-27 — 英伟达据报暂停对东南亚四国 AI 服务器出货</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#China AI chips`, `#US export controls`, `#cloud infrastructure`, `#semiconductor supply chain`

---

<a id="item-tech-news-4"></a>
### [NSA quantum-resistant crypto advisory: migration timelines for TLS and SSH](https://words.filippo.io/nsa-advisory/) ⭐️ 7.0/10

A blog post analyzes the NSA&\#x27;s quantum-resistant cryptography advisory and what its migration timelines mean for software and operations engineers, focusing on TLS, SSH, root certificates, and hardware trust. It is guidance and analysis rather than a new standard or an independently measured result. The practical takeaway is that the advisory&\#x27;s dates and algorithm constraints must be translated into concrete engineering choices, though the post does not itself add new cryptographic capability.

hackernews · jvdheyden · Dec 2, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50734452)

**「Background」** Post-quantum migration is split across separate lifecycles: TLS key exchange can be upgraded before certificate authorities issue post-quantum authentication chains, and SSH can support hybrid key exchange before commercial hardware tokens support ML-DSA. The NSA advisory sets NSS-specific milestones — including 2027 for new products&\#x27; roots of trust and 2030 for full device support — which is why the analysis separates what engineers can change now from what depends on vendors.

**「Hardware roots are the binding constraint」** For teams planning against the advisory, the operational bottleneck is hardware: commenters reading the text note that starting in 2027 no new product should ship a burned-in root of trust relying on a non-quantum-resistant primitive, and roots already fused into fielded devices cannot be swapped, so inventory and procurement work has to begin well before that date. The software path is further along — hybrid X25519MLKEM768 key exchange already ships in browsers such as Chrome 131 — but the size cost is concrete, with ML-KEM-768 public keys at 1,184 bytes and ML-DSA-65 signatures at 3,309 bytes, which affects handshake and certificate-chain sizing.

**「Community discussion」** Commenters debate how much is new: adrian\_b corrects the idea that RSA is simply disallowed, noting it remains allowed temporarily at 3072 bits or larger while the advisory sets 2027 and 2030 milestones for root-of-trust and full quantum-resistant support, and BoppreH argues the classical-algorithm list has been stable since 2016. Operations-focused replies describe a gap between guidance and deployable options—ramblurr says TLS can use X25519MLKEM768 for key exchange but Let&\#x27;s Encrypt lacks post-quantum authentication and commercial hardware SSH keys lack ML-DSA or hybrid support, while aamargulies reports that Apple&\#x27;s stock OpenSSH configuration prioritizes P-256 over a supported hybrid key exchange.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post - Quantum Cryptography ...</a></li>
<li><a href="https://www.qvhinc.com/news/the-nsa-2027-pqc-requirement-changes-what-defense-systems-need-to-be-designed-for-today">The NSA &#x27;s 2027 PQC Requirement Changes What Defense Systems...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://guptadeepak.com/post-quantum-key-and-signature-sizes/">PQC Key and Signature Sizes: ML-KEM, ML - DSA , SLH-DSA, Falcon</a></li>
<li><a href="https://proxycove.com/en/blog/post-quantum-tls-scraping-fingerprint-2026">Post-quantum TLS : why JA4 no longer saves</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NSA advisory`, `#cryptography policy`, `#TLS/SSH`, `#software security`

---

<a id="item-tech-news-5"></a>
### [Essay urges Anthropic and OpenAI to release internal models](https://www.dwarkesh.com/p/no-internal-external-gap) ⭐️ 7.0/10

An essay published on Dwarkesh.com argues that Anthropic and OpenAI should publicly release the frontier models they use internally, framing the &quot;internal-external gap&quot; as a transparency, safety, and power-asymmetry problem. No model release or corporate policy change is reported; the piece is an opinion-driven proposal. It contends that outside researchers and society cannot inspect or evaluate the most capable systems while the labs accumulate capability and influence.

hackernews · jekude · Dec 2, 20:28 · [Discussion](https://news.ycombinator.com/item?id=50735572)

**「Background」** Horizon&\#x27;s November 25 digest reported that staff at Anthropic and OpenAI were discussing whether to stop public releases of their most capable unreleased models and deploy them only internally, while Horizon&\#x27;s December 1 digest reported Anthropic CEO Dario Amodei saying each new frontier model would be kept out of successor-model research for 14 days and that next-generation pretraining had slipped from November to January. Those earlier reports establish the internal-versus-external deployment gap and the safety pacing measures that the essay addresses.

**「Impact」** If adopted, the proposal would give outside researchers and auditors direct access to the same frontier models labs use internally, enabling independent comparison and safety evaluation rather than reliance on lab disclosures; commenters also warn that any forced-release policy would need to prevent prohibitive pricing from making access nominal.

**「Community Discussion」** Commenters largely debated the remedy rather than the diagnosis: one called the power asymmetry between model builders and society the most underdiscussed AI risk, while another argued that labs should not develop models they would not release publicly and have repeatedly overstated risks. Others preferred publishing architecture details, warned that legally forced public release could be priced prohibitively, and questioned how immediate public access squares with a reported 90-day restriction on labs using new models for further AI development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks">2026-11-25 — Anthropic, OpenAI Staff Discuss Whether Unreleased Models Are Too Risky to Release</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">2026-12-01 — Anthropic bars new frontier models from next-gen R&amp;D for 14 days, delays pretraining</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#frontier models`, `#AI safety`, `#open weights`, `#industry analysis`

---

<a id="item-tech-news-6"></a>
### [Nvidia and SpaceX reportedly partner on space datacenters](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) ⭐️ 7.0/10

Nvidia and SpaceX are reportedly partnering to launch datacenters into space, according to a Next Platform report. The supplied material discloses no capacity, orbit, launch timeline, cost, hardware specifications, or confirmation that a flight-ready system exists. The claim has drawn scrutiny over whether orbital AI infrastructure can reject heat and collect enough power economically.

hackernews · jonbaer · Dec 2, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50730556)

**「Regulatory and hardware context」** The report follows a regulatory step described in Horizon&\#x27;s Nov. 27 digest: the FCC authorized SpaceX to deploy up to one million Starmind satellites for an in-orbit data-processing network at altitudes of 500–1,002 km, subject to orbital-debris mitigation and buildout milestones including a first satellite by 2033. Nvidia&\#x27;s announcement describes the relevant hardware as Kyber Galaxy, a space-adapted version of its Vera Rubin NVL72 rack designed with SpaceX for orbital data centers.

**「Impact」** For AI infrastructure planners, the report does not yet describe a deployable option: no capacity, orbit, schedule, cost, or thermal design has been published, so it cannot be compared with terrestrial datacenter alternatives.

**「Community discussion」** Commenters challenged the concept’s physics and economics: one calculated that a 1 GW facility at 40°C would need roughly 2.04 km² of radiator area at 0.9 emissivity with unobstructed deep-space exposure, plus about 2.45 km² of solar collection at 30% efficiency, while others questioned sustainability and astronomy or orbital-debris effects. Another commenter claimed a financial motive, saying Nvidia owns 130 million SpaceX shares and benefits if SpaceX’s stock or chip use rises.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/">2026-11-27 — FCC clears SpaceX for up to one million Starmind data-center satellites</a></li>
<li><a href="https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex">NVIDIA Launches Vera Rubin NVL72 Space ... | NVIDIA Newsroom</a></li>
<li><a href="https://finance.yahoo.com/technology/article/nvidia-debuts-space-based-ai-server-for-orbital-data-centers-designed-with-spacex-125723910.html">Nvidia debuts space -based AI server for orbital data centers ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#SpaceX`, `#space datacenters`, `#AI infrastructure`, `#cooling`

---

<a id="item-tech-news-7"></a>
### [Amber Eye: a Slay the Spire engine aiming at top-level play](https://8e9f.github.io/amber_eye/) ⭐️ 7.0/10

A project writeup presents Amber Eye, a Slay the Spire engine and model aiming at top-level play, and Hacker News readers are discussing its strategic modeling and game-AI implications. One commenter describes it as targeting “ideal Spire”—an abstract version where random outcomes are drawn truly at random rather than from a seeded RNG—and characterizes its main strength as macro strategy strong enough to compensate for weaker micro play. Specific card-evaluation and implementation claims in the discussion are commenter reports, not independently verified results.

hackernews · gcmeplz · Dec 2, 18:38 · [Discussion](https://news.ycombinator.com/item?id=50733552)

**「Background」** Slay the Spire is a single-player deck-building roguelike in which a run consists of assembling a deck while climbing a randomized spire of encounters. That structure makes a play engine more than a combat solver: it also has to weigh deck-building, routing, and upgrade decisions across a run.

**「Impact」** For game-AI developers, the reported split between macro strategy and micro play is a concrete evaluation concern: an agent can be strong at deck-building and pathing while still making weaker combat decisions, so results should distinguish those capabilities rather than treating “top-level play” as a single score.

**「Community discussion」** Commenters discussed card evaluation and benchmark assumptions: one argued that Searing Blow is undervalued because each upgrade gives a larger marginal improvement than the last, while another questioned whether “ideal Spire” with truly random draws differs from the real game’s seeded or shuffled RNG. Another commenter reported that a rough Slay the Spire 2 port to iPhone took Codex Astra about one hour, followed by roughly 1.5 hours of QA testing to make it playable.

<details><summary>References</summary>
<ul>
<li><a href="https://slaythespire.wiki.gg/">Welcome to the Slay the Spire Wiki, a collaborative wiki resource that...</a></li>

</ul>
</details>

**Tags**: `#game AI`, `#Slay the Spire`, `#AI agents`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Mastodon 5.0 Released With UI and Moderation Changes](https://lwn.net/Articles/1111126/) ⭐️ 7.0/10

Mastodon 5.0 has been released, bringing user-interface changes and consolidating moderation tools onto a single page. The release also includes a performance fix that reduces the number of notifications sent to other servers when accounts are deleted. The source notes that further changes are included but does not describe them.

rss · LWN.net · Dec 2, 17:57

**「Background」** Mastodon is free, open-source server software for decentralized social networking: independent servers \(instances\) run the software and exchange posts with one another over the ActivityPub protocol, so a major release affects both the administrators who upgrade their own servers and the remote servers they federate with. The 5.0 notes describe moving moderation tools into a single page, indicating that administrative functions previously required navigating separate screens; the release also reduces the notification traffic generated on other servers when an account is deleted, a change whose benefit is felt by federated peers rather than only by the upgraded instance.

**「Impact」** Server moderators gain a single-page workflow for moderation tasks, while federated servers can expect fewer outbound notifications when accounts are deleted.

**Tags**: `#Mastodon`, `#fediverse`, `#open source`, `#social media`, `#release`

---

<a id="item-tech-news-9"></a>
### [UiPath paper claims ReAct agent ReAPO matches GEPA prompt optimization at quarter cost](https://i.redd.it/8tbdbicv325i1.jpeg) ⭐️ 7.0/10

A UiPath paper, described in a Reddit post, reports that a simple ReAct-style agent called ReAPO optimizes prompts as well as the evolutionary optimizer GEPA at roughly a quarter of the API cost. Per the post, ReAPO gives one agent tools to run the system, read failing examples and edit prompts, then keeps or reverts each change based on the training score instead of maintaining a population. On six public benchmarks it reportedly matched or beat GEPA with 2 to 7 times fewer evaluation runs, spending $17.4 against $64.5, and it beat GEPA on three of five enterprise agent tasks. These are the paper&\#x27;s own reported results as summarized in a low-engagement Reddit post and have not been independently validated.

reddit · r/MachineLearning · Hairy-Entertainer-79 · Dec 2, 02:22 · [Discussion](https://www.reddit.com/r/MachineLearning/comments/1yamipu/react_agent_matches_complex_prompt_optimizers_at/)

**「The GEPA baseline」** GEPA \(Genetic-Pareto\) is a reflective prompt optimizer for compound AI systems that combines natural-language reflection with multi-objective evolutionary search, iteratively mutating prompts based on feedback from new rollouts. It was introduced in a July 2025 arXiv paper. The UiPath paper&\#x27;s comparison treats GEPA as the complex evolutionary optimizer that ReAPO aims to match with a simpler, tool-using ReAct loop.

**「Impact」** The post&\#x27;s practical recommendation is to test a tool-using agent loop over several runs on your own tasks before adopting a heavier evolutionary prompt optimizer. The three-of-five result on enterprise tasks indicates the advantage is not uniform, so teams should benchmark on their own workloads rather than assume the benchmark cost savings carry over.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2507.19457">GEPA: Reflective Prompt Evolution Can Outperform ...</a></li>
<li><a href="https://arxiv.org/pdf/2507.19457">GEPA: Reflective Prompt Evolution Can Outperform ...</a></li>

</ul>
</details>

**Tags**: `#prompt optimization`, `#ReAct agents`, `#LLM evaluation`, `#AI research`, `#cost efficiency`

---

<a id="item-tech-news-10"></a>
### [Looped DeepSeek-V4.1 claims faster 552B inference and 1.75-bit Mac support](https://blog.tiltastech.com/projects/looped-deepseek-v41-recurrent-depth/) ⭐️ 7.0/10

A community-shared TiltasTech blog project claims that applying recurrent-depth &quot;looping&quot; to a 552B-parameter DeepSeek-V4.1 model makes it both smarter and faster. The same project claims to enable local inference of that model on Macs at 1.75-bit quantization. The supplied item contains only the project title and metadata—no benchmark results, code, model weights, memory measurements, or independent verification—so both the quality and speed gains and the practicality of 1.75-bit Mac inference remain unsubstantiated claims rather than demonstrated results.

reddit · r/LocalLLaMA · EvolvingDior · Dec 2, 05:34 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yaqe44/looped_deepseekv41_making_a_552b_frontier_model/)

**「How recurrent-depth looping works」** Recurrent-depth looping is an alternative to adding parameters: a model re-applies a subset of its existing decoder layers, with a small adapter supporting the repeats. Here the author reports re-running 12 middle layers of a frozen 552B DeepSeek-V4.1 model through a 35M-parameter recurrent adapter. That mechanism is separate from the item&\#x27;s 1.75-bit local-Mac claim, which concerns extremely low-precision storage and inference rather than additional effective depth.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/30af643e-36fb-41c0-a9ed-2852c9ceb406">Looped DeepSeek-V4.1: Making a 552B Model Smarter and… | TLDR</a></li>
<li><a href="https://pasqualepillitteri.it/en/news/38443/looped-deepseek-v41-552b-model-runs-on-a-mac">Looped DeepSeek 4.1 arrives, a 552B model that runs on a Mac</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#model optimization`, `#low-bit quantization`, `#recurrent depth`, `#DeepSeek`

---

<a id="item-tech-news-11"></a>
### [RecursiveSI releases Flint 1.1, a 40B MoE coding-agent model](https://huggingface.co/RecursiveSI/flint-v1.1) ⭐️ 7.0/10

RecursiveSI has released Flint 1.1, an updated 39.8B-parameter mixture-of-experts model with about 2.5B active parameters per token, aimed at coding agents that inspect codebases, fix bugs, implement features, and write tests. The model card says it supports text, reasoning, and multi-turn tool use, and reports improved agentic coding, tool use, and cross-harness generalization, with vendor-reported scores of 64.5% on Terminal-Bench 2.1, 91.5% on SWE-bench Pro v2, 76.6% on SWE-bench Verified, 66.8% on filtered MCP-Atlas, 66.6% on WideSearch, and 96.2% on IFEval. The Hugging Face repository provides the BF16 checkpoint, configuration, tokenizer, chat template, and an SGLang serving kit; quantized variants for NVIDIA and Apple Silicon are prepared separately, and an Unsloth GGUF build is linked.

reddit · r/LocalLLaMA · Skyline34rGt · Dec 2, 17:28 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yb4rik/recursivesiflintv11_moe_40ba25b/)

**「Background」** Recursive introduced the original Flint as a 40-billion-parameter mixture-of-experts model that activates about 2.5 billion parameters per token, aimed at fast agentic coding on local hardware; the company said a small team built it from scratch in under four months. Flint 1.1 is an updated release of that model and keeps the same overall parameter scale and sparse-activation design.

**「Impact」** Developers can serve the BF16 model with SGLang or use separately prepared quantized and GGUF variants on NVIDIA and Apple Silicon, but should validate the claimed tool-call reliability and preserved 4-bit accuracy in their own harnesses before relying on them.

<details><summary>References</summary>
<ul>
<li><a href="https://recursive.com/updates/introducing-recursive-flint">Introducing Flint - Recursive</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#coding-agents`, `#mixture-of-experts`, `#open-models`, `#SWE-bench`

---

<a id="item-tech-news-12"></a>
### [Outlook outage may cut Microsoft cloud growth; CNBC sees ~$500M hit](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft&\#x27;s commercial business CEO said on Dec. 1 that a nearly day-long November Outlook outage is expected to drag Microsoft 365 commercial cloud revenue growth down by 1 to 2 percentage points year over year. The executive said Europe and Asia were more heavily affected and that Microsoft will bear the associated costs under its service-level agreements. CNBC estimated the revenue loss at nearly $500 million, and Microsoft shares fell 2% that day, the report said.

telegram · zaihuapd · Dec 2, 07:30

**「Context: SLAs and Microsoft&\#x27;s commercial cloud business」** Microsoft 365 commercial cloud is the subscription business Microsoft sells to organizations, which is why a service disruption can affect reported revenue growth rather than only user productivity. Microsoft&\#x27;s service-level agreements set uptime commitments for these services and can obligate the company to compensate customers when targets are missed — the mechanism behind Microsoft&\#x27;s statement that it would bear costs under the SLA for the November outage.

**「Customer impact」** For Microsoft 365 commercial customers, particularly those in Europe and Asia, Microsoft will pay service-level agreement credits for the November Outlook outage while absorbing a projected 1–2 percentage point drag on commercial cloud revenue growth. CNBC&\#x27;s nearly $500 million figure is an estimate of the revenue impact, not a confirmed loss.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html">Microsoft Outlook outage may cost nearly $500 million - CNBC</a></li>
<li><a href="https://qz.com/microsoft-outlook-outage-cloud-revenue-growth-120226">Microsoft Outlook outage should cut cloud growth 1 to 2 points</a></li>
<li><a href="https://www.newsmax.com/us/microsoft-outlook-tech-outage/2026/12/02/id/1278179/">Microsoft: Outlook Outage May Cost Nearly $500 Million - Newsmax</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#Outlook outage`, `#cloud reliability`, `#SLA`, `#tech industry news`

---

<a id="item-tech-news-13"></a>
### [CAS AIR reports domestic-record 1 Tbps laser downlink](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute, working with several partners, reported a laser-communication experiment at the Miyun station of the China Remote Sensing Satellite Ground Station that reached a maximum 1 Tbps downlink, which it called a domestic speed record. The team said the link ran for hour-level periods with stable zero-error communication and transmission efficiency above 95% under strong atmospheric turbulence. It presented the approach as a Tbps-class communications option for remote-sensing satellites and 6G satellite networks; the report provided no independent verification or detailed link parameters.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Tbps-class satellite-to-ground laser links remain an engineering frontier: the source says no mature engineering solution exists in China or abroad, making them a key focus of laser-communications work. That gap is the context for the Miyun trial, whose team presents the link as a candidate route for remote-sensing satellite downlinks and future 6G satellite networks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我 国 完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#laser communications`, `#satellite networks`, `#6G`, `#optical wireless`, `#China research`

---

<a id="item-tech-news-14"></a>
### [Xiaomi Releases Xiaomi-Robotics-U1 Multiview Embodied Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi released Xiaomi-Robotics-U1 on December 2, a unified embodied multiview generation and editing model for robot-learning teams that supports five operations: transfer, replacement, addition, removal, and movement. Xiaomi says it scored highest on overall score, instruction following, and multiview consistency on the company&\#x27;s own evaluation set. The company also reports that training Xiaomi-Robotics-1 with edited data raised average success on five tasks in unseen environments from 11.1% to 82.2%, with only 1–8 hours of real demonstrations per task. Those figures are self-reported on a self-built benchmark and are not backed in the supplied account by a paper, released weights, or independent validation.

telegram · zaihuapd · Dec 2, 11:42

**「Background」** Xiaomi-Robotics-U1 is the successor to Xiaomi-Robotics-U0; its project page describes U1 as a 34B-parameter pure autoregressive model that generates and edits a robot’s head- and wrist-camera views by next-token prediction over visual tokens, without task-specific diffusion denoising. The accompanying arXiv abstract frames the underlying problem as preserving fine detail and cross-camera consistency when language-controlled editing is used to diversify limited robot demonstrations.

**「Impact」** For teams facing scarce real robot demonstrations, the claimed gain points to data editing as an alternative to collecting more trajectories, but the absence of technical details or independent replication makes the 82.2% result a vendor claim rather than a validated baseline.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://arxiv.org/abs/2612.01730">[2612.01730] Xiaomi-Robotics-U1: Controllable Multi-View ...</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#multiview generation`, `#data augmentation`, `#Xiaomi`

---

<a id="item-tech-news-15"></a>
### [OpenAI models can run in customer data centers via AWS AI Factories](https://x.com/OpenAI/status/2128193948124619259) ⭐️ 7.0/10

OpenAI announced on December 2 that its models can run in customers&\#x27; own data centers through AWS AI Factories and Amazon Bedrock. AWS will build and operate the dedicated infrastructure, while model inference takes place inside the customer&\#x27;s security boundary. Customers can continue using the Amazon Bedrock API they already use in AWS Regions. The announcement did not specify supported models, regions, pricing, or further availability details.

telegram · zaihuapd · Dec 2, 19:49

**「Background」** Amazon Bedrock has been a managed service delivered from AWS cloud regions; AWS AI Factories extend that model into customer facilities, with AWS building and operating dedicated infrastructure on-site. The December 2 announcement was not OpenAI-only: AWS said the same setup also runs Anthropic&\#x27;s Claude through Bedrock, which TechCrunch described as the first time Claude is available on-premises.

**「Impact」** For organizations with data-residency or security requirements that keep inference inside their own environment, the option lets them use OpenAI models on AWS-operated infrastructure within that boundary, according to the announcement. They can also reuse existing Amazon Bedrock API integrations, but the source does not provide the model, region, or pricing details needed to plan a deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/damogallagher/aws-ai-factories-now-run-claude-and-openai-models-on-prem-what-is-stated-5ejb">AWS AI Factories Now Run Claude and OpenAI Models On-Prem...</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on-premises... | TechCrunch</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AWS`, `#Amazon Bedrock`, `#enterprise AI`, `#data sovereignty`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Berkshire Hathaway&\#x27;s longtime leader, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 9.0/10

Berkshire Hathaway announced Tuesday that Warren Buffett, its former chairman and CEO, died at 96; the company closed that day with a market value of $1.2 trillion.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Buffett stepped down as CEO at the end of 2025 and was succeeded by Greg Abel, then stepped down as chairman in September 2026, when his son Howard became chairman. Over six decades leading Berkshire, he produced a nearly 20% compounded annual return, almost double the S&amp;P 500.

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#investing`, `#corporate leadership`

---

<a id="item-finance-news-2"></a>
### [China to require licenses for exports of large humanoid robots from Dec. 29](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China said it will require export licenses from Dec. 29 for humanoid robots weighing at least 80 kilograms with a battery, or 65 kilograms without one, as well as related software and technology, citing national security. The rules are not a blanket ban, and compliant license applications will continue to be approved, according to Counterpoint Research analyst Shaochen Wang.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** The move follows a September Chinese rule that can bar people from leaving the country for violating technology export controls, and a late-July U.S. FCC restriction on imports of humanoids and other advanced robotic devices over cybersecurity concerns.

**「Impact」** The licensing regime directly affects Chinese humanoid-robot manufacturers and their overseas buyers, and Wang expects rising compliance costs and faster supply-chain diversification.

<details><summary>References</summary>
<ul>
<li>China restricts exports of humanoid robots — and underlying tech - CNBC</li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#national security`, `#supply chains`

---

<a id="item-finance-news-3"></a>
### [US population may post first annual decline in 2026, think tanks estimate](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

Two think tanks estimate that tighter US immigration policy could cause the first annual decline in the US population in 2026 since record-keeping began in 1790, with projected net migration outflow of 615,000 exceeding natural population growth. The American Enterprise Institute and Brookings Institution also estimate that reduced immigration would lower 2026 US GDP growth by 0.16 to 0.21 percentage points compared with a baseline of about 1 million net immigrants a year.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** The projection contrasts with the U.S. Census Bureau&\#x27;s 2023 forecast that the population would not begin shrinking until 2081.

**Tags**: `#US demographics`, `#immigration policy`, `#GDP growth`, `#population decline`, `#think tank forecast`

---