---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 21 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [ReconX 称逾 2000 网站植入 iPhone 无点击攻击工具](#item-tech-news-2) ⭐️ 8.0/10

**财经新闻**
1. [特朗普签署法案：禁止与中国有关联的汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为现已弃用，并规定自 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，其中前三类被称为最脆弱、需立即缓解。指南还称，RSA 等算法将在 2028 年底后弃用，并拟在 2032 年底后全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 此前，Horizon 12 月 4 日的日报曾报道，八家科技公司发表联合声明，支持美国政府加快采用 NIST 后量子密码算法的指导，并表示正在协助各方在互联网上落实迁移；当时还提到了国家安全局 12 月 1 日发布、要求国家安全系统运营方立即启动迁移的网络安全通告。随后，Horizon 12 月 6 日的日报报道，NIST 在评估 Anthropic 等机构报告的研究发现后表示，仍对自身后量子密码标准有信心，并将尽快发布一份加速淘汰现行加密标准的时间表，但没有给出发布日期。本次联合声明与 NIST 更新的指南将这一时间表落实为椭圆曲线弃用和禁用的具体日期。

**「影响」** 仍依赖 P-256、Ed25519 等曲线的开发者和运维团队需要在 2027 年底前完成算法替换或兼容性改造；使用 DSA、已弃用 Diffie-Hellman 组和配对密码的系统则被要求立即采取缓解措施，并同步规划 2028 年和 2032 年的后续期限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">2026-12-04 — Eight tech firms urge faster NIST post-quantum migration</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">2026-12-06 — NIST to Accelerate Retirement of Quantum-Vulnerable Encryption Standards</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#security migration`, `#elliptic curves`

---

<a id="item-tech-news-2"></a>
### [ReconX 称逾 2000 网站植入 iPhone 无点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日已在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。这些工具据称无需点击或下载，iPhone 用户打开受感染网页即可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功，但该发现目前仅来自 ReconX 单方说法，未提供 CVE、漏洞根因、修复状态或独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 这类攻击属于水坑攻击：攻击者把利用代码植入合法网站，等待目标设备访问，因此无需用户点击或下载。DarkSword 也并非首次出现：Google 威胁情报团队（GTIG）在 2026 年 3 月已披露一条利用多个零日漏洞的 iOS 全链利用链，Zimperium 在同年 10 月的分析中进一步拆解了 Coruna（iOS 15.2–15.5）与 DarkSword（多个 iOS 18 版本）从网页诱饵到设备接管的攻击链；ReconX 此次新增的是其声称的网站植入规模。

**「对用户的影响」** 据 The Hacker News 报道，迄今观察到的感染序列都针对 iOS 18.7.2 及更早版本，运行 iOS 26 及更高版本的设备不会被投放攻击载荷；这与 ReconX 声称“已在 iOS 26.0.0 上成功”的说法存在出入，因此 iOS 26 用户的实际风险仍未得到证实。对仍停留在 iOS 18.7.2 或更低版本的 iPhone 用户而言，可行的缓解方式是尽快升级到已修补的版本，并留意近期是否访问过被植入攻击工具的网站。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://zimperium.com/blog/inside-coruna-and-darksword-chains-from-web-lures-to-ios-exploitation">Inside Coruna and DarkSword Chains: From Web Lures to iOS ...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>

</ul>
</details>

**标签**: `#iOS安全`, `#零点击攻击`, `#水坑攻击`, `#移动安全`, `#威胁情报`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案：禁止与中国有关联的汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署一项法案，以国家安全和就业为由，禁止与中国有关联的汽车，以及相关软件和车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年。美国商务部长可将该禁令无限期延长；对中国制造的重型卡车和巴士的禁令须在 2032 年前生效；法案还对违规行为规定民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这项法案名为《互联汽车安全法案》\(Connected Vehicles Security Act\)，此前已由国会通过，随后由总统签署生效；其立法理由是国家安全和就业。

**「影响」** 禁令生效后，美国购车者至少在 2042 年前无法买到与中国有关联的新车，中国车企则被挡在这一市场之外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/cr622xg3x9z9o">Trump signs legislation to ban Chinese cars from US market - BBC</a></li>
<li><a href="https://www.caranddriver.com/news/a74734197/congress-passes-chinese-car-ban/">Trump Signs Ban Keeping Chinese Cars Out of the U.S. Until at ...</a></li>
<li><a href="https://www.usatoday.com/story/cars/news/2026/12/09/house-chinese-car-ban-bill-passes/93165425007/">Congress passes Chinese car ban bill through 2042. What&#x27;s next?</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#auto industry`, `#regulation`, `#connected vehicles`, `#national security`

---