---
description: "Run a Security Policy on a question, a document or an answer of your own and read what it would do and why, without asking a model and without recording anything."
tags: [Frontier, Security Policies]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Try a policy

**Try it** runs the draft on a sample and says what would happen to it. A real Node judges the sample with the detection models it runs, so the answer is the one a gateway would give. No model is asked, nothing is recorded, and no conversation is contained.

| You want to | Read |
| --- | --- |
| Run a sample | [Run a sample](#run-a-sample) |
| Understand the result | [Read the result](#read-the-result) |

## Run a sample

Open a policy and select **Try it**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-try-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-try.webp" alt="The Try it panel beside the pipeline with the example buttons, the question, the answer, and the Node that judges the sample"></picture><figcaption><p>Try it</p></figcaption></figure>

1. **Examples** fill the form with a sample, such as an attack in a document or an answer that carries a key.
2. **Question** is what the person asks. Select the buttons below it to add a system prompt, a document, the output of a tool or the tools the app offers.
3. **Answer** is what a model would say. Write one to try the answer side of the policy.
4. The Node at the bottom judges the sample. Select **Run** to see the result.

**Caller**, below the answer, is what the conditions look at, such as the app, the model and the network. Leave out what does not matter.

## Read the result

The result has one part for the question and one for the answer, and the pipeline beside the panel marks the blocks that had a say.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-try-result-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-try-result.webp" alt="The result of a sample that says the question is blocked, with its risk, the checks that asked for it and their actions"></picture><figcaption><p>The result of a sample</p></figcaption></figure>

1. The first line says what happens, with the action beside it.
2. **Risk** is how risky the engine rates the text, from 0 to 100.
3. The list names every rule, check and kind of data that asked for something, each with its own action. The strictest one wins.

**What the model reads** or **What the caller reads** shows the text after hidden values are taken out. **The whole conversation** says what [containment](build-a-policy.md#contain-conversations) would do with everything the conversation sends next, and the last line names the Node that judged the sample.

The two sides are judged apart. When the question is already stopped, the result says so, because no model would have written the answer.

When the policy does not apply to such a request, the result says that first, and then shows what it would do if it did apply. Change the policy or the sample, and the result says it is out of date until you run it again.

## Who can do what

| Action | Permission |
| --- | --- |
| Try a policy | `policies:test` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **It could not be tried** | No Node that can judge it answered. The message says why. | Check that a Node with the gateway or engine role is online under [Runtime Configuration](../runtime-configuration/README.md). |
| **The engine could not read this, so no check looked at it.** | The Node has no engine that answers. | Check the engine of the Node. Only the rules and lists of the policy decided. |
| **Fix the mistake in the code first.** | The text of the policy cannot be read. | Open **Code** and correct it. |

## Next steps

- [Publish a policy](publish-a-policy.md)
- [Data Types](../data-types/README.md)
- [Inspection](../inspection/README.md)
