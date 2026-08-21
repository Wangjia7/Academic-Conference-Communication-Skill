# Academic Conference Communication — Checklists & Rubrics

---

# A. Talk Architecture Checklist

- [ ] 我能用一句话说出这场报告的 bottom line。
- [ ] 我能用一个问题定义整场 talk。
- [ ] 前 90 秒内已经出现问题或核心冲突。
- [ ] 前 2 分钟内听众知道我要带他们去哪里。
- [ ] 全场只有 2–4 个主要 scientific claims。
- [ ] 每个主要 claim 都有一个可指认的证据。
- [ ] 至少有一个 “why trust it?” 时刻。
- [ ] 至少有一个 caveat / failure mode。
- [ ] 最后回到开场的问题或锚点。
- [ ] Future work 不是无优先级的 wishlist。

---

# B. Anchor Checklist

- [ ] 有 1 个 master question。
- [ ] 有 1 个可记忆的 number / quantitative contrast。
- [ ] 有 1 张 visual 会重复出现。
- [ ] A/B 对比的颜色和位置保持一致。
- [ ] 至少一个 phrase anchor 被重复 2–3 次。
- [ ] 每个 section 有清楚的 recovery point。
- [ ] Final slide resolve 了开场 anchor。
- [ ] 锚点没有变成 marketing slogan。
- [ ] 至少有一个 scope/constraint anchor：观众知道什么**没有**被建模、什么保持固定。
- [ ] 如果使用 “agnostic / independent / model-free”，明确剩余依赖。

---

# C. Slide-by-Slide Audit

对每页问：

- [ ] 这一页的唯一认知任务是什么？
- [ ] 标题是结论/问题，而不是模糊 topic 吗？
- [ ] 观众只看标题能知道本页为什么存在吗？
- [ ] 视觉 evidence 是否支持标题？
- [ ] 图的关键区域是否被直接标注？
- [ ] 字体在会议厅后排可读吗？
- [ ] 有没有可以删掉 30% 的文字？
- [ ] 有没有重复 narration 的文字？
- [ ] 有没有超过 2–3 个互相竞争的视觉中心？
- [ ] 这页是否真的值得存在？
- [ ] 如果是新 pipeline，观众能看出 **what stays / what changes** 吗？
- [ ] 如果是 comparison slide，最后是否有一句 decision / bottom line，而不只是 feature checklist？
- [ ] 如果标题很挑衅，证据是否在本页或下一页立刻可检验？

---

# D. Figure Checklist

- [ ] x/y 轴含义可读。
- [ ] 单位清楚。
- [ ] legend 不需要放大镜。
- [ ] 用口头或视觉告诉观众看哪里。
- [ ] 关键线/区域有直接标注。
- [ ] 不依赖红/绿颜色区分。
- [ ] 复杂 multi-panel 只保留报告需要的 panel。
- [ ] caption 没有整段复制。
- [ ] 结论不是让观众自己猜。

---

# E. Equation Checklist

- [ ] 这条公式的角色明确：definition / mechanism / likelihood / scaling / approximation。
- [ ] 我会先告诉听众“看什么”。
- [ ] 不会逐项朗读无关 term。
- [ ] 关键 term 有 highlight。
- [ ] 字号足够大。
- [ ] 如果公式删掉，科学逻辑会损失；否则考虑删。

---

# F. Speaker Notes Checklist

- [ ] 一句只承担一个主要动作。
- [ ] Subject + verb 尽量靠前。
- [ ] 多层从句已经拆开。
- [ ] 关键句可以一口气稳定说完。
- [ ] 技术名词保留，但语法简化。
- [ ] Signposting 只出现在真正转场的位置。
- [ ] 每页有一个重点词/短语。
- [ ] 关键结果前有 pause。
- [ ] 没有连续使用 moreover / furthermore / hence。
- [ ] 没有为了“高级”而用难发音、低频词替代简单词。
- [ ] 没有逐字照读 slide。
- [ ] 至少有 1–3 个短 rhetorical beats 用来 reset 逻辑，而不是全程复杂句。
- [ ] “That was not a preference / Here is the catch / We are not quite there yet” 之类短句只在真正转折时使用。

---

# G. Delivery Rehearsal Checklist

第一次 rehearsal：
- [ ] 只检查逻辑，不计时。

第二次：
- [ ] 计时。
- [ ] 记录哪一页超时。

第三次：
- [ ] 不看完整稿，只看 slides/anchor。
- [ ] 检查 transition。

第四次：
- [ ] 模拟真正 room pace。
- [ ] 图出现后给观众 1–2 秒看。

第五次（如重要报告）：
- [ ] 打断自己，随机跳一页，练 recovery。
- [ ] 模拟一个技术故障。
- [ ] 模拟 Q&A 后重新找到 backup slide。

---

# H. Scientific Language Calibration

- [ ] `find` / `rule out` 的强度有证据支持。
- [ ] `evidence for` 与 `consistent with` 没有混淆。
- [ ] Preliminary result 使用 hint/suggestive/tentative。
- [ ] Interpretation 明确标为 interpretation/hypothesis。
- [ ] 没有 obviously / trivial。
- [ ] 没有把不能排除说成“支持”。
- [ ] 没有把 forecast 说成 measurement。
- [ ] 没有把 simulation demonstration 说成 observational detection。

---

# I. Robustness / Pressure-Test Checklist

按相关性选择：

- [ ] resolution
- [ ] volume
- [ ] random seed / cosmic variance
- [ ] selection
- [ ] smoothing scale
- [ ] binning
- [ ] prior
- [ ] covariance
- [ ] nuisance model
- [ ] alternative simulation
- [ ] halo/group finder
- [ ] calibration
- [ ] observational mask
- [ ] photo-z/spec-z uncertainty
- [ ] OOD / simulation-to-data mismatch
- [ ] null/randomized test

最后必须回答：

> What survives the test?

并再问：

- [ ] 我是在 **model the nuisance**，还是可以 **design around the nuisance**？
- [ ] 有无 observable / cross-correlation 可以直接测到 nuisance 相关物理量，从而减少 marginalization 依赖？
- [ ] finder / catalogue 是否被错误地当成 deterministic preprocessing？结构不确定性是否应向后传播？

而不只是展示一排 tests。

---

# I.5 Credibility Beat Checklist

- [ ] 我有没有明确说出“旧工具在哪里坏”？
- [ ] 有没有一句清楚的现实约束，而不是把所有方法选择包装成优势？
- [ ] 有没有说明当前工作 “not quite there yet” 的具体边界？
- [ ] 新方法介绍时，是否有 `KEPT / SWAPPED IN` 或等价 change map？
- [ ] Final bottom line 同时包含：结果、定量意义、dominant caveat、next step。
- [ ] “independent of X” 是否真的只删除了 X，而不是暗示 assumption-free？

---

# J. Q&A Preparation

准备 backup slides，标题按问题写：

- [ ] Does this depend on resolution?
- [ ] What if you change the selection?
- [ ] How does this compare with [key paper]?
- [ ] What is the prior?
- [ ] Where does the covariance come from?
- [ ] What is the computational cost?
- [ ] What is the dominant systematic?
- [ ] What breaks first?
- [ ] Is this observable?
- [ ] Can this be applied to real data?

对每个高风险问题准备：

```text
one-sentence answer
evidence
limitation
next test
```

---

# K. CALM Q&A Checklist

回答时：

- [ ] Clarify：确认问题。
- [ ] Answer：第一句回答。
- [ ] Limit：说明边界。
- [ ] Move：回到更大的科学问题。
- [ ] 30–60 秒内能结束第一轮回答。
- [ ] 不知道时明确说不知道。
- [ ] 不自动说 “Great question”。

---

# L. Poster 3-Distance Checklist

## 3 m
- [ ] 一眼看见一个科学 claim。
- [ ] 标题可以在远处读。
- [ ] 有一个 hero figure / central message。
- [ ] 作者名可找，但不抢科学结论。

## 1 m
- [ ] 2–4 个支持结果。
- [ ] 方法流程可在 20–30 秒看懂。
- [ ] caveat / implication 明确。
- [ ] 不需要从左上角逐列读全文。

## close
- [ ] 细节、公式、references 可查。
- [ ] QR 有清楚 label。
- [ ] paper/code 链接是 continuation，不是唯一入口。

---

# M. Poster Pitch Checklist

- [ ] 有 10 秒版本。
- [ ] 有 60 秒版本。
- [ ] 有 5 分钟版本。
- [ ] 可以从最关键图开始，而不是必须从 Introduction 开始。
- [ ] 会问访客：“Do you want the short version or the full story?”
- [ ] 能根据对方方向切换重点。

---

# N. Networking — Before

- [ ] 选 3 个高优先级人。
- [ ] 选 5 个 peer。
- [ ] 每个优先级人至少看一篇近期工作。
- [ ] 每人准备一个真正的问题。
- [ ] 准备 20 秒 self-intro。
- [ ] 准备一个可以发出去的 paper/project link。
- [ ] 知道自己的 poster/session 时间。

---

# O. Networking — During

- [ ] 不只说 “Great talk.”
- [ ] 用具体 slide / result 开场。
- [ ] 不给 senior scientist 强塞 3 分钟 pitch。
- [ ] 对方讲话时间 ≥ 自己讲话时间。
- [ ] 注意 conversation body geometry。
- [ ] 有自然 exit line。
- [ ] 记录需要 follow-up 的具体事项。

---

# P. Networking — After

- [ ] 1–3 天内 follow up 高价值对话。
- [ ] 提到会议和具体话题。
- [ ] 发送承诺的 paper/code。
- [ ] 有明确 next step 时再提出 meeting/collaboration。
- [ ] 不写泛泛的长感谢信。

---

# Q. 100 分 Talk Rubric

## 1. Scientific argument — 25
- 0–5：没有清楚问题/结论。
- 6–12：逻辑基本完整但像论文目录。
- 13–19：问题—证据—结论清楚。
- 20–25：论证有清楚优先级，主动处理 alternative/failure mode。

## 2. Audience cognition & anchors — 20
- 0–5：全靠听众自己组织。
- 6–10：有 roadmap，但缺少记忆点。
- 11–15：有 question/number/visual anchor。
- 16–20：anchor 有 introduce→revisit→resolve 的节奏。

## 3. Slide evidence & visual hierarchy — 20
- 0–5：文字/小图堆积。
- 6–10：可读但 topic-title 为主。
- 11–15：大多数页有 assertion/evidence。
- 16–20：视觉指向明确、图与口头解释分工清楚。

## 4. Spoken English & transitions — 20
- 0–5：像朗读论文。
- 6–10：语法正确但句子偏长。
- 11–15：实时可解析，signposting 自然。
- 16–20：语言简洁、节奏稳定、转场有科学逻辑。

## 5. Credibility / Q&A readiness — 15
- 0–4：只展示最好结果。
- 5–8：有 limitations。
- 9–12：有 robustness / failure mode。
- 13–15：最强反对意见已被主动纳入论证；scope/constraint 清楚；新方法的 what-stays/what-changes 明确；backup/Q&A 准备充分。

### 解释
- 85–100：强 conference / seminar 水平。
- 70–84：内容好，表达结构还有明显增益空间。
- 55–69：可用，但听众负担偏大。
- <55：建议重构，而不是继续逐页美化。

---

# R. 30 秒最终检查

上台前只问：

1. 我第一句话是什么？
2. Bottom line 是什么？
3. 三个 anchor 是什么？
4. 哪一页最容易超时？
5. 最后一句是什么？
6. 我有没有一句话说清楚“这个结论仍然依赖什么”？

不要在上台前继续改细节。
