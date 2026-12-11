# T3 Code 与 Orca 重读：12-01 到 12-11 两家变了什么

> 说明：所有者 2026-12-11 问「orca是不是又更新了」，接着「那就把T3 Code也读一遍」，读完后「先把这些research放进memo」。本文记两次阅读：12-01 的基线和 12-11 的重读。只读了两家公开仓库里的文档与发布说明，两个产品都没有实跑。<br>
> 判断是主笔 Claude（mac）的，不是所有者的裁决，方向仍未裁。本文接在 [`discussion/pivot_point/`](../../discussion/pivot_point/claude_opinion.md) 的三份意见（11-23）后面，那三份对两家的描述有几处已经过时，见[第六节末](#11-23-那三份意见里过时的地方)。<br>
> 基线：main @ `4f11d998`<br>
> 去向：无。方向裁定后由主笔把裁决写进 [`07-demo-kickoff.md`](../design/p2-control-20260906/07-demo-kickoff.md) §二；若采用其中一家作组件，另按 `docs/research/` 一对象一文件落调研。

## 一、结论

1. **两家十天里都更新了很多，方向不同。** Orca 的 bots 这条线挪到了「把 agent 当同事」这一侧。T3 Code 没有换方向，仍是一个人对若干 agent 线程，外加 Workflows。
2. **12-01 的结论不变。** 两家都是对话驱动，都不是 HCTL2 意义上的可靠交付：完成由模型或人说了算，没有冻结的验收契约，没有回读后签发的凭证。
3. **两家落实规矩的方式不同。** Orca 把规矩写进提示词，靠模型自觉。T3 Code 的 Workflows 把规矩写成代码，由脚本强制。

## 二、读了什么

| | T3 Code（`pingdotgg/t3code`） | Orca（`stablyai/orca`） |
| --- | --- | --- |
| 12-01 读的提交 | `4c329750`（2026-12-01T15:52Z） | `b07c6890`（2026-12-01T15:53Z） |
| 12-11 读的提交 | `a7e6e4cc`（2026-12-11T09:40Z） | `375acf61`（2026-12-11T09:33Z） |
| 两次之间的提交数 | 2685 | 3675 |
| 两次之间的正式版 | v0.1.14（12-05）、v0.1.15（12-08） | 17 个桌面版，v1.4.286 到 v1.4.304 |
| star | 约 8.6 万 → 96,369 | 约 14.9 万 → 174,411 |

读法：

- **T3 Code。** 发布说明只是 PR 标题的流水，没有要点。改为逐个对比 `docs/user/` 在两个提交上的文件：61 篇文档里 30 篇没变、30 篇有改动、1 篇新增。另对比了 `skills/t3-workflows/SKILL.md`，两个提交之间的 diff 只有 28 行。
- **Orca。** 读了 17 个版本的发布说明全文，以及 `docs/site/content/docs/bots/` 下的 `index.mdx`、`use-cases.mdx`、`security.mdx`。另对比了 `docs/site/content/docs/cli/orchestration.mdx`、`skill-guides/orchestration.md` 及其 `references/`、`skill-guides/orca-cli/references/bots.md`。

各条事实的出处在[第八节](#八出处)。

## 三、12-01 的基线

所有者 12-01 问：「Orca和T3Code，是对话驱动+可靠交付么？」当时的回答是：对话驱动，是；可靠交付，不是。依据在 12-11 的提交上仍然原样存在：

- **T3 Code 的合入由 agent 发起。** `docs/user/source-control.md`：agent 可以「merge PRs in the thread's repo using your configured sign-in (refusing merges if the head moved since last read)」。盯 PR 是 server 每 2 分钟轮询一次，检查失败或通过时叫醒 agent。
- **Orca 的完成是 worker 自报。** `docs/site/content/docs/cli/orchestration.mdx`：「Finished work is `succeeded` even when results are bad (e.g. tests found bugs); list the problems in the body.」
- **Orca 的合入限制是一句嘱咐。** `skill-guides/orca-cli/references/bots.md`：「Approve, request changes or merge only when your owner asks.」

所有者 12-02 点出两家与 HCTL2 的差异，原话：

> 我感觉他们的着眼点还是『agent』，而我其实已经将agent给抽象成了participate - 就是agency里『雇佣』出来的东西。举个例子 - 在chatroom里，我不应该看见agent的思考轨迹 - 事实上，和agent一起工作的时候，信息过载是很普遍的情况。为了避免这种情况，我需要把agent当做合作伙伴来对待，我也不会读人家的脑子吧。

这段话是讨论中的立场，不是裁决。下面两节拿它当尺子看两家的变化。

## 四、Orca：12-11 读到的

### bots 现在的讲法

`docs/site/content/docs/bots/index.mdx` 开头一段：

> A bot takes jobs from its chat, Slack, Linear, GitHub or a schedule. It works on your computer with your own Claude Code or Codex, or another supported agent, and reports back where you asked. When it needs a decision, it waits for you in Orca.

同一篇里的几样东西：

- **身份。** 每个 bot 有名字、职责、记忆和自动化，住在一台机器的一个目录里。
- **要人定的事。** 挂在 bot 主页的「Needs you」下，等人回答。在等 CI、评审、部署的事标成「Waiting」并写明原因。
- **改派。** 一件事可以改派给自己或同一主机上的另一个 bot。改派给 bot 会叫醒它。
- **群组。** 多个 bot 可以在一个 group room 里互相 @，自动化可以在 room 里跑。
- **自己找事。** bot 每隔几小时只读地扫一遍 Slack、Linear、GitHub 和项目，把下一步列在「Suggestions」下。

`use-cases.mdx` 给每个用例写的固定四段是：你在哪问、bot 做什么、结果回到哪、你在哪介入。

### 12-01 之后新增的

| 版本 | 日期 | 新增 |
| --- | --- | --- |
| v1.4.288 | 12-04 | Activity inbox：所有 bot 的「Needs you」汇总在一处，在实验开关 Activity Center 下 |
| v1.4.290 | 12-04 | 手机上能打开远程主机上的 bot 群组 |
| v1.4.291 | 12-05 | 一件事可以改派；主聊天折叠后台更新（「so what needs you stands out」）；手机图标角标计入 Needs You |
| v1.4.296 | 12-07 | 建 bot 时关联项目 |
| v1.4.302 | 12-09 | 聊天中途换 agent；Claude 终端撞用量上限时自动换账号 |
| v1.4.304 | 12-10 | 每个 bot 单独选模型和推理档位；自动换账号扩到 Codex、Antigravity 终端 |

`docs/site/content/docs/bots/` 这组文档在 12-01 的提交上不存在，12-06 才进仓库（#58299）。它之前是否已在官网上，没有核到。

### 12-01 就有、当时漏读的

「Needs you」不是这十天的新东西。它的一个修复 PR（#53610）合入于 2026-12-01T03:25Z，是 `b07c6890` 的祖先。`b07c6890` 上的 `bots.md` 里也已经有 bot item（`ORCA bot item show`、`ORCA bot item comment`）和 Home Chat。主笔 12-01 只讲了「bot 以主人身份在 Slack、GitHub 里干活」，没有讲到这一层，是漏读。

### 没变的

- **规矩靠模型自觉。** `security.mdx` 把限制分成两栏。一栏是 Orca 强制的，都是访问控制一类：谁能问、巡视只读、新建 bot 要人按按钮。另一栏的说法是「rules every bot is given, which a model follows but cannot be forced to」，「Approve, request changes on, or merge a pull request only when you ask」在这一栏。同一节的结语是「None of these settings is a guarantee.」
- **完成仍是自报。** `skill-guides/orchestration.md`：「A Task that succeeds unblocks its dependents even when its report lists problems」。
- **编排仍是实验功能。** `orchestration.mdx` 新加了一句「The experimental Orchestration panel and its switch are temporarily unavailable.」`references/coordinator-loop.md` 与 `references/messaging-and-gates.md` 十天没有改动。

### 实现层脚注

- bot 在 GitHub 上以主人本人的身份评论、评审和推送（`security.mdx`「What a bot can reach」）。
- Slack、GitHub、Linear 和 webhook 都经过 Orca Cloud，要登录 Orca 账号。
- 新 bot 的默认权限是 Full access（「Orca's default chat permission is Full access」）。

## 五、T3 Code：12-11 读到的

### 产品没有换方向

`docs/user/README.md` 的自我介绍没变：它驱动你已有的各家 harness，组织单元仍是线程。十天里和我们有关的变化：

- **线程分组（beta）。** `docs/user/thread-sidebar.md` 新增一节：把同一目标的线程归成一组，可以跨项目、跨机器；线程起的新线程自动入组。它整理的是 agent 线程。
- **桌面端可以换前端（新文档）。** `docs/user/custom-frontends.md`：在桌面应用里加载自己 fork 的 web 界面，「Your servers and running agents keep working」。前提是 fork 要跟着已装版本的发布标签走。
- **跨机器跑步骤不再要实验开关。** `docs/user/outside-agents.md` 与 `skills/t3-workflows/SKILL.md` 都删掉了要先打开 Settings → Labs → Linked environments 的说法。
- **Workflows 的小改进。** 「Needs you」答完一条自动到下一条；issue 与 PR 页面列出碰过它的流程；用户文档写共用的辅助文件改了会自动重载（`SKILL.md` 规则 4 仍写要重启 server，两处不一致）。
- **一个待证实的信号。** `docs/user/README.md` 把「T3 Code is free and does not resell tokens」改成了「T3 Code does not resell tokens」。`docs/user/welcome-page.md` 新增：新装桌面端先邀请登录 T3 Connect，可以跳过。没有读到收费的明文。

「隐藏全部工具调用」的设置在 `docs/user/activity-log.md` 里，12-01 就有，这次没变：选 Hide all 后聊天里只显示「Thinking」。这个设置按设备生效。

### Workflows 的接口

Workflows 仍在 Labs 下。`docs/user/workflows.md` 的定义：

> Workflows (Labs) are durable TypeScript scripts that chain agents, code steps, schedules, webhooks, issue/PR triggers, and human approvals into multi-stage runs that survive server restarts.

`skills/t3-workflows/SKILL.md` 是写给 agent 的完整接口说明。逐条读到的：

| 能力 | 接口 | 文档原话或要点 |
| --- | --- | --- |
| 流程可续跑 | 规则 1 | 「The body is replayed from the top. After every wait or restart, the body runs again and completed primitives return their stored values.」 |
| 代码步 | `step(name, { returns, retry? }, effect)` | 「Runs code once per run and journals the result. Failure pauses the run.」 |
| agent 步 | `agent(name, { brief, project, … })` | 「The agent sees only this brief and its project.」 |
| 产出带格式 | `returns` | 「Completes only when the agent submits valid data (up to 2 correction prompts).」 |
| 逐步选家与模型 | `model: { instanceId, model, options? }` | 不填用项目默认 |
| 隔离 | `workspace: { type: "worktree", … }` | 两个 agent 可能同时改一个仓库时用 |
| 权限与时限 | `runtimeMode`、`timeout` | 超时后这一轮被停掉，这一步算失败 |
| 跨机器 | `environment` | 流程留在本机，只有这一步的线程在另一台机器上跑 |
| 等检查 | `pullRequests.wait(name, pr, { until: "checks" })` | 约每分钟轮询一次 |
| 合入 | `pullRequests.act(pr, "merge")` | 只能写在代码步里 |
| 问人 | `ask(name, { title, choices, kind?, timeout? })` | 问题进「Needs you」；「Answers record `answeredAt` and `answeredBy`.」 |
| 触发 | `every`、`daily`、`webhook`、`issues.opened`、`pullRequests.opened` | 新 issue 与新 PR 约每分钟轮询一次 |
| 幂等与并发 | `--key`、`within(pool, { limit })`、`version` | 同一个 key 不会起第二次 |

限制，同样出自这两份文档：

- 流程只在启动它的那台 server 在线时推进。
- agent 步失败或超时后停下，等人手动恢复。
- 步骤可能跑不止一次，对外的副作用要自己做成幂等。
- 脚本文件不做类型检查。
- issue 与 PR 的读写用项目配置的凭据。

### 本库现有流程在这套接口里有没有对应物

下表只是对照接口，没有写过脚本，也没有跑过。

| 本库现在的做法 | Workflows 里的对应物 |
| --- | --- |
| 所有者把提示词粘给某一席 | 触发器，或脚本推进到下一步时自动起 agent 步 |
| 提示词里把事实写死 | `brief`（agent 只看得到它和项目） |
| 写的一席、找问题的一席、核验的一席各用一家 | 三个 agent 步，各自指定 `model`，各自一个 worktree |
| 「可合」对着某个提交给 | `returns` 里带结论与提交号，代码步拿去和 PR 当前的头比对 |
| CI 红了不合 | `pullRequests.wait` 等检查跑完，代码步判断后才 `act(pr, "merge")` |
| 要所有者定的事由主笔在对话里汇总 | `ask`，进「Needs you」 |

## 六、对先前判断的影响

以下是主笔的判断。

1. **「着眼点还是 agent」对 Orca 的 bots 线不再成立，对 T3 Code 仍成立。** Orca 的 bot 在你问的地方回报，要人定的事进一个单子，主聊天折叠后台更新。它的工作区与终端那条线仍是 agent 的驾驶舱。
2. **「人日常待的地方不能交给以 agent 为中心的界面」要打折扣。** 这是主笔 12-02 的说法。Orca 的 Needs you 与 Activity inbox 已经不是以 agent 为中心的界面。
3. **T3 Code 的 Workflows 落在 hctl-dag 的位置上。** 所有者 10-22 定的是去掉 Dagu、自建 hctl-dag，它与 control 解耦、只做机械推进（记在 #507 的描述里）。Workflows 也是模型只干每一步的活、往下走由代码决定。它离可靠交付差两样：没有冻结的验收契约，没有回读后签发的凭证；一步「完成」的含义是 agent 交了格式合格的数据。
4. **两家的差别。**

   | | Orca bots | T3 Code Workflows |
   | --- | --- | --- |
   | 规矩怎么落实 | 写进提示词，靠模型自觉 | 写成代码，由脚本强制 |
   | 自动唤醒 | 定时、事件、改派 | 定时、webhook、新 issue 或 PR、脚本推进下一步 |
   | 要人定的事 | 所有 bot 汇总成一个收件箱 | 只列流程里问人的问题 |
   | 成熟度 | bots 默认开启；收件箱与编排是实验 | 整个 Workflows 是实验 |

### 11-23 那三份意见里过时的地方

- **T3 Code 当时还没有 Workflows。** [Claude 的意见](../../discussion/pivot_point/claude_opinion.md)读的是 `7ddc81d`（2026-11-22T17:10Z）。Workflows 的第一个提交 `e414cfd4`（#38882）在它之后 52 个提交。所以那份对照表里「谁决定下一步」一行写的「模型，经 MCP 的 `delegate_task` 跨家派活」，现在要加一条：也可以由脚本决定。
- **Orca 一列没有 Needs you 与 bot item。** 那份意见读的 `052d0af` 上，`bots.md` 里还没有 `ORCA bot item` 这组命令；到 12-01 的 `b07c6890` 已经有了。对照表里「澄清发生在哪」一行现在要加一条：要人定的事进 bot 主页的 Needs you。

## 七、没做的与未决的

- **方向未裁。** 本文不改派活表，不动冻结的 PR。
- **两个产品都没有实跑。** Orca 的 bot 聊天里是否完全不显示思考过程，没有核到。T3 Code 的 Workflows 在真实流程上稳不稳，不知道。
- **试验只是提议。** 主笔向所有者提过：把本库现有的「写 → 找问题 → 核验 → 合入」原样搬到 T3 Code 的 Workflows 上，跑一个真实变更，成功的标准是所有者不再粘贴提示词、只看到要他定的事。所有者还没有点头。
- **所有者对现状不满意的地方，主笔的理解没有得到确认。** 主笔的理解是两件：唤醒各席、粘贴提示词还得他动手；「要他拍板的事」是主笔在对话里汇总的，不是系统给的。

## 八、出处

T3 Code，12-11 读的提交 [`a7e6e4cc`](https://github.com/pingdotgg/t3code/tree/a7e6e4cc7792713d746e053e7214ceb8979e6ae2)，12-01 读的提交 [`4c329750`](https://github.com/pingdotgg/t3code/tree/4c329750ba20240cd0fe967f66b9c3af92ad5a2c)：

- Workflows 的定义、命令、触发、限制：[`docs/user/workflows.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/workflows.md)。
- Workflows 的完整接口与六条规则：[`skills/t3-workflows/SKILL.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/skills/t3-workflows/SKILL.md)。
- agent 的 PR 工具与盯 PR：[`docs/user/source-control.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/source-control.md)。
- 线程分组：[`docs/user/thread-sidebar.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/thread-sidebar.md)。
- 换前端：[`docs/user/custom-frontends.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/custom-frontends.md)。
- 隐藏工具调用：[`docs/user/activity-log.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/activity-log.md)。
- 「free」一词与首次登录：[`docs/user/README.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/README.md)、[`docs/user/welcome-page.md`](https://github.com/pingdotgg/t3code/blob/a7e6e4cc7792713d746e053e7214ceb8979e6ae2/docs/user/welcome-page.md)。

Orca，12-11 读的提交 [`375acf61`](https://github.com/stablyai/orca/tree/375acf61975d32a5e6c63d2226a33a67e1dbcc1b)，12-01 读的提交 [`b07c6890`](https://github.com/stablyai/orca/tree/b07c689001bfc70a607dfb1ce09ad5896834c2ff)：

- bot 的讲法、Needs you、改派、群组、Suggestions：[`docs/site/content/docs/bots/index.mdx`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/docs/site/content/docs/bots/index.mdx)。
- 用例的四段写法：[`docs/site/content/docs/bots/use-cases.mdx`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/docs/site/content/docs/bots/use-cases.mdx)。
- 强制的与嘱咐的两栏、身份、默认权限、Orca Cloud：[`docs/site/content/docs/bots/security.mdx`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/docs/site/content/docs/bots/security.mdx)。
- `worker_done` 的结算口径、编排面板暂不可用：[`docs/site/content/docs/cli/orchestration.mdx`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/docs/site/content/docs/cli/orchestration.mdx)。
- Task 成功即放行后续：[`skill-guides/orchestration.md`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/skill-guides/orchestration.md)。
- 合入只听主人：[`skill-guides/orca-cli/references/bots.md`](https://github.com/stablyai/orca/blob/375acf61975d32a5e6c63d2226a33a67e1dbcc1b/skill-guides/orca-cli/references/bots.md)。
- 各版本的新增项：[发布页](https://github.com/stablyai/orca/releases) v1.4.286 到 v1.4.304 的说明。
