---
description: "Create a Policy Bundle, add the Security Policies it should enforce, assign it to a Node Policy, and check that its Nodes took it."
tags: [Frontier, Policy Bundles, Node Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a bundle and assign it to a Node Policy

Use your own bundle when some Nodes need other policies than the rest of the realm, for example a stricter set for the gateways of a regulated application. Create the bundle, fill it, then assign it to the Node Policy of those Nodes.

| You want to | Read |
| --- | --- |
| Create an empty bundle | [Create the bundle](#create-the-bundle) |
| Put Security Policies in it | [Add policies](#add-policies) |
| Make Nodes enforce it | [Assign the bundle](#assign-the-bundle) |
| Check that the Nodes took it | [Check the rollout](#check-the-rollout) |

To start from an existing bundle instead, clone it. See [Clone a bundle](README.md#clone-a-bundle).

## Create the bundle

Open **AI Firewall**, then **Policy Bundles**, and select **New bundle**.

<figure><picture><source srcset="../.gitbook/assets/frontier-bundle-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundle-new.webp" alt="The New policy bundle sheet with the Name and Description fields and the Create bundle button"></picture><figcaption><p>New policy bundle</p></figcaption></figure>

1. **Name** names the bundle, for example **pci-strict**.
2. **Description** says what the bundle enforces.
3. **Create bundle** creates the empty bundle. It appears in the list, where you can open it.

## Add policies

Open the bundle and select **Add policy**.

<figure><picture><source srcset="../.gitbook/assets/frontier-bundle-add-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundle-add-policy.webp" alt="The Add a policy sheet listing the available Security Policies that are not in the bundle yet, each with an Add button"></picture><figcaption><p>Add a policy</p></figcaption></figure>

1. **Available policies** lists the Security Policies that are not in the bundle yet. A policy can belong to several bundles.
2. **Add** puts the policy in the bundle at once. Add as many as you need, then close the sheet.

When every policy is already in the bundle, the sheet says **All policies are already in this bundle**.

Only active policies are enforced. A draft policy in a bundle waits until you activate it. See [Activate or deactivate a policy](../security-policies/activate-a-policy.md).

## Assign the bundle

You can assign the bundle from the bundle, or from the Node Policy.

{% tabs %}
{% tab title="From the bundle" %}
Open the bundle and select **Assign to Node Policy**.

<figure><picture><source srcset="../.gitbook/assets/frontier-bundle-assign-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundle-assign.webp" alt="The Assign to a Node Policy sheet listing the AI-firewall Node Policies, each with an Assign button"></picture><figcaption><p>Assign to a Node Policy</p></figcaption></figure>

1. **AI-firewall Node Policies** lists the Node Policies whose Nodes run gateway, engine or ingestor.
2. **Assign** on a Node Policy asks you to confirm, then assigns the bundle. The confirmation warns when it replaces the bundle that Node Policy had.
{% endtab %}
{% tab title="From the Node Policy" %}
1. Open **Infrastructure**, then **Runtime Configuration**, then **Runtime Policies**, and open the Node Policy.
2. Select the **Frontier** settings and go to the Security Policy Bundle section. See [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md).
3. Choose the bundle under **Security Policy Bundle** and select **Assign bundle**.
4. Select **Assign** in the **Assign Security Policy Bundle** confirmation.

The assignment applies at once, separately from saving the Node Policy's draft.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Every Node under the Node Policy enforces the new bundle from its next refresh, in about 30 seconds. Policies that were only in its previous bundle stop being enforced on those Nodes.
{% endhint %}

A Node takes its bundle from its Node Policy's own assignment first, then from its group, then from the realm's default bundle.

## Check the rollout

Open the bundle, then **Rollout**. Each Node under a Node Policy that carries the bundle shows its status, **Last heartbeat**, **Node-Policy revision** and **Policy application**. The rollout is done when every Node reports that it applied the current revision.

**Assignments** lists the Node Policies that carry the bundle.

## Who can do what

| Action | Permission |
| --- | --- |
| Create a bundle, add policies, assign it | `policies:manage` |
| Assign it from a Node Policy | `policies:manage`, and `nodes:manage` to change the Node Policy |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No AI-firewall Node Policies yet** | No Node Policy runs a Frontier role. | Create one. See [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md). |
| **No enrolled Frontier nodes currently resolve to this Node Policy** | The Node Policy has no Nodes, or they do not run a Frontier role. | Assign Nodes to the Node Policy. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md). |
| A Node keeps its old policies | It has not refreshed yet, or its Node Policy has a group or own assignment that wins. | Wait about 30 seconds, then check **Rollout**. |

## Next steps

- [Policy Bundles](README.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
- [Activate or deactivate a policy](../security-policies/activate-a-policy.md)
