---
description: "Approve or deny a request a gateway Node parked for review, and confirm that the decision reached the Node."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Decide an approval request

A parked request waits for your decision until its deadline. Approve it to let the request proceed, or deny it to refuse it.

## Before you begin

- `approvals:read`, plus `approvals:approve` or `approvals:deny`: [Permissions](../reference/permissions.md).
- A Security Policy that returns `challenge`: [Author a Security Policy](../security-policies/author-a-policy.md).
- A non-zero **Approval park window (s)** in the Node Policy: [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md).

## Review the request

1. In the Frontier navigation, select **AI Firewall** > **Approvals**.
2. Read the requested action, the risk score and **Reason:** on the card.
3. Select **View session** to read the conversation in Inspection before you decide.

## Decide

1. Select **Approve** or **Deny**.
2. Read the dialog. **Approve request** explains that approval "permits the waiting request to proceed if the node receives the decision before its deadline. Completion is reported separately."
3. Confirm with **Approve** or **Deny**.

{% hint style="success" %}
The card shows **Decision recorded** with your name as **Reviewer**. The **Delivery** line reports whether the Node received it, for example "Node reports that its waiting request received the decision; execution is not confirmed."
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONFLICT` "approval is already decided or expired; read its retained result" | 409 | Another reviewer decided first, or the deadline passed. | Refresh the queue and read the recorded decision. |
| `CONFLICT` "approval has expired; no decision or delivery was committed" | 409 | The deadline passed while you decided. | Nothing was delivered; the gateway refused the request. |
| `CONFLICT` "approval target is missing, disabled or revoked" | 409 | The requesting Node is no longer enrolled or active. | Check the Node in [Infrastructure](/docs/platform). |
| `VALIDATION_001` "invalid approval verdict" | 400 | The decision value was not recognized. | Retry from the Console. |
| **The decision deadline has passed.** | n/a | The buttons are disabled after the deadline. | No action is possible on this request. |

## Next steps

- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Enforcement actions](../reference/enforcement-actions.md)
- [Approvals](README.md)
