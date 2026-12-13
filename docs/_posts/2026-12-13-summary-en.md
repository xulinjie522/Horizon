---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 36 items, 9 important content pieces were selected

---

**Technology News**
1. [OpenAI preprint claims abc conjecture proof with Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi flaws enable WPA2/WPA3 bypass, WPA3 key recovery](#item-tech-news-2) ⭐️ 8.0/10
3. [Blogger uses GPU image matching to find reused figures in Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10
4. [SemiAnalysis Asks Whether Labor Can Support 2027 Datacenter Buildout](#item-tech-news-4) ⭐️ 7.0/10
5. [TRACE Act Proposal Could Require Phone Numbers for Qwen Downloads](#item-tech-news-5) ⭐️ 7.0/10
6. [Researcher Publicly Discloses Hotd0g iOS Sandbox-Escape Claim](#item-tech-news-6) ⭐️ 7.0/10
7. [Mozilla flags SECOM over 1.01 million certificates with predictable serials](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Software Bugs Are Socially Constructed](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [Huawei&\#x27;s Xu Zhijun says 2026 revenue may top 1 trillion yuan as Ascend shipments pass one million](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

Number theorists and formal-verification researchers have a new OpenAI preprint, dated December 11, 2026, claiming a proof of the abc conjecture; commenters cite a Lean formalization in the same repository and estimate it at roughly 100,000 lines total, about 27,000 for abc and 70,000 for transcendence, excluding mathlib. The claim has not been independently verified or peer-reviewed in the supplied material, and the line counts are community reports. Discussion also connects the release to claimed proofs of the extended Riemann hypothesis and to earlier work by Levent Alpöge, but those links are not confirmed by the item.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** Horizon&\#x27;s November 21 digest reported that Levent Alpöge had posted a note claiming a Claude-assisted proof of the Generalized Riemann Hypothesis, formalized without assumptions, with no independent verification; the following day&\#x27;s digest reported a Lean Prover Community blog post presenting a Lean formal verification of the Riemann Hypothesis. The current preprint&\#x27;s claim to settle the abc conjecture and also the Extended Riemann Hypothesis therefore arrives alongside, but separately from, those earlier unverified claims, which commenters reference when asking why Alpöge&\#x27;s results were pre-announced rather than released.

**「Impact」** The cited Lean development excludes mathlib, so anyone evaluating it should check the external dependencies and build it themselves before treating the formalization as a verified proof.

**「Community discussion」** Commenters disagreed about priority and disclosure around the claimed result: one said the release appears to include an extended Riemann hypothesis proof distinct from Levent Alpöge&\#x27;s earlier GRH proof, while another asked why Alpöge had preannounced a solution without releasing it. These are community opinions and reports, not independent confirmation of the preprint&\#x27;s claims.

<details><summary>References</summary>
<ul>
<li><a href="https://leanprover-community.github.io/blog/posts/riemann-hypothesis/">2026-11-22 — Lean post presents Riemann Hypothesis formal verification</a></li>
<li><a href="https://alpo.ge/remark.pdf">2026-11-21 — Levent Alpöge claims Claude-assisted proof of Generalized Riemann Hypothesis</a></li>

</ul>
</details>

**Tags**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for mathematics`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [MediaTek mt\_wifi flaws enable WPA2/WPA3 bypass, WPA3 key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany reported on December 12 that flaws in MediaTek&\#x27;s mt\_wifi access-point driver let him join WPA2 and WPA3 networks without a password on a GL.iNet GL-MT6000 router. He also said an attacker could recover WPA3 session keys or trigger a router reboot before authentication, and that every firmware version he checked remained unfixed. The findings were disclosed on the oss-security mailing list; they are the researcher&\#x27;s claims, and the supplied report does not identify all affected models or a patch.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Why the mt\_wifi driver matters」** MediaTek&\#x27;s mt\_wifi is a proprietary access-point driver that differs from the upstream mt76 driver: according to the oss-security disclosure, it does not use hostapd at all, instead running authentication, the 4-way handshake, SAE and WPS inside the kernel. The reported flaws were exercised over the air against the researcher&\#x27;s own GL.iNet GL-MT6000 on firmware 4.11.4 \(mt\_wifi 7.6.7.1\) from a device that did not know the Wi-Fi password.

**「Exposure for affected APs」** For the confirmed vulnerable combination—a GL.iNet GL-MT6000 running firmware 4.11.4 with mt\_wifi 7.6.7.1—WPA2/WPA3 passwords do not stop a nearby unauthenticated attacker from joining the network, recovering WPA3 session keys, or triggering a pre-auth reboot. The researcher reported no fix in the firmware he checked, so owners should treat the AP as untrusted until a vendor patch is available and verified; other MediaTek-based models and firmware versions were not confirmed in this test.

**「Community discussion」** Commenters emphasized MediaTek&\#x27;s ubiquity in consumer routers and OpenWrt hardware, while one asked whether the affected driver also ships in prosumer lines such as UniFi, TP-Link Omada, Firewalla, and MikroTik. Another commenter pointed to an older WPS authentication bypass that remained exploitable even when WPS was disabled, as a caution that configuration alone may not protect devices.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>

</ul>
</details>

**Tags**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [Blogger uses GPU image matching to find reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer&\#x27;s personal blog reports using GPU-based image analysis to search for duplicated image regions across Alzheimer&\#x27;s research papers, flagging figures that appear to be reused between publications. As quoted in the Hacker News thread, the approach matches every image region against every other region from the same researcher, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion. The work is an individual blog analysis rather than a peer-reviewed audit, and the supplied material does not include counts of flagged papers or figures, so the scale of the findings remains unverified.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Earlier image-manipulation controversy」** The push for automated image screening follows a 2022 research-integrity controversy over a 2006 Nature study on amyloid-beta assembly in Alzheimer&\#x27;s disease. An independent researcher alleged that images in the paper had been manipulated; the journal issued an expression of concern, and the case became a prominent example of how image forensics can affect a research field.

**「Impact」** Researchers whose published figures can be matched this way face retrospective scrutiny of work that previously depended on manual, ad hoc inspection. The method&\#x27;s reach is also bounded by what is available to scan: commenter fc417fc802 notes that retracted papers lose their figure files and that many NIH author manuscripts never had them, leaving gaps in any automated audit built on published image files.

**「Community Discussion」** Commenter nswizzle31, self-described as an Alzheimer&\#x27;s researcher with an h-index of 35, disputed the frequent Hacker News claim that a small number of falsified papers sent the field down a dead-end amyloid path, arguing that amyloid&\#x27;s role as driver and cause is among the most replicated findings in medicine. Other commenters welcomed wider screening — zmmmmm predicted automated checks will eventually expose researchers who published questionable findings — while archermarks said the post&\#x27;s AI-assisted prose made valuable work a slog to read, and codeulike linked two earlier Hacker News threads on image reuse in Alzheimer&\#x27;s papers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/content/article/potential-fabrication-research-images-threatens-key-theory-alzheimers-disease">Potential fabrication in research images threatens key theory ...</a></li>
<li><a href="https://www.bmj.com/content/378/bmj.o2041">Alzheimer’s: Alleged image manipulation in seminal paper ...</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#image-forensics`, `#ai-for-science`, `#gpu-computing`, `#alzheimers-research`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis Asks Whether Labor Can Support 2027 Datacenter Buildout](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 7.0/10

SemiAnalysis published an analysis asking whether US labor availability can support the datacenter construction buildout it expects to inflect in 2027, with critical IT capacity projected to rise from 39 GW at the end of 2025 to 269 GW by 2030. The excerpt identifies modularization—factory-integrated racks and power equipment—as a way to cut on-site man-hours and reliance on scarce local trades, citing xAI’s build with roughly 2–3x fewer peak workers than peers. The supplied excerpt is truncated and does not state the analysis’s final conclusion on whether labor will be a binding constraint.

rss · Semianalysis · Dec 12, 08:22

**「Prior SemiAnalysis forecasts and the modularization trend」** The analysis builds on SemiAnalysis&\#x27;s earlier forecast that 2027 is the year US datacenter construction activity inflects, with the 2028–29 pipeline shaping up as the largest construction wave the industry has attempted. The firm&\#x27;s Industrials Model projects US critical IT capacity rising from 39 GW at the end of 2025 to 269 GW by 2030. Its earlier &quot;LEGO Datacenters&quot; work examined modularization—moving construction from the field into the factory—as a way to cut on-site man-hours, rely less on scarce local trades, and avoid the logistics of importing and housing thousands of workers.

**「Modular builds cut onsite labor demand」** Datacenter developers are responding to scarce construction labor by moving work off-site: SemiAnalysis reports operators are adopting prefabricated modules and factory-integrated racks and power equipment to cut onsite man-hours and reliance on scarce local trades, with xAI building at roughly 2–3x fewer peak workers than peers. For project planners, that makes factory capacity, module transport, and site assembly—not just local headcount—the constraints to plan around.

**Tags**: `#datacenters`, `#AI infrastructure`, `#labor shortage`, `#construction`, `#industry analysis`

---

<a id="item-tech-news-5"></a>
### [TRACE Act Proposal Could Require Phone Numbers for Qwen Downloads](https://maccus.fr/en/trace-act-open-weight-models/) ⭐️ 7.0/10

A U.S. House bill called the TRACE Act would require Hugging Face and GitHub to collect names and phone numbers before users download covered Chinese open-weight models, including quantized copies, according to the supplied account. The proposal is described as affecting downloads of models such as Qwen, not as an enacted requirement. The source does not establish the bill&\#x27;s current status, scope, or enforcement details.

reddit · r/LocalLLaMA · mawcopolow · Dec 12, 08:10 · [Discussion](https://www.reddit.com/r/LocalLLaMA/comments/1yiyudc/trace_act_could_demand_your_phone_number_for_a/)

**「Background」** Horizon&\#x27;s December 11 digest reported that a bipartisan group of U.S. lawmakers introduced the TRACE Act on December 9, a draft bill that would require hosting platforms such as GitHub and Hugging Face to verify and register the identities of users who upload or download certain AI models, agents, and hacking tools tied to &quot;countries of concern&quot; or to capability thresholds set by the Commerce Department. The models in question are distributed as open weights: Horizon&\#x27;s December 5 digest reported that the Qwen team published Qwen4-35B-A3B under Apache 2.0 on ModelScope and Hugging Face, with a quantized version said to run on a single GPU. That distribution model is what puts the verification requirement at the download step rather than at an API call.

**「Impact」** If enacted as described, downloading a covered model through Hugging Face or GitHub would become an identity-linked step requiring a name and phone number, including for quantized copies. Developers and platforms would need to account for that collection step in model distribution and access workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">2026-12-11 — US bipartisan TRACE Act would impose KYC checks on open-source AI platforms</a></li>
<li><a href="https://mp.weixin.qq.com/s/Mbuj_B5_cB-M-ZEtW_3_Ug">2026-12-05 — Qwen team open-sources Qwen4-35B-A3B multimodal MoE model</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#open-weight models`, `#privacy`, `#open source`, `#Qwen`

---

<a id="item-tech-news-6"></a>
### [Researcher Publicly Discloses Hotd0g iOS Sandbox-Escape Claim](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

Security researcher lostfnm published Hotd0g on GitHub on December 11, alleging an iOS sandbox escape that lets an app read and write some data belonging to other apps. The post claims the flaw affects iOS 15.0 through 27.3 RC and that Apple was notified on July 24, 2026, but had not fixed it at disclosure. The claims are not independently verified in the supplied material, and no patch or Apple response is included.

telegram · zaihuapd · Dec 12, 01:13

**「Background」** iOS normally confines apps to a sandbox, so each app can read and write only its own container and resources the user has explicitly authorized. A sandbox escape matters because it would let one app reach some data that iOS otherwise isolates from it; the researcher says Apple was notified in July 2026 and that the flaw remained unfixed when it was published.

**「Impact」** For users on the claimed affected versions, no vendor update was available to close the issue at disclosure; security teams should treat the scope and exploitability as unconfirmed until Apple or independent researchers validate them.

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#mobile security`, `#Apple`

---

<a id="item-tech-news-7"></a>
### [Mozilla flags SECOM over 1.01 million certificates with predictable serials](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla flagged Japan’s SECOM Trust Systems after a third-party researcher found that part of its issuance environment seeded certificate serial-number generation with startup time, producing weakly randomized, reproducible serial numbers for about 1.01 million certificates. Mozilla reported the issue in Bugzilla on October 30, 2026; SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are unaffected. As of November 30, 143,179 affected certificates remained valid.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** A certificate serial number is an identifier assigned by the issuing CA; when the generator that produces it is seeded only with a startup timestamp, the sequence becomes reproducible, although predictable serial numbers alone do not expose a certificate&\#x27;s private key. Mozilla&\#x27;s root program is what gives its Bugzilla finding operational weight, and a Mozilla Support thread recalled an earlier occasion when Mozilla removed SECOM root certificates with RSA keys smaller than 2048 bits.

**「Revocation deadline」** Organizations using SECOM-issued TLS certificates face a December 19, 2026 revocation deadline: SECOM accepted Mozilla&\#x27;s determination and will revoke the affected subscriber certificates, and the serial-number flaw itself does not mean private keys were compromised. Teams should inventory and replace affected certificates before that date to avoid TLS outages.

<details><summary>References</summary>
<ul>
<li><a href="https://support.mozilla.org/en-US/questions/1018632">Why does Firefox 32 suddenly not recognize... | Mozilla Support</a></li>
<li>2104473 - SECOM: Delayed revocation of TLS and S/MIME subscriber certificates with predictable serial numbers Bug #2096366</li>
<li>SECOM Certificates to Be Revoked by December 19, 2026: Affected CAs and Steps - SmartScope</li>

</ul>
</details>

**Tags**: `#CA security`, `#certificate issuance`, `#TLS`, `#Mozilla`, `#random number generation`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Software Bugs Are Socially Constructed](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 7.0/10

rss · Sean Goedecke · Dec 13, 00:00

**「Background」** Engineers tend to treat bug-freeness as a brute fact about a program, like its speed or memory usage. Sean Goedecke argues instead that whether something counts as a bug is a fact about the relationship between a program and the people who use and maintain it — and that mistaking this leads to permanently buggy software.

**「Solution」** His central evidence is first-hand: he spent days making an onboarding flow &quot;smart&quot; by hiding stages a user couldn&\#x27;t interact with, only to receive reports of a &quot;weird intermittent visual bug where I can&\#x27;t see setting Y but my colleague can.&quot; Showing people what they couldn&\#x27;t configure mattered as much as showing what they could, so he reverted the change — &quot;fixing&quot; the &quot;bug.&quot; From this he generalizes: missing features read as bugs to users regardless of whether the developer tried and failed, and &quot;you&\#x27;re holding it wrong&quot; cases \(like botching a Linux install\) mean only sufficiently skilled users get to adjudicate. Even obvious bugs — crashes, a 500 error — are obvious because everyone agrees they&\#x27;re bugs, not because agreement is irrelevant. Who counts as the deciding human shifts with scale: the developer in small projects, users once a project grows, and owners inside large companies, which also choose which users matter — if free users call X a feature and a big enterprise contract calls it a bug, X gets &quot;fixed.&quot; Hence bug-free code is a conceptual error, like drawing a circle with four corners, since it would require developers, bosses, and users to agree perfectly.

**「Takeaway」** Goedecke concludes that bugs are ultimately a human coordination problem rather than a coding one: eliminating the obvious end of the spectrum is worthwhile, but bug reports are never going away, and expectations for even superhuman AI agents should be calibrated accordingly.

**Tags**: `#software engineering`, `#bug reports`, `#user expectations`, `#product management`, `#social construction`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Huawei&\#x27;s Xu Zhijun says 2026 revenue may top 1 trillion yuan as Ascend shipments pass one million](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun said the company&\#x27;s 2026 revenue is expected to exceed 1 trillion yuan for the first time, according to remarks published on Huawei&\#x27;s internal Xinsheng community, adding that full-year performance came in better than expected. He also said Ascend chip shipments in 2026 have passed one million units, ahead of the company&\#x27;s expectations at the start of the year, and forecast that Ascend volumes could grow tenfold over five years as the chips move to roughly annual updates with computing power doubling each generation — a company projection, not reported results.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Ascend is Huawei’s line of AI accelerator chips. Research firm IDC estimated that Huawei shipped about 812,000 AI accelerator cards in China in 2025, roughly a fifth of the market, giving a baseline for the company’s disclosure that 2026 Ascend shipments have surpassed one million.

<details><summary>References</summary>
<ul>
<li>Huawei Ascend AI Chips: The Complete Guide | Clarigital</li>

</ul>
</details>

**Tags**: `#Huawei`, `#Ascend`, `#AI chips`, `#revenue forecast`, `#China tech`

---