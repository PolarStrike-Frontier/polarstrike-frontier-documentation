---
description: "Understand Policy Bundles: named collections of Security Policies that a Node Policy assigns to its gateway Nodes."
tags: [Frontier, Policy Bundle]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Policy Bundles

A Policy Bundle is a named collection of Security Policies that you assign to a Node Policy. Every Node on that Node Policy enforces the bundle's policies. A Node Policy without a bundle uses the realm's **Default bundle**, which Frontier seeds with the built-in policies.

In the Frontier navigation, select **AI Firewall** > **Policy Bundles** (`/console/frontier/security/policy-bundles`).

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-bundles-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-bundles.png" alt="Policy Bundles list showing the Default bundle with its policies and Node Policies"></picture><figcaption><p>Policy Bundles with the realm's Default bundle.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Bundle**, **Source**, **Policies**, **Node Policies**, **Actions** |
| Toolbar | **New bundle**, **Search bundles** |
| On a bundle's page | **Clone**, **Delete**, **Assign to Node Policy**, **Add policy** |
| Detail tabs (`/console/frontier/security/policy-bundles/<bundle id>`) | **Bundle policies**, **Assignments**, **Rollout**, **History** |

The **Rollout** tab lists each Node that resolves to a Node Policy carrying the bundle, with **Last heartbeat**, **Node-Policy revision** and **Policy application**. Gateways refresh their bundle about every 30 seconds and report the applied revision on heartbeat.

## States and badges

| Source badge | Meaning |
| --- | --- |
| **Default** | The realm's fallback bundle. It cannot be deleted (`BUNDLE_DELETE_REFUSED`). |
| **Built-in** | Seeded by Frontier. |
| **Custom** | Created or cloned by a user. New bundles apply only after assignment to a Node Policy. |

Policies are shared: the same policy can belong to several bundles. Deleting a bundle does not delete its member policies.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View bundles | `policies:read` (**Policies Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create, clone, delete, add or remove policies, assign | `policies:manage` (**Policies Manage**) | `super_admin`, `realm_owner`, `security_admin` |

A user without `policies:manage` sees **You have read-only access to policy bundles.**

## Tasks

- [Create a bundle and assign it to a Node Policy](assign-a-bundle.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `BUNDLE_NOT_FOUND` | 404 | The bundle does not exist in this realm. | Refresh the list. |
| `BUNDLE_DELETE_REFUSED` | 409 | The bundle is the protected default bundle, or it no longer exists. | Keep the default bundle; delete only custom bundles. |
| `BUNDLE_MEMBER_NOT_FOUND` | 404 | The policy is not a member of this bundle. | Refresh the **Bundle policies** tab. |
| `BUNDLE_CREATE_FAILED` | 500 | The Control Plane could not create the bundle. | Retry; read the server log if it persists. |
| `NODE_POLICY_OR_BUNDLE_NOT_FOUND` | 404 | The Node Policy or the bundle of an assignment does not exist. | Choose an existing Node Policy. |
| `VALIDATION_001` | 400 | "bundle name is required" or "clone name is required". | Enter a name. |

## Related

- [Security Policies](../security-policies/README.md)
- [Runtime Configuration](../runtime-configuration/README.md)
- [Activate or deactivate a policy](../security-policies/activate-a-policy.md)
