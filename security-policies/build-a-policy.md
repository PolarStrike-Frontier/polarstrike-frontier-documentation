---
description: "Build a Security Policy part by part: the traffic it is for, rules, checks, sensitive data, models, tools, containment and what callers read."
tags: [Frontier, Security Policies]
publishedAt: "2026-12-12"
updatedAt: "2026-12-13"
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
3. Under **Starts from**, choose the one closest to what you need. You can change everything afterwards.
4. Under **Apps**, choose the [Connected Apps](../connected-apps/README.md) it decides for. Leave it empty for every app.
5. Under **Runs on**, keep **Every Node Policy**, or choose some. See [Choose where a policy runs](choose-where-a-policy-runs.md).
6. Select **Create policy**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-new.webp" alt="The New security policy sheet with the name, the ready policies to start from, the apps, and where the policy runs"></picture><figcaption><p>New security policy</p></figcaption></figure>

1. **Recommended** suits most apps. **Watch only** has the same settings and stops nothing, to get to know an app first.
2. **Strict**, **Customer-facing assistant**, **Internal assistant**, **Coding assistant** and **Assistant with tools** are made for one kind of use each. The text below each says how it differs.
3. **A copy of another policy** takes its traffic, its rules and what it does.

The policy opens as a draft at the top of the list. No gateway uses it until you [publish it](publish-a-policy.md).

## Read the pipeline

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-builder-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-builder.webp" alt="The builder of a Security Policy with the bar that holds the views, the save state and the Try it button, the traffic and request blocks of the pipeline, and the side panel with the last 24 hours and the ready rules"></picture><figcaption><p>A Security Policy in the builder</p></figcaption></figure>

1. **Builder** and **Code** are two views of the same policy. A change in one is a change in the other. **Activity**, **Runs on** and **Versions** show [what it decided](read-what-a-policy-decided.md), [where it runs](choose-where-a-policy-runs.md) and [what was published](publish-a-policy.md#use-the-versions).
2. The save state says whether your draft is stored. Every change is saved by itself, and the arrows next to it undo and redo.
3. **Try it** runs the policy on a sample. See [Try a policy](try-a-policy.md).
4. **Publish** puts the draft in force. See [Publish a policy](publish-a-policy.md).
5. The blocks stand in the order a request meets them, and the arrows show its way. Each block says what it does now.
6. Select **Rules**, **Checks** or **Sensitive data** to open its table under the row, and change it there. Every other block opens its settings at the side.

A panel beside the pipeline lists what is wrong, what happened in the last 24 hours, and **Ready rules** to add. On a small window it stands below the pipeline.

The stages stand in the order a request meets them:

| Stage | Part | What it decides |
| --- | --- | --- |
| **Traffic** | **Applies to** | Which traffic the policy is for, and whether it enforces or only observes. |
| **Request** | **Rules**, **Checks** with **Trusted text**, **Sensitive data** | What happens to a question before the model reads it. |
| **Model and tools** | **Model** | Which models may be used, how long an answer may be, and how much each caller may ask for. |
| | **Tools** | Which tools the model may use, and which need a person. |
| **Response** | **Rules**, **Checks**, **Sensitive data** | What happens to an answer before the caller reads it. |
| **The whole conversation** | **Containment** | When a whole conversation is stopped. |
| | **What callers read** | What a caller gets when the policy answers in place of the model. |

Select a block again to close it. Press Esc, or close the panel, to leave the settings at the side. A block with a mistake is marked, and the panel on the right names every mistake. Select one to go there.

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

Which gateways read the policy is not part of the draft. See [Choose where a policy runs](choose-where-a-policy-runs.md).

## Add rules

Rules are for what the checks cannot know: which app may use a model, where requests may come from, what must never be asked. Select **Add rule** in **Request** or in **Response** to start with a blank rule, or open **Rules** and choose a ready one there. You can also drag one from **Ready rules** at the side: hold it over **Rules** to open the table, and drop it in its place.

Select **Rules** to see all of them. The table says for each rule when it applies, what it does, and how often it had a say in the last 24 hours. The switch in the row keeps a rule without using it. Select a rule to open it.

Give the rule a **Name**, which is shown as the reason of a decision. **Ends by itself** stops an exception at a time you set, so it does not stay for ever. Then add conditions under **When**, and choose what happens under **Then**.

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

A check looks for one kind of attack. The engine also says how sure it is, so each check has an action for **Sure**, **Fairly sure** and **Unsure**. Select **Checks** and change them in the table.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-checks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-checks.webp" alt="The Checks table of the Request stage with a switch for each check, an action for sure, fairly sure and unsure, and how often it was found"></picture><figcaption><p>Request checks</p></figcaption></figure>

1. The switch turns a check on or off.
2. The three actions say what happens when the engine is sure, fairly sure, or only suspects something.
3. **24 hours** counts how often the check found something, whatever the policy made of it.

**Trusted text**, the last line of **Checks** in **Request**, holds text your own app adds to every request, such as its system prompt. The checks skip it and look at everything else. Use at least 12 characters, so an attack cannot hide behind it.

[Checks](../reference/enforcement-actions.md#checks) explains each one. To make a check find attacks on your own apps, add to the [Detection Library](../detection-library/README.md).

## Handle sensitive data

**Sensitive data** in **Request** handles questions, and in **Response** answers. Select it to open its table.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-data-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-data.webp" alt="The Sensitive data table of the Request stage with an action for each group, how values are hidden, and the exceptions below"></picture><figcaption><p>Data in the request</p></figcaption></figure>

1. A group sets one action for many kinds of data at once: **Every secret**, **All personal data** or **Every kind you defined**.
2. **Add exception** handles one kind of data apart from its group, for example place names that your questions are full of. The bin in its row puts it back to its group.
3. **Hidden** appears with the action **Hide values**. A value is replaced **With a label, [EMAIL]**, or hidden **But the last four** characters. In a request it can also be hidden **From the model only**: the model works with a stand-in, and the caller still reads the real value in the answer.
4. **From** lets single values pass, up to the number you set. With 10, one phone number is fine and a list of customers is not.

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
| **It does more when it is less sure.** | A check does more for **Unsure** than for **Sure**. | This is only a warning. Check that the actions are not mixed up. |
| **The model has answered already** in a message about an action | The action cannot be used on an answer. | Choose **Block**, **Quarantine**, **Ask a person**, **Send reply** or **Record**. |

## Next steps

- [Try a policy](try-a-policy.md)
- [Publish a policy](publish-a-policy.md)
- [Actions, checks and conditions](../reference/enforcement-actions.md)
