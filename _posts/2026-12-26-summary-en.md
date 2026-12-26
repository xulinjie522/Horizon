---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 5 important content pieces were selected

---

**Technology News**
1. [Backdoor found in Debian anacron packages 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [ZeroTier Reports Unauthorized Access, Advises Users to Rebuild Networks](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 Stable Release Draws Debate on Anonymity, Install Behavior](#item-tech-news-3) ⭐️ 7.0/10
4. [Ruby 4.1.0 Released With PQC Support and ZJIT Gains](#item-tech-news-4) ⭐️ 7.0/10
5. [Japan Digital Agency reports unauthorized access to Mynaportal systems](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor found in Debian anacron packages 2.3-46 to 2.3-53](https://lwn.net/Articles/1116500/) ⭐️ 8.0/10

A backdoor has been discovered in Debian&\#x27;s anacron packages, affecting versions 2.3-46 through 2.3-53; it was reportedly introduced in December 2025 as a bug fix. Charlie Schaezlein reported the issue and published a Python script to check for vulnerable installations, while a report attributed to Google&\#x27;s security team says the backdoor can run a specific 4 KB payload with root privileges and that Debian was notified on December 23. An updated anacron package is available for Ubuntu, but as of the report there is no Debian Security Advisory or updated Debian package.

rss · LWN.net · Dec 25, 17:18

**「Background」** Anacron is a Linux time-based job scheduler that ensures recurring jobs still run if the machine was powered off at their scheduled time. The affected code was introduced in December 2025 in a change described as a bug fix, and the audit report says the backdoor lets an attacker execute a matching 4 KB payload with root privileges.

**「Impact」** Because the backdoor provides a local root execution path, administrators running affected versions—primarily Debian sid/testing and newer Ubuntu releases, while Debian stable and Ubuntu LTS are reported unaffected—should verify their anacron version and upgrade to 2.3-53.1 where it is available. Debian has not yet issued a security advisory or updated package, and Ubuntu&\#x27;s 26.10 backport was still pending as of December 25, so affected systems may need the provided detection script and package monitoring until fixes are fully available.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1312">oss-sec: backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://brandefense.io/security-news/anacron-package-backdoor-debian-response/">anacron package backdoor: Debian Fix and Scope - Brandefense</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#debian`, `#ubuntu`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [ZeroTier Reports Unauthorized Access, Advises Users to Rebuild Networks](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

ZeroTier disclosed that it detected unauthorized access to its systems on December 21, 2026, with the activity believed to have occurred between December 18 and 22. The company said the incident involved internal networks, databases, and limited billing data, and that code repositories may also have been affected. ZeroTier stated that attackers may have accessed hosted controller keys, which could allow them to alter user network configurations, but it could not confirm whether the keys were accessed and said there is no evidence any tampering occurred. As a precaution, the company advised users to create new networks and migrate their devices, reset multi-factor authentication, and watch for account anomalies.

telegram · zaihuapd · Dec 25, 04:13

**「What hosted controller keys control」** ZeroTier networks depend on hosted controller keys to authorize configuration changes and device membership, so suspected exposure of those keys could let an attacker alter network settings or add unauthorized devices.

**「Rebuild burden for hosted-controller users」** Customers who rely on ZeroTier&\#x27;s hosted controller face rebuilding their networks and re-enrolling devices, since a controller key an attacker obtained could allow configuration changes such as altering rules or authorizing rogue members. Teams that want to avoid that trust dependency can run their own controller, for example on MikroTik RouterOS devices or through the ZTNET web UI for private controllers.

<details><summary>References</summary>
<ul>
<li><a href="https://cyberinsider.com/zerotier-data-breach-network-security/">ZeroTier confirms data breach, urges users to recreate their ...</a></li>
<li><a href="https://manual.mikrotik.com/docs/virtual-private-networks/zerotier-controller/">Self- hosted ZeroTier controller on a hAP ax³ | RouterOS Manual</a></li>
<li><a href="https://github.com/sinamics/ztnet">sinamics/ztnet: ZTNET - ZeroTier Web UI for Private Controllers with...</a></li>

</ul>
</details>

**Tags**: `#security incident`, `#ZeroTier`, `#networking`, `#incident response`, `#credential exposure`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 Stable Release Draws Debate on Anonymity, Install Behavior](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has reached its first stable release, the item reports; the supplied material contains no release notes, system requirements, or availability details. Commenters identify it as a Rust rewrite from Ian Clarke of the earlier Java-based Freenet, which was renamed Hyphanet, and note that the newer platform is WebAssembly-based.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet 1.0 is the first stable release of the redesigned network that now carries the Freenet name, not the original Freenet codebase. According to Freenet&\#x27;s research-paper page, the original Freenet was spun off as Hyphanet in March 2023, when the ground-up redesign developed internally as “Locutus” took the Freenet name.

**「Community Discussion」** Commenters questioned whether anonymity is a sufficient differentiator, with one arguing that Freenet has &quot;essentially no USP&quot; if it lacks strong anonymity, while another defended anonymity as necessary for free speech. A separate user reported that after running \`freenet service uninstall\` and closing the macOS app, Freenet was still running, and that manually removing the remaining root-owned symlinks was required.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/papers/">Research Papers | Freenet</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralized networks`, `#privacy`, `#Rust`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Ruby 4.1.0 Released With PQC Support and ZJIT Gains](https://lwn.net/Articles/1116502/) ⭐️ 7.0/10

The Ruby project has released Ruby 4.1.0 as its annual Christmas release. The release includes reduced memory usage, post-quantum cryptography support, better parallel execution, and performance improvements to ZJIT, the just-in-time compiler introduced in Ruby 4.0 as the next generation of YJIT. The project&\#x27;s NEWS file contains the full details.

rss · LWN.net · Dec 25, 17:25

**「Background」** Ruby 4.0 introduced ZJIT as the next-generation JIT compiler following YJIT, so Ruby 4.1&\#x27;s ZJIT changes apply to a compiler that has had only one annual release cycle. Ruby&\#x27;s maintainers have also made an annual Christmas release customary.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 4.1.0 Released | Ruby - Ruby Programming Language</a></li>

</ul>
</details>

**Tags**: `#Ruby`, `#programming languages`, `#post-quantum cryptography`, `#JIT compilers`, `#runtime performance`

---

<a id="item-tech-news-5"></a>
### [Japan Digital Agency reports unauthorized access to Mynaportal systems](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan&\#x27;s Digital Agency said on December 25 that unauthorized external access to its Mynaportal e-application system and one-stop corporate incorporation service may have exposed the names and addresses of about 300,000 people. The potentially affected data includes individual numbers for roughly 9,000 people and account numbers for about 11,000 people. The agency detected an anomaly on December 19 and suspended the services that day; it has not confirmed secondary damage and is aiming to restore them in early January, while warning that the figures may change as the investigation continues.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is the Japanese government&\#x27;s online portal for e-applications, and the corporate incorporation one-stop service handles procedures for establishing companies. The potentially exposed data includes My Number personal identifiers and account numbers, which are among the sensitive identifiers held in government systems.

**「Impact」** Users of the two services face disruption until the targeted early-January restoration, and the possible exposure includes individual numbers and account numbers, which are sensitive identifiers.

**Tags**: `#cybersecurity`, `#data breach`, `#government systems`, `#privacy`, `#Japan`

---