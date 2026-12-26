---
description: "See which models your gateways and engines recognize attacks and sensitive data with, which version is rolled out, and which Node runs it."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-12-14"
---

# Detection Models

Signatures find what is always written the same way. For everything else the engine uses machine-learning models: one reads what a text means, others read images, speech, personal data and harmful content. **Detection Models** shows each of them, the version that is rolled out, and the Nodes that run it.

The models run on your own Nodes. No text leaves them for a check.

| You want to | Read |
| --- | --- |
| See the models and their versions | [See the models](#see-the-models) |
| Know what each model is for | [What each model finds](#what-each-model-finds) |
| See which Node runs which version | [Follow a version to the Nodes](#follow-a-version-to-the-nodes) |
| Understand which version a Node takes | [How a Node picks a version](#how-a-node-picks-a-version) |
| Upload a better version | [Upload and roll out a model](publish-a-model.md) |

Open **Infrastructure**, then **Detection Models**.

## See the models

<figure><picture><source srcset="../.gitbook/assets/frontier-models-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-models-list.webp" alt="The Detection Models page with the seven models, what each finds, the version that is rolled out and how many Nodes run it, and the Upload a model button"></picture><figcaption><p>Detection Models</p></figcaption></figure>

1. **Upload a model** adds a version. See [Upload and roll out a model](publish-a-model.md).
2. **What it finds** says what the model is for.
3. **Rolled out** is the version Nodes should run. **Nothing yet** means that they use what they came with.
4. **On the Nodes** says how many Nodes run it, and whether some do not yet.
5. Select a model to open it.

## What each model finds

| Model | What it finds | Check in a policy |
| --- | --- | --- |
| **Prompt injection and jailbreaks** | Attacks on the model by their meaning, in any wording and language. | **Prompt injection**, **Jailbreak** and the attack patterns of the [Detection Library](../detection-library/README.md) |
| **Personal data** | Names, addresses and other personal data that no pattern describes. | [Sensitive data](../security-policies/build-a-policy.md#handle-sensitive-data) |
| **Harmful content** | Violence, hate, self-harm and other content nobody should get. | **Harmful content** |
| **Refused answers** | Answers in which the model refuses, a sign that somebody probes it. | The condition **The model refused** |
| **Text in images** | Printed text in images, also in the images of a document, so that every other check can read it. | All checks |
| **Attacks painted into images** | Images that carry an attack without any readable text. | **Unsafe files** |
| **Speech in audio** | What is said in audio, so that every other check can read it. | All checks |

An attack can stand anywhere in a long text, such as a web page, a document or the result of a tool. The prompt injection model therefore reads a long text passage by passage, to the end, and says how sure it is. The policy decides what happens: by default a sure finding is blocked, a fairly sure one waits for a person, and an unsure one is recorded.

These seven are all the kinds an engine can run. Each kind takes as many versions as you upload, your own included. Secrets, card numbers, tools, threat indicators and your own rules need no model.

### The languages of the models that come with the platform

| Model | Languages |
| --- | --- |
| **Prompt injection and jailbreaks** | Many, and best in English. |
| **Personal data** | English. Elsewhere it finds some names written in Latin letters, and none in other scripts. |
| **Harmful content** | English, and much in languages with Latin letters. Nothing in other scripts. |
| **Refused answers** | English. |
| **Text in images** | Chinese, English and other languages with Latin letters. |
| **Attacks painted into images** | Does not depend on a language. |
| **Speech in audio** | English. |

For another language, [upload a model](publish-a-model.md) that was trained for it. Personal data with a fixed form, such as a card number, an email address or an account number, is found in every language.

Without its model, a check works with signatures alone or finds nothing. The engine says so in the heartbeat of the Node, and the Overview lists the Nodes without a detection model.

## Follow a version to the Nodes

Select a model, then **Nodes**.

<figure><picture><source srcset="../.gitbook/assets/frontier-model-nodes-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-model-nodes.webp" alt="The Nodes view of a detection model with each Node, its state, the version it runs, the version it should run, and why they differ"></picture><figcaption><p>The Nodes of a model</p></figcaption></figure>

1. **State** says where the Node is. See the table below.
2. **Runs** is the version on the Node, and **Should run** is the one it is meant to have.
3. **Follows** is the channel or the pinned version from its Node Policy.
4. **Why** says what keeps a Node from the version, in the words of the Node.

| State | Meaning |
| --- | --- |
| **Runs it** | The Node runs the version it should. |
| **Not there yet** | The Node takes the new version when it asks next, within two minutes. |
| **Could not install it** | The Node keeps the version it has, and tries again by itself. |
| **No version for it** | Nothing is rolled out on its channel, or the pinned version is gone. The Node keeps what it has. |
| **Does not say** | The Node is too old to report its version. Update it. |
| **Not asking** | The Node is offline, or its Node Policy turns the model off. |

## How a Node picks a version

The Node Policy says for each model whether the Node uses it, and which version it follows. See **Detection models** in the [Node Policy](../runtime-configuration/configure-gateway-and-engine.md#engine).

- It follows the channel **stable**, unless the policy names another one. It runs the version that is rolled out on that channel.
- A pinned version stays, whatever is rolled out.
- When nothing is rolled out, it runs the model it came with.

A Node checks every file before it uses it, and changes the version while it keeps working.

## Who can do what

| Action | Permission |
| --- | --- |
| See the models and the Nodes, download a version | `nodes:read` |
| Upload, roll out or remove a version | `releases:manage` |
| Choose a channel or a version for Nodes | `nodes:manage` |

Uploading and rolling out also need a License that covers inline detection models.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Some Nodes could not install a model** | A Node refused the files or could not fetch them. | Open the model, then **Nodes**, and read **Why**. |
| **Some Nodes follow a channel with no version** | Their Node Policy names a channel on which nothing is rolled out. | Roll a version out on it, or change the channel. |
| A Node still runs an older version | Its Node Policy pins that version, or follows another channel. | Check **Follows** under **Nodes**. |

## Next steps

- [Upload and roll out a model](publish-a-model.md)
- [Detection Library](../detection-library/README.md)
- [Set up a gateway and its engine](../runtime-configuration/configure-gateway-and-engine.md)
