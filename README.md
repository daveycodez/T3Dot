<p align="center"><img src="favicon.svg" alt="" width="72"></p>
<h1 align="center">T3Dot</h1>
<p align="center">Create and change T3 Code schedules by chatting.</p>

## Get started

1. Clone `https://github.com/daveycodez/T3Dot` as a project in [T3 Code](https://t3.codes).
2. Open a chat in the project and send any message.

Even “hey” works. T3Dot introduces itself and helps you decide what to schedule. If you already know what you want, ask for it in your first message.

## One conversation, one schedule

> **You** · Every morning at 9, give me a brief summary of my open pull requests on GitHub.
>
> **T3Dot** · Hi, I'm T3Dot. I've scheduled a daily check at 9 AM Pacific. The results will go to a dedicated thread.
>
> **You** · Actually, weekdays at 8. Include a link to each review.
>
> **T3Dot** · Updated the same briefing to 8 AM Pacific, Monday through Friday. I added review links.
>
> **You** · Pause that while I'm away.

You can also ask for a one-time reminder, a weekly reading list or a recurring search for something surprising about a topic you love. Only the tasks you request are created.

## How it works

T3Dot is a set of project instructions. Your selected T3 Code agent reads [the introduction](AGENTS.md) and [the scheduling guide](SCHEDULING.md), then uses T3 Code's built-in scheduling tools. You can inspect and edit the results in **Settings → Scheduled tasks**.

- **No installation after cloning.** Use a T3 Code agent that loads project instructions and has access to the scheduling tools. The T3 host must be running for scheduled work. Runs use your existing model access and may count against your usage.
- **No separate memory.** Each task holds its instructions. T3 Code stores the tasks and chat history. Nothing personal needs to be committed to this repository. Access to sources like GitHub depends on your existing connections.
- **Quiet checks.** For “only tell me if…” requests, T3 Code can run a [gate script](SCHEDULING.md#quiet-checks) before starting the agent. If nothing matches, the thread stays untouched. When the scheduling tool can't set the gate directly, T3Dot leaves the task paused and gives you the command to save in **Settings → Scheduled tasks → Gate script**. Questions that require judgment need a concrete trigger or a regular briefing.

Cloning creates no schedules. To stop a task, pause or delete it in T3 Code.
