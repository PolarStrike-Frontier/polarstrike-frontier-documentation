---
description: "What Frontier protects, how AI traffic passes through it, and where to start."
tags: [Frontier, AI firewall]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Frontier overview

Frontier is the AI firewall of PolarStrike. Your AI applications send their requests through a gateway of yours instead of straight to the model. Frontier reads every question, every answer and every tool call, and finds prompt injection, jailbreaks, leaked secrets, misused tools, personal data and attacks hidden in images. Your Security Policies decide what happens next: let it pass, hide values in it, hold it for a person, answer in place of the model, or block it.

| You want to | Read |
| --- | --- |
| Check what Frontier needs before you start | [Before you begin](before-you-begin.md) |
| Put a first application behind Frontier | [Quickstart](quickstart.md) |
| See what Frontier decided today | [Overview](overview/README.md) |
| Watch conversations as they happen, stop one, or replay one | [Inspection](inspection/README.md) |
| Decide what happens to traffic | [Security Policies](security-policies/README.md) |
| Teach Frontier attacks on your own apps | [Detection Library](detection-library/README.md) |
| Protect data only you have, such as employee numbers | [Data Types](data-types/README.md) |
| Approve or deny what a gateway holds | [Approvals](approvals/README.md) |
| Name your applications and connect them | [Connected Apps](connected-apps/README.md) |
| Route models, set up gateways and engines | [Runtime Configuration](runtime-configuration/README.md) |
| Roll out new detection models | [Detection Models](detection-models/README.md) |
| Set what every Node is told | [Settings](settings/README.md) |

## How Frontier works

A Node with Frontier has one or both of these roles:

| Role | What it does |
| --- | --- |
| Gateway | Stands between the application and the model. Every request and answer passes through it, and it carries out the decision. |
| Engine | Reads what passes and says what it found and how sure it is. A gateway asks the engine on its own Node, or one on another Node. |

You choose which Security Policies run on the gateways of a [Node Policy](security-policies/choose-where-a-policy-runs.md). When a request arrives, the gateway reads them in order, and the first one that applies to it, by app, model, caller and network, decides. The engine checks the question, and the policy turns what it found into one action. When several of its checks ask for something, the strictest one wins. If the request may pass, the gateway sends it to the model, checks the answer the same way, and only then gives it to the application.

Frontier also follows the whole conversation. Each decision adds to its risk, and a policy can slow down, limit or stop a conversation that keeps trying. See [Contain conversations](security-policies/build-a-policy.md#contain-conversations).

Everything is checked on your own Nodes. Every decision is recorded as a Security Event in your own Indexers.

## Where Frontier is in the platform

Open **Frontier** from the product switcher. The navigation has three groups.

| Group | Items |
| --- | --- |
| **AI Firewall** | **Overview**, **Inspection**, **Security Policies**, **Detection Library**, **Data Types**, **Approvals**, **Connected Apps** |
| **Infrastructure** | **Runtime Configuration**, **Detection Models** |
| **Settings** | **Settings** |

## Next steps

- [Before you begin](before-you-begin.md)
- [Quickstart](quickstart.md)
- [Actions, checks and conditions](reference/enforcement-actions.md)
- [Working with other products](working-with-other-products.md)
