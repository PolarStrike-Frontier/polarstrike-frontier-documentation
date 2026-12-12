---
description: "Build a Security Policy block by block: the traffic it is for, rules, checks, sensitive data, models, tools, containment and what callers read."
tags: [Frontier, Security Policies]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Build a policy

The builder shows a policy as the way a request takes: who it is for, what happens to the question, which model and tools may be used, what happens to the answer, and when the whole conversation is stopped. Select a block to change it. The text of each block says in plain words what it does now.

| You want to | Read |
| --- | --- |
| Start a new policy | [Create the policy](#create-the-policy) |
| Find your way around the builder | [Read the pipeline](#read-the-pipeline) |
| Say which traffic the policy is for | [Choose the traffic](#choose-the-traffic) |
| Decide by app, model, network, text or tool | [Add rules](#add-rules) |
| Decide what happens to attacks | [Set the checks](#set-the-checks) |
| Hide or refuse sensitive values | [Handle sensitive data](#handle-sensitive-data) |
| Limit models, tokens and tools | [Limit models and tools](#limit-models-and-tools) |
| Stop a conversation that behaves badly | [Contain conversations](#contain-conversations) |
| Write what callers read | [Write the replies](#write-the-replies) |

## Create the policy

1. Open **AI Firewall**, then **Security Policies**, and select **New policy**.
2. Enter a **Name**. It is shown with every decision the policy makes. **Description** is for what the policy is for and who looks after it.
3. Under **Starts from**, keep **The recommended policy**, which already catches the common attacks, or start from a copy of another policy.
4. Select **Create policy**.

The policy opens as a draft at the top of the list. No gateway uses it until you [publish it](publish-a-policy.md).

## Read the pipeline

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-builder-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-builder.webp" alt="The builder of a Security Policy with the bar that holds the views, the save state and the Try it button, and the first blocks of the pipeline"></picture><figcaption><p>A Security Policy in the builder</p></figcaption></figure>

1. **Builder**, **Code** and **Versions** are three views of the same policy. A change in one is a change in the others.
2. The save state says whether your draft is stored. Every change is saved by itself, and the arrows next to it undo and redo.
3. **Try it** runs the policy on a sample. See [Try a policy](try-a-policy.md).
4. **Publish** puts the draft in force. See [Publish a policy](publish-a-policy.md).
5. Each block says what it does now. Select one to change it.
6. A block in **Request** holds its rules one by one. Select a rule to open it, or **Add rule** to write one.

The blocks stand in the order a request meets them:

| Block | What it decides |
| --- | --- |
| **Applies to** | Which traffic the policy is for, and whether it enforces or only observes. |
| **Request** | What happens to a question before the model reads it: **Rules**, **Checks** and **Sensitive data**. |
| **Model** | Which models may be used, how long an answer may be, and how much each caller may ask for. |
| **Tools** | Which tools the model may use, and which need a person. |
| **Response** | What happens to an answer before the caller reads it: **Rules**, **Checks** and **Sensitive data**. |
| **Containment** | When a whole conversation is stopped. |
| **What callers read** | The message a caller gets when the policy answers in place of the model. |

A block opens in a panel at the side. Press Esc, or close the panel, to go back to the pipeline. A block with a mistake is marked, and the panel says what is wrong next to the field.

## Choose the traffic

Open **Applies to**.

**Mode** is **Enforce**, which does what the policy decides, or **Observe**, which only records what it would have done. Start a strict policy in **Observe**, read its decisions for a few days, then switch it to **Enforce**.

Under **Traffic**, fill in what a request must fit. It must fit every field you fill in. A field you leave empty fits everything, and `*` stands for any text.

| Field | Holds | Example |
| --- | --- | --- |
| **Apps** | [Connected Apps](../connected-apps/README.md). | Support Assistant |
| **Models** | The models callers ask for. | `gpt-4*` |
| **Request paths** | The addresses callers use on the gateway. | `/v1/chat/*` |
| **Callers** | The people or services the apps name. | `support-*` |
| **Networks** | Where requests come from: a range or one address. | `10.0.0.0/8` |
| **Gateways** | The gateway Nodes that apply the policy. | |

## Add rules

Rules are for what the checks cannot know: which app may use a model, where requests may come from, what must never be asked. Open **Rules** in **Request** or in **Response** and add one.

Give the rule a **Name**, which is shown as the reason of a decision. The switch below it keeps a rule without using it. Then add conditions under **When**, and choose what happens under **Then**.

The conditions come in three groups. All under **All of these hold** must be true, one under **At least one of these holds** is enough, and one under **None of these holds** stops the rule. Without conditions the rule always applies.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-rule-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-rule.webp" alt="A rule open in the side panel with the sentence that says what it does, its action, the model it sends a request to, and the Keep checking switch"></picture><figcaption><p>A rule of a Security Policy</p></figcaption></figure>

1. The top of the panel says in words what the rule does. Read it to check your conditions.
2. **Action** is what happens when it applies. See [Actions](../reference/enforcement-actions.md#actions).
3. **Send it to another model** asks another model than the caller named, for example a smaller one for long conversations.
4. **Use another route** sends the request to another route of the gateway, for example to a model you host yourself.
5. **Keep checking** lets the rules below and the checks decide as well. The strictest answer then wins.

A rule that answers in place of the model has a **Message** as well, which is what the caller reads.

Rules are read from the top, and the first one that applies has the last word, unless **Keep checking** is on. Drag rules to order them. [Conditions](../reference/enforcement-actions.md#conditions) lists everything a rule can look at.

## Set the checks

A check looks for one kind of attack. The engine also says how sure it is, so each check has an action for **High**, **Medium** and **Low**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-checks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-checks.webp" alt="The Request checks panel with a switch for each check and an action for high, medium and low"></picture><figcaption><p>Request checks</p></figcaption></figure>

1. The switch turns a check on or off.
2. The three actions say what happens when the engine is sure, fairly sure, or only suspects something.

**Trusted text**, below the checks, holds text your own app adds to every request, such as its system prompt. The checks skip it and look at everything else. Use at least 12 characters, so an attack cannot hide behind it.

[Checks](../reference/enforcement-actions.md#checks) explains each one. To make a check find attacks on your own apps, add to the [Detection Library](../detection-library/README.md).

## Handle sensitive data

Open **Sensitive data** in **Request** for questions, or in **Response** for answers.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-data-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-data.webp" alt="The Data in the request panel with an action for each group and the exceptions below"></picture><figcaption><p>Data in the request</p></figcaption></figure>

1. A group sets one action for many kinds of data at once: **Every secret**, **All personal data** or **Every kind you defined**.
2. **Exceptions** handle one kind of data apart from its group, for example place names that your questions are full of.
3. **How to hide it** appears with the action **Hide values**. A value is replaced **With a label, such as [EMAIL]**, or shown as **All but the last four characters**. In a request it can also be hidden **From the model only, back in the answer**: the model works with a stand-in, and the caller still reads the real value.
4. **From this many values on** lets single values pass. With 10, one phone number is fine and a list of customers is not.

Data only you have, such as employee numbers, is described under [Data Types](../data-types/README.md).

## Limit models and tools

Open **Model**:

| Field | What it does |
| --- | --- |
| **Only these**, **Never these** | Which models may be used. `gpt-4*` covers every model whose name starts with gpt-4. |
| **Longest answer** | A longer answer is asked for shorter. |
| **Requests**, **Tokens** | How many each caller may use in a minute. |

Which provider serves a model is set by the routes of the gateway. See [Route models to their providers](../runtime-configuration/route-to-models.md).

Open **Tools**:

| Field | What it does |
| --- | --- |
| **Only these**, **Never these** | Which tools the model may use. The gateway takes a refused tool out of the request, and stops a call of it in the answer. |
| **A person approves** | A call of these tools waits in [Approvals](../approvals/README.md) until somebody decides. |
| **Write to memory** | Tools that store what they are given. Content that hides what it is never reaches them. |
| **Check what is sent to a tool** | Runs the checks on the values the model gives a tool. |
| **Stop risky plans** | Stops an answer that reads data with one tool and sends it out with another. |
| **Calls in one answer**, **Most data sent to a tool** | How many calls an answer may make, and how much one may send. |

## Contain conversations

An attacker rarely stops after one try. Every decision adds to the risk of its conversation, and past a step the action holds for everything the conversation sends, whatever it asks.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-containment-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-containment.webp" alt="The Containment panel with two steps, the switch to contain at the first block, and the release settings"></picture><figcaption><p>Containment</p></figcaption></figure>

1. **Steps** pair a risk with an action. Each step needs more risk than the one before it and does more. Most policies slow down first, then quarantine.
2. **Contain at the first block** goes straight to the last step as soon as one request is blocked.
3. **Release by itself** lets the conversation go on after a while. Without it, a person has to release it. See [Contain or release a conversation](../inspection/contain-a-conversation.md).
4. **Forget old risk** halves the risk of a conversation that behaves, so a long and honest one is not stopped in the end.

Containment needs to know which requests belong together. Let your app [name its conversations](../connected-apps/send-traffic.md#keep-conversations-apart).

## Write the replies

Open **What callers read** to write the message a caller gets when the policy answers in place of the model. Each action can have its own. **Send it as an answer** shapes it as if the model had written it, for apps that show errors badly.

**Refused after** says how long a request waits in [Approvals](../approvals/README.md) before it is refused.

## Who can do what

| Action | Permission |
| --- | --- |
| Create or copy a policy | `policies:create` |
| Change a draft | `policies:update` |
| Publish it | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Somebody else changed this policy** | A colleague saved the same policy while you worked on it. | Select **Take their version** and lose your last changes, or **Keep mine** and save yours over it. |
| **An earlier rule always applies, so this one never does.** | A rule above has no conditions and no **Keep checking**. | Move the rule up, or add a condition to the one above it. |
| **It does more when it is less sure.** | A check does more for **Low** than for **High**. | This is only a warning. Check that the actions are not mixed up. |
| **The model has answered already** in a message about an action | The action cannot be used on an answer. | Choose **Block**, **Quarantine**, **Ask a person**, **Send reply** or **Record**. |

## Next steps

- [Try a policy](try-a-policy.md)
- [Publish a policy](publish-a-policy.md)
- [Actions, checks and conditions](../reference/enforcement-actions.md)
