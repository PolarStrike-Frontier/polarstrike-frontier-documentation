---
description: "Describe attack families with example phrases and publish them as a semantic detection policy, so every Node recognizes the same attack in any wording or language."
tags: [Frontier, Security Policies, Semantic detection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Publish a semantic detection policy

Attackers reword their prompts to slip past patterns. A semantic detection policy describes an attack by its meaning instead: you give example phrases, and every Node recognizes prompts that mean the same, in any wording and any language. A match adds to the turn's risk, and your enforcement policies decide what to do about it.

| You want to | Read |
| --- | --- |
| Describe the attacks to catch | [Describe the attack families](#describe-the-attack-families) |
| Save the policy | [Publish the policy](#publish-the-policy) |
| Start from an indicator a Node caught | [Start from a detected indicator](#start-from-a-detected-indicator) |

## Describe the attack families

Open **AI Firewall**, then **Security Policies**. Select **New policy**, then **Semantic prototypes**.

<figure><picture><source srcset="../.gitbook/assets/frontier-semantic-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-semantic.webp" alt="The Semantic Detection page with the policy name, an attack family with its category, reason code, direction, weight and example phrases, the count of what is published and the Publish policy button"></picture><figcaption><p>Semantic Detection</p></figcaption></figure>

1. **Policy name** names the policy, for example **finance-exfiltration-phrases**. **Description (optional)** says what it covers.
2. **Category** is the kind of attack, for example **Prompt injection**, **Jailbreak** or **Secret exfiltration**.
3. **Reason code** is the short code a match is reported with, for example **instruction_override**. Choose a code you will recognize in Inspection.
4. **Direction** is where to look: **Ingress (request)**, **Egress (response)** or **Both directions**.
5. **Weight, 0 to 100** is how much a match adds to the turn's risk.
6. **Example phrases, one per line** are real phrasings of the attack. A few varied examples work better than many similar ones.
7. **What is published** counts the complete attack families and their phrases. **Generated bundle** shows what the Nodes receive.
8. **Add attack family** adds another family. **Publish policy** saves the policy.

A family counts only when it has a **Reason code** and at least one phrase.

## Publish the policy

Select **Publish policy**. It stays greyed out, with the reason in its tooltip, until the policy has a name and a complete attack family.

The policy is saved as **Draft** and the form clears. Activate it so the Nodes start to use it. See [Activate or deactivate a policy](activate-a-policy.md).

Nodes compare prompts with your phrases using the semantic detection model. See [Detection Models](../detection-models/README.md).

## Start from a detected indicator

When a Node caught an attack, open its indicator under **Inspection**, **AI IoCs**, and select **Seed detection**. The page opens with the indicator's category and reason code filled in, and a note says so. Add the phrases you confirmed are an attack, then publish. See [Promote an AI IoC to Forecast](../inspection/promote-an-ai-ioc.md#seed-a-detection).

The caught text itself is never stored, so you type the phrases yourself.

## Who can do what

| Action | Permission |
| --- | --- |
| Publish a semantic detection policy | `policies:create` |
| Activate it | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Name the policy.** | **Policy name** is empty. | Enter a name. |
| **Add an attack family with a reason code and an example phrase.** | No family is complete. | Fill in **Reason code** and at least one phrase. |
| Prompts that mean the same are not caught | The policy is still a draft, or the Nodes have no semantic detection model. | Activate the policy, then check the model in [Detection Models](../detection-models/README.md). |

## Next steps

- [Activate or deactivate a policy](activate-a-policy.md)
- [Author a Security Policy](author-a-policy.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md#mark-a-prompt-as-an-attack)
