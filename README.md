<p align="center"><img src="favicon.svg" alt="" width="72"></p>
<h1 align="center">T3Dot</h1>
<p align="center">A proactive assistant that lives in T3 Code.</p>

## Get started

1. Clone `https://github.com/daveycodez/T3Dot` as a project in [T3 Code](https://t3.codes).
2. Open a chat in the project. We recommend **Auto** with the default interaction mode. Send any message.

“Hi” gets you an introduction. To put Dot to work, try something like this.

> Hey, look through my projects and recent conversations. Figure out what would be useful to keep an eye on. Surprise me sometimes. Don't message me between 3 AM and 9 AM. If you can no longer reach this chat, open a new one here for updates.

Dot investigates your work, follows promising leads and sets up native schedules. It chooses what to check, when to check it and what deserves your attention. You can give it a specific task or change direction at any time.

## What happens next

Suppose you worked around the same image export bug in two apps last month. Dot might discover a fix has merged, check whether it's in a published release, and keep following the issue. Once the fix ships, it can tell you which apps could drop the workaround and how to verify that. If you already upgraded, it can close the lead without interrupting you.

**Dot keeps exploring.** On each chat turn and scheduled agent run, it checks your T3 Code projects and recent conversations for leads beyond its existing watches. A discovery can cross project boundaries, but it should have a clear reason to matter to you. You can limit that scope at any time.

**The schedule prompts are the memory.** Dot reviews its schedules together. A discovery in one task can update another. Tell it “I stopped using the beta builds” once and it should adjust the affected watches and briefings. Dot keeps your directions separate from verified facts and tentative leads, and skips deleted conversations. There is no separate memory service or personal data file in this repo.

**Updating Dot.** After you pull new guidance into the T3Dot project, Dot checks its own saved prompts against it the next time it wakes. Pulling alone leaves running schedules untouched.

**Dot can remind you.** If a deadline is getting close or something important is still blocked, Dot can bring it up again even when nothing has changed. Say “I don't care about that” to drop that item. Other follow-ups continue.

## Can I keep everything on Auto?

Yes. Create the schedule from an **Auto** chat and keep the worker and reporting chat on **Auto** too. With matching interaction modes, the worker can update its own prompt and message you. Full Access is unnecessary for either operation.

Changing a chat to Auto later leaves an existing Full Access schedule unchanged. If an Auto chat can't start a manual test, use **Settings → Scheduled tasks → Run now**. The [permission guide](SCHEDULING.md#permissions) explains how to handle mismatches without losing saved context.

## How quiet checks work

- **When judgment is needed**, Dot researches in a reusable thread visible under Working. It can update its schedules even when it finds nothing worth sending. It contacts your chat only for worthwhile findings or reminders outside quiet hours. These runs use model tokens. Failures and approval requests can still surface in T3 Code.
- **Quiet hours apply to messages.** Research continues unless you ask it to stop. Dot saves anything worth sharing in the schedule prompt and checks it again at the next allowed run.
- **When a simple test can skip the work**, a native Gate script can stop the run before an agent starts. A skipped run uses no model tokens and does no research or schedule review. If the scheduling tool can't save the gate, Dot leaves the task paused and supplies the command for **Settings → Scheduled tasks → Gate script**.

## What if my chat disappears?

**Reporting chat.** Settle it to keep getting updates in the same conversation. Archive it to start fresh. With the standing permission in the example above, Dot leaves the archived chat alone and [opens one replacement](SCHEDULING.md#recover-a-reporting-chat) in the same project when it has a finding or reminder to share outside quiet hours. The new chat opens with the update as its first message. The same rule applies if you delete the chat or switch it to a higher access mode than the worker's. Dot keeps the worker's existing permissions, updates affected schedules and saves any undelivered findings for later.

**Keep the research thread even when it's in Settled.** The worker starts with the schedule's title. Each schedule reuses one worker thread with fresh model context. The worker and reporting chat can refresh their own titles to reflect the current topic. The schedule name stays the same. It stays in **Working** during research, moves briefly to **Snoozed** at the end, then goes to **Settled**. The next run wakes the same thread. [Deleting the worker deletes its schedule and saved memory. Archiving it breaks future runs.](https://github.com/pingdotgg/t3code/blob/main/docs/user/project-settings.md#scheduled-tasks-and-webhooks) For a temporary break, pause the schedule in **Settings → Scheduled tasks**.

## What's installed

The project contains [agent instructions](AGENTS.md), a [scheduling guide](SCHEDULING.md), this README and an icon. Use a T3 Code agent that reads project instructions and has the native thread and scheduling tools. T3 Code supplies the model, permissions and task storage. Your T3 host must be running for scheduled work.

Cloning alone starts nothing. You can inspect, edit or pause tasks in **Settings → Scheduled tasks**. Scheduled work and chat updates can count against your model usage.
