---
description: "Open a request a gateway holds, read why it was held, check the conversation, and approve or deny it before its time runs out."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Decide an approval request

A held request waits only as long as its gateway allows. Read it, check the conversation it belongs to if you need more context, then approve it to let it through or deny it to refuse it.

| You want to | Read |
| --- | --- |
| Read why the request was held | [Read the request](#read-the-request) |
| Let the request through | [Approve it](#approve-it) |
| Refuse the request | [Deny it](#deny-it) |
| Check what happened after a decision | [Check the result](#check-the-result) |

## Read the request

Open **AI Firewall**, then **Approvals**, and select a row on **Waiting**.

<figure><picture><source srcset="../.gitbook/assets/frontier-approval-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approval-sheet.webp" alt="A held gateway request open in a sheet with its state, the time left, the Approve button, the more actions menu, the risk, the policy, the model, the reasons and the link to the conversation"></picture><figcaption><p>A held request</p></figcaption></figure>

1. **State** and **Time left** repeat what the list shows. The countdown keeps running while the sheet is open.
2. **Approve** lets the request through. See [Approve it](#approve-it).
3. The more actions menu holds **Deny**. See [Deny it](#deny-it).
4. **Risk** is the engine's score for the request, out of 100.
5. The rows below come from the gateway: the **Policy** that answered **Challenge**, what the engine decided, the **Reasons** it found and the **Model** the application asked for.
6. **Open the conversation** opens the conversation the request belongs to, so you can read the turns that led to it. See [Inspect a live conversation](../inspection/inspect-a-conversation.md).

## Approve it

1. Select **Approve**.
2. Read the confirmation: the request proceeds only if its Node receives your decision before the deadline.
3. Select **Approve** in the confirmation.

The gateway forwards the original request to the model. The decision is recorded with your name.

## Deny it

1. Open the more actions menu and select **Deny**.
2. Select **Deny** in the confirmation.

The gateway refuses the request with the challenge reply. The decision is recorded with your name.

When the deadline has passed, both actions are greyed out and say **The decision deadline has passed.** The gateway has already refused the request.

## Check the result

Open **Decided** and select the request. Its sheet adds a **Decision** section:

| Row | Shows |
| --- | --- |
| **Decision** | **approved**, **denied** or **expired**. |
| **Decided by** | The person who decided. |
| **Decided** | When. |
| **Reason** | The reason given, or **None given**. |
| **Delivery** | Whether the gateway received the decision. See [Read past decisions](README.md#read-past-decisions). |

**Open session** opens the conversation of a decided request.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a request | `approvals:read` |
| Approve it | `approvals:approve` |
| Deny it | `approvals:deny` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The decision deadline has passed.** | The time ran out. The gateway refused the request. | Nothing to do. The application can send the request again. |
| **You do not have permission to decide this request.** | You lack `approvals:approve` or `approvals:deny`. | Ask an administrator for the permission. |
| **A decision is being submitted.** | Your decision, or a colleague's, is on its way. | Wait a moment. The request moves to **Decided**. |
| The request moved to **Decided** before you chose | Someone else decided first, or the time ran out. | Open it on **Decided** to read the result. |
| **Delivery deadline passed without confirmed receipt.** | The gateway Node did not confirm the decision in time. | Treat the request as refused. Check the Node under **Infrastructure**, **Nodes**. |

## Next steps

- [Approvals](README.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Enforcement actions](../reference/enforcement-actions.md)
