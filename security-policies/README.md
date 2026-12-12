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
| Understand which policy decides | [How the list works](#how-the-list-works) |
| Find, order, copy or turn off a policy | [Work with the list](#work-with-the-list) |
| Build a policy block by block | [Build a policy](build-a-policy.md) |
| Write the same policy as text | [Write a policy as code](write-a-policy-as-code.md) |
| See what a policy would do to a request | [Try a policy](try-a-policy.md) |
| Put a draft in force, or go back to an earlier version | [Publish a policy](publish-a-policy.md) |
| Look up an action, a check or a condition | [Actions, checks and conditions](../reference/enforcement-actions.md) |

Open **AI Firewall**, then **Security Policies**.

## How the list works

A gateway reads the list from the top. **The first policy that applies to a request decides it alone.** Policies are never added together, so one page always tells you what happens to a request. What the deciding policy does not mention stays allowed.

The **Default policy** always comes last. It applies to every request that no other policy took, so no request is ever without a policy. You can change what it does, but you cannot move it, turn it off or delete it, and it has no conditions of its own.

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

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies.webp" alt="The Security Policies list in order, each with its name, the traffic it applies to, whether it enforces, and its version, and the default policy last"></picture><figcaption><p>Security Policies</p></figcaption></figure>

1. **Search policies** finds a policy by its name, an app or a model.
2. **New policy** creates one. See [Build a policy](build-a-policy.md).
3. The number is the place in the list. Drag a policy by its handle to move it.
4. The middle of a row says which traffic the policy applies to.
5. The badges say what it does now: **Enforces**, **Observes** or **Off**. **Draft** means there are changes nobody published yet, and **Draft to fix** that the draft has a mistake. A policy that was never published says **Not published**, and no gateway uses it.
6. The menu of a row opens, moves, copies, turns off or deletes the policy.
7. The **Default policy** takes everything no other policy took.

A new order is in force on every connected gateway within a second or two. While a search narrows the list, policies cannot be moved, because you would not see what they are moved past.

Turning a policy off, or deleting it, asks you first. What it decided for then falls to the next policy that applies. Deleting a policy deletes its versions too.

## Who can do what

| Action | Permission |
| --- | --- |
| See the policies and their versions | `policies:read` |
| Create or copy a policy | `policies:create` |
| Change a draft, the name or the order | `policies:update` |
| Publish a draft, turn a policy on or off | `policies:activate` |
| Try a policy on a sample | `policies:test` |
| Delete a policy | `policies:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A policy never decides anything | A policy above it applies to the same traffic. | Move it up, or narrow the one above it. |
| A policy has no version | It was never published, so no gateway uses it. | Open it and select **Publish**. |
| A policy is in force but stops nothing | Its mode is **Observe**. | Open **Applies to** and choose **Enforce**. See [Build a policy](build-a-policy.md#choose-the-traffic). |
| **Another policy has this name.** | Two policies cannot share a name. | Choose another name. |

## Next steps

- [Build a policy](build-a-policy.md)
- [Try a policy](try-a-policy.md)
- [Detection Library](../detection-library/README.md)
