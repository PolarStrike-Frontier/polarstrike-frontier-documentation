---
description: "Move a Security Policy into or out of the active bundle, revert it to an earlier version, and rebuild the active bundle."
tags: [Frontier, Security Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Activate or deactivate a policy

Activation adds a policy to the active bundle that every enforcing gateway loads. Deactivation removes it. Both take effect on each Node's next bundle refresh, about 30 seconds later.

## Before you begin

- `policies:activate`: [Permissions](../reference/permissions.md).
- A saved policy: [Author a Security Policy](author-a-policy.md).
- To revert a version, `policies:update`; to rebuild the bundle, `policies:manage`: [Permissions](../reference/permissions.md).

## Activate a policy

1. In the Frontier navigation, select **AI Firewall** > **Security Policies** and open the policy.
2. On the **Test** tab, select **Run syntax test**. The test compiles the current editor content, including unsaved changes; nothing is saved or enforced.
3. Select **Activate**. The dialog explains that the policy joins the active bundle and Nodes apply it on their next refresh.
4. Confirm with **Activate**.

To activate several policies, select their rows in the list and select **Activate** in the toolbar (dialog **Activate selected policies**).

## Deactivate a policy

1. Open the policy and select **Deactivate**.
2. Read the warning and confirm with **Deactivate**.

{% hint style="warning" %}
After deactivation, gateways stop enforcing the policy on their next refresh. Anything it currently blocks is allowed through.
{% endhint %}

## Revert to an earlier version

1. Open the **Versions** tab. Each row shows **Version**, **SHA-256**, **Size** and **Created**.
2. Select the version to open it. **Compare with the current content** is under **More actions**. Select **Revert to this version** and confirm.

The revert writes the old content as the current version. Enforcement is unchanged until the policy is re-activated.

## Rebuild the active bundle

When the **Active policy bundle** card shows **No active revision** or a revision you do not expect, select **Rebuild bundle** and confirm **Rebuild**. The Control Plane recompiles the bundle from all active policies and bumps its revision; every enforcing gateway reloads it on its next refresh.

{% hint style="success" %}
The policy's **Status** is `active` and the **Rollout** tab of its bundle lists each Node with the applied **Node-Policy revision**.
{% endhint %}

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `POLICY_READONLY` | 409 | A repo-bundled built-in cannot be reverted or deleted. | Clone its bundle with **Deep-copy the policies (independent editable copies)** and edit the copy. |
| `NOT_FOUND` | 404 | The policy or version no longer exists. | Refresh the list. |
| `FORBIDDEN` | 403 | You lack `policies:activate`, `policies:update` or `policies:manage`. | See [Permissions](../reference/permissions.md). |

## Next steps

- [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Policy Bundles](../policy-bundles/README.md)
