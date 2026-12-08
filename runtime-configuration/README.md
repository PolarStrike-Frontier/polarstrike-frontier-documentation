---
description: "See the applications Frontier protects and the Nodes that inspect them, route a gateway to its model, and find the Node Policies and runtime pools of the Frontier roles."
tags: [Frontier, Runtime Configuration, Node]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Runtime Configuration

**Runtime Configuration** is where you see and set up the Nodes that inspect AI traffic: which applications they protect, whether they are healthy, where each gateway sends the traffic it lets through, and the Node Policies and runtime pools their roles run with.

| You want to | Read |
| --- | --- |
| Check the Nodes and the applications they protect | [Read the fabric](#read-the-fabric) |
| Tell a gateway where the model is | [Route a gateway to its model](#route-a-gateway-to-its-model) |
| Find the Node Policies of the Frontier roles | [Find the runtime policies](#find-the-runtime-policies) |
| Change how the gateway and engine behave | [Configure the gateway and engine roles](configure-gateway-and-engine.md) |
| Share engines or ingestors between gateways | [Create a runtime pool](create-a-runtime-pool.md) |

Open **Infrastructure**, then **Runtime Configuration**. The page has three tabs: **Fabric**, **Runtime Policies** and **Runtime Pools**.

## Read the fabric

**Fabric** shows the whole runtime on one page.

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-fabric.webp" alt="The Fabric tab of Runtime Configuration with the Nodes healthy, Need attention and Offline counters, the topology from applications to Nodes to the Control Plane, and the Export button"></picture><figcaption><p>Runtime Configuration, Fabric</p></figcaption></figure>

1. **Nodes healthy** counts the healthy Nodes out of all Nodes that run gateway, engine or ingestor.
2. **Need attention** counts Nodes that are degraded, still enrolling or disabled. **Offline** counts Nodes with no heartbeat, or revoked.
3. **Topology** draws the registered applications, the Nodes that run the Frontier roles, and the Control Plane they report to. Select an application to open **Connected Apps**, or a Node to open it.
4. **Export** downloads the page.

Below the topology, the **Nodes** table lists the same Nodes with their health. Select a gateway Node to open its gateway sheet.

## Route a gateway to its model

A gateway forwards the traffic it lets through to an upstream model provider. Each gateway Node has its own routes.

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-gateway-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-gateway-sheet.webp" alt="The gateway sheet of a Node with its host, its health, the Open Node button and its routes to upstream model providers"></picture><figcaption><p>A gateway Node</p></figcaption></figure>

1. **Host** and **Health** identify the Node.
2. **Open Node** opens the Node's own page under **Infrastructure**.
3. **Routes** lists where matching traffic goes. Lower **Priority** numbers are tried first.
4. **Add route** adds a route. See the steps below.

To add a route:

1. Select **Add route**.
2. Enter the **Upstream URL** of the model provider.
3. Optionally limit the route with **Match host (optional)** and **Match path prefix (optional)**.
4. Set the **Priority**, and the **Probe path**, **Interval (s)** and **Timeout (ms)** the gateway uses to check that the provider answers.
5. Select **Save route**.

The route is saved in the Control Plane at once. The gateway fetches its enabled routes on its own, so **Last reported health** stays empty until it has checked the provider.

## Find the runtime policies

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-policies.webp" alt="The Runtime Policies tab with the search box, the Status filter, the Create node policy button and the Node Policies that run Frontier roles"></picture><figcaption><p>Runtime Configuration, Runtime Policies</p></figcaption></figure>

1. **Runtime Policies** lists the Node Policies that run Frontier roles.
2. **Search node policies** finds a policy by its name, namespace or description. **Status** keeps **Active** or **Draft** policies.
3. **Create node policy** starts a new Node Policy for the Frontier roles. See [Configure the gateway and engine roles](configure-gateway-and-engine.md).
4. **Nodes** counts the Nodes that use the policy, and **Revision** its current revision.
5. Select a policy to open and change it.

## Who can do what

| Action | Permission |
| --- | --- |
| See Runtime Configuration | `nodes:read` |
| Add a gateway route, create or change a Node Policy or a runtime pool | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Node runs this yet** | No Node has a policy with a Frontier role. | Select **Add Node**, then give the Node a Node Policy with the gateway role. See [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md). |
| **No connected app** in the topology | No application is registered. | Register one. See [Register a connected app](../connected-apps/register-an-app.md). |
| **No routes** on a gateway | The gateway does not know where the model is. | Add a route. |

## Next steps

- [Configure the gateway and engine roles](configure-gateway-and-engine.md)
- [Create a runtime pool](create-a-runtime-pool.md)
- [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md)
