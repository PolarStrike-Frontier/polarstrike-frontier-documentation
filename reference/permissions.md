---
description: "Find the permission every Frontier page and action needs, and which built-in roles hold it."
tags: [Frontier, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Permissions

Every Frontier page and action needs a named permission, for example `policies:activate`. You get permissions through the roles assigned to you in a realm. This page lists the permission for each navigation item and action, and the built-in roles that hold them.

| You want to | Read |
| --- | --- |
| Know why a page or a button is missing or greyed out | [How Frontier applies permissions](#how-frontier-applies-permissions) |
| Find the permission for a navigation item | [Navigation](#navigation) |
| Find the permission for an action | [Actions](#actions) |
| Choose a built-in role | [Built-in roles](#built-in-roles) |

## How Frontier applies permissions

- A navigation item needs the permission in the [Navigation](#navigation) table. Without it the item is hidden.
- On a page, a control you may not use stays visible and is greyed out. Its tooltip names what you are missing, for example **Activating policies needs the Policies Activate permission. Ask an administrator for it.**
- The Control Plane checks every action again when it arrives. If your access changed after the page loaded, the action is refused. Refresh the page to see what your current access allows.
- Most areas have a read permission for viewing and one or more permissions for changes.

Permission names on this page are spelled as on **Identity & Access**, **Permissions**. To grant them, see [Assign a role](/docs/platform/identity/assign-a-role.md) and [Create a custom role](/docs/platform/identity/create-a-role.md).

## Navigation

| Navigation item | Group | Permission |
| --- | --- | --- |
| **Overview** | AI Firewall | `alerts:read` |
| **Inspection** | AI Firewall | `alerts:read` |
| **Security Policies** | AI Firewall | `policies:read` |
| **Policy Bundles** | AI Firewall | `policies:read` |
| **Approvals** | AI Firewall | `approvals:read` |
| **Connected Apps** | AI Firewall | `apps:read` |
| **Runtime Configuration** | Infrastructure | `nodes:read` |
| **Detection Models** | Infrastructure | `nodes:read` |
| **Settings** | Settings | `nodes:read` |

The guided rule builder and **Semantic Detection** open from **Security Policies** and need the same permission to view.

## Actions

| Action | Permission |
| --- | --- |
| See the Overview, conversations, preserved sessions, sessions and AI IoCs | `alerts:read` |
| Inspect a conversation live, stop inspecting, block or release a block, preserve or delete a session, mark a turn as an attack | `alerts:manage` |
| See the **Quarantines** tab | `quarantines:read` |
| Release a quarantined conversation | `quarantines:manage` |
| Promote an AI IoC to a Forecast indicator | `forecast:manage` (a Forecast permission) |
| See Security Policies, their versions, bundled sources and Policy Bundles | `policies:read` |
| Create a policy (guided, Rego, upload, parser profile or semantic prototypes), sync the built-in policies, rebuild the active bundle | `policies:create` |
| Save a policy's content, revert to an earlier version | `policies:update` |
| Activate or deactivate a policy | `policies:activate` |
| Run the syntax test, and the live checks in the editors | `policies:test` |
| Delete custom policies | `policies:manage` |
| Create, clone or delete a Policy Bundle, add or remove its policies, assign it to a Node Policy | `policies:manage` |
| See the approvals queue | `approvals:read` |
| Approve a request | `approvals:approve` |
| Deny a request | `approvals:deny` |
| See Connected Apps | `apps:read` |
| Register an app, target a Security Policy at an app | `apps:create` |
| Edit, activate or deactivate an app | `apps:update` |
| Delete an app, remove a policy's app targeting | `apps:delete` |
| See Runtime Configuration, Node Policies, runtime pools, Detection Models and Settings | `nodes:read` |
| Change Node Policies, runtime pools and Node settings, publish and activate Detection Models | `nodes:manage` |
| Open decisions in Discover from Frontier links | `discover:read` (an Atlas permission) |

`policies:push`, `policy_assignments:read` and `policy_assignments:manage` are in the permission list too. No Frontier page needs them today.

## Built-in roles

Role names are spelled as on **Identity & Access**, **Roles**.

| Role | Frontier permissions it holds |
| --- | --- |
| **Super Admin**, **Realm Owner** | Every Frontier permission |
| **Security Administrator** | Every permission of alerts, quarantines, approvals and policies. Not apps or Nodes. |
| **Security Analyst** | `alerts:read`, `quarantines:read`, `approvals:read`, `policies:read` |
| **Node Operator** | Every Nodes permission: Runtime Configuration, Detection Models and Settings |
| **Integrations Manager** | Every permission of apps and approvals |
| **Auditor** | Every read permission |

**System Administrator**, **IAM Administrator** and **Platform Operator** hold no Frontier permission unless you add one to a custom role.

## Next steps

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Assign a role](/docs/platform/identity/assign-a-role.md)
