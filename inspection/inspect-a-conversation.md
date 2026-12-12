---
description: "Watch a conversation between an app and a model as it happens, read why each exchange was decided as it was, teach the engine, and keep the conversation for replay."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Read a conversation live

The page of a conversation shows everything that is said in it, in the order it happens: the question, the instructions and documents the app added, the decision of the gateway, the tools the model calls, and the answer while it is written.

| You want to | Read |
| --- | --- |
| Read along | [Watch the conversation](#watch-the-conversation) |
| Understand what the page shows | [Read the conversation](#read-the-conversation) |
| Tell the engine it was wrong, or missed an attack | [Teach the engine](#teach-the-engine) |
| Keep the conversation, or play it again | [Keep and replay](#keep-and-replay) |
| Take it with you | [Download it](#download-it) |

Open **AI Firewall**, then **Inspection**, and select a conversation.

## Watch the conversation

The texts of a conversation stay on the gateway until a person watches it. Select **Watch** to read along. The last exchanges the gateway still has come first, and then everything new, word for word as it is written.

**Stop watching** is in the menu of the page. The conversation goes on either way, and the caller notices nothing.

{% hint style="info" %}
You read what people say to a model. Who watched a conversation, and when, is recorded.
{% endhint %}

## Read the conversation

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation.webp" alt="A watched conversation with its state and the Contain button, the exchanges with the decision beside each, and the panel with its risk, who takes part, when, what was decided and what was found"></picture><figcaption><p>A conversation, watched live</p></figcaption></figure>

1. The badge says how the conversation is treated.
2. **Contain** stops it. See [Contain or release a conversation](contain-a-conversation.md).
3. **Search this conversation** finds a word and steps from one place to the next.
4. **Hold still** stops the page from moving while you read. **Replay** plays the exchanges again.
5. **Risk** shows what has built up, which step of the policy that has reached, the next step, and the risk of each exchange over time.
6. **Who** names the app, the gateway and the model. **When** says how long it goes on, and how fast the model answers.

Further down, **What was decided** and **What was found** add up the exchanges. Select something that was found to go to the place in the conversation.

On a small window the panel is folded above the exchanges. Select **Show details** to open it.

An exchange is one question with everything that led to its answer:

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-exchange-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-exchange.webp" alt="One exchange of a conversation with its number, time and model, the decision and its risk, the question, a tool call and the answer, and the reasons beside them"></picture><figcaption><p>One exchange</p></figcaption></figure>

1. The first line says when it was, which model answered and how long that took.
2. The badge says what was decided, and the meter how risky the exchange was.
3. **Question** is what the person asked. Values a policy hid are marked in the text.
4. **Tool call** names the tool the model calls and what it sends to it.
5. **Answer** is what the caller got. **Gateway** stands there when a policy answered in place of the model.
6. The notes beside the texts say what was decided, because of what, which values were hidden, and which Security Policy decided. Select the policy to open it.

**System prompt**, **Document** and **Tools offered** show what the app added to the question. **Not delivered** shows an answer the model wrote and the caller did not get, because a policy stopped it.

## Teach the engine

When an attack got through, or a harmless question was taken for one, say so. Open the menu of the question.

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-teach-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-teach.webp" alt="The Mark as an attack sheet with the text of the attack and its kind"></picture><figcaption><p>Mark as an attack</p></figcaption></figure>

1. **What it sounds like** holds the question. Leave only the part that matters: a short text finds more.
2. **What it is** names the kind of attack.
3. **Mark as an attack** saves it.

The text becomes an example in the [Detection Library](../detection-library/README.md), in an entry called **Marked in Inspection**. Every gateway finds it, and texts that mean the same, within a second or two. You can change or turn off the entry there like any other.

**Mark as safe** is for a question that was stopped by mistake. Leave the part that was taken for an attack. It goes into the draft of the Security Policy that decided, and its checks skip exactly these words once you [publish the draft](../security-policies/publish-a-policy.md). Sensitive data in them is handled as before. Use at least 12 characters, so an attack cannot hide behind them.

## Keep and replay

Open the menu of the page and select **Keep for replay**. The conversation then stays under **Inspection**, **Kept** until somebody deletes it, also when its gateway is gone.

<figure><picture><source srcset="../.gitbook/assets/frontier-conversation-replay-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-conversation-replay.webp" alt="A kept conversation while it is played again, with the bar that holds the play button, the place in the replay and the speed"></picture><figcaption><p>A kept conversation, played again</p></figcaption></figure>

1. **Replay** starts it. Questions and answers appear in the order and the rhythm they had.
2. The slider jumps to any moment.
3. **Speed** plays it faster.
4. **End replay** shows the whole conversation again.

## Download it

The menu of the page holds **Download as text**, for people, and **Download as JSON**, for another tool. Both hold the whole conversation as you see it. **See its decisions** opens the decisions of the conversation in Atlas Discover.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a conversation | `alerts:read` |
| Watch it, keep it | `alerts:manage` |
| Mark a question as an attack | `policies:create`, `policies:update` and `policies:activate` |
| Mark a question as safe | `policies:update` |
| See its decisions in Discover | `discover:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nobody watches this conversation** | The gateway keeps the texts to itself until a person watches. | Select **Watch**. |
| **This is not live** | You read what is there, and new exchanges are not shown. | Select **Watch** to read along. |
| **Waiting for the next message** | Nothing was said since you started to watch. | Wait. The next question shows the moment the gateway gets it. |
| **It is not known whether the gateway got the command** | The connection was lost while a command was on its way. | Select **Ask again** to find out, or **Take it back**. |

## Next steps

- [Contain or release a conversation](contain-a-conversation.md)
- [Detection Library](../detection-library/README.md)
- [Build a policy](../security-policies/build-a-policy.md)
