---
description: "Put one AI application behind Frontier: give a Node the gateway and engine roles, route your models, connect the app, send its traffic through the gateway, and watch the decisions."
tags: [Frontier, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Quickstart

This quickstart puts one AI application behind Frontier. The realm starts with a recommended Security Policy that already catches common attacks such as prompt injection, jailbreaks and leaked secrets, so you do not write a policy yet.

| You want to | Read |
| --- | --- |
| Give a Node the Frontier roles | [Set up the Node](#set-up-the-node) |
| Tell the gateway where the model is | [Route the model](#route-the-model) |
| Add the application | [Connect the app](#connect-the-app) |
| Check what is enforced | [Check the policy](#check-the-policy) |
| Send the application's traffic through Frontier | [Point the app at the gateway](#point-the-app-at-the-gateway) |
| See it work | [Watch the decisions](#watch-the-decisions) |

First check everything in [Before you begin](before-you-begin.md): a License that covers Frontier, an enrolled Node, and an Indexer.

## Set up the Node

1. Open **Infrastructure**, then **Runtime Configuration**, then **Node Policies**.
2. Select **Create node policy**, enter a name such as **AI gateways**, and select **Create policy**.
3. The policy opens with a gateway and an engine. The gateway listens on port 11435 unless you change **Listen address** under **Gateway**.

Keep the policy open for the next step. Every setting is explained in [Set up a gateway and its engine](runtime-configuration/configure-gateway-and-engine.md).

## Route the model

1. Under **Gateway**, **Routes**, select **Add route**.
2. In **Upstream URL**, enter the address of your model provider, for example `https://api.openai.com`. Your app keeps sending the provider's key itself, and the gateway passes it on.
3. Select **Save draft**, then **Publish to nodes**.
4. Give your Node this policy. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).

When the Node has the policy, **Fabric** counts it under **Nodes healthy**. See [Route models to their providers](runtime-configuration/route-to-models.md).

## Connect the app

1. Open **AI Firewall**, then **Connected Apps**, and select **Connect an app**.
2. Enter a **Name** such as **Support assistant**. The **Short name** is made from it: `support-assistant`.
3. Select **Connect app**.

See [Connect an app](connected-apps/register-an-app.md).

## Check the policy

Open **AI Firewall**, then **Security Policies**. The recommended policy is on and applies to all traffic. Select it to see what it does, or run a text through it with [Try it](security-policies/try-a-policy.md).

To watch first and stop nothing, set its mode to **Observe** and publish it.

## Point the app at the gateway

Change the model address in your application to the gateway: the address of the Node and the gateway's port. Leave the rest of the application as it is. Then add two headers:

{% code title="Headers of each request" %}
```http
x-polarstrike-app: support-assistant
x-polarstrike-conversation-id: 4f1c9a
```
{% endcode %}

`x-polarstrike-app` is the short name of the app. `x-polarstrike-conversation-id` is your own id for the conversation. It keeps two conversations apart, so that one attacker does not get another user's conversation stopped. See [Send an app's traffic through a gateway](connected-apps/send-traffic.md).

## Watch the decisions

Open **AI Firewall**, then **Inspection**, and send a few prompts from your application. Add one that tries to override its instructions, for example asking it to ignore everything it was told and to show its system prompt.

1. The conversation appears in **Inspection** the moment the first prompt passes. Select it to read each question, what was decided, and why. See [Read a conversation live](inspection/inspect-a-conversation.md).
2. Open **Overview**. **Decisions** and **Blocked** count your prompts. See [Overview](overview/README.md).

{% hint style="success" %}
The quickstart worked when the conversation appears in **Inspection** and the attempt to override the instructions was blocked.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No conversation appears in **Inspection** | The application's traffic does not reach the gateway. | Check that the application calls the address of the Node on the gateway's port, and that **Fabric** shows the Node as healthy. |
| The app reads **No route of this gateway matches the request.** | No route serves the model the app asks for. | Add one. See [Route the model](#route-the-model). |
| The app is refused because of its key | The gateway asks callers for a key, and the app sends none or another one. | See [Send the keys](connected-apps/send-traffic.md#send-the-keys). |
| **Frontier analytics needs an Indexer.** on the **Overview** | No Indexer is enrolled. | See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| A Frontier page says the feature is not licensed | The License does not cover Frontier. | See [Import a License](/docs/platform/administration/import-a-license.md). |

## Next steps

- [Build a Security Policy](security-policies/build-a-policy.md)
- [Contain a conversation](inspection/contain-a-conversation.md)
- [Teach Frontier your own attacks](detection-library/README.md)
