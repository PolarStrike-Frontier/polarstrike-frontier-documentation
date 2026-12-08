---
description: "See the requests a gateway holds for a person's decision, how much time is left on each, and what was decided before."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Approvals

Some requests are too risky to pass and too important to refuse outright. A Security Policy can answer such a request with **Challenge**: the gateway then holds it, and the application waits while a person decides. **Approvals** lists those requests, with the time left to decide each one.

| You want to | Read |
| --- | --- |
| See what waits for a decision | [See the waiting requests](#see-the-waiting-requests) |
| Read what was decided | [Read past decisions](#read-past-decisions) |
| Approve or deny a request | [Decide an approval request](decide-an-approval.md) |

Open **AI Firewall**, then **Approvals**.

## See the waiting requests

<figure><picture><source srcset="../.gitbook/assets/frontier-approvals-waiting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approvals-waiting.webp" alt="The Waiting tab of Approvals with three held gateway requests, their risk, who requested them, when, their state and the time left"></picture><figcaption><p>Approvals, Waiting</p></figcaption></figure>

1. **Waiting** lists the requests nobody has decided yet. The request whose time runs out first is on top.
2. **Decided** lists the requests that were approved, denied or ran out of time.
3. **Search requests** finds a request by its name or by who asked.
4. **Risk** is how risky the engine rated the request, from 0 to 100.
5. **Time left** counts down to the moment the gateway gives up and refuses the request. Under two minutes it adds **expiring soon**, and under thirty seconds **expires imminently**.
6. Select a row to read the request and decide. See [Decide an approval request](decide-an-approval.md).

| Column | Shows |
| --- | --- |
| **Request** | What the gateway asks to do. A held request from a Security Policy reads **gateway.challenge**. |
| **Risk** | The engine's risk score, or **Not reported**. |
| **Requested by** | Who asked. A request a gateway holds reads **A gateway**. |
| **Requested** | When the request arrived. |
| **State** | **pending** while it waits. |
| **Time left** | Minutes left, or minutes and seconds in the last minute. **No deadline** when the request has none. |

The list updates by itself while it is open. When more requests wait than the page can show, a line above the table says how many of them are listed.

{% hint style="info" %}
Nothing is ever forwarded without an approval. If nobody decides in time, or the gateway cannot reach the Control Plane, the gateway refuses the request with the challenge reply.
{% endhint %}

## Read past decisions

<figure><picture><source srcset="../.gitbook/assets/frontier-approvals-decided-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approvals-decided.webp" alt="The Decided tab of Approvals with approved, denied and expired requests, who decided them, when, and the delivery result"></picture><figcaption><p>Approvals, Decided</p></figcaption></figure>

1. **Decision** is **approved**, **denied** or **expired**.
2. **Decided by** is the person who decided, or **Nobody** when the time ran out.
3. **Delivery** says whether the gateway received the decision.
4. Select a row to read the request and its decision in full.

| Delivery | Meaning |
| --- | --- |
| **Node reports that its waiting request received the decision; execution is not confirmed.** | The gateway still held the request and received your decision. |
| **Node found no active waiting request to notify.** | The request had already stopped waiting, for example because its time ran out on the Node. |
| **Queued for the node.**, **Delivery is in progress.**, **Awaiting node confirmation.** | The decision is on its way. |
| **Node reported an error.** | The Node could not act on the decision. |
| **Delivery deadline passed without confirmed receipt.** | The Node never confirmed. Treat the request as refused. |
| **No delivery command was issued.** | Nothing was sent, for example because the request expired. |

## Who can do what

| Action | Permission |
| --- | --- |
| See **Approvals** | `approvals:read` |
| Approve a request | `approvals:approve` |
| Deny a request | `approvals:deny` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing is waiting** although a policy answers **Challenge** | The gateway refuses a challenged request at once unless its Node Policy holds such requests for review. | Check the gateway settings of the Node Policy. See [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md). |
| **An active tenant session with approval read permission is required.** | You lack `approvals:read`, or you are not working in a realm. | Ask an administrator for the permission. |

## Next steps

- [Decide an approval request](decide-an-approval.md)
- [Enforcement actions](../reference/enforcement-actions.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
