---
description: "See the Nodes that check your AI traffic and the applications they protect, and find the Node Policies and engine pools they run with."
tags: [Frontier, Runtime Configuration, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Runtime Configuration

Two roles of a Node do the work of Frontier. The **gateway** takes the requests of your applications, asks an engine about them and passes them on to the model. The **engine** reads the texts with its signatures and [detection models](../detection-models/README.md). One Node can run both, or a few large Nodes can run the engine for many gateways.

**Runtime Configuration** shows these Nodes and how they are set up. What they decide is set in [Security Policies](../security-policies/README.md).

| You want to | Read |
| --- | --- |
| Check the Nodes and the applications they protect | [Read the fabric](#read-the-fabric) |
| See where a gateway sends its traffic | [Open a gateway](#open-a-gateway) |
| Tell a gateway which provider serves which model | [Route models to their providers](route-to-models.md) |
| Set the address, the keys, the limits and the engine | [Set up a gateway and its engine](configure-gateway-and-engine.md) |
| Share engines between gateways | [Share engines in a pool](create-a-runtime-pool.md) |

Open **Infrastructure**, then **Runtime Configuration**. The page has three tabs: **Fabric**, **Node Policies** and **Runtime Pools**.

## Read the fabric

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-fabric.webp" alt="The Fabric tab of Runtime Configuration with the Nodes healthy, Need attention and Offline counters, the topology from applications to Nodes to the Control Plane, and the Export button"></picture><figcaption><p>Runtime Configuration, Fabric</p></figcaption></figure>

1. **Nodes healthy** counts the healthy Nodes out of all Nodes that run a gateway or an engine.
2. **Need attention** counts Nodes that are degraded, still enrolling or disabled. **Offline** counts Nodes with no heartbeat, or revoked.
3. **Topology** draws the connected applications, the Nodes, and the Control Plane they report to. Select an application or a Node to open it.
4. **Export** downloads the page.

Below the topology, **Nodes** lists the same Nodes with their health.

## Open a gateway

Select a gateway under **Nodes**.

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-gateway-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-gateway-sheet.webp" alt="The gateway sheet of a Node with its host, its health, the Open Node button, the routes of its Node Policy with this Node's health for each, and the Edit in Node Policy button"></picture><figcaption><p>A gateway</p></figcaption></figure>

1. **Host** and **Health** identify the Node.
2. **Open Node** opens the Node's own page.
3. **Routes** lists where the gateway sends its traffic, with the health and the latency this Node measures for each.
4. **Edit in Node Policy** opens the Node Policy, where routes are added and changed.

## Find the Node Policies

A Node Policy holds the settings of every Node that uses it.

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-policies.webp" alt="The Node Policies tab with the search box, the Status filter, the Create node policy button and the Node Policies that run Frontier roles"></picture><figcaption><p>Runtime Configuration, Node Policies</p></figcaption></figure>

1. **Node Policies** lists the Node Policies that run a gateway or an engine.
2. **Search node policies** finds one by its name or description.
3. **Create node policy** starts a new one. See [Set up a gateway and its engine](configure-gateway-and-engine.md).
4. **Nodes** counts the Nodes that use it.
5. Select a Node Policy to open it.

## Who can do what

| Action | Permission |
| --- | --- |
| See Runtime Configuration | `nodes:read` |
| Create or change a Node Policy, a route or a pool | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Node runs this yet** | No Node has a Node Policy with a gateway or an engine. | Select **Add Node**, then give the Node such a policy. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md). |
| **No connected app** in the topology | No application is connected. | Connect one. See [Connect an app](../connected-apps/register-an-app.md). |
| **No routes** on a gateway | Its Node Policy says nothing about where the models are, so it refuses AI traffic. | Add one. See [Route models to their providers](route-to-models.md). |
| "No Node Policy applies to this Node, so it has no routes." | The Node has no policy of its own and its groups have no default. | Give the Node a Node Policy. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md). |

## Next steps

- [Route models to their providers](route-to-models.md)
- [Set up a gateway and its engine](configure-gateway-and-engine.md)
- [Send an app's traffic through a gateway](../connected-apps/send-traffic.md)
