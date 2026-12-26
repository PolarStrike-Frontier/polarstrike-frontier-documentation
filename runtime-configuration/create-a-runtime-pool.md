---
description: "Put engines on several Nodes into one pool, so that many gateways share them and the work goes on when one fails."
tags: [Frontier, Runtime pool, Engine]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Share engines in a pool

The models of an engine need a lot of compute. A pool puts the engines of several Nodes together, so that small gateways close to your apps can share a few large engines, and the work goes on when one of them fails.

You do not need a pool to start. An engine on the same Node as the gateway is faster, and without a pool a gateway asks any connected engine when it has none of its own.

| You want to | Read |
| --- | --- |
| See the pools and their health | [See the pools](#see-the-pools) |
| Create a pool | [Create the pool](#create-the-pool) |
| Add engines to it | [Add engines](#add-engines) |
| Make gateways use it | [Use the pool in a Node Policy](#use-the-pool-in-a-node-policy) |

Open **Infrastructure**, then **Runtime Configuration**, then **Runtime Pools**.

## See the pools

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-pools-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-pools.webp" alt="The Runtime Pools tab with the Create pool button and the pools with their description, the engines that answer and the requests each engine takes"></picture><figcaption><p>Runtime Configuration, Runtime Pools</p></figcaption></figure>

1. **Create pool** adds one.
2. **Engines that answer** counts the healthy engines out of all in the pool.
3. **Requests at once** is the limit for each engine, when you set one.
4. Select a pool to change it.

## Create the pool

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-pool-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-pool-create.webp" alt="The Create runtime pool sheet with the name, the description and the number of requests one engine checks at once"></picture><figcaption><p>Create runtime pool</p></figcaption></figure>

1. **Name** must be unique in the tenant.
2. **Requests one engine checks at once** keeps a single engine from taking on too much. Further requests go to another engine of the pool. 0 sets no limit.
3. **Create pool** creates it without engines.

## Add engines

Select the pool. Under **Members**, search a Node by its name, set its **Priority** and select **Add**. Only Nodes that run an engine can join. **Priority** in the row of a member changes it later. With **By priority** in the Node Policy, the engine with the lowest number is asked first.

You can turn off a member and keep it in the pool, or remove it. The gateways notice within half a minute, and requests on their way finish.

## Use the pool in a Node Policy

A pool does nothing until a gateway uses it.

1. Open the Node Policy of your gateways and select **Gateway**.
2. Under **Inspection**, choose the pool as **Engine pool**.
3. Under **Which engine is asked first**, choose **The pool first** when the Nodes also run an engine of their own. Then say how an engine is chosen, and what happens when none answers. See [Inspection](configure-gateway-and-engine.md#inspection).
4. Select **Save draft**, then **Publish to nodes**.

The engine that answers works by the **Engine** settings of its own Node Policy, and looks for what is in the [Detection Library](../detection-library/README.md). The decision is still made by the Security Policies on the gateway.

To delete a pool, first take it out of every Node Policy and remove its members.

## Who can do what

| Action | Permission |
| --- | --- |
| See the pools | `nodes:read` |
| Create, change or delete a pool, add or remove engines | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No runtime pools** | There is no pool yet. | Select **Create pool**, if you need one. |
| A Node is missing from the list | It runs no engine, or it is in the pool already. | Give the Node the engine role in its Node Policy. |
| **Engines that answer** shows 0 | No engine in the pool is healthy. Gateways ask their own engine, or stop the requests. | Open the Nodes under **Fabric** and look at their health. |

## Next steps

- [Set up a gateway and its engine](configure-gateway-and-engine.md)
- [Detection Models](../detection-models/README.md)
- [Node roles](/docs/platform/reference/node-roles.md)
