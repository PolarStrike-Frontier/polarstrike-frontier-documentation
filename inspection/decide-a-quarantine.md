---
description: "Review a conversation a Node holds because its risk crossed the limit, read why it was held, and release it when it is benign."
tags: [Frontier, Inspection, Quarantine]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Decide a quarantined conversation

A Node follows each conversation across its turns and adds up its risk. When the risk crosses the limit in its Node Policy, or a single request is hard-blocked, the Node trips the conversation and holds it: every new request in it gets the trip action. Held conversations wait under **Quarantines** until someone reviews them.

| You want to | Read |
| --- | --- |
| See which conversations are held, and why | [Review the held conversations](#review-the-held-conversations) |
| Read the decisions behind a hold | [Read the decisions](#read-the-decisions) |
| Let a benign conversation continue | [Release the conversation](#release-the-conversation) |

## Review the held conversations

Open **AI Firewall**, then **Inspection**, then **Quarantines**.

<figure><picture><source srcset="../.gitbook/assets/frontier-quarantines-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-quarantines.webp" alt="The Quarantines tab of Inspection with the held conversations, their trip action, risk, peak, reason, recent reasons, turns, the time they were held and until when"></picture><figcaption><p>Inspection, Quarantines</p></figcaption></figure>

1. **Quarantines** lists the conversations Nodes hold. The newest hold is on top.
2. **Conversation** shows the conversation's key, and under it the realm and the app it belongs to.
3. **Action** is what every new request in the conversation receives while it is held, for example **Quarantine** or **Block**. See [Enforcement actions](../reference/enforcement-actions.md).
4. **Risk** is the risk the conversation has now. **Peak** is the highest it reached, which stays even when the risk fades.
5. **Reason** says why the Node tripped the conversation, and **Recent reasons** lists the latest reasons the engine found in it.
6. **Held since** says when it was tripped. **Until** says when the hold ends by itself, or **Until reviewed** when it lasts until someone releases it.
7. Select a row to open its menu.

How long a hold lasts, and the limit that trips it, are set in the Node Policy. See [Behavioral Circuit](../runtime-configuration/configure-gateway-and-engine.md#behavioral-circuit).

## Read the decisions

<figure><picture><source srcset="../.gitbook/assets/frontier-quarantine-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-quarantine-menu.webp" alt="The row menu of a held conversation, offering View decisions and Release"></picture><figcaption><p>A held conversation's row menu</p></figcaption></figure>

1. **View decisions** opens every gateway decision of the conversation in Atlas Discover, so you can read each request that added to its risk.
2. **Release** lets the conversation continue. See [Release the conversation](#release-the-conversation).

To read the conversation's full text, inspect it from **Conversations**. See [Inspect a live conversation](inspect-a-conversation.md).

## Release the conversation

Release a conversation when its requests were benign. Leave it held when it is an attack: a hold that lasts **Until reviewed** keeps refusing it.

<figure><picture><source srcset="../.gitbook/assets/frontier-quarantine-release-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-quarantine-release.webp" alt="The confirmation to release a held conversation, saying it marks the conversation as benign so its Node stops holding it"></picture><figcaption><p>Release a held conversation</p></figcaption></figure>

1. The title names the conversation you release.
2. **Release** marks the conversation as benign. Its Node stops holding it and its traffic resumes. **Cancel** changes nothing.

The release applies to the hold exactly as you saw it. If the Node raised the risk or changed the hold after you loaded the tab, the release is refused and you are asked to review its current state. Reload the tab and decide again.

The conversation leaves **Quarantines**, and on **Conversations** its state goes back to **Active**.

## Who can do what

| Action | Permission |
| --- | --- |
| See **Quarantines** | `quarantines:read` |
| Release a conversation | `quarantines:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing is held** | No Node holds a conversation. | Nothing to do. Holds appear as Nodes report them. |
| **Reload the quarantine and review its current state before releasing it.** | The hold changed after you loaded it. | Reload the tab, read the hold again, then release it. |
| **The release is still running.** | The release of this conversation has not finished. | Wait a moment. |
| A released conversation is held again | Its next requests pushed the risk over the limit again. | Read its decisions. If it is an attack, leave it held. |

## Next steps

- [Inspect a live conversation](inspect-a-conversation.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md#behavioral-circuit)
- [Enforcement actions](../reference/enforcement-actions.md)
