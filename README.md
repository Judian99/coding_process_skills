<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 写给真正工程师的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

我每天都在用的 Agent Skills，用来做真实工程，而不是 vibe coding。

开发真实应用很难。GSD、BMAD、Spec-Kit 这类方案试图通过接管整个流程来帮忙。但这样做也夺走了你的控制权，而且流程本身出 bug 时很难修。

这些 Skill 被刻意做得小巧、易改造、可组合。它们适用于任何模型，建立在数十年的工程经验之上。尽情折腾，改成你自己的，用得开心。

如果你想跟进这些 Skill 的变更，以及我新创建的 Skill，可以加入我的邮件通讯，和大约 6 万名其他开发者一起：

[订阅邮件通讯](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成配置）

插件会自我更新；[skills.sh](https://skills.sh/mattpocock/skills) 则把可编辑文件复制到你的项目中，由你手动更新。每个 Agent 只选一种方式，因为两种都装会让每个 Skill 出现两份。

### 1. 获取 Skill

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后只需执行一次，把下面的配置加入 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中运行 **Chat: Install Plugin From Source**，输入 `https://github.com/mattpocock/skills`。它会每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>任何其他 Agent，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor、opencode、devin、windsurf、amp、pi；省略 -a 可交互选择
```

安装器询问要装哪些 Skill 时，请包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`，再重新运行 `add` 以获取新增 Skill。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的 Agent 中，每个仓库运行一次。它会：

- 询问你想使用哪个 issue tracker（GitHub、GitLab、本地文件，或你描述的其他方案）
- 询问你在 triage ticket 时会打哪些标签（`/triage` 会使用这些标签）
- 询问把我们要创建的文档保存在哪里

### 3. 搞定，可以开工了。

## 这些 Skill 为什么存在

我创建这些 Skill，是为了修复我在 Claude Code、Codex 和其他编码 Agent 上反复看到的常见失败模式。

### #1：Agent 没有按我的意思做

> “没有人确切知道自己想要什么”
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**。软件开发中最常见的失败模式是「对不齐」。你以为开发者知道你想要什么，等看到他们做出来的东西，才发现对方完全没有理解你。

到了 AI 时代，这一点没有变。你和 Agent 之间存在沟通鸿沟。解法是**拷问式访谈**：让 Agent 就你要做的东西提出细致的问题。

**解法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但附赠更多好东西（见下文）

这是我最受欢迎的两个 Skill。它们帮你在动手前与 Agent 对齐，并深入思考你正在做的改动。每次想改动时都用它们。

### #2：Agent 实在太啰嗦

> 有了统一语言，开发者之间的对话和代码的表达都源自同一个领域模型。
>
> Eric Evans，[《领域驱动设计》](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：项目开始时，开发者和软件的使用者（领域专家）通常说着不同的语言。

我和 Agent 之间也有同样的张力。Agent 通常被直接丢进一个项目，被要求边做边猜行话。结果就是一句话能说清的事，它要用 20 句话。

**解法**是建立一套共享语言。它是一份文档，帮助 Agent 解读项目中使用的行话。

<details>
<summary>
示例
</summary>

下面是来自我的 `course-video-manager` 仓库的一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定 commit 里它还叫 `CONTEXT.md`，是 Skill 改名约定之前的事）。哪一个更容易读？

- **改前**：“课程某个章节里的一节课被「实体化」（也就是在文件系统中获得一个位置）时会出问题”
- **改后**：“物化级联出问题了”

这种简洁会在一次又一次会话中持续带来回报。

</details>

这套做法已经内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一次拷问式访谈，但同时帮你和 AI 建立共享语言，并把难以解释的决策记录进 ADR。

很难形容这有多强大。它可能是这个仓库里最酷的技术。试一次就知道了。

> [!TIP]
> 共享语言除了减少啰嗦，还有很多其他好处：
>
> - **变量、函数和文件命名一致**，都使用共享语言
> - 因此，**代码库对 Agent 来说更容易导航**
> - Agent **用于思考的 token 也更少**，因为它能使用更简洁的语言

### #3：代码跑不起来

> “始终采取小而审慎的步骤。反馈的速度就是你的速度上限。永远不要承担过大的任务。”
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：假设你和 Agent 已经对齐了要做什么，但 Agent 做出来的东西**仍然**是垃圾，怎么办？

这时候该检查你的反馈环了。如果 Agent 无法得知它产出的代码实际运行得怎样，它就是在盲飞。

**解法**：你需要常规的那一组反馈环：静态类型、浏览器访问和自动化测试。

对自动化测试来说，红-绿-重构循环至关重要。也就是 Agent 先写一个失败的测试，再修改代码让它通过。这能给 Agent 提供稳定一致的反馈，最终产出好得多的代码。

我做了 **[`/tdd`](./skills/engineering/tdd/SKILL.md)** Skill，可以插进任何项目。它鼓励红-绿-重构，并在什么是好测试、什么是坏测试上给 Agent 大量指导。

针对调试，我还做了 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** Skill，把最佳调试实践包装成一个有纪律的循环，逐阶段设门槛。

### #4：我们造出了一团泥

> “**每天**都要投资于系统的设计。”
>
> Kent Beck，[《解析极限编程：拥抱变化》](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> “最好的模块是深的。它们让大量功能通过一个简单的接口被访问。”
>
> John Ousterhout，[《软件设计哲学》](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：用 Agent 构建的大多数应用都复杂且难以改动。因为 Agent 能大幅加速编码，它们也加速了软件熵增。代码库以前所未有的速度变得复杂。

**解法**是一种激进的新思路：在 AI 驱动的开发中，认真关心代码的设计。

这套思路内置在这些 Skill 的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在创建 spec 之前，会追问你要碰哪些模块

而最关键的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会勘察代码库中「加深模块」的机会，把候选方案交给你。我建议每隔几天就在代码库上跑一次。它是一次勘察，不是救援：在真正老旧的代码库上，它会找到真实可行的候选；但它不会替你解开这团泥。

### 小结

软件工程的基本功比以往任何时候都更重要。这些 Skill 是我把这些基本功压缩成可重复实践的尽力之作，希望能帮你交付职业生涯中最好的应用。用得开心。

## 参考名录

这些 Skill 按一个维度划分：谁能调用它们。**用户触发**型 Skill 只有在你输入命令时才能到达（例如 `/grill-me`），职责是编排流程。**模型触发**型 Skill 可以由你调用，也可以在任务匹配时由 Agent 自动拿起，承载的是可复用的纪律。用户触发型 Skill 可以调用模型触发型 Skill，但绝不能调用另一个用户触发型 Skill。

### 工程

我每天写代码都会用的 Skill。

**用户触发**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：不知道该用哪个 Skill 或哪条流程时问它。这是本仓库用户触发型 Skill 的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：带文档的拷问式访谈，一边盘问需求，一边搭建项目的领域模型，打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issue 沿着 triage 角色的状态机向前推进。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找加深模块的机会，以可视化 HTML 报告呈现，再对你选中的那一个进行拷问。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程类 Skill 配置本仓库（issue tracker、triage 标签、领域文档布局）。每个仓库在使用其他工程 Skill 之前先运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话转成 spec 并发布到 issue tracker。不再访谈，只综合你已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任何计划、spec 或对话拆成一组「曳光弹」式 ticket，每个都声明自己的阻塞边；可以写成本地文件里的文本，也可以变成真实 tracker 上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：实现 spec 或一组 ticket 描述的工作，在预先约定的接缝处驱动 `/tdd`，提交前用 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一条集成分支上实现整份 spec。把 ticket 当作任务图，在就绪前沿并行运行实现者子代理以获得最大并发，最后用 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：规划一大块超出单次 Agent 会话容量的工作，做成 issue tracker 上共享的决策 ticket 地图，逐个解决，直到通往目的地的路清晰为止。
- **[retro](./skills/engineering/retro/SKILL.md)**：会话结束后，按严重程度从高到低，提出对编码 Agent 环境（导航、自动化检查、编码规范、steering 文件、工具链）的改进建议。

**模型触发**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一次性原型来回答设计问题：状态/逻辑问题用单个可分享的 HTML 文件；UI 问题用多个差异巨大的方案，在同一路由上切换。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对硬 bug 和性能回退的纪律化诊断环：先搭一个会因该 bug 变红的反馈环 → 最小化 → 提出假设 → 加观测 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：针对一个问题调研高可信的一手资料，把结论写成仓库里带引用的 Markdown 文件，作为后台代理运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：红-绿-重构循环的测试驱动开发。一次一个垂直切片地构建功能或修复 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：用术语表挑战每个词，用边界场景压测，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享纪律与词汇：把大量行为藏在一个小接口后面，放在干净的接缝上，并可通过该接口测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：从固定基点开始审查 diff，分两个轴：**规范**（是否遵循仓库编码规范，外加 Fowler 坏味道基线？）和 **Spec**（是否忠实实现了来源 issue/spec？）。两个并行子代理分别执行，互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：PR 正文应有的形状：用最小的可视化摘要把改动讲清楚，给出改动前后可用的证据，并给出合并风险判断（单向门还是双向门，以及影响半径）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成交互式 bash 向导，带人完成只有本人才能执行的步骤：开通基础设施、配置凭据或 CI secret、走一遍陌生的第三方后台、执行一次性迁移或切换。

### 生产力

通用工作流工具，不专属于代码。

**用户触发**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受不留情面的访谈，直到设计树的每个分支都有结论。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成交接文档，好让另一个 Agent 继续工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：跨多次会话教用户一个新技能或概念，把当前目录当作有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把一个你独自答不了的决定，变成一份 Markdown 问卷，交给唯一能回答的人；可以异步填写，也可以在会上一起填。它拷问的是「发送」这件事（给谁、你需要拿回什么），而不是问题主题本身。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：一旦有消息没听懂，就立刻触发它。Agent 会用你缺失的上下文、平实易懂的语言和 `GLOSSARY.md` 里的词汇重新讲一遍。

**模型触发**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就一个计划、决定或想法接受不留情面的访谈，直到设计树的每个分支都有结论。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：写给 Agent 读的文档：skills、AGENTS.md/CLAUDE.md，以及任何通过指针被 Agent 找到的文档。
