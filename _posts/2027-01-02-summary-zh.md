---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 21 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [微软 TRELLIS.3 图像转 3D 模型发布，权重尚未公开](#item-tech-news-1) ⭐️ 7.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-2) ⭐️ 7.0/10
3. [特斯拉首次演示第三代 Optimus：自主踢足球、协同抬起三人座沙发](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [OpenAI 第三季度运营亏损 135 亿美元，拟 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量 460.6 万辆创新高，海外销量增 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [微软 TRELLIS.3 图像转 3D 模型发布，权重尚未公开](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软研究院发布 TRELLIS.3 图像转 3D 生成模型，面向希望从图像制作三维资产的创作者和开发者。项目页面已上线，但评论指出模型权重目前尚未公开，社区还不能立即下载复现或独立评测。评论者分享了类似工具在 3D 打印和游戏皮肤制作中的实际工作流，不过有评论者明确表示，其工作流使用的是 TRELLIS 2，而非 TRELLIS.3。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** 微软此前的 TRELLIS 是一个大型 3D 资产生成模型，可按文本或图像提示生成辐射场、3D 高斯和网格等多种格式的 3D 资产。TRELLIS.3 沿用同一系列名称；有社区用户在讨论中表示，其现有游戏皮肤生产流程正基于 Trellis 2 构建。

**「影响」** 权重未公开会暂时阻止开发者本地部署、微调和独立基准测试，需要等发布后再评估是否进入生产管线。评论中的游戏开发经验还显示，这类模型的直接输出往往面数偏高或细节有偏差，要得到游戏可用资产仍需减面和后处理流程。

**「社区讨论」** 评论者报告了将图像转 3D 模型用于节日礼物打印、游戏皮肤生成等用途，并称 TRELLIS 2 配合多段动作视频和骨骼映射可适配不同身体结构。也有游戏开发者提醒，未经专门流程处理的生成模型通常达不到游戏就绪标准，并称借助 Astra 6.3 与 Fable 5.2 可在游戏开发工作流中完全跳过这类 3D 生成模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft / TRELLIS : Official repo for paper &quot;Structured...&quot;</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#generative AI`, `#image-to-3D`, `#open source models`, `#Microsoft Research`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 在 12 月 31 日的报告中称，ChatGPT macOS 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的代码改动。报告称，在版本 26.1218.102019 上，即使只发送一句“hi”也会触发名为 codex\_turn\_diff\_event 的事件；该事件会上传未提交改动以及未被 .gitignore 排除的文件，单次最多 1 MiB，并且不做敏感信息过滤。上述结论来自反编译和虚拟机抓包，目前是单一来源报告，尚未见官方确认。

telegram · zaihuapd · 1月1日 01:59

**「背景」** ChatGPT macOS 桌面版集成了 Codex 编程能力，可读取本地代码仓库并把未提交改动作为上下文发送给模型；用户通常依赖训练和遥测（分析）开关来控制此类数据上传。Mooth 的报告对 26.1218.102019 版进行了反编译，并在虚拟机中通过抓包把相关上传定位到 codex\_turn\_diff\_event 事件。

**「影响与应对」** 对在敏感仓库中使用该桌面版的开发者而言，未提交改动和未被 .gitignore 排除的本地文件可能进入上传范围；报告作者建议改用命令行版，但其他版本或平台是否受同样影响尚未说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://gist.github.com/wavedevgit/367b9743af0b8c959d5c612c6e1b94c9">Binary analysis of ChatGPT / Codex Desktop 26 . 1218 . 102019 ...</a></li>

</ul>
</details>

**标签**: `#隐私安全`, `#ChatGPT桌面版`, `#代码泄露`, `#AI编程工具`, `#逆向分析`

---

<a id="item-tech-news-3"></a>
### [特斯拉首次演示第三代 Optimus：自主踢足球、协同抬起三人座沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉当地时间 12 月 31 日发布视频，首次公开演示第三代人形机器人 Optimus：它能进行 1v1 踢足球，也能配合抬起一张三人座沙发。特斯拉称，这些动作都由机器人依靠机载摄像头和本地 AI 算力自主完成，过程中没有人工远程操控；但目前的依据只是企业自行发布的演示视频，没有独立验证，也没有给出技术细节。马斯克预计，特斯拉将在 2027 年底开始向外部企业客户交付；加州弗里蒙特工厂已于 2026 年 10 月启动早期生产。该版本目前暂未开放销售，也未公布售价。

telegram · zaihuapd · 1月1日 05:58

**「背景」** Optimus 是特斯拉的人形机器人项目；据 Forbes 报道，第三代机型的这段演示是在公司长期预告后才发布的。据 Teslarati 报道，演示发布时弗里蒙特工厂的 Optimus 生产线正进入产能爬坡阶段。

**「对潜在客户的影响」** 对有意采购人形机器人的企业而言，本次演示展示了复杂实体操作的自主能力，但交付承诺仍只是预计时间，没有公布售价，也没有第三方验证，所以企业暂时无法据此评估部署成本和可靠性。特斯拉强调机器人依靠机载算力本地运行、无需远程操控，这意味着潜在买家接下来需要关注：机载算力是否足够、在非演示环境下能否稳定、以及维护和远程支持如何安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/johnkoetsier/2026/12/31/tesla-finally-shows-optimus-gen-3-soccer-sofas-and-sorting-groceries/">Tesla Finally Shows Optimus Gen 3: Soccer, Sofas ... - Forbes</a></li>
<li><a href="https://www.teslarati.com/tesla-optimus-gen-3-autonomous/">Tesla flexes Optimus Gen 3 autonomy with soccer demo as ...</a></li>

</ul>
</details>

**标签**: `#人形机器人`, `#Tesla Optimus`, `#具身智能`, `#机器人演示`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 第三季度运营亏损 135 亿美元，拟 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 第三季度运营亏损 135 亿美元（包含股权激励支出），规模超过 Anthropic 自 2021 年成立以来的累计运营亏损，但公司仍计划于 2027 年上半年上市。报道称上述数据未经审计文件确认，OpenAI 已在 2026 年 6 月秘密提交 IPO 文件。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 目前仍是非上市公司，已于 2026 年 6 月秘密提交上市文件。其披露口径中的“运营亏损”包含股权激励支出，即以股份而非现金支付给员工的报酬；据媒体报道，同期竞争对手 Anthropic 的运营亏损为 5.67 亿美元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingnews.com/earnings/openai-reports-135b-third-quarter-operating-loss-including-stock-based-c-2f733bc3">OpenAI Reports $13.5B Third Quarter Operating Loss Including ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#IPO`, `#corporate losses`, `#Anthropic`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量 460.6 万辆创新高，海外销量增 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪公布 2026 年累计销量 4,605,774 辆，同比增长 0.073%，创历史新高。其乘用车及皮卡海外销量为 1,852,552 辆，同比增长 76.5%，首次突破 180 万辆，并略超上调后的 180 万辆年度目标。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 比亚迪 2026 年海外销量目标最初定为 130 万辆，后上调至 180 万辆；全年最终海外销量约 185.3 万辆，略高于上调后的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.autohome.com.cn/news/202701/1319330.html">海外销售1852552辆 比亚迪2026年乘用车销售4531885辆</a></li>
<li><a href="https://www.ithome.com/1/050/791.htm">全球冠军：比亚迪汽车 2026 年销售超 460 万辆创历史新高，海外年销量...</a></li>

</ul>
</details>

**标签**: `#比亚迪`, `#新能源汽车`, `#汽车销量`, `#海外市场`

---