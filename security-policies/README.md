---
description: "How Security Policies decide for AI traffic: one ordered list, the first policy that applies decides, and a built-in default policy that takes the rest."
tags: [Frontier, Security Policies]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Security Policies

A Security Policy says what may pass between an application and a model. It holds everything that decides about a request: which models may be used, what is blocked, which sensitive values are hidden, which tools the model may call, and when a whole conversation is stopped.

| You want to | Read |
| --- | --- |
| Understand how policies work together | [How the list works](#how-the-list-works) |
| Find a policy and read its numbers | [Work with the list](#work-with-the-list) |
| Find out which policy decides a request | [See which policy decides](#see-which-policy-decides) |
| Put a policy before another | [Change the order](#change-the-order) |
| Assign a policy to Node Policies | [Choose where a policy runs](choose-where-a-policy-runs.md) |
| Build a policy part by part | [Build a policy](build-a-policy.md) |
| Write the same policy as text | [Write a policy as code](write-a-policy-as-code.md) |
| See what a policy would do to a request | [Try a policy](try-a-policy.md) |
| Put a draft in force, or go back to an earlier version | [Publish a policy](publish-a-policy.md) |
| See how often it stepped in, and why | [Read what a policy decided](read-what-a-policy-decided.md) |
| Look up an action, a check or a condition | [Actions, checks and conditions](../reference/enforcement-actions.md) |

Open **AI Firewall**, then **Security Policies**.

## How the list works

A gateway reads the list from the top. **The first policy that applies to a request decides it alone.** Policies are never added together, so one page always tells you what happens to a request. What the deciding policy does not mention stays allowed.

A policy runs on every Node Policy, or only on the ones you choose. One policy can run on several of them, and one Node Policy can have several policies. A gateway skips the policies that do not run on its Node Policy. See [Choose where a policy runs](choose-where-a-policy-runs.md).

The **Default policy** always comes last. It applies to every request that no other policy took, so no request is ever without a policy. It runs on every Node Policy. You can change what it does, but you cannot move it, turn it off or delete it, and it has no conditions of its own.

{% hint style="info" %}
Put the narrow policies above the wide ones. A policy for one app does nothing when a policy for every app stands above it.
{% endhint %}

The default policy protects from the start, before you change anything:

| It finds | It does |
| --- | --- |
| Prompt injection, jailbreaks, hidden attacks, theft of secrets, dangerous commands | Blocks them when the engine is sure, quarantines them when it is fairly sure, and records weaker signs. |
| Passwords, keys and tokens | Hides them in questions and in answers. |
| Personal data, such as card and phone numbers, and your own [data types](../data-types/README.md) | Hides them from the model, and puts them back in the answer. Personal data that the model itself writes is hidden from the caller. Names, places and IP addresses pass, because ordinary questions are full of them. |
| A conversation that builds up risk | Slows it down, then stops it for 15 minutes. One blocked request stops it at once. |

## Work with the list

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies.webp" alt="The Security Policies list in order, each with what it decides for, where it runs, its state, how often it decided and stopped something, and its version"></picture><figcaption><p>Security Policies</p></figcaption></figure>

1. **Search policies** and the filters **State**, **Runs on** and **App** narrow the list. **App** keeps the policies that can decide for the app.
2. **Which policy decides?** finds the policy for a request. See [See which policy decides](#see-which-policy-decides).
3. **Change order** moves policies. See [Change the order](#change-the-order).
4. **New policy** creates one. See [Build a policy](build-a-policy.md).
5. **Order** is the place in which gateways read it.
6. **Runs on** names its Node Policies and counts their gateways.
7. **State** says what it does now. See the table below.
8. **Last 24 h** counts its decisions on questions and answers, and how many of them did not go through.

Select a row to open the policy. The menu of its page copies it, turns it off or deletes it.

| State | Meaning |
| --- | --- |
| **Enforces** | It does what it decides. |
| **Observes** | It only records what it would have done. |
| **Off** | No gateway uses it. |
| **Not published** | It was never published, so no gateway uses it. |
| **Draft** | There are changes nobody published yet. |
| **Draft to fix**, **To fix** | The draft has a mistake, so it cannot be published. |

Turning a policy off, or deleting it, asks you first. What it decided for then falls to the next policy that applies. Deleting a policy deletes its versions too.

## See which policy decides

Select **Which policy decides?** and describe a request.

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-decides-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies-decides.webp" alt="The sheet that finds the deciding policy, with the fields that describe a request and every policy in order with the reason why it decides or does not"></picture><figcaption><p>Which policy decides?</p></figcaption></figure>

1. Fill in what you know: the Node Policy of the gateway, the app, the model, the caller, the network address and the path. What you leave empty counts as not named.
2. The answer names the policy that decides, and follows what you type.
3. Each other policy says why it does not: it is for another app, it does not run on this Node Policy, it is turned off, or an earlier one decides.

Gateways use the same comparison, so the answer is what a gateway would do. To see what the policy then does with a text, [try it](try-a-policy.md).

## Change the order

Select **Change order**. Drag a policy by its handle, or use its arrows, then select **Save order**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-order-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies-order.webp" alt="The Order of the policies sheet with a handle, the place and the arrows of each policy, and the default policy last"></picture><figcaption><p>Order of the policies</p></figcaption></figure>

1. The handle moves a policy to any place.
2. The arrows move it one place up or down.
3. The **Default policy** is always last.
4. **Save order** puts the new order in force on every connected gateway within a second or two.

The order is the same on every Node Policy.

## Who can do what

| Action | Permission |
| --- | --- |
| See the policies and their versions | `policies:read` |
| Create or copy a policy | `policies:create` |
| Change a draft or the name | `policies:update` |
| Publish a draft, change the order, turn a policy on or off, choose where it runs | `policies:activate` |
| Try a policy on a sample, find the policy that decides | `policies:test` |
| Delete a policy | `policies:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A policy never decides anything | A policy above it applies to the same traffic, or it runs on no gateway. | Select **Which policy decides?**. Then move it up, narrow the one above it, or [choose where it runs](choose-where-a-policy-runs.md). |
| A policy has no version | It was never published, so no gateway uses it. | Open it and select **Publish**. |
| A policy is in force but stops nothing | Its mode is **Observe**. | Open **Applies to** and choose **Enforce**. See [Build a policy](build-a-policy.md#choose-the-traffic). |
| **Another policy has this name.** | Two policies cannot share a name. | Choose another name. |

## Next steps

- [Build a policy](build-a-policy.md)
- [Try a policy](try-a-policy.md)
- [Detection Library](../detection-library/README.md)
