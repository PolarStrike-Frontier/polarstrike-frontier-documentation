---
description: "Find the permission every Frontier page and action needs, and which built-in roles hold it."
tags: [Frontier, Permissions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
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
- On a page, a control you may not use stays visible and is greyed out. Its tooltip names what you are missing, for example **Publishing needs the Policies Activate permission. Ask an administrator for it.**
- The Control Plane checks every action again when it arrives. If your access changed after the page loaded, the action is refused. Reload the page to see what your current access allows.
- Most areas have a read permission for viewing and one or more permissions for changes.

Permission names on this page are spelled as on **Identity & Access**, **Permissions**. To grant them, see [Assign a role](/docs/platform/identity/assign-a-role.md) and [Create a custom role](/docs/platform/identity/create-a-role.md).

## Navigation

| Navigation item | Group | Permission |
| --- | --- | --- |
| **Overview** | AI Firewall | `alerts:read` |
| **Inspection** | AI Firewall | `alerts:read` |
| **Security Policies** | AI Firewall | `policies:read` |
| **Detection Library** | AI Firewall | `policies:read` |
| **Data Types** | AI Firewall | `policies:read` |
| **Approvals** | AI Firewall | `approvals:read` |
| **Connected Apps** | AI Firewall | `apps:read` |
| **Runtime Configuration** | Infrastructure | `nodes:read` |
| **Detection Models** | Infrastructure | `nodes:read` |
| **Settings** | Settings | `nodes:read` |

## Actions

| Action | Permission |
| --- | --- |
| See the **Overview**, live and kept conversations, and AI indicators | `alerts:read` |
| Contain a conversation, release what a person contained, watch it closely, keep it, delete a kept one | `alerts:manage` |
| See the conversations a policy contained | `quarantines:read` |
| Release a conversation a policy contained | `quarantines:manage` |
| Publish an AI indicator | `forecast:manage` (a Forecast permission) |
| Mark a question as an attack | `policies:create`, `policies:update` and `policies:activate`, because it adds to the **Detection Library** |
| Mark a question as safe | `policies:update`, because it changes the draft of a policy |
| See Security Policies, their versions, where they run and what they decided, the **Detection Library** and **Data Types** | `policies:read` |
| Create or copy a policy, create an attack pattern or a threat list | `policies:create` |
| Change a draft, the name or the order of policies, bring back an old version, create and change data types | `policies:update` |
| Publish a policy, choose the Node Policies it runs on, turn a policy, a pattern or a list on or off, change a pattern or a list that is on | `policies:activate` |
| Use **Try it** in a policy, find the policy that decides a request, try a text on a data type | `policies:test` |
| Delete a policy, a pattern, a list or a data type | `policies:manage` |
| See **Approvals** | `approvals:read` |
| Approve a request | `approvals:approve` |
| Deny a request | `approvals:deny` |
| See **Connected Apps** | `apps:read` |
| Connect an app | `apps:create` |
| Change an app | `apps:update` |
| Delete an app | `apps:delete` |
| See **Runtime Configuration**, **Detection Models** and **Settings**, download a model | `nodes:read` |
| Change and publish Node Policies with their routes and keys, change runtime pools and Node settings | `nodes:manage` |
| Upload, roll out or remove a detection model | `releases:manage` |
| Open decisions in Discover | `discover:read` (an Atlas permission) |

## Built-in roles

Role names are spelled as on **Identity & Access**, **Roles**.

| Role | Frontier permissions it holds |
| --- | --- |
| **Platform administrator**, **Realm administrator** | Every Frontier permission |
| **Security engineer** | Every permission of alerts, quarantines, approvals, Security Policies, Connected Apps (`apps`) and Nodes: Runtime Configuration, Detection Models and Settings |
| **Security analyst** | `alerts:read`, `quarantines:read`, `approvals:read`, `policies:read` |

## Next steps

- [Before you begin](../before-you-begin.md)
- [Error codes](error-codes.md)
- [Assign a role](/docs/platform/identity/assign-a-role.md)
