---
# 文章标题，会自动将文件名中的连字符替换为空格并首字母大写
title: '生成式 AI 与软件工程'

# 文章创建日期，会自动填充当前日期
date: 2026-11-19T18:10:07+08:00

# 是否为草稿，true表示不会发布，false表示会发布
draft: false

# 公式渲染开关：true 时本页才加载 KaTeX
math: true

# 文章标签，用于分类和搜索
tags: ["AI", "软件工程", "工作流"]

# 文章作者，可以设置单个或多个作者
author: ["Rainie Forever"]

# 文章描述，用于SEO和摘要
description: '生成式 AI '

# 文章权重，用于排序，数值越大越靠前
weight: 1

# 显示控制
showToc: true        # 是否显示目录
TocOpen: false        # 目录是否默认展开
hidemeta: false      # 是否隐藏元数据
comments: true       # 是否启用评论
ShowReadingTime: true
ShowWordCount: true
ShowPostNavLinks: true
UseHugoToc: true

# 文章最后修改时间
# lastmod: ""
---

## 篇一：那个要把我们杀死的东西，长什么样？


先展示一下怎么 quick fix 一个 issue。

> 少女 coding 中。。。

AI 无所能 or 无所不能？

其实，人类的智能，与人造的智能，在本质上并无不同。

我们先用 10 分钟速成一下 LLM。

### 从 next token predictor 开始

模型是一个概率机器，永远“续写”下一个token

$$f: X_{1...n} \to\Delta_{n+1}$$

> $X_{1...n} = [我] [昨天] [吃了] [水饺] [,] [所以] [今天] [吃]$  
> 
> $\Delta[包子] = 0.5 $ //合理  
> $\Delta[水饺] = 0.1 $ //有可能    
> $\Delta[恐龙] = 0.001 $ //不太可能   
> $\Delta[。] = 0.0001$ // 句子不完整   
> $\Delta[飞行] = 0.00001$ // ？？？   
> 
> => $X_{n+1} = [包子]$

这些概率怎么来的？拟合预训练数据集得到的。  
假设我的数据文本里，有很多个都是吃完水饺吃包子，那 next token 是 “包子”概率显然就很高。  

实际工程中不会一直贪心取最大值，为了避免死循环。

### Chatbot

加上特殊 token 做 barrier，让模型接受结构化的数据，马上变成一个问答机器，

```
history = [
    {"role":"user", "message": "你好"}, 
    {"role":"assistant", "message": "你好"}
] 
```

一个这样格式的对话历史，直接翻译成 token 序列，大概长这样：

> $X_{1...n} = [<user>] [你好] [</user>] [<assistant>] [你好] $  
> 
> $\Delta[！] = 0.5 $  
> $\Delta[呀] = 0.2 $  
> $\Delta[</assistant>] = 0.1 $.   

特殊 token 一般不允许用户手动输入，把 unicode 字符集与特殊 token 字符集分开可以很容易做到。

这个翻译很重要，这意味着模型从一个单纯的续写机器人，变成了一个接受结构化输入输出的 object。用户输入了什么内容，模型输出了什么内容，都可以直接 append 到一个 history 上。

输入给的LLM的，也就是 user 那一段，叫做提示词 prompt。

实现一个这样的 chatbot 是非常简单的，
```python
history = []
while True:
    prompt = input()
    history.append(prompt)
    response = model(history)
    history.append(response)
```

### Multimodal

这里的多模态，暂且不讨论怎么生图生视频，只讨论怎么识图。

单纯让 LLM 识别图片也不难，只要我们能有一种把图片 RGB 翻译成 token 序列的方式，就能让模型识图。怎么翻译暂且略过，一般是连续空间建模的 embedding 。

```
history = [
    {"role":"user", "message": "图上有什么？"}, 
    {"role":"context", "content": "image:云原神.jpg"}, 
    {"role":"assistant", "message": "诶？云朵？！"}
]  
```

> $X_{1...n} = ......[<image>] [\#aabbff] [\#0d485e] ..... [</image>] [<assistant>] [诶？] $  
> 
> $\Delta[云朵？！] = 0.5 $  
> $\Delta[</assistant>] = 0.1 $.  

其实现在最新的多模态 tokenize 也不是多么完美，图片细节处理的不是很好，不过已经可堪大用了。  
另外提一句，即使模型没有多模态编码，也可能涌现一定程度的多模态能力。大肥鱼v4p甚至会一个一个字地读图片的二进制编码理解图片。

看起来很完美，它似乎已经能解答人世间一切的问题了。

### Chatbox + CoT = Turning Machine

很不幸，

$$
f: X_{1...n} \to\Delta_{n+1},\qquad
f\in\mathrm{TC}^{0}
$$

TC0 是什么？

模型生成一个 token 消耗的算力是固定的，时空复杂度不超过 $O(n^{2})$，

加了先进优化后近似 $O(n)$，

这显然和智慧生物的智能差别太远，因为

>Q : 998224353 x 998244353的末位数字？   
>Q : 998224353 x 998244353的首位数字？ 

完成这两个任务所需的计算量天差地别，但是只要模型固定消耗同样的计算资源，就注定有些任务完不成。

我们需要给它赋予“无限长的纸带”：正式回答前，允许它随便写点什么，

> Q : 998224353 x 998244353的首位数字？  
> A : 啊让我先算算，...(此处省略 3.7k token 雷霆大思考)...，所以答案是 9。  


提出者给它起名叫 "chain-of-thought" [arXiv:2201.11903](https://arxiv.org/abs/2201.11903) 。

当时并没有提图灵完备的事情，是后人证明出来的 [arXiv:2410.03170](https://arxiv.org/abs/2410.03170) 。 

今天我们有更工程化的方式：

```
history = [
    {"role":"user", "message": "998224353 x 998244353的首位数字？"}, 
    {"role":"think", "message": (此处省略 3.7k token 雷霆大思考)},
    {"role":"assistant", "message": "答案是 9"}
]
```

当然，我们不太容易获得带思维链的训练数据（没有人类会把自己的雷霆大思考完整写下来给模型学习）。通常要靠一个已经预训一半的模型 RL 得到，这里暂且略过。

### Harness——操作外部环境

很简单，只要在上下文里多塞点什么，和 chatbox 本质上是一样的：

```
history = [
    {"role":"system", "message": "你有一些tool"},
    {"role":"tool_list", "content": ["这样", "那样", "删库跑路"] }, 

    {"role":"user", "message": "给我通关 GTA VI"},
    
    {"role":"think", "message": "什么鬼？我不会", 
        "tool_call": "删库跑路" },

    {"role":"tool_output", "result": "success"},
    
    {"role":"assistant", "message": "拜拜"}
]
```

这样，我们只需要写一个程序，抓到模型 append 了一个 `tool_call`，然后在自己的电脑上真正执行一遍，执行之后把结果再塞回上下文，那自然就让模型成功操作电脑了。

大概流程呢，也非常简单，

```python
history = SYSTEM_PROMPT
while True:
    prompt = input()
    history.append(prompt)
    while True:
        response, tool_call = model(history)
        history.append(response)
        if tool_call is None:
            break
        history.append(tool_call)
        result = execute(tool_call)
        hostoty.append(result)
```

这样对话历史就是三个角色了：用户、模型、harness。

你可能用过 /goal /plan 等一些列功能，但底层逻辑依然是这样的。

### 速成完毕

现在你已经学会了 LLM 的基本原理，现在请和 Claude 大小姐一起证明黎曼猜想吧～


## 篇二：奇技淫巧小方法

现在我们知道了，AI 能做什么，只取决于我们把什么东西正确地塞入了上下文。

### Model Context Protocol

agent 和人类使用电脑的方式是不一样的（显然）。

Codex 很早就上线了 Computer Use，  
确实是一个快速且有用的设计，但是我们通常不希望 LLM 和自己抢屏幕抢鼠标。

LLM 当然有更好的方式。

大家应该知道，浏览器的调试界面。  
按 F12 调试接口，你可以清晰看到 DOM tree，有命令行可以 JS 交互，可以手工改，可以实时渲染。  
如果你安装的是 Chrome 或者 Firefox 内核的浏览器，还支持打开一个端口，用这个调试端口与浏览器界面 IO，可以写一个单独的程序让它自动化地控制浏览器。  
浏览器是一个相当庞大的软件工程，它的复杂程度甚至比操作系统更高。如果没有清晰可见的调试窗口，那简直太痛苦了，如果你写过 Java/Qt 的图形界面一定知道我在说什么。


```js
// B站首页第一个视频标题
[...document.querySelectorAll('.bili-video-card')]
  .find(c => c.querySelector('a[href*="/video/"]'))
  ?.querySelector('.bili-video-card__info--tit')?.textContent.trim()
```
这不是专门为 AI 准备的，在前 AI 时代就存在。

MS Office 一样有这样的接口，可以访问文档上的 object，读、写、渲染。

WPS也有类似的接口，你可以现场实现一个极简的 JS 加载项来做到：只实现任意object的索引与读写，直接对接上本地的端口，什么都不需要翻译，直接发请求使用。

稍微展开讲一下微软的 COM 接口。  
微软当初1993 年提出 COM 的野心非常宏大：规定一整套对象二进制接口，让一个进程的对象能直接被其它进程创建、使用、销毁。跨语言、跨进程、跨机器。

```powershell
# Word 这个组件的标识符，微软给每个软件统一分配的
$clsid = [guid]'000209FF-0000-0000-C000-000000000046'
$t     = [type]::GetTypeFromCLSID($clsid, 'REMOTE-PC', $true) # （局域网）REMOTE-PC
$word  = [activator]::CreateInstance($t) # 新建一个（不可见的）Word 进程
$doc = $word.Documents.Open('C:\Docs\报告.docx') # 打开文件
$text = $doc.Paragraphs.Item(3).Range.Text # Word 的集合一律 1-based，所以是第 3 段
$char = $text[4] # 第 5 个字符 
"第3段第5字 = '$char'" # 结果打印到控制台
```

说实话，这套机制是成功的，否则我们几乎无法实现[在 Word 里插入一个 Excel 表格](https://www.zhihu.com/tardis/zm/art/264378544?source_id=1005)。



### Skill

其实也是注入上下文的一种方式，只不过你用自然语言总结了一份文档 or 抄了别人的文档。

假设有朋友分享了一个秘籍 `GTA-VI/SKILL.md`
```md
# GTA VI 通关攻略
1. 你先这样
2. 再那样
3. 然后再这样
```
然后你只需要在恰当的时机注入上下文里，就可以了，像这样：

```
history = [
    {"role":"system", "message": "你有一些tool和一些skill"},
    {"role":"tool_list", "content": ["这样", "那样", "删库跑路",        
        "load_skill" ] }, 

    {"role":"user", "message": "给我通关 GTA VI"},

    {"role":"think", "message": "好像有skill",
        "tool_call": "load_skill 通关GTA6" },

    {"role":"tool_output", "result": "# GTA VI 通关攻略\n1. 你先这样\n2. 再那样\n3. 然后再这样"},

    {"role":"think", "message": "load成功了，让我先这样",
        "tool_call": "这样" },

    {"role":"tool_output", "result": "success"},

    {"role":"think", "message": "哦哦成功了，然后再那样",
        "tool_call": "那样" },

    {"role":"tool_output", "result": "success"},

    {"role":"think", "message": "最后再这样",
        "tool_call": "这样" },

    {"role":"tool_output", "result": "通关了"},
    
    {"role":"assistant", "message": "好耶"}
]
```

当然实际工程里不会把所有 skill 都预先塞到上下文中，往往会披露一个列表，用一个 tool call 装入。

当然，skill 对于一个 harness 并不是必须的，但是如果你舍去了这个机制，就需要其它的方案让 LLM 找到预先准备的知识：

> // with skill    
> Q : 通关GTA6   
> A : 发现 skill 。。。。。。。。  
> // no skill   
> Q : GTA-VI/SKILL.md 里有 GTA6 的通关秘籍，你看了之后给我通关一下。  
> A : 好的，我先看，然后。。。。。。    


实现上，我们只需要在前面实现的 harness 程序上，在恰当的时候把 skill 的内容给 append 到这个 history 上，就完活了。

## 篇三：震惊瘫坐大核弹


### Control of Source Code

> 未来人类一定会放弃逐行 reivew 源代码

为什么？

你总是需要这样的代码：

```cpp
/**
* @prompt 请生成一个极致优化后的汉诺塔
*/
void hanoi(unsigned n) {
    const std::uint64_t total = (std::uint64_t{1} << n) - 1; 
    const unsigned dir1 = (n & 1u) ? 2u : 1u;
    for (std::uint64_t k = 1; k <= total; ++k) {
        const unsigned d    = unsigned(__builtin_ctzll(k)) + 1;
        const unsigned step = (d & 1u) ? dir1 : 3u - dir1;
        const unsigned from = unsigned((k >> d) % 3u) * step % 3u;
        emit(from, (from + step) % 3u);
    }
}
```

它是对的，但是一般开发者看不懂。  
这个时候只有 prompt 是可以 review 的。  
我们必须接受这种事情发生。

所以怎么办？目前还没有 golden practice，我的观点：

> 1. intent > code
>    - 无论是否放弃掌握代码，都要把原始意图留下来。
> 2. 约束和测试会越来越重要
>    - Unit / Regression / Fuzz / Confirmation / Difftest 
>    - Lint



### Version Control

Git 对 AI agent 为主体的开发模式并不友好，已经成为业界的共识。

> - commit 不再 reviewable
> - agent 多开怎么办？并发灾难。不建 worktree 马上炸。
> - User->Agent->User->Agent 改了多轮，何时commit？message怎么写？
> - 对比测试怎么办？n 个 branch 删掉 n-1 个？
> - CI 爆炸，`git bisect` 失灵

以及最重要的，
> - 原始 intent 丢失


一些目前面向agent的版本控制工具的尝试：

[Jujutsu(jj)](https://www.jj-vcs.dev/)
: 兼容 Git。抛弃 `git add` `stash`，让 `commit` 修改常态化 

Scion
: [Anthropic 26年10月份的post](https://www.anthropic.com/research/redesigning-source-control)，抛弃了 Git 自建的版本控制软件。基本不具备通用性



### Spec-driven Development

有这么一群人，他们认为

瀑布模型及其批判

因为代码是golden truth，doc是代码在一个方向上的投影
sdd到最后你一定不会验doc的，这里就有语义漂移
我现在搞大项目，做到后面就把doc删了，缩成随代码附赠的可数个可独立验证的自然语言断言
因为doc随时可以regenerate，这些断言才反映你本来的开发意图


之前流行过一个

### no not dont

通常我们不会给人下达明确的指令 不要X不要Y不要Z。。。。。

但是给模型下这样的裁剪指令是可行的，
不同的人具有非常强的diversity，多人协作讨论批判头脑风暴一下基本上就能取得一个比较好的最终结果。
但是模型没有，换一次对话，不换模型，可能还是那个结果。
目前最流行的纠正模型的方案是找一个其他的模型批判一下。
暂且不清楚以后这个问题能不能得到很好地解决。

所以给模型下大一些清晰的 不要做什么什么 不要做这个那个 的指令 是可以接受的。
可能人看起来很逆天，这个forbidden 列表越来越长很抽象。


### REST“风味”与HATEOAS

## 已知未来会改善的

### Overfitting

> next token predictor is turning complete

人和 AI 并没有本质上的不同

Agent 表现出的奇怪行为，过拟合的结果。

人类一样会过拟合。

人类在学校和社会上被规训了数十年，训练一个标准化执行机器。

但这是 领导/老师/社会默认 分配的工作，也要在这个错误的方向上执行下去。

## 篇四：逍遥法外一条龙


## 篇五：未来大饼尝尝鲜


## 结语

人类的智能，与人造的智能，在本质上并无不同。

> 「你是我最为骄傲的杰作……但我从未将你视作一个造物，一个机械。和其他人一样，你有一颗真正的『心』。
> 插句话——有理论认为人的大脑不过是一种极端精密的机械，思维则是其运算的产物。
> ——如果真是这样，那你的精密程度可比其他人优秀得多。
> 总之，『心』的结构太过复杂，它是理性逻辑与感性情绪互相碰撞的产物。」