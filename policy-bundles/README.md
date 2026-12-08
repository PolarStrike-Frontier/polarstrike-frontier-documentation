---
description: "See the Policy Bundles of the realm, what each one holds and which Node Policies carry it, and clone a bundle."
tags: [Frontier, Policy Bundles]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Policy Bundles

A Policy Bundle is a named set of Security Policies. You assign a bundle to a Node Policy, and every Node under that Node Policy enforces the bundle's policies. A Node Policy without a bundle of its own uses the realm's **Default bundle**, which holds the built-in policies. Nodes receive the bundle with their Node Policy, and the bundle's **Rollout** shows each Node that took it.

| You want to | Read |
| --- | --- |
| See the bundles | [Find a bundle](#find-a-bundle) |
| See what a bundle holds and where it is used | [Open a bundle](#open-a-bundle) |
| Start a bundle from an existing one | [Clone a bundle](#clone-a-bundle) |
| Create a bundle and assign it | [Create a bundle and assign it to a Node Policy](assign-a-bundle.md) |

Open **AI Firewall**, then **Policy Bundles**.

## Find a bundle

<figure><picture><source srcset="../.gitbook/assets/frontier-bundles-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundles.webp" alt="The Policy Bundles page with the search box, the New bundle button and the bundles with their description, source, default flag, policies and Node Policies"></picture><figcaption><p>Policy Bundles</p></figcaption></figure>

1. **Search bundles** finds a bundle by its name.
2. **New bundle** creates an empty bundle. See [Create a bundle and assign it to a Node Policy](assign-a-bundle.md).
3. **Bundle** is the bundle's name. Select a row to open it.
4. **Source** is **Built-in** for the bundle that comes with Frontier, **Custom** for one created in this realm.
5. **Default** is **Yes** for the realm's default bundle.
6. **Policies** counts the policies in the bundle, and **Node Policies** the Node Policies that carry it.

A policy can belong to several bundles at once.

## Open a bundle

<figure><picture><source srcset="../.gitbook/assets/frontier-bundle-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundle-detail.webp" alt="The Default bundle open with its key figures, the Clone, Assign to Node Policy and Add policy buttons, the section list and the policies it holds"></picture><figcaption><p>A Policy Bundle</p></figcaption></figure>

1. **Default bundle**, **Policies** and **Node Policies** describe the bundle.
2. **Clone** starts a new bundle from this one. See [Clone a bundle](#clone-a-bundle).
3. **Assign to Node Policy** makes a Node Policy enforce this bundle. See [Assign the bundle](assign-a-bundle.md#assign-the-bundle).
4. **Add policy** adds Security Policies to the bundle. See [Add policies](assign-a-bundle.md#add-policies).
5. The section list jumps to **Policies**, **Assignments**, **Rollout** and **History**.
6. **Policies** lists what the bundle enforces, with each policy's type and status. Select a policy to open it.

| Section | Shows |
| --- | --- |
| **Policies** | The policies in the bundle. Tick some and select **Remove** to take them out of the bundle. The policies themselves stay. |
| **Assignments** | The Node Policies that carry the bundle, with their revision, status and how many Nodes they have. |
| **Rollout** | Each Node under those Node Policies, with its status, **Last heartbeat**, **Node-Policy revision** and **Policy application**, so you can see that it took the bundle. |
| **History** | Who changed the bundle and when. |

A custom bundle also has **Delete**, which removes the bundle after you confirm. Its policies stay. The default bundle cannot be deleted.

## Clone a bundle

Open the bundle and select **Clone**.

<figure><picture><source srcset="../.gitbook/assets/frontier-bundle-clone-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-bundle-clone.webp" alt="The Clone sheet of a Policy Bundle with the new bundle name, the deep-copy option and the Clone bundle button"></picture><figcaption><p>Clone a bundle</p></figcaption></figure>

1. **New bundle name** names the copy. It starts as the bundle's name followed by **copy**.
2. **Deep-copy the policies (independent editable copies)** gives the copy its own copies of the policies. Without it, the copy shares the same policies, and a change to one of them applies in both bundles.
3. **Clone bundle** creates the copy. Assign it to a Node Policy for it to apply.

Deep-copy to change built-in policies for some Nodes only: edit the copies, and leave the originals as they are.

## Who can do what

| Action | Permission |
| --- | --- |
| See bundles | `policies:read` |
| Create, clone or delete a bundle, add or remove policies, assign a bundle | `policies:manage` |

Without `policies:manage`, the buttons are greyed out and say **You have read-only access to policy bundles.**

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No policy bundles** | The realm has no bundle, not even the default one. | Select **Sync bundled** on **Security Policies**, **Bundled sources**, to restore the default bundle. |
| **No Node Policies carry this bundle** | The bundle is not assigned yet. | Select **Assign to Node Policy**. |
| **Nothing to roll out yet** | No Node Policy carries the bundle, so no Node takes it. | Assign the bundle first. |

## Next steps

- [Create a bundle and assign it to a Node Policy](assign-a-bundle.md)
- [Security Policies](../security-policies/README.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
