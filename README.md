---
description: "Learn what Frontier inspects, how the Console is organized, and where to start protecting an AI application."
tags: [Frontier, AI firewall]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Frontier overview

Frontier is the AI firewall of PolarStrike. A Node running the `gateway` role sits inline between your AI applications and their model provider, and the `engine` role inspects every request and response for prompt injection, jailbreaks, secret exfiltration, tool abuse and personal data. Security teams use Frontier to author the Security Policies that decide what happens to that traffic, to watch live conversations, and to decide held requests.

## Start here

1. [Before you begin](before-you-begin.md): the license, permissions and Node roles Frontier needs.
2. [Quickstart](quickstart.md): route one application through a gateway Node and watch its traffic.
3. [Security Policies](security-policies/README.md): what a policy is and how decisions combine.
4. [Inspection](inspection/README.md): live conversations, quarantines and AI indicators of compromise.
5. [Runtime Configuration](runtime-configuration/README.md): the settings each Node role runs with.

## Prerequisites

| You need | Documented in |
| --- | --- |
| A license that includes Frontier (product key `frontier`) | [Licensing](/docs/platform) |
| An enrolled Node whose Node Policy runs the `gateway` and `engine` roles | [Enroll a Node](/docs/platform), [Runtime Configuration](runtime-configuration/README.md) |
| An Indexer for decision Telemetry and analytics | [Indexers](/docs/platform) |
| Frontier permissions such as `policies:read` and `alerts:read` | [Permissions](reference/permissions.md) |

## How Frontier works

<figure><picture><source srcset=".gitbook/assets/frontier-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/frontier-overview.svg" alt="An AI client sends traffic to the gateway role on port 11435, the engine role inspects it, and the gateway forwards it to the model upstream. Security Policies are grouped in Policy Bundles and assigned to a Node Policy; decisions flow to the Indexer for Inspection and Overview, and Challenge decisions reach Approvals."></picture><figcaption><p>Frontier traffic path on the Node and the policy flow from the Control Plane.</p></figcaption></figure>

The `gateway` role listens on `0.0.0.0:11435` by default and forwards to an OpenAI or Ollama compatible upstream. For each request it asks the `engine` role for findings, evaluates the active Policy Bundle, and enforces the most restrictive action that any matching rule returns. It then inspects the model response the same way before it reaches the client.

Every decision is written as Telemetry to the `security` Index in the datasets `polarstrike.gateway.decisions`, `polarstrike.gateway.output`, `polarstrike.engine.decisions` and `polarstrike.policy.decisions`. The Overview and Inspection views read those records.

## How the Console is organized

| Navigation group | View | Use it to |
| --- | --- | --- |
| AI Firewall | [Overview](overview/README.md) | Read enforcement counters, Node health and recent Security Events. |
| AI Firewall | [Inspection](inspection/README.md) | Follow live conversations, decide quarantines, promote AI IoCs. |
| AI Firewall | [Security Policies](security-policies/README.md) | Author, test, activate and version policies. |
| AI Firewall | [Policy Bundles](policy-bundles/README.md) | Group policies and assign them to Node Policies. |
| AI Firewall | [Approvals](approvals/README.md) | Approve or deny requests a `challenge` action holds. |
| AI Firewall | [Connected Apps](connected-apps/README.md) | Register the applications whose traffic Frontier attributes. |
| Infrastructure | [Runtime Configuration](runtime-configuration/README.md) | Configure the `gateway`, `engine` and `ingestor` roles. |
| Infrastructure | [Detection Models](detection-models/README.md) | Publish and activate the models the `engine` role runs. |

## Related

- [Quickstart](quickstart.md)
- [Enforcement actions](reference/enforcement-actions.md)
- [Working with other products](working-with-other-products.md)
- [Error codes](reference/error-codes.md)
