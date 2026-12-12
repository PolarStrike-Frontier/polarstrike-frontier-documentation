---
description: "Open a request a gateway holds, read why it is held, look at the conversation, and approve or deny it before its time runs out."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Approve or deny a request

The caller waits as long as you do, so a held request shows everything you need on one sheet.

| You want to | Read |
| --- | --- |
| Read why a request is held | [Read the request](#read-the-request) |
| Let it pass or refuse it | [Decide](#decide) |
| Check that the decision arrived | [Check the result](#check-the-result) |

## Read the request

Open **AI Firewall**, then **Approvals**, and select a row under **Waiting**.

<figure><picture><source srcset="../.gitbook/assets/frontier-approval-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approval-sheet.webp" alt="A held question to the model with its state, the time left, the Deny and Approve buttons, why it is held and where it comes from"></picture><figcaption><p>A held question</p></figcaption></figure>

1. **Time left** counts down while the sheet is open.
2. **Deny** and **Approve** decide. See [Decide](#decide).
3. **Why it is held** names the Security Policy, what the engine found and the risk. Select the policy to open it.
4. **Where it comes from** names the app, the caller, the model, the tools and the gateway.
5. The menu holds **Open the conversation**, with every turn that led to this one, and **See the decisions in it**, which opens them in Discover.

## Decide

1. Select **Approve** or **Deny**.
2. Read what happens next, and confirm.

| Held | **Approve** | **Deny** |
| --- | --- | --- |
| A question to the model | The model gets the question, and the caller its answer. The answer is checked like any other. | The model never sees the question. The caller reads the policy's reply. |
| An answer of the model | The caller gets the answer. | The caller reads the policy's reply in its place. |

Your name is recorded with the decision. A decision counts for this one request only. To let the same thing pass next time, change the policy. See [Build a policy](../security-policies/build-a-policy.md).

## Check the result

Open **Decided** and select the request. **What happened then** says whether the gateway got your decision in time. See [Read past decisions](README.md#read-past-decisions).

## Who can do what

| Action | Permission |
| --- | --- |
| Open a request | `approvals:read` |
| Approve it | `approvals:approve` |
| Deny it | `approvals:deny` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nobody decided in time** | The time ran out, and the gateway refused the request. | Nothing to do. The app can send it again. |
| The request moved to **Decided** before you chose | Somebody else decided first. | Open it there to read the decision. |
| **Nobody knows yet whether your decision was recorded** | The connection was lost while it was sent. | Select **Look again**. |
| **It came too late** | The app had given up before your decision arrived. | Give the policy a longer **Refused after**, and the app a longer time to wait. |

## Next steps

- [Approvals](README.md)
- [Read a conversation live](../inspection/inspect-a-conversation.md)
- [Actions, checks and conditions](../reference/enforcement-actions.md)
