---
description: "Stop a conversation yourself, see the ones a Security Policy stopped, and let one go on again."
tags: [Frontier, Inspection, Containment]
publishedAt: "2026-12-12"
updatedAt: "2026-12-25"
---

# Contain or release a conversation

A contained conversation is stopped as a whole. The gateway no longer asks the model for it, whatever the next question is. Two things contain a conversation:

- **A policy**, when its risk adds up or when a request in it was blocked. You set this under [Containment](../security-policies/build-a-policy.md#contain-conversations). It ends by itself after the time the policy gives, or when a person releases it.
- **A person**, on the page of the conversation. It lasts until a person releases it.

| You want to | Read |
| --- | --- |
| Stop a conversation now | [Contain a conversation](#contain-a-conversation) |
| See what policies stopped | [See the contained conversations](#see-the-contained-conversations) |
| Let a conversation go on | [Release a conversation](#release-a-conversation) |

## Contain a conversation

1. Open **AI Firewall**, then **Inspection**, and select the conversation under **Live**.
2. Select **Contain**, then confirm.

The gateway refuses every further request in it at once. The caller reads the answer that your Security Policy sets for a blocked request.

## See the contained conversations

Open **Inspection**, then **Contained**. It lists the conversations that a policy stopped, on every gateway.

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-contained-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-contained.webp" alt="The Contained view of Inspection with the conversations that a policy stopped, why each was stopped, what every further request gets, the risk, and until when"></picture><figcaption><p>Inspection, Contained</p></figcaption></figure>

1. **Why** says what stopped it, for example a blocked request or a risk that added up.
2. **Found** names the checks that had something to say.
3. **Every request** is what each further request in it gets.
4. **Highest risk** is the risk of its riskiest exchange, and **Built up** the risk of the whole conversation.
5. **Contained** says since when, and when it ends by itself.
6. Select a row for its menu: **See its decisions** opens them in Atlas Discover, and **Release** lets the conversation go on.

## Release a conversation

Select the row under **Contained**, then **Release**, and confirm. Or open the conversation and select **Release** there. The conversation goes on at once, on every gateway, and also on one that was not running at that moment. Its risk starts again from zero, and the policy can contain it again.

When two people decide about the same conversation, the later decision counts.

A conversation without a message for 30 days is forgotten, with its risk. One that is still contained or blocked stays until it ends or a person releases it.

Release a conversation when the questions in it were harmless. If a check was wrong about them, mark them as safe first, or it happens again. See [Teach the engine](inspect-a-conversation.md#teach-the-engine).

## Who can do what

| Action | Permission |
| --- | --- |
| Contain a conversation, release one that a person contained | `alerts:manage` |
| See the conversations a policy stopped | `quarantines:read` |
| Release one of them | `quarantines:manage` |

Who contained or released a conversation, and when, is recorded.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| There is no **Contained** view | You may not see the contained conversations. | Ask an administrator for **Quarantines Read**. |
| A conversation is contained again right after you released it | Its next request was stopped for the same reason. | Change the check, or the steps under **Containment**, in the policy. |
| A conversation that is contained on one gateway goes on at another | Each gateway keeps the state of its own conversations, and the other one knew this conversation already. | Set **Conversation state** to **In the Control Plane** in the Node Policy. See [Set up a gateway and its engine](../runtime-configuration/configure-gateway-and-engine.md#conversations). |

## Next steps

- [Read a conversation live](inspect-a-conversation.md)
- [Containment in a policy](../security-policies/build-a-policy.md#contain-conversations)
- [Approvals](../approvals/README.md)
