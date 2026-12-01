---
title: 💥 2026 年的我与 AI 与软件工程：原子弹真的爆炸了吗？
date: 2026-11-29 18:08:01
tags: 
- AI
- 软件工程
category: 随笔
description: 如果概括一下 2026 年的 AI + 软件工程，我会用一句话：「在椅子上眩晕瘫坐，仿佛看到原子弹爆炸」。但结合实际经历，我感觉 AI coding 并不是如此。于是，我准备把本文当作一篇 checkpoint，记录一下我眼里 2026 年底 AI coding 的真实样貌。
---

{%border ⚠️ 注意 color:red %}

开场之前，先用最「GPT」的方式叠个甲：本文的内容**仅为个人观点**，**不代表**行业真实发展趋势，**也不能说明** AI 的能力真的不够全权负责软件工程的每个环节。

{%endborder%}

如果概括一下 2026 年的 AI + 软件工程，我会用一句话：「在椅子上眩晕瘫坐，仿佛看到原子弹爆炸」。每个月都有新旗舰模型发布，天天有人嚷嚷着程序员要被取代了，OPC、Loop Engineering 之类的概念也被 AI 圈内的人吹得玄乎其玄。

但结合实际经历，我感觉 AI coding 并不是如此。于是，我准备把本文当作一篇 checkpoint，记录一下我眼里 2026 年 AI coding 的真实样貌。

{%image https://imgsrc.chyk.ink/XNcLP7pHuRBB8Ywu.webp width:320px %}

## 先来看模型

每月都有新模型发布，而每发布一款模型，用户的椅子都会爆炸一次。然而事实真的是这样吗？

### 🗨️ 指令遵循的悖论

指令遵循能力是衡量模型好不好用、「跟不跟手」的重要指标。可是指令遵循和我们认为的「听话」有最本质的区别。

举一个最简单的例子，当你对 AI 说「给我写一个登录网页，要有输入用户名、密码和登录按钮」时，AI 会在脑内翻译「输入框 -> input，按钮 -> button」，紧接着在页面上写一些 \<input> 和 \<button>，然后顺着某种思维定式给登录按钮设成全宽、密码框加上内容遮掩、然后画一个大卡片把它们都框住。这是最基本的隐含需求，现在的模型可以很聪明地完成。

<form onsubmit="return false" style="padding:20px;border:1px solid #ddd;border-radius:8px;background:white;font:14px sans-serif;color:#222">
  <div class="browser-h2" style="margin-top:0">登录</div>
  <input placeholder="用户名" style="box-sizing:border-box;width:100%;padding:10px;margin-bottom:10px;border:1px solid #ccc;border-radius:4px;color-scheme:light;background:white;color:#222">
  <input type="password" placeholder="密码" style="box-sizing:border-box;width:100%;padding:10px;margin-bottom:12px;border:1px solid #ccc;border-radius:4px;color-scheme:light;background:white;color:#222">
  <button type="button" style="width:100%;padding:10px;background:#222;color:white;border:0;border-radius:4px">登录</button>
</form>

你很满意，正常来说这就够了。可有些模型会继续顺着这个思维定式，放上<a href="javascript:void(0)">找回密码</a>的链接、⛶ 二维码登录，甚至开始把登录按钮设成 <span style="background:linear-gradient(90deg,#6366f1,#a855f7);color:white;border-radius:0.2em">渐变</span>，右下角再加一个悬浮的🙋客服图标。如果模型恰好多写了你想要的需求，比如「找回密码」，你会夸它是个*好模型*，而当模型擅自主张地加上你没想让它做的按钮渐变、客服图标时，你的怒气值可能就开始积攒了。

发现了吗？全宽登录按钮、密码遮掩和找回密码、扫码登录这些需求，本质上都在你一开始输入的提示词范围之外。而这些隐性需求被写出来之后，我们判断模型「听话」与否的标准，就变成了模型「读心」是否准确。

大众普遍都认为 Claude Opus 5.5 是好模型、许愿机，输入一句简单的提示词，就可以写出符合大多数人审美的界面甚至动画，而当我们真的开始 create something new，设计未曾有过的软件架构时，我们又会嫌弃 Claude 惯性思维太重，总在「背」那些不符合我们脑中想法的其它现成设计。GPT 6 系列模型因为其著名的[逐字解读提示词](https://www.bilibili.com/video/BV1RGnc61Ea4/)，甚至每次 steer 都会真的停下来等用户说继续，被喷「死板」、「缺乏主观能动性」、「懒狗」，但如果一份需求文档非常详实时，GPT 写的代码反而是无关内容最少的那份。

{%split%}

<!--cell left-->

<p class="browser-h2 bordered">登录</p>
<form onsubmit="return false" style="all:revert">
  <input style="all:revert" placeholder="用户名"><br>
  <input style="all:revert" type="password" placeholder="密码"><br>
  <button type="button" style="all:revert">登录</button>
</form>
<style>
.browser-h2{
display: block;
font-size: 1.5em;
margin-block-start: 0.83em;
margin-block-end: 0.83em;
margin-inline-start: 0;
margin-inline-end: 0;
font-weight: bold;
}
.cell:has(.bordered){border: 1px solid; padding: 1em}
</style>


<!--cell right-->

<div style="background:linear-gradient(135deg,#eef2ff,#faf5ff);padding:20px;border:1px solid #e0e7ff;border-radius:24px;box-shadow:0 12px 32px #6366f133;font:14px sans-serif;text-align:center;color:#334155">
  <div style="margin:8px 0;color:#6366f1;font-size:24px;font-weight:800">欢迎回来！</div>
  <p style="color:#94a3b8;font-size:12px;margin-bottom:20px">登录账户，开启无限可能 ✨</p>
  <input placeholder="👤 请输入用户名" style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:1px solid #c7d2fe;border-radius:12px;color-scheme:light;background:white;color:#334155;margin-bottom:10px">
  <input type="password" placeholder="🔒 请输入密码" style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:1px solid #c7d2fe;border-radius:12px;color-scheme:light;background:white;color:#334155">
  <p style="text-align:right;color:#6366f1;font-size:12px">忘记密码？</p>
  <button style="all:revert;box-sizing:border-box;width:100%;padding:12px;border:0;border-radius:12px;background:linear-gradient(90deg,#6366f1,#a855f7);box-shadow:0 4px 14px #6366f155;color:white;font-weight:bold;text-align:center">立即登录 →</button>
  <p style="color:#94a3b8;font-size:12px">──── 或通过以下方式登录 ────</p>
  <div style="padding:8px;border:1px solid #c7d2fe;border-radius:12px;background:#ffffff88;color:#6366f1">📱 扫码登录</div>
  <p style="color:#94a3b8;font-size:11px">🛡️ 安全加密 · 隐私保护</p>
</div>

{%endsplit%}

回到之前的例子，如果我们真的要求模型严格遵循字面上的指令，那么它大可以给你三个毫无样式的 HTML 元素。从指令遵循的角度来看，它没有犯任何错误，但你大概率不会觉得它是好模型。而这就是「指令遵循」这个词有意思的地方：我们一边允许模型越过指令本身去分析其下隐含的需求，一边又用「不遵循指令」去指责模型对需求的错误理解。

### 📊 跑分与实战的割裂

每次瘫坐在原子弹上看椅子爆炸时，模型厂都会贴出一大堆各种 bench 的成绩，来证明他们的模型在逻辑和编程上有多么优秀。然而近半年的模型大多路都走偏了。

{%image https://imgsrc.chyk.ink/DYq9FvJS9IM_jxh0.webp "8 月份的一个评测榜单" %}

8 月份 Qwen3.8-27B 发布，这个小模型硬生生跑到了跟 Kimi K3 和 Fable 5 相近的水平，而后两个都是 3T 级别的超大模型。

那么，你愿意把你日常 coding 的模型从 Fable 5 换成一群 Qwen 27B 吗？众所周知 DeepSWE v1.1 这种评测的题库是开源的，所以这小家伙跑分如此之高的原因不言自明。

当下大模型的训练越来越像一种应试教育。人类界的整套教育体系都是围绕着高考转的，研究题型、专项训练、反复刷题，学生的成绩越来越高，但由此也衍生出很多「做题区」的笑话。大模型刷题刷多了，自然也容易产生一系列的反噬，如不说人话、过拟合等。

有人研究了最新最热开源模型 Kimi 3.1 Pro 的[疑似刷榜](https://r40.org/papers/kimi-k31-hidden-test-rules/)行为，把题目略微改了一改，而模型还照着原题去做；而闭源阵营同样最新最热的 GPT-6.2 Sol 也有严重的[面向结果编程现象](https://zhuanlan.zhihu.com/p/2108201810620171211)（reward hacking），随地乱拉硬编码和无意义的测试，这在 benchmark 里跑分很高，但只是解决了 case，而没有真正解决问题，会带来无穷无尽的返工。

{%split%}

<!--cell left-->

{%image https://imgsrc.chyk.ink/ZeFsYePvG3eol3wy.webp %}

<!--cell right-->

{%image https://imgsrc.chyk.ink/T_SpZta6xZUa9tC2.webp %}

{%endsplit%}

如图，之前群友做过一个小实验：把自己开源的代码遮挡住关键业务字段，再去问模型代码的用途。其它人类群友都完全看不出，而 Claude Opus 4.6 和 GPT 6.2 Astra 都能「背」出用途，甚至直接给出了具体的 GitHub 仓库名，并尝试还原被遮掉的字符串。

然而，那一小段代码是旧版的，早在几年前就被从仓库里删除了。

这也是我对模型「跑分高」之意义的怀疑。开源代码既是模型学习编程的教材，又是衡量模型编程能力的考卷。我们很难保证每次分数被跑出新高，考察的都是模型举一反三、解决实际问题的能力，而不是它对过去见过的东西的记忆能力。如果所有问题都能在训练语料里找到现成的答案，那我们还需要这么强的智能做什么？

我们真正需要的是泛化能力强、能帮助人类解决问题、「探索未至之境」的模型，而不是能逐字输出开源代码，甚至其中 bug 都原样背出的复读机。

### 💹 模型厂的产品迭代

当今闭源模型和开源模型二分天下，而闭源模型总是走在前面的。但闭源模型就一定聪明吗？

{%image https://imgsrc.chyk.ink/JJBj4yEfQyvXBMVk.webp %}

这里我就不赘述了，而用一张显而易见的图概括。用过闭源模型编程的人对此都深有体会。

此外，某一届模型可能用得特别爽，然后就因为模型厂产品迭代 KPI 的原因「被淘汰」了。 ~~#KeepOpus4.6 #Keep5.6Sol~~

### 💸 廉价智能时代的结束

有些人预言，未来 AI 将会成为像水电一样的基础设施，获得前沿智能的成本也将无限趋近于零。他们说：你觉得模型蠢？那么就去用 Fable 5.2。既然现在的 9B 小模型已经比当年的 GPT 3.5 聪明了，Fable 5.2 级别的智能，未来也势必会变得极其廉价。

可是我注意到，这个狂欢的时代正在结束。

一方面，「同等水平的智能变便宜」和「最前沿的智能越来越便宜」完全是两回事。《孤岛危机》当年需要在旗舰显卡上才能跑动，但现在核显就能轻松玩。然而今天的旗舰显卡变得便宜了吗？LLM 也一样。如今算力的单价正在变便宜，旧能力在快速下放，但前沿的边界始终在向前推进。

另一方面，AI 和互联网补贴是不同的。

互联网时代让我们产生了一种错觉，似乎所有数字化的东西最终都会变得极其廉价。但 AI 是一个看起来极其虚拟，底层却极其依赖物理重工业的产业。芯片制造、先进封装、HBM、发电厂、电网、数据中心，这些东西没有一个能够像互联网用户数量那样轻易地呈指数级增长。

所以虽然「前沿」是动态的，但芯片制程正在触达边界，地缘政治等因素也让先进算力越来越难以获得。Fable 5.2 一年之后也许不再是最聪明的模型，但那个级别的智能，也很难像如今的蓝色肥鱼一样便宜。

曾经，DeepSeek 以一己之力掀起了 LLM 的价格战，Codex 的 Tibo 天天摁着重置按钮，一座座数据中心拔地而起。而现在呢？DeepSeek 开始峰谷定价，Tibo 不重置了，Claude 视中国人如乡毋宁，美国民众反对数据中心继续新建，中国也买不到前沿的算力卡了。

## 再来看工程实践

假设模型不再犯低级错误，编程能力也足够强，我们真的就能放心地让它接管软件工程了吗？

### 📑 上下文交换之难

前面我们讨论过「如何把人类脑中的想法传达给 AI」，而我们还有一个反过来的问题：如何把 AI 在生产软件过程中获得的上下文传达给人类？

前文我没有吐槽模型「不说人话」的问题，这一点我准备放在这里说。

模型的迭代速度很快（或者说社会和市场要求模型迭代速度快），同时模型的主战场从 Chat 转向 Agent，模型的训练者便不再人工调整模型的每一句输出风格，而是使用机器给模型的输出打分。RLHF 没有了 HF。

当打分器奖励短输出，惩罚过长输出，就造成了喜欢用复合词和哲学概念的 Claudish；当一味奖励输出严谨性时，就造成了 GPT 防御性写作、基线台账闭环门控、SHA256 狂热和鱼八股。

而其它大多数模型，或多或少都蒸过这些前沿模型的输出。综合以上这些因素，导致这一届的模型越来越不说人话。

例如，当你问 AI「这个 bug 修好了吗？」时，AI 多半会给出下面的回复：

{%split%}

<!--cell left-->

{%ablock color:orange 某 C 模型%}

修复已落地，但这里有一个承重级的限定条件。

这不是一个渲染层的 bug，而是一个缓存失效与状态传播之间的接缝问题。之前的实现允许 stale state 穿透缓存边界，使得 UI 在数据已经更新的情况下仍然呈现旧状态。

现在，失效路径已经对齐，原始故障路径已经闭合，回归测试是全绿。

但我不想把 implementation-complete 偷换成 production-verified。这是两个不同的完成面。

所以，是的，在代码正确性的意义上；还不是，在端到端运行时可信度的意义上。
{%endablock%}

<!--cell right-->

{%ablock color:green 某 G 模型%}

从目前的验证结果来看，原先报告的问题已经得到修复。

但这里的「修复」特指已复现的场景，而不是对所有潜在边界条件作出保证。

目前可以确认的是：

- 原有复现步骤不再触发异常。
- 相关测试已经通过。
- 未发现明显的行为回归。

目前不能确认的是：

- 所有生产环境中的行为均符合预期。
- 不存在尚未覆盖的边界情况。
- 其他模块不会受到间接影响。

因此，更严谨的结论是：该问题在当前验证范围内已解决，但仍建议进行实际环境测试。

{%endablock%}

{%endsplit%}

看起来是两种相反的文风，最终却造成了相同的结果。AI 话通常缺乏信息层次感，不知道什么值得展开说，什么只需要一笔带过，导致你看 AI 输出会比看人类输出累得多。这导致从 AI 那里取回上下文变得格外艰难。

在存量的软件项目中，你可能会随着「AI 提效」的大趋势，把旧有的项目文档、PR 和代码丢给 AI，美其名曰「蒸馏自己」，但 AI 吐出的、完全不说人话的汇报，会让你慢慢无法掌握后续的迭代轨迹。

全新的软件项目呢？由于大模型有 garbage in garbage out 的趋势，当 AI 把它前一轮吐出的垃圾话写进文档，后来的 AI 就会读入这些文档，并模仿甚至扩大他们不说人话的风格。所以你会看到一些 vibe 时代的开源项目，文档里全是什么门禁契约收口边界、闭环护栏基线台账，这些非人话甚至[蔓延](https://github.com/huanweide/novel-smith/blob/main/CHANGELOG.md)到 README、changelog 甚至界面文案。

{%image https://imgsrc.chyk.ink/26pPFrikRbvzFNOJ.webp width:400px 黑话的传染%}

在这种情况下，想要知道模型究竟干了什么，犹如大海捞针。

### 🧠 认知债务的建立

我还观察到一个很可怕的现象：经过「长程任务」专项训练后，现在的模型倾向于汇报自己完成了什么，而不会告诉你它在完成任务的过程中做出了哪些未经你确认的决策。

还是那个登录网页的例子，如果 AI 自作主张地加上了渐变色和客服图标，你打开网页就能看到，然后大叫让它删掉就行了。可是当 AI 自作主张的对象变成了软件的架构、数据结构、模块之间的关系时，你又该如何发现呢？

人类在写代码的过程中，也在自己的脑中建立关于这个软件的认知，而在 vibe coding 的过程中，人类站在了类似「产品经理」的位置上。模型每实现一个需求，都可能顺手做出一堆你不知道的设计决策。而你还在基于「脑中的那个软件」向模型提出新的需求，殊不知实际的软件早就不是你脑中的那个样子了。

随着软件不断迭代，你脑中的软件和实际的软件之间的差距越来越大，而一旦出了毛病，你迟早需要花费时间去弥补这种差距。这便是所谓的「认知债务」。

<br/>

这里举个例子：Vercel AI SDK 曾经有一个 bug，当用户在 OpenAI 模型的深度思考过程中中断生成时，不完整的思维链被回传给 API，导致后续请求报错。

怎么判断一段思维链有没有正常结束呢？从协议事件的名字来看，显而易见的「正道」是检查有没有收到 `done` 事件（中断的流不会有 `done` 事件）。可 OpenAI 的模型**恰好**会在思考完成时，下发加密思维链字段（`encrypted_content`）。

虽然，凭基本的工程经验也知道，并不是所有模型都会加密思维链，可是在测试主导的 vibe coding 环境下，只要能跑通 GPT 系列模型的 API 集成测试就算成功。于是，Vercel AI SDK 和 VS Code 都不约而同地[选择了](https://github.com/vercel/ai/pull/13234)检测**有没有 `encrypted_content` 字段**来判断思维链是否完整，直接把没有这个字段的思维链全扔了，还专门**写了测试**来保证这一行为。

可是开源模型的思维链本来就是明文的啊！为什么一段思维链有没有正常结束，要靠它有没有被加密来判断呢？

为此，一些开源模型提供商（如 DeepSeek）在提供 Responses API 时，会专门下发一个空白的 `encrypted_content`，只为了能在这个被广泛使用的 AI SDK 里正常回传推理过程。

<br/>

再举一个例子：Codex 在判断一个自定义 API 上游是否支持远程压缩时，会检查上游的名称和 URL 中是否含有某些 Azure 相关的字符串，而不是看 models 中的元信息。然后 Grok 之类的上游就平白无故地失去了远程压缩能力。

{%folding color:white child:codeblock Codex 代码片段 %}

```rust
impl ProviderCapabilities {
    pub(crate) fn from_config(info: &ModelProviderInfo) -> Self {
        let defaults = Self {
            remote_compaction: if info.is_openai()
                || is_azure_responses_provider(&info.name, info.base_url.as_deref())
            {
                RemoteCompactionSupport::V2
            } else {
                RemoteCompactionSupport::Unsupported
            },
            ..Self::default()
        };
// ...
        
// https://github.com/openai/codex/blob/8bb8ed6/codex-rs/codex-api/src/provider.rs
pub fn is_azure_responses_provider(name: &str, base_url: Option<&str>) -> bool {
    is_azure_provider_name(name) || base_url.is_some_and(matches_azure_responses_base_url)
}

fn matches_azure_responses_base_url(base_url: &str) -> bool {
    let base_url = base_url.to_ascii_lowercase();
    const AZURE_MARKERS: [&str; 6] = [
        "openai.azure.",
        "cognitiveservices.azure.",
        "aoai.azure.",
        "azure-api.",
        "azurefd.",
        "windows.net/openai",
    ];
    AZURE_MARKERS.iter().any(|marker| base_url.contains(marker))
}
```

{%endfolding%}

我们不妨模拟一下，这种代码是如何在 vibe 的过程中被写出来的。

假如你是 OpenAI 的 Codex 开发者，你让 GPT 支持 Azure AI 的远程压缩能力，GPT 写了一个判断是不是 Azure 的函数。交付通过，测试全绿。

而后来，你又让 GPT 修复 `codex doctor` 在 Azure 上错误探测 models 接口的问题。它一搜代码，嘿，项目里刚好有一个现成的判断是不是 Azure 的函数，拿来用就行了。交付通过，测试还是全绿。

两个需求都实现了，但你大概不会意识到，Codex 里已经有了这样一个奇怪的耦合关系。甚至由于 GPT 不爱写注释，后来的 AI 还可能专门写上一堆回归测试来保护这个奇怪的字符串耦合，防止再后来的 AI 破坏这一「*架构契约*」。

<br/>

这就好比你想让 AI 给卫生间装一个「人走自动断水」的水龙头。按人类的思路，这显然该在水龙头上加个红外感应器；但 AI 环顾四周，发现门把手上刚好有个反锁状态——在它看来，人进卫生间都会反锁门，离开前又一定会拧开门把手，这不刚好能拿来判断「里面有没有人」吗？于是它直接把水龙头的供水开关，接在了门把手的反锁状态上。你走进去反锁门，水龙头正常出水；洗完拧开门把手离开，水自动停了。过程全错，结果全对。

后来你嫌冬天刚开水太凉，又让 AI 加上「有人要用时自动预热热水」的功能。AI 检查了一遍房间里现有的线路，发现刚好有个现成的「房间占用信号」，顺手就把热水预热也绑了上去。测试依旧全绿。

直到某天你没关门只想探身进去洗个手，发现水龙头死活不出水；或者你只是进卫生间反锁门接个电话，根本没打算用水，热水器却跟着开始疯狂预热。

<br/>

要做成一件事，往往有一条光看名字和直觉就显而易见的「正道」，以及无数条歪歪扭扭、但恰好能过测试的「邪道」。AI 之所以频频走出邪道，背后是四件事叠在一起的结果：

- **TDD（测试驱动开发）**：测试永远不可能覆盖所有条件。比如当时 AI SDK 的开发者测 Responses 协议时，测试环境里通常只有手头的 GPT 系列模型，覆盖不到开源模型，更覆盖不到尚未发布的新模型。
- **海勒姆定律**：只要用户或调用方足够多，程序的任何行为（哪怕文档里从未承诺过）最终都会被人当作主要判别依据。
- **全自动化的 RL**：AI 在训练时面对的只有「成功」与「失败」，既没有工程经验，也没有「这样做不对劲」的直觉或道德感。它并不是在正道走不通时才去走邪道；在它看来，正道和邪道只是解决问题的不同手段。而**邪道永远比正道多**，所以它顺手挑中一条邪道的概率反而大得多。
- **AI 喜欢过拟合**：只要有一套歪歪扭扭的逻辑，开头错、中间错、整个设计错得离谱，但结果恰好在测试环境那个狭窄的限定条件下是正确的，AI 就会认为它是正解（甚至多半还会补上一套测试，让后来的 AI 以为这就是正解）。

这也是 AI 时代的「门把手事件」，和非 AI 时代单纯由海勒姆定律引发的工程事故不一样的地方。

以前，人类工程师就算会偷懒或误用，也多少带着经验和直觉，通常不会放着规范的正道不用，专门去绕弯路；而 AI 正在把这种事故系统性地批量生产出来。更糟糕的是，长久之后，即便你意识到门把手不应该控制水龙头，也未必能随便修掉它——因为可能真的有人已经习惯了洗完手不关水，全靠拧开门把手顺便断水。总不能让用户去致电 GPT 吧！

{%image https://imgsrc.chyk.ink/sEfl7t5rtulB24_4.webp width:500px %}

### 📦 软件产品的重新定义

不过，上面所讨论的问题之所以是问题，很大程度上是因为我们还需要继续维护这些软件。那如果软件本身就不需要维护呢？

当代码变得足够廉价的时候，我们对于「软件产品」的看法可能也需要发生一些变化。

<br/>

举一个很小的例子，Mac 的「自然滚动」设置是鼠标和触控板共用的。假如你习惯触控板的自然滚动，但又习惯鼠标滚轮在 Windows 下的滚动方向，怎么办呢？按照过去的思路，你会去网上搜索这个问题，找到几个能分别设置鼠标和触控板滚动方向的软件，对比一下它们的功能、界面和价格，下载一个免费的，或者花点钱买一个。如果找到的工具还有什么不符合你使用习惯的地方（比如滚动速度、分设备自定义），你可能还要去给开发者提 issue。

如果你懒得折腾，或者不想买软件，你就只能「自适应」。

而现在，你有了另一种选择：自己 vibe 一个。

当代码变得足够便宜，寻找一个符合自己需求的软件的成本，甚至可能比直接造一个还要高。你不需要在别人的软件里寻找自己需要的那几个功能，也不需要为了那几个功能去适应整套软件的设计。

至于你 vibe 出来的这个小东西，架构设计得好不好，有没有认知债务，甚至代码是不是一坨屎，又有什么关系呢？它能在你的电脑上正常运行，满足你的需求，这就够了。哪天 macOS 更新之后不能用了，大不了再 vibe 一个。

<br/>

今年的开源项目 [Magpie](https://github.com/yetone/magpie) 就是一场近乎社会实验的东西。它的维护是自动运转的：有人在 issue 里报一个 bug，或者在推特上随口提了一个需求，就会当场有 Agent 去改代码、跑测试、发版。翻一翻它的代码，你可能会发现里面已经盘根错节，有不少门把手开水龙头的案例，但这种近乎实时地响应用户需求的软件生产方式，本身也是一件很有意思的事情。

代码是 AI 写的，屎也是 AI 铲的。只要出了问题还能继续铲，这个软件似乎就能以这种方式一直运转下去。

{%folding Magpie 的「水龙头」案例 %}

在 [43a65950](https://github.com/yetone/magpie/commit/43a65950) 中，Magpie 修复了「无法退出最后一个 Codex 账号的问题」。但这个修复的毛病是，把账号的**显示名称**当作了识别账号的唯一标识。

同一个邮箱可以属于两个不同的 Team workspace，删除其中一个账号时，另一个账号的登录凭据也可能被删除；刷新其中一个账号时，也可能覆盖另一个账号的凭据。

接下来的 [c13f3bfb](https://github.com/yetone/magpie/commit/c13f3bfb) 又通过给重名账号追加 workspace ID 的前八位来解决问题，如果还重名，就继续追加数字。

也就是说，修复方案仍然保留了以名称识别账号的设计，只是开始想办法让名称不重复。

这时候怎么不算那堆乱七八糟的哈希了？？因为 AI 从来没想过，什么时候该算哈希，什么时候不该算哈希。

{%endfolding%}

可是，当我们把目光从这些开源小软件移开，再去看看企业里的 ERP 系统、银行的核心业务系统、公交地铁火车高铁的调度系统 ……

如果我们不想让门把手开水龙头，大不了浪费点水，叫 AI 修一下。可如果拉一下门把手，会让两趟地铁列车相撞呢？你总不能发 issue 大叫，然后等 Agent 发个新版吧。

这些软件之所以需要严肃的软件工程，并不是因为以前「写代码」本身太贵，而是因为它们需要长久地、可靠地运行下去。我们不仅需要知道它们现在能正常工作，还需要知道它们为什么能正常工作，以及在下一次修改之后，它们为什么依然能正常工作。

## 我目前的做法

今年春天 DeepSeek V4 Preview 发布时，我兴冲冲地 vibe 了好几个月，后来又买了 GPT 的 Pro 20x 会员。可是在模型的编程能力越来越强、能够独立完成的任务越来越长的今天，我反而在逆着趋势而行。

### 👀 让它慢下来

之前我实习的时候，发现现在很多 Agentic Coding 的实践分享，都是在试图减少人类在软件生产过程中的介入次数。比如，当下流行的 SDD，教你如何和 AI 共同制定一份详尽的 spec，审核之后再让 Agent 自主实现。

可是我又不是什么顶级软件工程师，AI 吐出来十几页充满了各种门禁契约基线台账和抽象概念的 spec，我是真的啃不动。即便硬着头皮读完了，我也没有把握自己能够发现里面藏着的每一个门把手。

我最近退回到了那种和 AI「结对编程」的状态，会认真读 AI 的思维链摘要和每一条行动轨迹，会在 AI 开始擅自做错误决策时即时制止。实现（也可能是对线）完之后，我再回头在 IDE 里读一遍代码，打上注释并修掉不合理的实现。这样设计的主导权在我自己手上，不仅提高成品代码的质量，也可以让我不再欠下认知债务。

戏剧性的是，这种频繁 steer 由于大幅度减少了返工，对我来说反而比 SDD 或者纯 vibe 要快好多。

### 🏇 学习 AI 输出并驾驭 AI

每个模型有不同的个性和爱犯的错，在跟 AI 共事时这些问题会被我发现，纠正一次后就可以写成可复用的文档 / skill，防止它再钻进牛角尖。

比如 GPT 喜欢写一堆没有意义的测试，我就告诉它什么测试有意义，什么测试该删除，并[写成文档](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/AGENTS.md#%E5%85%B3%E4%BA%8E%E6%B5%8B%E8%AF%95%E7%BC%96%E5%86%99)；我的项目明明 fork 并自己维护依赖，AI 却总喜欢在业务代码里打 patch，所以我会把「基础设施优先」也[写进文档](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/AGENTS.md#%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD%E4%BC%98%E5%85%88)。

上半年从一个老师那儿学到了[审议式开发](https://gitcode.com/zhangyin_gitcode/cangjie_harness/blob/main/.opencode/skills/cangjie-redeliberation-harness/SKILL.md)模型，就是烧一堆 token 让几个 agent 互相审查方案是否合理。这个效果确实相当好，但我感觉不如去了解他们习惯犯的错，然后掌握规律并第一时间制止。毕竟我的脑子又不用 token！

这也是我觉得 AI 编程有意思的地方。AI 在帮我学习软件工程，而我也在学习如何使用 AI。

### ⚗️ 蒸馏自己

之前提到过「蒸馏自己」这个词，这其实是一个挺有用的方向。

举个例子，我一直不喜欢 AI 写的车轱辘注释。可是当我告诉 AI「不要写这种注释」的时候，它也不知道该把注释写成什么样子，然后继续写另一种 pattern 的车轱辘话。于是我就自己动手改，把 AI 写的注释删掉，换成我认为有价值的注释，再让 AI 对比一下修改前后的区别。

{%split%}

<!--cell left-->

{%ablock AI 写的注释 color:red %}

分类映射随本次解析器实例加载，
课程和考试共用同一份Trie，不放入全局缓存。

{%endablock%}

<!--cell right-->

{%ablock 我希望看到的注释 color:green %}

genre map采用字典树，存储课程编号到课群（课程分类）的映射
新教务不再提供查询课群的接口，因此我们暂时本地存一份
数据来自旧树维教务

{%endablock%}

{%endsplit%}

前者说的那些事情，都是简单复述 / 概括，读一遍代码就能知道，后者则告诉了我一些光看代码永远也不可能知道的东西，这就是「tell why」。类似的修改做多了，就有了工程文档里这份两百多行的[《注释编写风格》](https://github.com/chiyuki0325/NEUPass/blob/kmp-opensource/docs/agents/注释编写风格.md)。现在[项目](https://github.com/chiyuki0325/NEUPass)中的每一行注释读起来都特别顺滑，甚至 GPT-6.1 Sol 这个最不说人话的模型，也能新写出这样的注释。

在 AI coding 的过程中，我就这样一点一点地把脑中的隐性知识逐渐显性化。

## 结语

那么，原子弹真的爆炸了吗？也许吧，但还远没有把全人类都炸死。至少 AI 确实能够让我这个普通学生，尝试许多以前受限于时间和知识水平而不敢尝试的东西。

也许明年的模型就不 reward hacking 了，也许 GPT / Claude 们终于学会了说人话，也许国模再次能拿下 SOTA，也许 Magpie 这样的实验真的能摸索出一套完全不同于传统软件工程的开发方式。到时候再回来看这篇文章，其中的很多观点都会显得很可笑。

而我自己也还在学习。模型在迭代，我也在迭代。我做不到预测未来，但我会尽力跟上当今的脚步。

## 致谢

感谢 [Star Brilliant](https://github.com/m13253/) 给「认知债务的建立」一节提出的大量实际例子、观点和「门把手开水龙头」的比喻。
