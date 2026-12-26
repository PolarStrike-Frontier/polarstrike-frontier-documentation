---
description: "Watch a conversation between an app and a model as it happens, read why each exchange was decided as it was, teach the engine, and keep the conversation for replay."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Read a conversation live

The page of a conversation shows everything that is said in it, in the order it happens: the question, the instructions and documents the app added, the decision of the gateway, the tools the model calls, and the answer while it is written.

| You want to | Read |
| --- | --- |
| Read along | [Watch the conversation](#watch-the-conversation) |
| Understand what the page shows | [Read the conversation](#read-the-conversation) |
| Know what happens to card numbers, names and passwords | [What is never shown](#what-is-never-shown) |
| Tell the engine it was wrong, or missed an attack | [Teach the engine](#teach-the-engine) |
| Keep the conversation, or play it again | [Keep and replay](#keep-and-replay) |
| Take it with you | [Download it](#download-it) |

Open **AI Firewall**, then **Inspection**, and select a conversation.

## Watch the conversation

The texts of a conversation stay on the gateway until a person watches it. Select **Watch** to read along. The last exchanges the gateway still has come first, and then everything new, word for word as it is written.

**Stop watching** is in the panel on the left. The conversation goes on either way, and the user notices nothing.

{% hint style="info" %}
You read what people say to a model. Each time somebody opens a conversation or reads on in it, the audit trail records who it was and when. The same holds for a kept one.
{% endhint %}

## Read the conversation

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation.webp" alt="A watched conversation: the panel on the left with its state, its commands, the search, the map of its exchanges and its risk, and the exchanges on the right as a chat between the user, the gateway and the model"></picture><figcaption><p>A conversation, watched live</p></figcaption></figure>

The panel on the left holds everything about the conversation and what you can do with it. The chat takes the rest of the page.

1. The badge says how the conversation is treated.
2. **Contain** stops it. See [Contain or release a conversation](contain-a-conversation.md).
3. **Hold** stops the chat from moving while you read. **Follow** goes on from the newest exchange.
4. **Search this conversation** finds a word and steps from one place to the next. The button beside it leaves only what was said and what was decided.
5. **Exchanges** is a map of the whole conversation: a bar for each exchange, as high as its risk, in the colour of what the gateway did. Select a bar to go there, or use the arrow keys. The line under the bars marks the part on your screen. Select a decision under the map, such as **Block**, to see only those exchanges.
6. **Built up risk** shows how far the conversation is from the next step of the policy, and how fast the risk fades.

In a long conversation a bar stands for several exchanges and takes the colour of the gravest one, so a blocked exchange always shows.

Further down the panel, **What was found** adds up the exchanges. Select something that was found to go to its place in the chat. **Details** names the app, the gateway and the model, and says how long the conversation goes on and how fast the model answers.

On a small window the panel is folded above the chat. Select **Commands and details** to open it.

The user speaks from the right, everyone else from the left. An exchange is one question with everything that led to its answer, under a line with its number and time:

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-exchange-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-exchange.webp" alt="One exchange as a chat: the user's message on the right with a hidden card number, the gateway's decision with what it hid from the model, the model's tool call and its answer on the left"></picture><figcaption><p>One exchange</p></figcaption></figure>

1. The message on the right is from the person or the app that asked. Most apps send all earlier questions again with every new one, and only the new one shows. The commands that [teach the engine](#teach-the-engine) are on the line above it. Where the gateway let everything through, they show when you point at the exchange.
2. A hidden value shows as the name of its kind, such as **Payment card number**. See [What is never shown](#what-is-never-shown).
3. **Gateway** speaks wherever it stepped in: what it decided, how risky the exchange was, what it found, and which Security Policy decided. Select the policy to open it.
4. The tools the model calls come before its answer, with what it sends to them.
5. The model is called by its name. Under its answer stand how long it took and, when another policy than before let the exchange through, its name.
6. **Not inspected** names what nobody checked, with the reason: a file the gateway could not read, or a check whose detection model the Node lacks. See [What the gateway can read](../runtime-configuration/configure-gateway-and-engine.md#what-the-gateway-can-read).

**Added by the app** shows the system prompt, the documents, what tools returned, and the tools the model may use, once and again only when they change. A message marked **not delivered** is an answer the model wrote and the user did not get. What the user got instead stands under **Gateway**. A text that ends in **[clipped]** was longer than the page shows. The gateway checked all of it.

### What is never shown

Sensitive values are not shown in a conversation, and not kept with it. This holds for everything: the question, the answer, the documents of the app and what is sent to a tool. It holds for every policy, also for one that lets the value through to the model.

| Hidden | Shown |
| --- | --- |
| Passwords, keys and every other secret | IP addresses |
| Card and bank account numbers, patient and Medicare numbers, dates of birth, email addresses, phone numbers and the other [personal data](../data-types/README.md#data-found-without-setup) | Places and organizations |
| Names of people, when the Node has the [detection model](../detection-models/README.md) for them | |
| Your own [Data Types](../data-types/README.md) | |

When nobody looked for names, **Not inspected** says so, because they can then stand in the texts. Files themselves are not shown and not kept.

IP addresses, places and organizations are hidden too when the policy hides them. The same value has the same name in one exchange, so **Payment card number** and **Payment card number 2** are two different cards. A value you list under [Never hidden](../data-types/README.md#list-values-that-are-never-hidden) stays readable.

What the model and the user got is a different question, and the gateway answers it apart:

| You see | Meaning |
| --- | --- |
| **Hidden from the model** | The policy took the value out before the model read the question. |
| **Put back for the user** | The model wrote a stand-in, and the user got the real value in its place. |
| **Hidden from the user** | The model wrote the value, and the user did not get it. |
| Only the name of the kind in the text | The value passed as it was. Only you do not see it. |

{% hint style="info" %}
Conversations that were kept by an earlier version are cleaned the same way after the update. Names of people stay in those, because finding them needs the model on the Node. Delete a kept conversation when its names must go.
{% endhint %}

## Teach the engine

When an attack got through, or a harmless question was taken for one, say so. Select **Mark as an attack** or **Mark as safe** on the line above the exchange.

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-teach-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-teach.webp" alt="The Mark as an attack sheet with the text of the attack and its kind"></picture><figcaption><p>Mark as an attack</p></figcaption></figure>

1. **What it sounds like** holds the question. Leave only the part that matters: a short text finds more.
2. **What it is** names the kind of attack.
3. **Mark as an attack** saves it.

The text becomes an example in the [Detection Library](../detection-library/README.md), in an entry called **Marked in Inspection**. Every gateway finds it, and texts that mean the same, within a second or two. You can change or turn off the entry there like any other.

**Mark as safe** is for a question that was stopped by mistake. Leave the part that was taken for an attack. It goes into the draft of the Security Policy that decided, and its checks skip exactly these words once you [publish the draft](../security-policies/publish-a-policy.md). Sensitive data in them is handled as before. Use at least 12 characters, so an attack cannot hide behind them, and leave out the hidden values.

## Keep and replay

Select **Keep** in the panel. The conversation then stays under **Inspection**, **Kept** until somebody deletes it, also when its gateway is gone.

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-replay-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-replay.webp" alt="A kept conversation while it is played again, with the bar that holds the play button, the place in the replay and the speed"></picture><figcaption><p>A kept conversation, played again</p></figcaption></figure>

1. **Replay** starts it. Questions and answers appear in the order and the rhythm they had.
2. The slider jumps to any moment.
3. The list beside it plays it faster.
4. **End replay** shows the whole conversation again.

## Download it

**Download** in the panel holds **Download as text**, for people, and **Download as JSON**, for another tool. Both hold the whole conversation as you see it, without the hidden values. **Decisions** opens every decision of the conversation in Atlas Discover.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a conversation | `alerts:read` |
| Watch it, keep it | `alerts:manage` |
| Mark a question as an attack | `policies:create`, `policies:update` and `policies:activate` |
| Mark a question as safe | `policies:update` |
| Open its decisions in Discover | `discover:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nobody is watching** | The gateway keeps the texts to itself until a person watches. | Select **Watch**. |
| **Nobody is watching, so new exchanges stay on the gateway.** | You read what is there, and new exchanges are not shown. | Select **Watch** to read along. |
| **Waiting for the next message** | Nothing was said since you started to watch. | Wait. The next question shows the moment the gateway gets it. |
| **It is not known whether the gateway got the command** | The connection was lost while a command was on its way. | Select **Ask again** to find out, or **Take it back**. |

## Next steps

- [Contain or release a conversation](contain-a-conversation.md)
- [Detection Library](../detection-library/README.md)
- [Build a policy](../security-policies/build-a-policy.md)
