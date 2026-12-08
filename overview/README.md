---
description: "Read the Frontier Overview: what the AI firewall inspected and refused, which Security Policies decided most, how enforcement stands, how the Frontier Nodes are, and the latest Security Events."
tags: [Frontier, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Overview

The **Overview** is the AI firewall at a glance: how much traffic was inspected and refused, which Security Policies decided most, whether enforcement is on everywhere, whether the Nodes are healthy, and the latest decisions. Every figure opens the records behind it.

| You want to | Read |
| --- | --- |
| See what the firewall inspected and refused | [Read the figures](#read-the-figures) |
| Check that enforcement is on | [Read the enforcement posture](#read-the-enforcement-posture) |
| Check the Nodes and the latest decisions | [Check Nodes and recent events](#check-nodes-and-recent-events) |

Open **AI Firewall**, then **Overview**. The figures refresh by themselves every 30 seconds, and the line under the page title says when they were read.

## Read the figures

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview.webp" alt="The Frontier Overview with the six figures, the chart of the Security Policies that decided most, and the enforcement posture"></picture><figcaption><p>Overview</p></figcaption></figure>

1. The row of figures counts what the firewall did. Select a figure to open the records behind it. See the table below.
2. **Policies that decided most (count)** ranks the Security Policies by the decisions they made in the last 24 hours. Select the chart to open **Security Policies**.
3. **Enforcement posture** says what is enforced right now. See [Read the enforcement posture](#read-the-enforcement-posture).
4. **Firewall controls** says whether every firewall control enforces, or names the ones that do not.

| Figure | Counts | Opens |
| --- | --- | --- |
| **Security Events** | Requests and replies the gateways inspected. | **Inspection** |
| **Blocked** | Requests a Security Policy refused, with the count of the last 24 hours below. | **Inspection** |
| **High risk** | Requests the engine scored high, with the count of the last 24 hours below. | **Inspection** |
| **Waiting for a person** | Requests a gateway holds until someone approves or denies them. | **Approvals** |
| **Nodes** | Frontier Nodes that are online and inspecting. | **Runtime Configuration** |
| **Security Policies** | Security Policies in the realm, with how many are active below. | **Security Policies** |

## Read the enforcement posture

**Enforcement posture** has up to three rows:

| Row | Shows |
| --- | --- |
| **Active Security Policies** | How many Security Policies gateways enforce. |
| **Firewall controls** | **Enforcing** when every control enforces. Otherwise a red badge counts the controls that do not, and the row names them. |
| **Node posture** | How many Nodes are in each enforcement posture, for example enforcing or only recording. Select it to open the Nodes. |

A control that does not enforce only records what it would have done. Check the gateway settings of its Node Policy. See [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md#gateway-controls).

## Check Nodes and recent events

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-low-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview-low.webp" alt="The lower part of the Frontier Overview with the chart of Node health by role and the list of recent Security Events with their decision and severity"></picture><figcaption><p>Node health and recent Security Events</p></figcaption></figure>

1. **Node health by role (count)** counts the Nodes of each Frontier role by health: **Online**, **Degraded**, **Offline** and **Unknown**. Select the chart to open **Runtime Configuration**.
2. **Recent Security Events** lists the latest decisions on inspected AI traffic.
3. Each event shows what happened, when, the decision and its severity.
4. **Inspection** opens the conversations behind the events. See [Inspection](../inspection/README.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open the **Overview** | `alerts:read` |
| See Node health | `nodes:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Frontier analytics needs an Indexer.** | No Indexer is enrolled, so there is nowhere to read decisions from. Node health still shows. | Select **Add Indexer**. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| **The Indexer estate cannot be reached.** | The Indexers do not answer. Node health stays current. | Select **Review Indexers**, then **Retry** once they answer. |
| **No policy decided anything in 24 hours** | No gateway inspected traffic in the last day. | Check that a Node runs the gateway role and that applications send traffic to it. See [Quickstart](../quickstart.md). |
| **No Node is reporting** | No Node runs a Frontier role yet. | See [Before you begin](../before-you-begin.md#a-node-with-the-frontier-roles). |

## Next steps

- [Inspection](../inspection/README.md)
- [Security Policies](../security-policies/README.md)
- [Approvals](../approvals/README.md)
