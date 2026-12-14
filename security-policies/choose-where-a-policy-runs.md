---
description: "Assign a Security Policy to one, several or all Node Policies, from the policy or from the Node Policy, and see which gateways read it."
tags: [Frontier, Security Policies, Node Policy]
publishedAt: "2026-12-12"
updatedAt: "2026-12-13"
---

# Choose where a policy runs

A Security Policy runs on Node Policies. Every gateway of a Node Policy reads the Security Policies that run on it, in the order of the list. One Security Policy can run on any number of Node Policies, and one Node Policy can have any number of Security Policies.

| You want to | Read |
| --- | --- |
| Assign one policy to several Node Policies | [Start from the Security Policy](#start-from-the-security-policy) |
| Decide everything one Node Policy has | [Start from the Node Policy](#start-from-the-node-policy) |
| Check that the gateways have it | [Check the gateways](#check-the-gateways) |
| Know what an engine does with a policy | [What engines do](#what-engines-do) |

A new policy runs on every Node Policy, unless you choose otherwise when you create it. The **Default policy** always runs everywhere, so no gateway is ever without a policy.

## Start from the Security Policy

Open the policy, then **Runs on**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-runs-on-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-runs-on.webp" alt="The Runs on view of a Security Policy with the Node Policies that have it, their roles, gateways and engines, and the gateways that read it"></picture><figcaption><p>Where a policy runs</p></figcaption></figure>

1. **Node Policies** lists the ones that have this policy. Select one to open it.
2. **Read before this one** names the policies a gateway there reads first. One of them decides when it applies to the same request.
3. **Choose Node Policies**, beside the search, opens the choice.
4. **Gateways** lists every gateway that reads the policy.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-runs-on-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-runs-on-sheet.webp" alt="The sheet that chooses where a policy runs, with Every Node Policy, Chosen ones, and the Node Policies to tick"></picture><figcaption><p>Choose the Node Policies</p></figcaption></figure>

1. **Every Node Policy** also covers the ones that are added later.
2. **Chosen ones** covers only the ones you tick. With none ticked, the policy runs nowhere.
3. Each Node Policy says how many gateways it has, and which other policies it already has.
4. **Save** puts the choice in force at once. There is nothing to publish.

## Start from the Node Policy

Open **Infrastructure**, then **Runtime Configuration**, select the Node Policy, and go to **Security Policies**.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-security-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-security.webp" alt="The Security Policies section of a Node Policy with its policies in order, what each decides for, its state, and the Choose policies button"></picture><figcaption><p>The Security Policies of a Node Policy</p></figcaption></figure>

1. The table lists the policies its gateways read, in order.
2. **Runs here because** says whether the policy was chosen for this Node Policy or runs everywhere.
3. **Choose policies** adds and removes policies.

A policy that runs everywhere cannot be taken from one Node Policy alone. Select **Change** beside it to choose its Node Policies first.

The choice takes effect at once. It is not part of the revision of the Node Policy, so you do not save or publish the Node Policy for it.

## Check the gateways

Under **Gateways** in **Runs on**, the column **Policies** says what each gateway last reported:

| Policies | Meaning |
| --- | --- |
| **In force** | It uses the policies as they are published. |
| **Kept copy** | It started without the Control Plane and uses the copy it kept. It takes the new one when the connection is back. |
| **Version before** | It could not use what it was given, and goes on with what it had. |
| **No report** | It has not said anything yet. |

A connected gateway takes a change within a second or two.

## What engines do

A gateway decides, and an engine checks. The engine runs the checks a gateway asks for and says what it found, and the policy of that gateway says what happens. So a Node Policy that has only engines has no Security Policies of its own. Its **Security Policies** section lists the Node Policies whose gateways can ask these engines, with the policies that apply there.

## Who can do what

| Action | Permission |
| --- | --- |
| See where a policy runs | `policies:read` |
| Change where a policy runs, from either side | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The default policy runs everywhere, so no gateway is ever without a policy.** | The **Default policy** has no choice of its own. | Create another policy for the Node Policies that need something else. It is read first. |
| A Node Policy is not on the list | It has no gateway. | Give it the role **gateway** under **Information** of the Node Policy. |
| **The Security Policies of this Node Policy changed since you opened it.** | A colleague changed them while your sheet was open. | Close the sheet, read the new list and choose again. |
| A gateway is listed, and the policy decides nothing there | A policy that is read before it applies to the same traffic. | Look at **Read before this one**, then [change the order](README.md#change-the-order). |

## Next steps

- [See which policy decides](README.md#see-which-policy-decides)
- [Publish a policy](publish-a-policy.md)
- [Set up a gateway and its engine](../runtime-configuration/configure-gateway-and-engine.md)
