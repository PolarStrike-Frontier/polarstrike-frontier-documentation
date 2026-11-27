---
description: "Understand Connected Apps: the protected AI applications that Frontier attributes traffic to, targets with Security Policies and links to enforcement decisions."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Connected Apps

A connected app is a protected application workload that Security Policies and Telemetry reference. Registering an app gives its traffic an identity: the gateway stamps decisions with the app's ID, you can target app-scoped policies at it, and you can open its enforcement decisions in one step. Without registered apps, no traffic is attributed to an app.

In the Frontier navigation, select **AI Firewall** > **Connected Apps** (`/console/frontier/apps`).

<figure><picture><source srcset="../.gitbook/assets/frontier-connected-apps-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-connected-apps.png" alt="Connected Apps list with name, slug and status of the registered applications"></picture><figcaption><p>Connected Apps registered in the realm.</p></figcaption></figure>

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Name**, **Slug**, **Status** |
| Row actions | **Activate**, **Deactivate**, **Edit**, **Delete** |
| App detail | **Identity** (**Name**, **Slug**, **Status**, **App ID**), **Recent enforcement decisions**, **Targeting policies**, **App change history** |

The app record has a `name`, a `slug` (lowercase letters, numbers and dashes, unique in the realm), a `status` and free-form `attributes`. The gateway reads the app identity from the `x-polarstrike-app` request header and stamps it as `app_id` on each decision.

## States and badges

| Status | Meaning |
| --- | --- |
| **Active** | The app is included in live policy evaluation. |
| **Inactive** | The app is excluded from live policy evaluation. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View apps | `apps:read` (**Apps Read**) | `super_admin`, `realm_owner`, `integration_admin`, `auditor` |
| Register an app, target a policy | `apps:create` (**Apps Create**) | `super_admin`, `realm_owner`, `integration_admin` |
| Edit, activate, deactivate | `apps:update` (**Apps Update**) | `super_admin`, `realm_owner`, `integration_admin` |
| Delete, remove targeting | `apps:delete` (**Apps Delete**) | `super_admin`, `realm_owner`, `integration_admin` |

## Tasks

- [Register a connected app](register-an-app.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `APP_SLUG_TAKEN` | 409 | Another app in this realm already uses this slug. | Choose a different slug. |
| `POLICY_NOT_FOUND` | 409 | The policy you tried to target does not exist or was not added. | Refresh **Targeting policies** and choose an existing Security Policy. |
| `NOT_FOUND` | 404 | The app no longer exists. | Refresh the list. |

## Related

- [Security Policies](../security-policies/README.md)
- [Quickstart](../quickstart.md)
- [Working with other products](../working-with-other-products.md)
