---
description: "Follow the conversations passing through your gateways, block or release one, review held conversations, keep preserved sessions and search AI indicators of compromise."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Inspection

**Inspection** shows the AI conversations passing through your gateway Nodes right now. From here you can read a conversation turn by turn, block it, review the conversations a Node holds, and search the indicators of attack your Nodes recorded.

| You want to | Read |
| --- | --- |
| See the conversations passing through now | [See ongoing conversations](#see-ongoing-conversations) |
| Stop a conversation, or let it continue | [Block or release a conversation](#block-or-release-a-conversation) |
| Read a conversation turn by turn | [Inspect a live conversation](inspect-a-conversation.md) |
| Review a conversation a Node holds | [Decide a quarantined conversation](decide-a-quarantine.md) |
| Open a conversation you kept | [Open a preserved session](#open-a-preserved-session) |
| Send an AI indicator to Forecast | [Promote an AI IoC to Forecast](promote-an-ai-ioc.md) |

Open **AI Firewall**, then **Inspection**.

## See ongoing conversations

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-conversations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-conversations.webp" alt="The Conversations tab of Inspection with the four tabs, the filter box and the ongoing conversations with their state, turns, risk and last activity"></picture><figcaption><p>Inspection, Conversations</p></figcaption></figure>

1. **Conversations**, **Quarantines**, **Preserved sessions** and **AI IoCs** switch between the four lists of Inspection.
2. **Filter conversations** finds a conversation by its key, its Node or its app.
3. **Conversation** shows the conversation's key, and under it the Node that carries it and the app it belongs to.
4. **State** says how Frontier treats the conversation. See the table below.
5. **Risk** is the risk the conversation has built up over all its turns.
6. The row menu inspects, blocks or releases the conversation. See [Block or release a conversation](#block-or-release-a-conversation).

| State | Meaning |
| --- | --- |
| **Active** | Traffic passes and is inspected as usual. Its full text is not being watched. |
| **Inspecting** | Someone is watching the conversation turn by turn. See [Inspect a live conversation](inspect-a-conversation.md). |
| **Blocked** | Someone blocked it. Every request in it is refused until it is released. |
| **Tripped** | Its risk crossed the Node's limit, so the Node holds it. See [Decide a quarantined conversation](decide-a-quarantine.md). |

The most recent conversation is on top. **Turns** counts its requests, and **Last activity** says when the last one arrived.

## Block or release a conversation

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-row-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-row-menu.webp" alt="The row menu of a conversation open, offering Inspect and Block"></picture><figcaption><p>A conversation's row menu</p></figcaption></figure>

1. **Inspect** starts watching the conversation's full text and opens it. See [Inspect a live conversation](inspect-a-conversation.md).
2. **Block** refuses every further request in the conversation, after you confirm. Use it when a conversation is clearly an attack and you do not want to wait for the Node's own limit.

A conversation you watch also offers **Stop inspecting**, and a blocked one offers **Release block**, which resumes every request in it at once after you confirm.

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-block-dialog-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-block-dialog.webp" alt="The confirmation to block a conversation, saying every request in it is blocked until you release it"></picture><figcaption><p>Block a conversation</p></figcaption></figure>

1. The title names the conversation you are about to block.
2. **Block** sends the block to the conversation's gateway. **Cancel** closes the dialog and changes nothing.

The gateway receives the block within seconds. If the Control Plane cannot confirm that it accepted the command, the page keeps it and offers **Check admission**, which asks again without repeating the command, and **Cancel before dispatch**.

## Open a preserved session

A watched conversation is kept only while it is live. **Preserve** on its page keeps it, so you can read and replay it later. See [Keep the conversation](inspect-a-conversation.md#keep-the-conversation).

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-preserved-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-preserved.webp" alt="The Preserved sessions tab of Inspection with the filter box and the preserved conversations with their turns, last activity and the time they were preserved"></picture><figcaption><p>Inspection, Preserved sessions</p></figcaption></figure>

1. **Filter preserved sessions** finds a session by its key or Node.
2. **Conversation** is the conversation's key. Select a row to open it.
3. **Preserved** says when it was kept.
4. Tick sessions to delete them. **Delete** removes their turns and replay history for good, after you confirm.

## Who can do what

| Action | Permission |
| --- | --- |
| See Inspection, open a conversation or a preserved session | `alerts:read` |
| Inspect, stop inspecting, block, release a block, preserve or delete a session | `alerts:manage` |
| See the **Quarantines** tab | `quarantines:read` |
| Release a quarantined conversation | `quarantines:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No ongoing conversations** | No gateway Node has reported traffic lately. | Check that a Node runs the gateway role and that the application sends its requests to it. See [Quickstart](../quickstart.md). |
| **Changing inspection needs the Alerts Manage permission. Ask an administrator for it.** | You lack `alerts:manage`. | Ask an administrator for the permission. |
| **The last command is still running.** | A command for this conversation has not finished. | Wait a moment, then try again. |
| Live inspection is shown as not licensed | The License does not cover Frontier. | See [Import a License](/docs/platform/administration/import-a-license.md). |

## Next steps

- [Inspect a live conversation](inspect-a-conversation.md)
- [Decide a quarantined conversation](decide-a-quarantine.md)
- [Promote an AI IoC to Forecast](promote-an-ai-ioc.md)
