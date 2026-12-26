---
description: "Connect an application, give it a gateway key and a Security Policy of its own, and change its names later."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Connect an app

Connect each application that talks to a model, so that policies can treat its traffic on its own and every conversation says which app it came from.

| You want to | Read |
| --- | --- |
| Add an application | [Connect the app](#connect-the-app) |
| Make sure nobody else can pretend to be it | [Give it a key](#give-it-a-key) |
| Give it rules of its own | [Give it a Security Policy](#give-it-a-security-policy) |
| Change its names | [Change the app](#change-the-app) |

## Connect the app

Open **AI Firewall**, then **Connected Apps**, and select **Connect an app**.

<figure><picture><source srcset="../.gitbook/assets/frontier-app-connect-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-app-connect.webp" alt="The Connect an app sheet with the Name and Short name fields"></picture><figcaption><p>Connect an app</p></figcaption></figure>

1. **Name** is how people know the app, for example **Support assistant**.
2. **Short name** is what policies, gateway keys and the app itself call it, for example `support-assistant`. It is made from the name, and you can change it. Use lowercase letters, numbers and dashes. An app that already sends a name keeps it, whatever its letters.
3. **Connect app** adds it.

**Owner** and **What it is for** tell your colleagues whom to ask when a policy stops something. Both are optional.

Then point the app at your gateway. See [Send an app's traffic through a gateway](send-traffic.md).

## Give it a key

A key that stands for an app settles who is calling, whatever the request says. Open the Node Policy of your gateways, go to **Caller keys**, add a key for an app, and choose the app under **Stands for**. See [Caller keys](../runtime-configuration/configure-gateway-and-engine.md#caller-keys).

## Give it a Security Policy

1. Create a policy, or open one. See [Build a policy](../security-policies/build-a-policy.md).
2. Select **Applies to** and choose the app under **Apps**. A new policy asks for it when you create it.
3. Make sure it [runs on](../security-policies/choose-where-a-policy-runs.md) the Node Policy of the gateway the app uses.
4. Publish the policy, and [put it above](../security-policies/README.md#change-the-order) the policies that apply to everything.

The sheet of the app then lists the policy first.

## Change the app

Select the app, then **Edit**. Changing the **Short name** does not change it in the places that use it. The sheet says which Security Policies and keys still use the old one, so you can correct them.

## Who can do what

| Action | Permission |
| --- | --- |
| Connect an app | `apps:create` |
| Change an app | `apps:update` |
| Give it a key in a Node Policy | `nodes:manage` |
| Give it a Security Policy | `policies:update` and `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The short name is refused as taken | Another app in this tenant has it. | Choose another **Short name**. |
| The short name is refused as not right | It has capitals, spaces or other characters. | Use lowercase letters, numbers and single dashes. |

## Next steps

- [Send an app's traffic through a gateway](send-traffic.md)
- [Build a policy](../security-policies/build-a-policy.md)
- [Inspection](../inspection/README.md)
