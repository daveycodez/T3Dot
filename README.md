<p align="center"><img src="favicon.svg" alt="" width="72"></p>
<h1 align="center">T3Dot</h1>
<p align="center">Find the loose ends in your work and decide which ones T3 Code should follow up on.</p>

## Get started

1. Clone `https://github.com/daveycodez/T3Dot` as a project in [T3 Code](https://t3.codes).
2. Open a chat in the project and send any message.

Even “hey” works. Invite T3Dot to explore your recent work and it will investigate leads and suggest what to follow. If you already know what you want, ask for it in your first message.

## What that might look like

> **You** · Hey, what can you do for me?
>
> **T3Dot** · Hi, I'm T3Dot. Want me to look through your recent T3 Code threads and see what might be worth following up on?
>
> **You** · Sure, see what you find.
>
> **T3Dot** · You worked around the same image export bug in two apps last month. The maintainer merged a fix yesterday and tagged it for 2.4.1. The package registry still shows 2.4.0.
>
> I can check the registry on weekday mornings and follow up here once 2.4.1 is available. I'll check the release notes and show you how to test both apps. Want me to set that up?
>
> **You** · Yes, and include the desktop app too.

T3Dot proposes the check, the timing and what deserves a message. You decide what runs. Change the plan later with a message like “check weekly instead” or “pause that.”

## How it works

T3Dot is a set of project instructions. Your selected T3 Code agent reads [the introduction](AGENTS.md) and [the scheduling guide](SCHEDULING.md), then uses T3 Code's built-in scheduling tools. You can inspect and edit the results in **Settings → Scheduled tasks**.

- **No installation after cloning.** Use a T3 Code agent that loads project instructions and has access to the scheduling tools. The T3 host must be running for scheduled work. Runs use your existing model access and may count against your usage.
- **No separate memory.** Each task holds its instructions. T3 Code stores the tasks and chat history. Nothing personal needs to be committed to this repository. Access to sources like GitHub depends on your existing connections.
- **Quiet checks.** For “only tell me if…” requests, T3 Code can run a [gate script](SCHEDULING.md#quiet-checks) before starting the agent. If nothing matches, the thread stays untouched. When the scheduling tool can't set the gate directly, T3Dot leaves the task paused and gives you the command to save in **Settings → Scheduled tasks → Gate script**. Questions that require judgment need a concrete trigger or a regular briefing.

Cloning creates no schedules. To stop a task, pause or delete it in T3 Code.
