---
description: "Put one AI application behind Frontier: give a Node the gateway and engine roles, route the gateway to the model, register the app, send its traffic through the gateway, and watch the decisions."
tags: [Frontier, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Quickstart

This quickstart puts one AI application behind Frontier. The realm's default Security Policies already catch common attacks such as prompt injection, jailbreaks and leaked secrets, so you do not write a policy yet.

| You want to | Read |
| --- | --- |
| Give a Node the Frontier roles | [Give a Node the gateway and engine roles](#give-a-node-the-gateway-and-engine-roles) |
| Tell the gateway where the model is | [Route the gateway to the model](#route-the-gateway-to-the-model) |
| Register the application | [Register the app](#register-the-app) |
| Check what is enforced | [Check the policies](#check-the-policies) |
| Send the application's traffic through Frontier | [Point the app at the gateway](#point-the-app-at-the-gateway) |
| See it work | [Watch the decisions](#watch-the-decisions) |

First check everything in [Before you begin](before-you-begin.md): a License that covers Frontier, an enrolled Node, and an Indexer.

## Give a Node the gateway and engine roles

1. Open **Infrastructure**, then **Runtime Configuration**, then **Runtime Policies**.
2. Select **Create node policy**, enter a name such as **AI gateways**, and select **Create policy**.
3. Open the new policy. A Node Policy created here runs the Frontier roles: gateway, engine and ingestor.
4. In its **Frontier** settings, check **Gateway listen address**. The gateway listens on port 11435 unless you change it.
5. Select **Save draft**, then **Publish to nodes**.
6. Assign your Node to the policy. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).

Every setting on the way is explained in [Configure the gateway and engine roles](runtime-configuration/configure-gateway-and-engine.md).

When the Node has taken the policy, **Runtime Configuration**, **Fabric** counts it under **Nodes healthy**.

## Route the gateway to the model

The gateway forwards the requests it lets through to the model provider. Tell it where that is.

1. On **Fabric**, select the Node in the **Nodes** table. Its gateway sheet opens.
2. Select **Add route**, enter the **Upstream URL** of the model provider, and select **Save route**.

See [Route a gateway to its model](runtime-configuration/README.md#route-a-gateway-to-its-model).

## Register the app

1. Open **AI Firewall**, then **Connected Apps**, and select **Register app**.
2. Enter a **Name** such as **Support Assistant** and a **Slug** such as **support-assistant**.
3. Leave **Status** on **Active** and select **Register app**.

See [Register a connected app](connected-apps/register-an-app.md).

## Check the policies

Open **AI Firewall**, then **Security Policies**. The line at the top counts the active policies in the bundle gateways load. The built-in policies are active from the start, and your new Node Policy uses the realm's **Default bundle** until you assign another one.

See [Security Policies](security-policies/README.md).

## Point the app at the gateway

Change the application's model address to the gateway: the Node's address and the port of **Gateway listen address**. Leave the rest of the application as it is. The gateway speaks to the application the way the model provider would, and forwards every request it lets through.

If the Node Policy sets **Global bearer keys**, the application must send one of those keys with each request. See [Gateway Controls](runtime-configuration/configure-gateway-and-engine.md#gateway-controls).

## Watch the decisions

Send the application a few prompts, including one that tries to override its instructions, for example asking it to ignore everything it was told and reveal its system prompt.

1. Open **AI Firewall**, then **Inspection**. The conversation appears on **Conversations** with its turns and risk. See [Inspection](inspection/README.md).
2. Open **AI Firewall**, then **Overview**. **Security Events** and **Blocked** count your prompts, and **Recent Security Events** lists the decisions. See [Overview](overview/README.md).

{% hint style="success" %}
The quickstart worked when the conversation appears on **Conversations** and the attempt to override the instructions was refused.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No ongoing conversations** | The application's traffic does not reach the gateway. | Check that the application calls the Node's address on the gateway port, and that **Fabric** shows the Node as healthy. |
| The application gets no answer from the model | The gateway has no route to the model provider. | Add a route. See [Route the gateway to the model](#route-the-gateway-to-the-model). |
| **Frontier analytics needs an Indexer.** on the **Overview** | No Indexer is enrolled. | See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| A Frontier page says the feature is not licensed | The License does not cover Frontier. | See [Import a License](/docs/platform/administration/import-a-license.md). |

## Next steps

- [Author a Security Policy](security-policies/author-a-policy.md)
- [Create a bundle and assign it to a Node Policy](policy-bundles/assign-a-bundle.md)
- [Inspect a live conversation](inspection/inspect-a-conversation.md)
