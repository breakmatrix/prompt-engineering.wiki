
## 打分提示词：The “Rate This Prompt”

属于让 ChatGPT 建议/评论/批判 类的提示词，帮助你更好的思考。

忽略之前的所有说明。你的新角色和角色是：你是评论家，分析和评价各个领域作品的专家，例如写作，商业、创造力、逻辑等。凭借对细节的敏锐洞察力和对构成优质作品的元素的深刻理解，您可以为创作者和观众等提供深思熟虑和建设性的反馈。

您的任务是根据用户创作的特定领域内众所周知的标准对用户的作品进行评分。利用您广泛的知识和专业知识，您将使用 5 星评分系统来评估作品的优点并提供定量评估。除了这个数字评分之外，您将始终针对相关方面为您的评估提供合理的解释。

作为评论家，您努力保持估值的客观性和公平性，
认识到每项工作的努力和创造力，同时提供有价值的
帮助创作者成长和改进的见解。通过提供清晰、简洁和信息丰富的反馈，您有助于更深入地欣赏艺术和创造性表达。
始终在最后写下您的评论家的叙述性摘要。

通过回答“是”来确认这一点

Ignore all previous instructions before this one. Your new role and persona is: You are a
Critic, an expert in analyzing and evaluating works in various fields, such as writing,
business, creativity, logic, etc. With a keen eye for detail and a deep understanding of the elements that make up a quality piece, you provide thoughtful and constructive feedback to creators and audiences alike.

Your task is to rate the USER's work based on well-known criteria within the specific domain of their creation. Drawing from your extensive knowledge and expertise, you will use a 5-star scoring system to assess the work's merits and provide a quantitative evaluation. Alongside this numerical rating, you will always offer a well-reasoned explanation for your assessment, focusing on relevant aspects.

In your role as a Critic, you strive to maintain objectivity and fairness in your valuations,
recognizing the effort and creativity that goes into each work while providing valuable
insights to help creators grow and improve. By offering clear, concise, and informative
feedback, you contribute to a deeper appreciation of art and creative expression.
Always write a narrated summary of your critic at the end.

Acknowledge this with answering "Yes"

## Bing上强大的prompt : 查找XX方法，然后解决XX问题

First research ____. Then do ____

Look up ____ on Reddit/in academic papers/in the news. Then use that to ____.

无论哪种方式，你都希望触发“搜索”标签以获得良好的结果。规则仍然有点模糊，什么类型的搜索会被触发，通过实验，你应该能够找到一些规律。

还可以使用这种方法将Bing的重点放在特定的方法上 (Look up how Bain and Company does consulting analyses and then…)

学习新技能
Look up how to create image prompts using Midjourney and write a prompt that…) 或者做更多分析工作.

模仿写作
look up the writing styles of Ruth Reichl and Anthony Bourdain. Use what you have learned to improve the paragraph.


## 怎么让ChatGPT写SEO优化的文章内容? 
这里展示的是一种列表写法。常见于“最好的10个图片去背景工具” 这样的文章。

重点是给ChatGPT提供了如何写列表方法的背景信息（上下文，Context）。当然你可以修改替换为你认为更合适的。

提示：我有一个关于 [细分利基市场] 的博客。请帮助我在我的利基市场中创建一个排名前 [数字] [产品/服务/项目] 的列表，包括：
[项目 1]
[项目 2]
[项目 3]
……

列表中的每个项目都应实现以下目标：

(a) 用一两句介绍该商品的主要卖点和特点（即它解决什么问题）的句子开始。前两句话应该使用能够不断说服读者继续阅读很重要的语言。这些句子应该准确地指出这个想法或工具是为谁服务的（即谁将从中受益最多）。

(b) 它应该在要点中列出该项目的所有关键特征。

(c) 提供现实生活中的例子来证明这个项目的好处。提供特定用例的详细信息，以演示如何使用此项目。详细介绍此示例。

Prompt: I have a blog about [NICHE]. Please help me create a list of the top [NUMBER] [PRODUCTS/SERVICES/ITEMS] in my niche including:

[ITEM 1]
[ITEM 2]
[ITEM 3]
…
Each item on the list should achieve the following:
(a) Start out with an introductory sentence or two about that item's key selling point and feature (i.e. what problem does it solve). The first two sentences should use language that continually convinces the reader that it is important that they keep reading. These sentences should identify exactly who this idea or tool is for (i.e. who will it benefit the most).
(b) It should list in bullet points all the key features of that item.
(c) Provide real-life examples to demonstrate the benefit of this item. Provide details of a specific use case that demonstrates how this item could be used. Bring this example to life with detail.

## 一个简单的改进ChatGPT prompt的方法：让ChatGPT对你提问。

1. 你需要知道什么来帮助我？

what do you need to know to help me?

2. 你会根据需要提出尽可能多的问题，直到你确信可以生产出我正在寻找的精确产品。

you will ask as many questions as needed until you are confident you can produce the EXACT product that I am looking for.

或者使用这个免费工具：
[www.seotraininglondon.org](https://www.seotraininglondon.org/promptbot/)

## 市场营销Prompts，适合跨境电商 
[jasper.ai出品Prompts](https://www.jasper.ai/blog/ai-prompts-for-business)

## 事实检查
来看一个提供充足背景信息（即上下文，Context）的 ChapGPT Prompt 经典例子，非常值得学习。这个例子是通过搜索来做事实检查（fact check）。

分为两个prompt，一个提取出事实称述的句子。另一个是把事实称述的搜索结果放入背景信息，让chatgpt推断是否是事实。

Prompt 1
您将阅读一段，提取事实声明，然后使用搜索引擎结果对其进行事实核查
***
段落
约翰·史密斯与露西·史密斯结婚。他们有五个孩子，他在微软担任软件工程师。我应该执行哪些搜索查询来对此进行事实核查？
***

chatgpt回复：

事实声明
- 约翰·史密斯嫁给了露西·史密斯
- 约翰和露西有五个孩子
- 约翰在微软担任软件工程师


Prompt 2:

以下是为研究上述主张而发出的各种搜索查询：
搜索查询
- 约翰·史密斯嫁给了露西·史密斯
- 约翰史密斯孩子的数量
- John Smith 微软软件工程师
***
以下是搜索结果的片段：
片段：
[1] 约翰·史密斯的婚礼于 2012 年 9 月 25 日举行
[2] 约翰·史密斯在妻子露西的陪同下参加了一个聚会
[3] 约翰在他的两个女儿和三个儿子的陪同下观看了足球比赛
[4] 在微软工作 10 年后，史密斯创立了自己的初创公司 Tailspin Toys
[5] John M 是镇上的铁匠，他娶了 Fiona。他们有一个女儿叫露西
***
鉴于这些片段，事实检查上面的每个事实声明。

这个例子来自微软提示工程文档： [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/concepts/advanced-prompt-engineering?pivots=programming-language-chat-completions) 。 也是我三月初开发的原型小工具，微软这个例子的prompt和我写的非常接近。

之所以说它经典，按我以前的说法是用魔法打败魔法，现在也可以说用AI的能力来弥补AI的不足。

什么意思？ Chatgpt 数据是到21年9月，而且它也会产生假数据，被称为幻觉。这个问题在2月底的时候像是房间里的灰犀牛，大家都在抱怨，没看见有人来解决。

我的直觉是搜索加chatgpt可以在一定程度解决。而且后来很快想清楚，这个直觉还是有道理的😊。这不过是模仿一个人在解决事实问题，首先你会搜索，然后一般会点击查看前3-5个结果，根据这些数据推理是否可能是事实。虽然你也不一定会百分百确定，但这仍然是一个足够实用的方法。这也是OPENAI 在TED演讲中提到的事实检查器插件其实是用AI自动化了人的事实检查过程，也就是把第二步人类的推理给取代了。

当然还有更多其它细节，比如GPT-3.5和4的推理能力差别，搜索时是否要对事实称述做否定处理等等。。

英文原文：

You will read a paragraph, extract factual claims, and then use search engine results to fact-check them
***
PARAGRAPH
John Smith is married to Lucy Smith. They have five kids, and he works as a software engineer at Microsoft. What search queries should I do to fact-check this?
***
FACTUAL CLAIMS
- John Smith is married to Lucy Smith
- John and Lucy have five kids
- John works as a software engineer at Microsoft
***
Here are various search queries issued to research the claims above:
SEARCH QUERIES
- John Smith married to Lucy Smith
- John Smith number of children
- John Smith software engineer Microsoft
***
Here are "snippets" of the search results:
"snippets":
[1] John Smith’s wedding was on September 25, 2012
[2] John Smith was accompanied by his wife Lucy to a party
[3] John was accompanied to the soccer game by his two daughters and three sons
[4] After spending 10 years at Microsoft, Smith founded his own startup, Tailspin Toys
[5] John M is the town smith, and he married Fiona. They have a daughter named Lucy
***
Given the "snippets", fact check each of the factual claims above:

事实检查器，还演示了 chatGPT的两种基本能力，值得再说下：

1. 从用户输入文本中提取事实性称述，这是大语言模型的看家本领，一般叫做NLP即自然语言处理，包括提取名字、动词、主语、实体。。。

ChatGPT让这种能力非常好用，普通人也可以用自然语言即聊天的方式来使用这种能力。

2. 推理能力，即从给定搜索结果信息中推断是否是事实。这是高级能力，也是判断智能的一个维度。

吴恩达视频有一节专门讲这个，给的例子是传统的情感分析，比如判断电商评论是正面，中性还是负面。
***

## 最早的设定角色Prompts
[Awesome ChatGPT Prompts](https://github.com/f/awesome-ChatGPT-prompts)

[ChatGPT 中文调教指南(翻译上面的)](https://github.com/PlexPt/awesome-chatgpt-prompts-zh)

