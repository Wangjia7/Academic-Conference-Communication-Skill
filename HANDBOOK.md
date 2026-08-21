# 给非英文母语科研者的《欧美学术会议 PPT / 英语表达 / Poster / Networking 细节观察手册》

> 适用对象：需要在英语主导的国际学术会议、seminar、colloquium、poster session、fireslide/lightning talk 中交流的科研人员。  
> 重点领域：物理、天文、宇宙学、AI4Science、统计推断与数据密集型科学。  
> 核心目标：不是“说得像母语者”，而是**让听众在实时条件下更容易理解、记住、相信并继续和你讨论**。

---

# 0. 先改一个观念：Conference talk 不是“口头版论文”

论文可以让读者：
- 回看前文；
- 停下来读公式；
- 放大图；
- 查参考文献；
- 花 10 分钟理解一个段落。

报告现场不行。

因此一场好的 talk 的设计对象不是“内容完整性”，而是**听众的注意力与记忆路径**。

一场 10–15 分钟的报告结束后，大部分听众通常只能稳定留下少量信息。你真正应该优化的是：

1. 他们知道你在解决什么问题；
2. 他们知道你发现了什么；
3. 他们记得一张图或一个数字；
4. 他们知道为什么结果值得相信；
5. 他们知道一个 caveat / failure mode；
6. 他们知道为什么值得会后找你聊天。

这也是近年英语科研报告越来越明显的变化：

> **从 “Background → Methods → Results → Conclusion”  
> 转向 “Question → Punchline → Evidence → Pressure test → Implication”。**

这并不是说 IMRaD 逻辑消失，而是报告越来越强调**argument**，而不是章节目录。

---

# 1. 一场报告先写“Message Map”，不要先做 PPT

在打开 PowerPoint 之前，先写：

```text
Question:
Why now:
Bottom line:
Evidence 1:
Evidence 2:
Why trust it:
Main caveat / failure mode:
Why it matters:
Next step:
```

如果其中任何一项写不出一句话，你的 talk 还没有准备好。

## 1.1 Bottom line 的作用

`bottom line` 并不等于中文里的“总结”。

它更像：

> 如果你只能从我这里带走一句话，就记住这个。

例如：

> **The bottom line is that the topology contains neutrino information that is complementary to the power spectrum.**

接下来才是：

> **The rest of the talk is about where that information comes from, and whether it survives realistic systematics.**

这是一种非常有用的结构：**提前给目的地，但不提前结束故事。**

---

# 2. 英语会议报告最常用的 5 种叙事框架

## 2.1 Question → Answer

最适合 8–15 分钟 contributed talk。

```text
问题是什么？
→ 为什么现在的方法不够？
→ 我们做了什么？
→ 最关键的结果是什么？
→ 这个结果经得住什么检验？
→ 所以答案是什么？
```

常用标题：

- Can we use filaments as precision cosmological probes?
- Where does the extra information come from?
- Do we really need to model baryons for this survey?

这类标题的优点是：听众知道自己正在等待什么答案。

---

## 2.2 Tension → Resolution

适合：
- cosmological tensions；
- 两种观测不一致；
- systematics；
- model discrepancy。

```text
理论/标准结果本来应该是 X
→ 实际看到 Y
→ 可能有 A/B/C 三种解释
→ 我们设计一个区分它们的 test
→ 最终还剩下什么？
```

常用转折：

> “At face value, this looks like a tension.”

然后：

> “But before interpreting it physically, we need to ask whether…”

这种结构非常符合 precision cosmology 的语感，因为它避免直接 oversell。

---

## 2.3 Method → Dark side → Robust method

非常适合 AI / SBI / emulator / field-level inference。

```text
方法很强
→ 但它可能在偷偷学错东西
→ 我们找 failure mode
→ stress-test / pressure-test
→ 得到真正可信的工作区域
```

这类 talk 里，`the catch`, `the dark side`, `what could go wrong?`, `where it breaks` 都很自然。

重要的是：这些不是装饰性俏皮话，而是**建立可信度的叙事动作**。

---

## 2.4 Compression / Information Journey

适合：
- 大型巡天；
- field-level；
- summary statistics；
- ML compression。

典型结构：

> 100 million galaxies  
> ↓  
> standard compression loses X  
> ↓  
> our method preserves Y  
> ↓  
> final posterior

这种 talk 很适合设置一个**大数字锚点**。

例如会议照片中：

> **100 million galaxies → 7 numbers**

它比 “Hierarchical hybrid statistics” 更容易成为听众记忆中的主线。

---

## 2.5 Discovery Story

适合新现象：

```text
我们原本预计 X
→ 却看到 Y
→ 检查了最简单的 systematics
→ Y 仍然存在
→ 可能的物理机制是 Z
```

高价值表达：

> “What surprised us is…”

> “We did not expect this.”

> “The obvious explanation would be X. But that does not seem to be enough.”

---

# 3. 开场：不要浪费前 90 秒

非母语者最容易在开场过度使用模板：

> Good morning everyone. My name is… Today I am very honored to have the opportunity to present our recent work entitled…

语法完全正确，但信息密度低。

更自然的会议开场：

> “Good morning. I’m X from Y. I want to start with a very simple question: can the cosmic web tell us something that the power spectrum cannot?”

或者：

> “We have an interesting problem. Our simulations contain more information than our standard summary statistics can capture.”

或者更直接：

> “The bottom line of this talk is that voids retain most of the neutrino information. The question is why.”

## 3.1 推荐 4 步开场

```text
Hook
→ Question
→ Bottom line
→ Roadmap / unresolved part
```

例：

> “Massive neutrinos suppress structure growth, but that effect is highly degenerate with the amplitude of clustering.  
> So we asked a different question: does the *shape* of the cosmic web respond differently?  
> The bottom line is yes.  
> I’ll show you where that information appears, and then I’ll pressure-test whether it survives more realistic assumptions.”

---

# 4. 锚点设计：让观众掉线以后能回来

这是整套 skill 最重要的部分之一。

**Anchor = 听众在复杂报告中的认知路标。**

尤其对于非母语演讲者，锚点还能减少“必须靠非常流利的英语维持注意力”的压力。

---

## 4.1 Question anchor

重复一个问题：

> “Where does the information come from?”

前面提出。  
中间回答一部分。  
结尾最终回答。

它比每个 section 新造一套标题更容易跟随。

---

## 4.2 Number anchor

找一个真正有意义的数字。

例如：

> 100 million galaxies → 7 numbers

> 3σ bias if baryons are ignored

> 0.13 eV → 0.05 eV

注意：不是“数字越大越好”，而是数字需要具有**解释能力**。

---

## 4.3 Visual anchor

选一张整个报告不断回到的图：

- cosmic web；
- pipeline；
- halo + filament schematic；
- posterior triangle；
- 一张参数响应图。

第一次：定义。  
第二次：加结果。  
第三次：加 caveat / interpretation。

这样做比连续展示十张彼此陌生的图更容易记忆。

---

## 4.4 Contrast anchor

保持一套稳定的二元对比：

- ideal / realistic；
- signal / systematic；
- Gaussian / non-Gaussian；
- DM-only / hydro；
- in-distribution / OOD。

颜色、左右位置、命名最好一直一致。

---

## 4.5 Phrase anchor

选择一句反复出现的短语：

> “information beyond two-point statistics”

> “where the model breaks”

> “field-level, but interpretable”

> “from detection to diagnosis”

不要为了押韵制造科学上过强的 slogan。

---

## 4.6 Historical anchor

会议照片中有直接展示经典论文页面的做法。

它非常适合：

> “This idea is not new.”

然后展示 1980s / 1990s 的原始 paper。

再说：

> “What changed is that the data are finally good enough.”

这形成一种非常自然的历史跨度。

---

## 4.7 Future anchor

最后不是列 8 个 Future Work bullet，而是回到开场图，画出：

```text
today
→ realistic observables
→ systematics
→ survey application
```

会议中也出现了明显的手绘 roadmap / notebook style。它给 future work 一种“研究正在生长”的感觉，而不是 corporate project plan。

---

## 4.8 Constraint / scope anchor：一个经常被忽略的“可信度锚点”

补充照片中有两类很值得非母语者学习的表达：

- Diffsky 直接说当前目标 **“not quite there yet”**；
- Minas Karamanis 用 **“That was not a preference.”** 解释为什么过去只能做 gradient-free inference。

它们都不是自我贬低，而是在告诉观众：

> **哪些选择来自物理/软件约束，哪些是方法偏好，当前模型又覆盖到哪里。**

这类 anchor 可以是：

> “This observable does not require a galaxy–halo model.”

> “The constraint is sound-horizon agnostic, but it is not late-time-model free.”

> “We are not quite there yet: the current forward model does not include selection effects.”

一个好的 scope anchor 会在结论页再次出现，防止听众把局部结论扩张成更强 claim。

---

# 5. Assertion–Evidence：最值得系统学习的 slide 规则

Harvard T.H. Chan 和 Penn State 的科学传播资源都强调一个共同方向：

> **标题告诉观众结论，主体给证据。**

不是：

### Baryonic effects

而是：

### Ignoring baryons shifts the Euclid-like posterior by ~3σ

不是：

### Results

而是：

### Voids retain most of the neutrino sensitivity

不是：

### Method

而是：

### We compress the field sequentially without double-counting information

这就是 **assertion headline**。

---

# 6. 每一页 PPT 只做一个认知任务

一页可以负责：

- 提问；
- 定义；
- 解释机制；
- 对比；
- 给结果；
- 给 robustness；
- 给 caveat；
- 连接两段；
- 总结。

不要让一页同时承担四个任务。

## 快速判断

问自己：

> 如果观众走神 5 秒，只看标题，他能知道这一页的结论吗？

如果不能，标题通常需要改。

---

# 7. Question title：近年非常好用的标题方式

在会议照片里，可以看到这种形式：

> **Do we need to model baryons for Euclid DR1?**

这种标题有两个优点：

1. 自动产生注意力；
2. 允许下一页继续回答问题。

适合：

- “Where does the information come from?”
- “How robust is this to the halo finder?”
- “What actually drives the signal?”
- “Can this survive photo-z errors?”
- “What breaks first?”

但不要每页都问问题。否则会变成连续 interrogative gimmick。

推荐：一段研究逻辑 1–2 个 question title。

---

# 8. “The dark side / The catch / What could go wrong?” 为什么有效

研究报告常见的问题是：

> 前 90% 时间都在告诉别人方法多厉害，最后 10 秒说一句 “There are some limitations.”

这会降低可信度。

更成熟的结构是主动设置：

### The catch

### Where the method breaks

### The dark side of using LLMs

### What could go wrong?

### Failure modes

然后明确告诉听众：

1. 最大风险是什么；
2. 你怎么发现的；
3. 目前解决到哪里；
4. 什么还没有解决。

这在 ML、SBI、emulator、precision cosmology 中尤其重要。

---

# 9. Pressure-test、Stress-test、Sanity check：不要混着用

## Sanity check

最低级、快速的合理性检查。

> “As a sanity check, the signal disappears after randomizing the filament orientations.”

不是完整 robustness study。

---

## Consistency check

两种本应一致的测量是否一致。

> “We performed consistency checks across redshift bins.”

---

## Null test

一个在特定 null hypothesis 下应当为零/无效的检验。

这是技术含义最明确的一类。

---

## Robustness test

系统改变分析选择。

> smoothing scale  
> selection  
> prior  
> resolution  
> covariance

---

## Stress-test

故意把条件推向困难区域。

> “We stress-test the model under increasingly severe photo-z errors.”

正式报告、论文都很自然。

---

## Pressure-test

语感更像：

> 主动找弱点、给方法施压。

近年来在 AI evaluation / engineering-flavored research talk 中更常见。

例：

> “We pressure-test the inference against simulation misspecification.”

对论文正文来说，如果没有学科惯例，`robustness test` / `stress-test` 往往更稳妥。

---

## Smell test

很口语：

> “It passes most of the smell tests.”

意思是：

> 看起来没有明显荒谬，但这不等于真的正确。

适合 seminar/talk 中偶尔用。  
不要把它当统计学 test 名称。

---

# 10. PPT 视觉语言：两批会议照片里最值得学的 12 个模式

## 10.1 Hero visual

整页一张强图 + 少量文字。

适合：
- title；
- section transition；
- big picture；
- conclusion。

好的科学 hero visual 不是 stock image，而是和研究本身强相关的：
- simulation；
- sky map；
- cosmic web；
- microscope image；
- detector；
- physical schematic。

---

## 10.2 大数字

例如：

> **100 million galaxies → 7 numbers**

一张大数字页可以成为整场报告最容易记住的 slide。

---

## 10.3 直接把结论写到图旁边

不要希望观众自己“从曲线里读出你的观点”。

在图上直接放：

- “3σ shift”
- “breakdown”
- “same trend”
- “signal appears here”
- 箭头/圈

---

## 10.4 Meme / personal image 作为概念比喻

会议中出现用同一张人物/场景图片解释不同 field-level inference 思路。

这类 slide 的价值是：

> **memory anchor**

不是为了纯搞笑。

规则：
- 一场 talk 0–2 张；
- meme 必须服务于概念；
- 不要需要观众了解某个网络梗才能理解科学。

---

## 10.5 Hand-drawn research map

手绘：
- 箭头；
- idea branches；
- circles；
- keywords。

适合 future work、big picture、research ecosystem。

它的“非正式感”反而可以传递：
> 这是一个活的研究问题。

---

## 10.6 Classic paper screenshot

比在角落写 `Smith et al. 1983` 更有叙事效果。

用法：

> “The basic idea goes back to…”

然后真正显示当年的 paper / figure。

---

## 10.7 Take-home message + QR

最后一页：

左边：
- 2–4 个结论；

右边：
- paper / code / website QR。

Q&A 时仍然显示科学内容。

---

## 10.8 Benchmark / Challenge aesthetic

AI/ML 与 cosmology 交叉以后，越来越多：

- data challenge；
- benchmark；
- blind challenge；
- leaderboard；
- held-out data；
- OOD test。

视觉上经常用：
- task blocks；
- score bars；
- flow diagrams；
- dataset cards。

它表达的是一种研究文化变化：

> 不只问“我的方法行不行”，而是问“在统一条件下谁最可靠”。

---

## 10.9 `The Bottom Line` 不是 Conclusion 的换皮

补充照片 `IMG_4152` 给了一个很好的真实案例：一页同时放了

- 当前物理模型；
- 新的 cross-correlation / probe；
- 当前与未来 survey；
- 底部再用一句完整结论收束到 feedback、non-thermal pressure 与 mass bias。

所以强的 bottom-line slide 不是：

> “We obtained tighter constraints.”

而更接近：

```text
What we can measure
→ what degeneracy it breaks
→ expected precision / regime
→ what physical uncertainty is left
```

**Bottom line 是 decision layer。** 它帮助观众判断“所以这件事在科学上改变了什么”。

---

## 10.10 `STATE OF PLAY → THE CONSTRAINT → WHAT'S NEXT`

Minas Karamanis 的 `IMG_4192–4194` 展示了一个非常成熟的三段式方法报告结构：

1. **STATE OF PLAY — Where the standard tools break**
2. **THE CONSTRAINT — All of this is gradient-free**
3. **WHAT'S NEXT — Persistent Sampling, with gradients**

它比“Background → Method → Results”更强，因为每一段都回答一个决策问题：

- 旧工具为什么不够？
- 现实限制是什么？
- 新方法究竟改了哪一块？

尤其适合 inference / software / method-development talk。

---

## 10.11 `KEPT / SWAPPED IN`：告诉观众什么没有变

介绍新 pipeline 时，最费脑力的不是新模块本身，而是观众不知道：

> “所以你把整个方法都换了吗？”

补充照片中的做法是直接分：

- **KEPT**：outer architecture / target / validation logic；
- **SWAPPED IN**：new kernel / sampler / representation。

这个结构非常适合：

- MCMC → HMC / SMC；
- deterministic finder → probabilistic finder；
- empirical stack → flow model；
- summary likelihood → field-level likelihood。

它本质上是一个**change map**。

---

## 10.12 强问题标题可以很挑衅，但必须立刻可证伪

`IMG_4183` 的标题是：

> **Deterministic void finding is wrong**

这比 `Probabilistic Void Finding` 强很多，但它之所以成立，是因为后面立刻给出：

- 对 galaxy-position perturbation 的不稳定性；
- 随机映射的替代方案；
- cosmological-information comparison。

因此可以用强标题：

> “The standard pipeline breaks here.”

> “This compression loses information.”

但必须尽快回答：

> **By what test? In what regime? Compared with what baseline?**

否则只是 clickbait。

---

# 11. “好看”不等于“高级”：Senior-style 的真实特征

所谓“像 senior scientist 的 slide”，通常不是指设计特别复杂。

反而常见：

- 一页只放一个决定性图；
- 标题一句话直接说结论；
- 没有解释所有基础知识；
- 很少装饰；
- 对最关键 caveat 非常直接；
- 用图和口头解释分工；
- 不害怕留白；
- 不害怕一页只有一句话。

学生式 slide 常见问题：

- 把 paper caption 搬上去；
- 6 个 panel 全放；
- 字号 14；
- title = Results；
- 对每个细节都担心“不写上去别人会不知道”；
- 过度使用 logo、渐变、图标；
- 结论页重复前面所有 bullets。

---

# 12. 非母语者：不要追求复杂句，追求“实时可解析”

你真正的敌人不是 accent。

而是：

> **长从句 + 低频连接词 + 信息一次塞太多。**

---

## 12.1 写作句 → 演讲句

写作：

> Given the highly non-linear dependence of the statistic on both cosmological and baryonic parameters, the interpretation of the resulting posterior remains non-trivial.

报告：

> “The statistic depends on both cosmology and baryonic physics.  
> And the response is highly non-linear.  
> So interpreting the posterior is not straightforward.”

后者不是“不学术”。  
它更适合实时听。

---

## 12.2 让 Subject + Verb 尽早出现

不要：

> “In the regime characterized by…”

尽量：

> “The model starts to fail when…”

---

## 12.3 讲话可以重复同一个名词

写论文会怕重复。

讲报告不要。

> “The voids respond to neutrino mass.  
> The voids also respond to sigma8.  
> But the two responses have different shapes.”

比不断替换成 `these underdense regions`, `such structures`, `the environments` 更容易听。

---

# 13. Signposting：真正有用的是“逻辑路标”

英语学习教材常教：

> Firstly… Secondly… Furthermore… Finally…

能用，但不够好。

学术会议中更有价值的 signpost 是：

### 告诉观众注意什么
> “There are two things to notice.”

> “Focus on the blue curve.”

### 告诉观众记住什么
> “Keep this number in mind.”

> “I’ll come back to this.”

### 告诉观众为什么转场
> “So far I’ve shown that the signal exists. The next question is whether it survives systematics.”

### 告诉观众现在遇到困难
> “Now comes the difficult part.”

> “This looks encouraging. But there is a catch.”

### 告诉观众抽象层级发生变化
> “Let me step back for a moment.”

> “Now let’s look under the hood.”

---

# 13.5 `model the nuisance` vs `design around the nuisance`

补充照片里一个很明显的科学表达趋势是：报告人不只说“we marginalize over X”，还会主动强调：

> “without modeling galaxies”

> “sound-horizon agnostic”

> “independently of dark energy?”

这类说法非常有力量，但要精确使用。

### `model the nuisance`

> “We marginalize over a flexible baryonic model.”

### `design around the nuisance`

> “This cross-correlation sidesteps the galaxy–halo connection.”

> “We construct a sound-horizon-agnostic route to H0.”

后者常常更容易形成一个清晰 scientific story，但**不要把 `agnostic` 等价成 `assumption-free`**。最好马上补一句剩余依赖：

> “It removes the dependence on X, but still relies on Y and Z.”

---

# 14. `Bottom line`、`Take-home`、`Punchline` 的语感区别

## Take-home message
最安全、最标准。

> “The take-home message is…”

适合任何 academic talk。

## Bottom line
更直接，略带 business / American presentation 风格。

> “The bottom line is…”

非常适合结果总结。

## Punchline
更口语、更有故事感。

> “Here is the punchline.”

适合 seminar、invited talk；论文里一般不这么写。

---

# 15. `At face value`：precision science 里非常有用

> “Taken at face value, the result favors evolving dark energy.”

它隐含：

> 如果暂时不讨论 systematics 和 modeling assumptions，只看当前结果。

这是非常好用的 epistemic hedge。

类似：

- suggestive, but not conclusive
- intriguing
- tentative
- consistent with
- we cannot rule out
- remains to be seen

---

# 16. 讲稿怎么润色：先做“口语化”，再做“英语化”

很多非母语者润色时先追求 native-like vocabulary。

顺序应该反过来：

## Step 1：一句只做一件事
先拆逻辑。

## Step 2：删掉不能说出口的语法
特别是多层 which/whereas/given that。

## Step 3：加入 signpost
不是所有句子都加。

## Step 4：设计 pause
关键结果之前停一下。

## Step 5：设计 emphasis
每页 1 个重点词。

---

# 17. 一个实用的 Speaker Notes 标注系统

在稿子中加入：

```text
[PAUSE]
[SLOW]
[EMPHASIS: robust]
[POINT: blue curve]
[LOOK UP]
[NEXT]
```

例如：

> “So this is the first key result. [PAUSE]  
> The topology is not simply measuring sigma8 again.  
> [POINT: right panel]  
> The response changes shape when we vary neutrino mass.”

这种标记比逐字背动作自然。

---

# 18. Breath units：对非母语者非常有效

不要把一个 40-word sentence 当成一个呼吸单位。

练习时划 `/`：

> “The important point is this: /  
> the response changes sign /  
> close to the halo boundary. /  
> That tells us /  
> the inner and outer structures are tracing different physics.”

这同时改善：
- 速度；
- 重音；
- 清晰度；
- 紧张时的稳定性。

### Short rhetorical beat：非母语者反而很好用

不要认为所有句子都必须“完整、优雅、像论文”。会议照片中一个非常强的例子是：

> “That was not a preference.”

下一句才解释真正的 technical constraint。

类似的安全用法：

> “Here is the catch.”

> “This is where the standard tools break.”

> “We are not quite there yet.”

> “The key point is not the precision. It is the independence.”

这种短句的作用是**给听众和演讲者同时 reset**。对非母语者尤其有用，因为它让关键逻辑不依赖一个 35-word complex sentence。

限制：一场 talk 用 2–5 次足够。每页都这么说会显得刻意。

---

# 19. 图怎么讲：绝对不要只说 “As you can see”

错误：

> “As you can see, this is the result.”

听众不知道看哪里。

更好：

> “Focus on the right panel.”

> “The x-axis is halo mass, and the y-axis is the response amplitude.”

> “The important feature is the zero crossing.”

> “Above this scale, the two models separate.”

图的口头解释通常应包含：

```text
定位
→ 看哪里
→ 看什么趋势
→ 为什么重要
```

---

# 20. 公式怎么讲

不要把公式逐项念完。

先给**观看任务**：

> “You do not need every term here.”

> “I only want you to notice the sign.”

> “The key quantity is the ratio on the left.”

然后再显示。

对于复杂 likelihood：

> “Conceptually, this equation does one thing: it compares the observed point process with the intensity predicted by the model.”

观众理解了 role，再决定要不要理解细节。

---

# 21. Q&A：不是英语考试，是科学判断展示

Q&A 最重要的不是“句子漂亮”。

而是：

1. 你有没有听懂问题；
2. 你能不能先回答；
3. 你是否知道证据边界；
4. 你有没有把问题放回科学框架。

---

# 22. CALM 回答框架

## Clarify

> “If I understand correctly, you’re asking whether this depends on the smoothing scale?”

## Answer

第一句直接回答：

> “Yes, quantitatively it does.”

## Limit

> “But we have only tested two scales so far.”

## Move

> “So I would not interpret the current difference as a calibrated systematic uncertainty yet.”

---

# 23. 听不懂问题怎么说才自然

不要硬猜。

> “Could you repeat the last part?”

> “Could you rephrase that?”

> “Do you mean the observational selection, or the simulation selection?”

> “If I understand correctly, the question is whether…”

要求重述比答非所问专业。

---

# 24. 不知道答案怎么回答

非常自然：

> “We haven’t tested that yet.”

然后增加：

> “My guess would be X, but I would want to check it explicitly.”

或者：

> “I don’t know the answer, but there is a fairly clean way to test it.”

这比 improvising 一个假答案更成熟。

---

# 25. 不要每个问题都说 “That’s a great question”

用得太多会像模板。

可替换：

- “Yes — that is exactly the main systematic.”
- “There are two parts to that.”
- “That is an important distinction.”
- “We actually worried about the same thing.”
- “We have not checked that.”
- “I think the answer depends on the regime.”

---

# 26. Poster：不是大号论文，是“人际交互界面”

APA 近年的 poster guidance 明确推荐 Better Poster 思路，但并不意味着所有 poster 都必须变成中间一个大框。

更重要的是三层结构：

## 3 米
路过能读到：
- 研究问题；
- 大结论；
- 强视觉。

## 1 米
能理解：
- 方法；
- 2–4 个证据；
- caveat。

## 近距离
可以检查：
- equation；
- details；
- references；
- QR。

---

# 27. Poster 的三个 pitch

## 10 秒
> “We use persistent homology to ask whether the cosmic web adds neutrino information beyond the power spectrum.”

## 60 秒
Problem → Method → Main result → Why it matters.

## 5 分钟
再加入：
- strongest plot；
- robustness；
- caveat；
- future.

不要对每个人强制从 Introduction 开始讲五分钟。

---

# 28. Poster 上 QR code 的正确角色

QR 最好链接：

1. paper / arXiv；
2. project page；
3. GitHub；
4. 一页式个人主页。

不要需要观众扫 QR 才能知道你的结论。

**QR 是 continuation，不是 information architecture。**

---

# 29. Networking：不是“推销自己”

Nature Careers 2026 的建议很值得采用：

> 把 networking 从“我要让别人认识我”改成“我要对别人真正感兴趣”。

会议中最有效的 networking 往往从一个具体学术问题开始。

---

# 30. 会前：先准备 3+5 模型

找：

- 3 个很想认识的人；
- 5 个同阶段/邻近方向的人。

对前三个：

- 看最近一篇 paper；
- 找一个与你工作真正相交的点；
- 准备一个问题。

这样你不会走过去只说：

> “I really like your work.”

---

# 31. 20 秒自我介绍

不要：

> “My name is X. I am a third-year PhD student at Y under the supervision of…”

更自然：

> “I work on cosmic-web statistics. Right now I’m trying to understand whether filament and topology information can improve neutrino constraints. The part I’m struggling with is how to connect the simulation-level signal to realistic observables.”

这句话会自动给对方三个可接的话题。

---

# 32. 和 speaker 会后交流

最好从具体 slide 开始：

> “Can I ask you about the slide where the model started to fail under OOD data?”

> “I liked the way you separated the baryonic and cosmological responses. Have you tried doing that at field level?”

而不是：

> “Great talk!”

`Great talk` 可以作为第一句，但后面需要马上进入内容。

---

# 33. 加入已有 conversation

观察身体站位。

更容易进入：
- 两个人；
- 三个人但留有开放角度；
- 有人独自站着。

不容易进入：
- 紧密小圈；
- 明显私人聊天；
- speaker 正在被五个人排队问技术问题。

自然开场：

> “Hi — mind if I join you?”

或者借内容：

> “I heard you were talking about the DESI result — I’ve been thinking about the same issue.”

---

# 34. 怎么结束对话

不用一直聊到尴尬。

> “I’ll let you get back to the session — thanks, this was useful.”

> “I’m going to grab coffee, but I’d like to follow up on that.”

> “I promised myself I’d catch a few other people, but thanks — I’ll send you the paper.”

这种 exit line 在英语会议文化里完全正常。

---

# 35. Follow-up：短、具体、有上下文

不要写长感谢信。

结构：

```text
where we met
→ specific topic
→ useful link / promised material
→ optional next step
```

例如：

> “Good to meet you after the LSS session in A Coruña. I enjoyed our discussion about filament definitions, especially your point about redshift stability. Here is the paper I mentioned. If useful, I’d be happy to compare the two definitions on a common mock.”

---

# 36. 英语科研圈常见“微型表达”词典

## 结果
- the bottom line
- the punchline
- take-home message
- the key point
- what surprised us
- the interesting part

## 风险
- the catch
- the dark side
- failure mode
- breakdown regime
- edge case
- model misspecification
- distribution shift

## 测试
- sanity check
- consistency check
- null test
- robustness test
- stress-test
- pressure-test
- smell test（非常口语）

## 机制
- what drives the signal
- under the hood
- by construction
- where the information comes from
- what is actually being learned

## 基准
- baseline
- vanilla model
- toy model
- proof of concept
- off-the-shelf method
- workhorse

## 谨慎
- at face value
- suggestive but not conclusive
- intriguing
- tentative
- consistent with
- remains to be seen
- I would not over-interpret this

---

# 37. 哪些词少用

特别是非母语者，以下词容易显得 claim 过强：

- obviously
- clearly
- trivial
- prove
- breakthrough
- game-changing

替换：

> “The simplest interpretation is…”

> “This is consistent with…”

> “We find strong evidence for…”

> “The calculation itself is straightforward, but…”

---

# 38. 1 分钟 Fireslide 结构

只有一个目标：

> 让观众知道为什么该去找你。

建议：

```text
0–10 s: problem
10–25 s: what you do
25–45 s: one visual / one result
45–60 s: why talk to me + poster/paper
```

一页就够。

不要缩小字体塞完整 abstract。

---

# 39. 10–12 分钟 contributed talk 模板

一个可靠的默认：

1. Hook / Question — 0:45
2. Why now / problem — 1:00
3. Method concept — 1:30
4. Result 1 — 1:30
5. Result 2 — 1:30
6. Mechanism / interpretation — 1:30
7. Pressure test / caveat — 1:30
8. Implication — 1:00
9. Take-home — 0:45

剩余时间用于自然停顿。

不是强制 9 页；这是认知任务。

---

# 40. 30 分钟 seminar 模板

Seminar 可以有更明显的“章节”。

建议 3 个 act：

## Act I — Why this problem matters
不是文献综述，而是建立问题。

## Act II — What we learned
2–3 个结果，每个结果都形成：
> claim → evidence → interpretation

## Act III — What we still do not understand
failure modes、future、open questions。

长 talk 更需要 recurring anchors，否则听众 15 分钟以后无法恢复上下文。

---

# 41. 最后一页应该是什么

推荐：

### Take-home message

- result 1
- result 2
- robustness/caveat
- next step

+ paper / GitHub QR

不推荐只有：

> Thank you!

因为 Q&A 时屏幕最有价值的空间被浪费了。

---

# 42. “漂亮 PPT”最值得复制的不是配色，而是信息层级

你看见一张好看的 slide，先不要问：

> 什么字体？什么颜色？

先问：

1. 第一眼看哪里？
2. 第二眼看哪里？
3. 标题告诉我什么？
4. 视觉证据是哪一块？
5. 我 5 秒后能复述什么？

真正高级的设计，通常首先是**优先级清楚**。

---

# 43. 自我检查：你是否在“念 PPT”

如果 slide 上已经写了你要说的整句话，你就很容易开始念。

PPT 应放：
- evidence；
- structure；
- anchor。

你的嘴负责：
- causality；
- interpretation；
- transition；
- uncertainty。

**Slide 和 speech 不应该是同一个 channel 的重复。**

---

# 44. 非母语者一个很重要的优势

非母语者常担心：
> 我的英语没有 native speaker 那么自然。

但好的科学报告真正需要的是：

- 简短句；
- 稳定 pacing；
- 清楚 signposting；
- 正确 emphasis；
- 不过度 claim。

这些都可以系统训练，而且有时比一个语速很快、结构松散的母语者更容易听懂。

目标不是“消除口音”。

目标是：

> **让口音不再承担组织信息的任务。**

信息组织由 slide、anchor、pause 和重复共同完成。

---

# 45. 资料来源与进一步阅读

以下是本手册中通用原则的主要外部参考。会议案例详见 `CONFERENCE_CASEBOOK.md`。 `CONFERENCE_CASEBOOK.md` 已同时纳入原始 `Archive.zip` 与补充 `Archive 2.zip`，新增 bottom-line synthesis、probabilistic void finding、state-of-play/failure table、kept-vs-swapped change map 等案例。

## Slide design

- Harvard T.H. Chan School of Public Health — Strategies for Clear, Engaging Slides  
  https://hsph.harvard.edu/research/health-communication/resources/strategies-for-clear-engaging-slides/

- Harvard T.H. Chan — Slide Checklist  
  https://hsph.harvard.edu/research/health-communication/resources/slide-checklist/

- Penn State — Assertion–Evidence Approach  
  https://www.writing.engr.psu.edu/speaking.html

- Penn State — Memory Maps  
  https://writing.engr.psu.edu/memorymaps.html

## Poster

- APA 2026 — Poster Instructions / Better Poster mod  
  https://convention.apa.org/presenters/posters

- APA 2026 — Accessible Presentations  
  https://convention.apa.org/presenters/accessibility

## Academic English / Signposting

- University of Edinburgh — Presentation Skills Checklists  
  https://edwebcontent.ed.ac.uk/sites/default/files/atoms/files/presentation_skills_checklists_independent_study_version.pdf

- Hong Kong Polytechnic University — Delivering an Effective Academic Presentation  
  https://elc.polyu.edu.hk/rpg/sp_effective.htm

- University of Tokyo ERIC — Academic Presentation  
  https://global-eng.t.u-tokyo.ac.jp/en/program/eric/presentations.html

## Networking

- Nature Careers (2026) — A step-by-step guide for scientists who hate conference networking  
  https://www.nature.com/articles/d41586-026-00525-9

- Nature Methods (2025) — Conference networking: posters, talks, conversations  
  https://www.nature.com/articles/s41592-024-02566-2

---

# 46. 最终原则

如果只保留 10 条：

1. 不要把论文翻译成 PPT。
2. 开场尽快给 question 和 bottom line。
3. 每页一个认知任务。
4. 能用 assertion title 就不用 “Results”。
5. 一张复杂图必须告诉观众“看哪里”。
6. 设计 3–7 个重复出现的 anchor。
7. 主动展示 strongest failure mode。
8. 非母语者优先简化句法，不要简化科学。
9. Poster 是 conversation interface。
10. Networking 的核心不是 self-promotion，而是形成下一次具体对话。
