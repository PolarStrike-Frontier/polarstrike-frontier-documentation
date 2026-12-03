---
description: "Create a custom Policy Bundle, add Security Policies to it, assign it to a Node Policy and confirm the rollout."
tags: [Frontier, Policy Bundle, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a bundle and assign it to a Node Policy

Use a custom bundle when a group of gateway Nodes needs a different set of policies than the realm default, for example a stricter set for a regulated application.

## Before you begin

- `policies:manage`: [Permissions](../reference/permissions.md).
- At least one Node Policy with the `gateway` role: [Runtime Configuration](../runtime-configuration/README.md).
- The Security Policies to include: [Security Policies](../security-policies/README.md).

## Create the bundle

1. In the Frontier navigation, select **AI Firewall** > **Policy Bundles**, then **New bundle**.
2. In **New policy bundle**, enter a **Name**, for example `pci-strict`, and a **Description**, for example the scope it enforces.
3. Select **Create bundle**.

To start from an existing bundle, open it and select **Clone** instead, enter a **New bundle name**, and turn on **Deep-copy the policies (independent editable copies)** if you want to edit the copies without changing the originals.

## Add policies

1. Open the bundle. On **Bundle policies**, select **Add policy**.
2. In **Available policies**, select **Add** next to each policy, then **Done**.

## Assign the bundle

{% tabs %}
{% tab title="From the bundle" %}
1. Open the **Assignments** tab and select **Assign to Node Policy**.
2. In **AI-firewall Node Policies**, choose the Node Policy and select **Assign bundle**.
{% endtab %}
{% tab title="From the Node Policy" %}
1. Select **Infrastructure** > **Runtime Configuration**, open the Node Policy on the **Runtime Policies** tab, and open its Frontier section.
2. Choose the bundle in **Security Policy Bundle** and select **Assign bundle**.
3. Confirm **Assign Security Policy Bundle** with **Assign**. The assignment applies now, separately from saving the policy draft.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Every Node on the Node Policy enforces the new bundle from its next refresh (about 30 seconds). Policies that were only in the previous bundle stop being enforced on those Nodes.
{% endhint %}

## Confirm the rollout

Open the bundle's **Rollout** tab. Each Node shows **Last heartbeat**, **Node-Policy revision** and **Policy application**.

{% hint style="success" %}
The rollout is complete when every Node on the Node Policy reports the current revision. **Nothing to roll out yet** means no enrolled Frontier Node resolves to the Node Policy.
{% endhint %}

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `NODE_POLICY_OR_BUNDLE_NOT_FOUND` | 404 | The Node Policy or bundle does not exist. | Refresh and choose again. |
| `BUNDLE_NOT_FOUND` | 404 | The bundle was deleted. | Create it again. |
| `VALIDATION_001` | 400 | The bundle or clone name is empty. | Enter a name. |
| **No AI-firewall Node Policies yet** | n/a | No Node Policy runs a Frontier role. | Create one, see [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md). |

## Next steps

- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
- [Activate or deactivate a policy](../security-policies/activate-a-policy.md)
