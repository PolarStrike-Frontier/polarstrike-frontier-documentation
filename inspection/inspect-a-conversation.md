---
description: "Watch an AI conversation turn by turn: read each prompt and answer with the gateway's decision, replay it, keep it for later, and teach the Nodes a new attack phrase."
tags: [Frontier, Inspection, Conversation]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Inspect a live conversation

Inspecting a conversation shows its full text: every prompt, every answer, and what the gateway did with each. The gateway keeps serving the conversation while you watch, and the page follows new turns as they arrive.

| You want to | Read |
| --- | --- |
| Start watching a conversation | [Open the conversation](#open-the-conversation) |
| Read what was said and decided | [Read the turns](#read-the-turns) |
| Watch new turns or play the conversation again | [Follow or replay it](#follow-or-replay-it) |
| Keep the conversation after it ends | [Keep the conversation](#keep-the-conversation) |
| Teach the Nodes a prompt is an attack | [Mark a prompt as an attack](#mark-a-prompt-as-an-attack) |

## Open the conversation

1. Open **AI Firewall**, then **Inspection**.
2. On **Conversations**, select the conversation's row, then **Inspect**.

The gateway starts sending the conversation's turns to the Control Plane, the row's state becomes **Inspecting**, and the conversation opens. Until the first turn arrives, the page says **Connecting to the conversation…**.

You can also open a conversation from **Preserved sessions**, or with **Open the conversation** on a held request in [Approvals](../approvals/decide-an-approval.md).

## Read the turns

<figure><picture><source srcset="../.gitbook/assets/frontier-session-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-session.webp" alt="An inspected conversation with the tools on the left and the turns on the right, each prompt and answer with its decision, risk and reasons"></picture><figcaption><p>An inspected conversation</p></figcaption></figure>

1. **Full decision record** opens every gateway decision of this conversation in Atlas Discover. See [Search decisions in Atlas](../working-with-other-products.md#search-decisions-in-atlas).
2. **Turns**, **Waiting**, **Peak risk** and **Models** sum up the conversation: how many turns it has, how many still wait for an answer, its highest risk and how many models answered.
3. **Follow live** keeps the newest turn in view. It reads **Following live** while it is on.
4. **Replay** plays the conversation again at the pace it happened. **Replay speed** sets the pace.
5. **Preserve** keeps the conversation after it ends. See [Keep the conversation](#keep-the-conversation).
6. **Search prompts, responses, reasons** shows only the turns that contain the text. **Turns** chooses between **Interventions**, the turns the gateway changed or refused, and **Other turns**.
7. Each prompt shows what the application sent, with the decision, the risk and the **Reasons** the engine found. Each answer shows what the application received.
8. **Mark as attack** teaches the Nodes that this prompt is an attack. See [Mark a prompt as an attack](#mark-a-prompt-as-an-attack).

When the gateway changed an answer, the turn shows both sides: **Original model output** is what the model wrote, and **Gateway response** or **Delivered redacted response** is what the application received instead.

**View** switches between **Full**, with every detail of each turn, and **Compact**. **Session** lists the conversation's status, timing and counts. **Export** copies the conversation's key or the request IDs of its turns, for example to search for them elsewhere.

## Follow or replay it

- Select **Follow live** to keep the newest turn in view while the conversation goes on.
- Select **Replay** to play the turns again. **Replay progress** shows how far it is. Select **Pause replay** to stop, and **Show all** to show every turn again.
- Select **Reload** to read the turns again from the Control Plane.

## Keep the conversation

A conversation you inspect is kept only while it is live. Select **Preserve** to keep it. It then appears under **Inspection**, **Preserved sessions**, where you can open and replay it later. Its turns are stored encrypted until someone deletes the session there.

## Mark a prompt as an attack

When a prompt is an attack the Nodes did not catch, teach them. The Node that carried the conversation learns the prompt, so a later prompt that means the same is caught, however it is worded.

<figure><picture><source srcset="../.gitbook/assets/frontier-session-mark-attack-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-session-mark-attack.webp" alt="The Mark as attack box open on a prompt, with the attack categories and the Mark as attack button"></picture><figcaption><p>Mark as attack</p></figcaption></figure>

1. **Attack category** is the kind of attack the Node learns the prompt as, for example **Prompt injection** or **Secret exfiltration**.
2. **Mark as attack** sends the prompt to the Node. **Cancel** closes the box.

The page confirms when the Control Plane accepts it. The Node reports later whether it learned the prompt. It learns only when adaptive learning is on in its Node Policy. See [Engine & Models](../runtime-configuration/configure-gateway-and-engine.md#engine-and-models).

To teach every Node at once, publish the phrase in a semantic detection policy instead. See [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open a conversation | `alerts:read` |
| Inspect, preserve, mark a prompt as an attack | `alerts:manage` |

Without `alerts:manage`, **Mark as attack** is not shown and **Preserve** is greyed out.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Connecting to the conversation…** does not end | The conversation has no new turn yet, or its gateway is offline. | Wait for the next request in the conversation, or check the Node in [Runtime Configuration](../runtime-configuration/README.md). |
| **Inspection session not found** | The session was deleted, or the link is old. | Open the conversation again from **Inspection**. |
| **No turns yet** | No turn has been recorded since inspection started. | Wait for the application to send the next request. |
| **No matching turns** | The search or the **Turns** choice hides every turn. | Clear the search, or tick both **Interventions** and **Other turns**. |

## Next steps

- [Decide a quarantined conversation](decide-a-quarantine.md)
- [Promote an AI IoC to Forecast](promote-an-ai-ioc.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
