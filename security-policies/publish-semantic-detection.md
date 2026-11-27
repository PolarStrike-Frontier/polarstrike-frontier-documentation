---
description: "Author attack-phrase families that each Node's detection engine embeds into its semantic prototype set, and publish them as a semantic detection policy."
tags: [Frontier, Security Policy, Semantic detection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Publish a semantic detection policy

Semantic detection catches paraphrases of known attacks. You describe attack families with example phrases; each Node's `engine` role embeds them into its semantic prototype set and compares every prompt against them. Frontier publishes the families as a policy of type `detection_semantic`, overlaid on enrolled Nodes without a redeploy.

## Before you begin

- `policies:create`: [Permissions](../reference/permissions.md).
- A Node running the `engine` role with an active semantic model: [Detection Models](../detection-models/README.md).

## Describe the attack families

1. In the Frontier navigation, select **AI Firewall** > **Security Policies**, then **New policy** > **Semantic prototypes**. The page **Semantic Detection** opens (`/console/frontier/security/semantic-detection`).
2. Enter a **Policy name**, for example `finance-exfiltration-phrases`, and an optional **Description (optional)**.
3. For each family, set:

| Field | Values |
| --- | --- |
| **Category** | **Prompt injection**, **Jailbreak**, **Secret exfiltration**, **Policy evasion**, **Safety bypass**, **Tool abuse**, **Embedding manipulation** |
| **Reason code** | The code decisions cite, for example `instruction_override` |
| **Direction** | **Ingress (request)**, **Egress (response)** or **Both directions** |
| **Weight** (0 to 100) | How strongly a match counts toward the risk score. Default 80. |
| **Example phrases (one per line)** | Real phrasings of the attack, one per line |

4. Select **Add attack family** for each further family. The **Generated bundle** panel shows the JSON the Nodes receive.

## Publish

Select **Publish semantic policy**. The policy is created with status `draft`; activate it to enforce it.

{% hint style="success" %}
The policy appears in **Security Policies** with type `detection_semantic`. After activation, prompts that paraphrase your examples raise findings with your reason code in Inspection.
{% endhint %}

## Troubleshooting

| Message or code | Meaning | What to do |
| --- | --- | --- |
| **A policy name is required.** | **Policy name** is empty. | Enter a name. |
| **Add at least one attack family with a reason code and one example phrase.** | No family is complete. | Fill in **Reason code** and at least one phrase. |
| `403 FORBIDDEN` | You lack `policies:create`. | See [Permissions](../reference/permissions.md). |

## Next steps

- [Activate or deactivate a policy](activate-a-policy.md)
- [Promote an AI IoC to Forecast](../inspection/promote-an-ai-ioc.md)
- [Publish and activate a detection model](../detection-models/publish-a-model.md)
