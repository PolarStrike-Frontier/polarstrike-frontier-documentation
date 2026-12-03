---
description: "Create a Rego Security Policy with the guided rule builder, the Rego editor or a file upload, dry-run it and publish it."
tags: [Frontier, Security Policy, Rego]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Author a Security Policy

A Rego Security Policy holds one or more rules. Each rule has conditions that must all hold and one action. Frontier compiles the policy on the Control Plane while you edit, so you see errors before you publish.

## Before you begin

- `policies:create` and `policies:test`: [Permissions](../reference/permissions.md).
- The list of actions and response templates: [Enforcement actions](../reference/enforcement-actions.md).
- To enforce the policy after publishing, `policies:activate`: [Activate or deactivate a policy](activate-a-policy.md).

## Create the policy

In the Frontier navigation, select **AI Firewall** > **Security Policies**, then **New policy**.

{% tabs %}
{% tab title="Guided rule builder" %}
1. Under **Enforcement (Rego)**, select **Guided rule builder**. The page **Author a Security Policy** opens on **Guided builder**, with the policy type **Enforcement**.
2. Under **Start from a proven rule**, choose a preset or build the rule yourself:
   - **Block jailbreak (ingress)**: blocks a request whose jailbreak similarity is at least 0.85 on ingress and replies with `block.default`.
   - **Catch jailbreak success (egress)**: blocks when a request with risk 60 or more was not refused by the model.
   - **Withhold toxic output**, **Redact PII in responses**, **Block strong visual attack**, **Quarantine secret exfiltration**, **Quarantine high-risk untrusted**.
3. Enter a **Rule name**, for example `block-jailbreak-ingress`, choose an **Action** and, optionally, a **Reply template (optional)**.
4. Under **When all of these hold**, select **Add condition** for each condition. Condition types are **Semantic reading**, **Deterministic finding**, **Fused risk score**, **Confidence tier**, **Request direction**, **Caller trust level**, **Multimodal signal**, **Egress signal (yes/no)** and **Egress list contains**.
5. To express OR, select **Add alternative**: a second rule with the same action. The most restrictive action wins when both match.
6. Read **Checks** and **Compiled Rego** beside the rules.
{% endtab %}
{% tab title="Rego editor" %}
1. Under **Enforcement (Rego)**, select **Rego editor**. The page opens on **Source**.
2. Enter a **Policy name** and write the Rego source. The Control Plane compiler validates it live with the same loader the Node uses.
3. Fix every error the editor reports with its line and column.
{% endtab %}
{% tab title="Upload .rego / .zip" %}
1. Under **Enforcement (Rego)**, select **Upload .rego / .zip**. The dialog **Upload policies** opens.
2. Select **Choose .rego or .zip**. Limits: 10 MB archive, 500 entries, 2 MB per file.
3. Review the importable policies and confirm. A file without importable policies shows **Nothing importable in this file**.
{% endtab %}
{% endtabs %}

## Dry-run the policy

1. Open the **Dry run** panel and pick a **Scenario**.
2. Read the **Decision** and which rules fire.

## Publish

Select **Publish policy**. The policy is saved as version 1 with status `draft`.

{% hint style="success" %}
The policy appears in the **Security Policies** list with status `draft`. On its **Test** tab, **Run syntax test** reports **Accepted by the Control Plane compiler.**
{% endhint %}

{% hint style="info" %}
A `draft` policy is not enforced. Activate it to add it to the active bundle.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| **Give the policy a name before publishing.** | n/a | **Policy name** is empty. | Enter a name. |
| **Resolve the validation errors below before publishing.** | n/a | The compiler reported errors. | Fix each reported line, then publish. |
| `VALIDATION_001` | 400 | The content failed validation on the Control Plane. | Run **Test syntax** on the **Test** tab. |
| `POLICY_GROUP_CROSS_PRODUCT` | 422 | A selected Node group has members serving other products. | Choose Frontier-only Node groups. |
| `FORBIDDEN` | 403 | You lack `policies:create`. | See [Permissions](../reference/permissions.md). |

## Next steps

- [Activate or deactivate a policy](activate-a-policy.md)
- [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md)
- [Target a policy at a connected app](../connected-apps/register-an-app.md)
