---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 31 items, 5 important content pieces were selected

---

**Technology News**
1. [1Password to drop corporate Linux devices after fake-interview breach](#item-tech-news-1) ⭐️ 7.0/10
2. [Blind Programmers Discuss Reading Code via Audio and Screen Readers](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenAI and Etched claim model wrote and tuned kernels in 28 hours](#item-tech-news-3) ⭐️ 7.0/10
4. [Fudan Swallowable Noodle Battery Stores 11 mWh for Implanted Devices](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s financial regulator sets 10-working-day deadline for simple complaints](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [1Password to drop corporate Linux devices after fake-interview breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password plans to stop using Linux devices for corporate work after a fake job interview led to a security breach, The Register reports. Inbound remote connections to corporate devices, which company policy had already prohibited, are now technically blocked. The policy shift follows an incident involving Linux devices and highlights gaps in endpoint management and access controls.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Background」** Horizon&\#x27;s November 26, 2026 digest reported that 1Password had published an update on a November 2026 security incident after malicious code was reportedly pushed to its backend services, but the available material left the root cause, timeline, and scope unresolved. Subsequent reporting now ties that breach to a developer&\#x27;s personal computer infected with malware disguised as a coding challenge during a fake job interview, followed by an SSH pivot. The policy change is the operational aftermath: 1Password is dropping corporate Linux devices and, according to the reported notice, inbound remote connections to corporate devices that were previously prohibited by policy are now technically blocked.

**「Impact on fleet and access controls」** Security teams that issue corporate Linux endpoints must plan around a persistent management gap: Linux has no native-protocol MDM equivalent, and endpoint management typically relies on tools such as Ansible, Puppet, or Chef, with fewer compliance controls than Windows or macOS. Because the reported breach followed an inbound remote connection that company policy already prohibited, teams keeping Linux laptops should enforce remote-access blocks at the network layer and keep corporate credentials off personal machines, rather than relying on written policy alone.

**「Community discussion」** Commenters argued that the central failure was allowing inbound remote access to corporate devices despite a policy ban, with one calling it a stark lapse for a password manager, while another said Linux MDM is too weak and would motivate mandating Macs. Others questioned why a developer&\#x27;s corporate credentials were available on a personal machine and noted that SSH and WSL expose Macs and Windows to similar risks; one also pointed to 1Password&\#x27;s Kolide acquisition as relevant to controlling personal-device access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/">1 Password links November security breach to fake job interview</a></li>
<li><a href="https://brandefense.io/security-news/1password-november-2026-breach-root-cause-technical-analysis/">1 Password November 2026 Breach Root Cause - Brandefense</a></li>
<li><a href="https://1password.com/blog/update-on-nov-2026-security-incident">2026-11-26 — 1Password Discloses Backend Code-Push Security Incident</a></li>
<li>Endpoint Security for macOS and Linux Systems</li>
<li>Linux Device Management: Why Traditional MDM Often Falls Short</li>
<li>Why Windows-First Tools Fail at Multi-OS Fleet Management for Linux &amp; macOS</li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#mdm`, `#incident-response`, `#enterprise-it`

---

<a id="item-tech-news-2"></a>
### [Blind Programmers Discuss Reading Code via Audio and Screen Readers](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

An accessibility-focused post titled &quot;What code looks like when you&\#x27;re blind&quot; examines how blind programmers perceive code through audio and screen readers, and the surrounding Hacker News thread takes up the practical limits of that way of working. The full text of the post was not available in the supplied material, so its specific audio examples and tooling claims could not be verified here; what is available is a discussion of audio fidelity, screen-reader behavior, and developer awareness.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**「Background」** Blind programmers commonly interact with code through screen readers, which convert interface text and controls into synthesized speech. Earlier accessibility work includes a reported extension framework that makes Blockly&\#x27;s block-based programming usable with external screen readers such as NVDA, JAWS, and VoiceOver, as well as collaboration aimed at improving Visual Studio Code&\#x27;s accessibility for blind programmers.

**「Community Discussion」** A blind commenter who maintains a library for communicating with screen readers argued that accessibility is routinely deprioritized even in widely used software, and said that understanding very fast speech is a skill learned over years, while another commenter who slowed the post&\#x27;s audio clips to 0.25x found that sampling-rate distortion obscured the original information. A developer who enabled VoiceOver on a small homemade macOS game reported that even its menus were hard to interpret, and another commenter pointed to a separate first-person account, &quot;Developing histre with Vision: A Blind Programmer&\#x27;s Story.&quot;

<details><summary>References</summary>
<ul>
<li>An Extension-Based Accessibility Framework for Making Blockly Accessible to Blind and Low-Vision Users - arXiv</li>
<li>Coding Non-Visually in Visual Studio Code: Collaboration Towards Accessible Development Environment for Blind Programmers - ACM Digital Library</li>

</ul>
</details>

**Tags**: `#accessibility`, `#blind programming`, `#screen readers`, `#developer tools`, `#audio interfaces`

---

<a id="item-tech-news-3"></a>
### [OpenAI and Etched claim model wrote and tuned kernels in 28 hours](https://openai.com/index/faster-inference-with-etched/) ⭐️ 7.0/10

OpenAI and chip company Etched report that an OpenAI model, given architecture documentation for hardware it had not previously seen, wrote and optimized inference kernels from scratch. According to the vendor account, the model developed a Kimi-K3 Gated MLA kernel and optimized it to 97% of roofline in 28 hours. On an already tuned Kimi-K3 setup, it reports a 30-hour run that raised single-chip prefill throughput by 14.2% with output cosine similarity above 0.999, while DeepSeek-V3.1 671B decode improved by 27%, 49%, and 116% at concurrency levels of 1, 16, and 256, respectively; a Kimi KDA decode kernel improved by 21.25% at concurrency 8. The supplied account does not include the optimization method, benchmark environment, or independent verification of these results.

telegram · zaihuapd · Dec 19, 04:18

**「Background: inference kernels and roofline limits」** An inference kernel is the low-level code that executes model operations such as attention and decoding on a specific accelerator, and writing one for a new architecture has traditionally required close knowledge of that hardware and significant engineering time. The &quot;roofline&quot; model defines a performance ceiling based on a chip&\#x27;s peak compute and memory bandwidth, so expressing a result as a percentage of roofline measures how close an implementation comes to the best that hardware can theoretically deliver.

**Tags**: `#AI代码生成`, `#内核优化`, `#LLM推理`, `#硬件架构`, `#OpenAI/Etched`

---

<a id="item-tech-news-4"></a>
### [Fudan Swallowable Noodle Battery Stores 11 mWh for Implanted Devices](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

Researchers at Fudan University have developed a swallowable, noodle-shaped battery called B-noodle that uses gastric fluid as its electrolyte to power implanted devices. Each 5 cm strip stores 11 mWh, about 18 times the daily requirement of devices such as pacemakers, but gastrointestinal movement and digestive fluids limit operation to 24 hours. The battery has been tested in rodents and pigs without observed adverse effects, though it is not yet ready for human use: its zinc content is close to the human safe-intake limit, and testing has lasted only 30 days compared with the years or decades that implanted devices require.

telegram · zaihuapd · Dec 19, 11:44

**「Background」** Implanted and ingestible devices normally carry their own encapsulated power source; as SCMP&\#x27;s coverage of the design notes, eliminating a pre-integrated battery could reduce overall system volume by up to 90 percent. A battery works by letting two electrode materials exchange electrons through an electrolyte, and in this design the gastric fluid itself serves as that electrolyte, so no separate electrolyte needs to be packaged or implanted in advance.

**「Implications」** For implantable-device developers, the prototype&\#x27;s 24-hour operating lifetime and zinc content near the human safe-intake limit are the main barriers to clinical use. Human deployment would require reducing zinc exposure and demonstrating operation over years or decades rather than the 30 days tested so far.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible &quot; battery noodles &quot; used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>

</ul>
</details>

**Tags**: `#bioelectronics`, `#edible batteries`, `#implantable devices`, `#hardware research`, `#energy storage`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s financial regulator sets 10-working-day deadline for simple complaints](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

China&\#x27;s National Financial Regulatory Administration issued rules on Dec. 18 requiring banks and insurers to resolve consumer complaints with clear facts and simple disputes within 10 working days, extendable to 30 days for complex cases. Consumers who are dissatisfied can request a review from the next-level institution within 30 days, up to the head office, and institutions may refer disruptive or fraudulent complainants to police under the measures.

telegram · zaihuapd · Dec 19, 10:20

**「背景」** 该办法是对2020年3月起施行的《银行保险机构消费投诉处理管理办法》的修订，修订稿于2026年3月公开征求意见，新规将自2027年4月1日起施行。

**「影响」** 中国的银行和保险公司将需要建立内部投诉处理流程，并配备相应人手来满足新期限，同时还要处理通过升级渠道（最高至总行或总公司）转来的投诉。

<details><summary>References</summary>
<ul>
<li>国家金融监督管理总局修订发布《银行保险机构金融消费投诉处理管理办法》</li>
<li>《银行保险机构金融消费投诉处理管理办法》修订评述-北京大成（上海）律师事务所</li>
<li>国家金融监督管理总局</li>

</ul>
</details>

**Tags**: `#regulation`, `#financial-consumer-protection`, `#china-financial-sector`, `#complaints-handling`, `#banking-and-insurance`

---