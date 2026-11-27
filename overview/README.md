---
description: "Read the Frontier Overview: enforcement counters, Node health for the gateway, engine and ingestor roles, and recent Security Events."
tags: [Frontier, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Overview

The Overview is the first view of Frontier. It shows live enforcement counters, the health of the Nodes that run Frontier roles, and the latest decisions from inspected AI traffic. Open it to confirm that gateways are enforcing and to jump into Inspection or Security Policies.

In the Frontier navigation, select **AI Firewall** > **Overview** (`/console/frontier`).

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-page-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview-page.png" alt="Frontier Overview with enforcement counters, Node health for the gateway and engine roles, and recent security events"></picture><figcaption><p>The Overview with a Node running the gateway and engine roles.</p></figcaption></figure>

## What the view shows

| Section | Content |
| --- | --- |
| Counters | **Security events**, **Blocked requests**, **High-risk events**, **Pending approvals**, **Active nodes**, **Security policies**. The trend tiles show **Blocked (24h)**, **High risk (24h)** and **Active policies**. |
| **Enforcement posture** | Live policy and decision posture from the enforcement tier. |
| **Node health** | Availability of the `gateway`, `engine` and `ingestor` roles. When the refresh fails, the last observation stays visible with the notice **Node health could not be refreshed. The retained observation below may be stale.** and a **Retry node health** action. |
| **Recent security events** | The latest decisions from inspected AI traffic, with **Open Inspection** and **Review policies** shortcuts. |

The counters come from decision Telemetry in the `security` Index and from the Control Plane's policy and approval stores.

## States and badges

| Message | Meaning |
| --- | --- |
| **No nodes reporting** | No Node with a Frontier role sent a heartbeat. Select **Add a node** to enroll one. |
| **No security events** | No gateway has inspected traffic yet. Events appear when a gateway begins inspecting traffic. |
| **Frontier analytics needs an Indexer** | The Control Plane has no Indexer for analytics. Select **Add Indexer**. |
| **Frontier analytics is temporarily unavailable** | The Indexer did not answer. Select **Review Indexers** or **Retry analytics**. |
| **Available sections updated** | Some sections refreshed and others kept their last value. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the Overview | `alerts:read` (**Alerts Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| See Node health | `nodes:read` (**Nodes Read**) | `super_admin`, `realm_owner`, `node_operator`, `auditor` |

## Tasks

- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Decide an approval request](../approvals/decide-an-approval.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)

## Related

- [Inspection](../inspection/README.md)
- [Security Policies](../security-policies/README.md)
- [Before you begin](../before-you-begin.md)
