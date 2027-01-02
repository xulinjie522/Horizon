---
layout: default
title: "Horizon Summary: 2027-01-02 (EN)"
date: 2027-01-02
lang: en
---

> From 21 items, 5 important content pieces were selected

---

**Technology News**
1. [Microsoft&\#x27;s TRELLIS.3 image-to-3D model debuts without weights](#item-tech-news-1) ⭐️ 7.0/10
2. [Report: ChatGPT macOS App Uploads Code With Privacy Switches Off](#item-tech-news-2) ⭐️ 7.0/10
3. [Tesla demos third-gen Optimus playing soccer and lifting a three-seat sofa](#item-tech-news-3) ⭐️ 7.0/10

**Financial News**
1. [OpenAI Posts $13.5 Billion Quarterly Operating Loss, Still Targets First-Half 2027 IPO](#item-finance-news-1) ⭐️ 7.0/10
2. [BYD 2026 sales reach record 4.6 million as overseas volume jumps 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Microsoft&\#x27;s TRELLIS.3 image-to-3D model debuts without weights](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft has introduced TRELLIS.3, a new image-to-3D generative model presented on a project page. As of publication, model weights have not been released, according to commenters, so the model cannot yet be run locally or independently evaluated. The announcement is drawing attention for practical 3D workflows, including 3D printing and game-asset generation, though immediate use is limited by the missing weights.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background」** TRELLIS is Microsoft&\#x27;s large 3D asset generation model, which takes text or image prompts and outputs 3D assets in formats including radiance fields, 3D Gaussians, and meshes. The TRELLIS.3 repository describes a change to how image input is handled: up to 8 reference images of the same object — photos, clay renders, detail close-ups, or views from different angles — can be mixed and matched.

**「Impact」** Developers and hobbyists who want to use TRELLIS.3 in local 3D-printing or game-development pipelines cannot do so until weights are published. One commenter who uses TRELLIS 2 for animated game skins specifically notes that the current release lacks weights.

**「Community discussion」** Commenters described practical image-to-3D workflows ranging from personalized 3D-printed napkin holders to a prompt-based game-skin pipeline built on TRELLIS 2 with video-driven bone mapping. Others cautioned that generative 3D outputs often need cleanup to become game-ready, with one reporting better results from other tools such as Astra.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft / TRELLIS : Official repo for paper &quot;Structured...&quot;</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#generative AI`, `#image-to-3D`, `#open source models`, `#Microsoft Research`

---

<a id="item-tech-news-2"></a>
### [Report: ChatGPT macOS App Uploads Code With Privacy Switches Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A report published by Mooth on December 31 claims that the ChatGPT desktop app continues to upload local repository changes in plaintext even after the training and telemetry switches are turned off, with each upload limited to 1 MiB. According to the report, on macOS version 26.1218.102019 the upload is triggered even by sending only “hi,” and the event, named codex\_turn\_diff\_event, includes uncommitted changes and files not excluded by .gitignore without filtering for sensitive information. The report is based on decompilation and packet capture in a virtual machine; the supplied material contains no official confirmation from OpenAI or independent verification of the claimed behavior.

telegram · zaihuapd · Jan 1, 01:59

**「Background」** ChatGPT&\#x27;s desktop app bundles Codex, OpenAI&\#x27;s coding agent, which can inspect files in a local repository and produce a diff of working-tree changes. The app exposes separate settings for model training and analytics telemetry, and the report says the code-diff upload occurs even when both are disabled. The report states that it confirmed the behavior through static analysis of the official macOS arm64 build and HTTPS interception in an isolated virtual machine using synthetic files.

**「Impact」** Developers using the desktop app on sensitive repositories could expose source changes despite disabling privacy-related settings, so the report recommends switching to the command-line version for those repositories until the behavior is confirmed or addressed.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://gist.github.com/wavedevgit/367b9743af0b8c959d5c612c6e1b94c9">Binary analysis of ChatGPT / Codex Desktop 26 . 1218 . 102019 ...</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**Tags**: `#隐私安全`, `#ChatGPT桌面版`, `#代码泄露`, `#AI编程工具`, `#逆向分析`

---

<a id="item-tech-news-3"></a>
### [Tesla demos third-gen Optimus playing soccer and lifting a three-seat sofa](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

Tesla published a video on December 31 showing its third-generation Optimus humanoid robot for the first time, with the machine playing one-on-one soccer and teaming up to lift a three-seat sofa. Tesla says all the motions were performed autonomously using onboard cameras and local AI compute, without human teleoperation. The version is not yet on sale and no price has been disclosed, although Tesla began early production at its Fremont, California factory in October 2026. Elon Musk expects deliveries to external enterprise customers to start at the end of 2027, a timeline that remains a company projection.

telegram · zaihuapd · Jan 1, 05:58

**「Background」** The Gen 3 demonstration was a long-promised reveal: Forbes described the 159-second video released December 31 as finally showing Tesla&\#x27;s Optimus doing substantive work, after Tesla had repeatedly said such footage was coming. Coverage also ties the unveiling to Tesla&\#x27;s Fremont robot line, which reports describe as ramping up production of the new version.

**「Impact」** For organizations evaluating humanoid robots for manufacturing or logistics work, the demonstration provides no procurement basis yet: the robot is not on sale, pricing is undisclosed, and the autonomy claim rests on Tesla&\#x27;s own video without independent verification or technical detail.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/johnkoetsier/2026/12/31/tesla-finally-shows-optimus-gen-3-soccer-sofas-and-sorting-groceries/">Tesla Finally Shows Optimus Gen 3: Soccer, Sofas ... - Forbes</a></li>
<li><a href="https://www.teslarati.com/tesla-optimus-gen-3-autonomous/">Tesla flexes Optimus Gen 3 autonomy with soccer demo as ...</a></li>
<li><a href="https://www.arageek.com/en/tesla-unveils-optimus-gen-3-robots-playing-football-and-moving-a-sofa-without-teleoperation">Tesla unveils Optimus Gen 3 robots playing football and ...</a></li>

</ul>
</details>

**Tags**: `#人形机器人`, `#Tesla Optimus`, `#具身智能`, `#机器人演示`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI Posts $13.5 Billion Quarterly Operating Loss, Still Targets First-Half 2027 IPO](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

OpenAI posted a $13.5 billion operating loss in the third quarter, including stock-based compensation — more than rival Anthropic&\#x27;s total operating losses since its 2021 founding — according to a Financial Times report on unaudited figures. OpenAI, which confidentially filed for an IPO in June 2026, still plans to go public in the first half of 2027.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** OpenAI confidentially filed for an IPO in June 2026, a step that lets a company prepare a listing before its financial statements become public; the quarterly loss figures reported here remain unaudited.

**Tags**: `#OpenAI`, `#AI industry`, `#IPO`, `#corporate losses`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [BYD 2026 sales reach record 4.6 million as overseas volume jumps 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD reported 2026 full-year sales of 4,605,774 vehicles, a record high but up only 0.073% from 2025. Overseas sales of passenger cars and pickups reached 1,852,552, up 76.5% year on year and the first time above 1.8 million, slightly beating a full-year target that BYD had raised from 1.3 million at the start of 2026.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** 比亚迪在2026年初将海外年销量目标定为130万辆，随后上调至180万辆，最终全年海外销量略超这一目标。

**Tags**: `#比亚迪`, `#新能源汽车`, `#汽车销量`, `#海外市场`

---