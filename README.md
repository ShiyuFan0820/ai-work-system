# My AI Work System

<a name="en"></a>**English** | [中文](#zh)

How I run my day-to-day work with AI: one place to give out work, one place to keep records, and one knowledge base method that my AI follows, so everything gets better over time.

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

## The three parts

| Part | Job | Where |
|---|---|---|
| SessionHub | Give out work, see progress, reply and approve | [SessionHub repo](https://github.com/ShiyuFan0820/sessionhub) |
| AI Workbench | Keep records, remind follow-ups, write reports | [AI Workbench repo](https://github.com/ShiyuFan0820/ai-workbench) |
| Knowledge base method | A handover document you give your own AI, telling it how to build and look after your knowledge base: a shared handbook, a roster, and each session agent's rules learnt from your corrections | [`HANDOVER.md`](HANDOVER.md) in this repo |

Plus **scheduled tasks** in my AI assistant that run on their own: a morning check, an evening log, weekly and monthly reviews, and a **monthly self-review** where the team suggests how to improve itself.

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
6. **Once a month, the team reviews itself**: see below.

## Getting better every month

Corrections fix one mistake at a time. Once a month, the system also steps back and suggests how to upgrade itself:

1. **Each session agent reviews its own month**: what it got better at, what it still gets wrong, and which rules are out of date or repeat each other. The rules are tidied and a short note goes into its `changelog.md`.
2. **A monthly review of the whole team** reads that month's tasks, corrections and usage, and writes a list of proposals: rules to change, steps to automate, session agents to add, merge or retire, and improvements to SessionHub and the workbench, including ones I never mentioned.
3. **The list is posted to the group and waits for me.** Nothing changes on its own. I reply with the numbers I agree with ("do 1, 3 and 4"), and the approved upgrades are done in one go.
4. **Next month starts by checking last month's upgrades**: which ones helped, and which should be changed or undone.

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

我每天怎么用 AI 工作：一个地方派活，一个地方记录，一份交给 AI 的知识库管理方法让一切越用越好。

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

## 三个部分

| 部分 | 负责什么 | 在哪 |
|---|---|---|
| SessionHub | 派活、看进度、回复和批准 | [SessionHub 仓库](https://github.com/ShiyuFan0820/sessionhub#zh) |
| AI 工作台 | 记录、提醒跟进、写报告 | [AI 工作台仓库](https://github.com/ShiyuFan0820/ai-workbench#zh) |
| 知识库管理方法 | 一份交给你自己的 AI 的交接文档，告诉它怎么建、怎么管理你的知识库：共用手册、名录、每个 session agent 从你的纠正里学到的规则 | 本仓库 `HANDOVER.md` |

另外还有 AI 助手里<strong>自己运行的定时任务</strong>：早间提醒、晚间记录、周复盘、月复盘，以及<strong>每月自我迭代总结</strong>：整个团队自己提出可以怎么优化、怎么升级。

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
6. <strong>每月一次，团队给自己做总结</strong>：见下一节。

## 每月自我迭代

纠正只能一次改一个错。每个月，体系还会退一步，自己提出怎么升级：

1. <strong>每个 session agent 总结自己这个月</strong>：哪里进步了、哪里还在反复错、哪些规则过时或重复。规则整理一遍，几行总结记进它的 `changelog.md`。
2. <strong>整个团队的月度总结</strong>：读这个月的任务、纠正和用量，写出一份建议清单：哪些规则要改、哪些步骤可以自动化、要不要新建、合并或撤掉 session agent，SessionHub 和工作台还能怎么改，包括我自己没提到的。
3. <strong>清单发到群里等我定。</strong> 不会自己改。我回编号（比如「做 1、3、4」），同意的升级一次做完。
4. <strong>下个月先核对上个月的升级</strong>：哪些有用，哪些要改或撤回。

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
