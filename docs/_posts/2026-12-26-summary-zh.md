---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Debian anacron 2.3-46 至 2.3-53 版本被植入后门](#item-tech-news-1) ⭐️ 8.0/10
2. [ZeroTier 称系统遭未授权访问，建议用户重建网络](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布首个稳定版](#item-tech-news-3) ⭐️ 7.0/10
4. [Ruby 4.1.0 发布，新增后量子密码支持](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅：Mynaportal 等系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 2.3-46 至 2.3-53 版本被植入后门](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

Debian 的 anacron 软件包 2.3-46 至 2.3-53 版本被发现植入后门，该后门于 2025 年 12 月以“错误修复”的形式被加入。报告者 Charlie Schaezlein 在公告中提供了后门细节及用于检测受影响环境的 Python 脚本；附带的 Telegram 通报称，谷歌安全团队在审计中发现攻击者可用该后门以 root 权限运行一个 4 KB 载荷，载荷内容未知，推测用于加载更多代码，团队已在本地验证后门可用并于 12 月 23 日通报 Debian。Ubuntu 已发布更新包 2.3-50ubuntu1.1，而截至该报道，Debian 尚未发布安全公告（DSA）或更新包。

rss · LWN.net · 12月25日 17:18

**「背景」** Anacron 是 Linux 上的时间触发任务调度器，用于确保即使系统在计划时间关机，也能在之后补跑周期性任务。此次后门被编号为 CVE-2026-159651，存在于 2.3-46 至 2.3-53 版本中，这些版本经 Debian 的 unstable、testing 和 experimental 分支分发；Charlie Schaezlein 代表 Google Security 报告称，该后门可让攻击者以 root 权限运行一个与特定 SHA-256 哈希匹配的 4 KB 载荷。

**「需要采取的排查与更新」** 对管理员而言，先要确认自己的系统是否落在受影响区间：据 Tenable 的说明，Debian 稳定版与 Ubuntu LTS 不受影响，Ubuntu 称 26.04 LTS 及更早版本同样不受影响，而 26.10 的修复回移在 12 月 25 日时仍处于待发布状态，受影响环境可用公告附带的 Python 脚本在本机核查。由于 Debian 尚无安全公告和更新包，但 CVE 记录已把 2.3-53.1 列为修复版本，运行 sid 等受影响分支的管理员需要自行确认该版本是否已到位，Ubuntu 用户则可更新到 2.3-50ubuntu1.1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1312">oss-sec: backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#debian`, `#ubuntu`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 称系统遭未授权访问，建议用户重建网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier 称其于 2026 年 12 月 21 日发现系统遭未授权访问，初步认定访问发生在 12 月 18 日至 22 日，涉及内部网络、数据库和有限的账单数据，代码仓库也可能受影响。公司表示，攻击者可能接触过托管控制器密钥，从而可能篡改用户网络配置，但无法确认密钥是否已被访问，也没有证据显示发生过篡改。ZeroTier 建议用户新建网络并迁移设备、重置多因素认证，并留意账户异常活动。

telegram · zaihuapd · 12月25日 04:13

**「背景」** ZeroTier 的网络由托管控制器管理成员授权与配置，控制器密钥一旦外泄，攻击者可能据此修改网络配置或让未授权设备加入。ZeroTier 在相关公告中表示，公告之后新建的网络使用新的托管控制器密钥，不受此次事件影响。

**「用户应对」** 依赖 ZeroTier 托管控制器的网络管理员需按建议新建网络并迁移设备、重置多因素认证，而非仅修改密码。若托管控制器密钥确实被访问，攻击者可篡改网络配置，因此迁移后应核对成员授权、路由与访问规则是否与预期一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cyberinsider.com/zerotier-data-breach-network-security/">ZeroTier confirms data breach, urges users to recreate their ...</a></li>
<li><a href="https://www.rescana.com/post/zerotier-central-security-incident-controller-keys-migrate-networks-reset-mfa-now">ZeroTier Central Security Incident Could Have Exposed Hosted ...</a></li>

</ul>
</details>

**标签**: `#security incident`, `#ZeroTier`, `#networking`, `#incident response`, `#credential exposure`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布首个稳定版](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 项目宣布发布 1.0 版本，作为该去中心化、注重匿名的点对点网络的第一个稳定版，面向希望运行此类网络的用户。Hacker News 讨论称，这一同名新项目与 Ian Clarke 有关，旧实现已更名为 Hyphanet，新版改用 Rust，而旧版使用 Java。现有材料没有给出支持平台、升级兼容性、匿名保证或治理机制等发布细节，相关说法也无法据此独立核实。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「从 Locutus 到 Freenet 1.0 的更名与分家」** Freenet 1.0 是这一项目的首个稳定版本，但它延续的并非早期同名网络：据 Freenet 官方历史页面，原版 Freenet 已于 2023 年 3 月剥离并更名为 Hyphanet，而内部代号“Locutus”的全新架构则接过 Freenet 这一名称。项目的架构师、Freenet 非营利组织主席 Ian Clarke 在历经一年多的社区讨论后做出这一决定，以把资源集中到新架构上；新网络名称也经由社区建议与投票确定，最终“Hyphanet”取自菌丝网络。

**「社区讨论」** 一名用户报告，执行 \`freenet service uninstall\` 并关闭 macOS 应用后服务仍在运行，最后发现程序安装了 root 所有的符号链接，需要手动移除，因而认为当前版本侵入性过强。另有评论认为，若 Freenet 不能提供强匿名，它相对现有互联网就缺乏关键差异化；也有人肯定其 WebAssembly 架构，但批评各平台的 Wasm ABI 各自为政。这些均属个人体验与观点，并非社区共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://freenet.org/about/papers/">Research Papers | Freenet</a></li>
<li><a href="https://www.hyphanet.org/freenet-renamed-to-hyphanet.html">Freenet renamed to Hyphanet</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networks`, `#privacy`, `#Rust`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Ruby 4.1.0 发布，新增后量子密码支持](https://lwn.net/Articles/1116502/) ⭐️ 7.0/10

Ruby 项目按惯例在圣诞节发布年度版本，现已推出 Ruby 4.1.0。公告列出的主要变化包括降低内存占用、支持后量子密码（PQC）、改进并行执行，以及提升 ZJIT 的性能；ZJIT 是 Ruby 4.0 引入的即时编译器，定位为 YJIT 的下一代。公告仅概述这些重点，未提供具体性能数字或兼容性条件，完整细节需查阅 \`NEWS\` 文件。

rss · LWN.net · 12月25日 17:25

**「背景」** Ruby 每年圣诞节发布新版本；ZJIT 是在 Ruby 4.0 中作为 YJIT 的下一代 JIT 编译器引入的，因此 Ruby 4.1 对 ZJIT 性能的改进属于该编译器发布后的持续优化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 4.1.0 Released | Ruby - Ruby Programming Language</a></li>

</ul>
</details>

**标签**: `#Ruby`, `#programming languages`, `#post-quantum cryptography`, `#JIT compilers`, `#runtime performance`

---

<a id="item-tech-news-5"></a>
### [日本数字厅：Mynaportal 等系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日称，其运营的 Mynaportal 电子申请系统与法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号（My Number）和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常并于当天停用相关服务，目前尚未确认出现二次损害，正争取明年 1 月尽早恢复服务。该厅同时表示，上述人数可能随调查进展而变化。

telegram · zaihuapd · 12月25日 09:10

**「背景」** 日本数字厅运营的 Mynaportal 是办理与个人编号（My Number）相关行政手续的在线门户，法人设立一站式服务则供企业在线办理注册登记。这两类系统集中保存姓名、住址、个人编号和账户号码等字段，因此遭外部非法访问时，可能外泄的个人信息范围取决于系统内实际存储的数据种类；数字厅在 12 月 19 日检测到异常并当天停用相关服务。

**「影响与注意事项」** 两套系统在调查期间停用，使用 Mynaportal 办理电子申请及法人设立手续的用户需等待官方恢复服务，目标时间为明年 1 月。由于可能外泄的数据包含约 9000 人的个人编号和 1.1 万人的账户号码，涉及者应留意官方后续通报，并对以防伪冒名义索要编号或账户信息的联系保持警惕。受影响人数的最终范围仍取决于调查结果。

**标签**: `#cybersecurity`, `#data breach`, `#government systems`, `#privacy`, `#Japan`

---