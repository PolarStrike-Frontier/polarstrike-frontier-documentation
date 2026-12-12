---
description: "Publish a draft of a Security Policy with a note, turn a policy on or off, compare versions, and restore an earlier one."
tags: [Frontier, Security Policies]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Publish a policy

What you change is a draft. Gateways keep the published version until you publish the draft, so you can work on a policy for days without touching live traffic.

| You want to | Read |
| --- | --- |
| Put the draft in force | [Publish the draft](#publish-the-draft) |
| Throw the draft away | [Discard the draft](#discard-the-draft) |
| Read or restore an earlier version | [Use the versions](#use-the-versions) |
| Stop using a policy for a while | [Turn a policy off](#turn-a-policy-off) |

## Publish the draft

Open the policy and select **Publish**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-publish-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-publish.webp" alt="The publish sheet with the changes since the published version, grouped by part, and the note"></picture><figcaption><p>Publish a policy</p></figcaption></figure>

1. The sheet lists every change since the published version, in words and grouped by part of the policy. Read it before you go on.
2. **Note** is for what changed and why. It is shown in the list of versions.
3. **Publish** puts the draft in force.

Every connected gateway the policy [runs on](choose-where-a-policy-runs.md) uses the new version within a second or two. Requests already on their way finish under the version before. A gateway that cannot reach the Control Plane keeps the last version it received, also after a restart, and takes the new one when it is back.

**Publish** is greyed out while the draft has a mistake, and its tooltip says how many there are. Warnings do not stop you. The sheet lists them.

## Discard the draft

Open the menu of the policy and select **Discard draft**. The policy goes back to its published version, and what was changed since is lost.

## Use the versions

Every time a policy is published, its version is kept. Select **Versions**.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-versions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-versions.webp" alt="The Versions view of a Security Policy with the version in force on top, the note of each version and who published it"></picture><figcaption><p>The versions of a policy</p></figcaption></figure>

1. **In force** marks the version gateways use.
2. **Note** and **Published by** say why and by whom.
3. Select a version to open it.

The open version shows what restoring it would change, and the policy as it was. **Restore as draft** puts it in the place of the draft. Gateways keep the version in force until you publish, so you can still change or [try](try-a-policy.md) it first.

## Turn a policy off

Open the menu of the policy and select **Turn off**. Every connected gateway skips it within a second or two, and what it decided for falls to the next policy that applies. **Turn on** brings back its published version. The default policy cannot be turned off.

To see what a policy would do without stopping anything, keep it on and choose **Observe** instead. See [Choose the traffic](build-a-policy.md#choose-the-traffic).

## Who can do what

| Action | Permission |
| --- | --- |
| Publish a draft, turn a policy on or off | `policies:activate` |
| Discard a draft, restore a version | `policies:update` |
| Read the versions | `policies:read` |

Every change is recorded with the name of the person who made it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Fix 2 problems first.** on **Publish** | The draft has mistakes. | Select the problem in the panel on the right, or open **Code**, and correct it. |
| **There is nothing new to publish.** | The draft is the same as the published version. | Nothing to do. |
| **Save the draft first.** | The last change is not saved, for example because the connection was lost. | Select **Retry** in the message above the policy. |
| A gateway does not decide by the policy at all | The policy does not run on its Node Policy, or an earlier policy decides. | Open **Runs on**. See [Choose where a policy runs](choose-where-a-policy-runs.md). |
| A gateway still decides by the old version | It cannot reach the Control Plane. | Check the Node under [Runtime Configuration](../runtime-configuration/README.md). It takes the new version when it is back. |

## Next steps

- [Inspection](../inspection/README.md)
- [Overview](../overview/README.md)
- [Permissions](../reference/permissions.md)
