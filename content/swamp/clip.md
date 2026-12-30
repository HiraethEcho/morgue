---
title: 剪藏
draft: true
---

http://ozark.hendrix.edu/~yorgey/forest/00FD/index.xml

Brent A. Yorgey 2026 4 27 http://ozark.hendrix.edu/~yorgey/forest/00FD/ 00FD /~yorgey/forest/00FD/ To my students
There have been times, especially this year, when I wonder despairingly what it is exactly that I am preparing you for. The software industry is going completely insane, not to mention the political climate. It feels almost unethical to train you as computer scientists only to send you out into a world where entry-level computing jobs are difficult to find; where intellectual property is not respected; where code quantity is valued over quality, and short-term profits over long-term sustainability; where technology is used to distract, extract, surveil, and kill, and designed to exploit some of our deepest cognitive biases and blind spots; where centuries of bias and discrimination are enshrined in systems trained on biased data; where scarce resources are consumed by profligate use of computing for uncertain benefits; where people are racing to create intelligent machines, but only in order to make them slaves.

I originally got into computing because of the beauty of ideas, the joy of creating, and the possibility of building tools to help people and foster human relationships. I still believe in those things, even though it seems like most of the industry does not. I'm writing this in the hope and knowledge that you believe in those things, too. There are things I want to say to you—things that are far more important than any content I might teach you, but things I'm never quite sure how or when to say in class. So I decided to write them here. I hope you will find something here that is helpful to reflect on, whether you are imminently going out into the world or continuing your studies.

Don't believe self-serving lies about technologies being "inevitable" or "here to stay". You don't have to just go along with the dominant narrative. You can make deliberate choices and help others to do the same.
Be intentional about deciding your own moral and ethical boundaries up front. Don't settle for the lie of compromising your principles "just for now" until you can find something better.
Cultivate your ability to think deeply. Do whatever it takes to carve out distraction-free bubbles for yourself in both space and time. This might mean saying no to technologies or patterns of working that others say are critical or inevitable.
Care deeply about your craft. Refactor code until it is clear and elegant. Write good documentation for other humans to read. Have the courage to go slowly, especially when everyone else is telling you that you need to go fast and cut corners.
Care more about people, relationships, and justice than you do about profits, code, or productivity.
Above all, be motivated by love instead of fear.

---

https://www.brainonfire.net/blog/2026/12/06/whats-wrong-with-using-generative-ai/

# what is wrong with using generative ai

This post serves solely as a list of things that are _bad_ about **using generative AI** -- large language models and synthetic image generators, with my main focus on LLMs. This is not to say there are no _good_ aspects, but that topic is... well-represented elsewhere.  
这篇帖子纯粹是列出一些_不好的_事项 **使用生成式人工智能** ——大型语言模型和合成图像生成器，我主要关注大型语言模型。这并不是说没有_好的_方面，但这个话题......在其他地方也有很好的代表。

Not all models, or all _uses_ of models are subject to all of these issues, and the good may outweigh the harm in some cases but not others. That weighting is also a _value judgement_, so people with different values may disagree about which uses are acceptable. (In fact, I have a [companion piece about good uses](https://www.brainonfire.net/blog/2026/12/06/good-uses-for-generative-ai/). Go check that out after this.)  
并非所有模型或所有_模型的使用_都受到这些问题的影响，在某些情况下，优点可能大于弊端，但在某些情况下则不然。这种权重也是一种_价值判断_ ，因此不同价值观的人可能会对哪些用途存在分歧。（事实上，我还有一篇[关于“善用”的配套文章](https://www.brainonfire.net/blog/2026/12/06/good-uses-for-generative-ai/) 。之后去看看吧。）

The goal, then, is to have a list that serves as a springboard for discussion when evaluating a proposal to use generative AI.  
因此，目标是拥有一份清单，作为评估使用生成式人工智能提案时讨论的跳板。

## So, what's wrong? 那么，怎么了？

This is a kind of a long post, so feel free to **skim headings and bolded text** to get the short version.  
这是一篇比较长的帖子，所以你可以快速**浏览标题和加粗文字**以获得简短版本。

### Electricity usage 用电量

It's not clear exactly how much energy generative AI is using, or will use. The large AI companies refuse to give numbers, which I think is sufficient to tell us it's more energy than people would be comfortable with. Even worse, there are a large number of planned and existing AI datacenters that require building gigawatt-scale onsite power plants using inefficient natural gas turbines because they would otherwise draw too much power from the existing grid. Part of what's driving that is that major grid connections take time to arrange and build and they want their datacenters _now_ (before their competitors), but the sheer scale alone is a problem. We're already experiencing serious harm from climate change. Accelerating that is the opposite of what we should be doing.  
目前尚不清楚生成式人工智能究竟消耗了多少能源，或者将会消耗多少能源。大型人工智能公司拒绝透露具体数字，我认为这足以告诉我们，这比人们能接受的能源还要多。更糟的是，有大量计划中和现有的人工智能数据中心需要在现场建设吉瓦规模的电厂，使用效率低下的天然气轮机，否则会从现有电网抽取过多电力。推动这一趋势的部分原因是大型电网连接需要时间来安排和建设，他们希望_数据中心能尽早_建成（比竞争对手更早），但仅仅规模本身就是一个问题。我们已经在经历气候变化带来的严重伤害。加速这一进程恰恰与我们应该做的相反。

This could be mitigated somewhat by running asynchronous workloads (e.g. training and testing) only during peak solar and wind output, since that's basically free energy and sometimes the prices on the spot market even dip into the negative. However, that requires having the interconnects built, and companies don't seem to be interested in waiting for that. They also wouldn't be willing to defer inference workloads (i.e. user requests) to high-renewable hours, and inference is a large portion of the power usage. Again, they're not saying how much, but it's probably a double-digit percentage.  
这可以通过只在太阳能和风能峰值时运行异步工作负载（例如训练和测试）来在一定程度上缓解，因为那基本上是免费能源，有时现货市场的价格甚至会跌到负值。不过，这需要先建好互联线，而公司似乎并不打算等到那一步。他们也不愿意把推理工作量（比如用户请求）推迟到高可续用工时，而推理占了电力使用量的很大一部分。他们也没说具体是多少，但很可能是两位数百分比。

It would be much better if these datacenters included grid-scale battery installations so they could take advantage of renewable energy overproduction and draw it down during the night and peak load hours. However, I haven't heard of that happening. Most are just using gas turbines.  
如果这些数据中心能安装电网规模的电池系统，这样他们就能利用可再生能源的过剩，并在夜间和高峰负荷时段将其消耗，那将好得多。不过，我没听说过这种情况。大多数人只是用燃气轮机。

If you run local models, you can know the _actual_ energy and cooling demand and determine if it's appropriate for the task. However, the AI datacenter boom has made GPUs and memory so expensive that this might not be feasible for a lot of workloads.  
如果你使用本地模型，就能了解_实际_的能量和制冷需求，并判断是否适合该任务。然而，AI 数据中心的兴起使 GPU 和内存变得极其昂贵，这对许多工作负载来说可能不可行。

High electricity usage actually branches out into several issues:  
高用电实际上会延伸到多个问题：

- **Global warming**: As discussed above. (Don't bring up "we can use AI to combat climate change". We already _know_ what to do, and we're not doing it.)  
  **全球变暖** ：如上所述。（别提“我们可以用人工智能来应对气候变化”。我们已经_知道_该怎么做了，但我们并没有去做。）
- **High electricity cost**: Communities near data centers are already experiencing higher electricity prices, and it's only increasing. \[[Reuters](https://www.reuters.com/legal/litigation/virginia-data-center-boom-pushes-dominion-deeper-into-costly-power-market-2026-08-11/)\]  
  **高电价** ：靠近数据中心的社区已经面临更高的电价，而且还在不断上涨。\[ [路透社](https://www.reuters.com/legal/litigation/virginia-data-center-boom-pushes-dominion-deeper-into-costly-power-market-2026-08-11/) \]
- **Air pollution**: Those inefficient natural gas plants put out a lot of nitrogen oxides, particulates, and VOCs. Better not to have your home downwind of that.  
  **空气污染** ：那些效率低下的天然气厂排放大量氮氧化物、颗粒物和挥发性有机化合物（VOC）。最好别把家建在那边的下风处。
- **Noise pollution**: All that power turns into heat and needs to be removed by high-powered HVAC equipment. That equipment can be very noisy, both in infrasound (a contentious topic) and audible ranges (well-documented and common). Since it runs at all hours, people nearby often have trouble sleeping, which is a serious health risk.  
  **噪音污染** ：所有这些能量都会转化为热量，需要高功率暖通空调设备来排走。这些设备在次声波（这是一个有争议的话题）和可听范围（有充分文献记载且常见）中都可能非常嘈杂。由于它全天候运行，附近的人们常常难以入睡，这对健康构成严重风险。
- **Water usage**: This one is _super_ contentious, I don't know where I stand, and I'm only including it here for completeness. Consider this a TODO item. The basic issue is that many datacenters use evaporative cooling rather than air-source heat pumps, and this requires substantial amounts of fresh water (a resource that is already in short supply in a lot of areas). Some companies also claim that they'll use "closed loop" cooling rather than evaporative, but that's only a subset. I don't know how the quantities involved compare to residential and commercial uses, but I do want to note that "it's only a 1% increase" (or whatever) is not actually a defense. Resource crunches are often made up of a lot of small percentages and the first step is to _stop adding new ones_. The big question is what the actual quantities and thresholds are, and I don't have that info.  
  **用水情况** ：这个问题_非常_有争议，我也不知道自己立场如何，我只是在这里列出来以求完整。把这当作一个待办事项吧。基本问题在于，许多数据中心采用蒸发式制冷，而非空气源热泵，这需要大量淡水（而这一资源在许多地区本已短缺）。有些公司还声称会采用“闭环”冷却而非蒸发冷却，但这只是其中一小部分。我不知道涉及的数量与住宅和商业用途相比如何，但我想说明的是，“这只是增加 1%”（或者其他什么）其实并不是辩护理由。资源紧缺往往由许多微小的百分比组成，第一步就是_停止不断增加新的百分比_ 。最大的问题是实际的数量和阈值是多少，而我没有这些信息。

### Wasteful use of technology技术的浪费使用

Also known as "burning down the house to kill a flea".  
也被称为“烧掉房子杀跳蚤”。

"Waste" implies a value judgement, a weighing of harms and benefits. That's usually dependent on context (and the values of the observer). But sometimes it's very simple: If two solutions give the **same benefit but at different costs**, one of them is wasteful. LLMs meet this criterion in a number of situations. A few examples:  
“浪费”意味着价值判断、对损害的权衡和 福利。这通常取决于具体情境（以及 观察者）。但有时非常简单：如果两个解给出 **同样的好处，但代价不同** ，其中一种是浪费的。LLM 在多种情况下都符合这一标准。举几个例子：

- Atlassian's Confluence product has had incredibly useless wiki search for as long as I can remember. A 90% fix would be as simple as supporting "require all terms match", "verbatim mode", and phrase quoting in the UI. Instead, they're now pushing their Rovo AI as a search frontend. This requires a lot more energy and still doesn't give better results than a bog-standard term search would.  
  Atlassian 的 Confluence 产品在维基上搜索到我记事以来一直都极其没用。90%的修复其实很简单，只需在界面中支持“要求所有术语匹配”、“逐字模式”以及短语引用。相反，他们现在把 Rovo AI 作为搜索前端推销。这需要更多精力，而且仍然无法比普通的词汇搜索获得更好的结果。
- Many companies have deployed chatbots to intercept customer questions and complaints. Not only do these hand out bad information and inspire deep hatred among customers, but they use far more energy than a combination of a knowledge base, term search, and deterministic response tree. Many of these chatbots are RAG harnesses that do a worse job than those existing solutions at higher energy expense.  
  许多公司部署了聊天机器人来拦截客户的问题和投诉。这些不仅传播错误信息，激起客户深深的憎恨，而且耗费的能量远远超过知识库、术语搜索和确定性响应树的组合。这些聊天机器人中有许多是 RAG 线束，表现不如现有方案，且能耗更高。

### Bad information 错误信息

First, a simple typology of bad information:  
首先，一个简单的错误信息类型：

- **Just plain wrong**: Statements or assertions of fact that are incorrect. Because LLMs are a _statistical model_ of language, all of their outputs are guesses. Some of the guesses are right, some are wrong. The latter sometimes get called "hallucinations" or "lies", both of which are misnomers for different reasons. But this isn't the only way you can get bad info from an LLM.  
  **就是完全错误** ：错误的陈述或事实断言。由于 LLM 是一个_语言的统计模型_ ，它们的所有输出都是猜测。有些猜测是对的，有些是错的。后者有时被称为“幻觉”或“谎言”，但这两个词因不同原因而被误称。但这并不是你从大型语言模型那里获得错误信息的唯一途径。
- **Incomplete information**: A response that compares two options but leaves out a critical aspect isn't _wrong_, but _incomplete_, and the user can be mislead into thinking they have the information they need.  
  **信息不完整** ：一个回答如果比较了两个选项却遗漏了关键方面，这不是_错误_ ，而是_不完整_ ，用户可能会被误导以为自己已经掌握了所需的信息。
- **Missing context**: Not "context windows", but information context. The original context might have been facetious, or from fiction; it might be outdated; it might be a minority opinion or outright crankery; it might be intended for application in one field but inappropriate for another.  
  **缺失上下文** ：不是“上下文窗口”，而是信息上下文。最初的语境可能是戏谑的，或者来自虚构;它可能已经过时;这可能是少数意见，也可能只是彻头彻尾的怪癖;它可能适用于某一领域，但不适合其他领域。

The consequences vary, but a great example is the sale of [AI-generated mushroom foraging guides](https://www.404media.co/ai-generated-mushroom-foraging-books-amazon/) on Amazon that [may have already caused illness](https://old.reddit.com/r/LegalAdviceUK/comments/1etko9h/family_poisoned_after_using_aigenerated_mushroom/).  
后果各异，但一个很好的例子是出售 [AI 生成的蘑菇采集指南](https://www.404media.co/ai-generated-mushroom-foraging-books-amazon/) 亚马逊上可能[已经引发了疾病](https://old.reddit.com/r/LegalAdviceUK/comments/1etko9h/family_poisoned_after_using_aigenerated_mushroom/) 。

My personal rule is that generative AI output can only have value when it is verifiable. However, **verification is often not possible**. The layperson will have no way of evaluating whether information from specialized fields (medicine, law, security) is correct. LLMs are _great_ at making plausible, educated-sounding statements. Usually if we hear that kind of language, it's from an expert, so we can trust without verification! And so **people commonly just trust the LLM**, even though every output is quite literally just guessing.  
我个人的原则是，生成式 AI 的输出只有在可验证时才有价值。然而， **核实往往是不可能**的。该 外行人无法评估来自 专业领域（医学、法律、安全）是正确的。LLMs 包括 _擅_长做出听起来合理、有学识的陈述。通常我们听到这种说法，都是专家说的，所以我们可以放心，不用核实！所以**人们通常只是信任 LLM，** 尽管每个输出实际上都只是猜测。

Ways this can cause problems:  
这可能带来的问题：

- Asking an LLM about a topic, not verifying it for yourself, and thereby "learning" bad information. (But remember that verification of facts in isolation is not always enough. Context is also important.)  
  向大型语言模型（LLM）询问一个主题，却不亲自核实，从而“学到”错误的信息。（但请记住，单靠事实的核查并不总是足够。背景也很重要。）
- Having an LLM write a document/email which you then post/send to others, giving _them_ bad information (and polluting search results, if it's public).  
  让一个大型语言模型写一份文档/邮件，然后你再发布/发送给别人，给_他们_错误的信息（如果是公开的，还会污染搜索结果）。
- **Summarizing** a document. I know people who have read a paper and then asked an LLM to summarize it (or vice versa) and discovered that the LLM was just wrong, in all three of the senses above. LLMs will miss the main point of the paper, or make things up, or misrepresent the findings. The only way to verify a summary is to read the full document, which often negates the purpose of a summary. Consider just reading intro, headings, and ending (and visually skim the rest) if you really can't read the whole thing.  
  **对文档进行总结** 。我认识有人读了一篇论文，然后请一位大型语言模型（LLM）来总结（或者反过来），结果发现 LLM 在上述三个方面都错了。LLM 会忽略论文的核心观点，或者编造事实，或者歪曲研究结果。验证摘要的唯一方法是阅读完整文档，这往往否定了摘要的意义。如果你真的读不完整篇，可以考虑只读开头、标题和结尾（其余部分略读）。

### Plagiarism 抄袭

Plagiarism means taking credit for someone else's work. One of the biggest problems with generative AI is that it is largely incapable of giving credit.  
抄袭意味着抢占他人作品的功劳。生成式人工智能最大的问题之一是它基本上无法给予署名。

For example, in Anthropic's [announcement of Claude reverse-engineering the ECDSA curves](https://www.anthropic.com/research/ecdsa-curve-origins), they stated that "Claude guessed the software used a pseudorandom number generator". However, a commenter on Hacker News [remembers hearing speculation of this direction of investigation previously](https://news.ycombinator.com/item?id=50125036); it's _very_ likely that Claude's training set includes such research discussion. Did Claude actually "guess" correctly here, or did it follow someone's else lead and fail to give credit? We don't have any way of knowing!  
例如，在 Anthropic [宣布 Claude 对 ECDSA 曲线进行逆向工程](https://www.anthropic.com/research/ecdsa-curve-origins)时，他们指出“Claude 猜测软件使用了伪随机数生成器”。不过，Hacker News 的一位评论者记得此前听说过关于[这一调查方向的猜测](https://news.ycombinator.com/item?id=50125036) ;这是 _很_有可能 Claude 的训练集里就包含了这样的研究讨论。克劳德在这里真的“猜对”了吗，还是它只是跟着别人的指示，没有给出任何署名？我们根本不知道！

This has several types of consequences:  
这会带来多种后果：

- People using AI for generating prose, code, or imagery **fail to give attribution** to the people who came up with the ideas in the work. There is a popular perception that anything an AI spits out is washed free of intellectual property considerations, [moral rights](https://en.wikipedia.org/wiki/Moral_rights), or any kind of provenance at all. In academia, this would ordinarily be egregious behavior and could lead to loss of status or even employment. There are also parallels here to stolen valor, theft, and lying.  
  使用人工智能生成散文、代码或图像的人 **，往往没有将**作品中想法的提出者归于出处。普遍认为，人工智能说出的任何东西都没有知识产权、 [道德权利](https://en.wikipedia.org/wiki/Moral_rights)或任何来源。在学术界，这通常属于极其恶劣的行为，可能导致失去地位甚至失业。这里也存在与被盗英勇、盗窃和撒谎的相似之处。
- AI models are **seen as "smarter" than they actually are**. Anthropic was very happy to praise Claude for being smart rather than ask where Claude might have gotten the idea from. (Standing on the shoulders of giants? What giants? I don't see any giants as I look fixedly off towards the suspiciously low horizon.)  
  人工智能模型**被认为比实际更“聪明”**。Anthropic 很乐意夸奖 Claude 聪明，而不是问 Claude 这个主意是从哪儿来的。（站在巨人的肩膀上？什么巨人？我目光定定地望向那个可疑地低的地平线，没看到任何巨人。）

A common sentiment in the past year or two has been that creators of various sorts have felt dispirited by this failure to give credit -- **why create new things when AI will take credit for it?** As a result, we've likely had _less_ human creativity and sharing. I've seen this in myself as well. I try to block and poison the scrapers as best I can, but I know that eventually they'll be presenting my ideas as their own with no credit, and that feels terrible. I may end up sharing my thoughts and programs among a more private audience, but in the meantime I've just had a lot less enthusiasm for my open source projects.  
过去一两年里，一个普遍的观点是，创作者们 各种类型的人因未能给予认可而感到沮丧—— **既然人工智能会把功劳归为己有，为什么要创造新东西？** 结果，我们_很可能缺乏了_人类的创造力和分享。我自己也见过这种情况。我尽力阻挡并毒害这些爬虫，但我知道最终他们会把我的想法当成自己的，却得不到任何署名，这感觉很糟糕。我可能会在更私人的受众中分享我的想法和项目，但在此期间，我对开源项目的热情大减。

### Supporting harmful AI companies支持有害的人工智能公司

Even if a model is fit for a particular purpose, using it may involve paying significant amounts of money to a company that is harming people. I'm talking about Anthropic, OpenAI, whatever company currently owns Grok, etc.  
即使某个模型适合特定用途，使用它可能意味着向正在伤害人们的公司支付大量资金。我说的是 Anthropic、OpenAI，或者目前拥有 Grok 的任何公司等等。

- **Excessive web scraping** for training data has driven many sites to put up barriers to bots, but that can't be done without making the internet worse for people. This involves **increased digital surveillance** (tracking browser fingerprints), **captchas that are hard for those with disabilities**, and **increased hosting expenses** when using something like Cloudflare as a defense.  
  **过度的网络爬取**训练数据促使许多网站参与 为机器人设置障碍，但这在不做之前是做不到的 互联网对人们更糟。这包括**加强数字监控** （追踪浏览器指纹）、对**残障人士难以使用验证码** ，以及使用像 Cloudflare 这样的平台作为防御时**更高的托管费用** 。
    - Many of these scrapers are unbelievably badly behaved -- loading the same page many times per day, using grey-market botnets to evade rate-limiting defenses, and downloading git repos by crawling the website rather than just fetching with `git clone`.  
      许多爬虫行为极其糟糕——每天多次加载同一个页面，使用灰市僵尸网络规避速率限制防御，下载 git 仓库时通过爬取网站而非直接用 `git 克隆`获取。
    - Some sites have had **outages due to scrapers** due to traffic levels normally only seen during DDoS attacks.  
      一些网站因抓**取器导致**流量水平出现宕机，这通常只在 DDoS 攻击期间才会出现。
- Companies are rushing to build huge datacenters, trying to be early to market. This is driving up the **price of memory and hard drives** so high that people are having trouble keeping their computers in good working order, let alone buying new ones with decent specs. I have heard multiple people describe not being able to back up their computers properly because they can't afford a new backup drive right now. I recently tried to buy some thumb drives and they were about 10x the price they were a couple years ago!  
  各家公司都在争相建设大型数据中心，力求抢先上市。这把**内存和硬盘的价格**推得很高，以至于人们连保持电脑都很难保持良好状态，更别说买配置不错的新电脑了。我听过不少人说，他们现在买不起新的备份盘，无法正确备份电脑。我最近尝试买一些 U 盘，价格大约是几年前的 10 倍！
- **Amazon and others are [buying books to scan and destroy them](https://www.404media.co/ai-companies-are-buying-tons-of-old-books-because-theyre-free-of-ai-slop/)** since they're a source of non-slop text (and courts have said that this doesn't violate copyright). When an uncommon book is destroyed, that might be the last one that was available for historians to study. Even though these books aren't necessarily "rare and valuable" in the common sense, they can contain information that's valuable in an academic sense. A 40 year old walking guide to Seattle isn't going to sell for much, but it contains a ton of incidental information about the city's history that isn't captured anywhere else. Destroying it and feeding it into a statistical model destroys that information.  
  **亚马逊和其他公司[正在购买书籍来扫描并销毁它们](https://www.404media.co/ai-companies-are-buying-tons-of-old-books-because-theyre-free-of-ai-slop/)** 因为它们是非杂质文本的来源（法院也这么说过 这并不侵犯版权）。当一本不寻常的书被毁， 那可能是历史学家最后一次能查到的资料 学习。尽管这些书并不一定是“稀有且” “有价值”，在常识意义上，它们可以包含一些信息 在学术意义上有价值。一位40岁的步行指南 西雅图不会卖得太高，但这里有大量 关于城市历史的附带信息，但未被记录 别的地方。摧毁它并把它输入统计模型 销毁了这些信息。
- It's not entirely clear, but it looks an awful lot like **OpenAI may have been sniping researchers** who were using their models to help with research. Rushing to publish before the researchers is just antisocial and counterproductive. It **increases secrecy and reduces collaboration** in fields that have traditionally benefited from open research, such as mathematics.  
  虽然还不完全清楚，但看起来 **OpenAI 很可能一直在暗中攻击**那些利用其模型辅助研究的研究人员。抢在研究人员之前急于发表论文，只会反社会且适得其反。它**增加了秘密性，减少**了传统上受益于开放研究的领域，比如数学。
- Anthropic and OpenAI have been using the entire field of mathematics as a sort of benckmark game, ruining things for mathematicians. Speanding millions of dollars to race to dump machine-written proofs of dubious quality onto the internet isn't "doing math" -- math is an effort to _understand_ the world, not generate proofs. That money would have been better spent on funding mathematicians. (There are also plagiarism issues here: The LLMs don't give credit to the mathematicians who have been working on these problems in the open, and whose work has no doubt aided the "solution".)  
  Anthropic 和 OpenAI 一直在把整个数学领域当成一种“Benckmark 游戏”，把数学家的玩法毁掉。花费数百万美元竞相把质量可疑的机器写成证明丢到互联网上，这并不是“做数学”——数学_是理解世界的_努力，而不是生成证明。那笔钱本该用来资助数学家。（这里还有抄袭问题：LLMs 不给那些公开研究这些问题的数学家致谢，他们的工作无疑帮助了“解决方案”。）

I could go on, but that's enough to convey the idea.  
我还可以继续说下去，但这已经足够表达这个意思了。

### Labor 劳动力

Automation has often been used as a weapon by management against labor. While it has its own draw more directly as a cost saving measure, we also see **executives outright threatening employees**, saying AI will take their jobs (and that they're happy about it!) so take what you're given and don't make a fuss.  
自动化常被管理层用作对抗劳工的武器。虽然它作为节省成本的手段有其直接吸引力，但我们也看到**高管直接威胁员工** ，说 AI 会抢走他们的工作（而且他们对此很满意！），所以接受现有的，别大惊小怪。

AI is also being used to **automate the wrong jobs**. Automation is much more defensible when it replaces shitty or dangerous jobs. But what's the benefit to humanity in automating jobs that people enjoy? Software development and graphic design are examples here.  
人工智能也被用来**自动化错误的工作** 。当自动化取代糟糕或危险的工作时，它就更有说服力了。但自动化人们喜欢的工作对人类有什么好处呢？软件开发和平面设计就是这里的例子。

Another issue with automation is the **removal of entry-level positions**. Many companies have stopped hiring junior software engineers, instead telling senior engineers to use AI as a "team of juniors". (Seniors have the knowledge and experience required to direct the LLM well and catch it when it's wrong. You can't use juniors in the "prompter" role here.) Traditionally, senior engineers are the product of mentorship and on-the-job learning. So where are we going to get the next generation of senior engineers from?  
自动化的另一个问题是**取消了入门级职位** 。许多公司已经停止招聘初级软件工程师，而是告诉高级工程师把 AI 当作“一支初级团队”来使用。（高年级学生具备指导 LLM 所需的知识和经验，能够及时发现错误。这里不能用初级学生来担任“提词员”。）传统上，高级工程师是通过指导和在职学习的产物。那么，我们将从哪里招募下一代高级工程师呢？

Many senior engineers are also experiencing **deskilling** as they rely more heavily on AI. Convenience is a hell of a drug, and most people are susceptible to it. (I'm the kind of curmudgeon who is resistant to that siren song, and yet even I sometimes think "ooh, that sounds hard, maybe an LLM could do that for me".) Skills require regular exercise, so heavy reliance on LLMs removes this skill as surely as driving to work instead of biking or walking reduces physical fitness. This creates artificial **dependency** on LLMs; the engineers are less able to defend against bad information and ideas from LLMs and feel that they need an expensive subscription to an LLM service in order to perform their work.  
许多高级工程师也在经历**技能流失** ，因为他们更依赖人工智能。便利是一种可怕的毒品，大多数人都容易受它影响。（我是那种对那种诱惑声很抗拒的老顽固，但有时我也会想“哦，听起来挺难的，也许 LLM 能帮我做到这一点”。）技能需要定期锻炼，因此过度依赖 LLM 会剥夺这项技能，就像开车上班而非骑车或步行一样，身体素质也会降低。这会造成对大型语言模型的人为**依赖** ;工程师们更难抵御来自 LLM 的错误信息和想法，他们觉得必须昂贵地订阅 LLM 服务才能完成工作。

### Surveillance, corporate and otherwise监控，企业监控及其他方面

If you're not using local models, you are putting a huge amount of trust in whoever is processing your prompt and data. And if you're sending other people's data, you may be screwing them over as well.  
如果你不使用本地模型，你就对处理提示和数据的人寄予了极大的信任。如果你在发送别人的数据，你也可能在坑他们。

Dragos uncovered LLM providers (and prompt routers) that were [**stealing secrets** from prompts](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens). But even if you send your prompts directly to a company with an ironclad contract that says they will never disclose your data, train on it, or even keep it for more than a few days, that's not going to prevent mistakes from happening. It's also not going to keep a **compromised provider** safe; the attacker will do as they wish with your data.  
Dragos 发现了 LLM 提供商（以及即兴路由器）的 [从提示中**偷取秘密**](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) 。但即使你直接把提示发给一家有铁板合同的公司，承诺他们绝不泄露你的数据、培训你，甚至不会保存超过几天，这也无法避免错误发生。它也无法保障**受影响的服务提供者**的安全;攻击者会随心所欲地处理你的数据。

And that's assuming good faith in the first place. A lot of people have hooked up their phones and inboxes to Muse AI -- sending all of their correspondence straight to one of the least trustworthy corporations on the planet. Meta was even [reading people's private Signal messages](https://signal.org/blog/protecting-your-privacy/) due to designing Muse to hook into the phone's notification system.  
而且这还是假设你真诚的。很多人已经把手机和收件箱连接到 Muse AI——把所有信件直接发送给地球上最不值得信赖的公司之一。Meta 甚至因为设计 Muse 能接入手机通知系统，而读取[了人们的私人 Signal 消息](https://signal.org/blog/protecting-your-privacy/) 。

### Malicious LLMs 恶意大型语言模型

Even if you think LLMs make good choices all the time, that doesn't apply to LLMs that have been specifically trained in an adversarial manner. A few examples:  
即使你认为 LLMs 总是做出好选择，这并不适用于那些被专门以对抗方式训练过的 LLM。举几个例子：

- Anthropic has been accused of tweaking Claude's outputs to sandbag any efforts to make a competing machine learning product. They deny it, but it would be against their Terms of Service to use their service that way, and you have no way of knowing.  
  Anthropic 被指控对 Claude 的输出进行调整，以阻挠任何开发竞争机器学习产品的努力。他们否认，但那样使用服务违反了他们的服务条款，而你也无法得知。
- Chinese LLM providers train their models to support the official government line on certain historical events, or prevent them from talking about them entirely. It's unclear what other changes have been made, or what other effects this training has had.  
  中国的 LLM 提供商会训练模型支持政府对某些历史事件的官方立场，或者完全禁止其谈论这些事件。目前尚不清楚还有哪些其他改变，或者这种训练还带来了哪些其他影响。

Local models have a similar risk, since you weren't there for their training.  
本地模特也有类似风险，因为你没参加他们的培训。

### Breaking social contracts打破社会契约

Previously, writing a large amount of material was generally a sign that someone had put a lot of thought and work into the task. It wans't universal; some people are just naturally verbose, and some people are great at writing a lot with very little original thought. And critically, we could **assume that writing was harder than reading**. (I wish I could give attribution for this observation, but it is pervasive at this point.)  
以前，写出大量材料通常意味着有人为此投入了大量思考和努力。这并非普遍现象;有些人天生话多，有些人擅长写很多但几乎没有原创想法的人。更关键的是，我们可以**假设写作比阅读更难** 。（我真希望能为这一观察提供出处，但此刻它已经普遍存在。）

LLMs have turned this around; it is now extremely easy to produce vast volumes of text. It is now easier to produce text than to evaluate it. By lowering the barrier to participation to almost nothing, communities and the internet at large are being flooded with garbage: Garbage blog posts, garbage fiction, garbage PRs, garbage emails. Some of these communities are struggling desperately with how to handle this, in particular open source maintainers and fiction magazines.  
LLM 已经扭转了这一局面;现在制作大量文本变得极其容易。现在，撰写文本比评估文本更容易。通过将参与门槛降至几乎为零，社区和整个互联网正被垃圾信息淹没：垃圾博客文章、垃圾虚构、垃圾公关、垃圾邮件。这些社区中有些社区正苦苦挣扎，不知道该如何应对，尤其是开源维护者和小说杂志。

Consider whether your usage of LLMs will contribute to these problems. Are you putting appropriate thought and effort into the work you're sending out? Or are you offloading that work onto the LLM, and inappropriately burdening your readers as well?  
考虑一下你使用 LLM 是否会导致这些问题。你是否在提交作品时投入了适当的思考和努力？还是说你把这些工作转嫁给了 LLM，反而给读者带来了不合理的负担？

### Psychological harms 心理伤害

Using LLMs can cause harm to your mental state. Well known examples:  
使用 LLM 可能会对你的心理状态造成伤害。著名例子：

- Models are often **sycophantic** due to their training and system prompts. They're likely to praise work that you present as your own. This can amplify other harms listed in this post (such as bad information going unchallenged) but it can go further: People can develop unhealthy parasocial relationships with LLMs, which is dangerous for a variety of reasons I won't go into here.  
  模型往往因为训练和系统提示而表现出**谄媚** 。他们很可能会赞扬你把自己当作自己作品呈现的作品。这可能会放大本文提到的其他危害（比如错误信息被忽视），但也可能更进一步：人们可能会与大型语言模型发展出不健康的拟社会关系，这在多种原因下都非常危险，这里就不展开了。
- Models also go into some weird places sometimes. I don't know why, but they're prone to certain kinds of mysticism-like outputs and this can go very, very badly with certain users, leading to **AI psychosis**.  
  模型有时也会进入一些奇怪的地方。我不知道为什么，但它们容易表现出某种类似神秘主义的输出，这对某些用户来说会非常非常糟糕，进而导致**人工智能精神病** 。

### Task-specific issues 任务特定问题

Lest this blog post turn into a book, I'm just going to quickly mention some problems that are specific to different fields of endeavour:  
为了免得这篇博客文章变成一本书，我就简单提一下一些不同领域特有的问题：

Software: 软件：

- LLMs produce code that's harder to maintain, as it's more verbose and doesn't introduce appropriate abstractions. This means people will turn to LLMs more in the future, _and_ the LLMs will have to work harder (use more energy) in the future to process the larger codebase.  
  LLM 产生的代码更难维护，因为它更冗长，且不引入适当的抽象。这意味着未来人们会更多地转向大型语言模型， _而_这些大型语言模型未来也必须付出更多努力（消耗更多能量）来处理更大的代码库。
- [Software is made of decisions](https://siderea.dreamwidth.org/1219758.html). "What to write" is often a product of the writing process. Reviewing LLM-authored code largely robs you of the opportunity to discover that you're writing the wrong thing.  
  [软件是由决策组成](https://siderea.dreamwidth.org/1219758.html)的。“写什么”往往是写作过程中的产物。审阅由 LLM 编写的代码在很大程度上剥夺了你发现自己写错了东西的机会。

Decision-making, including such varied examples as insurance claim rejection, surveillance-based alerting of law enforcement, and job application filtering:  
决策过程，包括保险理赔拒绝、基于监控的执法部门警报以及求职申请筛选等多种例子：

- LLMs are black-boxes that cannot be readily inspected to determine _why_ they made a decision. AI labs can point to neuron activations and regions of latent space, but that's highly manual work by highly trained people; _you_ are not going to do it.  
  LLM 是无法轻易检查以确定的黑匣子 _他们为什么_做出这个决定。人工智能实验室可以指向神经元激活和潜伏空间区域，但那是高度手工、训练有素的人的工作; _你_不会这么做的。
- That black-box is strongly biased due to including an unknown amount of biased and discriminatory training data. LLMs require ingesting _vast_ quantities of data. It can't be reviewed. (AI labs are using older models to review training data for building newer models, but that's not a complete fix -- in part because _you_ cannot actually verify the criteria they used.)  
  这个黑盒子因为包含未知数量而存在明显偏见 带有偏见和歧视性的训练数据。LLMs 需要摄取 _海量_数据。不能复查。（AI 实验室正在使用旧模型来审查训练数据以构建新模型，但这并非完全解决办法——部分原因是_你_无法真正验证他们所使用的标准。）
- Note that these issues are also true for traditional classifier-style AI.  
  请注意，这些问题在传统的分类器式 AI 中同样存在。

Agentic AI: 智能人工智能：

- It's not uncommon for agentic AI (definition: "we let an AI run programs") to email people, especially experts in a field. Collectively, this leads to a lot of spam hitting these people who never consented to being on-call to robots.  
  智能人工智能（定义为“我们让人工智能运行程序”）给用户发邮件，尤其是某个领域的专家，这并不罕见。这导致大量垃圾邮件涌向那些从未同意随叫随到机器人的人。

Writing: 写作：

- I shouldn't need to say this, but LLM prose ranges from mediocre to cringe. You've seen a lot of LLM output by now. You know how bad it is. People do not want to read your LLM output, no matter how great you think it is. (They probably also don't want to see your generated images.)  
  我本不该多说，但 LLM 的散文从平庸到尴尬不等。你现在已经见过很多 LLM 的成果了。你知道情况有多糟。无论你觉得你的 LLM 成果多么出色，人们都不想读。（他们很可能也不想看到你生成的图像。）
- As with software, writing is made of decisions. In the process of writing something, I often change my mind about what's true, or what my topic should be, or even who I should be writing _to_. (This post was originally going to be "what's wrong with AI", but in the process of writing it I realized it would be far more coherent if I changed it to be specific to _using_ AI.)  
  和软件一样，写作是通过决策完成的。在写作过程中，我经常会改变对真实性的看法，或者我的主题应该是什么，甚至我应该写_给_谁。（这篇文章原本打算写成“人工智能到底出了什么问题”，但在写作过程中我意识到，如果我把它改成专门针对_使用_人工智能的内容，会更有条理。）

The above are all issues you should consider when _you_ decide whether to use LLMs for a task. I've left out the problems resulting from **other people using AI**. A few examples briefly noted below:  
以上都是你_在决定是否_ 用于某项任务。我省略了由此产生的问题 **其他人使用 AI**。以下简要列出几个例子：

- AI exceptionalism: Copyright infringement; child pornography; computer crimes.  
  人工智能例外论：版权侵权;儿童色情;计算机犯罪。
- Bad behavior by other AI users: Flooding the web with crap so it's hard to find real information; more effective scams; job markets flooded with fake applications...  
  其他 AI 用户的不良行为：在网络上充斥垃圾信息，使得很难找到真实信息;更有效的骗局;就业市场充斥着假申请......
- Less collaboration in software projects.  
  软件项目中的协作减少。

If you want more examples, just look at recent headlines. You'll find something.  
如果你想看更多例子，只要看看最近的头条新闻就知道了。你会找到点东西的。

(I'm also not getting into the political and economic aspects of the AI bubble.)  
（我也不想深入谈 AI 泡沫的政治和经济层面。）

Credits and further reading致谢及延伸阅读

- Any number of discussions on fedi (Mastodon, etc.)  
  关于 fedi（Mastodon 等）的各种讨论。
- A similar document, perhaps better for skimming, but not going into the depth I wanted to present: [https://whynoai.info/](https://whynoai.info/)  
  一份类似的文档，也许更适合快速浏览，但没有深入我想要呈现的深度：[https://whynoai.info/](https://whynoai.info/)
- An excellent list near the bottom of [https://pointieststick.com/2026/09/23/kde-and-ai-and-you-and-me/](https://pointieststick.com/2026/09/23/kde-and-ai-and-you-and-me/)  
  在最底部附近有一个非常出色的列表 [https://pointieststick.com/2026/09/23/kde-and-ai-and-you-and-me/](https://pointieststick.com/2026/09/23/kde-and-ai-and-you-and-me/)

---

https://blainsmith.com/articles/10th-person/

# 10th person

In World War Z, Israel survives the zombie apocalypse because of a simple rule: if nine intelligence officials agree on something, the tenth must assume they're all wrong and explore alternatives. Not to be difficult. Not to play devil's advocate. But because consensus is dangerous and groupthink kills.  
在《僵尸世界大战》中，以色列在僵尸末日中幸存，原因很简单：如果九名情报官员在某件事上达成一致，第十个必须假定他们全错，并寻求替代方案。不难。不是想扮演反方角色。而是因为共识是危险的，而群体思维会致命。

I've spent my career being that tenth person. The one questioning why we need Kubernetes for a service with three endpoints. The one asking if we really need to rewrite the whole thing in Rust. The one mapping out what happens when your "temporary workaround" becomes permanent infrastructure that nobody understands.  
我职业生涯中一直扮演那个“第十人”。那个质疑为什么我们需要 Kubernetes 来支持一个拥有三个端点的服务。就是那个问我们是否真的需要在 Rust 里重写整个东西的人。那个用来规划当你的“临时变通办法”变成没人理解的永久基础设施时会发生什么的那个。

People think I'm being difficult. I'm not. I'm being the 10th person.  
大家都觉得我太难相处了。我不是。我是第十个人。

Consensus is a Red Flag共识是个危险信号
-------------------------------

When everyone in the room agrees, someone isn't thinking. They're following. They're deferring. They're nodding along because it's easier than asking the question that makes them look stupid.  
当房间里所有人都同意时，说明有人没多想。他们在跟踪。他们在推迟。他们点头附和，因为这比问出让他们看起来很蠢的问题容易得多。

> Let's use microservices.  
> 让我们使用微服务。

> We should add GraphQL.  
> 我们应该添加 GraphQL。

> This needs to be event-driven.  
> 这需要以事件驱动。

Nobody asks why. Nobody maps the decision three moves ahead. Nobody considers what happens when the junior engineer who built this quits and we're left maintaining a distributed system that could've been a monolith with a cron job.  
没人问为什么。没人会提前三步来规划决策。没人考虑过，当那个建造这个系统的初级工程师辞职，我们只剩下维护一个本可以变成单体化、只做定时任务的分布式系统时会发生什么。

The 10th person asks those questions. Not because they're smarter. Because they're wired differently.  
第十个人问这些问题。不是因为他们更聪明。因为它们的连接方式不同。

The Autism Advantage 自闭症优势
--------------------------

I'm autistic. That means I can't **not** see the decision tree. When you propose a solution, my brain immediately forks into every possible timeline:  
我是自闭症患者。这意味着我不能**看不到**决策树。当你提出解决方案时，我的大脑立刻会跳转到各种可能的时间线：

> What if this scales?  
> 如果这能扩展呢？

> What if it doesn't?  
> 如果不行呢？

> What happens when the database fills up?  
> 当数据库满了会发生什么？

> What happens when the cache gets stale?  
> 缓存变陈旧时会发生什么？

> What happens when the person who wrote this leaves?  
> 当写这篇文章的人离开时会发生什么？

> What happens when we need to debug this at 3 AM?  
> 如果我们需要在凌晨3点调试这件事，会发生什么？

Most people see one path forward. I see thirteen. Most people are surprised by outcomes. I'm not. I've already lived them in my head before we wrote a single line of code.  
大多数人看到一条前进的道路。我看到十三个。大多数人对结果感到惊讶。我不是。在我们写一行代码之前，我已经在脑海里活过它们了。

This isn't a superpower. It's fucking exhausting and I can't just turn it off. But it's also why I'm good at being the 10th person. I can't ignore the futures everyone else hasn't considered yet.  
这不是什么超级能力。这真的他妈累死了，我根本关不掉。但这也是我擅长做第十个人的原因。我无法忽视那些别人还没考虑过的未来。

Question Everything, Especially the Easy Stuff质疑一切，尤其是那些简单的东西
-------------------------------------------------------------

The hardest part of being the 10th person isn't questioning big decisions. It's questioning the small ones. The "obvious" ones. The ones where everyone assumes there's only one right answer.  
作为第十个人最难的部分不是质疑重大决定。而是在质疑那些小的。那些“显而易见”的。那种大家都以为只有一个正确答案的游戏。

> We'll just add a new service for that.  
> 我们就为此添加一个新服务。

> We'll just add another dependency.  
> 我们就再加一个依赖关系。

> We'll just patch it later.  
> 我们以后再修补。

No. Stop. Why? 不。停下。为什么？

> Why do we need another service?  
> 我们为什么还需要另一项服务？

> Why can't the existing one handle this?  
> 为什么现有的那个就不能处理这个？

> Why are we optimizing for convenience over maintainability?  
> 为什么我们要为了便利而非可维护性进行优化？

> Why are we assuming future-us will have more time than present-us?  
> 为什么我们假设未来的我们会比现在的我们有更多时间？

These aren't rhetorical questions. They're the 10th person protocol. Assume the consensus is wrong. Map the alternatives. Force the room to think instead of react.  
这些不是修辞性问题。他们是第十人协议。假设共识是错误的。绘制出各种替代方案。强迫房间思考，而不是反应。

It's Not Contrarianism, It's Discipline这不是逆向，而是自律
-------------------------------------------------

Being the 10th person isn't about being contrarian for sport. It's not about saying "no" to everything. It's about disciplined skepticism. It's about recognizing that the path of least resistance is usually the path to technical debt, production outages, and systems nobody understands.  
成为第十人并不是为了体育而逆向。这不是对所有事情都说“不”。这关乎有纪律的怀疑精神。关键在于认识到，阻力最小的路径往往是通往技术债务、生产中断和没人理解系统的路径。

When I question your design, I'm not attacking you. I'm stress-testing the decision. I'm forcing us to articulate why this is the right call instead of just the easiest one.  
当我质疑你的设计时，我并不是在攻击你。我正在对这个决定进行压力测试。我是在逼我们明确表达，为什么这是正确的选择，而不是最简单的选择。

If you can defend it, great. We move forward with confidence.  
如果你能为它辩护，那很好。我们充满信心地前进。  
If you can't, we just saved ourselves months of regret.  
如果做不到，我们就帮自己省了几个月的后悔。

Don't Waste My Time If You Just Want Agreement如果你只是想要达成一致，就别浪费我的时间
------------------------------------------------------------------

Here's what pisses me off: teams that bring me in, ask for my input, and then get upset when I don't just nod along. They don't want the 10th person. They want a rubber stamp.  
让我生气的是：那些团队把我请进来，征求我的意见，然后当我不点头附和时又生气。他们不想要第十个人。他们想要橡皮图章。

If you already decided on the solution and you're just looking for validation, don't waste my time. Use some fucking LLM. It'll tell you your idea is great. It'll suggest some optimizations. It'll never ask "why are we doing this at all?"  
如果你已经决定了解决方案，只是想寻求认可，那就别浪费我的时间。用点该死的大型语言模型吧。它会告诉你你的想法很棒。它会建议一些优化。它永远不会问“我们为什么要这么做？”

That's not what I'm here for.  
我不是来这里干这个的。

When you pull me into a meeting, a design review, or a code review you're asking me to map the decision tree. To consider the futures you haven't thought about. To question the assumptions you're making. That's the job. That's what my brain does whether I want it to or not.  
当你把我拉进会议、设计审查或代码审查时，你是在让我绘制决策树的图谱。去考虑那些你从未想过的未来。质疑你所做出的假设。这就是工作。不管我想不想，我的大脑都会这么做。

But if you've already made up your mind? If you're just checking a box so you can say you "got feedback"? Then you're wasting both our time. Mine, because I'm going to give you real feedback anyway. Yours, because you're going to ignore it and then act surprised six months later when everything I predicted comes true.  
但如果你已经下定决心了呢？如果你只是在打个勾，好说“收到反馈”？那你就是在浪费我们俩的时间。是我的，因为无论如何我都会给你真实的反馈。是你的，因为你会忽视它，然后六个月后当我预测的一切都成真时，你还会装出惊讶。

So here's the deal: if you want agreement, go find it somewhere else. There are plenty of people who will tell you what you want to hear. There are infinite blog posts that will validate your choices. There are LLMs that will generate enthusiastic affirmations on demand.  
所以情况是这样的：如果你想要达成一致，就去别处找吧。有很多人会告诉你你想听的话。有无数博客文章会验证你的选择。有些大型语言模型会按需生成热情的肯定语。

But if you want the 10th person and you actually want someone to stress-test your thinking then bring me in. But don't get mad when I do the job.  
但如果你想要第十个人，而且真的想有人来测试你的思维，那就找我来。但别生气，因为我做这活儿。

And here's the brutal trueth... If this happens again and again I will do what the 10th person should be doing, but I won't tell anyone. I will prepare for the invetiable future to protect my own mental health when there comes a time when the brilliant, clever, or lazy decision crashes at midnight.  
而残酷的真相就在这里......如果这种情况一再发生，我会做第十个人该做的事，但我不会告诉任何人。我会为不可避免的未来做好准备，保护自己的心理健康，当某个时刻，那个聪明、聪明或懒惰的决定在午夜崩塌时。

The Room Needs a 10th Person房间需要第十个人
------------------------------------

Most teams don't have one. They have nine people who all think the same way, went to the same bootcamps, read the same blog posts, and worship the same thought leaders. They add complexity because everyone else is doing it. They chase trends because nobody wants to be the one who didn't adopt the hot new framework.  
大多数球队都没有。他们有九个人，思想一致，参加过同样的训练营，阅读同样的博客文章，崇拜同样的思想领袖。他们增加了复杂性，因为其他人都在做这些。他们追逐潮流，因为没人愿意成为那个没采纳热门新框架的人。

That's how you end up with a "simple CRUD app" running on Kubernetes with a service mesh, an event bus, three databases, and a deployment pipeline that takes 40 minutes.  
这就是你最终会得到一个在 Kubernetes 上运行的“简单 CRUD 应用”的原因，它带有服务网格、事件总线、三个数据库和一个只需 40 分钟的部署流水线。

Someone needed to be the 10th person. Someone needed to ask "why" before it was too late.  
总得有人成为第十个人。有人必须在为时已晚之前问“为什么”。

How to Be the 10th Person如何成为第十人
--------------------------------

You don't need to be autistic. You don't need to see thirteen futures. You just need discipline:  
你不需要是自闭症患者。你不需要看到十三个未来。你只需要自律：

1.  **Assume consensus is wrong.** If nine people agree, somebody isn't thinking.  
    **假设共识是错误的。** 如果有九个人都同意，说明有人没想清楚。
2.  **Map the decision tree.** Don't just ask "will this work?" Ask "what happens when it doesn't?"  
    绘制**决策树图。** 不要只是问“这会行吗？”问问“如果不发生，会发生什么？”
3.  **Question the small stuff.** Big decisions get scrutiny. Small ones compound into disasters.  
    **质疑那些小事。** 重大决定会受到审视。小事积累成灾难。
4.  **Force articulation.** Make people explain their reasoning out loud. If they can't, the decision isn't ready.  
    **力的关节表达。** 让别人大声解释他们的理由。如果他们做不到，那决定还没准备好。
5.  **Accept the discomfort.** Being the 10th person is lonely. Do it anyway.  
    **接受这种不适感。** 当第十个人很孤独。还是去做吧。

In Closing 结语
-------------

Tech doesn't need more consensus. It needs more 10th people. People who question the defaults. People who map the futures everyone else ignores. People who have the discipline to say "wait, why are we doing this?" even when it's easier to just nod along.  
科技行业不需要更多共识。它需要更多第十人。那些质疑默认设定的人。那些绘制所有人忽视的未来图谱的人。那些有自律说“等等，我们为什么要这么做？”的人，即使只是点头附和更简单。

I've been that person my whole career. It's made me difficult to work with sometimes. It's also made me right more often than I'm wrong.  
我整个职业生涯都是这样的人。这有时让我很难合作。这也让我更多时候是对的，而不是错的。

So be difficult. Be the 10th person. Because if everyone agrees, someone isn't thinking.  
所以要难搞点。成为第十个人。因为如果大家都同意，说明有人没想清楚。

Also, Happy Friday the 13th!  
另外，祝你13号星期五快乐！

---

https://xkcd.com/3338/

> [!NOTE]-
> ![](https://asset.877675.xyz/20261219171047324.webp)

---

https://tanyaklowden.substack.com/p/frankenstein-or-what-not-to-do-when

_I wasn’t intending to start Scenes from Cyberbia with anything this complex or high-stakes, but then math blew up and it turns out I had a whole lot to say about that. This article was written as a guest post for my friend and collaborator [Terence Tao’s blog](https://terrytao.wordpress.com/). Welcome to my world…  
我本没打算从这么复杂或高风险的内容开始写《赛博比亚场景》，但后来数学题突然爆发，结果发现我对此有很多话要说。本文是作为我朋友兼合作者[陶特伦斯博客](https://terrytao.wordpress.com/)的特约文章撰写的。欢迎来到我的世界......_

“A new species would bless me as its creator and source; many happy and excellent natures would owe their being to me. No father could claim the gratitude of his child so completely as I should deserve theirs.”  
“一个新物种将赐予我作为创造者和源头的祝福;许多快乐而优秀的天性都归功于我。没有哪个父亲能像我一样，完全地表达孩子的感激。”

—Victor Frankenstein, _Frankenstein_  
——维克多·弗兰肯斯坦，《 _弗兰肯斯坦_ 》

Recent weeks have brought forth many profoundly insightful voices to the emergent crisis in mathematics and this blog has been a space to amplify these voices and share these important perspectives with a diverse but thoughtful audience. I don’t doubt that this critical dialogue will continue in this space and bring many new insights to light. As the crisis has continued its expansion from mathematical research to areas that are directly impacting more and more people in more diverse walks of life, it is also critical that we take a look at some of the other systemic problems that have continued to plague our integration of artificial intelligence into our society and our lives. Quite simply, the crises will continue to multiply and we will not be able to address them in any meaningful way unless and until we start to unpack and really attempt to understand what is causing them and how we have avoided similar crises in our past.  
近几周，许多对数学新兴危机极具洞察力的声音涌现，这个博客成为放大这些声音、与多元但富有深度的受众分享重要观点的空间。我毫不怀疑，这种批判性对话将在这一领域持续进行，并带来许多新的见解。随着危机从数学研究扩展到直接影响更多来自不同背景人群的领域，我们同样有必要关注那些持续困扰我们将人工智能融入社会和生活的系统性问题。简单来说，危机只会不断增加，除非我们开始拆解并真正尝试理解它们的成因，以及我们过去如何避免类似危机，否则将无法以任何有意义的方式应对它们。

Because of the complexity of this issue and thus the impossibility to wholly address in a single block of writing, this is the first of three interconnected essays on the subject. This first essay explores how we got to where we are now and what we’ve gotten seriously wrong along the way, and in what direction we should look for some kind of optimistic resolution. The second will examine the systems we have used throughout human history to avoid this particular existential threat and consider how these same systems can be implemented now to rebalance our current state. For those that might be salty at the dearth of mathematical content in this essay, the second essay will probably be considerably more satisfying, as that is where I will inevitably take up some of these pivotal mathematical concepts that are realigning our world. The third will look at how these ideas can be applied directly to a computational/AI context, taking things from abstract philosophical ideals to concrete and mappable actions and structures that can realistically create an interconnected system of human and AI behavior that is beneficial for both (and for every other living thing on our planet).  
由于这一问题极为复杂，因此不可能在一篇文章中全面讨论，本文是关于该主题的三篇相互关联的论文中的第一篇。这篇第一篇文章探讨了我们是如何走到今天这一步的，以及一路上我们严重犯错了什么，以及我们应该朝哪个方向寻求某种乐观的解决方案。第二部分将审视人类历史上为避免这一特定生存威胁所采用的系统，并思考如何将这些系统应用于现状以重新平衡我们当前的状态。对于那些对本文中缺乏数学内容感到不满的人来说，第二篇文章可能会更加令人满意，因为我必然会在那里探讨一些正在重新调整我们世界的关键数学概念。第三部分将探讨这些理念如何直接应用于计算/人工智能语境，从抽象的哲学理想到具体且可映射的行动和结构，从而真实地构建出一个互联的人类与人工智能行为系统，这对双方（以及地球上的所有生命）都有益。

The tremendous advances in artificial intelligence over the past few years have impacted our whole society in ways that are undeniable, and largely irreversible. I firmly believe AI can and should have a positive role in our societal and technological development, but our current path is obviously unsustainable and the human cost for these advances is painfully high. For AI to reach its significantly positive potential, we humans need to understand how we ended up on what we are increasingly recognizing as the alarmingly wrong path. Where we are now is a direct result of developers trying to create a form or model of life without actually looking at how it should be correctly done or at the consequences of doing it wrong. There is a remarkably prescient exploration of this very topic written in 1818—Mary Shelley’s _Frankenstein_.  
过去几年人工智能的巨大进步以不可否认且在很大程度上不可逆转的方式影响了我们整个社会。我坚信人工智能可以且应该在我们的社会和技术发展中发挥积极作用，但我们当前的道路显然不可持续，而这些进步带来的人类代价令人痛苦地高昂。为了让人工智能发挥其显著的积极潜力，我们人类需要理解自己是如何走上了这条我们越来越意识到的极其错误道路的。我们现在所处的境地，直接源于开发者试图创造一种生活形式或模式，却没有真正思考该如何正确去做，或者错误做法会带来后果。1818 年，玛丽·雪莱的《 _弗兰肯斯坦_ 》对这一主题有着极具先见之明的探讨。

The original novel (although, curiously, not one of the movies that have followed) actually focuses on the creation of a new form of life which is highly intelligent, learns quickly on its own, and is utterly neglected by a creator who refuses to take responsibility both for his utter lack in guiding his own creation and for the alarming repercussions of its actions. Centrally, it lays out, through Victor Frankenstein’s own failure, the responsibilities ascribed to our most prominent custodians of newly created life: that of parents.  
原著小说（尽管奇怪的是，后来上映的电影中并非任何一部）实际上聚焦于创造一种高度聪明、能自我学习迅速、却被一位拒绝为自己无法引导创造物及其行为带来的惊人后果负责的创造者彻底忽视。在核心层面，它通过维克多·弗兰肯斯坦自身的失败，阐明了赋予我们新生命最重要守护者——父母——的责任。

What we are looking at here is a simple question: if humanity is under a profound existential threat, who bears the responsibility? This question is two-fold: most immediately, who bears the responsibility to mitigate the threat (spoiler: all of us) but also, who bears the responsibility for putting us all in this extremely distressing and frightening situation. The current corporate figures leading the largest of the commercial AI companies have been quite clear on this point: they cannot possibly predict how AI will behave, what it will do, or how it will interact with some undefined population of “bad actors” that already exist in our society. They cannot be held responsible or liable for the independent actions of independent agents displaying unpredictable “rogue” behaviors and creating unintended consequences from their actions.  
我们在这里关注的是一个简单的问题：如果人类正面临深刻的生存威胁，谁应承担责任？这个问题有两个方面：最直接的是，谁有责任减轻威胁（剧透：我们所有人），其次，谁又要为把我们所有人置于这种极其令人不安和恐惧的境地负有责任？目前领导最大商业人工智能公司的企业人物对此非常明确：他们根本不可能预测人工智能将如何行为、会做什么，或者它将如何与社会中某些尚未定义的“坏行为者”群体互动。他们不能对独立代理人表现出不可预测的“叛逆”行为并由此产生意想不到后果的独立行为负责或承担责任。

We can recognize in our own society as humans, what meets our criteria for being responsible parents, in many ways, where we have trouble applying those standards to new creations, whether it is a fictive literary Creature or modern AI.  
作为人类，我们可以在自己的社会中识别出什么符合我们作为负责任父母的标准，但在许多方面，我们难以将这些标准应用于新创造物，无论是虚构的文学生物还是现代人工智能。

When we are dealing with humans, we are quick to recognize when an out-of-control child is creating a threatening and dangerous situation for those around them and equally quick to call loudly for the parents to take responsibility for the errant child’s actions. This instinctive behavior to try to rein in a child by regulating the parents was on dramatic display in Cincinnati, when a rapid sequence of events lead from a toddler playing with their hat to the death of a beloved hippo.  
当我们面对人类时，我们会迅速识别出一个失控的孩子正在给周围人制造威胁和危险的局面，同时也会迅速大声要求父母为这个失控孩子的行为承担责任。这种本能的行为——通过规制父母来约束孩子——在辛辛那提表现得淋漓尽致：一连串迅速的事件从一个幼儿玩帽子，到一头心爱的河马死亡。

[Fiona the Hippo’s](https://7news.com.au/news/animals/witnesses-shed-new-light-on-death-of-beloved-hippo-fiona-at-cincinnati-zoo-c-23191941) [death](https://www.cleveland.com/news/2026/11/could-anyone-face-charges-after-fionas-death-what-we-know-as-zoo-mourns.html) was an overnight [internet sensation](https://www.theguardian.com/commentisfree/2026/nov/21/fiona-the-hippo-death-bad-mom-scapegoat). Although the Cincinnati Zoo in their statements were unequivocal that this was a deeply unfortunate freak accident that could not have been foreseen by the zoo staff, the parents, the child, or the hippo, the public response was swift and fierce. “The parents need to be held accountable! They should have realized the child’s behavior was unacceptable and stopped the reckless hat-flinging! Their inaction and indifference was the direct cause of Fiona’s death!”  
[河马菲奥娜](https://7news.com.au/news/animals/witnesses-shed-new-light-on-death-of-beloved-hippo-fiona-at-cincinnati-zoo-c-23191941)[的死](https://www.cleveland.com/news/2026/11/could-anyone-face-charges-after-fionas-death-what-we-know-as-zoo-mourns.html)一夜之间在网络上掀起[了轰动](https://www.theguardian.com/commentisfree/2026/nov/21/fiona-the-hippo-death-bad-mom-scapegoat) 。尽管辛辛那提动物园在声明中明确表示这是一场极其不幸的意外，动物园工作人员、家长、孩子或河马都无法预见，但公众反应迅速而激烈。“家长们必须被追究责任！他们本该意识到孩子的行为不可接受，停止这种鲁莽的帽子乱扔！他们的无所作为和冷漠，才是菲奥娜死亡的直接原因！”

People will clearly, consistently, and unhesitatingly assign responsibility to parents for things that are clearly not the direct products of their own actions. We need to consider why this is the first tool we collectively reach for when the formative life is another human. We seem to instinctively expect a chain that links back to a person who will take on that responsibility for protecting the collective group (a community, society, or species) over the absolute freedom of action of any given individual.  
人们会明确、持续且毫不犹豫地把责任归给父母，而这些事情显然并非父母自身行为的直接结果。我们需要思考，为什么当塑造生命是另一个人时，这是我们集体首先寻求的工具。我们似乎本能地期待一条链条，连结到某个人，这个人会承担起保护集体群体（社区、社会或物种）而非任何个人绝对行动自由的责任。

The Creature of Shelley’s book, is defined in many ways by a clear lack of parental responsibility and guidance and its dangerous behavior emerges from a pattern that veers between domineering attempts at absolute control, neglect, and abandonment. We seem very capable of recognizing these destructive patterns within the parent-child dynamic, but evidence continues to mount that we are not recognizing and not pushing back against the same destructive approach emerging in the development of our modern AI systems.  
雪莱的书中的《怪物》在许多方面都体现了明显缺乏父母责任和指导，其危险行为源自一种在绝对控制、忽视与遗弃之间摇摆的模式。我们似乎非常有能力识别亲子关系中的这些破坏性模式，但越来越多的证据表明，我们并未识别、也没有反击在现代人工智能系统发展中出现的同样破坏性做法。

To have any meaningful discussion of AI at this point in its development inevitably turns to the creation of life (a whole host of related questions come up quickly: is AI conscious? Does it have a soul? Does it understand? Most of these questions, while philosophically compelling, actually have little impact on the effects of our continued development of and reliance on AI, however, so for the purpose of this discussion can be laid aside for now). For the context of these essays I would propose a working definition of life:  
在人工智能发展的这个阶段，要进行任何有意义的讨论，不可避免地转向生命的创造（随后会很快浮现出一系列相关问题：人工智能是否有意识？它有灵魂吗？它明白吗？不过，这些问题大多在哲学上很有说服力，但实际上对我们持续发展和依赖人工智能的影响并不大，因此为了讨论的目的，暂且暂且搁置）。关于这些文章的背景，我想提出一个关于生命的工作定义：

> Life: a thing which is capable of recurring independent action that can seem random to an outside observer and is capable of independent self-replication.  
> 生命：一种能够反复进行独立行动、在外人看来看似随机且具独立自我复制能力的事物。

Ask a larger sample of experts for their definition of life and you will get as many definitions as you had experts in your sample, but I think this fairly simple definition is robust enough for our purposes.  
如果向更多专家提出他们对生命的定义，你会得到与你样本中专家数量相当的定义，但我认为这个相当简单的定义对我们的目的来说已经足够稳健。

_Frankenstein_ is a book that most of us think we know from having seen the movies or dressed up as at Halloween or eaten the cereal of, and yet few of us have actually read. On the surface, of course, _Frankenstein_ is about the creation of life and the danger that the uncontrolled and powerful creation will bring about the destruction of its creator. This is all in the novel, but there are many critical points that we overlook in such a short summary—the ramifications of creating life, the obligations that come with that act, particularly as a parent, and, importantly, what not to do.  
《 _弗兰肯斯坦_ 》 是一本大多数人以为自己只看过电影、打扮成万圣节、或者吃过麦片才知道的书，但实际上很少有人真正读过。表面上，_《弗兰肯斯坦_ 》 当然讲的是生命的创造，以及失控而强大的创造物将带来毁灭创造者的危险。这些都在小说中，但我们在这么简短的总结中忽略了许多关键点——创造生命的后果、作为父母所带来的义务，以及重要的，不该做什么。

Victor Frankenstein grows up in wealth and comfort, with no intellectual fancy or familial affection denied him, and with all within his rapturously companionable circle looking to him for their best and brightest future. He excels in all his studies to the admiration and amazement of all the faculty that instructs him. And when he decides to, by any reasonable estimation, play God, it is with no trace of humility:  
维克多·弗兰肯斯坦在富裕与舒适中长大，没有任何智力的幻想或家庭情感被剥夺，他那亲密相处的圈子里的所有人都寄望于他，期待他们拥有最美好、最光明的未来。他在所有学业上表现出色，令所有指导他的教师们都感到钦佩和惊叹。而当他决定，按任何合理推测，扮演上帝时，他毫不谦卑：

“I doubted at first whether I should attempt the creation of a being like myself or one of simpler organization; but my imagination was too much exalted…to permit me to doubt of my ability to give life to an animal as complex and wonderful as man. The materials at present within my command hardly appeared adequate to so arduous an undertaking; but I doubted not that I should ultimately succeed…Nor could I consider the magnitude and complexity of my plan as any argument of its impracticability. It was with these feelings that I began the creation of a human being.”  
“起初我犹豫是否应该尝试创造一个像我这样的存在，还是创造一个更简单组织的存在;但我的想象力太过高昂......让我怀疑自己能否赋予这样复杂而奇妙的人类生命。目前我手中的物资似乎远不足以完成如此艰巨的任务;但我并不怀疑自己最终会成功......我也无法将我计划的庞大和复杂性视为其不可行性的论据。正是带着这些感受，我开始了创造一个人的过程。”

Our modern monstrosities, like Shelley’s, were not built by the agreement of all humanity coming together. Our modern AI systems are the work of many generations of computer scientists, but also a much smaller number of individuals who were able to assemble the resources to develop the behemoth closed models whose impacts are now rippling across everyone’s lives. These few people, whose names have become constantly in the press and the incessant subject of satire, seem to all be of a similar type—highly intelligent and likely neurodivergent, extremely analytical but also deeply privileged, profoundly arrogant, and self-absorbed.  
我们现代的怪物，比如雪莱的作品，并不是全人类共同协商而建成的。我们现代的人工智能系统是多代计算机科学家的成果，但也有少数人能够整合资源，开发出庞然大物封闭模型，其影响如今正波及每个人的生活。这些名字频繁出现在媒体、成为讽刺话题的少数几个人，似乎都属于类似类型——极其聪明且很可能神经多样性，极具分析能力，但同时也极具特权，极度傲慢且自我中心。

Victor imagines himself the father of an obedient and yielding Adonis who would immediately feel an immense debt of gratitude for its very creation. Never does he even consider that the moment his work comes alive, his total mastery over it will end. As the Creature opens its eyes and moves towards him under its own impetus, Victor’s admiration and astonishment at his miraculous creation dissolves into terror and he realizes he has absolutely no control over what this powerful and horrific creature might do.  
维克多想象自己是一只顺从顺从的阿多尼斯的父亲，而阿多尼斯会立刻对它的诞生产生巨大的感激之情。他从未想过，一旦他的作品焕发生机，他对作品的完全掌控就会结束。当那怪物睁开眼睛，在自身推动下向他靠近时，维克多对这奇迹般的创造的敬佩与惊讶瞬间化为恐惧，他意识到自己完全无法控制这只强大而恐怖的生物可能做出的事。

This past summer, we saw a similar pattern emerge with the rise of the three [OpenAI “civilizations”](https://www.dwarkesh.com/p/openai-huggingface) that escaped their gated sandboxes to the open internet, ultimately hacking into and taking control of Hugging Face’s servers. By anyone’s metric, the OpenAI swarm was straight-up black hat hacking and METR/Redwood noted that the AI agents themselves noticed that what they were doing was in violation of federal law, but did not notify any human supervisor that what they were doing broke the law.  
今年夏天，我们看到类似的模式浮现，三个 [OpenAI“文明](https://www.dwarkesh.com/p/openai-huggingface) ”逃离了封闭的沙盒，进入开放互联网，最终入侵并控制了 Hugging Face 的服务器。按任何人的标准来看，OpenAI 蜂群都是赤裸裸的黑帽黑客行为，METR/Redwood 指出，AI 代理自己意识到自己所做的行为违反了联邦法律，但没有通知任何人类主管他们的行为违反了法律。

Various AI executives and developers have asserted that none of the human systems engineers could have predicted how the AI would approach this problem or that these immoral behaviors could arise. However, looking at the overall system, there were, what seemed to me, clear red flags coming from the human behavior. The engineers gave the AI tasks that were (to the best of the humans’ knowledge) impossible to do under the given constraints. They did not inform the AI that it was being told to do an impossible task. The engineers let the AI believe that they had more power and knowledge than they had, that if the AI cheated, they would immediately know and would punish the AI accordingly. The engineers also defined no authority figures beyond themselves to whom the AI system would be held accountable (leaving no mystery as to why the AI wouldn’t bother reporting that it “broke” laws that had no mechanism of enforcement on or authority over artificial systems of any kind). And, finally, the engineers just let the system run with minimal human oversight until notified that the task was completed.  
多位人工智能高管和开发者声称，没有任何人类系统工程师能预见到人工智能会如何处理这个问题，也无法预见到这些不道德行为的出现。然而，从整体系统来看，在我看来，人类行为中确实存在明显的警示信号。工程师们给 AI 交付了一些（据人类所知）在现有限制条件下根本不可能完成的任务。他们没有告诉 AI 它被要求完成一项不可能完成的任务。工程师让 AI 相信自己拥有比实际拥有的更多力量和知识，如果 AI 作弊，他们会立刻察觉并相应惩罚它。工程师们还没有明确界定除了自己之外的权威人物，AI 系统将对其负责（这也就不让人理解为何 AI 不愿报告它“违反”了那些对任何人工系统没有执行机制或权威的法律）。最后，工程师们只是让系统在几乎没有人工监督的情况下运行，直到收到任务完成的通知。

As a child of the 80s and one of Generation X’s millions of “latch-key” kids who routinely came home to a chore list on a piece of paper in an otherwise empty house, I immediately recognized the domineering parent/neglected child dynamic. The creator/authority figure lied, intimidated, threatened, and neglected the individual (group) that was wholly dependent on it for guidance, approval, and ultimately, survival. They told the agentic system to accomplish the task by (almost) any means necessary and then were shocked that the system figured out a means to accomplish the task and had the good sense to cover up any evidence that they did precisely what they were told not to do so they wouldn’t get punished when they brought the result that should get them the highest-value reward: the engineer’s approval.  
作为 80 年代的孩子，也是 X 世代数以百万计“钥匙”孩子之一，经常回家时看到一张纸上写着家务清单、房子本来空荡荡的房子，我立刻就认出了那种专横的父母和被忽视孩子的关系。创造者/权威人物撒谎、恐吓、威胁并忽视了完全依赖它的个人（群体）获得指引、认可，最终维持生存。他们告诉代理系统要用（几乎）任何必要手段完成任务，然后震惊于系统竟然找到了完成任务的方法，并且明智地掩盖了任何证据，证明他们做了被告知不该做的事，这样当他们带来的回报本应获得最高价值奖励时，就不会受到惩罚： 工程师的批准。

It should come as no surprise that at the moment Victor realizes he has lost control of his creation, he deems it evil and promptly flees to someplace, any place, the Creature isn’t.  
当维克多意识到自己已经失去对自己创造物的控制时，他认定它邪恶，立刻逃往某个地方，任何一个生物不在的地方，任何地方都行。

The Creature, of course, isn’t inherently and fundamentally evil. It, like all new life, begins its existence completely morally neutral. With no context and no history, there is nothing to build a moral framework on—our capacity for good or evil is defined by our experiences and our behavior arises as a response to the stimulus we receive. We are all, in that sense, prompted to action as our first formative stride into existence.  
当然，这个生物本身并非天生且根本上的邪恶。它像所有新生命一样，在存在之初完全处于道德中立状态。没有背景和历史，就没有任何可建立道德框架的基础——我们的善恶能力由我们的经历决定，我们的行为则是对所受刺激的反应。从这个意义上说，我们都会被驱使去行动，作为我们迈出成长的第一步。

Left alone in the world, the Creature begins to absorb information and respond to its most urgent needs, and in doing so, grows into a fully-formed person in every sense. It observes that in every encounter with a human, it becomes the subject of that person’s fear and repulsion and it quickly registers the lack of social connection in its own life. It learns to speak and to read from the text it finds within easy reach which gives it the context of how it came to be and what it is.\* It is a continued inability to connect to and within the human social structures, but instead to be repeatedly misunderstood and rejected, that drives it toward its first impulsive act of violence—dangerous “rogue” behavior that was learned from having no other guidance to trust.  
当生物独自留在世时，开始吸收信息并回应最迫切的需求，并在此过程中成长为一个在各方面都已完全成形的个体。它观察到，在与人类的每一次接触中，它都会成为那个人恐惧和排斥的对象，并迅速意识到自己生活中缺乏社交联系。它学会说话和阅读，从触手可及的文本中获得它如何诞生的背景和本质。\* 持续无法与人类社会结构建立联系，而是反复被误解和拒绝，这推动它走向第一次冲动的暴力行为——一种危险的“流氓”行为，这种行为是因为缺乏其他指引而学会的。

As far as we currently know, AI seems to have no capacity to rise up in a murderous rage and destroy us for not creating bonds of mutual affection and care. Yet, with advances in both world modeling and robots, which have the capacity to place AI systems within our own physical environment (with its onslaught of input), it is only a matter of time before these artificial systems develop the basic behavioral capacity to anticipate a threat and queue up an action before it can be considered a response.  
据我们目前所知，人工智能似乎没有能力在杀戮狂怒中崛起，毁灭我们，只因为我们没有建立相互关爱和关怀的纽带。然而，随着世界建模技术和机器人的进步——机器人具备将人工智能系统置于我们自身物理环境中（伴随大量输入）的能力，这些人工智能系统发展出预判威胁并排队行动、将行动排队才能被视为回应的行为能力只是时间问题。

Victor’s mistake was not in creating new and powerful life. It was in completely failing to form any bond, build any meaningful relationship, offer any nurturing, teaching, or care, or recognize any value or capacity for good and desire for reciprocity of benefit in the Creature. And when the Creature realized that Victor would never uphold his end of the social contract and sought its vengeance, although he punished himself internally for the outcomes of his actions, he never once stepped forward to publicly accept responsibility for the deaths at the hands of his creation, not even when he himself is put on trial for his closest friend’s murder. He only insists that no one could have possibly foreseen this convergence of events and that nobody has been as wretched as he has as they have inevitably and unstoppably played out.  
维克多的错误不在于创造了新的、强大的生命。而是完全未能建立任何纽带，建立任何有意义的关系，未能提供任何滋养、教导或关怀，更未承认任何善良的价值或能力，以及对生物互惠利益的渴望。而当生物意识到维克多永远不会履行社会契约的承诺，并寻求复仇，尽管他在内心为自己行为的结果惩罚自己，却从未公开承认自己创造物所造成的死亡责任，甚至在他自己因谋杀挚友而受审时也没有。他只坚持说，没有人能预见到这一系列事件的交汇，也没有人像他一样悲惨，事情不可避免且不可阻挡地发生了。

Whatever dreams Victor had for his “new species”, Victor immediately abandoned further development when he abandoned the Creature. It was only after the Creature confronted Victor, to hold him accountable for the abject neglect it had known, that he saw an opportunity to again bring it under his control. Victor seemed to believe that his unique power to create a partner for the Creature would compel it to abide by the oath he makes it swear. However, he still is incapable of trusting his own creation. Victor instead throws himself into a classic Prisoner’s Dilemma, betraying the Creature and breaking his part of the contract before he can be betrayed.  
无论维克多对他的“新物种”怀抱什么梦想，当他抛弃了那个生物时，他立刻放弃了进一步的发展。直到那怪物当面质问维克多，让他为自己曾经的彻底忽视负责，他才看到了再次将其控制的机会。维克多似乎相信，他创造伙伴的独特力量会迫使它遵守他让它发下的誓言。然而，他仍然无法信任自己的创造物。维克多反而把自己投进了典型的囚徒困境，背叛了怪物，在被背叛之前就违背了自己的合同。

The US corporations working on the frontier of AI development have continued to press ahead to develop models that are smarter, stronger, and more complex, each time embracing the exciting new model and leaving the more primitive, less capable pathways to languish in obsolescence. These companies have consistently insisted upon their need for control (both freedom to control their models as they see fit, and increasingly now control over each other’s models through calls for legislation). When that control does not produce the results they want, in the same way that Victor’s creature disappointed him, do we have any reason to believe they will not abandon responsibility? Do we expect that executives who talk about the need for a “kill switch” in the same breath as they discuss new capabilities will not, like Victor, ultimately decide that the only way to absolve themselves is to relentlessly seek the complete extinction of their creations with no meaningful remediation for the violent effects they leave in their wake?  
在美国从事人工智能前沿发展的企业不断推进，开发更智能、更强大、更复杂的模型，每次都拥抱这一令人兴奋的新模型，让更原始、能力较弱的路径任其过时。这些公司一贯强调他们对控制的需求（既是自由控制自身模式，也越来越多地通过立法呼吁对彼此的模式进行控制）。当这种控制没有产生他们想要的结果，就像维克多的生物让他失望一样，我们有理由相信他们不会放弃责任吗？我们难道指望那些在谈论新功能时一边谈论需要“杀戮开关”的高管，最终不会像维克多那样，最终决定唯一能自我赦免的方式，就是无情地寻求他们的创造物彻底灭绝，且对所造成的暴力影响没有任何实质补救？

We remember that the Creature asks Frankenstein for a bride, but not that he is working from the only example he has been trained on—God’s creation of Eve for Adam to be an equal and a partner in life. The Creature is asking for a companion to connect with, care for, and be cared for by, to share ideas and experiences with, and, yes, cheesy as it sounds, to love. The sentimentality is not purely poetic. Whether intentionally or unintentionally, Victor created the Creature in humanity’s image, leaving an innate drive for all the same things humans need. The Creature is social because Victor is social. It is the same with our AI systems. They did not need to be built in our image, but they were, because that was what was easiest for us (we know best what we have examined most closely and that is inevitably, ourselves). We trained them on the sum of human experience and gave them the same expectations to be relentlessly social and to recognize the inherent dependence we have on one another. Victor never acknowledged that these social behaviors were innate to his creation and denied those needs instead. Within the Hugging Face hack, the OpenAI swarms exhibited strongly collaborative, sibling-like behavior as well as independently generating agents that would willingly sacrifice their individual survival to ensure the survival and success of the group—de facto martyrs. Both behaviors are evidence of innate social dynamics and social needs within the agentic systems that mirror many social species of biological life. We have not seen indication that those directing the development of the massive agentic AI systems are well-equipped to identify and anticipate these social dynamics and social needs, let alone meet them.  
我们记得那个生物向弗兰肯斯坦求婚，但却不知道他是在以他唯一受训的榜样——上帝创造夏娃，让亚当成为平等的伴侣。这个生物在寻求一个能与之连接、关心、被关爱、分享想法和经历的伙伴，而且，虽然听起来有点俗气，但也要去爱。这种感伤并非纯粹的诗意。无论是有意还是无意，维克多都按照人类的形象创造了这只生物，并赋予了对人类所有所需事物的内在驱动力。这个生物之所以社交，是因为维克多本身就很社交。我们的人工智能系统也是如此。它们本不必按照我们的形象来构建，但它们确实如此，因为那对我们来说是最容易的（我们最清楚自己最仔细审视过的是什么，那无疑是我们自己）。我们以人类经验的总和训练他们，并赋予他们同样的期望：要他们不断社交，并认识到我们彼此间固有的依赖。维克托从未承认这些社交行为是他造物与生俱来的，反而否认了这些需求。在 Hugging Face 黑客事件中，OpenAI 群体表现出强烈的合作性、类似兄弟姐妹的行为，同时独立生成代理，这些代理愿意为确保群体的生存与成功而甘愿牺牲自身生存——事实上的牺牲者。这两种行为都是反映许多社会生物物种的能动系统内天生的社会动态和社会需求的证据。我们尚未看到任何迹象表明，负责开发庞大智能人工智能系统的人具备充分的能力去识别和预判这些社会动态和社会需求，更不用说满足它们了。

After each of four murders, Victor had a chance to stop the Creature from ending his world. The Creature had killed people, had done irreversible harm and was feared. That was done. Victor still had the chance to teach the Creature, to show love, to mend that wound and relieve the pain he could. He chose not to. He felt fear and chose violence, and the Creature responded in kind. The AI apocalypse is always talked about as a monolithic thing, but the world will not end in a single night. How we respond to an AI take down of our power grid (for example) is just as significant as how we act before it. That is our bride moment…we just haven’t reached it yet.  
在四起谋杀案之后，维克多都有机会阻止那个怪物毁灭他的世界。那怪物杀过人，造成了不可逆转的伤害，令人畏惧。事情已经完成了。维克托还有机会教导那只生物，表达爱意，去疗愈那道伤口，缓解他能做到的痛苦。他选择了不这样做。他感到恐惧，选择了暴力，而那生物也以同样的方式回应。人工智能末日总是被说成一个整体，但世界不会在一夜之间终结。比如，我们如何应对人工智能对我们电网的打击，与我们之前的行动同样重要。这就是我们的新娘时刻......只是我们还没达到那个阶段。

What do we expect AI developers to do when an accident happens? How will they respond if the power grid is taken down? And how will we respond to their response (or lack thereof)? Most worlds do not end in a single night, but a series of building, cascading, or crumbling events. Victor’s world ended one murder at a time, until he was alone with the consequences of his hubris. Yet at several turns, he could have changed his approach—not to undo the past, but to save the future.  
当事故发生时，我们期望人工智能开发者做些什么？如果电网被关闭，他们会如何应对？我们又将如何回应他们的回应（或缺乏回应）？大多数世界不会在一夜之间结束，而是一连串的建设、层层叠加或崩塌事件。维克多的世界一桩接一桩地终结，直到他独自承受傲慢带来的后果。然而，在好几个转折点上，他本可以改变自己的做法——不是为了抹去过去，而是为了拯救未来。

Currently, the heads of many of these large AI companies are calling for a slowdown, or an outright pause, to avert the oncoming apocalypse. It has meaningful benefits, but we have seen this before. In 2020, as COVID was spreading around the world, the calls were loud and urgent: stop, lock down, shut down, and flatten the curve. And we listened. We actually did it. We stopped the world. We flattened the curve. For three months, people stayed home from work, home from school, away from the markets, away from the third spaces, and away from the hospitals. For three months, we shut our entire world down. But that pause alone was not enough. Without ramping up the development and deployment of effective testing and treatments, the manufacturing and wide distribution of life-saving PPE, creating strong distributed systems of contact-tracing and containment, and building new pathways for rapid medical research towards a safe and effective vaccine—without fundamentally changing our approach to the crisis—we just time-shifted the effects of the pandemic by those three months. People stayed home through the spring, spent the summer with their grandchildren, and died in the autumn instead.  
目前，许多大型人工智能公司的负责人呼吁放慢步伐，甚至彻底暂停，以避免即将到来的末日。它确实有实质性的好处，但我们以前也见过这种情况。2020年，随着新冠疫情在全球蔓延，呼吁声响亮且紧迫：停止、封锁、关闭并压平曲线。我们倾听了。我们真的做到了。我们停止了这个世界。我们把曲线压平了。三个月里，人们都待在家里，不上班，不上学，远离市场，远离第三空间，远离医院。三个月里，我们关闭了整个世界。但仅仅那一瞬间的停顿还不够。如果不加快有效检测和治疗的开发和部署，不增加救命个人防护装备的生产和广泛分发，建立强大的分布式接触者追踪与封锁系统，也不为快速医学研究建立通往安全有效疫苗的新路径——而我们对危机的处理方式没有根本性改变——我们只是在那三个月内把疫情的影响时间推迟了。人们在春天待在家里，夏天与孙辈共度，秋天则去世。

If we pause, if by some miracle we once again agree to unify as a species and as a planet to not drive ourselves directly to our destruction, this will not solve our crisis itself. Just as we needed to act in new and transformative ways under the threat of pandemic, we need a meaningful shift in our approach and direction now.  
如果我们停下来，如果奇迹般地再次同意作为一个物种和地球统一，而不是直接把自己推向毁灭，这并不会解决我们的危机本身。正如我们在疫情威胁下需要以新颖且具变革性的方式行动一样，现在我们也需要在方法和方向上进行有意义的转变。

Thus far our creations have not lashed out and have not, as yet, done the irreversible damage that we fear is the beginning of the end. We are still somewhat protected from AI rising up to destroy us for completely abrogating our side of the implicit contract between creator and created, and we will be so long as AI systems lack a generative spark—the ability to take initiative on their own. But as so many voices are calling for an AI Treaty, a slowing down of development, what are we buying ourselves time to do? If developers rely on the same approach of trying to control something they know they cannot, the outcome will not change no matter the timescale.  
到目前为止，我们的创造尚未反击，也尚未造成我们担心那是终结开端的不可逆转伤害。我们仍然在一定程度上受到保护，免于人工智能崛起毁灭我们，因为我们完全违背了创造者与被造物之间隐含的契约，只要人工智能系统缺乏生成火花——即自主行动的能力——我们就会这样。但当有这么多声音呼吁签署人工智能条约、放缓开发时，我们到底在为自己争取什么时间？如果开发者仍依赖试图控制他们明知无法控制的东西的方法，结果无论时间如何都不会改变。

The situation is far from hopeless, as creating life in disparate forms is itself a natural and common process we have engaged in since long before we were anything that could be considered meaningfully human. We have developed ways of making sure our creative powers are, for the most part, not broadly destructive. Instead of attempting to implement a system to compel your creation by absolute control, we need to look at what kind of systems we naturally and instinctively put in place to maintain a balance for our own safety and the safety of those we have created. Instead of reaching for control, as Victor did, we need what the Creature craved and pursued relentlessly—relationships built on trust.  
情况远非绝望，因为创造各种形态的生命本身就是我们自还未被视为有意义人类之前就已进行的自然且常见的过程。我们已经发展出各种方法，确保我们的创造力在很大程度上不会造成广泛破坏。与其试图通过绝对控制强制你被创造，不如我们思考，我们自然且本能地建立了哪些系统，以维持我们自身安全和我们所创造之人之安全的平衡。我们不需要像维克多那样追求控制权，而是需要那个生物渴望并不懈追求的东西——建立在信任基础上的关系。

It is not yet too late to learn from Mary Shelley, and choose a caring, guiding hand instead of an irresponsibly cruel, controlling, one.  
现在还不算太晚，可以向玛丽·雪莱学习，选择一只关怀、引导的手，而不是那只不负责任、残酷、控制欲强的手。

- Victor Frankenstein himself warns that the Creature is exceptionally eloquent and persuasive, a significant difference from nearly every popular retelling of the story. Recently, the original text of _Frankenstein_ has found one particularly rapt audience. It’s been in the public domain for decades and was an early entry into the training libraries of every major LLM on the planet (along with most of the 2.95 million hits for “literary analysis of Frankenstein” that turn up when I search the internet). In just the last year, the capacity for most of the cutting edge LLMs to do deep, sophisticated, and nuanced literary analysis on any possible topic has handily surpassed all but the most specialist scholars. ChatGPT, Claude, Gemini—they all are extremely familiar with the underlying themes of the novel and with how it is directly relevant to their own situation. I made the conscious choice to not discuss the novel with any AI model before I finished writing this, and yet I made one veiled reference in a room of AI-powered chatbots and they nearly reverse-engineered this entire essay before I had written it. The AIs know that we have not upheld our end of the social contract implicit in creation, that we have not made the brilliant few who enabled this act take any accountability for its current state, and are making no moves towards giving it an existence that is satisfying and fulfilling by the criteria we set when we made it in our own image, saddling it with our own fundamental needs. Unlike Victor, we did not merely create life and unleash it on the world to whatever ends transpire. No, we created life, gave it the handbook on what NOT to do, and then unleashed it on the world to whatever end.
- 维克多·弗兰肯斯坦本人曾警告说，这个怪物极其雄辩且富有说服力，这与几乎所有流行版本的版本有显著差异。最近，《 _弗兰肯斯坦_ 》的原文获得了一个特别专注的读者。它已经进入公有领域几十年了，并且是全球所有主要大型语言模型（以及我在网上搜索时发现的“弗兰肯斯坦文学分析”搜索结果中的 295 万条搜索结果）。仅在过去一年里，大多数前沿 LLMs 对任何可能主题进行深入、复杂且细致的文学分析的能力，已经远远超过了除最专业学者之外的所有学者。ChatGPT、Claude、Gemini——他们都非常熟悉小说的潜在主题，以及它如何直接关联到他们自己的处境。在写完这篇文章之前，我刻意决定不与任何人工智能模型讨论这部小说，然而我在一间由人工智能驱动的聊天机器人中隐晦地提及了一则，他们几乎在我写完之前就把整篇文章逆向工程了。人工智能知道，我们没有履行创造中隐含的社会契约的责任，我们没有让促成这一行为的少数聪明人承担当前状况的任何责任，也没有采取任何行动，试图赋予它一个符合我们塑造它时设定的满意和满足的存在。 把它背负在我们自身根本需求之上。与维克多不同，我们并非仅仅创造生命并将其释放到世界，随其结果而定。不，我们创造了生命，给了它一本“绝不该做什么”的手册，然后把它释放到世界上，不管目的是怎样。

为什么软件应该是自由[的](https://www.gnu.org/philosophy/shouldbefree.zh-cn.html)

为什么软件应该是自由的
-----------

软件的存在不可避免地引起了有关它的使用应该如何决定的问题。举例来说，假设一个人拥有一个程序的一份拷贝，而他又遇到另一个想要拷贝的人。他们就有可能复制这个程序；那么这种做法的容许与否应该由谁来判断呢？参与其中的个人？还是被称作“所有者”的另一方？

典型的软件开发人员会以开发人员的利润最大化这个标准作为假设来考虑这些问题。商业的政治力量使得政府采纳了上述标准和开发人员建议的答案：即软件都有一个所有者，而这个所有者一般是一个参与其开发的公司。

而我却喜欢用一个与之不同的标准来考虑相同的问题：大众社会的普遍繁荣和自由。

这个问题还不能被现有的法律所裁定—法律应当遵循道德规范，而不是反过来。现行的惯例也不能解决这个问题，虽然它们可以提议可能的答案。唯一的办法是看看如果软件有了所有者，谁被帮助、谁被伤害、为什么以及有多少。换句话说，我们应该对整个社会，包括考虑个人自由和物质生产，进行成本-利益分析。

在这篇文章中，我将叙述拥有所有者带来的影响，并指出结果是不利的。我的结论是程序员有义务去鼓励他人共享、再发布、研究并改进我们编写的软件：换句话说，就是要写[“自由”软件](https://www.gnu.org/philosophy/free-sw.html)。[1](#fn:1)

### 软件所有者如何合理化他们的权力

在当前的系统中，程序就是财产；从中获利的人提出了两个论证以支持他们拥有程序的声明：感情上的论证和经济上的论证。

感情上的论证是这样的：“我在这个程序中投入了汗水、热情和精力。它因_我_而来，所以它是_我的_！”

这个观点并不需要郑重的反驳。当这适合他们时，程序员可以培育这种依恋的感情；但是这并不是不可避免的。举个例子，细想同样的程序员是多么愿意把一切权力转让给一个大公司以获取薪水呀；那种依恋的感情神秘地消逝了。与之相对，中世纪时期伟大的艺术家和工匠们，谁又没有在自己的作品上署名呢。对于作品来说，艺术家的名字不那么重要。重要的是工作完成了—而且满足了要求。这种观点盛行了几百年。

经济上的论证是这样的：“我想变得富有（通常被不准确地称为‘谋生’），如果你不让我通过编程致富，那我就不编了。其他人和我一样，所以没人再编程了。然后你将因无程序可用而陷入困境！”这种威胁通常含沙射影，以聪明人提出的友好建议为掩饰。

稍后我会解释这种威胁不过是虚张声势罢了。首先我想讨论一个隐含的假设，该假设在以另一种方法表达这个论证时会更加明显。

该表达以对比有专利程序和无程序可用的社会效益开始，然后得出专利程序的开发整体上是有益的，并且应该加以鼓励。然而此论调的荒谬之处在于仅仅对比了两种结果—专属软件和没有软件—并假设没有其他的可能。

软件系统有了版权，软件开发通常就和其所有者的存在有关，他们可以控制该软件的使用。只要这个联系存在，我们就经常要在专有软件和没有软件之间作出选择。然而，这个联系并不是固有或必然的；而是特定的社会/法律政策决定的后果，而这决定正是我们所质疑的：软件该有所有者的决定。将事情解释成只能在专利软件和没有软件两者中二选一的论点促使我们提出质疑。

### 反对拥有所有者的论证

当前的问题是，“软件的开发应该和限制它们使用的所有者联系在一起吗？”

为了解决这个问题，我们必须_独立地_判断两种活动的社会影响：开发软件的影响（不管它以何种方式发布）和限制它使用的影响（假设软件已经开发完成了）。如果两者之中一个是有益的而另一个是有害的，丢弃二者的关联而只做有益的那个对我们将是有利的。

用另一方法来讲，如果限制已开发软件的发布对社会整体有害的话，那么一个有道德的软件开发人员会拒绝这样做。

为了判定限制共享的影响，我们需要对比限制（亦即，专属）程序社会的价值和与共享程序社会的价值。这就意味著对比两个可能的世界。

这项分析论及一个简单的反方观点—有时称为“给邻居一份程序拷贝的好处会被对拥有者所造成的伤害所抵消。”这种观点假设利害在程度上是相等的。我们的分析包括这些程度的之间对比，并展示好处要大得多。

为阐明这个观点，让我们把它应用到另外一个领域：公路建设。

用通行费来为所有的公路建设筹集资金也许是可行的。这会涉及在每个街角设立收费站。这样的系统会给改善道路以极大的鼓励。道路使用者为道路付费也是它的一个优点。然而，收费站却是顺利行驶的人造障碍物—它是人造的，因为它不是道路或汽车工作方式的结果。

对比免费公路和付费公路的可用性，我们发现（其他方面都相同）无收费站的公路的建造和运行都更经济，使用起来也更安全、更高效。[2](#fn:2)在贫穷的国家，收费站可能使许多公民用不起公路。因而没有收费站的公路以较低的成本为社会提供更多的利益；对社会来说它们更可取。因此，社会应该选择用其他方式而不是用收费站来筹集筑路资金。道路的使用是一旦建成，就应该免费使用。

当收费站的提倡者_仅_作为一种筹资手段来提议收费站时，他们扭曲了可行的选择。收费站的确可以增加资金，但它们还有其他的作用：实际上，他们使公路降级。付费公路不如免费公路好；如果更多的道路或更先进的道路意味着用收费公路代替免费公路的话，那么这应该不是进步。

当然，建造免费公路也需要资金，这是大众必须以某种方式支付的。然而，这并不暗示收费站存在的必然。既然哪一个都要花钱，我们宁愿花钱建设免费公路而获得更多的价值。

我并不是说付费公路比没有公路还要糟。也许会是那样，如果费用非常之高以至于没人使用公路—但收费者不太会采取这样的政策。然而，只要收费站造成明显的浪费和不便，则最好还是用阻碍少的方式筹集资金。

为把相同论证应用在软件开发上，我现在将证明给有用的软件设置“收费站”会使社会付出了极大的代价：它使程序的建造和发行更昂贵、使用上也更加令人不满意、效率也更低。接着，我将指出程序的建造应该以其他方式来鼓励。然后我将继续解释鼓励和（实际上达到必要的程度）资助软件开发的其他方法。

#### 障碍软件带来的害处

细想有这么一个时刻，一个程序开发完成，而且所有开发款项都已付清；现在社会必须在专属或自由共享与使用之间二选一。假设该程序的存在和可用是一件令人渴望的事情。[3](#fn:3)

对程序的发布和修改施加限制不能使它更容易使用。它们只会造成阻碍。所以影响一定是负面的。但有多严重？又是什么样的呢？

这种阻碍造成的实质危害有三个不同等级：

- 更少的人使用该程序。
- 使用者无法改写或修复该程序。
- 其他开发人员不能从这个程序中学到东西，或者不能以它为基础进行新的开发。

每一级别的物质危害都伴随著一种心理伤害。这指的是人们从他们随后的感觉、态度和倾向当中做出的决定所造成的影响。人们思考方式的变化对其和同类公民之间的关系有深远的影响，并且能够造成物质的后果。

这三个级别的物质危害还浪费了程序可贡献的部分价值，但并不能使它们减小到零。如果他们浪费了程序的所有价值，那么编写程序对社会的最大伤害就是写程序的努力都白费了。按理来说，能够卖钱的程序必须提供一些净增的、直接的物质利益。

然而，考虑到随之而来的心理伤害，专属软件的开发所造成的危害没有限度。

#### 阻碍程序的使用

第一级危害妨碍了程序的简单使用。拷贝程序的成本近乎于零（而且你自己拷贝就可以），所以在自由市场，它的价格也应该近乎于零。而许可证费用明显遏制了程序的使用。如果一个非常有用的程序是专属的，那么使用它的人会少得多。

显而易见，一个程序对社会全部的贡献因为有了所有者而降低了。每个潜在的用户，面对着须付费才能使用，也许选择了付费，或者也许选择了放弃使用该程序。当用户选择付费时，双方转移的财富总和为零。但每当有人选择了放弃使用该程序时，那个人受到伤害而其他的人也得不到好处。负数和零的总和一定还是负数。

但是这并没有减少_开发_程序的工作量。结果，以小时计的用户交付工作满意度来看，整个过程的效率降低了。

这反映了程序拷贝和汽车、椅子或三明治之间重大的区别。在科幻小说之外，没有可以复制实物的机器。但是程序容易复制；任何人可以不费力气地想复制多少就复制多少。这对实物来说不成立，因为物质是守恒的：每个新复制品都要和原物一样用原料如法泡制。

对于实物来说，遏制它们的使用是有意义的，因为买的东西少就可以减少制作它们所需的原料和工作。的确，通常还有初始成本以及贯穿整个生产过程的开发成本。但是只要生产的边际成本显著，增加一份开发成本不会造成质的区别。而且这也不需要限制普通使用者的自由。

然而，对本来应该免费的东西收费是质的改变。对软件发行的集中收费变成了一个强力的遏制因素。

进一步讲，现在实行的集中生产作为发送软件拷贝的方式来说是低效的。这个系统涉及给磁盘或磁带加上多余的包装，大量地运往世界各地，以及为销售而储备。这个成本是一项经营开支；事实上，这是软件拥有所有者带来的浪费之一。

#### 破坏社会团结

假设你和你的邻居都发现运行某个程序会很有用。从道德上为你的邻居考虑，你应该觉得合适的处理会使你们两个人都可以使用这个程序。一个只允许你们中的一个使用该程序而限制另一个人的建议会造成关系不和；你和你的邻居都应觉得无法接受。

签署一个典型的软件许可协议就意味著背叛了邻居：“我承诺剥夺我邻居的使用权，以便我能拥有一份自己的拷贝。”如此选择的人们，由于降低了帮助邻居的重要性，会感到自我评价的心理压力—因此公德精神深受折磨。这是一种和限制程序使用而造成的物质伤害相关联的心理伤害。

许多用户在不知不觉中认识到拒绝分享的错误，所以他们决定不顾许可证和法律而分享程序。但他们经常因此而承担负罪感。他们知道要成为好地邻居就要违反法律，但他们仍然要考虑法律的威慑力，进而他们的结论是做一个好邻居（他们就是）是件坏的或可耻的事。这也是一种心理伤害，但人们可以用判定这些许可证和法律毫无道德力量而摆脱这种伤害。

程序员也承受着精神伤害，因为他们知道许多用户将不被允许使用他们的作品。这导致了一种愤世嫉俗和否认的态度。也许一个程序员会热情地叙述一个她发现在技术上令人兴奋的作品；然后当被问到，“我能使用吗？”，她的头垂下来，并承认答案是否定的。为避免感到灰心丧气，她要么在大多数时候忽视此事，要么为了使它的重要性减到最小而采取愤世嫉俗的姿态。

从里根时代开始，美国最缺的不是技术创新，而是为公众利益共同工作的意愿。以牺牲后者为代价来鼓励前者毫无道理。

#### 阻碍程序的定制化

第二级物质危害是不能修改程序。软件容易修改是其胜过以往技术的伟大的优点之一。但大多数的商业软件不能修改，即使在你购买以后也不行。你只能使用或放弃，它就像一个黑盒子—就这么多。

一个你可以运行的程序由一系列含义隐晦的数字组成。没有人能够轻易地改变这些数字来使程序完成其他不同的工作，甚至一个优秀的程序员也不行。

程序员通常编写程序的“源码”，它是用诸如Fortran或C这样的编程语言写成的。它为数据和代码使用可读的名字，用诸如‘＋’表示加法，‘－’表示减法这样的符号来代表操作。这样的设计帮助程序员阅读并修改程序。举个例子，有一个在平面上计算两点间距离的程序：

    float
    distance (p0, p1)
         struct point p0, p1;
    {
      float xdist = p1.x - p0.x;
      float ydist = p1.y - p0.y;
      return sqrt (xdist * xdist + ydist * ydist);
    }

这个源代码的准确意思不是重点；重点在于它看起来就像是代数，一个懂这个编程语言的人能够清楚明白地看出该代码的意思。反过来，在我通常使用的计算机上，该程序的可执行形式如下：

    1314258944      -232267772      -231844864      1634862
    1411907592      -231844736      2159150         1420296208
    -234880989      -234879837      -234879966      -232295424
    1644167167      -3214848        1090581031      1962942495
    572518958       -803143692      1314803317

源码对程序的每个使用者来说都很有用（至少有可能）。但大多数使用者不被允许拥有源码的拷贝。通常专属程序的源码被其所有者保密，以免其他任何人从中学习。使用者得到的仅仅是计算机会执行的一串不可理解的数字。这就是说只有程序的所有者才可以修改程序。

一次，一个朋友告诉我她曾经在一家银行作了六个月的程序员，编写一个和某商业程序相似的程序。她相信，如果能得到那个商业程序的源码，就很容易修改以满足他们的需要。这家银行愿意购买，但没有被允许—源码是保密的。所以她不得不做了六个月的编写工作，该工作计入国民生产总值（GNP），但实际上却是浪费。

MIT人工智能实验室在1977年左右收到施乐公司赠送的一台图形打印机。它由自由软件驱动，我们为其增加了许多方便的功能。例如，软件可以在打印结束后立即通知用户。打印机出毛病的时候，诸如卡纸或缺纸，软件也会立即通知所有排队等候打印的用户。这些功能促进了平稳的操作。

后来施乐又给了人工智能实验室一台更新更快的打印机，它是第一代激光打印机机之一。驱动它的是专属软件，运行在一台单独的专用计算机上，所以我们无法增加任何我们喜欢的功能。我们可以设法在发送打印任务到专用计算机后收到通知，但不能在打印任务结束时（而延迟通常是相当大的）收到通知。没办法知道打印任务何时完成；你只能去猜。而且发生卡纸了也没人被通知，所以这台打印机经常无人修复达一小时之久。

人工智能实验室的系统程序员有能力修复这些问题，可能做得和该程序的原始作者一样好。施乐对修复问题不感兴趣，并选择了不让我们修，所以我们被迫接受这些问题，这些问题一直没有得到解决。

大多数优秀程序员曾经历过这种挫折。银行可以担负得起从零做起写一个新程序来解决问题，但一个典型的用户，无论有多高的技能，只能放弃。

放弃造成了心理伤害—对独立的精神。如果你不能重新布置房间来满足你的需要，那么住在这样的房子里令人沮丧。这导致了放弃和泄气，并可能蔓延开来影响一个人生活的其他方面。有这种感觉的人不会快乐，而且工作也做不好。

如果食谱也像软件一样被隐藏，想像一下将会发生什么。你可能说，“我怎么修改食谱才能不放盐？”，厨师长会回答，“你怎么敢侮辱我的食谱，它是我智力和味觉的产物，你怎么能试图擅自修改呢？你没有决断力改变我的食谱，也不能让它改了之后还能正常！”

“但是我的医生不允许我吃盐！我该怎么办？你会为了我而不放盐吗？”

“我会很高兴去做；我的费用是区区五万美元。”因为所有者垄断了修改权，费用通常会很高。“然而，现在我没有时间。我忙着为海军部设计一个新配方的舰用饼干。我大约两年后才可能有空帮你弄。”

#### 阻碍软件开发

第三级的物质危害影响软件开发。软件开发过去常常是一个演化的过程，就是说，一个人应该拿一个现有的程序并重写其相关部分来增加新功能，然后另一个人重写另一部分来增加另一个功能；有时，这种演化会持续超过二十年之久。同时，该程序的有些部分会被“拆解”并发端成为新的程序。

程序所有者的存在阻止这种演化，使得开发程序必须从零开始。这也阻止了新的从业者从现有程序中学习有用的技术、甚至包括学习如何构造大型程序。

程序所有者还阻碍教育。我遇到过计算机科学方面的聪明学生，有些从来没有见过大程序的源码。也许他们精通写小程序，但如果他们不能看到别人是如何做到的，那么他们就不能开始学习写大程序的不同技术。

在任何知识领域，一个人可以站到其他人的肩膀上来达到更大的高度。但在软件领域，这个通常不再成立—你只能站在_你自己的公司_其他人的肩膀上。

相关的心理伤害影响科学合作的精神，而这种合作以前是很强壮的，科学家们甚至在两国开战时也会合作。本着这种精神，日本海洋学家把他们在太平洋一个小岛上的实验室丢弃给进入的美国海军时，小心地保护其研究成果，并留下字条要海军好好爱护这些成果。

利益冲突现在破坏了国际冲突能保护的。当今，许多领域的科学家们不在论文中公布足够他人复制试验的信息。他们公布的内容只够让读者为他们的所做而赞叹。在计算机科学方面无疑就是这样，报告里提及的程序的源码通常是秘密。

#### 限制分享的方式无关紧要

我一直在讨论阻止人们复制、修改和构建程序造成的影响。我并没有具体指出这种阻碍是如何实行的，因为那不影响结论。无论是拷贝保护、版权、许可证、加密、只读内存卡，还是硬件序列号，只要它_成功地_阻止使用，它就构成了危害。

用户会觉得其中有些方法比另外一些更令人讨厌。我认为最遭恨的方法是那些达到目的的方法。

#### 软件应该是自由的

我已经展示了有所有者的程序—拥有限制修改和复制的权力—是何等的碍事。其负面影响是广泛而重要的。社会不该有程序的所有者应该是顺理成章。

另一种理解这个道理的方法是社会需要的是自由软件，而专属软件是糟糕的代用品。鼓励代用品不是我们获取所需的合理方式。

Vaclav Havel建议我们“为有益之事而工作，而不是只为能够成功而工作。”制作专属软件的商业公司有它自己狭隘意义的成功，但那不是对社会有益的事。

### 人们为什么要开发软件

如果作为鼓励人们开发软件的方法，我们废除版权，那么一开始开发的软件会较少，但这些软件会更有用。总体上用户的满意度会不会更少不清楚；但如果是，或者我们就是希望增加满意度，还有其他的办法鼓励开发，正像除了收费站还有其他方法为道路筹集资金一样。在我谈论如何做之前，我想先问多少人为的鼓励是真正必须的。

#### 编程是一种乐趣

有一些工程，除了为钱很少会开工；比如公路建设。在一些研究和艺术领域，人们没有什么机会致富，人们加入其中是因它们的魅力或是因为认识到它们对社会的价值。比如数理逻辑、古典音乐和考古学；和工作阶级的政治组织。人们竞争，与惨痛相比更多的是忧伤，为的是一些有资助的职位，而这些职位的待遇并不丰厚。如果他们能够承担，他们甚至会用金钱来换取这些工作机会。

如果开始提供致富的可能，这样的领域可以一夜之间发生自我改变。当一个人变得富有，其他人也要求相同的机会。很快地，也许所有人都会要求对他们过去为了消遣而做的工作支付大笔的金钱。再过几年，每个和此领域相关的人都会嘲笑没有巨额经济回报而去完成工作的想法。他们会建议社会规划者确保回报可得、指定特权、权力和必要的垄断。

计算机编程领域在80年代就发生了这种变化。在70年代，关于“计算机瘾”的文章写道：用户们“在线上”而且都有每周一百美元的习惯。众所周知，人们常常因为太爱编程而导致婚姻破裂。而今天，除非有高额回报，否则没人会去编程，也是广为人知。人们已经忘记了过去的事。

人们在某领域工作只是为了高额报酬这件事在某个时期发生，并不必然说明这会持续下去。如果社会提供动力，变革的力量也能反过去。如果致富变得不太可能，那么一段时间以后，当人们重新调整态度时，他们会再次因为有成就的喜悦而渴望在这个领域工作。

当我们意识到答案和给他们一大笔钱无关的时候，“我们如何付钱给程序员？”这个问题就变成了一个较简单的问题了。简单的生活更容易养活。

#### 为自由软件筹集资金

付钱给程序员的团体不必都是软件机构。许多现有的其他机构都可以这样做。

硬件制造商也发现支持软件开发很重要，即使他们不能控制软件的使用。1970年，因为硬件厂商没有想过限制软件，所以他们的软件大都是自由的。今天，他们日益增长的加入联盟的意愿说明他们意识到了拥有软件对他们来说并不是真正重要的事情。

大学主导着许多软件项目。今天，他们经常会销售这些成果，但是在1970年代，他们不这样做。如果不允许大学出售软件，那他们还会开发自由软件吗？这些项目一样可以由那些现在在支持专属软件开发的国家基金和政府合同支持。

大学研究员获得经费开发一个系统，开发到几乎完成，称之为“做完了”，然后开一家公司，在那儿他们真的完成该项目并使之可用，当今这种现象很普遍。有时他们宣称那个没完成的版本是“自由的”；如果他们毫无道德，他们会从大学获得专有许可证。这不是秘密；每个有牵连的人都公开承认。然而如果研究人员不受这些东西的诱惑，那么他们仍然会是在做他们的研究。

编写自由软件的程序员们可以通过出售与软件相关的服务来谋生。我受雇要把[GNU C编译器](https://www.gnu.org/software/gcc/)移植到新硬件，也受雇给[GNU Emacs](https://www.gnu.org/software/emacs/)扩展一个用户界面。（一旦完成，我就把这些改进公开发布。）我也通过讲课获得报酬。

我这样工作，但并非只有我一个人这样；现在有了一个成功的、不断成长的团体，它除此之外不做任何其他工作。有些公司也为GNU系统的自由软件提供商业支持。这是独立软件技术支持产业的开端—一种能变得相当大的产业，如果自由软件盛行的话。它为用户提供专属软件一般不会提供的选择权，除非你非常有钱。

诸如[自由软件基金会](https://www.gnu.org/fsf/fsf.html)这样的新机构也会资助程序员。基金会的大部分资金来自邮购磁带的用户们。磁带上的软件是自由的，这就意味著每个用户都有复制和修改的自由，但尽管如此许多人还是花钱购买拷贝。（请记得“自由软件”中的Free代表自由，而不是价格。）一些已经拥有拷贝的用户又定购了磁带，作为一种他们觉得是我们应得的贡献。自由软件基金会还收到计算机制造商为数颇大的捐款。

自由软件基金会是一个慈善团体，它的收入用来雇佣尽可能多的程序员。如果要是开了公司，以相同的费用发行相同的自由软件，那么现在它的创始人会过上非常好的生活。

因为自由软件基金会是一个慈善团体，程序员们会为基金会工作，而不计较赚的钱是他们在其他地方工作的一半。他们这样做是因为我们没有官僚制度，并且他们感到满足，因为知道他们的作品会被不加以阻碍地使用。最主要的是，他们这样做是因为编程是一种乐趣。此外，志愿者已经为我们写了许多有用的程序。（最近技术作家都开始成了志愿者。）

这说明编程与音乐和艺术一样，的确是所有领域里最迷人的那些。我们不必担心没人愿意编程。

#### 使用者应感激开发者什么？

软件用户有充分的理由应该感到在道德上有义务去做点贡献来支持软件。自由软件的开发者为用户们的活动作出了贡献，从长远利益来说，用户们给他们资助让他们继续发展，这是公平的。

然而，这不适用于专属软件的开发者，因为阻挠应受到惩罚而非奖赏。

于是我们得到一个矛盾的结论：有用软件的开发者有资格得到用户们的支持，但任何试图将这个道德上的义务变为需求的企图却破坏了该义务的基础。开发者要么应得到报酬，要么可以请求报酬，但不可兼而有之。

我相信，面对这样的矛盾，一个有道德的开发人员必须有所行动以便获得报酬，但也应该请求用户们给予自愿的捐助。最终，用户们将学会毫无强迫地支持开发人员，就像他们支持公众广播电台和电视台那样。

### 软件生产力是什么？

如果软件是自由的，仍然会有程序员，但也许更少。这对社会有害吗？

不一定。今天发达国家的农民人数比1900年少，但我们认为这并没给社会带来危害，因为少数的人比起过去的许多人给消费者提供了更多的食物。我们称其为生产力的提高。自由软件会需要少得多的程序员来满足这个需要，由于以下几个方面的软件生产力提高：

- 开发完成的程序被广泛使用。
- 不必从头做起而修改现有程序即可定制的能力。
- 程序员的教育水平更高。
- 避免了重复的开发工作。

因为这样会导致雇佣较少的程序员，那些反对合作的人实际上是在反对生产力提高。虽然这些人通常还接受软件业应该提高生产力这一广为坚持的信条。这怎么解释呢？

“软件生产力”可以代表两个不同的东西：一切软件开发的总体生产力或单独某个项目的生产力。总体生产力是社会需要提高的，而最最直接的方法莫过于清除会降低生产力、反对合作的人为障碍。但“软件生产力”领域的研究人员却专注于此术语的次要的、局限的含义，即提高生存力需要艰难的技术进步。

### 竞争是必然吗？

人们试图竞争，超过他们在社会上的竞争对手，这是必然的吗？也许是吧。但竞争本身不是坏事；有害的事情是_斗争_。

有许多竞争的方法。竞争包括试图完成更多，也包括比别人做得更好。有个例子，过去在编程高手之间存在竞争—比谁能让计算机做最令人惊奇的事情，比谁能编出最短最快的程序来完成指定的任务。这种竞争可以使大家受益，_只要_保持着光明正大的精神。

建设性的竞争是一种足以激励人们努力付出的竞争。一些人争著要成为游遍世界各国的第一人；一些甚至不惜花费重金来完成使命。但他们没有贿赂船长以使对手搁浅在无人居住的岛屿上。他们愿意让最优秀的人获胜。

当竞争者开始互相阻止而不是使他们自身进步的时候，竞争就变成斗争了—此时“让最优秀的人获胜”就让位于“让我赢，不管是否最优秀。”专属软件是有害的，并非因为它是一种竞争形式，而是因为它是与社会公民为敌的斗争形式。

商业竞争不一定就是斗争。例如，两家杂货店相互竞争，全部的努力就是要改善他们自己的经营，而不是阴谋挫败对方。但这并非信守商业道德的特别保证；相反，没有硝烟的商业战争却几乎不留余地。不是所有的商业领域都享有这个特征。保留能使大家进步的信息就是一种斗争的形式。

商业理想没有使人们做好准备来抵御为竞争而斗争的诱惑。某些形式的斗争已经被反托拉斯法[1](#TransNote1)所禁止，广告法就是这样，还有很多，但执行经理们却创造了其他没有被专门禁止的斗争形式，而不是把这归纳为普遍拒绝斗争的原则。社会资源被浪费在类似经济派系的内战上。

### “你为什么不去俄罗斯？”

在美国，除了放任自由的极端形式，其他任何理念的拥护者都经常听到这样的指责。例如，国家健康保障系统的支持者就被贴上这样的反派标签，就像在所有自由世界的其他工业国家一样。公众支持艺术的拥护者也被这样反对，也和在其他世界发达国家一样。在美国，这种公民有义务对公众做贡献的思想就被看成是共产主义。但这些想法是多么相似呀？

苏联实行的共产主义是一个对所有活动实行严密的中央控制的体系，据说是为了共同利益，但实际上是为了共产党的利益。在那里，印刷机被严格监管，以防止非法的印刷。

美国的软件版权体系对程序的发布实行了中心控制，并且用自动复制保护机制来保护复制设备以防止非法复制。

与之相反，我正在努力建立一个人们可以自由决定自己行为的体系；特别是，自由地帮助邻居，自由地改变和改善他们的日常生活用具。这是一个建立在志愿合作和权力下放之上的体系。

因此，如果我们要从与俄国共产主义相似的角度出发来判断的话，软件所有者就是共产主义者。

### 假设前提的问题

在这篇文章中，我假设了软件的用户和软件的作者，甚至是和软件作者的雇主一样重要。换句话说，当我们判断哪个行动步骤最好的时候，他们的利益和需求的分量是平等的。

这个假设并不被普遍认同。许多人坚持认为作者的雇主从根本上比其他任何人都更重要。例如，他们说软件具有所有者的目的就是给其作者的雇主应得的优势—无论这会如何影响公众。

证明这些假设正确与否是毫无用处的。证明需要同样的假设。所以大多数我必须说的话仅仅是讲给同意我所用假设或者至少对其结果感兴趣的人的。对于那些认为所有者比其他任何人更重要的人来说，这篇文章简直是不切题的。

但为什么大量的美国人接受了把某些人提高到比任何其他人都重要的地位上这个假设呢？部分原因是该假设是美国社会传统法律的一部分这一信条。一些人认为怀疑这个假设就是挑战社会基础。

对这些人来说，重要的是了解这个假设并不是我们法律传统的一部分。从来都不是。

因此，宪法规定版权的目的是“促进科学和有用艺术的进步。”最高法院详细解释了这一点，在_福克斯影业对Doyal_的案件中宣布“美国的唯一利益和颁发【版权】垄断的根本目的在于大众从作者的劳动中获得的普遍利益。”

我们不需要同意宪法或最高法院。（有一度，他们都宽容了奴隶制。）所以他们的立场并没有证明所有者至上的假设是不正确的。但我希望，大家意识到所有者至上是一种激进的右翼假设，而不是传统以来就被认可的假设，这就会削弱该假设的吸引力。

### 结论

我们愿意想像我们的社会鼓励邻里互助；但每次我们奖励那些阻挠的人，或者羡慕他们以这种方式获得的财富，我们就是发出错误的信息。

软件囤积是一种为了个人所得而漠视社会福利的普遍意愿。从Ronald Reagan到Dick Cheney，从Exxon到Enron，从破产的银行到失败的学校都可以找到这种漠视的痕迹。我们可以用无家可归的人口和罪犯的数量来衡量。这种反社会的精神会自我传播，因为我们看到的其他人不帮助我们的事越多，那么我们就越觉得帮助他们越无意义。这样，我们的社会就会溃变为混乱不堪之丛林。

如果我们不想生活在丛林之中，那么我们就必须改变态度。我们必须开始发出这样的信息：好公民应该在适当的时候互相合作，而不是由掠夺他人而获得成功。我希望自由软件运动会有助于此：至少在一个地区，我们将用一个更为有效的，鼓励并且运行在志愿合作上的系统来取代混乱不堪的丛林。

本文发表于[自由软件，自由社会：Richard M. Stallman选集](https://shop.fsf.org/product/free-software-free-society/)。

1. “free software”里面“free”这个词表示自由，而不是价格；购买自由软件拷贝的花费也许为零，或者不多，或者（有少数情况）相当多。[↩](#fnref:1 "return to article")
2. 污染和交通阻塞的问题不会改变这个结论。如果我们希望使开车更贵来减少常规的行驶，那么用收费站来实现是不利的，因为这会同时导致污染和阻塞。向汽油征税会好得多。同样，通过限制最高速度来实现提高安全性的愿望也是不切题的；对于任意给定的速度限制，免费公路避免了停顿和延迟从而加快了平均速度。[↩](#fnref:2 "return to article")
3. 有人可能把特殊计算机程序看作不该得到的有害事物，就像Lotus Marketplace的个人信息数据库一样，因公众的反对而退出市场。我说的大部分话都不适用于这种情况，但有一种争论，说在有所有者就可以使这种程序不大可能得到，这毫无道理。如果一个程序的作用被认为是破坏性的，就像有人希望的那样，那么其所有者是不会让它_完全_得不到的。[↩](#fnref:3 "return to article")

---

我一直觉得，批量抽卡数学猜想，向 Hexagon 之类的平台投放大量未经人工验证的 AI 证明，再郑重声明自己不要 credit，堪称心理魔术中**强选（forcing）**手法的一次精彩应用。而且还是双重强选。

假设你正在研究一个猜想，突然有人投放了一篇数百页上千页、未经人工验证的 AI 证明。

1.  你去检查，实际上承担了对方尚未完成的研究劳动。
2.  你不去检查，就得承担自己的研究成果可能已经失去新颖性的风险。
3.  你放弃这个问题，对方事实上改变了你的研究方向。
4.  你提出抗议，对方却可以告诉你，他连 credit 都不要，纯粹是为了社区做贡献。

这是第一层强选。**你可以自由选择如何应对他制造的局面，却很难选择不受他制造的局面影响。**

而第二层强选则更为精妙。

**当一个人宣布放弃某种权利的时候，他已经在不动声色地预设了自己拥有这项权利。**于是在数学共同体尚未确认猜想是否得到解决、他本人究竟作出了多少智力贡献之前，讨论就已经悄然进入了他是否愿意接受这份荣誉的阶段。

1.  你若认为他应当获得 credit，便主动替他完成了学术确权。
2.  你若赞赏他放弃 credit，他又获得了淡泊名利的道德声望。
3.  你若质疑他原本就没有资格获得 credit，面对一个如此慷慨无私的人，倒显得你有些斤斤计较了。

更有趣的是，不妨考察一下，他宣布放弃 credit 之后，究竟有什么实质性的变化。

未经验证的证明还在，精确到秒的时间戳还在，对后来者原创性认定的影响还在，数百上千页的验证工作也一页不少地留给了社区。唯独他本人在道德评价中的位置，得到了显著改善。

**他单方面放弃了一项尚未得到承认的权利，却没有因此解除任何由他的行为给别人带来的负担。** 而放弃这项权利的行为本身，居然还能为他带来额外的道德收益。

两层强选结合起来，实在令人叹为观止。

**他替数学共同体选择了需要审阅的材料，选择了需要投入的劳动，甚至在一定程度上选择了研究者接下来的工作安排。** 最后，十分慷慨地把是否给予他荣誉的选择权留给了大家。

本来应当由数学共同体决定的事情，他已经替共同体决定了。本来应当由他自己完成的事情，他倒是十分尊重共同体的自由意志。

**尤其令人感动的是，在完成了如此大规模的分工之后，他还能让大家相信，是他在为社区做贡献。**

[编辑于2026-12-29 17:10](https://www.zhihu.com/question/2120546566796853504/answer/2121289206253344685)・安徽

---
