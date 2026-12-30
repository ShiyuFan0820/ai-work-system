# My AI Work System

<a name="en"></a>**English** | [中文](#zh)

How I run my day-to-day work with AI: one place to give out work, one place to keep records, and one knowledge base method that my AI follows, so everything gets better the more I use it.

This repo explains the whole system. The two main parts have their own repos:
- **[SessionHub](https://github.com/ShiyuFan0820/sessionhub)**: a group chat for my Claude Code sessions. This is where work gets done.
- **[AI Workbench](https://github.com/ShiyuFan0820/ai-workbench)**: a dashboard of my work areas, projects, tasks and growth that AI keeps up to date. This is where work is recorded and followed up.

![How the parts connect](docs/img/connections.png)

## Before you start

- You need an AI subscription: Claude (with Claude Code) for SessionHub; Claude, ChatGPT or similar for the workbench.
- Everything runs on your own computer by default; your Mac has to be on. Phone and cloud access are optional (see each repo).
- You can use either part on its own. Using both together is what this repo describes.

## The problem

Working with AI every day, I kept losing track in three places:
1. **Doing**: many Claude Code sessions at once, and no clear signal when one finishes or needs me.
2. **Remembering**: results, files and follow-ups scattered across folders and chats; reports written by hand.
3. **Improving**: correcting the AI on the same thing again and again, because nothing remembered the correction.

The third one is what makes the biggest difference over time, so it has [its own section](#how-it-gets-better-the-more-you-use-it) below.

## The three parts

| Part | Job | Where |
|---|---|---|
| SessionHub | Give out work, see progress, reply and approve | [SessionHub repo](https://github.com/ShiyuFan0820/sessionhub) |
| AI Workbench | Keep records, remind follow-ups, write reports | [AI Workbench repo](https://github.com/ShiyuFan0820/ai-workbench) |
| Knowledge base method | A handover document you give your own AI, telling it how to build and look after your knowledge base: a shared handbook, a roster, and each session agent's rules learnt from your corrections | [`HANDOVER.md`](HANDOVER.md) in this repo |

Plus **scheduled tasks** in my AI assistant that run on their own: a morning check, an evening log, weekly and monthly reviews, and a **monthly self-review** where the team suggests how to improve itself.

## How it gets better the more you use it

This is the part that matters most. The system does not stay the way you set it up: every part learns from use, at three speeds. You never write a rule yourself. You only correct and approve, and the AI keeps the knowledge base up to date.

![How it gets better the more you use it](docs/img/gets-better.png)

### Every task: checked before you see it

- **Self-check.** Before handing anything over, the session agent goes through a shared delivery checklist (nothing cut off, nothing made up, every button clicked, and so on) and ends its report with "N checks passed, not checked: ...". You always know what was not verified.
- **An independent review.** Work from a builder is checked by a reviewer session agent that did not do it, from the user's side. The reviewer only reports problems; the builder fixes them.
- **A lesson when it gets stuck.** If a task needed rework, the session agent writes one line: where it got stuck, how it was solved, what to do first next time. Smooth tasks write nothing, so the lessons stay short.

### Every correction: say it once

- **Your exact words are kept.** The correction goes into that session agent's `corrections.md` with the date and what was happening. Nothing there is ever deleted.
- **It becomes one rule.** The AI turns it into a rule in `rules.md` with the reason, where it applies and a link back to your words. If it clashes with an old rule, the old rule is replaced, so two rules never disagree.
- **It goes to the right place.** Advice that only matters for one task goes into that task's notes; advice that helps every task goes into the session agent's rules; a rule several session agents need goes into the shared handbook. Rules stay general and short.
- **Not only your corrections.** If the reviewer flags the same kind of problem twice, it counts as a correction too. If you say "you don't need to ask me about this kind of thing", that kind of decision is handled without asking from then on.
- **You can reject it at a glance.** Every new rule is listed in that round's report.

### Every month: the team reviews itself

Corrections fix one mistake at a time. Once a month, the system also steps back and suggests how to upgrade itself:

1. **Each session agent reviews its own month**: what it got better at, what it still gets wrong, and which rules are out of date or repeat each other. The rules are tidied and a short note goes into its `changelog.md`.
2. **A monthly review of the whole team** reads that month's tasks, corrections and usage, and writes a list of proposals: rules to change, steps to automate, session agents to add, merge or retire, and improvements to SessionHub and the workbench, including ones I never mentioned. Each comes with the evidence and how we will know it helped.
3. **The list is posted to the group and waits for me.** Nothing changes on its own. I reply with the numbers I agree with ("do 1, 3 and 4"), and the approved upgrades are done in one go.
4. **Next month starts by checking last month's upgrades**: which ones helped, and which should be changed or undone.

### What gets better, part by part

| Part | What improves | Where it learns from |
|---|---|---|
| Session agents | Their own `rules.md`, lessons and `changelog.md` | Your corrections, the reviewer's findings, the monthly tidy |
| Reviewer and delivery checklist | The checklist: every check comes from an earlier miss | Each new kind of problem you point out is added as a check |
| Shared handbook | `principles.md`, read by everyone before starting | Rules that several session agents need, moved up in the monthly review |
| Scheduled tasks (morning check, reviews) | Each task's own `rules.md` | Your corrections on what they post, e.g. "the morning check missed this" |
| SessionHub and the workbench | The tools themselves | Problems recorded in each repo's "Notes / Issues recorded"; the monthly review proposes fixes and new features |

### Staying small as it grows

- **Limits.** The shared handbook stays under a page and a half and each session agent's everyday rules under 30. Detail that is rarely needed moves into a separate file that is read only when it is needed.
- **Always the latest version.** Out-of-date rules are updated or removed, not piled up. Only `corrections.md` keeps history (one file per month), so every rule can be traced back to what you said.

## How the parts work together

- **Each part does one job, and they feed each other.** SessionHub is where work happens, the workbench remembers it, and the handover document makes the AI better at it. Results flow from one to the next without copying by hand.
- **Say it once.** A correction becomes a rule in that session agent's file, so you do not repeat yourself next week.
- **It upgrades itself, but you hold the switch.** Every month the team proposes its own improvements; nothing changes until you pick the numbers.
- **Built on what you already have.** Your AI subscription, plain text files and your own computer. No new platform to sign up for, nothing locked in.

## How they work together

1. **Morning**: a scheduled task reads the workbench and posts today's to-dos into the SessionHub group.
2. **During the day**: I give tasks in SessionHub; each session agent works in its own Claude Code session and reports back. Results and files are saved into the workbench.
3. **When I correct something**: following the handover document, the AI writes the correction into that session agent's rules, so the next task starts with it.
4. **Evening**: a scheduled task asks what I did; the AI writes it into the workbench and updates follow-ups.
5. **Friday and month end**: weekly and monthly reviews are generated from the workbench and posted to the group.
6. **Once a month, the team reviews itself**: see [How it gets better the more you use it](#how-it-gets-better-the-more-you-use-it).

## How it is managed in one place

- **One handbook for everyone** (set up by your AI from `HANDOVER.md`): a shared handbook (how to write, what never to do, how to report) that every session agent and scheduled task reads first.
- **Each session agent has its own memory**: `rules.md` (current rules) and `corrections.md` (my original words, never deleted).
- **One roster**: the list of session agents and scheduled tasks, what each does and where its rules live.
- **One record**: everything that happens ends up in the workbench, so any session can pick up where another left off.

## A day with the system

Morning: the workbench shows what is due today.
![Morning](docs/img/day-02-home.png)

During the day: give a task in SessionHub with one line.
![Assign](docs/img/day-02-assign.png)

A task needs you: it turns red and is counted at the top.
![Waiting](docs/img/day-04-waiting.png)

A session asks for a permission: approve it from the same window.
![Approve](docs/img/day-10-approve.png)

Evening: your reply to the daily question becomes the log.
![Evening log](docs/img/day-08-report.png)

Friday: the weekly summary arrives in the group.
![Weekly summary](docs/img/day-10b-scheduled.png)

## Getting started

1. New to it? Start with **SessionHub**: install it, give `@G` your first task.
2. Add the **AI Workbench** when you want records and reminders.
3. Give [`HANDOVER.md`](HANDOVER.md) to your AI and say: "Set up my knowledge base following this document." It creates the handbook, roster and rule files for you, and keeps them up to date from then on. Nothing to download.

## Privacy

Everything runs on your own computer unless you choose the cloud options.

**All screenshots, names, clients, tasks and data shown in this README are made up for demonstration. They are not real people, clients or work.**

---

<a name="zh"></a>

# My AI Work System（我的 AI 工作体系）

[English](#en) | <strong>中文</strong>

我每天怎么用 AI 工作：一个地方派活，一个地方记录，一份交给 AI 的知识库管理方法让一切越用越好用。

这个仓库介绍整套体系。两个主要部分各有自己的仓库：
- <strong>[SessionHub](https://github.com/ShiyuFan0820/sessionhub#zh)</strong>：Claude Code 会话的群聊，活在这里干。
- <strong>[AI 工作台](https://github.com/ShiyuFan0820/ai-workbench#zh)</strong>：由 AI 维护的工作类别、项目、任务和成长看板，记录和跟进在这里。

![各部分怎么连起来](docs/img/zh/connections.png)

## 开始之前

- 需要 AI 订阅：SessionHub 要 Claude（带 Claude Code）；工作台用 Claude、ChatGPT 等都可以。
- 默认全部在自己电脑上运行，Mac 要开着；手机和云端是可选的（见各自仓库）。
- 两部分都能单独用；这个仓库讲的是两者一起用。

## 要解决的问题

每天用 AI 工作，我总在三个地方丢东西：
1. <strong>做事</strong>：同时开很多 Claude Code 会话，做完或要我介入时没有明显提醒。
2. <strong>记事</strong>：成果、文件和要跟进的事散在各个文件夹和对话里，报告靠手写。
3. <strong>改进</strong>：同一件事反复纠正 AI，因为没有地方记住这次纠正。

第三点时间越长差别越大，下面专门有一节「越用越好用」。

## 三个部分

| 部分 | 负责什么 | 在哪 |
|---|---|---|
| SessionHub | 派活、看进度、回复和批准 | [SessionHub 仓库](https://github.com/ShiyuFan0820/sessionhub#zh) |
| AI 工作台 | 记录、提醒跟进、写报告 | [AI 工作台仓库](https://github.com/ShiyuFan0820/ai-workbench#zh) |
| 知识库管理方法 | 一份交给你自己的 AI 的交接文档，告诉它怎么建、怎么管理你的知识库：共用手册、名录、每个 session agent 从你的纠正里学到的规则 | 本仓库 `HANDOVER.md` |

另外还有 AI 助手里<strong>自己运行的定时任务</strong>：早间提醒、晚间记录、周复盘、月复盘，以及<strong>每月自我迭代总结</strong>：整个团队自己提出可以怎么优化、怎么升级。

## 越用越好用：每个部分怎么自己升级

这是整套体系最值得说的地方：它不会停在你搭好的那一天，每个部分都会在使用中自己变好，而且有三个快慢不同的循环。规则不用你自己写，你只管纠正和批准，知识库由 AI 自己维护。

![越用越好用](docs/img/zh/gets-better.png)

### 每个任务：交给你之前先查一遍

- <strong>自查。</strong> 交付之前，session agent 按共用的交付自查清单逐条过（没有截断、没有编造、每个按钮都点过等），回报最后写「自查 N 条过，没查的：…」。哪些没验证过，你一眼就知道。
- <strong>独立检查。</strong> 干活的 session agent 做完，由一个没参与的检查员 session agent 站在用户角度再查一遍。检查员只报问题，改由干活的那个来改。
- <strong>卡住了就记一条经验。</strong> 任务返工了，session agent 记一行：卡在哪、怎么解决的、下次先做什么。顺利的不记，所以经验簿一直很短。

### 每次纠正：说一次就够

- <strong>原话留着。</strong> 纠正原样记进那个 session agent 的 `corrections.md`，带日期和当时的情境，永远不删。
- <strong>提炼成一条规则。</strong> AI 把它写成 `rules.md` 里的一条规则：原因、适用范围、出自哪句原话。和旧规则冲突就改旧的，不会有两条打架的规则。
- <strong>放到该放的地方。</strong> 只对某个任务有用的意见，记进这个任务自己的笔记；换个任务也用得上的，写进 session agent 的规则；好几个 session agent 都要守的，升到共用手册。规则因此一直通用、简短。
- <strong>不只是你的纠正。</strong> 检查员对同一类问题指出两次，也算一次纠正。你说过「这类事不用问我」，以后这类事它就自己定，不再问。
- <strong>你一眼能否决。</strong> 每条新规则都列在当轮的回报里。

### 每个月：团队给自己做总结

纠正只能一次改一个错。每个月，体系还会退一步，自己提出怎么升级：

1. <strong>每个 session agent 总结自己这个月</strong>：哪里进步了、哪里还在反复错、哪些规则过时或重复。规则整理一遍，几行总结记进它的 `changelog.md`。
2. <strong>整个团队的月度总结</strong>：读这个月的任务、纠正和用量，写出一份建议清单：哪些规则要改、哪些步骤可以自动化、要不要新建、合并或撤掉 session agent，SessionHub 和工作台还能怎么改，包括我自己没提到的。每条都写明依据，以及怎么判断改了有用。
3. <strong>清单发到群里等我定。</strong> 不会自己改。我回编号（比如「做 1、3、4」），同意的升级一次做完。
4. <strong>下个月先核对上个月的升级</strong>：哪些有用，哪些要改或撤回。

### 每个部分升级什么

| 部分 | 变好的是什么 | 从哪里学 |
|---|---|---|
| session agent | 自己的 `rules.md`、经验和 `changelog.md` | 你的纠正、检查员的发现、每月整理 |
| 检查员和交付自查清单 | 清单本身：每一条都来自以前漏掉的问题 | 你指出一类新问题，就加一条检查 |
| 共用手册 | `principles.md`，每个成员开工前先读 | 好几个 session agent 都要守的规则，在月度总结里升上来 |
| 定时任务（早间提醒、复盘） | 每个任务自己的 `rules.md` | 你对它们发出内容的纠正，比如「早间提醒漏了这件」 |
| SessionHub 和工作台 | 工具本身 | 各仓库记下的问题清单；月度总结提出修复和新功能 |

### 越长越精简

- <strong>有上限。</strong> 共用手册不超过一页半，每个 session agent 每次必读的规则不超过 30 条。很少用到的细节挪到单独的文件，用到时再读。
- <strong>永远是最新版。</strong> 过时的规则直接改或删，不堆积。只有 `corrections.md` 留历史（每月一个文件），所以每条规则都能追到你说过的原话。

## 几个部分怎么配合

- <strong>每部分只做一件事，又互相喂数据。</strong> SessionHub 干活，工作台记住，交接文档让 AI 越做越好。成果从一处流到下一处，不用手动搬。
- <strong>说一次就够。</strong> 一次纠正变成那个 session agent 文件里的一条规则，下周不用再说一遍。
- <strong>它会自己升级，但开关在你手里。</strong> 每个月团队自己提出改进建议，你不点编号，什么都不会变。
- <strong>用的都是你已有的东西。</strong> 你的 AI 订阅、纯文本文件、你自己的电脑。不用注册新平台，也不会被锁住。

## 怎么串起来

1. <strong>早上</strong>：定时任务读工作台，把今天要做的事发到 SessionHub 群里。
2. <strong>白天</strong>：我在 SessionHub 里派活，每个 session agent 在自己的 Claude Code 会话里干活、回群汇报；成果和文件记进工作台。
3. <strong>我纠正时</strong>：AI 按交接文档，把这次纠正写进那个 session agent 的规则，下次开工就带着。
4. <strong>晚上</strong>：定时任务问我今天做了什么，AI 写进工作台、更新要跟进的事。
5. <strong>周五和月底</strong>：根据工作台生成周复盘、月复盘，发到群里。
6. <strong>每月一次，团队给自己做总结</strong>：见上面「越用越好用」一节。

## 怎么统一管理

- <strong>一本大家共用的手册</strong>（由你的 AI 按 `HANDOVER.md` 建好）：怎么写、什么绝对不做、怎么汇报，每个 session agent 和定时任务开工前都先读。
- <strong>每个 session agent 有自己的记忆</strong>：`rules.md`（现行规则）和 `corrections.md`（我的原话，只追加不删）。
- <strong>一份名录</strong>：所有 session agent 和定时任务，各做什么、规则放在哪。
- <strong>一份记录</strong>：发生的一切最后都进工作台，任何会话都能接着另一个会话的进度做。

## 用这套体系的一天

早上：工作台显示今天要做的事。
![早上](docs/img/zh/day-02-home.png)

白天：在 SessionHub 里一句话派活。
![派活](docs/img/zh/day-02-assign.png)

有任务要你处理：变红，顶部计数。
![等你回复](docs/img/zh/day-04-waiting.png)

会话要权限：在同一个窗口里批准。
![批准](docs/img/zh/day-10-approve.png)

晚上：你回答每天的提问，就变成当天的记录。
![晚间记录](docs/img/zh/day-08-report.png)

周五：周总结发到群里。
![周总结](docs/img/zh/day-10b-scheduled.png)

## 开始使用

1. 刚接触：先装 <strong>SessionHub</strong>，给 `@G` 派第一个活。
2. 需要记录和提醒时，再加上 <strong>AI 工作台</strong>。
3. 把 `HANDOVER.md` 交给你的 AI，说「按这份文档帮我把知识库建起来」。它会建好手册、名录和规则文件，之后一直帮你维护。不需要下载任何东西。

## 隐私

除非选择云端方案，全部在自己电脑上运行。

<strong>本 README 里出现的所有截图、人名、客户、任务和数据都是为了演示虚构的，不是真实的人、客户或工作内容。</strong>
