---
description: "Read the Frontier Overview: what the AI firewall decided and blocked, what waits for a person, which Security Policies decided most, and how the Nodes are."
tags: [Frontier, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Overview

The **Overview** is the AI firewall at a glance: how much traffic was checked and blocked, what needs a person, which Security Policies decided most, and whether the Nodes are healthy. Every figure opens the records behind it.

| You want to | Read |
| --- | --- |
| See what the firewall decided | [Read the figures](#read-the-figures) |
| Find out why it stepped in, and for whom | [See what is behind the decisions](#see-what-is-behind-the-decisions) |
| Find what you have to do | [See what needs a person](#see-what-needs-a-person) |
| Check the Nodes and the last decisions | [Check Nodes and the last decisions](#check-nodes-and-the-last-decisions) |

Open **AI Firewall**, then **Overview**. The page follows the gateways by itself. A new decision reaches the figures within seconds.

## Read the figures

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview.webp" alt="The Frontier Overview with the six figures, the chart of decisions over time, and the list of what needs a person"></picture><figcaption><p>Overview</p></figcaption></figure>

1. The row of figures counts what the firewall did. Select a figure to open what is behind it. See the table below.
2. **Decisions over time (count)** shows the decisions on questions and answers in the last 24 hours, by what was done.
3. **Needs a person** lists only what somebody has to do. See [See what needs a person](#see-what-needs-a-person).

| Figure | Counts | Opens |
| --- | --- | --- |
| **Decisions** | What gateways decided on questions, answers and tools. | **Inspection** |
| **Blocked** | Requests and answers a Security Policy stopped in the last 24 hours, and in all. | **Inspection** |
| **High risk** | What the engine rated as high risk in the last 24 hours, and in all. | **Inspection** |
| **Waiting for a person** | Requests a gateway holds until somebody approves or denies them. | **Approvals** |
| **Contained** | Conversations a Security Policy stopped. Shown with `quarantines:read`. | **Inspection**, **Contained** |
| **Nodes** | Gateways and engines that are online. | **Runtime Configuration** |

## See what needs a person

**Needs a person** says **Nothing needs you** when there is nothing to do. Otherwise it lists:

| Row | What to do |
| --- | --- |
| Requests wait for a person | Decide them before their time is over. See [Approve or deny a request](../approvals/decide-an-approval.md). |
| Conversations are contained | Release the ones that were a mistake. See [Contain a conversation](../inspection/contain-a-conversation.md). |
| A gateway looks at nothing | Its Node Policy turned inspection off. Turn on **Inspect traffic**. See [Inspection](../runtime-configuration/configure-gateway-and-engine.md#inspection). |
| A Node runs without a detection model | Attacks it has not seen before can pass. See [Detection Models](../detection-models/README.md). |
| A policy only observes | It records what it would do and stops nothing. Set it to **Enforce** when you trust it. See [Choose the traffic](../security-policies/build-a-policy.md#choose-the-traffic). |
| A policy has changes to publish | Nodes still use the published version. See [Publish a policy](../security-policies/publish-a-policy.md). |

## See what is behind the decisions

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-why-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview-why.webp" alt="The middle of the Frontier Overview with four lists: why the firewall stepped in, what was found, and the apps and the models with their decisions"></picture><figcaption><p>What is behind the decisions</p></figcaption></figure>

1. **Why it stepped in** ranks the rules and checks behind the decisions.
2. **What was found** also counts what a policy let through. A kind of data that is found often and that no policy handles is worth a look.
3. **Apps** counts the decisions for each app, and how many of them did not go through. Select one to open it.
4. **Models** does the same for each model.

## Check Nodes and the last decisions

<figure><picture><source srcset="../.gitbook/assets/frontier-overview-low-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-overview-low.webp" alt="The lower part of the Frontier Overview with the chart of the policies that decided most, the chart of Node health by role, and the table of the last decisions"></picture><figcaption><p>Policies, Node health and the last decisions</p></figcaption></figure>

1. **Policies that decided most (count)** ranks the Security Policies. Select a bar to open the policy.
2. **Node health by role (count)** counts the gateways and engines that are **Online**, **Degraded**, **Offline** or **Unknown**. Select it to open **Runtime Configuration**.
3. **Last decisions** lists what the gateways did most recently, with the reason, the policy, the app, the model and the risk. Select a decision to open its conversation, when it is kept.
4. **All conversations** opens **Inspection**. See [Inspection](../inspection/README.md).

## Who can do what

| Action | Permission |
| --- | --- |
| Open the **Overview** | `alerts:read` |
| See the decisions over time, what is behind them and the last ones | `policies:read` |
| See the contained conversations | `quarantines:read` |
| See Node health | `nodes:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Frontier analytics needs an Indexer.** | No Indexer is enrolled, so there is nowhere to read decisions from. Node health still shows. | Select **Add Indexer**. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| **The Indexer estate cannot be reached.** | The Indexers do not answer. Gateways go on deciding, and Node health stays current. | Select **Review Indexers**. |
| **No policy decided anything in 24 hours** | No gateway checked traffic in the last day. | Check that an app sends its traffic to a gateway. See [Send an app's traffic through a gateway](../connected-apps/send-traffic.md). |
| **No Node is reporting** | No Node runs a gateway or an engine yet. | See [Before you begin](../before-you-begin.md#a-node-with-the-frontier-roles). |

## Next steps

- [Inspection](../inspection/README.md)
- [Security Policies](../security-policies/README.md)
- [Approvals](../approvals/README.md)
