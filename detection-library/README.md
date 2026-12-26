---
description: "Teach the engine attacks on your own apps: attack patterns matched by meaning, signatures matched exactly, and formats for model APIs it does not know."
tags: [Frontier, Detection Library]
publishedAt: "2026-12-12"
updatedAt: "2026-12-24"
---

# Detection Library

The engine knows the common attacks from the start. The **Detection Library** is where you add what is special to your apps. What an entry finds counts toward a check of your [Security Policies](../security-policies/README.md), and they decide what happens.

| You want to | Read |
| --- | --- |
| Choose the right kind of entry | [The three kinds](#the-three-kinds) |
| Find attacks by what they mean | [Add an attack pattern](#add-an-attack-pattern) |
| Find exact words or expressions | [Add a signature set](#add-a-signature-set) |
| Read requests of a model API of your own | [Add a request format](#add-a-request-format) |
| Turn an entry on, change it or go back | [Turn an entry on, change it or restore it](#turn-an-entry-on-change-it-or-restore-it) |

Open **AI Firewall**, then **Detection Library**.

## The three kinds

<figure><picture><source srcset="../.gitbook/assets/frontier-library-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-library.webp" alt="The Detection Library on Attack patterns with the three kinds, the Upload JSON and New attack pattern buttons, and the entries with the check each counts toward, where it is looked for, how many patterns and examples it has, and whether it is on"></picture><figcaption><p>Detection Library</p></figcaption></figure>

1. **Attack patterns**, **Signatures** and **Request formats** switch between the kinds.
2. **Upload JSON** starts an entry from a file, for example one you downloaded from another tenant.
3. **New attack pattern** starts an empty entry. The button follows the kind you are on.
4. **Counts toward** names the check of a policy that handles what the entry finds.
5. **State** is **On** when gateways use the entry.
6. Select an entry to open it. It shows every pattern with what it sounds like, the checks it counts toward, and how often those found something in the last 24 hours. **Edit** changes it.

| Kind | Use it for | How it matches |
| --- | --- | --- |
| **Attack patterns** | Attacks that people word in many ways. | By meaning. A few examples find texts that mean the same, also in other words and languages. Needs the prompt injection model on the Node. |
| **Signatures** | Words, names and expressions that never change. | Exactly as they are written, in no time, also without a model. |
| **Request formats** | A model API the engine does not know. | Says where the API keeps its texts, so that each is read for what it is. |

## Add an attack pattern

Select **New attack pattern**.

<figure><picture><source srcset="../.gitbook/assets/frontier-library-pattern-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-library-pattern.webp" alt="An attack pattern open in the sheet with its name, the check it counts toward, its weight and its examples"></picture><figcaption><p>An attack pattern</p></figcaption></figure>

1. **Form** and **JSON** are two views of the same entry.
2. **Name** is how people find the entry. **Description** says what it is for.
3. Each pattern has a name of its own, which is shown as the reason of a decision.
4. **Counts toward the check** says which check of a policy handles it. Of these checks, only **Secret extraction** looks at answers.
5. **Weight** is how sure a match is, from 0 to 100. From 85 on a policy treats it as **Sure**, from 60 as **Fairly sure** and from 30 as **Unsure**. The highest one counts.
6. **Looked for in** chooses questions, answers or both.
7. **Examples** are whole sentences, as an attacker would write them. Five different ones find far more than one.

An entry can hold several patterns. Select **Add to the library** to save it.

## Add a signature set

Open **Signatures** and select **New signature set**. Each signature looks for words, in any case, or for a regular expression. **Then also** asks for a second proof where digits alone would match too often: a card number checksum, a bank account checksum, or that a key is not the well-known example key. The **On** switch keeps one signature of a set without looking for it.

## Add a request format

You need this only when your apps call a model API with a shape of its own. The engine already reads the common ones.

Open **Request formats** and select **New request format**. Say how to recognize a request, which role names stand for the app, the model and its tools, and where the request and the answer keep their texts. Without such a format, the gateway still reads every text in the request, but it cannot tell a question from the instructions of the app. A text in a field that your format does not name is inspected like an attached document.

A format with the name of a built-in one takes its place. When two formats fit, the one with the higher **Priority** reads the request.

## Turn an entry on, change it or restore it

A new entry starts **Off**. Select it, open its menu and choose **Turn on**. Every connected gateway uses it within a second or two.

Saving an entry that is on changes what gateways look for at once, so it needs the same permission as turning it on. Every time an entry is saved, the version before is kept: choose **Versions** in its menu, then a version, to put it back.

Before you turn an entry on, try it. Open a policy, select [Try it](../security-policies/try-a-policy.md), and run a text it should find and one it should not.

## Who can do what

| Action | Permission |
| --- | --- |
| See the library | `policies:read` |
| Add an entry | `policies:create` |
| Change an entry, restore a version | `policies:update` |
| Turn an entry on or off, change one that is on | `policies:activate` |
| Delete an entry | `policies:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The engine cannot use this** | A value is missing or not right. The message names it. | Correct it and save again. |
| **The form cannot show this** | The JSON has a shape the form does not know. | Correct it under **JSON**, or go on there. |
| An attack pattern finds nothing | It is off, its examples are too few, or the Node runs no prompt injection model. | Turn it on, add examples, and check the [Detection Models](../detection-models/README.md). |
| An entry finds too much | Its weight is too high, or an example is too general. | Lower the weight, or take the example out. |

## Next steps

- [Build a policy](../security-policies/build-a-policy.md)
- [Data Types](../data-types/README.md)
- [Inspection](../inspection/README.md)
