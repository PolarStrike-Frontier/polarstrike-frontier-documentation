---
description: "Every permission Frontier checks, what it allows, and which built-in roles hold it."
tags: [Frontier, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Permissions

Frontier authorizes each route against one permission. The Console hides navigation items you cannot open and disables actions you cannot perform, with a tooltip that says why. Assign permissions through roles, see [Roles and users](/docs/platform).

## Navigation

| Navigation item | Permission to open it |
| --- | --- |
| **Overview** | `alerts:read` |
| **Inspection** | `alerts:read` |
| **Security Policies** | `policies:read` |
| **Policy Bundles** | `policies:read` |
| **Approvals** | `approvals:read` |
| **Connected Apps** | `apps:read` |
| **Runtime Configuration** | `nodes:read` |
| **Detection Models** | `nodes:read` |

## Permission catalog

| Permission | Label | Allows | Built-in roles |
| --- | --- | --- | --- |
| `alerts:read` | Alerts Read | View Inspection conversations, sessions, AI IoCs and the Overview | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `alerts:manage` | Alerts Manage | Inspect, block and release conversations; preserve and delete sessions; send attack feedback | `super_admin`, `realm_owner`, `security_admin` |
| `quarantines:read` | Quarantines Read | View tripped conversations | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `quarantines:manage` | Quarantines Manage | Release a quarantined conversation | `super_admin`, `realm_owner`, `security_admin` |
| `policies:read` | Policies Read | View Security Policies, versions, bundles and assignments | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `policies:create` | Policies Create | Create a policy | `super_admin`, `realm_owner`, `security_admin` |
| `policies:update` | Policies Update | Edit a policy, revert to a version | `super_admin`, `realm_owner`, `security_admin` |
| `policies:activate` | Policies Activate | Activate or deactivate a policy | `super_admin`, `realm_owner`, `security_admin` |
| `policies:test` | Policies Test | Run the syntax test | `super_admin`, `realm_owner`, `security_admin` |
| `policies:manage` | Policies Manage | Delete policies, rebuild the active bundle, sync bundled sources, create, clone, delete and assign bundles | `super_admin`, `realm_owner`, `security_admin` |
| `approvals:read` | Approvals Read | View the Approvals queue | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `integration_admin`, `auditor` |
| `approvals:approve` | Approvals Approve | Approve a parked request | `super_admin`, `realm_owner`, `security_admin`, `integration_admin` |
| `approvals:deny` | Approvals Deny | Deny a parked request | `super_admin`, `realm_owner`, `security_admin`, `integration_admin` |
| `apps:read` | Apps Read | View Connected Apps | `super_admin`, `realm_owner`, `integration_admin`, `auditor` |
| `apps:create` | Apps Create | Register an app, target a policy at it | `super_admin`, `realm_owner`, `integration_admin` |
| `apps:update` | Apps Update | Edit, activate or deactivate an app | `super_admin`, `realm_owner`, `integration_admin` |
| `apps:delete` | Apps Delete | Delete an app, remove a targeting | `super_admin`, `realm_owner`, `integration_admin` |
| `nodes:read` | Nodes Read | View Runtime Configuration and Detection Models | `super_admin`, `realm_owner`, `node_operator`, `auditor` |
| `nodes:manage` | Nodes Manage | Edit Node Policies, runtime pools, settings; publish and activate models | `super_admin`, `realm_owner`, `node_operator` |

`policies:push` (Policies Push) exists in the catalog and is held by `security_admin` and `realm_owner`; no Frontier Console action requires it.

## Permissions from other products

| Permission | Product | Needed for |
| --- | --- | --- |
| `forecast:manage` | Forecast | **Promote** on the AI IoCs tab |
| `discover:read` | Atlas | **View decisions**, **Full decision record** and **Open decisions in Discover** links |

## Related

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Roles and users](/docs/platform)
