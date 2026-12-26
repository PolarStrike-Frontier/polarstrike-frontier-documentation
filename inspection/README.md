---
description: "Follow every conversation that passes your gateways as it happens, read one word by word, stop one, keep one for replay, and search the marks of attacks."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Inspection

**Inspection** is a wiretap on your AI traffic. It shows every conversation that passes your gateways the moment something happens in it: who talks, how risky it is, what was found and whether it was stopped. Open one to read it live, question by question, with the decision of the gateway in between.

| You want to | Read |
| --- | --- |
| See what is going on now | [Follow the conversations](#follow-the-conversations) |
| Read one conversation as it happens | [Read a conversation live](inspect-a-conversation.md) |
| Stop a conversation, or let one go on | [Contain or release a conversation](contain-a-conversation.md) |
| Open a conversation you kept | [Open a kept conversation](#open-a-kept-conversation) |
| Share the mark of an attack | [Publish an AI indicator](promote-an-ai-ioc.md) |

Open **AI Firewall**, then **Inspection**.

## Follow the conversations

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-live-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-live.webp" alt="The Live view of Inspection with the four views, the filters, the live sign, the Hold still button and the conversations with their app, gateway, state, risk and what was found"></picture><figcaption><p>Inspection, Live</p></figcaption></figure>

1. **Live**, **Contained**, **Kept** and **AI indicators** are the four views.
2. **Search conversations** and the filters **Gateway**, **App**, **Risk** and **State** narrow the list. New conversations that fit still appear by themselves.
3. **Live** says that you see what happens now. When the connection is lost, it says so and connects again by itself.
4. **Hold still** stops the list from moving while you read it. **Follow again** goes on.
5. **State** says how the conversation is treated. See the table below.
6. **Highest risk** is the risk of its riskiest exchange, from 0 to 100. **Built up**, under it, is the risk of the whole conversation, which decides when a policy contains it.
7. **Found lately** names the checks, rules and kinds of data that had something to say.

Select a row to open the conversation. A conversation leaves **Live** when nothing happened in it for a quarter of an hour, and comes back with its next message. One that is contained or watched stays.

| State | Meaning |
| --- | --- |
| **Open** | Its requests are checked and answered as usual. |
| **Watched** | Somebody reads along. See [Read a conversation live](inspect-a-conversation.md). |
| **Contained** | Its requests are stopped, by a policy or by a person. See [Contain or release a conversation](contain-a-conversation.md). |

A conversation is called by the app it comes from, with its own name below. When one person's questions appear as many conversations, or the questions of many people as one, the app does not say which belong together. See [Keep conversations apart](../connected-apps/send-traffic.md#keep-conversations-apart).

## Open a kept conversation

The texts of a conversation are only there for a while. **Keep** on the page of a conversation keeps it. See [Keep and replay](inspect-a-conversation.md#keep-and-replay).

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-kept-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection-kept.webp" alt="The Kept view of Inspection with the search box and the kept conversations, their gateway, exchanges and when they were kept"></picture><figcaption><p>Inspection, Kept</p></figcaption></figure>

1. **Search kept conversations** finds one by its name or gateway.
2. Select a row to open the conversation and play it again.
3. Tick conversations to delete them. Their texts are gone for good.

Kept texts are encrypted where they are stored, and stay until somebody deletes them. Sensitive values are not in them. See [What is never shown](inspect-a-conversation.md#what-is-never-shown).

## Who can do what

| Action | Permission |
| --- | --- |
| See conversations, kept ones and AI indicators | `alerts:read` |
| Watch, contain, keep or delete a conversation | `alerts:manage` |
| See the conversations a policy stopped | `quarantines:read` |
| Release one of them | `quarantines:manage` |
| Publish an AI indicator | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No conversations yet** | No app has talked to a model through a gateway. | Check that the app sends its requests to the gateway. See [Send an app's traffic through a gateway](../connected-apps/send-traffic.md). |
| **No conversation fits** | The filters leave nothing. | Select **Show all conversations**. |
| **Connection lost, trying again** | Your browser cannot reach the Control Plane. | Wait. The list goes on by itself once the connection is back. |
| **No app** in place of a name | The requests do not say which app they come from. | Give the app a key of its own, or let it send its name. See [Say which app is calling](../connected-apps/send-traffic.md#say-which-app-is-calling). |

## Next steps

- [Read a conversation live](inspect-a-conversation.md)
- [Contain or release a conversation](contain-a-conversation.md)
- [Security Policies](../security-policies/README.md)
