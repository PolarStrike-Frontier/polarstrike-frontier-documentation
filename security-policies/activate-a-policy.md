---
description: "Open a Security Policy, change it, check that it compiles, activate it so gateways enforce it, deactivate it, or go back to an earlier version."
tags: [Frontier, Security Policies]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Activate or deactivate a policy

A policy is enforced only while it is **Active**. Activating it adds it to the active bundle, and every gateway loads it on its next refresh, in about 30 seconds. Deactivating it takes it out the same way.

| You want to | Read |
| --- | --- |
| Open a policy and change it | [Open the policy](#open-the-policy) |
| Check that it compiles | [Test the syntax](#test-the-syntax) |
| Make gateways enforce it | [Activate it](#activate-it) |
| Stop enforcing it | [Deactivate it](#deactivate-it) |
| Go back to an earlier version | [Restore a version](#restore-a-version) |
| See where it applies and what it decided | [See its usage](#see-its-usage) |

## Open the policy

Open **AI Firewall**, then **Security Policies**, and select the policy.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-detail.webp" alt="A custom Security Policy in draft with its status, version, type and origin, the Test syntax, Activate, Delete and Save buttons, the section list, the policy details and its source"></picture><figcaption><p>A Security Policy</p></figcaption></figure>

1. **Status**, **Version**, **Type** and **Origin** describe the policy. **Origin** is **Built-in** or **Custom**.
2. **Test syntax** checks that the source compiles. See [Test the syntax](#test-the-syntax).
3. **Activate** makes gateways enforce the policy. On an active policy it reads **Deactivate**.
4. **Delete** removes the policy and all its versions, after you confirm.
5. **Save** keeps your changes as a new version.
6. The section list jumps to **Definition**, **Versions**, **Syntax test**, **Usage** and **History**.
7. **Node groups** limits the policy to the Nodes of the groups you tick. With none ticked, it applies to every Node.
8. **Policy source** holds the rule. The Control Plane checks it as you type and marks each problem on its line.

Saving a change makes the policy a **Draft** again. Gateways keep enforcing the last active version until you activate it again.

A built-in policy that comes with the Control Plane cannot be changed or deleted. Its fields are greyed out and only **Test syntax** and **Activate** or **Deactivate** remain.

## Test the syntax

Select **Test syntax**. It compiles what is in the editor now, including changes you have not saved. Nothing is saved or enforced.

Under **Syntax test**, **Accepted by the Control Plane compiler.** means it compiles. Otherwise the problems are listed with their lines.

## Activate it

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-activate-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-activate.webp" alt="The confirmation to activate a Security Policy, saying it joins the active bundle that every enforcing gateway loads"></picture><figcaption><p>Activate a policy</p></figcaption></figure>

1. The title names the policy you activate.
2. **Activate** adds the policy to the active bundle. Nodes apply it on their next refresh, in about 30 seconds. **Cancel** changes nothing.

The policy's **Status** becomes **Active**.

To activate several policies at once, tick them in the list and select **Activate** above it. See [Act on several policies](README.md#act-on-several-policies).

## Deactivate it

1. Open the policy and select **Deactivate**.
2. Select **Deactivate** in the confirmation.

{% hint style="warning" %}
Gateways stop enforcing the policy on their next refresh. Anything it blocks now is let through.
{% endhint %}

## Restore a version

Every save keeps a version.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-versions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-versions.webp" alt="The Versions section of a Security Policy listing its saved versions with their size and creation time"></picture><figcaption><p>A policy's versions</p></figcaption></figure>

1. **Versions** lists every saved version, newest first.
2. Select a version to open it.

The version opens in a sheet with its content. From there:

- **Compare with the current content**, in the more actions menu, shows what changed.
- **Revert to this version** creates a new draft version with that content, after you confirm. Enforcement does not change until you activate the policy again.

## See its usage

**Usage** shows where the policy applies and what it decided:

- **Enforcement decisions** opens the decisions that cited this policy in Atlas Discover.
- **Node assignments** lists the Nodes the policy is assigned to directly. A policy usually reaches Nodes through its Node groups, or everywhere when it has none.
- **Policy Bundles** explains that bundle membership is managed on each bundle's page. See [Policy Bundles](../policy-bundles/README.md).

**History** lists who changed the policy and when.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a policy | `policies:read` |
| Change it, restore a version | `policies:update` |
| Test the syntax | `policies:test` |
| Activate or deactivate it | `policies:activate` |
| Delete it | `policies:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Policy not found** | The policy was deleted, or the link is old. | Go back to **Security Policies**. |
| A problem marked on a line of the source | The source does not compile. | Fix the line, then select **Test syntax**. |
| **This policy has unsaved changes. Leave without saving?** | You are leaving with changes you did not save. | Stay and select **Save**, or leave to throw the changes away. |
| A gateway still enforces an old version | It has not refreshed yet. | Wait about 30 seconds. If it lasts, select **Rebuild bundle** on **Security Policies**. |

## Next steps

- [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md)
- [Security Policies](README.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
