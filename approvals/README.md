---
description: "Understand the Approvals queue: requests a gateway parks when a Security Policy returns the challenge action, their statuses and their delivery states."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Approvals

When a Security Policy returns the `challenge` action, the gateway holds the request pending a human decision and raises an approval to the Control Plane. The Approvals view is the queue of those requests. A reviewer approves or denies each one before its deadline, and the Control Plane delivers the decision to the waiting Node.

In the Frontier navigation, select **AI Firewall** > **Approvals** (`/console/frontier/security/approvals`).

<figure><picture><source srcset="../.gitbook/assets/frontier-approvals-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approvals.png" alt="Approvals queue showing pending requests with risk score, reason, requester and decision buttons"></picture><figcaption><p>The Approvals queue. An empty queue shows Approval queue clear.</p></figcaption></figure>

## What the view shows

Each pending request is a card with the requested action, the risk score (or **Risk score not reported**), **Reason:**, **Requested by**, a **View session** link to the conversation in Inspection, and the decision deadline. After a decision the card shows **Decision recorded**, **Reviewer**, **Delivery command** and **Delivery**.

How long a gateway parks a request is the **Approval park window (s)** of its Node Policy. `0` refuses a `challenge` request immediately instead of parking it.

## States and badges

| Status | Meaning |
| --- | --- |
| `pending` | Waiting for a decision. |
| `approved` | A reviewer approved. The waiting request may proceed if the Node receives the decision before its deadline. |
| `denied` | A reviewer denied. |
| `expired` | The decision deadline passed (**Decision deadline passed**). No decision or delivery is committed. |

A saved decision and delivery to the waiting request are separate states. Approval does not confirm execution.

| Delivery state | Message in the Console |
| --- | --- |
| `not_required` | The requesting application reads the recorded decision. |
| `not_issued` | No delivery command was issued. |
| `queued` | Queued for the node. |
| `claimed` | Delivery is in progress. |
| `prepared` | Awaiting node confirmation. |
| `succeeded` | Node acknowledged the command; no waiter result was reported. |
| `failed` | Node reported an error. |
| `expired` | Delivery deadline passed without confirmed receipt. |
| `cancelled` | Delivery was cancelled. |
| `uncertain` | Delivery outcome is uncertain. |
| `unavailable` | The delivery record is unavailable. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View the queue | `approvals:read` (**Approvals Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `integration_admin`, `auditor` |
| Approve | `approvals:approve` (**Approvals Approve**) | `super_admin`, `realm_owner`, `security_admin`, `integration_admin` |
| Deny | `approvals:deny` (**Approvals Deny**) | `super_admin`, `realm_owner`, `security_admin`, `integration_admin` |

Without the permission, the decision button is disabled with the tooltip **You need the approve-approval permission to decide this request.** or **You need the deny-approval permission to decide this request.**

## Tasks

- [Decide an approval request](decide-an-approval.md)

## Related

- [Enforcement actions](../reference/enforcement-actions.md)
- [Inspection](../inspection/README.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
