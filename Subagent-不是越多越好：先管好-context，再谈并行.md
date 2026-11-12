# Subagent 不是越多越好：先管好 context，再谈并行

> 原文：More Subagents Isn't Better — Manage Context First, Then Paralle(lize)
> 作者：RonnyHe（@Ronny_MiniMax，MiniMax Code 研发负责人，DeerFlow 联合作者）
> 发布时间：2026-10-26 18:41（北京时间）
> 链接：https://x.com/Ronny_MiniMax/status/2114668749131579560
> 说明：忠实翻译，保留原文段落结构；专有名词与技术术语保留英文。原文中的配图未包含。

过去一年左右，agent 圈有一个相当明显的趋势：能拆的都拆，能并行的都并行。把一个任务分发给五六个 subagent，看起来就很“高级”。今年 6 月，Claude Code 甚至上线了嵌套 subagent——agent 再派生 agent，最多可以嵌套 5 层。

Boris Cherny 当时说，他们想看看这是不是一种更好的管理 context 的方式。

几个月后，风向变了。Anthropic 的 Applied AI 团队最近发了一篇文章，标题非常直白：When to fold subagents into your main agent loop（何时把 subagent 收回到主 agent loop 里）。他们在多家企业做了对比，发现一个配备了 Skills 的单一主 agent，在质量上往往既胜过“一个巨型 prompt 包办一切”，也胜过“subagent 架构”——而且通常还更便宜、更快。

Dex Horthy（@dexhorthy）说得更不客气：subagent 的滥用从 2025 年年中就开始了。它们有自己的用武之地，用对了能给你很大的杠杆。但社交媒体上的炒作不断推着人们去并行跑更多东西，而不是真正去管理 context。

所以关于 subagent：什么时候该拆，什么时候不该拆，拆多了以后又该怎么收回来。我们在构建 MiniMax Code（简称 MCode）的过程中——而且全程都在用它写我们自己的代码——反复琢磨过这些问题，下面我会顺带分享我们的思考。

## Subagent 是用来管理 context 的

Claude Code 团队的 Thariq 在 Session Management & 1M Context 一文中给了一个很好用的框架：每一轮结束都是一个分叉点。从这里你可以继续往下做、回退到之前的某条消息重试、清空并开一个新 session、压缩（compact）历史，或者把下一块工作交给一个 subagent。除了“继续往下做”，其余四个选项都是管理 context 的方式。

为什么要管理 context？因为 context 越长，模型就越容易被前面那些不相关的内容带偏——也就是大家说的 context rot。Thariq 提到，他们的 1M context 模型大约在 300k–400k tokens 时开始出现这种衰减，不过这很大程度上取决于任务，并不是一条硬性规则。

从这个角度看，subagent 是一种隔离 context 的手段：起一个干净的 context 去做一件乱七八糟的活，只把结论带回来。Thariq 给了一个简单的判断标准：这个工具输出我之后还需要再看吗，还是我只需要结论？只有当你只需要结论时，它才适合交给 subagent。

问题在于，很多人把 subagent 当成分工的手段：一个团队一个 agent，一类问题一个 agent。动机从“管理 context”变成了“划分地盘”，问题就出在这里。

## 为什么拆得太多反而更糟

Anthropic 那篇文章总结了大型组织在构建 agent 时最常掉进的坑。这些我们看着都非常眼熟：

- **有损交接（Lossy handoffs）。** 一旦按问题类型拆分，agent 之间就要通过摘要来回传递信息，每交接一次就丢一点细节。文章把这称为“传话游戏”（a game of telephone）。
- **Subagent 泛滥（Subagent sprawl）。** 每个团队都上线自己的 subagent，最后你会得到几百个功能重叠、没有统一标准、也没人负责的 agent。
- **弗兰肯斯坦式的 system prompt。** 每个团队都往里加一行，规则开始互相矛盾，对外的口径也不再一致。
- **割裂的 evals。** 每个团队只为自己那一块写 eval。局部分数看起来很漂亮，但没人对整体负责，决策者看到的是被稀释过的数字。
- **层层叠加的延迟。** 每多一层 agent，就多一轮模型调用。有一个客户对比了 multi-agent 方案和单一 loop，单一 loop 大约快了 2 倍。
- **架构变成了组织架构图。** 一个团队一个 subagent，一类问题一个 subagent——康威定律的 agent 版。

反过来，文章也给出了单一 loop 如今能扛得住的三个理由：

- **共享 context，答案更好。** 主 agent 看过之前每一步的原始结果，能把它们串联起来，这比拼接 subagent 交回来的摘要更完整——而且省掉了好几次有损交接。
- **按需加载，context 不会爆。** Skills 和工具平时只暴露一段简短描述，真正用到时才完整加载（工具通过 tool search 延迟加载）。过去人们拆 subagent 的主要原因，是担心一个 prompt 装不下所有东西；这个理由现在基本已经不成立了。Anthropic 说，他们针对新模型把 Claude Code 的 system prompt 砍掉了 80% 以上，部分原因就是把 Skills 和工具改成了按需披露。
- **模型变强了。** 新模型在单一 loop 里能处理的东西，比大多数团队预期的要多。你在 harness 里写死的 workflow 越多，新模型能发挥的空间就越小。

还有一个容易被忽略的数字：工具定义一旦超过 30–50 个，模型挑选工具的能力就开始变差。所以要围绕用户意图来组织工具——不要一个 API 对应一个工具。

## 什么时候仍然应该用 subagent

默认用主 loop，只有满足以下情况之一时才考虑拆分：

- 单一 loop 因为 context 变得太大，质量出现了可测量的下降。你需要 eval 数据，凭感觉不算数。
- 你有好几件事要并行做，每件都需要一个干净、用完即可丢弃的 context。比如几条互不相关的调研线索。
- 主 agent 老是选错工具，或者 system prompt 里的指令相互冲突。

即便决定要拆，怎么切也非常关键。要沿着 context 切，而不是沿着问题类型切。好的切法是：这个子任务几乎不依赖系统的其他部分，并且交回一个紧凑的结果——一条独立的调研线索、一个接口清晰的组件、一次黑盒验证。按问题类型切，你就又回到了传话游戏。

拆出来的 subagent，最好以工具的形式暴露给主 agent，这样主 agent 始终掌握着和用户的对话。只有当 subagent 必须直接和用户对话时，才值得把整个对话交给它。

## 我们在 MCode 里是怎么想的

### Code review：reviewer 需要自己的 context

AI 写代码越来越快，那靠什么守住代码质量？这是我们在构建 MCode 时思考最多的问题之一。我们的答案是：写代码的 agent 和审代码的 agent 不共享 context。

原因很简单。写代码的 agent 一路上做了很多决定，并且每个决定都说服了自己。如果 reviewer 继承了这段对话，它就会沿着同样的思路去读代码，作者漏掉的东西，它多半也会漏掉。只有让 reviewer 从一个干净的 context 开始，它才能真正从外部审视这次改动。

具体来说，我们的建议是：

- 只给 reviewer 三样东西：diff、需求、测试结果。
- 不要给它作者的对话或中间推理。reviewer 的职责是回答“这次改动满足需求吗？”，而不是“作者的推理站得住吗？”
- 以结构化反馈的形式把结论交回主 loop。比如逐条列出问题，附上位置和理由。主 agent 不会照单全收；它会对照真实的代码和测试逐条核实，只修改站得住的那些。

一个典型案例：在对话早期，写代码的 agent 给自己设了一个前提，比如“这个函数的每个调用方都已经对入参做了判空”，之后的一切都建立在这个前提上。让它审查自己的工作，它会沿用同一个前提，自然看不出问题。而一个独立的 reviewer，手里只有 diff 和需求，没有那段对话，就会直接问：如果这个值是 null 会怎样？

这正是上一节说的“黑盒验证”：子任务边界清晰，交回一个紧凑的结论——沿着 context 切分的教科书式案例。Thariq 的文章里也给了一个类似的用法：起一个 subagent，对照 spec 文件去验证你刚完成的工作。

### 日常开发：一个主 loop，Skills 按需加载

日常写代码时，我们尽量一个 session 只做一个任务，不额外拆 subagent。团队反复使用的 workflow 和经验，会写成 Skills 或项目规则文档。平时它们只暴露一行描述，真正需要时才完整加载。主 loop 始终能看到需求、计划以及每一步的原始结果，不依赖来回传递的摘要。

对一个写代码的团队来说，通常值得沉淀下来的有：

- **编码规范：** 命名、目录结构、错误处理——每次都要遵守的规则。
- **发布流程：** 上线前要跑哪些检查，按什么顺序。
- **内部库的用法和坑：** 哪个 API 有隐藏的前置条件，哪种写法以前踩过坑。
- **验证与测试步骤：** 改完之后怎么跑测试，怎么确认问题真的修好了。

把这些放进 Skills——而不是让一个专门的 subagent 去“负责规范”或“负责发布”——意味着主 agent 需要时可以自己去读，不需要额外的交接。

### 别让重要状态只活在对话里

Dex Horthy 有一句话我们非常认同：重要的东西永远不应该只存在于 context window 里。他的建议是把 context 和决策沉淀到文档里，这样无论是 compact 之后继续、开一个新 session，还是交接给别人，都能顺利进行。

这并不复杂：一个长任务开始时，建一份设计文档或进度文档，持续把计划、关键决策、被否掉的方案和 review 结论写进去。新 session 开始或别人接手时，直接 @ 这份文档；agent 读完就能接着之前的进度做，不需要去翻聊天记录。

这还有一个附带的好处：它会消除很多“为了保护 context 而拆一个 subagent”的冲动。状态已经在文档里了，所以你可以放心地清空 session、重新开始。

## 已经有一堆 subagent 了？怎么收回来

很多团队在生产环境里已经跑着一个 orchestrator agent 加一排专家 agent，不可能一夜之间推倒重来。Anthropic 给出了一条循序渐进的路径，我们觉得非常实用：

1. **先做一个小型的端到端 eval。** 10 个 golden example 就足以起步。理想情况下，由一个中心团队维护一套共享的端到端测试集，各团队随自己的 Skills 附带一个小 eval。合并前，还要检查路由准确率（选对 subagent 了吗？）；合并后，检查主 agent 是否加载了正确的 Skills、调用了正确的工具。
2. **从调用最频繁、耦合最紧的开始合并。** 那些经常被前后连续调用、读写同一份数据、或者一个的输出是另一个的输入的 subagent，应该最先合并。
3. **过渡期间，把 subagent 包装成主 agent 的工具。** 不需要重写，而且你可以先拿到一个基线。
4. **一次只合并一个。** 把它的 prompt 改写成一个 Skill，把它的 API 调用改成 MCP 工具，然后对比合并前后的 eval。
5. **不要只看总分——要看哪些任务翻转了。** Anthropic 在一个示例客服 agent 上试过：合并了一个 subagent 之后，延迟下降了，但一个原本能通过的流程挂了。主 agent 手里有了查订单的工具，就直接作答了，没有去问物流专家 agent 要送达日期。
6. **每个任务跑多次。** 上面那个问题在两次运行里只出现了一次。生产中每一条前后连续运行的 agent 链路、每一条绝不能被打破的规则，都需要有对应的 eval 任务。

Anthropic 还发布了一套 Claude API Skills 来辅助这件事，由一个 migration kit 串成一个引导式流程，并附带一个 demo，你可以先在模拟系统上试一试：

- `/claude-api build-eval`：构建 eval
- `/claude-api prompt-audit`：找出那些为旧模型写的、如今反而拖慢 agent 的指令
- `/claude-api hillclimb`：对照 eval 迭代 Skills 和工具描述
- `/claude-api cost-optimize`：分析成本和延迟

他们的收尾原则很简单：先测量，一次只改一处，留下经得起测试的。只有当合并后的版本得分更差时，才保留那个 subagent；然后再处理下一个。

## 拆分前的自检清单

- 这个子任务的中间输出之后还会用到吗？只有你只需要结论时才拆。
- 拆分的理由是 context，而不是“这是另一个团队 / 另一类问题”。
- 你有 eval 数据证明单一 loop 确实变差了——而不只是一种感觉。
- 工具定义是否已经超过 30–50 个？先围绕用户意图合并，再用 tool search 做延迟加载。
- workflow 和规则写成 Skills，动作和实时数据做成工具，参考资料放进知识库——全部按需加载。
- 计划、决策和 review 结论写进设计文档或进度文档，而不是只留在对话里。
- 合并前后都跑了端到端 eval，看了哪些任务发生了翻转，并且每个任务都跑了不止一次。

## 结语

说到底，要不要拆 subagent 只是表象。底下其实只有一件事：在正确的时间，把正确的信息放进 context。该放在主 loop 里的放在主 loop 里，该沉淀的沉淀到 Skills 和文档里，只把真正需要隔离的交给 subagent。

模型仍在快速变强，今天合理的架构，几个月后可能就不合理了。比任何具体结构更值得记住的是这条原则：先测量，一次只改一处，留下经得起测试的。

欢迎试试 MiniMax Code，也欢迎到 GitHub 上和我们聊聊你们是怎么用 subagent、怎么管理 context 的。我们很想听听其他团队是怎么做的。

## 参考资料

- Anthropic，Building agents: When to fold subagents into your main agent loop — https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop
- Thariq（@trq212），Using Claude Code: Session Management & 1M Context — https://x.com/trq212/status/2044548257058328723
- Dex Horthy（@dexhorthy），On subagent overuse — https://x.com/dexhorthy/status/2107211004132368843
- Dex Horthy（@dexhorthy），Capture context in docs for cross-session handoffs — https://x.com/dexhorthy/status/2114117782111752262
- Boris Cherny（@bcherny），Claude Code ships nested subagents — https://x.com/bcherny/status/2064327225504403752
- MiniMax Code GitHub — https://github.com/MiniMax-AI/minimax-code
