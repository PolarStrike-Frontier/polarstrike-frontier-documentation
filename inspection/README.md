---
description: "Understand the Inspection view: live conversations, quarantines, preserved sessions and AI indicators of compromise recorded by gateway Nodes."
tags: [Frontier, Inspection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Inspection

Inspection is the live investigation view of Frontier. It lists the conversations that clients send through enrolled gateway Nodes, the conversations the behavioral kill-switch has tripped, the sessions analysts have preserved, and the AI indicators of compromise (AI IoCs) the Nodes recorded. From here you tap a conversation, block or release it, and promote an indicator to Forecast.

In the Frontier navigation, select **AI Firewall** > **Inspection** (`/console/frontier/security/inspection`).

<figure><picture><source srcset="../.gitbook/assets/frontier-inspection-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-inspection.png" alt="Inspection view on the Conversations tab with live conversations from the gateway Node"></picture><figcaption><p>The Conversations tab lists live conversations across gateway Nodes and refreshes automatically.</p></figcaption></figure>

## What the view shows

| Tab | Content | Row actions |
| --- | --- | --- |
| **Conversations** | Live conversations across gateway Nodes with a fresh heartbeat. Columns **Conversation**, **State**, **Turns**, **Risk**, **Last activity**, **Actions**. | **Inspect**, **Stop inspecting**, **Block**, **Release block**, **View decisions** |
| **Quarantines** | Conversations the behavioral kill-switch tripped and holds for a benign or malicious decision. Columns include **Action**, **Reason**, **Recent reasons**, **Held since**, **Until**. | **Release** |
| **Preserved sessions** | Inspection sessions an analyst saved from the session chat. They stay in the Control Plane until deleted. | Open, **Delete** |
| **AI IoCs** | AI indicators of compromise your Frontier Nodes recorded in the last 24 hours, up to 100 per search. Columns **Severity**, **Event**, **Summary**, **Observed**. | **Promote**, **Seed detection** |

Selecting a conversation opens the session view (`/console/frontier/security/inspection/sessions/<session id>`). It shows each turn with the user message, system prompt, retrieval context, tool calls, the original model output and the response the gateway delivered. Its panels are **Controls**, **View**, **Find**, **Session** and **Export**.

## States and badges

| Conversation state | Meaning |
| --- | --- |
| **Active** | The gateway serves the conversation normally. |
| **Inspecting** | An analyst tapped the conversation: the gateway keeps serving traffic and mirrors every turn to the Control Plane. |
| **Blocked** | An analyst applied **Block**: every request in the thread is refused until **Release block**. |
| **Tripped** | The cumulative risk of the conversation crossed the **Cumulative risk threshold** of the Node Policy, and the kill-switch holds it. |

The AI IoCs tab shows **Search coverage is incomplete. These rows do not establish that all matching indicators were retrieved.** when the Indexer answered only part of the search.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View conversations, sessions and AI IoCs | `alerts:read` (**Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Inspect, block, release a block, preserve or delete a session, mark an attack | `alerts:manage` (**Alerts Manage**) | `super_admin`, `realm_owner`, `security_admin` |
| View quarantines | `quarantines:read` | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Release a quarantine | `quarantines:manage` | `super_admin`, `realm_owner`, `security_admin` |
| Promote an AI IoC | `forecast:manage` (Forecast) | See [Forecast](/docs/forecast) |

## Tasks

- [Inspect a live conversation](inspect-a-conversation.md)
- [Decide a quarantined conversation](decide-a-quarantine.md)
- [Promote an AI IoC to Forecast](promote-an-ai-ioc.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CAPABILITY_NOT_COMPILED` | 503 | This Control Plane is built without an Indexer, so AI IoC audit records cannot be read. | Run a Control Plane with an Indexer, see [Indexers](/docs/platform). |
| `VALIDATION_001` | 400 | The command was refused, for example "this node does not serve the required Frontier role" or an invalid directive. | Target a Node that runs the `gateway` role (or `engine` for feedback). |
| `FORBIDDEN` | 403 | You lack `alerts:manage` or `quarantines:manage`. | Ask an administrator for the permission, see [Permissions](../reference/permissions.md). |

## Related

- [Working with other products](../working-with-other-products.md)
- [Security Policies](../security-policies/README.md)
- [Enforcement actions](../reference/enforcement-actions.md)
