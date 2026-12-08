---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 53 items, 16 important content pieces were selected

---

**Technology News**
1. [TeamViewer fixes critical CVSS 10.0 client code-execution flaw](#item-tech-news-1) ⭐️ 8.0/10
2. [Android 17 runs in a browser tab via WebAssembly Linux kernel](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind open-sources Formal Papers with Lean 4 formalizations of 28,000 papers](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA Weighs AI Cryptography Limits; Google, OpenAI, Anthropic Pause Work](#item-tech-news-4) ⭐️ 8.0/10
5. [pnpm before 12.10.0 has CVSS 10 path traversal flaw](#item-tech-news-5) ⭐️ 8.0/10
6. [Unprivileged Linux Users Can Hijack TCP Ports in Some Configurations](#item-tech-news-6) ⭐️ 7.0/10
7. [Essay Argues AI Erodes Software Moats, Shifting Advantage to Trust and Service](#item-tech-news-7) ⭐️ 7.0/10
8. [LoRa link for an off-grid alpine hut, with ESP32-C3 and MQTT](#item-tech-news-8) ⭐️ 7.0/10
9. [Cohere releases Apache-2.0 Transcribe 2 speech-to-text models; Simon Willison builds live demo app](#item-tech-news-9) ⭐️ 7.0/10
10. [Dragos Canary-Token Test Finds AI Prompt Leaks and Stolen AWS Keys](#item-tech-news-10) ⭐️ 7.0/10
11. [Gurman: Apple Internally Discussed an App Store for AI Agents](#item-tech-news-11) ⭐️ 7.0/10
12. [Researchers claim Telegram audio-message RCE; fix reportedly released](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [Fed Expected to Raise Rates to 4%–4.25% Despite Weak Payrolls](#item-finance-news-1) ⭐️ 8.0/10
2. [Nasdaq Launches 23-Hour, Five-Day Trading Schedule](#item-finance-news-2) ⭐️ 7.0/10
3. [Tesla Ends Talks on Potential SpaceX Business Combination](#item-finance-news-3) ⭐️ 7.0/10
4. [China&\#x27;s Education Ministry Calls for Expanded Master&\#x27;s Admissions in 2027 Graduate Employment Notice](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [TeamViewer fixes critical CVSS 10.0 client code-execution flaw](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer has disclosed a critical CVSS 10.0 vulnerability chain in its clients that could allow an attacker to execute code over a network. Fixed versions are available for all supported platforms, and TeamViewer is strongly urging all users to update immediately; there is no indication that the vulnerability has been exploited.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Background」** TeamViewer is remote-access software that lets an outside party view and control a machine, so a flaw reachable over the network is significant even when the user takes no action. CVSS 10.0 is the maximum severity score, indicating the vendor&\#x27;s own assessment of the worst-case impact rather than evidence of active exploitation. TeamViewer&\#x27;s bulletin also pairs the client fixes with a server-side restriction, under which devices still running an affected version accept sessions only from partners they have connected with before, so new inbound connections wait until the client is updated.

**「Impact」** Until an affected device is updated, TeamViewer&\#x27;s server-side protection will let it accept connections only from partners that have connected to it before, blocking new inbound support sessions to that device.

**「Community Discussion」** Commenters focused on reducing exposure: one said they prefer browser-based versions of TeamViewer and other remote-meeting tools over installed apps, while another asked for a client-only mode analogous to SSH&\#x27;s client/server split so a machine could provide support without accepting inbound access.

**Tags**: `#security vulnerability`, `#TeamViewer`, `#remote access`, `#CVSS 10`, `#patching`

---

<a id="item-tech-news-2"></a>
### [Android 17 runs in a browser tab via WebAssembly Linux kernel](https://wasmdroid.dev/) ⭐️ 8.0/10

A project called unkernel is demonstrating Android 17 running inside a browser tab on Linux by compiling a Linux kernel to WebAssembly. The demo drew significant Hacker News attention, but commenters report practical limits: a 1.2GB download, a free daily limit that pauses access until 00:00, and failure on at least one NVIDIA GTX 1650 system.

hackernews · lucamark · Dec 7, 09:06 · [Discussion](https://news.ycombinator.com/item?id=50792971)

**「How a Linux kernel runs in a browser tab」** unkernel compiles a real Linux kernel directly to WebAssembly rather than emulating a full machine, and user programs run on kwemu, an aarch64 CPU written in Zig and linked into the kernel itself. Because kwemu walks the kernel&\#x27;s own page tables, memory management stays in real Linux code, which is what lets an Android 17 image boot inside a browser tab without a native hypervisor.

**「Impact」** Users trying the demo need to download about 1.2GB and may be blocked after the free daily limit; the reported failure on an NVIDIA GTX 1650 suggests GPU and hardware compatibility is a practical constraint.

**「Community discussion」** Commenters were impressed enough that one ran Android in a browser on an Android phone, while others hit the download size, daily limit, and an NVIDIA GTX 1650 failure. One commenter also questioned why the Linux kernel build system still lacks an ARCH=wasm target.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings / unkernel : A real Linux kernel , compiled to...</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Android`, `#browser`, `#virtualization`, `#Linux`

---

<a id="item-tech-news-3"></a>
### [DeepMind open-sources Formal Papers with Lean 4 formalizations of 28,000 papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of AI-generated Lean 4 formalizations of nearly 28,000 mathematics and computer-science papers across 43 repositories. The formalizations are checked by the Lean 4 kernel, but 1,109 papers are flagged as having key conclusions falsified. DeepMind expects some of those flagged entries to contain errors, with theorem statements potentially diverging from the original papers.

telegram · zaihuapd · Dec 7, 00:19

**「Context: Lean 4 and PaperLib」** Lean 4 is a proof assistant whose kernel machine-checks formal proofs, so a passing formalization verifies the Lean statement and proof rather than the fidelity of that statement to the original paper. Formal Papers is built on PaperLib, a shared library of reusable Lean definitions, structures, and theorems, and it publishes source-to-Lean statement comparisons with axiom transparency.

**「Verification Burden Falls on Reusers」** Because the corpus is AI-generated and the project itself labels it experimental and warns readers to &quot;expect mistakes,&quot; researchers reusing a formalization cannot treat Lean 4 kernel acceptance as evidence that the theorem matches the original paper — the 1,109 entries flagged as having key conclusions falsified or potentially misstated are the most immediate set requiring manual comparison with the source. Anyone building on PaperLib should check informal-to-formal statement faithfulness, including cited megatheorems, before relying on a result.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://google-deepmind.github.io/formal-papers/">Formal Papers — Lean 4 Formalizations of Research Mathematics</a></li>
<li>Formal Papers — Lean 4 Formalizations of Research Mathematics</li>

</ul>
</details>

**Tags**: `#Lean 4`, `#formal verification`, `#AI for mathematics`, `#open-source dataset`, `#DeepMind`

---

<a id="item-tech-news-4"></a>
### [NSA Weighs AI Cryptography Limits; Google, OpenAI, Anthropic Pause Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported that the U.S. National Security Agency is weighing restrictions on AI-powered cryptography research, including security-clearance requirements for researchers and priority NSA access to major code-breaking findings. Google, OpenAI and Anthropic have paused such work at the NSA&\#x27;s request, according to the report, which cites two people familiar with the matter. The measures are under consideration, not finalized; Reuters said clearance rules would amount to the strictest U.S. cryptography restrictions since the 1990s. OpenAI and Anthropic said on Saturday that slowing legitimate research would not prevent adversaries from making similar discoveries.

telegram · zaihuapd · Dec 7, 01:24

**「Background」** The reported pause follows public cryptanalytic claims by the same labs: Horizon&\#x27;s December 6 digest reported that Anthropic and OpenAI said their researchers had separately found weaknesses in some of the cryptography protecting the internet while testing unreleased models, describing the flaws as residing in long-existing mathematics, not affecting NIST&\#x27;s post-quantum standards, and not an immediate threat to the public. Two days earlier, Horizon&\#x27;s December 4 digest reported that Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle had jointly endorsed faster adoption of NIST post-quantum algorithms, issued alongside a December 1 NSA cybersecurity advisory urging National Security System operators to migrate immediately.

**「Impact」** For the three labs, cryptography research is now paused pending clarity from the NSA. If security-clearance requirements are adopted, work on AI-assisted cryptanalysis would be confined to cleared researchers, with the NSA receiving priority access to major findings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">2026-12-06 — Anthropic and OpenAI report pre-existing cryptography weaknesses found during model testing</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Eight tech firms urge faster NIST post-quantum migration</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#national security`, `#research restrictions`, `#industry news`

---

<a id="item-tech-news-5"></a>
### [pnpm before 12.10.0 has CVSS 10 path traversal flaw](https://www.rapid7.com/db/vulnerabilities/cve-2026-145650/) ⭐️ 8.0/10

Rapid7&\#x27;s vulnerability database added CVE-2026-145650 on December 6, covering a path traversal flaw in pnpm versions 12.0.0 through releases before 12.10.0, rated CVSS 10.0. The bug triggers when the \`enable-global-virtual-store\` option is enabled: a malicious dependency can use a crafted version string to write files outside the global virtual store directory and overwrite git hooks to execute code. The entry is a brief database record rather than an independent technical analysis, so the precise exploitation preconditions beyond that option are not detailed in the source. Users on affected versions are expected to move to 12.10.0.

telegram · zaihuapd · Dec 7, 06:48

**「Background」** The path traversal is conditional: a CVE listing says it applies when \`enable-global-virtual-store\` is enabled or \`virtualStoreType\` is set to \`global\`. VulnCheck also lists a proof-of-concept exploit for CVE-2026-145650, indicating that public exploit details exist.

**「Impact」** Because the write lands outside the store and targets git hooks, the payload can run on later git operations rather than only during package installation, so installing a single untrusted dependency can compromise a developer machine or CI runner that has the global virtual store enabled. Mitigation supported by the record is upgrading to pnpm 12.10.0 or, where that is not yet possible, not enabling \`enable-global-virtual-store\`.

<details><summary>References</summary>
<ul>
<li><a href="https://dbu.gs/vulnerability/PT-2026-169729">CVE - 2026 - 145650 — Remote Code Execution in Pnpm | dbugs</a></li>
<li><a href="https://sploitus.com/exploit?id=CVE-2026-145650">VulnCheck — PoC exploit for CVE - 2026 - 145650 | Sploitus</a></li>

</ul>
</details>

**Tags**: `#pnpm`, `#vulnerability`, `#supply-chain-security`, `#path-traversal`, `#remote-code-execution`

---

<a id="item-tech-news-6"></a>
### [Unprivileged Linux Users Can Hijack TCP Ports in Some Configurations](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 7.0/10

A Linux kernel networking flaw, reported to affect kernels since version 4.11, lets an unprivileged local user hijack a TCP port in some configurations, according to the oss-security disclosure and the author&\#x27;s writeup. Exposure is conditional: commenters note that systems are not vulnerable if the legitimate service also supports IPv6, or if anything besides the port already being in use would prevent the attacker from binding it — in particular the privilege check on ports below 1024, which the proof-of-concept reports it cannot reach. A fixed kernel is available, though one commenter said the relevant changelog entry is very terse. The issue is a local attack requiring an existing foothold rather than a remote entry vector.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Background」** The bug is tracked as CVE-2026-143532 and involves TCP&\#x27;s SO\_REUSEPORT bind cache. In the FASTREUSEPORT\_STRICT state, inet\_csk\_get\_port\(\) could skip the normal bind-conflict check when sk\_reuseport\_match\(\) found the new socket&\#x27;s address covered by the socket cached in tb-&gt;fast\_\*, allowing a conflicting socket to be admitted.

**「Impact」** Operators of shared machines such as bastion or jump boxes should patch, since a user who already has a shell could take over a port there; one commenter suggested auditd rules as a way to catch the behavior, though no detection rule was confirmed to work. Services that also listen on IPv6, and service ports below 1024, are described as not exposed under the conditions discussed.

**「Community Discussion」** Commenters generally agreed the flaw is limited: josephcsible argued it &quot;doesn&\#x27;t seem that bad&quot; because IPv6-capable services and the privileged-port check close the hole, and pelzatessa reported the test script returning &quot;port 21 is a privileged port, which this does not reach.&quot; Bender, who had already updated to a fixed kernel, said the main risk is shared systems like bastion or jump boxes once an attacker has a shell, and noted the changelog is terse.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-143532">CVE-2026-143532 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#TCP ports`, `#local exploitation`, `#oss-security`

---

<a id="item-tech-news-7"></a>
### [Essay Argues AI Erodes Software Moats, Shifting Advantage to Trust and Service](https://matduggan.com/so-all-software-is-free-as-in-money-now/) ⭐️ 7.0/10

An opinion essay discussed on Hacker News argues that AI-era software economics are eroding traditional moats, shifting competitive advantage toward trust, service, and operational difficulty rather than code alone. No specific product, version, pricing change, or measured result is reported; the item is an argument, and no primary source text was supplied. The supplied analysis frames the piece as industry analysis rather than a technical breakthrough or announcement.

hackernews · self · Dec 7, 08:43 · [Discussion](https://news.ycombinator.com/item?id=50792816)

**「Background」** The debate turns on the idea of a software moat: the durable advantage—proprietary code, switching costs, distribution, or customer trust—that lets a vendor charge for something customers cannot easily replace. Commenters argue that AI code generation is lowering the cost of reproducing functionality, so the defensible advantage shifts toward service, trust, and operational difficulty rather than the code itself.

**「Community discussion」** Commenters offered competing definitions of the real moat: one argued it is accumulated goodwill and customer trust, another said it is ongoing service and maintenance, and another said it is difficulty—now less about writing code and more about acquiring users. A separate commenter reported that LightCraft’s masking tools worked poorly and argued that proprietary, non-generative image-manipulation algorithms may still be a moat.

<details><summary>References</summary>
<ul>
<li>So All Software Is Free as in Money Now? AI Era… · AGI Hunt</li>

</ul>
</details>

**Tags**: `#software economics`, `#AI disruption`, `#SaaS`, `#moats`, `#industry analysis`

---

<a id="item-tech-news-8"></a>
### [LoRa link for an off-grid alpine hut, with ESP32-C3 and MQTT](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

A practitioner&\#x27;s write-up documents an off-grid LoRa link for an alpine hut, pairing LoRa with an ESP32-C3 Super Mini and a small OLED display to communicate over several kilometers and send data to an MQTT broker for dashboard use. The account is a hands-on engineering case study rather than a product announcement, and the available material does not provide independent range measurements, power-budget figures, or cost details.

hackernews · quintussss · Dec 7, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50793627)

**「LoRa versus LoRaWAN, and why off-grid sites need both」** LoRa is a sub-GHz chirp spread-spectrum radio technique that trades data rate for range and very low power consumption, so a node can send small payloads over kilometers without a cellular subscription. LoRaWAN is the network layer built on top of it: devices broadcast to whatever gateway hears them, and that gateway forwards the packet to a network server such as The Things Network, which is why coverage depends on gateway density rather than on a link between two specific endpoints. An off-grid alpine hut combines the hard cases for both — no mains power or wired backhaul at the site, and terrain that blocks the cellular coverage a conventional connected installation would assume.

**「Practical impact」** For anyone copying this build, the radio link is not the whole system: the hut still needs a gateway and backhaul to get data to an MQTT broker, and public LoRaWAN coverage should be verified rather than assumed—a TTN user in the thread reports that even near Munich some messages arrive only via distant gateways. Satellite LoRa operators such as Lacuna Space offer an alternative backhaul path, but the source does not establish coverage or cost for this site.

**「Community discussion」** Commenters debated whether LoRa is the right tool: one The Things Network user reported that in the Munich area LoRaWAN messages sometimes arrive only through distant gateways, while another asked whether line-of-sight from the hut to a town would also make cellular service viable. A third commenter pointed to Lacuna Space&\#x27;s satellite constellation as an alternative for low-power LoRa nodes.

<details><summary>References</summary>
<ul>
<li><a href="https://hubble.com/community/comparisons/lacuna-space-vs-plan-s-vs-echostar-comparing-satellite-lora-operators/">Lacuna Space vs Plan-S vs EchoStar: Comparing Satellite LoRa ...</a></li>

</ul>
</details>

**Tags**: `#LoRa`, `#LoRaWAN`, `#off-grid networking`, `#wireless communication`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [Cohere releases Apache-2.0 Transcribe 2 speech-to-text models; Simon Willison builds live demo app](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released its Transcribe 2 speech-to-text family on December 7, 2026: a full-sized model \(4.32GB on Hugging Face\) and a &quot;nano&quot; variant \(933MB\), both under the Apache 2.0 license. Willison reports the models score well on the Hugging Face OpenASR leaderboard, and Cohere is hosting a live demo Space. Simon Willison built a web app at simonw/cohere-transcribe-ui that transcribes uploaded audio, microphone recordings, or both models side by side, running locally on Apple&\#x27;s MPS backend. Live transcription is not a native model capability: the app detects short pauses, re-processes the growing audio clip up to a 20-second cap, and sometimes revises earlier words as more context arrives.

rss · Simon Willison · Dec 7, 21:46

**「Background」** Cohere&\#x27;s earlier Transcribe announcement introduced an open-source speech-recognition model, so Transcribe 2 is an update to an existing ASR line rather than a new product category. The Hugging Face model card describes Transcribe 2 as a dedicated ASR model and points to the Open ASR Leaderboard, the public benchmark the source uses to characterize the new models&\#x27; transcription accuracy.

**「Deployment impact」** Developers can self-host a 2B-parameter, 14-language model or a 933 MB Nano under Apache 2.0, making local or offline transcription feasible without a cloud API. The catch is that live transcription is not a native model feature: Willison’s app implements it by detecting pauses, re-processing growing audio chunks capped at 20 seconds, and correcting earlier words when more context arrives, so streaming UX remains integration work.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 . 0 · Hugging Face</a></li>
<li><a href="https://cohere.com/blog/transcribe">Cohere Transcribe : Open -Source Speech Recognition | Cohere</a></li>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open -Weight Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#Cohere`, `#open source models`, `#AI tooling`, `#live transcription`

---

<a id="item-tech-news-10"></a>
### [Dragos Canary-Token Test Finds AI Prompt Leaks and Stolen AWS Keys](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) ⭐️ 7.0/10

Security firm Dragos says it seeded unique, trackable canary-token secrets into nearly two million AI prompts sent to AI providers and then traced where those secrets surfaced, according to a blog post by chief research officer Moore published Thursday. The company reports prompt leakage, prompt theft and credential compromise, and says parties tied to the hacking of three providers tested each harvested key — in some cases within hours of seeding — and used the stolen bait keys tens of thousands of times in AWS API calls. According to the post, those actors searched S3 buckets, secrets managers and parameter stores for further credentials, tried to enable hosted models in AWS Bedrock, and added their own IAM users to maintain access. These findings are Dragos&\#x27;s own account; the item does not name the affected providers or offer independent verification.

reddit · r/LocalLLaMA · Separate-Forever-447 · Dec 7, 17:53 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yf9q51/ai_routers_prompts_with_unique_trackable_secrets/)

**「Background」** Canary tokens are decoy credentials or tracking links that are unique by design; when they surface in logs, API calls, or third-party systems, they show where data traveled. Dragos used this approach by seeding close to two million test prompts with canary AWS keys and tracking links across mainstream AI APIs and router platforms, then tracing where those markers appeared.

**「Impact」** For teams that put credentials or customer data into third-party AI services, the reported AWS abuse shows a leaked key in a prompt can become live cloud access rather than a contained disclosure. Such keys should be scoped to least privilege, rotated, and kept out of prompts, and provider logging and retention terms should be checked. Because the three providers are not identified in the published account, readers cannot yet determine from it whether their own AI vendor was affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens">AI Supply Chain Security: What Canary Tokens Found - Dragos</a></li>
<li><a href="https://www.leoknox.me/focus/dragos-ai-canary-tokens/">2 million decoy prompts tested: AI routers and hosting... | Leo Knox</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#supply chain security`, `#prompt leakage`, `#canary tokens`, `#cloud security`

---

<a id="item-tech-news-11"></a>
### [Gurman: Apple Internally Discussed an App Store for AI Agents](https://www.iclarified.com/104130/apple-considers-an-app-store-for-ai-agents-gurman) ⭐️ 7.0/10

Bloomberg&\#x27;s Mark Gurman reported on Dec. 6 that Apple has internally discussed an App Store for AI agents, with one proposal automatically installing companion agents when users download iPhone apps, similar to today&\#x27;s iMessage extensions. He also said iOS 27 contains a hidden mechanism that adds Siri extensions such as &quot;Ask ChatGPT&quot; when apps are installed; Apple can remotely disable extensions through configuration updates, and ChatGPT is currently the only whitelisted extension, according to the report. Gurman said bundling agents with apps would let Apple preserve its existing App Store business model, which he estimates generates more than $20 billion a year, as a shift away from conventional apps could put some of that revenue at risk. The report describes internal discussions, not a confirmed product, announcement, or timeline.

telegram · zaihuapd · Dec 7, 02:01

**「Background」** Apple’s App Store model relies on apps distributing add-on components; Gurman’s report compares a bundled AI agent to an app shipping an iMessage extension today. The report also says iOS 27 contains a hidden Siri-extension mechanism that can add services such as “Ask ChatGPT” at install time, with Apple able to block extensions remotely and ChatGPT currently the only whitelisted service.

**「Impact」** For third-party agent developers, the discussed model would make the iPhone app—not a standalone agent listing—the distribution unit, with Apple retaining control over which Siri extensions run: the report says extensions can be remotely blocked through configuration updates and that only ChatGPT is currently whitelisted. That creates a gatekeeping and compatibility concern for anyone planning an iOS 27 agent, though Apple has not confirmed any product or policy.

**Tags**: `#Apple`, `#AI agents`, `#App Store`, `#Siri`, `#tech industry`

---

<a id="item-tech-news-12"></a>
### [Researchers claim Telegram audio-message RCE; fix reportedly released](https://x.com/k_firsov/status/2129867812432732298) ⭐️ 7.0/10

On December 7, FearsOff co-founder and CTO Kirill Firsov and researcher h4x0r\_dz claimed a high-severity remote code execution flaw in Telegram clients: a crafted audio message runs malicious code after the user taps play, and a macOS demo launched the system calculator. The researchers said the flaw affects iOS, Android, and desktop clients and that Telegram&\#x27;s security team confirmed a fix had been released. They have not published a CVE ID, affected version ranges, or root-cause details, and they said the bug may involve FFmpeg; they advised users to update to the latest version. The claim has not been independently confirmed in the supplied material.

telegram · zaihuapd · Dec 7, 11:11

**「Background」** Coverage of the disclosure ties the reported flaw to FFmpeg, the open-source multimedia library Telegram uses to process audio and video. Because the malicious payload is a voice message, the exposure begins when the recipient taps Play and the client decodes the received audio, according to the researchers&\#x27; account.

**「Patch status and what users can verify」** According to Telegram founder Pavel Durov, the flaw has been patched, so the concrete action for iOS, Android, and desktop users is to install the latest client update. Because no CVE identifier, affected version range, or root cause has been published, users and administrators cannot confirm from a version number whether a given install is fixed, and no workaround other than avoiding playback of untrusted audio has been documented.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/telegram-voice-message-flaw/">Telegram Voice Message Flaw Lets Attackers Hack Devices with One...</a></li>
<li><a href="https://theunum.io/en/news/read/vulnerability-found-telegram-allowed-hacking-devices-via-voice-messages">A Vulnerability Found in Telegram Allowed Hacking Devices</a></li>
<li>Critical Telegram voice message flaw hits iOS, Android, Mac</li>
<li>Telegram&#x27;s Pavel Durov says voice message flaw has been patched</li>

</ul>
</details>

**Tags**: `#Telegram`, `#remote code execution`, `#security vulnerability`, `#FFmpeg`, `#patch`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Expected to Raise Rates to 4%–4.25% Despite Weak Payrolls](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

Markets expect the Federal Reserve to raise its benchmark rate by a quarter percentage point this week to a range of 4%–4.25%, even as November payrolls fell by 6,000 and October inflation was 3.8%.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The Fed is weighing its dual mandate of stable prices and full employment as inflation remains above its 2% target and job growth has slowed.

**「Impact」** Further rate increases would most directly affect housing-related borrowers, according to JPMorgan Asset Management&\#x27;s David Kelly, who said the impact of higher borrowing costs is concentrated in a housing market already “in the doldrums.”

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#labor market`, `#US economy`

---

<a id="item-finance-news-2"></a>
### [Nasdaq Launches 23-Hour, Five-Day Trading Schedule](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq has launched a 23-hour trading day across five days a week, leaving a one-hour daily maintenance pause from 09:00 to 10:00 Beijing time, according to a company newsroom post cited by a Telegram channel.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** The change extends a broader shift away from traditional daytime trading: NYSE Arca was also set to start 23/5 trading at 9 p.m. ET on Sunday, and some brokers already offered overnight sessions.

**「Impact」** Investors, particularly those in Asia, gain near-continuous access to Nasdaq-listed US equities, with the extended session overlapping part of the A-share trading day.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html">U.S. stock exchanges begin 23 / 5 trading , moving ever closer to...</a></li>
<li><a href="https://omen.trade/blog/history-of-trading-hours">From Candlelight to Always On: A History of Trading Hours and the...</a></li>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>

</ul>
</details>

**Tags**: `#Nasdaq`, `#trading hours`, `#market structure`, `#US equities`, `#A-shares`

---

<a id="item-finance-news-3"></a>
### [Tesla Ends Talks on Potential SpaceX Business Combination](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

Tesla disclosed in a Dec. 7 filing with the U.S. Securities and Exchange Commission that it ended talks over a potential business combination with SpaceX after the companies failed to agree on valuation and other deal terms; the board&\#x27;s special committee was dissolved and its advisers stopped work, according to the filing.

telegram · zaihuapd · Dec 7, 12:22

**「Background」** The termination came after Tesla’s board formed a special committee to explore deepening ties with SpaceX, including a possible business combination, and both sides set up committees to negotiate terms.

**「Market impact」** Tesla investors were immediately affected: the stock fell 10.36% in regular trading on Monday after the announcement, according to one report.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm">tsla-20261207 - SEC.gov</a></li>
<li><a href="https://www.cnbc.com/2026/12/07/spacex-and-tesla-terminate-merger-talks.html">SpaceX and Tesla terminate merger talks after valuation clash</a></li>
<li>SpaceX and Tesla terminate merger talks after valuation clash</li>

</ul>
</details>

**Tags**: `#Tesla`, `#SpaceX`, `#M&amp;A`, `#SEC filing`, `#corporate governance`

---

<a id="item-finance-news-4"></a>
### [China&\#x27;s Education Ministry Calls for Expanded Master&\#x27;s Admissions in 2027 Graduate Employment Notice](https://m.bjnews.com.cn/detail/1796627789168006.html) ⭐️ 7.0/10

China&\#x27;s Ministry of Education issued a notice on employment for 2027 college graduates that calls for expanding master&\#x27;s degree admissions and for adding AI &quot;micro-majors&quot; and vocational training courses. The notice also sets timelines: master&\#x27;s exam results to be published by end of January, top-up degree exams completed by end of April, and second-bachelor&\#x27;s admissions by end of July; it gives no target figure for the admissions expansion.

telegram · zaihuapd · Dec 7, 14:08

**「Background」** The notice is the Ministry of Education’s directive to provincial education departments and universities for the 2027 graduating cohort, setting both job-placement tasks and pathways for students to continue into further study.

**「Who is affected」** The policy directly affects 2027 graduates weighing further study and universities, which are directed to expand master&\#x27;s admissions and add AI micro-major and training-course sites.

<details><summary>References</summary>
<ul>
<li><a href="https://www.moe.gov.cn/srcsite/A15/s3265/202612/t20261207_1461218.html">教育部关于做好2027届全国普通高校毕业生就业工作的通知 - 中华人民共...</a></li>
<li><a href="https://news.cctv.com/2026/12/07/ARTI78ge1us1VEgB7KhlCl1E261207.shtml">教育部部署做好2027届全国普通高校毕业生就业工作_新闻频道_央视网 (c...</a></li>

</ul>
</details>

**Tags**: `#education policy`, `#graduate admissions`, `#employment`, `#China`, `#AI education`

---