---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 40 items, 12 important content pieces were selected

---

**Technology News**
1. [Linux man-pages maintainer halts work indefinitely over funding](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic says it disabled Claude Desktop device-check test after scrutiny](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy breach prompts integrity checks on collections since December 7](#item-tech-news-3) ⭐️ 8.0/10
4. [FastAPI Adds Official MCP Support Powered by FastMCP](#item-tech-news-4) ⭐️ 8.0/10
5. [Starlink Terminal Security Talk Details Fast Patch and Hardening](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenSSH 10.7 ships large fix batch, begins post-quantum response](#item-tech-news-6) ⭐️ 8.0/10
7. [Trump Declines to Sign Chip Export Bill, Letting It Take Effect in 2027](#item-tech-news-7) ⭐️ 8.0/10
8. [Cacti 1.2.0–1.2.31 Flaw Allows Admin Creation on Misconfigured nginx](#item-tech-news-8) ⭐️ 8.0/10
9. [China Reports Trojan Targeting Windows AI Development Environments](#item-tech-news-9) ⭐️ 7.0/10
10. [China&\#x27;s First Comprehensive AI Law Draft Submitted for NPC Review](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Expert Sharding, Precision, and Prefetch Tradeoffs](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [CNBC&\#x27;s 2026 market review: S&amp;P 500 record, AI swings and oil shock](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux man-pages maintainer halts work indefinitely over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Alejandro Colomar, the maintainer of the Linux man-pages project, has announced that he will temporarily and indefinitely stop working on both Linux man-pages and the shadow project because he can no longer sustain the work economically. The notice says support for the work has dried up and expresses hope that new backing will allow it to continue, but it names no successor or funding commitment.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Volunteer maintenance and funding」** Alejandro Colomar has described maintaining the Linux man-pages project voluntarily for the past four years; the project documents Linux kernel and C-library interfaces. A separate report said Google had stopped funding his security work on shadow, the user-account utilities project, because it no longer considered that work in scope for its open-source security funding.

**「Impact」** Developers who rely on the project&\#x27;s manual pages face the prospect of stalled fixes and updates until a new maintainer or funding source takes over. No replacement maintainer or funding plan was announced.

**「Community discussion」** Commenters disagreed over whether AI can fill the gap: wqtz argued that documentation roles have been hit hard by AI and layoffs, while NordSteve reported that a large Claude-assisted documentation project produced disorganized output and required more human guidance than the features it documented. SEJeff noted that Michael Kerrisk maintained the project from 2004 to 2021 and called seeing him hand it over, and then his successor do so, a huge loss.

<details><summary>References</summary>
<ul>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>
<li>Linux man-pages project maintenance</li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#maintainership`, `#funding`

---

<a id="item-tech-news-2"></a>
### [Anthropic says it disabled Claude Desktop device-check test after scrutiny](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Anthropic says it has disabled an &quot;Umber Finch&quot; device-check test in Claude Desktop after scrutiny; a source summary reports that the Windows module ran 153 system queries offline and produced a 136-field report covering unique device IDs, hardware, language and timezone, proxy and listening ports, keyboard and mouse operation, Secure Boot and TPM status, virtual-machine indicators, and whether port 7890—associated with Clash-style proxies—was in use. The same summary says Claude Code&\#x27;s command-line version had separate collection logic for account ID, working directory, and Git branch. Anthropic said the test targeted account farms and resale of Claude access in violation of its policies, did not read chat content, and has been shut down; it said it would explain further if the mechanism were added to anti-abuse systems. The &quot;trojan&quot; framing remains contested: the source material does not establish a malicious payload, and the reported concern is an encrypted, remotely unlockable component and opaque reporting.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Context: Umber Finch」** The controversy centers on Umber Finch, an undisclosed device-inspection component bundled in Claude Desktop. In offline testing of the Windows app, it reportedly performed 153 system queries and generated a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and open-port data, and keyboard and mouse input. Anthropic said the component was part of a limited test aimed at detecting account farming and resale of Claude access, stated that it did not read chat content, and disabled it.

**「Auditability gap for network-monitored fleets」** Because the 255 KB \`umber-finch.bin\` component shipped as ciphertext with no local decryption key and received its key from Anthropic&\#x27;s server only when the server-side gate was enabled, egress monitoring or TLS inspection would have captured only an opaque report, leaving organizations unable to verify from the network what the client was sending. Anthropic says it has turned the test off, and press reports say update builds now drop the \`umber-finch\` device check, so administrators who need to document client behavior should confirm their installed Claude Desktop version and re-baseline any allowlists or packet-capture evidence collected from the affected builds.

**「Community discussion」** One commenter said Claude Desktop shipped a 255 KB encrypted binary, resources/umber-finch.bin, containing ciphertexts with no local decryption key, and that a server-side gate could send the key via /device\_check\_token before an encrypted report went back to Anthropic to prevent inspection even of network traffic. Other commenters framed the issue as a trust problem, arguing that a public-interest rationale does not justify opaque code, while one warned that any harness connected to a third-party inference provider effectively has full shell access on the machine and could receive tool calls from a compromised provider.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device -inspection test...</a></li>
<li><a href="https://www.searchenginejournal.com/anthropic-confirms-claude-desktop-spying-was-a-test/603119/">Anthropic Faces Backlash After Confirming Claude Desktop Spying</a></li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Claude Desktop update drops &#x27;umber-finch&#x27; device check, researchers say | MLQ.ai</li>
<li>Anthropic removes hidden Claude Desktop device check after criticism</li>

</ul>
</details>

**Tags**: `#AI security`, `#Claude Desktop`, `#supply chain`, `#privacy`, `#trust`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy breach prompts integrity checks on collections since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible&\#x27;s official Galaxy registry has prompted guidance that organizations which downloaded collections from Galaxy since December 7 — directly or through a mirror or cache — should verify their integrity. The Dec 7 date is identified as when the attack took place, according to guidance quoted in the community discussion. The available material does not specify the attacker&\#x27;s method, which packages were affected, or how Galaxy has responded, so the scope of the compromise remains unconfirmed in this report.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the community registry from which Ansible users download collections and roles. An Ansible Community notice said galaxy.ansible.com was down for maintenance during a security incident, and Lava says it found on December 26 that a zero-day had been used to compromise Galaxy&\#x27;s production infrastructure.

**「What to do」** The practical consequence is an audit obligation for anyone who pulls Ansible collections into automation pipelines: determining what was installed, at which versions and paths, from which source, and on what date, then validating it. A commenter whose earlier guidance on checking installed collections and roles was lost has reposted that procedure to the Ansible forum so operators can enumerate their installed content.

**「From the discussion」** Commenters treated the incident as a supply-chain warning rather than an isolated event: one argued that package manager repositories are currently the highest-risk target, while another said the incident prompted plans to move self-hosted services behind a VPN to shrink the exposed surface. A separate commenter speculated that AI tooling lets attackers bypass protections designed before those tools existed, though that claim was offered as opinion rather than evidence about this breach.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**Tags**: `#Ansible Galaxy`, `#supply chain security`, `#open-source security`, `#security incident`, `#DevOps`

---

<a id="item-tech-news-4"></a>
### [FastAPI Adds Official MCP Support Powered by FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 8.0/10

FastAPI has added official Model Context Protocol \(MCP\) support, powered by FastMCP, making it easier for developers to expose FastAPI-based APIs as tools for AI agents. Community discussion flagged security caveats: FastAPI dependencies, including global authentication, do not automatically protect MCP tools, and a dependency declared with Depends\(\), such as one that retrieves the current user, could be exposed as an argument an MCP client supplies. One commenter noted that the release packages FastMCP into FastAPI rather than replacing it.

hackernews · tiangolo · Dec 28, 12:43 · [Discussion](https://news.ycombinator.com/item?id=51086720)

**「Background」** MCP \(Model Context Protocol\) is the protocol AI clients use to call tools exposed by a server; FastMCP is a Python framework for building those servers, with its own authentication patterns such as API keys and OAuth. Before this official integration, third-party projects such as fastapi\_mcp already exposed FastAPI applications as MCP tools as an extension of the framework. FastAPI&\#x27;s own documentation notes that its dependency-based authentication does not carry over to MCP tools, leaving tools potentially reachable by MCP clients even when the equivalent REST route is protected.

**「Security impact」** Developers exposing existing FastAPI routes as MCP tools must audit authentication separately, because FastAPI dependencies—including global dependencies—do not automatically apply to MCP tools, and a Depends\(\) parameter can be exposed to the MCP client as an argument to supply.

**「Community Discussion」** Commenters warned that FastAPI&\#x27;s dependency-based protections do not carry over automatically to MCP tools, with one pointing out that a Depends\(\) parameter like the current user could become an argument an MCP client controls. Another commenter said the release mainly bundles FastMCP into FastAPI, while a third asked how MCP differs from a documented REST endpoint for agents.

<details><summary>References</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/docs/servers/auth/authentication">Authentication - FastMCP</a></li>
<li><a href="https://github.com/tadata-org/fastapi_mcp">GitHub - tadata-org/fastapi_mcp: Expose your FastAPI ...</a></li>

</ul>
</details>

**Tags**: `#FastAPI`, `#MCP`, `#FastMCP`, `#API security`, `#AI agents`

---

<a id="item-tech-news-5"></a>
### [Starlink Terminal Security Talk Details Fast Patch and Hardening](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A 40C3 conference talk recounts security research on the Starlink user terminal and SpaceX&\#x27;s unusually rapid response. According to discussion of the session, SpaceX fixed a reported TFTP daemon issue the same calendar day, paid a $100,000 reward, and flew two student researchers to Redmond to help harden the rest of the stack with PAC, MDWE, and seccomp. A recording is linked from the event page; the supplied material does not independently detail the vulnerabilities or verify the response.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The Starlink user terminal, commonly called the Dish, serves as the entry point into SpaceX&\#x27;s satellite constellation, and SpaceX relies heavily on mTLS with hardware-backed client credentials to keep unauthorized devices off the network. The work presented here comes from TU Wien students, whose talk &quot;A SpaceX Odyssey: Hacking the Starlink User Terminal&quot; was scheduled for 27 December 2026 at the 40th Chaos Communication Congress in Hamburg.

**「Impact」** For Starlink terminal users, the reported response means a known TFTP daemon issue was remediated the same day and further hardening followed; for embedded-security teams, the case is a concrete example of rapid coordinated disclosure.

**「Community Discussion」** Commenters praised SpaceX&\#x27;s response, with one calling the same-day TFTP fix, $100,000 payment, and Redmond hardening trip exceptional compared with router and IoT vendors that may take months to reply. Another commenter asked why the researchers disclosed to SpaceX rather than Ukrainian authorities; no reply resolving that question appears in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>
<li><a href="https://www.tuwien.at/en/tu-wien/news/news-articles/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne">Starlink hacked : TU Wien students take full control of the... | TU Wien</a></li>

</ul>
</details>

**Tags**: `#security research`, `#Starlink`, `#embedded security`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-6"></a>
### [OpenSSH 10.7 ships large fix batch, begins post-quantum response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is out with what the project calls &quot;an unprecedented number of bug fixes,&quot; and the release notes quoted in discussion say these include security-impacting fixes and that more changes landed in the 2.5 months since 10.6 than in all of 2025. It also marks the project&\#x27;s initial response to uncertainty around classical cryptography, especially finite-field and 256-bit-prime elliptic-curve cryptography, adding new cryptographic algorithms, favoring interim classical algorithms with larger security margins where post-quantum migration is not yet practical, and accelerating deprecation of the least-margin classical algorithms. The excerpt points to broad security tightening but does not enumerate the individual fixes or new algorithms.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Post-quantum cryptography denotes algorithms intended to remain secure against cryptanalytic attacks by quantum computers. Horizon&\#x27;s December 6 digest reported an OpenSSH commit that switched the default generated key type to ECDSA on NIST P-384, and the linked discussion pointed to a follow-on commit adding composite ML-DSA-87/ECDSA P-384 keys tied to an IETF draft.

**「Impact」** Administrators should plan to validate and deploy the update on both client and server endpoints, since the release includes security-impacting fixes and cryptographic changes; a commenter notes that distribution propagation can take months.

**「Community discussion」** Commenters welcomed leaving compression behind at the SSH layer, arguing it had long felt like a separation-of-concerns violation before later acquiring cryptographic downsides. Others asked whether moving back to ECDSA raises nonce-reuse concerns, pointed to an early post-quantum OpenSSH package for Ubuntu 24.04, and warned that upgrades must reach both ends.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8">2026-12-06 — OpenSSH switches default generated key type to ECDSA P-384</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#open source`, `#post-quantum`

---

<a id="item-tech-news-7"></a>
### [Trump Declines to Sign Chip Export Bill, Letting It Take Effect in 2027](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Trump said he will not sign the 2026 Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but he will not veto it, so the bill is set to become law automatically on January 1, 2027. The legislation would write specific AI-chip performance thresholds, including total processing performance and DRAM bandwidth, into federal law, barring exports to China of Nvidia Blackwell-class chips and requiring Congress to change the law before any easing. It also extends controls to chip location tracking, remote access by entities in countries of concern to controlled AI chips through offshore cloud data centers, foundry capacity shifts, and maintenance of key foreign semiconductor equipment such as ASML and Tokyo Electron systems, while requiring allies to align their rules within 150 days, extendable by 90. The bill raises civil penalties to $1.2 million or four times the transaction value, requires 15 days&\#x27; notice to Congress before export licenses, targets unauthorized AI model distillation, and exempts Samsung and SK Hynix memory fabs in China from some new rules while still requiring annual licenses for specified equipment.

telegram · zaihuapd · Dec 28, 01:01

**「从行政规则到联邦法律」** 此前美国对华先进 AI 芯片限制主要依据商务部的行政规则，行政部门留有较大裁量空间：Horizon 12 月 19 日的日报报道，11 月 19 日生效的规则限制中国企业远程访问先进 AI 芯片，随后英伟达要求云合作伙伴审查下游用户。Horizon 12 月 3 日的日报报道，腾讯、阿里巴巴与字节跳动已因此把部分 2027 年 Nvidia 芯片与算力预算转向国内供应商。这一法案将总处理性能（TPP）、DRAM 带宽等门槛写入联邦法律，并把远程算力租赁的许可证管理纳入法定要求，使放松管制需经国会修法。

**「Tighter licensing and shipment caps for chip exporters」** Chip exporters and their customers face a stricter regime as soon as the bill takes effect: general-license bulk approvals are replaced by case-by-case applications, cumulative China and Macau shipments of any controlled part are capped at 50% of US deliveries, and Commerce must notify Congress 15 days before approving licenses even for lower-performance chips, with the performance threshold adjustable after 18 months. Asian chipmakers sold off as Trump said he would allow the bill to become law, with SK hynix and Samsung leading losses and Kioxia also sharply lower, according to AFP reports.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc">2026-12-19 — Nvidia asks cloud partners to vet downstream chip users and report suspected export-control violations</a></li>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">2026-12-03 — Tencent, Alibaba, ByteDance Shift Nvidia Budgets to Domestic Chips</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1377042.shtml">US president reverses stance on chip export control ... - Global Times</a></li>
<li><a href="https://finance.biggo.com/news/c6f3b78b-5bb6-4be2-9602-816affdb19bd">4000-Page US Defense Authorization Act Draws the Sword: Nvidia ...</a></li>

</ul>
</details>

**Tags**: `#芯片出口管制`, `#英伟达`, `#AI芯片`, `#美国科技政策`, `#半导体供应链`

---

<a id="item-tech-news-8"></a>
### [Cacti 1.2.0–1.2.31 Flaw Allows Admin Creation on Misconfigured nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical Cacti vulnerability tracked as GHSA-qpc4-4j9q-wc9g allows an unauthenticated attacker to create a permanent administrator account when nginx passes requests to PHP-FPM without first checking that the requested file exists. Versions 1.2.0 through 1.2.31 are affected and rated CVSS 9.8; no fixed release is available, no CVE ID has been assigned, and proof-of-concept code is public. Researchers reproduced the issue in a lab and identified three configurations that block the attack, while the report notes no confirmed exploitation.

telegram · zaihuapd · Dec 28, 13:57

**「背景」** Cacti 根据一个可由请求 URL 影响的名称来决定提供哪个页面，这也是已发布的 GHSA-qpc4-4j9q-wc9g 公告的基础；该公告涵盖 Cacti 1.2.0 至 1.2.31，并将其定性为 CWE-288 身份验证绕过，CVSS 评分为 9.8 \[tool-2-3\]\[tool-2-2\]。该绕过取决于特定的 nginx 配置：将请求交给 PHP-FPM 时不会检查所请求的文件是否存在，这就是公告本身将影响范围限定为“nginx without a file check”的原因 \[tool-2-2\]\[tool-2-1\]。

**「Impact」** Until a fix is available, Cacti administrators using nginx with PHP-FPM should restrict access to the application, add a file-existence check to the PHP location or set cgi.fix\_pathinfo=0, and audit administrator accounts and SNMP strings for signs of compromise.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti auth bypass) explained | Ethiack</a></li>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>
<li><a href="https://phoenix.security/cacti-authentication-bypass-ghsa-qpc4-4j9q-wc9g/">Cacti Authentication Bypass (GHSA-qpc4-4j9q-wc9g ...</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#open source`

---

<a id="item-tech-news-9"></a>
### [China Reports Trojan Targeting Windows AI Development Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

Chinese security agencies, including the National Computer Virus Emergency Response Center, reported that a trojan targeting Windows AI development environments has been found in China. The malware disguises itself as a Windows system service, uses delayed sleep and anti-debugging techniques to evade detection, runs seven cryptomining programs across more than 30 cryptocurrencies, and steals saved login credentials from AI coding assistants including Claude Code and Cursor IDE, messaging apps Telegram and Discord, and 18 browsers. The agencies said the campaign could cause sensitive information leaks and economic losses.

telegram · zaihuapd · Dec 28, 06:00

**「背景」** AI 编程助手（如 Claude Code 和 Cursor IDE）、浏览器与即时通信软件通常会把会话令牌或保存的密码存放在本地磁盘，因此一台被入侵的开发机可能同时暴露多个账户。国家计算机病毒应急处理中心通过国家计算机病毒协同分析平台发现并发布此类预警，观察者网和央视等媒体也转载了同一份通报。

**「Impact」** Windows developers using these AI coding assistants, messaging apps, and browsers face credential exposure and CPU/GPU resource theft if their machines are infected. Saved logins in the named applications should be treated as exposed and rotated after an infection is confirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我 国 境 内 发 现针对AI 开 发 环 境 的 木 马 病 毒</a></li>
<li><a href="https://www.nodeloc.com/t/124679">[快讯] 我 国 境 内 发 现针对 人 工 智 能 开 发 环 境 的 木 马 病 毒 - NodeLoc</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#malware`, `#AI developer tools`, `#credential theft`, `#cryptomining`

---

<a id="item-tech-news-10"></a>
### [China&\#x27;s First Comprehensive AI Law Draft Submitted for NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China&\#x27;s draft Artificial Intelligence Law was submitted on December 28 for its first review by the 14th NPC Standing Committee at its 26th session. The draft has 6 chapters and 81 articles covering AI development, governance, and international cooperation while leaving institutional room for sector-specific applications. It calls for coordinating development and security, establishing an AI coordination mechanism, building a lifecycle safety-risk prevention system, and creating risk-based classification and dynamic oversight. The draft also specifies legal liability for failures to meet safety obligations that cause safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「从分领域监管到统一立法」** 中国此前主要依靠针对特定服务的行政规定监管人工智能，而非一部统一法律；企业也开始自行对模型风险分层，例如 Horizon 12 月 4 日的日报曾报道，DeepSeek 把开放权重模型按 L1–L3 分级，L2 及以上需要伦理委员会批准。此次草案拟以法律形式建立分级分类治理与全生命周期风险防控体系，取代这种分散、以行业自律补充的格局。

**「Impact」** Because this is an initial draft, its practical obligations for developers and deployers depend on provisions that may change before adoption; the text as submitted signals that risk classification, lifecycle safety duties, and dynamic supervision are the areas organizations in China should track.

<details><summary>References</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf">2026-12-04 — DeepSeek sets L1–L3 tiers for open-weight model risk management</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#technology policy`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Expert Sharding, Precision, and Prefetch Tradeoffs](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is Sand.ai&\#x27;s 482B-parameter diffusion transformer that denoises video and stereo audio in one sequence, so serving it on day 0 in vLLM-Omni requires fitting hundreds of gibibytes of routed experts while keeping communication and prefetch overhead under control.

**「Solution」** The team shards the middle 36 MoE layers by routing head: with eight-way Ulysses, each GPU owns two of the 16 heads and their 512 experts, and an all-to-all exchanges activations before expert selection. That keeps each direction to one 512-element vector per head per token, with a second exchange returning reduced results. On eight B300s, switching FlashInfer experts from BF16 to NVFP4 cut peak PyTorch allocation from 173.42 to 89.41 GiB, while a single timed 16-step café render moved only from 113.36 to 111.58 s; the authors caution that one run cannot establish a repeatable 1.78 s gain. RGB mean absolute error rose from 1.44 for FlashInfer BF16 to 7.23 for NVFP4, and audio and lip sync were not scored. Offload experiments expose a subtler constraint: with 28 resident layers, copies overlapped compute 99.06% of the time yet 29.25 ms fell outside compute, because a transfer can overlap a collective without covering a kernel; on H100, Sol-Attn caused 6.25% of prefetches to arrive late. Raising B200 residency from 8 to 22 layers reduced traffic by 43.6% but shortened the 40-layer pass only 0.9%, at the cost of 608.7 ms more startup.

**「Takeaway」** For large MoE diffusion models, precision and residency choices should be judged by end-to-end request behavior rather than peak memory or kernel speed alone; overlap diagnostics are essential because faster compute can expose prefetch stalls that previously stayed hidden.

**Tags**: `#MoE inference`, `#quantization`, `#expert parallelism`, `#diffusion models`, `#GPU memory offloading`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CNBC&\#x27;s 2026 market review: S&amp;P 500 record, AI swings and oil shock](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC&\#x27;s year-end review of 2026 said the S&amp;P 500 rallied more than 20% from its March lows to a record close of 7,818.93 on Oct. 6 before sliding into a correction in November. The review also cited an Iran-war oil shock and Federal Reserve rate hikes that lifted the Fed&\#x27;s benchmark rate to a range of 4.00% to 4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Strait of Hormuz, a chokepoint that normally carries more than 20% of the world&\#x27;s oil trade, has been largely blocked by Iran since late February 2026, when the U.S. and Israel launched an air war against it. The Fed&\#x27;s 2026 hikes reversed a stretch of cuts and came under Chair Kevin Warsh, who took over in May.

**「Impact」** U.S. gasoline prices jumped to $3.98 a gallon by late March from $2.98 in late February and were $3.35 on Christmas Eve, still 50 cents higher than a year earlier, according to AAA.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis">2026 Iran war fuel crisis - Wikipedia</a></li>
<li>The Fed under Kevin Warsh raised rates twice in 2026 after cuts</li>

</ul>
</details>

**Tags**: `#2026 market review`, `#S&amp;P 500`, `#AI stocks`, `#Federal Reserve`, `#oil prices`

---