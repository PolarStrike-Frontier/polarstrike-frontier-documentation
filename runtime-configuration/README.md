---
description: "Understand Runtime Configuration: the Node Policies, runtime pools and settings for the Frontier gateway, engine and ingestor roles."
tags: [Frontier, Node Policy, Runtime Configuration]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Runtime Configuration

Runtime Configuration is where Frontier configures its Node roles: `gateway`, `engine` and `ingestor`. It holds the Node Policies for those roles, the runtime pools that route inspection to healthy engines, and Node settings. Nodes themselves, Node groups and enrollment are managed in Infrastructure.

In the Frontier navigation, select **Infrastructure** > **Runtime Configuration** (`/console/frontier/infrastructure/nodes`).

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-configuration-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-configuration.png" alt="Runtime Configuration on the Runtime Policies tab listing the Node Policy that runs the gateway and engine roles"></picture><figcaption><p>Runtime Policies for the Frontier roles.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Runtime Policies** | Node Policies that run a Frontier role. **Create node policy** creates one; opening a policy shows its role sections and the Frontier section with **Security Policy Bundle**. |
| **Runtime Pools** | Reusable target sets of `engine` or `ingestor` Nodes that Node Policies select. Columns **Name**, **Type**, **Selection**, **Preference**, **Healthy**, **Fail closed**. |
| **Settings** | **Node Server** (**Control plane URL**, **Node binary download URL**), **Node Monitoring**, **Enrollment** (**Allow new enrollments**, **Maximum nodes**). |

## Node Policy sections for Frontier

| Section | Settings (exact labels) |
| --- | --- |
| **Gateway (inline data plane)** | **Inspection enabled (master switch)**, **Shadow mode**, **Stream pass-through**, **Low-confidence review**, **Max body bytes**, **Throttle (ms)**, **Sandbox max tokens**, **Approval park window (s)**, rate limits per IP, tenant and subject, **Model allow-list**, **Tool allow-list**, **Tool deny-list**, **DLP allowlist**, **Trusted system prompts**, **Trusted proxy IPs**, **Gateway caller authentication**, **Enforce IoC matches** |
| **Engine (inspection)** | **Engine listen address**, **Engine max body bytes**, **Compute mode**, **Model-unavailable posture**, **Deterministic signatures**, the ML detectors, **Detection models (distribution)** |
| **Ingestor (RAG firewall)** | **Ingestor listen address**, **Ingestor max body bytes** |
| **Behavioral circuit (session)** | **Cumulative risk threshold**, **Max turns (0 = off)**, **Trip TTL seconds (0 = until reset)**, **A hard block trips the conversation immediately**, **Trip action**, **Escalation ladder** |
| **Resilience (upstream circuit breaker)** | **Failure threshold**, **Cooldown (s)**, **Success threshold** |
| **East-west TLS** | **Enable mutual TLS for engine/ingestor servers** |

The gateway bind address and the upstream provider URLs are set per Node (Node placement and Gateway routes), not in the Node Policy. The gateway's default listen address is `0.0.0.0:11435`.

## States and badges

| Element | Meaning |
| --- | --- |
| No bundle assigned | "No Security Policy Bundle is assigned; Nodes on this policy use the realm's default bundle." |
| **Healthy** (pool) | Members that meet the pool's **Health threshold** (**Healthy only** or **Not degraded**). |
| **Fail closed** (pool) | The gateway refuses traffic when no pool member can inspect it. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| Open the view | `nodes:read` (**Nodes Read**) | `super_admin`, `realm_owner`, `node_operator`, `auditor` |
| Create or edit Node Policies and runtime pools, save settings | `nodes:manage` (**Nodes Manage**) | `super_admin`, `realm_owner`, `node_operator` |
| Assign a Security Policy Bundle | `policies:manage` (**Policies Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Configure the gateway and engine roles](configure-gateway-and-engine.md)
- [Create a runtime pool](create-a-runtime-pool.md)

## Related

- [Detection Models](../detection-models/README.md)
- [Policy Bundles](../policy-bundles/README.md)
- [Enroll a Node](/docs/platform)
