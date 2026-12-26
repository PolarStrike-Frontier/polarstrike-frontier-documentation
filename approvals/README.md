---
description: "See the questions and answers a gateway holds for a person, how much time is left for each, and what was decided before."
tags: [Frontier, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Approvals

Some requests are too risky to pass and too important to refuse. A Security Policy can answer them with **Ask a person**: the gateway holds the question or the answer, and the app waits while somebody decides. **Approvals** lists what waits, with the time that is left.

| You want to | Read |
| --- | --- |
| See what waits for a decision | [See what waits](#see-what-waits) |
| Read what was decided | [Read past decisions](#read-past-decisions) |
| Approve or deny a request | [Approve or deny a request](decide-an-approval.md) |
| Make a policy ask a person | [Add rules](../security-policies/build-a-policy.md#add-rules) |

Open **AI Firewall**, then **Approvals**.

## See what waits

<figure><picture><source srcset="../.gitbook/assets/frontier-approvals-waiting-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approvals-waiting.webp" alt="The Waiting view of Approvals with held questions and answers, why each is held, the Security Policy, the app, the risk and the time left"></picture><figcaption><p>Approvals, Waiting</p></figcaption></figure>

1. **Waiting** lists what nobody has decided yet. What runs out first is on top. **Decided** lists the rest.
2. **Held** says whether it is a question to the model or an answer of the model, and what the engine found in it.
3. **Time left** counts down to the moment the gateway refuses it.
4. Select a row to read the request and decide. Every decision is made there, with the text in front of you. See [Approve or deny a request](decide-an-approval.md).

The list follows the gateways by itself. How long a request may wait is set in the policy, with **Refused after** under **What callers read**. See [Write the replies](../security-policies/build-a-policy.md#write-the-replies).

{% hint style="info" %}
Nothing held is ever passed on without an approval. If nobody decides in time, or the gateway cannot reach the Control Plane, the gateway refuses it.
{% endhint %}

## Read past decisions

<figure><picture><source srcset="../.gitbook/assets/frontier-approvals-decided-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-approvals-decided.webp" alt="The Decided view of Approvals with approved and denied requests and one that nobody decided in time, who decided, when, and what happened then"></picture><figcaption><p>Approvals, Decided</p></figcaption></figure>

1. **Decision** is **Approved** or **Denied** with the name of the person, or **Nobody decided in time**.
2. **Decided** says when, and how long it had waited.
3. **What happened then** says whether the gateway got the decision while it still held the request.

| What happened then | Meaning |
| --- | --- |
| **It went on** | The approval reached the gateway in time. |
| **On its way** | The gateway has not confirmed it yet. |
| **It came too late** | Nothing waited any more. The app had given up, or the time had run out on the gateway. |
| **It was refused** | Somebody denied it, or nobody decided in time. |
| **It did not arrive in time** | The gateway never confirmed the decision. It refused the request when the time was over. |

A request leaves the list 90 days after somebody decided it or its time ran out. The audit trail keeps the request and the decision.

## Who can do what

| Action | Permission |
| --- | --- |
| See **Approvals** | `approvals:read` |
| Approve | `approvals:approve` |
| Deny | `approvals:deny` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing waits** although you expect a request | No policy that is on asks a person for it, or a stricter rule stopped it first. | Run the text in [Try it](../security-policies/try-a-policy.md) and read which rule decided. |
| Many requests ran out of time | Nobody was there to decide. | Give the policy a longer **Refused after**, or let it block what is never approved. |

## Next steps

- [Approve or deny a request](decide-an-approval.md)
- [Build a policy](../security-policies/build-a-policy.md)
- [Read a conversation live](../inspection/inspect-a-conversation.md)
