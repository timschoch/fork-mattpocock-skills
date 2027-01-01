# `ea` names its T3 Code thread and attaches the repo's other threads

One fork edit to `ea`: a "Start in T3 Code" section. `ea` first renames its thread to `<emoji> <Repo Name>`, for example `🤠 Video Edit` for `video-edit`. Then it lists the other open threads in the repo, asks the user which ones to attach, and messages each picked thread about its new role.

## Why

An `ea` thread is long-lived and there is one per repo. T3 Code titles a thread after its first message, which says nothing about which repo's assistant it is. The repo name does, and the emoji makes the thread easy to spot in the sidebar.

Work is often already running in other threads when `ea` starts. Unattached, they report only to the user, who then has to carry results to `ea` by hand. The user picks the threads, because a message changes what a running thread does.

## Files this governs

| File | Fork edit |
| --- | --- |
| `skills/in-progress/ea/SKILL.md` | "Start in T3 Code" section after the intro, before "Delegate" |

## Resolving a conflict here

Additive: apply upstream's edit and keep the section. If upstream moves `ea` to another bucket, move the section with it.
