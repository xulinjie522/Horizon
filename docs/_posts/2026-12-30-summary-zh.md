---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 32 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-1) ⭐️ 8.0/10
2. [新公开的 26 年 glibc 漏洞可经 OUTPUT\_CHARSET 提权至 root](#item-tech-news-2) ⭐️ 7.0/10
3. [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 发布 Cloud TPU 图像与视频生成后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-1) ⭐️ 7.0/10
2. [OpenAI 被曝明年开卖自研芯片并扩大广告业务](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化体系](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认其托管 Gemini 模型的独立云测试环境在 12 月 24 日至 25 日遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了广泛提供的 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并称没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型不在受影响范围内。谷歌表示正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试正在持续增多；上述影响范围目前来自谷歌的说明，仍有待独立确认。

telegram · zaihuapd · 12月29日 14:30

**「背景」** 公告使用的是“模型代码副本”这一表述，并未说明被复制内容是否包括模型权重；在评估知识产权暴露范围时，代码与权重的区分是关键。Gemini 4 Hydrogen 和 Gemini 4 Carbon 均属谷歌已广泛提供的模型，而事发系统被描述为独立云测试环境，谷歌据此称未发布模型、客户及训练数据未受影响。

**「影响」** 按谷歌的说法，此次被窃取的是 Gemini 4 Hydrogen 与 Gemini 4 Carbon 这两款已广泛提供的 Gemini 模型代码副本，而非客户、用户或训练数据，因此直接受损的是谷歌的模型知识产权，下游使用者的数据安全并非直接受影响面。对依赖这两款模型的企业与开发者来说，谷歌“没有迹象显示模型被篡改”的表态是其继续使用的前提，但该说法目前仅出自谷歌自身，尚未获得独立验证。彭博社将此事描述为针对主要 AI 开发商的首批已知成功网络攻击之一，而《卫报》报道谷歌同时提及针对其模型的“蒸馏”尝试，表明后续风险防控重点将落在监测模型代码的复制与蒸馏行为上。

**「社区讨论」** 有评论者指出，公告在称攻击者获取“模型代码副本”之后又表示未访问其他模型，措辞含糊；并推测被窃可能涉及推理引擎等组件，而非模型本身。另有评论认为，即便没有用户数据泄露，专有模型代码流失仍是对谷歌安全防护的一次打击，也有人质疑谷歌为何在用户未受影响的情况下主动公开此事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI models</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code">Google Says Hacker Stole Gemini AI Model Code in Cloud Breach</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#Google Gemini`, `#数据泄露`, `#模型知识产权`, `#事件响应`

---

<a id="item-tech-news-2"></a>
### [新公开的 26 年 glibc 漏洞可经 OUTPUT\_CHARSET 提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 7.0/10

新近公开的一项 glibc 漏洞显示，本地用户可以滥用 OUTPUT\_CHARSET 环境变量并利用 gconv 模块加载机制，绕过 glibc 的环境变量黑名单，从而获得 root 权限。该缺陷已存在 26 年，攻击路径限于本地，且实际影响取决于具体调用条件。披露材料将问题描述为黑名单遗漏与恶意 gconv 字符集模块相结合，而非可远程触发的漏洞。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景：glibc 的 setuid 环境变量黑名单与 gconv」** glibc 在以 setuid/setgid 方式运行时会屏蔽一批能影响动态加载的环境变量，防止特权进程被诱导载入攻击者控制的代码，而字符集转换（gconv）模块的加载正是这类向量之一。据 Wakefield 的资料，OUTPUT\_CHARSET 变量自 1999 年 8 月起就存在于 glibc 中（对应 CVE-2026-136270），但在受影响版本里用户设定的值仍能保留到特权进程，这一遗漏与 gconv 模块加载结合，构成影响 Debian、Ubuntu、RHEL、Fedora、Amazon 等发行版的本地提权路径。

**「影响与应对」** 影响范围界定为 glibc 2.2 至 2.44 的用户，由于已有公开的利用代码，系统管理员需要尽快将 glibc 升级到 2026 年 12 月 8 日发布修复的版本，而不是等待发行版自行推送。该漏洞被评定为 CVSS 7.8，属本地提权：攻击者需先取得本地账户并能控制部分特权程序的字符集设置（例如 su 的错误输出所用字符集），因此多用户主机和共享环境的风险高于单用户桌面。

**「社区讨论」** 评论中，BoppreH 将根因归结为过多且危险的字符串操作，并列举了环境变量黑名单、可编程字符集规则和 NUL 分隔等环节；tux1968 则表示文章中似乎没有 exploit.py，无法验证漏洞在具体环境是否可用。另有评论把此次披露与 AI 漏洞挖掘和桌面 Linux 安全性的争论联系起来，这属于个人观点而非已证实结论。

<details><summary>参考链接</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian</li>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://patchticker.com/en/i/CVE-2026-136270">glibc OUTPUT _ CHARSET environment variable flaw allows privilege ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security-vulnerability`, `#privilege-escalation`, `#linux`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 和 Hugging Face 上发布了开源语音识别库 tinyasr，其中包含经 INT4 量化的 Zipformer 模型，单个模型大小约为 30–38 MiB，覆盖 75 种语言。该模型可在手机、桌面电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。Telegram 创始人 Pavel Durov 称，它是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型，但这些排名和性能说法尚未得到独立基准验证，现有信息也缺少精度与延迟细节。

telegram · zaihuapd · 12月29日 16:11

**「模型构成与运行方式」** TinyASR 的模型以 INT4 量化权重形式分发与驻留内存，压缩包约 30–38 MiB，加载后占用约 40–46 MB 内存；它支持流式 .tzf 加载与分块滑窗的文件转写。除语音识别模型外，还随附独立的语言识别模型 tinylid：它覆盖 78 种语言，基于 4-bit 量化的 Whisper-tiny 编码器，约 4 MiB，并提供独立 C API；在实际识别时，它只处理 Silero VAD 检测到的语音片段。

**「影响」** 对于需要端侧语音转文字的开发者，约 30–38 MiB 的 INT4 模型使在手机和浏览器中集成多语言识别在模型体积上更具可行性；但由于缺少独立准确率与延迟数据，实际采用前仍应针对目标语言和设备自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source-model`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 发布 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，但此前基于 vllm-torchtpu 的 Cloud TPU 支持并不覆盖其扩散模型管线，用户无法直接在 TPU 上服务图像与视频生成模型。

**「方案」** Google 与 Inferact 团队发布的 vllm-omni-torchtpu 0.34.0 以 vLLM-Omni 的树外平台插件形式补齐这一层：它构建在 vllm-torchtpu-core 之上，安装后自动被发现，使管线、调度器、模型运行器和 OpenAI 兼容 API 服务无需改动即可运行在 TPU v7x（Ironwood）上。首发验证覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族，涉及文生图、图像编辑、文生视频以及图生视频与 VACE 任务。加速依赖 Pallas 内核：默认扩散注意力后端为 Pallas flash attention，PyTorch SDPA 作为回退，Wan 还使用融合的 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 开启 torch.compile，LTX-2 的编译支持仍在路线图中。并行方面提供张量并行、CFG（无分类器引导）并行、Ulysses 序列并行和 Ring attention，单台 v7x 主机最多扩展到 8 个设备，尚不支持多主机。安装要求 Python 3.12，且 vllm-torchtpu 与插件须版本一致并匹配同一 vLLM 发布版本；每个 PR 都在 v7x 上运行 CI，另有夜间单芯片与多芯片测试，输出与 diffusers 参考结果比对。作者提醒 TPU 会在首次遇到新的分辨率、帧数或步数时编译模型，测延迟前应先发一次预热请求，而文章并未给出基准性能数据。

**「启示」** 作者将这次发布定位为 TPU 扩散模型支持的基础版本，重点是跑通模型覆盖、内核、并行与验证流程，为后续多主机、缓存、FP8 和语音模型支持铺路；目前它更像一份能力与验证范围的说明，而非性能结论。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#model serving`, `#release announcement`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的 AI 机器人公司 RobbyAnt 于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，公司未公布这轮估值。公司称，这笔资金主要用于进一步开发具身原生基础模型（即直接面向机器人感知与行动、而非只处理文字或图像的基础模型），并加快其商业化部署；RobbyAnt 成立于 2024 年 12 月。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 即蚂蚁集团旗下专注具身智能（让 AI 模型直接控制实体机器人）的蚂蚁灵波科技，此前已推出首款人形机器人 RobbyAnt-R1，可承担烹饪、导览和药店服务等任务。此次融资所指的“具身原生基础模型”，就是这类机器人的通用“大脑”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260227A04FOX00">蚂 蚁 集 团 成 功注册 Robbyant 商标，其已推出首款 人 形 机 器 人 _腾讯新闻</a></li>

</ul>
</details>

**标签**: `#AI`, `#机器人`, `#风险融资`, `#蚂蚁集团`, `#中国科技`

---

<a id="item-finance-news-2"></a>
### [OpenAI 被曝明年开卖自研芯片并扩大广告业务](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日援引知情人士报道，OpenAI 计划明年通过扩大广告业务、向第三方销售自研芯片等方式增加收入，并预计 2027 年广告收入可覆盖全球免费用户的使用成本。报道称，其约一半收入来自超过 12 亿名个人用户，另一半来自企业订阅。

telegram · zaihuapd · 12月29日 06:48

**「背景」** 广告已是 OpenAI 的第三项收入来源：该公司 2026 年 12 月称，其广告业务年化收入已达 30 亿美元，高于 2026 年 8 月的 10 亿美元。据其投资者说法，OpenAI 若要在明年完成估值超 1 万亿美元的上市，就需要控制成本并证明能将其庞大用户群变现。

**「影响」** 若这些计划落地，OpenAI 对英伟达等外部芯片供应商的长期依赖可能下降，因为算力是当前 AI 业务最大的单项成本；其投资方也认为，只有降低成本并证明能变现庞大用户群，公司才可能推进外界传言的逾 1 万亿美元 IPO。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>
<li><a href="https://sacra.com/c/openai/">OpenAI revenue, valuation &amp; funding | Sacra</a></li>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>
<li><a href="https://adalytica.com/news/openai-custom-ai-chips-broadcom-tsmc-8efb791f">OpenAI Plans Custom AI Chips With Broadcom , TSMC | Adalytica</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI chips`, `#advertising revenue`, `#business strategy`, `#Broadcom`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划，提出 2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并部署 5 项重点任务、7 项重大工程、6 方面保障措施和 9 项发展指标，重点涉及综合交通与停车设施、供水供热、无障碍适老化设施，以及燃气、排水防涝、道路桥梁等领域的安全韧性建设。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”指 2026—2030 年，是继“十四五”之后的中国五年规划期，这份由住房城乡建设部等六部门联合印发的规划属于方向性部署，文中未给出投资规模或资金安排。此前已有多项政策强调城市生命线建设、提升城市安全韧性，地下管网改造即是其中的重点方向。

**「影响」** 普华永道一份报告测算，“十五五”期间全国 77 万公里地下管网建设改造的新增投资需求超过 5 万亿元；这对管网施工、供水供热和燃气等公用事业，以及相关设备、监测类企业构成实打实的市场机会。资金面上，国家统计资料显示，相关年度“两重”建设中安排超长期特别国债资金 1600 亿元，用于支持城市燃气、排水、供水、供热等地下管网建设改造，比上年增加 250 亿元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fxbaogao.com/detail/5257249">fxbaogao.com/detail/5257249</a></li>
<li><a href="https://www.stats.gov.cn/zs/tjwh/tjkw/tjqk/zgxxb/202606/P020260610327871858353.pdf">02B20260610C</a></li>
<li><a href="https://www.pwccn.com/zh/research-and-insights/publications/chinese-cities-of-opportunities-2026-report.pdf">pwccn.com/zh/research-and-insights/publications/chinese-cities-of...</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#公共政策`, `#中国`

---