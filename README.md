---
description: "What Frontier protects, how AI traffic passes through it, and where to start."
tags: [Frontier, AI firewall]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Frontier overview

Frontier is the AI firewall of PolarStrike. Your AI applications send their model requests through a Frontier Node instead of straight to the model, and Frontier checks every request and every answer for attacks such as prompt injection, jailbreaks, leaked secrets, tool abuse and personal data. Security Policies decide what happens next: let it pass, change it, hold it for a person, or block it.

| You want to | Read |
| --- | --- |
| Check what Frontier needs before you start | [Before you begin](before-you-begin.md) |
| Put a first application behind Frontier | [Quickstart](quickstart.md) |
| See what Frontier has decided today | [Overview](overview/README.md) |
| Follow a conversation, review a held one, or promote an indicator | [Inspection](inspection/README.md) |
| Decide what happens to traffic | [Security Policies](security-policies/README.md) |
| Give groups of Nodes their own set of policies | [Policy Bundles](policy-bundles/README.md) |
| Approve or deny a request a gateway holds | [Approvals](approvals/README.md) |
| Name the applications Frontier protects | [Connected Apps](connected-apps/README.md) |
| Configure the Nodes that inspect traffic | [Runtime Configuration](runtime-configuration/README.md) |
| Roll out new detection models | [Detection Models](detection-models/README.md) |
| Set what every Frontier Node is told | [Settings](settings/README.md) |

## How Frontier works

A Frontier Node runs up to three roles:

| Role | What it does |
| --- | --- |
| gateway | Stands between the application and the model. Every request and answer passes through it, and it carries out the decision. |
| engine | Reads each request and answer and scores how risky it is. The gateway asks it before it decides. |
| ingestor | Checks content an application retrieves for an AI answer, so poisoned documents do not reach the model. |

For each request, the engine reports what it found and how risky the turn is. The active Security Policies turn that into one action, and the most restrictive action wins. If the request may pass, the gateway forwards it to the model, then inspects the answer the same way before the application receives it. Each decision is recorded as a Security Event, which the **Overview**, **Inspection** and Atlas read.

A conversation is followed across its turns. When its risk keeps climbing, the Node holds the whole conversation for review. See [Decide a quarantined conversation](inspection/decide-a-quarantine.md).

## Where Frontier is in the Console

Open **Frontier** from the product switcher. The navigation has three groups.

| Group | Items |
| --- | --- |
| **AI Firewall** | **Overview**, **Inspection**, **Security Policies**, **Policy Bundles**, **Approvals**, **Connected Apps** |
| **Infrastructure** | **Runtime Configuration**, **Detection Models** |
| **Settings** | **Settings** |

## Next steps

- [Before you begin](before-you-begin.md)
- [Quickstart](quickstart.md)
- [Enforcement actions](reference/enforcement-actions.md)
- [Working with other products](working-with-other-products.md)
