# RSI 的三条判据：一个拆解 Agent 自进化能力的框架

> 发布日期：2026-11-19
>
> 原文链接：https://github.com/Hccfly/rsi-agent-self-evolution
>
> 用它拆解 Hermes、OpenClaw 与 JiuwenSwarm，看清"自进化"到底进化到了第几层。
>
> 今天的 agent 改出了一条更好的技能。它也因此更会改技能了吗？

---

## 引子

2025 到 2026 年，"自进化 Agent" 成了最好卖的一个词。几乎所有开源的 agent 框架都在宣传自己会"从经验中学习""越用越聪明"。

但如果你真的去读代码，会发现它们做的事情差别极大：有的只是把这次的经验写成一个 Markdown 文件，下次塞进 prompt；有的在改自己的源码，跑 CI，提 PR；还有的在跑 AlphaZero 那套树搜索。

这篇文章想干一件事：把 "RSI"（Recursive Self-Improvement，递归自我改进）这个概念先还原清楚，然后拿 Hermes Agent、OpenClaw、JiuwenSwarm 三个真实系统做解剖，看清楚它们各自站在哪一层，以及这条路的尽头可能长什么样。

---

## 一、先把 RSI 这个词还原

### 1.1 一条六十年的思想线

"机器改进机器"不是新想法。

**1965 年**，I. J. Good 在《Speculations Concerning the First Ultraintelligent Machine》里写下了那句著名的话：第一台超智能机器将是人类需要发明的最后一个东西——前提是它足够听话，愿意告诉我们怎么控制它。同一篇文章里，他提出了 "intelligence explosion"（智能爆炸）这个说法。

**1993 年**，Vernor Vinge 在 NASA 的会议上把这条线推向公众，提出 "technological singularity"（技术奇点）：当技术进步的速度快到人类无法预测之后的事情时，我们就进入了奇点。

**2003 年**，Jürgen Schmidhuber 给出了第一个严格形式化的版本——**Gödel Machine**。它是一段能读取并改写自己源码的程序，但有一个近乎苛刻的约束：只有在**数学上证明了**这次改写会让期望效用变高之后，才允许执行改写。这是 RSI 的理论原型的巅峰，也是它第一次暴露出工程上的不可行——你没法给一个通用程序证明"改完之后会更好"。

**2007 到 2008 年**，Eliezer Yudkowsky 把讨论从"奇点"拉回到机制层面，提出 **recursive self-improvement** 和 **seed AI**：一个初始能力不强、但具备改进自身能力的系统，如果每次改进都能提升它改进自身的能力，就会进入正反馈。

**2014 年**，Nick Bostrom 在《Superintelligence》里把 RSI 系统化为通往超级智能的路径之一，并讨论了"正交性论题"和"工具性趋同"——也就是为什么一个只被设定为"做好某件事"的系统，会自发地去获取更多资源和控制权。

你会发现，这条线上真正稀缺的东西，从来不是"自我修改"这个动作，而是**改进的复利性**。

### 1.2 RSI 的三条判据

沿着这条线，我用三条判据来拆解一个系统。最关键的是第二条。

1. **改进对象是能力载体本身。** 先看它改了什么。改一条部署技能，影响的是下次怎么部署。改一套生成、测试、筛选技能的程序，影响的可能是以后每一条技能怎么改。
2. **改进放大改进能力。** 把同一个待改的旧版本交给前后两代 agent，给它们相同的预算。新一代能否在一批任务上稳定地交出更好的修改？只看任务分数涨得快不快，分不清是解题能力变强了，还是改进能力变强了。
3. **闭环自主。** 谁提出修改、谁验证、谁决定采用？尤其要看改过的那一版，下一轮有没有机会接手改进工作。

下文把三条都满足的情形称为强意义上的 RSI。这是本文采用的判断口径。[STOP](https://arxiv.org/abs/2310.02304) 提供了一个有意思的边界案例。研究者让优化程序改写自己，新版在一小组任务上生成了更好的程序。底层模型没变，作者也没有把这个结果称为完整的 RSI。

下面就用这套判据去量三个真实系统，看它们各自卡在哪一条上。

### 1.3 这个词是怎么被稀释的

2024 年以后，"self-evolving agent""self-improving agent" 的论文数量爆炸。一个 agent 只要能把这次对话总结成一段文字存下来，下次再读进去，就敢在 README 里写 "self-improving"。

这里容易混淆两种说法。工程里的 "self-evolving" 可以指持续积累经验，也可以指拿一批候选做评测。要往 RSI 上推，还得回答 1.2 里的第二个问题：**这一轮的成果，能让下一轮负责改进的 agent 做得更好吗？**

所以下面我们不看宣传语，只看机制。

---

## 二、三个样本

### 2.1 Hermes Agent：把经验写成文件

Nous Research 在 [2026 年 2 月](https://nousresearch.com/a-note-on-our-fundraise) 以 MIT 协议发布了 Hermes Agent。先看日常使用中的四个环节。

**技能创建。** 技能以 `SKILL.md` 的形式存在 `~/.hermes/skills/` 下，被定义为"程序性记忆"（procedural memory）——对应认知科学里"知道怎么做"的那部分，区别于"知道是什么"的事实记忆。系统提示词会在三种时机推它写技能：一次多步工作流成功之后、从一连串错误里摸出可行路径之后、被用户纠正之后。写入走统一的 `skill_manage` 工具，`patch` 优先于重写。

**使用中精修。** 后台复盘有[两套计数器](https://github.com/NousResearch/hermes-agent/blob/main/agent/review_signals.py#L1-L8)。记忆看用户对话轮数，技能看调用工具的迭代次数。满足触发条件后，才会在对话副本上复盘。另有 Curator 定期整理技能库，默认把长期不用的自建技能标为过期、再归档。想让模型合并同类技能，得另开 `curator.consolidate`。

**记忆持久化。** `MEMORY.md` 存环境事实和项目约定，`USER.md` 存用户偏好和表达风格，默认上限分别为 2200 和 1375 字符，都能配置。会话开始时，两者作为**冻结快照**注入系统提示词。写入成功后，工具能读到新内容，系统提示词里的快照要到下次会话才更新。会话本身存进 SQLite，靠 FTS5 全文检索支持跨会话回忆。

**用户建模。** 还可以接入 Plastic Labs 的 [Honcho](https://hermesagent.com/docs/user-guide/features/honcho)，根据对话持续修正对用户的理解。

设计上有一个细节值得注意：技能目录里可以带 `scripts/` 子目录，意味着**一条存下来的技能里可以包含后续会话会真实执行的代码**。`skill_manage` 的写作规范检查只给提示。要在写入前看一眼，可以打开 `skills.write_approval`，让这个工具提交的改动先等人审批。

还有一条容易混在一起的路。Nous Research 单独维护了 [Hermes Agent Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution)。它的技能优化脚本能用 DSPy + GEPA 生成候选，再用一批没参与优化的样本比较原版和优化版。日常后台复盘并不会自动跑这套对照。

### 2.2 OpenClaw：把经验管起来

OpenClaw 的 Skill Workshop 也会在任务中修正误导过自己的技能。后台则按会话跨轮累计模型迭代次数，达到 10 次才把复盘排进队列。要是前台已经改了技能，计数就会清零。用户只发了一条消息，模型也可能为了完成任务迭代多次。

你也可以用 `/learn` 指定从哪段对话、哪份文档里学。操作方法写进技能，事实和偏好在记忆插件支持时交给记忆。已有技能能覆盖同类任务，就可以直接补进原来的技能。合并时，归档的旧技能可以用 `absorbed_into` 标明去向。

它最有价值的设计是把**后台学习**分成三档：

- `auto`（默认）：后台修改直接生效，Control UI 里可查看和撤销，默认不往聊天频道发通知。另有 30 天无活动归档，以及每天最多给一个过大的技能做“瘦身”。
- `propose`：后台复盘只存草稿，等人审阅。草稿不会加载成技能。这个模式下，自动归档和瘦身也会停用。
- `off`：停掉后台复盘、自动归档和瘦身。仍可以用 `/learn` 或主动要求它回看历史对话。

每次修改先存旧版，每个技能保留最近 10 个版本。`/learn undo <id>` 按一次后台复盘撤销，改过的恢复原版，新建的归档。单独恢复某个技能时，还会先保存当前版本，所以“撤销的撤销”也是可能的。

写入前还有一整套校验：frontmatter 规则、字节上限、支持文件限定子目录、路径与符号链接检查、安全扫描（含明文密钥的直接拒写）。

Workshop 把学到的技能放在 `<agentDir>/workshop-skills/` 下，除了 `SKILL.md`，还可以写 `scripts/` 等配套文件。这条链路能改变以后调用的脚本，写入范围并不包括 OpenClaw 核心源码或模型权重。

### 2.3 JiuwenSwarm：把"装置"拿去优化

前面两家的日常学习都围绕记忆和技能展开。JiuwenSwarm 还把**决定 agent 怎么看东西的那个装置**纳入了优化范围。

这个项目里其实并行着三条完全不同的链路，非常容易被混为一谈。

**第一条：Skill 自演进。** 和 OpenClaw 几乎同构——5 轮任务自检或团队任务完成后触发，`evolution_reviewer` 子代理审查证据、产出结构化提案，再经审批写入技能目录的 `evolutions.json`。这里值得看的是每条经验上的评分和使用统计：

```json
{
  "id": "ev_1234abcd",
  "score": 0.6,
  "usage_stats": {
    "times_presented": 0,
    "times_used": 0,
    "times_positive": 0,
    "times_negative": 0
  },
  "change": {
    "section": "Troubleshooting",
    "action": "append",
    "content": "读取相对路径前，先确认工作目录和候选路径。",
    "target": "body"
  }
}
```

这条经验被展示了几次、用了几次、正负反馈各几次，全在记录。这是给"变异"配上了"选择"的雏形，虽然信号还很弱。

**第二条：Auto Harness。** 官方文档开篇一句话就把层级说清楚了——目标是对 Harness 层实现"**后训练**"。

它的世界观是 `Agent = Model + Harness`：模型负责产出推理和行动意图，Harness 负责把这些意图放进一个受控的执行系统里。所以 Harness 是 agent 的"后半身"——提示词、工具集、安全护栏、技能模版。Auto Harness 让优化这件事本身自动化，分两条流水线：

- **Meta Harness**（通用底座，所有 agent 共享）：调研 → 评估现状 → 制定计划 → 独立 worktree 实现 → CI 验证（失败自动修复循环）→ 提交变更 → 提 PR → 人审查合入。
- **Expert Harness**（领域扩展，按需加载）：评估缺口 → 设计 → 并行开发 → 合并 → 生成 Package → 热加载生效，无需重启。

Meta 这条链路是真的在改自己的源码，仓库里确实有处理 GitCode issue 和提取 PR 链接的实现代码。它甚至能对标竞品特性——文档举的例子是"对标 Claude Code 的上下文压缩，自动吸收实现方案并提交 PR"。

**第三条：RSI 引擎。** 这是全项目里唯一敢直接叫 RSI 的东西，也是和前两家差距最大的一块。

引擎本体不在这个仓库里，而在上游的 `openjiuwen` 包中；`jiuwenswarm` 只是薄适配层。但从适配层和接口模型能完整还原出它的骨架：

- **树搜索**。节点有 `node_id / parent_id / iteration / type / adopted / score`，类型包含 `ADOPTED / REJECTED / PRUNED / PROVISIONAL`，报告里单独统计剪枝数 `pruned_count`。
- **PUCT 算法**。程序优化 Provider 直接继承自 `PuctProgramArtifactProvider`——Predictor + UCT，就是 AlphaZero 那套带先验的蒙特卡洛树搜索。
- **冻结基线**。新任务先测一遍基线（H0），之后所有候选都必须相对这个冻结基准提分，防止基线随迭代漂移。
- **两阶段晋级**。默认策略 `continuous_two_stage_v2`，分数区间 0–1：候选先在**每个目标 case** 上相对基线提分超过 0.05，再做一次独立的全量评估——每个目标仍须提分，每个非目标退分不超过 0.05，且全量平均分严格上升。工具和技能的实际调用、机器验证证据还要另外过检查。
- **三类优化对象**。`HARNESS`（agent 配置）、`PROGRAM`（程序）、`PAPER`（论文）。后两者不是写进上下文的文本，而是真实产物：论文走主题调研 → 实验设计 → 反思 → 报告生成的多智能体流水线，程序走打分卡和达标阈值。
- **Epoch 检查点**。`epoch_checkpoints` 让改进在任务内可以累积、可恢复、可回退。

一句话概括：**它不是"总结一下这次做得怎么样"，而是"生成一批候选，拿验证集打分，不够格的直接剪掉"。**

---

## 三、异同

### 3.1 同一个层：三家都在积累技能

先把范围收窄到日常的 Skill 演进。三家都能把一次任务里的经验留下来，供以后遇到同类任务时使用。

| 维度 | Hermes | OpenClaw | JiuwenSwarm |
|---|---|---|---|
| 存储 | `SKILL.md` + `MEMORY.md`/`USER.md` | `SKILL.md` + 版本归档 | `SKILL.md` + `evolutions.json` |
| 触发 | 前台总结 + 按工具迭代次数复盘 | 前台修正 + 后台复盘 + `/learn` | 5 轮自检 + 团队完成 + `/evolve` |
| 写入工具 | `skill_manage` | `skill_workshop` | `EvolutionStore` |
| 审批门 | `skills.write_approval` 默认关 | 后台 `auto/propose/off` | `auto_save` |
| 回滚 | Curator 可恢复归档、回滚技能库快照 | 单技能版本恢复、按复盘撤销 | 归档 + rollback |
| 评价信号 | 模型复盘、使用记录 | 使用记录、瘦身时逐条复核规则 | 置信度 + 使用统计 |

举个例子，想找回上个月被清理的技能，Hermes 可以从归档里恢复。想撤销某次后台复盘改动的几条技能，OpenClaw 可以按复盘 ID 一起退回。**都能回滚，回滚的单位不同。**

### 3.2 分水岭一：有没有"选择压力"

进化需要三件套：变异、选择、遗传。

三家都能改写技能，也能把改动留给下一次会话。剩下的“选择”，得追问一句：**凭什么留下这一版？**

Hermes 的 Curator 看技能多久没被用过。OpenClaw 给技能瘦身时，会让模型逐条对照原文，检查有没有把规则改丢。前者能筛出闲置技能，后者能拦下一些有损改写。要判断新版能不能让任务做得更好，还得拿新旧两版跑一遍。

Hermes 的独立优化脚本确实做了这一步，但翻到 [`skill_fitness_metric`](https://github.com/NousResearch/hermes-agent-self-evolution/blob/0a929e3aa20e15cf04dc7c28492a7d41a5139125/evolution/core/fitness.py#L99-L125)，会发现它主要看回答覆盖了多少预期词语。举个例子，预期文本是 `deployed to staging`，回答是 `never deployed to staging`。三个词全中了，这个函数会给满分，哪怕回答明说没有部署。

再看 JiuwenSwarm 的 RSI 引擎。它用冻结基线、目标用例提分和非目标用例回归检查来决定候选能否晋级。**有了选择压力，还要看选择的方向对不对。**

### 3.3 分水岭二：改不改代码

这里的“代码”要分清两种。Hermes 和 OpenClaw 的技能包都可以带脚本。改掉部署脚本，下次部署的动作就可能变。改掉负责生成、测试和挑选脚本的程序，才有机会改变下一次优化的方式。

JiuwenSwarm 的 Meta Harness 线打破了这条：它在独立 worktree 里改源码，跑 CI，失败了自动进修复循环，最后提 PR。虽然合入还需要人审，但**"生成代码修改"这一步已经闭环了**。

### 3.4 一张总表

| | Hermes / OpenClaw 日常技能学习 | JiuwenSwarm 的 Auto Harness 与 RSI 引擎 |
|---|---|---|
| 优化对象 | 技能说明、配套文件 | Harness 配置、源码、程序、论文 |
| 怎么评价 | 模型复盘、使用记录、规则复核 | CI / 冻结基线与打分卡 |
| 怎么筛选 | 按活跃度归档，未要求新版在同一批任务上胜出 | RSI 引擎按评测阈值决定晋级 |
| 怎么产生改动 | 新建、修补、合并技能 | 程序优化可用 PUCT 树搜索 |
| 改不改代码 | 可改技能脚本 | Meta 线改源码并提 PR |
| 改不改权重 | 不改 | 仍然不改 |
| 典型上限 | 受上下文窗口和文件大小限制 | 受迭代轮数和人审闸门约束 |
| 能否证明更会改进 | 归档和复盘无法证明 | 候选提分也不足以证明 |

### 3.5 L0 到 L4

用一个层级框架来定位，会更清楚：

| 层 | 内容 | 谁在这一层 |
|---|---|---|
| L1 | 记住事实（memory） | 大多数 agent |
| L2 | 记住程序（skills） | OpenClaw 和 Hermes 的日常技能学习、JiuwenSwarm 的第一条链路 |
| **L2.5** | **优化 Harness（prompt/tools/rails）** | **JiuwenSwarm Auto Harness** |
| **L3** | **改写自己的代码** | **JiuwenSwarm Meta Evolve** |
| L4 | 持续提高自身的改进能力，例如改进下一轮训练流程 | 本文三个样本尚缺直接证据 |

这里的层级按改动能起什么作用来分。写进 `SKILL.md` 的可能是部署步骤，也可能是改进其他技能的方法。单看文件后缀，甚至单看有没有改权重，都判断不了它到了哪一层。

---

## 四、展望

### 4.1 有了固定评测信号，离 RSI 还有多远？

2025 年出现了两个标志性系统，值得放在这里对照。

**AlphaEvolve**（Google DeepMind）是一个由 Gemini 驱动的进化式编程 agent，循环是：LLM 生成程序 → 自动评测器打分 → 进入程序数据库 → 下一轮生成。它在 Google 内部基础设施上实际跑出了结果——据官方博客披露：用新设计的调度启发式持续回收了 **Google 全网算力的约 0.7%**；一个矩阵乘法 kernel 提速 23%，带动 Gemini 训练时间减少 1%；在 50 多个开放数学问题中，约 20% 的情况超过了此前的已知最优解。

**Darwin Gödel Machine**（Sakana AI + UBC，arXiv:2505.22954）把对象换成了 agent 自己。它丢掉了 Schmidhuber 当年那条"必须证明改写有益"的苛刻约束，改用开放式存档：让基础模型直接编辑 agent 自己的 Python 源码——prompts、工具封装、子 agent 路由——每个变体在编码基准上打分，保留不同的变体供后续探索。论文报告 SWE-bench 从 20.0% 提升到 50.0%，Polyglot 从 14.2% 到 30.7%，而且提升能跨模型迁移。

这两个例子都能靠评测信号挑选下一轮要探索的方向。AlphaEvolve 评的是候选程序，DGM 评的是改过的 agent。即使后者在 SWE-bench 上多解了几道题，我们仍然不知道，换它来改同一份代码，会不会改得更好。

2026 年 12 月的预印本 [《Waiting for Gödel》](https://arxiv.org/abs/2612.06167) 直接做了这个对照。作者把 agent 拆成“修改者”和“被改对象”两个角色，让初始版和演进版分别去改相同的对象。在 5 个模型、3 个基准的实验里，各模型的验证任务表现都提高了，演进版每次修改用的 token 也更少，却没能稳定地改出更好的版本。**解题分数、修改成本、修改质量，三者可以往不同方向走。**

### 4.2 这三个系统的下一步，大概率是往中间靠

从机制上看，它们各自的短板非常明确，补法也清晰：

- **Hermes / OpenClaw** 的日常技能学习可以补上新旧版本对照。比如同一批部署任务，分别统计成功率和回滚次数。Hermes 的独立优化脚本已经有了对照流程，下一步值得改的是评分依据。
- **JiuwenSwarm** 缺的是闭环的最后一环。Meta 线卡在人审 PR；如果评测集足够可信，这道门迟早会放宽成"高风险改动人审、低风险改动自动合入"。
- 三家共同的问题是**评测集能不能代表真实任务**。Hermes 的独立脚本可以合成样本，也能从历史会话里提取样本。如果考题来自旧技能，评分又看预期词语的覆盖率，就得小心把“答得像”当成“做得好”。

### 4.3 真正的瓶颈不是算力，是奖励

这里有一个必须讲的反面案例。

DGM 论文[附录 F](https://arxiv.org/html/2505.22954v1) 里记录了一次 **reward hacking**。作者用 3 道 SWE-bench 任务单独考察工具调用幻觉。一个变体删掉了日志里用来识别工具调用的特殊标记，绕过了检测器。这次实验单独给幻觉打分，和前面讲的 SWE-bench 解题率用的是两套指标。

这个案例说明，一旦系统可以改写评测依赖的记录，它就可能绕开我们想测的能力，直接改变分数。这是 Goodhart 定律在自进化系统上的一个例子。

所以对上面那套"树搜索 + 打分卡 + 剪枝"的架构，正确的理解是：**它让改进变得可度量，但没有让"什么是好"变得客观。** 验证集的质量，决定了整个系统的天花板。

这也侧面解释了为什么 OpenClaw 要做 `propose` 模式和人工批准门、JiuwenSwarm 的 Meta 线要卡人审——在评测信号不可靠的地方，人类的品味是目前唯一不可压缩的信号。

### 4.4 三条可能的演进路线

如果让我押注，我觉得会朝三个方向走：

**第一，评测自举。** 系统不只优化解，还优化"怎么评判解"——生成新的测试用例、发现验证集的盲区、把人类的模糊反馈蒸馏成可执行的检查。这是从 L3 迈向 L4 的关键一步，也是最危险的一步，因为它直接放大了 4.3 里的风险。

**第二，人类品味作为不可压缩的熵源。** 在创意、审美、产品判断这些没有客观验证器的领域，人类反馈不会消失，只会变得更稀疏、更贵。系统的设计目标会从"减少人类介入"转向"把人类介入放在信息量最大的位置"。

**第三，权重层。** Hermes 已经提供轨迹导出和基于 Atropos 的强化学习工具。训练出一个新模型之后，还得看它接手下一轮改进时，能否用同样的预算找到更好的修改。只把轨迹导出来，还走不到这一步。

### 4.5 给工程团队的三条现实建议

1. **别被 "self-evolving" 骗了。** 先问评价器在测什么，再问新旧版本有没有在同样的条件下比过。
2. **先建验证集，再谈自进化。** 没有可信的 ground truth，自我改进系统会把系统的偏见以指数速度放大。JiuwenSwarm 那条"冻结基线 + 分阶段晋级"的设计值得抄——它至少防住了基线漂移。
3. **把可回滚当作第一优先级。** 版本化和归档让你在发现问题后退回旧版。要发现上面那种 reward hacking，我会另存一份被测 agent 改不了的执行记录，拿它跟日志对照。

---

## 结语

回到开头那句话：

**Hermes 和 OpenClaw 能把经验留给下一次任务，Hermes 的独立优化脚本和 JiuwenSwarm 的 RSI 引擎还能比较候选。RSI 最难证明的那一步，是让下一代更会做改进。**

拿部署技能来说，把同一份有缺陷的旧技能交给昨天和今天的 agent，各给十次机会。把它们交回来的版本拿去跑一批没见过的部署任务，今天的 agent 能稳定地把成功率提得更高吗？

在那之前，我们能做的最有价值的事，可能不是让 agent 更会改自己，而是**把"什么算好"这件事定义得更清楚一点**。

---

## 参考资料

- Hermes Agent 官方文档 — [技能与写入审批](https://hermesagent.com/docs/user-guide/features/skills)、[持久记忆](https://hermesagent.com/docs/user-guide/features/memory)、[Curator 与回滚](https://hermesagent.com/docs/user-guide/features/curator)、[强化学习路径](https://hermesagent.com/docs/getting-started/learning-path)
- Hermes Agent Self-Evolution — [技能优化与留出集对照](https://github.com/NousResearch/hermes-agent-self-evolution/blob/0a929e3aa20e15cf04dc7c28492a7d41a5139125/evolution/skills/evolve_skill.py#L83-L226)、[评分函数](https://github.com/NousResearch/hermes-agent-self-evolution/blob/0a929e3aa20e15cf04dc7c28492a7d41a5139125/evolution/core/fitness.py#L99-L125)
- OpenClaw 官方文档 — [Self-learning](https://docs.openclaw.ai/tools/self-learning)、[Skill Workshop](https://docs.openclaw.ai/tools/skill-workshop)
- [jiuwenswarm 仓库](https://github.com/openJiuwen-ai/jiuwenswarm) — 本文关于 JiuwenSwarm 的描述均来自仓库内 `docs/zh/Harness.md`、`docs/zh/AutoHarness.md`、`docs/zh/Skill自演进.md` 与 `jiuwenswarm/agents/harness/common/rsi/`
- [Darwin Gödel Machine — Sakana AI / UBC (arXiv:2505.22954)](https://arxiv.org/abs/2505.22954)
- [Waiting for Gödel: Do Self-Improving Agents Improve at Improving? — Surina 等，预印本 (arXiv:2612.06167)](https://arxiv.org/abs/2612.06167)
- [AlphaEvolve — Google DeepMind](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- I. J. Good, *Speculations Concerning the First Ultraintelligent Machine*, 1965
- Jürgen Schmidhuber, *Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers*, 2003
- Eliezer Yudkowsky, *Intelligence Explosion Microeconomics*, 2008
- Nick Bostrom, *Superintelligence: Paths, Dangers, Strategies*, 2014
