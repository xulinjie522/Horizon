---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 51 items, 13 important content pieces were selected

---

**Technology News**
1. [Researcher releases iOS zero-day after no response from Apple](#item-tech-news-1) ⭐️ 8.0/10
2. [Comma.ai&\#x27;s OpenPilot Reaches Version 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [Go Team Sets Review Standards for LLM-Assisted Contributions](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic and OpenAI Go SDKs inflate binaries; OpenAI reports 20% cut](#item-tech-news-4) ⭐️ 7.0/10
5. [ZRuby: Experimental Ruby Implementation in Zig Combining C Parser and Rust GC](#item-tech-news-5) ⭐️ 7.0/10
6. [Principles of Loop Engineering and the Debate Over AI Agent Harnesses](#item-tech-news-6) ⭐️ 7.0/10
7. [shadow-utils privilege escalation disclosed; patched across 4.13.1–4.20.5](#item-tech-news-7) ⭐️ 7.0/10
8. [Proposed BPF patch set adds uniform cancellation and loading restriction](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s November activity data miss forecasts as investment slump deepens](#item-finance-news-1) ⭐️ 8.0/10
2. [New York Fed President Williams signals more rate hikes, citing AI-driven inflation](#item-finance-news-2) ⭐️ 7.0/10
3. [24 States Sue CFTC Over Prediction Market Rule](#item-finance-news-3) ⭐️ 7.0/10
4. [英伟达暂停向中国客户供应四款合规 AI 芯片](#item-finance-news-4) ⭐️ 7.0/10
5. [Shenzhen Issues New E-Bike Rules: 5-Year Plates, Fines Up to ¥5,000 for Illegal Modifications](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

A security researcher has publicly released an iOS zero-day exploit after reportedly receiving no response from Apple. The item provides no technical details, affected iOS versions, or full disclosure timeline beyond the claimed lack of response.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** iOS isolates each app in a sandbox, and access outside it generally requires a sandbox extension. The published hotd0g material describes abusing NSURL bookmark data—records that resolve to a URL carrying a sandbox extension—to let a malicious app reach other apps&\#x27; private data; AppleInsider reports the researcher says Apple was notified nearly five months before disclosure.

**「Impact」** Because hotd0g is described as a sandbox escape, any installed app that exploits it could reach and modify data stored by other apps, so iPhone and iPad users who install untrusted apps face exposure to their other apps&\#x27; private data. The researcher says Apple was notified nearly five months earlier, so users cannot rely on an Apple fix having shipped until the company confirms one.

**「Community discussion」** Commenters criticized Apple for not responding but also questioned the researcher’s disclosure process: one argued for warning Apple of a planned public-release date, while another said the discussion did not establish how many follow-ups occurred over the five months. Others suggested publishing a cryptographic commitment could establish priority without releasing the exploit, and one commenter claimed most current Apple exploits target unsanitized XPC interfaces, a view not substantiated in the item.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://cryptobriefing.com/ios-zero-day-hotd0g-apple-sandbox-escape/">Researcher publishes iOS sandbox escape zero day, says Apple ...</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd0g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-day disclosure`, `#vulnerability research`, `#Apple`, `#responsible disclosure`

---

<a id="item-tech-news-2"></a>
### [Comma.ai&\#x27;s OpenPilot Reaches Version 1.0](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai&\#x27;s open-source driver-assistance system, OpenPilot, has reached version 1.0 for users running the software. The supplied material does not describe the release&\#x27;s specific new capabilities, compatible vehicles, or availability, so the practical changes from earlier versions are unclear. The announcement prompted discussion focused on the system&\#x27;s end-to-end driving approach, its training-data scale, and its safety record.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「Background」** Openpilot began as a 0.1 alpha ten years before this release, and comma.ai had previously framed 1.0 as the point where end-to-end longitudinal control would graduate from Experimental to Chill mode. The 1.0 announcement describes a single driving model learned end-to-end from 10 million minutes of human driving, with steering, gas, and brakes all coming from that model.

**「Regulatory exposure」** OpenPilot 1.0 ships while comma.ai&\#x27;s aftermarket driver-assistance devices are the subject of a formal NHTSA Office of Defects Investigation Preliminary Evaluation opened on September 24, 2026, covering five crashes in which equipped vehicles struck stopped or slow-moving vehicles in their own lane; two of those crashes killed three people. Owners of supported vehicles are therefore running software whose safety claims will be judged against an open federal defect investigation, and developers building on the open-source stack should expect the system&\#x27;s lane-keeping and stopped-vehicle behavior to draw scrutiny beyond the release notes.

**「Community discussion」** Commenters weighed positive firsthand experience—one six-year user said OpenPilot had saved hundreds of hours of otherwise boring driving, and another called it a major quality-of-life improvement for stop-and-go commuting—against safety concerns, with one commenter citing an NHTSA document for two crashes and three fatalities. Others questioned whether 10 million minutes of training data covers enough edge cases and suggested positioning the system as a driving coach rather than as autonomous driving.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://www.rivianforums.com/forum/threads/comma-ai-openpilot-update-watch-it-in-action-on-gen1-rivian-video.39647/page-35">Comma AI / OpenPilot Update -- Watch it in Action... -- Rivianforums.com</a></li>
<li><a href="https://electrek.co/2026/09/24/comma-ai-openpilot-nhtsa-investigation-crashes/">NHTSA investigates comma.ai’s openpilot over 5 crashes that ...</a></li>
<li><a href="https://static.nhtsa.gov/odi/inv/2026/INOA-PE26007-17274.pdf">ODI RESUME OFFICE OF DEFECTS INVESTIGATION - static.nhtsa.gov</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>

</ul>
</details>

**Tags**: `#autonomous driving`, `#open source`, `#AI`, `#ADAS`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Go Team Sets Review Standards for LLM-Assisted Contributions](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go team’s blog post sets out how LLM-assisted contributions should be reviewed, insisting that authors review and stand behind their own code and that foundational software such as operating systems, libraries, compilers, and databases meet stricter quality criteria. Rather than banning LLMs, the post treats unreviewed submissions as unacceptable and unprofessional to hand to maintainers, and says an author’s reputation is at stake. The post is guidance on norms and accountability, not a reported technical change.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Background」** Go&\#x27;s contribution expectations already place responsibility on authors to self-review their changes and ensure code and documentation meet project standards. The new guidance applies that same framework to LLM-generated material, including curating model output during self-review.

**「Impact」** Contributors to Go and similar foundational projects should expect to explain and defend LLM-assisted changes during review; the post places that burden on authors rather than maintainers while stopping short of a ban on LLM use.

**「Community Discussion」** Commenters broadly welcomed the stance, with one arguing that banning LLMs is unenforceable while holding authors to “explain and defend every line in review” puts the filter where it works. A founder noted that open source code can already be used by anyone, so LLMs change little for SpiceDB, while another commenter predicted teams will adopt a middle ground combining human understanding with LLM output rather than an outright ban.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Go Contributions in the LLM Era - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#go`, `#open source`, `#llm code generation`, `#software engineering culture`, `#ai policy`

---

<a id="item-tech-news-4"></a>
### [Anthropic and OpenAI Go SDKs inflate binaries; OpenAI reports 20% cut](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

A technical write-up examined how the Anthropic and OpenAI Go SDKs can inflate a Go binary by tens of megabytes—the author reports 75 MB—and why method pruning fails to strip the unused code. An OpenAI API engineer responding in the comments said the team looked into the post and immediately cut 20% from the OpenAI Go SDK&\#x27;s binary size via a commit. The engineer added that further trims are under consideration, including a Responses API endpoint-only package. No comparable reduction for Anthropic&\#x27;s SDK was reported in the discussion.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Why Go&\#x27;s linker didn&\#x27;t trim the SDKs」** Go builds normally rely on the linker to drop unreachable code, so importing a library does not usually mean shipping every function it contains. This case is an exception: the author&\#x27;s small Go project produced a binary over 100 MB, with 75 MB traced to the Anthropic and OpenAI SDKs, and replacing them with roughly 100 lines of direct API calls yielded a binary about 4x smaller. In the discussion, a developer shipping a Go desktop agent with the same SDKs reported that \`html/template\` was only one of four dependencies disabling method pruning, alongside gRPC&\#x27;s \`x/net/trace\` and a GUI framework&\#x27;s use of reflection.

**「Impact」** For Go developers shipping AI features, the SDKs&\#x27; size cost is not only the SDK code itself: dependencies such as \`html/template\` and gRPC&\#x27;s \`x/net/trace\` can disable method pruning, so auditing those blockers is a concrete way to reduce binary size. OpenAI says a commit made after the post cut 20% of its SDK&\#x27;s binary size, but the smaller Responses API-only package is still only under discussion.

**「Community discussion」** Commenters reported workarounds: one built a Go agent harness that calls seven providers&\#x27; APIs directly, including streaming, adding about 0.2 MB to the binary, while a developer of the Juggler Go desktop agent said it kept multi-platform downloads around 30 MB by identifying four code paths that disabled method pruning. Another commenter attributed such bloat to a broader “vibecoding” indifference to resource use, noting that idle ChatGPT or Claude browser tabs can consume roughly half a gigabyte each.

<details><summary>References</summary>
<ul>
<li><a href="https://jo3-l.dev/posts/chonky-sdk/">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>

</ul>
</details>

**Tags**: `#Go`, `#SDK bloat`, `#binary size`, `#AI tooling`, `#open source`

---

<a id="item-tech-news-5"></a>
### [ZRuby: Experimental Ruby Implementation in Zig Combining C Parser and Rust GC](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

Aaron Patterson \(tenderlove\) has published ZRuby, an experimental Ruby implementation written in Zig, on GitHub. The project mixes languages and components: it uses a C parser and a garbage collector written in Rust, a combination commenters described as an unusual mix, with one asking about the experience of using the MMTk GC framework from Zig. Patterson said the project is a hobby effort, pointed to a roadmap he posted on the Zig forum, and said he plans to write more about it over the holiday break. No release, benchmark figures, or Ruby feature-coverage claims were included in the supplied material.

hackernews · ksec · Dec 15, 15:31 · [Discussion](https://news.ycombinator.com/item?id=50906148)

**「Background」** According to its repository, ZRuby targets Ruby master \(listed as 4.1\), uses Prism as its parser and MMTk for garbage collection, and keeps object relationships and internals close to CRuby; its VM is register-based and uses a register transfer language. That GC choice differs from CRuby&\#x27;s existing mark-sweep-compact collector, which a RubyEvents talk describes as effective but lacking modern optimizations such as parallelism and alternative algorithms.

**「Community discussion」** Commenters focused on the hybrid architecture, with one noting the Zig implementation uses a C parser and a Rust garbage collector and asking how MMTk worked in practice in Zig. Another contributor to the pure-Rust mruby/edge VM suggested a possible adoption path for a new Ruby implementation: target most Ruby features, provide faster alternatives for excluded ones, and use tooling to help port existing codebases. A commenter also highlighted an unfamiliar repository file \(VOUCHER\) and said they would be interested to see how the approach works in practice.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tenderlove/zruby">GitHub - tenderlove/ zruby : A Ruby implementation in Zig · GitHub</a></li>
<li><a href="https://www.rubyevents.org/talks/modular-garbage-collectors-in-ruby">Modular Garbage Collectors in Ruby | RubyEvents.org</a></li>

</ul>
</details>

**Tags**: `#Ruby`, `#Zig`, `#programming languages`, `#garbage collection`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Principles of Loop Engineering and the Debate Over AI Agent Harnesses](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

The essay “Principles of Loop Engineering,” discussed on Hacker News, addresses principles for designing iterative feedback loops in AI-assisted software engineering, according to the item’s summary. The supplied item does not include the article body, so its specific recommendations and any supporting evidence are unavailable. Commenters debated whether elaborate agent harnesses remain necessary, with one developer arguing that frontier models can now handle long-horizon tasks well enough that detailed instructions replace much of that machinery, and another arguing that TDD-style feedback remains valuable for preventing regressions.

hackernews · goatley · Dec 15, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50903585)

**「Context」** Loop engineering is the practice of designing iterative feedback loops in which an AI coding agent acts, evaluates its output, and receives corrections so it can continue autonomously; as the essay frames it, this depends first on clearly understanding what the loop is iterating toward. The approach sits atop the agent harness—the prompts, tools, and instructions around a model—which Horizon&\#x27;s December 4 digest previously highlighted in a reported write-up claiming that harness-only tuning matched RL fine-tuning gains on AutomationBench. That earlier claim is relevant because commenters here debate whether such elaborate harnesses remain necessary as frontier models improve at long-horizon tasks.

**「Community Discussion」** Commenters disagreed over whether elaborate agent harnesses are still needed: one reported that complex harnesses built to keep agents on track can now be replaced by detailed instructions to frontier models, while another argued that feedback-driven practices such as TDD remain useful for anchoring behavior and preventing regressions. A separate commenter described building a ticket-based “software factory” for more than 100 integrations after a desktop meta-harness approach became unwieldy.

<details><summary>References</summary>
<ul>
<li><a href="https://jonathannen.com/principles-of-loop-engineering/">Principles of Loop Engineering</a></li>
<li><a href="https://www.reddit.com/gallery/1ybyb53">2026-12-04 — Harness-only tuning matched RL on Nemotron 3.5 Super, write-up claims</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#software engineering`, `#LLM coding`, `#feedback loops`, `#developer tools`

---

<a id="item-tech-news-7"></a>
### [shadow-utils privilege escalation disclosed; patched across 4.13.1–4.20.5](https://lwn.net/Articles/1114185/) ⭐️ 7.0/10

Alejandro Colomar has disclosed a decades-old local privilege escalation vulnerability in shadow-utils that can be exploited when the package is used with the AccountsService D-Bus service. Patched releases were published as shadow-utils 4.20.5, 4.19.5, 4.18.1, 4.17.5, 4.16.1, 4.15.4, 4.14.9, and 4.13.1. Colomar advises upgrading immediately for systems using AccountsService, and considering an upgrade soon for those that are not, warning that older versions should be assumed vulnerable. The supplied announcement does not include a CVE identifier, technical mechanics, or mitigation details.

rss · LWN.net · Dec 15, 14:56

**「Background」** shadow-utils provides the standard Linux utilities for managing user accounts and shadow password files, while AccountsService is a D-Bus service that exposes account information and related operations. The reported flaw is in shadow-utils but is reachable when AccountsService is in use, so the advisory treats AccountsService deployment as the condition that makes immediate upgrading especially urgent.

**「Impact」** Administrators of systems running AccountsService, which is common on modern Linux desktops, should treat the fix as urgent: the flaw, tracked as CVE-2026-150246 and described by Red Hat as a &quot;Prefix symlink race to root,&quot; lets an unprivileged local user become root where a root daemon such as AccountsService invokes shadow-utils. Systems without such a daemon have lower exposure according to the maintainer&\#x27;s guidance, but should still move to the patched point releases for their branch, spanning 4.13.1 through 4.20.5.

<details><summary>References</summary>
<ul>
<li><a href="https://freenode.net/article/decades-old-shadow-utils-bug-yields-local-root-via-accountsservice">Decades-old shadow-utils bug yields local root via ...</a></li>
<li><a href="https://bugzilla.redhat.com/show_bug.cgi?id=2596984">2596984 – (CVE-2026-150246) CVE-2026-150246 shadow-utils ...</a></li>
<li><a href="https://www.cyberoly.com/post/decades-old-privilege-escalation-bug-hits-linux-shadow-utils">Decades-old privilege escalation bug hits Linux shadow-utils</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#privilege-escalation`, `#shadow-utils`, `#accounts-service`

---

<a id="item-tech-news-8"></a>
### [Proposed BPF patch set adds uniform cancellation and loading restriction](https://lwn.net/Articles/1112695/) ⭐️ 7.0/10

Kumar Kartikeya Dwivedi has proposed a BPF patch set that gives BPF programs a uniform way to be canceled mid-execution, replacing separate handling for cases such as overly long loops, excessive stack use, and explicit bpf\_throw\(\) calls. The mechanism lets the kernel automatically release resources held by a canceled BPF program, potentially allowing cancellation in more circumstances. The patch set also introduces a security restriction on how such BPF programs can be loaded. It is a proposal under review, not a merged kernel feature.

rss · LWN.net · Dec 15, 14:50

**「Prior BPF exception work」** BPF exception handling has been built incrementally: an April 2024 LWN report on cleanup after BPF exceptions noted that Kumar Kartikeya Dwivedi had worked on the feature since mid-2023, beginning with a patch set for basic stack unwinding. The current proposal extends that work toward a single mechanism for canceling a program and releasing its resources automatically.

**「Impact」** BPF developers whose programs could be canceled mid-execution would need to account for automatic resource cleanup and the proposed program-loading restriction, but neither requirement applies to deployed kernels unless the patch set is merged.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/969185/">Cleaning up after BPF exceptions - LWN.net</a></li>

</ul>
</details>

**Tags**: `#BPF`, `#Linux kernel`, `#patch set`, `#resource management`, `#kernel security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s November activity data miss forecasts as investment slump deepens](https://www.cnbc.com/2026/12/15/china-economy-retail-sales-november.html) ⭐️ 8.0/10

China&\#x27;s November activity indicators missed economist forecasts, led by fixed-asset investment—spending on projects such as buildings, machinery and infrastructure—for the first 11 months contracting 8.9% from a year earlier, its sharpest drop since April 2020 and worse than the 8.3% decline expected in an LSEG poll, while retail sales rose 0.5% and industrial output 4.6%.

rss · CNBC Finance · Dec 15, 03:30

**「Background」** The data followed Beijing&\#x27;s annual Central Economic Work Conference, which ended Dec. 10, and came as a prolonged property downturn continued to weigh on activity, with real estate investment for the first 11 months down 22.1% from a year earlier.

**Tags**: `#China economy`, `#macroeconomic data`, `#fixed-asset investment`, `#real estate`, `#retail sales`

---

<a id="item-finance-news-2"></a>
### [New York Fed President Williams signals more rate hikes, citing AI-driven inflation](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 7.0/10

New York Fed President John Williams said Tuesday that further rate increases will likely be appropriate next year because inflation remains too high, citing persistent AI-driven price pressures alongside tariffs and energy costs. His forecast follows the Fed&\#x27;s quarter-point hike last week to a 4%–4.25% range, with FOMC officials indicating they see at least two more increases in 2027.

rss · CNBC Finance · Dec 15, 20:34

**「Background」** Williams&\#x27;s remarks followed the Fed&\#x27;s December meeting, its second rate hike of 2026, which lifted the benchmark federal funds rate by a quarter percentage point to 4%–4.25%.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chase.com/personal/investments/learning-and-insights/article/december-2026-federal-reserve-raises-rates-25-basis-points">Fed Raises Rates 25 Basis Points at December Meeting... | Chase</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#AI economy`

---

<a id="item-finance-news-3"></a>
### [24 States Sue CFTC Over Prediction Market Rule](https://www.cnbc.com/2026/12/14/24-states-challenge-cftcs-prediction-market-rule.html) ⭐️ 7.0/10

A bipartisan coalition of 24 states sued the Commodity Futures Trading Commission on Monday, December 14, 2026, seeking to vacate its newly finalized rule on prediction markets, which the states argue lets the federal regulator permit sports gambling and overrides state authority over betting. The same day, the Massachusetts Supreme Judicial Court upheld a preliminary injunction likely barring prediction market Kalshi from offering sports event contracts in that state, while Kalshi said it expects the dispute to reach the U.S. Supreme Court.

rss · CNBC Finance · Dec 15, 00:06

**「Background」** The CFTC proposed the rule in June and finalized it this month after attorneys general from 44 states urged it not to in public comments. The fight follows a 2-1 Third Circuit ruling that Kalshi&\#x27;s sports event contracts are &quot;swaps,&quot; a decision already appealed to the Supreme Court.

**「Who is affected」** The case will help decide whether platforms such as Kalshi and Polymarket can keep offering sports event contracts under federal CFTC oversight, or whether residents of the suing states must use state-licensed sportsbooks instead.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scotusblog.com/2026/12/a-collision-between-markets-the-kalshi-litigation-before-the-court/">A collision between markets: The Kalshi litigation before the ...</a></li>
<li><a href="https://bitcoinist.com/us-states-cftc-prediction-markets-lawsuit/">24 US States Sue CFTC Over New Prediction Markets Rule</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#prediction markets`, `#CFTC`, `#sports betting`, `#litigation`

---

<a id="item-finance-news-4"></a>
### [英伟达暂停向中国客户供应四款合规 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

据路透社援引两名知情人士报道，英伟达已通知中国客户，暂停供应 L20 以及 RTX Pro 5000、RTX Pro 6000D 等四款符合美国出口管制规定的 AI 芯片，并取消了原定 12 月小批量交付 RTX Pro 5500 的计划。报道称，暂停发货的原因和持续时间目前尚不清楚。

telegram · zaihuapd · Dec 15, 06:31

**「Background」** The affected chips were designed to fit within U.S. export-control thresholds so they could still be sold in China, and Nvidia had expected the RTX Pro 5500 to begin commercial deliveries in the first quarter of 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/nvidia-quietly-cuts-china-even-legal-chips-megaspeed-scandal-spirals">Nvidia Quietly Cuts Off China Even On Legal Chips As... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#Nvidia`, `#export controls`, `#China`, `#supply chain`

---

<a id="item-finance-news-5"></a>
### [Shenzhen Issues New E-Bike Rules: 5-Year Plates, Fines Up to ¥5,000 for Illegal Modifications](https://www.sz.gov.cn/cn/xxgk/zfxxgj/zcfg/content/post_13112454.html) ⭐️ 7.0/10

Shenzhen published a new e-bike management regulation on December 15, effective January 15, 2027, that sets a five-year validity period for license plates counted from registration and fines of 500 to 5,000 yuan for individuals who illegally modify their vehicles. Businesses committing serious violations face fines up to 100,000 yuan.

telegram · zaihuapd · Dec 15, 11:21

**「Background」** The 59-article municipal government order says the five-year plate term is not a mandatory vehicle scrapping deadline—plates can be extended for two years at a time if requested within 90 days of expiry—while detailed rules on total-quantity controls and a driver points system remain to be published.

**「Who Is Affected」** The rules would bind Shenzhen&\#x27;s many e-bike users, including delivery riders, as well as repair shops and online sellers, who are also barred from posting e-bike modification information online.

**Tags**: `#Shenzhen`, `#electric bicycles`, `#regulation`, `#transport policy`, `#fines`

---