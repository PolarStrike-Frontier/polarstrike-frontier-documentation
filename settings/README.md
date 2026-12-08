---
description: "Set where Nodes reach the Control Plane, what they send about themselves, and whether more Nodes may join."
tags: [Frontier, Settings, Node]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Settings

**Frontier Settings** holds what every Node that inspects AI traffic is told: where it reaches the Control Plane, what it sends about itself, and whether more Nodes may join. What the Nodes enforce is set in [Security Policies](../security-policies/README.md), and how each role runs is set in [Runtime Configuration](../runtime-configuration/README.md).

Open **Settings**, then **Nodes**.

## Change the Node settings

<figure><picture><source srcset="../.gitbook/assets/frontier-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-settings.webp" alt="Frontier Settings on the Nodes section with the Connection, Monitoring and Enrollment groups and the save bar"></picture><figcaption><p>Frontier Settings, Nodes</p></figcaption></figure>

1. **Nodes** is the only section. Its settings apply to every Node of the realm.
2. **Control Plane URL** is the address every Node uses to reach the Control Plane. Every host must be able to reach it.
3. **Node download URL** is where the install command fetches the Node from.
4. **Logs** and **Metrics** choose whether Nodes send their own log and their CPU, memory and throughput figures.
5. **Allow new Nodes** lets new Nodes join. When it is off, every install token is refused.
6. **Maximum Nodes** caps how many Nodes the realm may have, from 1 to 100,000.
7. **Save settings** keeps your changes. The bar above the settings counts your unsaved changes, and **Discard changes** puts them back.

Until someone saves for the first time, the bar says **Nothing is saved yet: the built-in values are in force.**

{% hint style="info" %}
Turn **Allow new Nodes** off when every Node you need is enrolled. A stolen install token then cannot add a Node.
{% endhint %}

## Who can do what

| Action | Permission |
| --- | --- |
| See the settings | `nodes:read` |
| Change them | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Changing Node settings requires the nodes:manage permission.** | You may read the settings but not change them. | Ask an administrator for `nodes:manage`. |
| **Enter the Control Plane URL.** | The address is empty. | Enter the address Nodes use to reach the Control Plane. |
| **Enter a maximum from 1 to 100,000.** | **Maximum Nodes** is outside the allowed range. | Enter a whole number from 1 to 100,000. |
| **The settings could not be saved.** | The Control Plane refused the change. The message under it says why. | Correct the value it names, then save again. |

## Next steps

- [Runtime Configuration](../runtime-configuration/README.md)
- [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md)
- [Manage tokens](/docs/platform/infrastructure/manage-tokens.md)
