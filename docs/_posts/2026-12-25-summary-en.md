---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 34 items, 6 important content pieces were selected

---

**Technology News**
1. [An Arm Hackintosh with a custom Metal driver for AMD RDNA3 GPUs](#item-tech-news-1) ⭐️ 8.0/10
2. [Jensen Huang reportedly says Nvidia will become a frontier AI model company](#item-tech-news-2) ⭐️ 7.0/10
3. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [Backdoor in upstream anacron affects 2.3-46 through 2.3-53](#item-tech-news-4) ⭐️ 7.0/10
5. [Tencent Hunyuan open-sources Hy4.1 flash with 1M context](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame shelves Hong Kong IPO and turns to JD.com after local-government funding squeeze](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [An Arm Hackintosh with a custom Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm Hackintosh setup using a custom Metal driver for AMD RDNA3 GPUs. The writeup describes a hands-on configuration rather than an Apple-supported system or a generally available driver. It is aimed at developers and hobbyists experimenting with macOS on Arm and non-Apple graphics hardware.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Why this was hard」** Hackintosh builds have traditionally been an x86 exercise, and Apple&\#x27;s shift to Arm plus its eventual end of Intel support raised the bar because macOS on arm64 expects Apple Silicon. Prior Arm projects such as Pectin and Project Malum supplied the boot-path workarounds, while GPU acceleration remains the harder problem: Metal is Apple&\#x27;s undocumented, closed graphics API, so no third-party driver exists for AMD cards on macOS, which is why this setup needed the new Windfall Metal driver for RDNA3 hardware.

**「Impact」** For anyone considering a similar setup, compatibility depends on the custom Metal driver rather than Apple-supplied support for AMD RDNA3 on Arm macOS.

**「Community discussion」** Commenter steelbrain praised the work but warned that Metal is complicated and lacks specifications for GPU driver authors, recommending validation with the metal2vulkan conformance suite. Other commenters described continuing Hackintosh experimentation after Apple&\#x27;s move to Arm and its dropping of Intel support, with orthogonal\_cube saying the remaining routes may be more expensive.

<details><summary>References</summary>
<ul>
<li><a href="https://news.lavx.hu/article/126-cores-and-amd-rdna3-metal-driver-push-arm-hackintosh-past-m4-pro">126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past ...</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#amd-rdna3`

---

<a id="item-tech-news-2"></a>
### [Jensen Huang reportedly says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang is reported to have said Nvidia will become a frontier AI model company, with commenters quoting him describing a move from selling chips to &quot;renting the product&quot; and retaining ownership of Nvidia technology &quot;through the entire supply chain.&quot; The claim comes from a headline and reader comments rather than any primary announcement, and also ties the model push to robotics and on-premises inference. No product names, timelines, model details, or scope are provided, so it is unverified whether this describes a shipped strategy, a negotiation posture, or a stated ambition.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** The declaration comes roughly a month after Nvidia&\#x27;s board reinstated Jensen Huang as CEO on Nov. 23, about 11 days after he had resigned — a decision Horizon&\#x27;s Nov. 24 digest reported as shaped by input from senior U.S. government officials, with the board concluding that his reinstatement posed no national security risk. Horizon&\#x27;s Nov. 26 digest placed that episode in the context of a widening U.S.-China contest over AI engineering talent, the same area community commenters identify as a likely bottleneck for any Nvidia push into frontier model development.

**「Deployment trade-offs」** Under the reported plan, organizations deploying Nvidia hardware would be dealing with a supplier that is also a frontier-model competitor—an overlap already present in Nvidia&\#x27;s open-weight model investments—and, if chips are rented with ownership retained, robotics operators would need to verify that on-premises inference with local control remains an option.

**「Community discussion」** Commenters framed the move as a competitive risk, with several arguing that Nvidia would end up competing with its own largest customers and citing 3dfx&\#x27;s acquisition by Nvidia as a cautionary parallel. Others focused on robotics deployments, arguing that factory inference must stay on-premises for latency, safety, and continuity reasons, and a separate thread held that the main barrier is talent because frontier-model expertise is concentrated among people aligned with safety- and scale-focused research communities. These are commenters&\#x27; arguments and analogies, not established facts about Nvidia&\#x27;s plans.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html">2026-11-26 — Jensen Huang Returns to Nvidia as U.S.-China AI Talent Race Widens</a></li>
<li><a href="https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html">2026-11-24 — Nvidia Board Reinstates Jensen Huang as CEO After U.S. Government Input</a></li>
<li><a href="https://www.nytimes.com/2026/12/21/technology/nvidia-ai-open-weight-models-openai-anthropic.html">Nvidia ’s Political Problems Complicate a Drive to Make A.I. a Commodity</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI business strategy`, `#hardware-as-a-service`, `#AI competition`, `#robotics inference`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its smart glasses in the Netherlands over privacy concerns about bystanders who may be recorded without clearly knowing it. The order directly affects Dutch sales of the camera-equipped glasses and is a legal restriction rather than a hardware or software change. The supplied material does not specify the order&\#x27;s duration, how it applies to existing owners, or whether Meta plans to appeal.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Legal context」** The privacy concern centers on whether camera-equipped glasses can be worn in shared spaces without forcing bystanders to identify the device. In the community discussion, one commenter noted that Dutch criminal law already treats secretly filming strangers in public with a concealed camera, or recording only audio, as an offense under Articles 139a–b and 441b, a legal backdrop separate from the court’s order against sales.

**「Impact」** The order creates a compliance obligation for Meta in the Netherlands: it must halt sales of the glasses there, while the supplied material leaves open how existing owners and any future appeal will be handled.

**「Community discussion」** Commenters debated the ruling&\#x27;s rationale: one quoted the judge as saying bystanders would have to determine whether normal-looking glasses are Meta glasses and whether an LED indicates recording, while another asked why shop and pocket cameras are not treated similarly. Another commenter argued that secretly filming or audio-recording strangers in public is already a criminal offense under Dutch law, and a further commenter noted that the suit also named eyewear maker Luxottica and that the Ray-Ban branding received little attention.

**Tags**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#wearables`

---

<a id="item-tech-news-4"></a>
### [Backdoor in upstream anacron affects 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

A backdoor in upstream anacron, reported as present since December 2025, affects versions 2.3-46 through 2.3-53. Debian stable is unaffected because trixie ships 2.3-43, but Ubuntu 26.10 and Kali Linux did ship the affected package. Commenters note that Ubuntu 26.10 desktop installs anacron by default, as do 27.04 daily images and Debian testing live images, and that the backdoor reads a payload from /tmp; checking for 4096-byte files may miss it after execution because anacron adds mail headers, so one tester suggested searching /tmp/anacron-\* for a distinctive Message-ID instead.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler designed for machines that are not running continuously, which is why desktop and laptop package sets commonly include it. The malicious code was reportedly present in upstream releases 2.3-46 through 2.3-53 since December 2025, disguised as a hash-checking change, and allowed a matching payload to be run as root.

**「Exposure and detection」** Debian stable users are unaffected because trixie ships anacron 2.3-43, while Ubuntu 26.10 desktop \(where anacron is installed by default\), Kali, and Debian testing or sid images are exposed, according to commenters. For detection, one commenter reports that a simple search for 4096-byte files in /tmp will miss the payload because anacron adds mail headers that grow it to roughly 4,300 bytes, and suggests instead grepping /tmp for the Message-ID string the backdoor inserts, noting the log artifact may have been deleted.

**「Community discussion」** Commenters questioned why a large, low-value change to an old, stable package was merged, with one calling it troubling if it was rubber-stamped, while others puzzled over the target and why a /tmp payload would be limited to local privilege escalation. A tester reported that the payload grows to about 4,300 bytes after anacron adds mail headers, making the 4,096-byte check unreliable.

<details><summary>References</summary>
<ul>
<li><a href="https://seclists.org/">SecLists.Org Security Mailing List Archive</a></li>
<li><a href="https://freenode.net/">freenode</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#backdoor`, `#anacron`, `#Linux packaging`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash with 1M context](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash, a 220-billion-parameter Mixture-of-Experts model that activates 12 billion parameters per token and supports image-text input with a 1-million-token context window. Positioned for office work, front-end development, and computer operation, it is priced in line with Hy4 flash, and Tencent reports a 74.9% success rate on OSWorld 2.1, a 6.8-percentage-point improvement over Hy4 flash. The company also updated its flagship Hy4 to reduce overthinking and use fewer tokens at an unchanged price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash is the successor to Tencent&\#x27;s Hy4 flash: Horizon&\#x27;s November 26 digest reported that Tencent had open-sourced GGUF-quantized weights for the 224B-parameter Hy4 flash through its AngelSlim compression toolkit, including compressed variants said to run on a 64 GB Mac mini. The new model now builds on that earlier release with improved office, frontend-development, and computer-operation capabilities.

**「Deployment and verification impact」** Teams evaluating computer-use agents can now self-host Hy4.1 flash or call it at the same price as Hy4 flash, which lowers the cost of switching for workflows that need long document context or desktop automation. However, the 74.9% OSWorld 2.1 score is a vendor-reported figure on a benchmark of 108 long-horizon workflows, so developers should validate it on their own tasks before replacing Hy4 flash in production.

<details><summary>References</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/o0xxShVQX6g2UllrrEv1WQ">2026-11-26 — Tencent open-sources Hy4 flash GGUF weights, runs on 64 GB Mac mini</a></li>
<li><a href="https://snorkel.ai/osworld-2-1-long-horizon-computer-use-evaluation/">OSWorld 2 . 1 : Long-Horizon Computer - Use Benchmark | Snorkel AI</a></li>

</ul>
</details>

**Tags**: `#open-source models`, `#LLMs`, `#computer-use agents`, `#Mixture-of-Experts`, `#long context`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame shelves Hong Kong IPO and turns to JD.com after local-government funding squeeze](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

Reuters, citing about 20 people familiar with the matter, reports that Dreame has shelved its planned Hong Kong listing — an IPO targeted for 2027, after a prior valuation of roughly 70 billion yuan — and sought a rescue from JD.com once local-government fund approvals tightened. According to the report, the company shut down its satellite, carmaking and aviation units and cut staff from about 23,000 to 13,000 within four months.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame had publicly promoted an electric luxury car, including a Super Bowl ad, but in August 2026 it withdrew the carmaking project and called the decision a “proactive strategic choice,” Reuters reported. Its expansion relied heavily on local-government-backed investment funds—state-linked funds that coinvest in local projects—as an alternative funding source; Reuters says a June 2026 tightening in approvals for such funds cut off that support, setting up the later business closures and its turn to JD for relief.

**「Impact」** The retrenchment directly affects the roughly 10,000 employees who left in four months and the 23 local-government-backed funds among the 29 Sky Factory-linked vehicles that had pledged 14.2 billion yuan into Dreame&\#x27;s expansion, according to the Reuters account.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/chinese-vacuum-maker-dreame-winds-down-carmaking-project-state-media-reports-2026-08-26/">Chinese vacuum maker Dreame withdraws &#x27;Star Project&#x27; to ...</a></li>

</ul>
</details>

**Tags**: `#Dreame`, `#公司财务困境`, `#地方政府基金`, `#IPO暂停`, `#裁员与纾困`

---

