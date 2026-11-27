---
description: "Review a conversation the behavioral kill-switch tripped and release it when it is benign."
tags: [Frontier, Inspection, Quarantine]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Decide a quarantined conversation

When the cumulative risk of a conversation crosses the **Cumulative risk threshold** of its Node Policy, the gateway trips the conversation and holds it. The Node reports the hold to the Control Plane and it appears on the **Quarantines** tab until someone decides it.

## Before you begin

- `quarantines:read` to view holds and `quarantines:manage` to release them: [Permissions](../reference/permissions.md).
- A Node running the `gateway` role whose Node Policy enables the behavioral circuit: [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md).

## Review the hold

1. In the Frontier navigation, select **AI Firewall** > **Inspection**, then the **Quarantines** tab.
2. Read **Action**, **Reason** and **Recent reasons** for the hold. **Held since** shows when the trip happened; **Until** shows the expiry, or **Not set** when the Node Policy sets **Trip TTL seconds** to `0` (held until reset).
3. Open the conversation to read its turns if you need more context.

## Release a benign conversation

1. Select **Release** on the row.
2. Confirm. The dialog explains that releasing "commands the owning Node to reset the behavioral kill-switch and clears the hold so its traffic resumes."

To keep a malicious conversation blocked, leave it held. Held items with no expiry stay quarantined until someone acts.

{% hint style="info" %}
The release carries the generation and review token of the hold you read. If the hold changed since you loaded the tab, the Console asks you to "Refresh the quarantine and review its current state before releasing it."
{% endhint %}

{% hint style="success" %}
The release worked when the row leaves the **Quarantines** tab and the conversation returns to **Active** on the **Conversations** tab.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| **Failed to release the quarantine.** | n/a | The release was refused. | Read the code shown with the message. |
| `FORBIDDEN` | 403 | You lack `quarantines:manage`. | See [Permissions](../reference/permissions.md). |
| `CONFLICT` | 409 | The hold changed (new generation) since you read it. | Refresh the tab and decide again. |

## Next steps

- [Inspect a live conversation](inspect-a-conversation.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
- [Enforcement actions](../reference/enforcement-actions.md)
