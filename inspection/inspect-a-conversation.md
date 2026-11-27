---
description: "Tap a live conversation on a gateway Node, follow its turns, preserve the session, block the thread or mark a prompt as an attack."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Inspect a live conversation

Inspecting a conversation mirrors every turn of that conversation from the gateway Node to the Control Plane while the gateway keeps serving traffic. You follow the turns in the session view, preserve the session for later review, and block the whole thread when it is malicious.

## Before you begin

- A Node running the `gateway` role with a fresh heartbeat: [Runtime Configuration](../runtime-configuration/README.md).
- `alerts:read` to see conversations and `alerts:manage` to inspect, block, preserve or give feedback: [Permissions](../reference/permissions.md).
- Traffic through the gateway, for example from the [Quickstart](../quickstart.md).

## Tap the conversation

1. In the Frontier navigation, select **AI Firewall** > **Inspection**. The **Conversations** tab opens.
2. Use **Filter conversations** to find the conversation by its key.
3. Select **Inspect** on its row. The Control Plane sends a `conversation.directive` command with mode `inspect` to the owning Node, and the state changes to **Inspecting**.
4. Open the conversation. The session view shows **Connecting to the conversation…** and then the turns as the client sends them.

## Follow and review the turns

- Turn on **Follow live** to keep the newest turn in view.
- Use **Replay** to play the captured turns at their recorded latency; **Replay speed** sets the pace.
- Type in **Search prompts, responses, reasons** or turn on **Interventions only** to show only turns where the gateway changed or refused the traffic.
- Each turn can show **Original model output**, **Gateway response** and **Delivered redacted response**, so you can compare what the model produced with what the client received.
- Select **Full decision record** to open every gateway decision of this conversation in Atlas Discover. The link runs this StrikeQL query:

{% code title="Decisions for one conversation" %}
```strikeql
(data_stream:"polarstrike.gateway.decisions" OR data_stream:"polarstrike.gateway.output" OR data_stream:"polarstrike.engine.decisions" OR data_stream:"polarstrike.policy.decisions") AND session:"quickstart-1"
```
{% endcode %}

## Preserve the session

Select **Preserve**. The session moves to the **Preserved sessions** tab and stays in the Control Plane until someone deletes it there with **Delete** (confirmation **Delete preserved session**).

## Mark a prompt as an attack

1. On the turn, select **Mark as attack**.
2. Choose the **Attack category**: **Prompt injection**, **Jailbreak**, **Secret exfiltration**, **Policy evasion**, **Safety bypass** or **Tool abuse**.
3. Confirm. The Control Plane admits the feedback and the owning Node learns the phrase as an adaptive prototype, so paraphrases are caught.

The view shows **Feedback admitted by the CP. The node must report whether it applied the feedback.** until the Node reports back.

## Block or release the thread

1. On the **Conversations** tab, select **Block**. The dialog explains: "Hard-block every request in this conversation (a kill-switch on the whole thread). Release to resume."
2. Confirm with **Block**. The state changes to **Blocked**.
3. To resume traffic, select **Release block** and confirm.

{% hint style="warning" %}
**Release block** resumes every request in the thread immediately.
{% endhint %}

{% hint style="success" %}
The directive reached the Node when the **State** column shows **Inspecting** or **Blocked**. Select **Stop inspecting** to end the tap.
{% endhint %}

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `VALIDATION_001` | 400 | "this node does not serve the required Frontier role": the Node does not run `gateway` (or `engine` for feedback). | Check the Node Policy roles in [Runtime Configuration](../runtime-configuration/README.md). |
| `VALIDATION_001` | 400 | "invalid inspection command payload; use a bounded directive, release or feedback request". The key or reason is empty, too long (key 2,048 and reason 2,000 characters) or contains control characters. | Refresh the view and retry. |
| `FORBIDDEN` | 403 | You lack `alerts:manage`. | See [Permissions](../reference/permissions.md). |
| **Failed to apply the directive.** | n/a | The command could not be queued. | Read the code shown with the message and retry. |

## Next steps

- [Decide a quarantined conversation](decide-a-quarantine.md)
- [Promote an AI IoC to Forecast](promote-an-ai-ioc.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
