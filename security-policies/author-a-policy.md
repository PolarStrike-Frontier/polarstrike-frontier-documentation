---
description: "Write an enforcement Security Policy with the guided rule builder or in Rego, try it on sample requests, upload policy files, write a parser profile, and publish the policy as a draft."
tags: [Frontier, Security Policies, Rego]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Author a Security Policy

An enforcement policy holds one or more rules. Each rule has conditions that must all hold, and one action the gateway takes when they do. Build the rule from choices, or write its source in Rego. The Control Plane checks the policy while you write, so you see problems before you publish.

| You want to | Read |
| --- | --- |
| Build a rule without writing code | [Build a rule](#build-a-rule) |
| Try the rule on sample requests | [Check the rule](#check-the-rule) |
| Write the rule in Rego | [Write the source](#write-the-source) |
| Import policy files | [Upload policies](#upload-policies) |
| Teach gateways a new model API | [Write a parser profile](#write-a-parser-profile) |
| Save the policy | [Publish the policy](#publish-the-policy) |

## Build a rule

Open **AI Firewall**, then **Security Policies**. Select **New policy**, then **Guided rule builder**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-builder-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-builder.webp" alt="The guided rule builder with a rule that blocks a jailbreak request, its name, action, reply template and condition, the proven rules to start from and the Publish policy button"></picture><figcaption><p>Author a Security Policy, Guided builder</p></figcaption></figure>

1. **Guided builder** builds the rule from choices. **Source** shows and edits its Rego source. See [Write the source](#write-the-source).
2. The type is **Enforcement** for a rule. **Parser profile** writes a parser profile instead. See [Write a parser profile](#write-a-parser-profile).
3. **Rule name** names the rule, for example **block-jailbreak-ingress**.
4. **Action** is what the gateway does when the rule matches, for example **Block**. The line under it says how strict the action is. See [Enforcement actions](../reference/enforcement-actions.md).
5. **Reply template (optional)** is what the gateway answers the application with. Leave **(default for the action)** to use the action's own reply.
6. **When all of these hold** lists the conditions. Each one picks a **Condition**, then what it compares. The line under it explains the condition.
7. **Start from a proven rule** adds a ready-made rule that you can change, for example **Block jailbreak (ingress)** or **Redact PII in responses**.
8. **Publish policy** saves the policy. See [Publish the policy](#publish-the-policy).

| Condition | Matches when |
| --- | --- |
| **Semantic reading** | A detection model reads a **Threat**, such as **Jailbreak**, with a **Similarity** or **Margin** at the **Value (0 to 1)** you set. |
| **Deterministic finding** | A pattern found something of a **Category**, such as a secret. |
| **Fused risk score** | The turn's combined risk, from 0 to 100, compares to the **Score (0 to 100)** you set. |
| **Confidence tier** | The verdict is **Low** confidence, from a single signal, or **High**, from signals that agree. |
| **Request direction** | The turn is a request, **Ingress (request)**, or an answer, **Egress (response)**. |
| **Caller trust level** | The caller is **Untrusted**, **Unknown** or **Trusted**. |
| **Multimodal signal** | An image or audio part shows a **Signal**, such as **Visual attack**, optionally above a **Min weight**. |
| **Egress signal (yes/no)** | An answer shows a signal, such as **Model refused**, that **Is** true or false. |
| **Egress list contains** | An answer carries a **Toxicity labels** or **PII entity types** value from the **List**. |

- **Add condition** adds a condition that must also hold.
- **Add alternative** adds a second rule with the same action, so either rule is enough.
- **Add rule** adds a rule with its own action. When several rules match, the strictest action wins.

## Check the rule

Beside the rules, three panels check what you built.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-builder-checks-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-builder-checks.webp" alt="The Checks, Dry run and Compiled Rego panels of the guided rule builder"></picture><figcaption><p>Checks, Dry run and Compiled Rego</p></figcaption></figure>

1. **Checks** lists problems in the rules. An **Error** must be fixed before you can publish, a warning is advice.
2. **Dry run** tries your rules on a sample request. It shows the **Decision** they reach together, and whether each rule fires.
3. **Scenario** picks the sample request, for example **Jailbreak request**.
4. **Compiled Rego** shows the source a Node evaluates.

## Write the source

Select **New policy**, then **Rego editor**. Or select **Source** in the guided builder to edit what it built.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-source.webp" alt="The Source view of Author a Security Policy with the Policy name field and the Rego editor"></picture><figcaption><p>Author a Security Policy, Source</p></figcaption></figure>

1. **Policy name** names the policy, for example **block-prompt-injection**.
2. The editor holds the Rego source. The Control Plane checks it as you type and marks each problem on its line. Press Ctrl+Space for suggestions.
3. **Publish policy** saves the policy once it has no problems.

## Upload policies

Select **New policy**, then **Upload .rego / .zip**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-upload-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-upload.webp" alt="The Upload policies sheet with the area to choose a .rego or .zip file and the import button"></picture><figcaption><p>Upload policies</p></figcaption></figure>

1. **Choose .rego or .zip** picks one Rego file, or a ZIP archive of many. An archive may be up to 10 MB, with up to 500 entries of up to 2 MB each. It is checked for unsafe content before anything is imported.
2. The import button names how many policies it will import, for example **Import 3 policies**. Select it to import them as drafts.

When a file holds nothing to import, the sheet says **Nothing importable in this file**.

## Write a parser profile

Gateways know how to read the requests and answers of common model APIs. A parser profile teaches them another one: where the prompt, the system prompt and the answer are in its messages.

1. Select **New policy**, then **Parser profile**.
2. Enter a **Policy name**, for example **cohere-chat-parser**.
3. Write the profile in the editor. It starts from an example you can change.
4. Select **Publish policy**.

## Publish the policy

Select **Publish policy**. It stays greyed out, with the reason in its tooltip, while the policy has no name or has an error.

The policy is saved as **Draft**, and a line at the top links to **Activate in Security Policies**. A draft is not enforced. See [Activate or deactivate a policy](activate-a-policy.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Author and publish a policy | `policies:create` |
| Activate it | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Rule name is required.** in **Checks** | A rule has no name. | Enter a **Rule name**. |
| An error marked on a line of the source | The source does not compile. | Read the message on the line and fix it. |
| **Publish policy** stays greyed out | The policy has no name, or still has an error. | Hover over the button to read why. |
| **The guided builder writes enforcement policies.** | The type is **Parser profile**. | Write the profile in **Source**. |

## Next steps

- [Activate or deactivate a policy](activate-a-policy.md)
- [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md)
- [Aim a policy at a connected app](../connected-apps/register-an-app.md#aim-a-policy-at-the-app)
