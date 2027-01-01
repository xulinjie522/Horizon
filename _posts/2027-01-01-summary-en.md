---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 21 items, 3 important content pieces were selected

---

**Technology News**
1. [Five U.S. Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](#item-tech-news-1) ⭐️ 8.0/10
2. [ReconX Says Over 2,000 Sites Host DarkSword, Coruna iPhone Attack Tools](#item-tech-news-2) ⭐️ 8.0/10

**Financial News**
1. [特朗普签署法案，禁止与中国有关联的汽车在美销售至少至2042年](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Five U.S. Agencies Urge Faster Post-Quantum Migration, NIST Sets 2027 Cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day. NIST said elliptic-curve algorithms below 384 bits, including P-256 and Ed25519, are deprecated now and prohibited after December 31, 2027. The statement identifies DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and requiring immediate mitigation. NIST guidance also calls for RSA and other algorithms to be deprecated after the end of 2028 and proposes full prohibition after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Horizon&\#x27;s December 6 digest reported that NIST had said it would soon publish a revised schedule for retiring quantum-vulnerable encryption standards, without giving a publication date, and had urged organizations to prioritize high-risk systems. The new guidance now supplies the specific deprecation and prohibition dates that the earlier notice left open.

**「Impact」** Operators using P-256, Ed25519, or other sub-384-bit elliptic curves need a migration plan before the end of 2027, while those relying on DSA, deprecated Diffie-Hellman groups, or pairing-based cryptography face a more immediate mitigation requirement. Systems using RSA have a later deprecation date, but organizations must still account for the proposed prohibition after 2032.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to Accelerate Retirement of Quantum-Vulnerable Encryption Standards</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#security migration`, `#elliptic curves`

---

<a id="item-tech-news-2"></a>
### [ReconX Says Over 2,000 Sites Host DarkSword, Coruna iPhone Attack Tools](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword and Coruna iPhone attack tooling embedded in more than 2,000 websites as of December 30, with over 500 of those sites belonging to public agencies, banks, schools, hospitals, enterprises, and media outlets. The tools are described as no-click: an iPhone merely opening an infected page could be compromised without a tap or download, and devices running iOS 18.4 through 18.7.2 are said to be vulnerable to DarkSword, which ReconX says can read messages, stored passwords, and crypto wallets. ReconX also claims attackers are now targeting iOS 26 and have succeeded on 26.0.0. These findings come solely from ReconX&\#x27;s own research as relayed in a Telegram post, with no CVE identifiers, vulnerability root cause, fix status, or independent verification provided.

telegram · zaihuapd · Dec 31, 07:55

**「Earlier research on the same exploit chains」** DarkSword is not a newly emerged tool: Google Threat Intelligence Group described it in March 2026 as an iOS full-chain exploit that chained multiple zero-day vulnerabilities to fully compromise devices. Zimperium later traced the Coruna chain for iOS 15.2–15.5 and the DarkSword chain across a range of iOS 18 versions, following their progression from web-based lures to iOS exploitation.

**「Update and exposure risk」** iPhone users running iOS 18.4–18.7.2 who visited any of the affected sites face a potential compromise risk, and Apple has publicly urged iOS users to update. One unresolved discrepancy complicates risk assessment: ReconX says attackers have succeeded on iOS 26.0.0, while The Hacker News reports that observed infection chains target iOS 18.7.2 or earlier and serve nothing to iOS 26 and later.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://zimperium.com/blog/inside-coruna-and-darksword-chains-from-web-lures-to-ios-exploitation">Inside Coruna and DarkSword Chains: From Web Lures to iOS ...</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2o4djdfZUVCRW5xSXBWVnYwUVl5Z0FQAQ?hl=en-PK&amp;gl=PK&amp;ceid=PK:en">Google News - &#x27; DarkSword &#x27; exploit on iPhones - Overview</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>

</ul>
</details>

**Tags**: `#iOS安全`, `#零点击攻击`, `#水坑攻击`, `#移动安全`, `#威胁情报`

---

## Financial News

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止与中国有关联的汽车在美销售至少至2042年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普于12月30日签署一项经国会通过的法案，禁止与中国有关联的汽车及其软件和车联网硬件在美国进口、制造和销售，禁令至少持续至2042年，理由是国家安全和就业；针对中国重型卡车和巴士的禁令须在2032年前生效，违规行为将面临民事罚款，美国商务部可无限期延长该禁令。

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The legislation, the Connected Vehicle Security Act, follows congressional passage earlier this month and extends restrictions on Chinese heavy-duty trucks and buses through 2032.

**「Impact」** U.S. automakers and suppliers that sell vehicles in the U.S. would have to source software and connected-vehicle hardware outside China and drop Chinese-affiliated brands, with civil fines for violations, while U.S. buyers would lose access to Chinese-brand models that might otherwise have entered the market.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cr622xg3x9z9o">Trump signs legislation to ban Chinese cars from US market - BBC</a></li>
<li><a href="https://www.caranddriver.com/news/a74734197/congress-passes-chinese-car-ban/">Trump Signs Ban Keeping Chinese Cars Out of the U.S. Until at ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/connected-vehicle-security-act-china-cars.html">House passes bill to ban Chinese vehicles in the U.S. - CNBC</a></li>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/09/house-chinese-car-ban-bill-passes/93165425007/">Congress passes Chinese car ban bill through 2042. What&#x27;s next?</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#auto industry`, `#regulation`, `#connected vehicles`, `#national security`

---