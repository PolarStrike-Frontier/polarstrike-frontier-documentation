---
description: "Group engine or ingestor Nodes into a runtime pool, choose how a target is picked from it, and point a Node Policy at the pool."
tags: [Frontier, Runtime pool, Engine, Ingestor]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Create a runtime pool

A runtime pool is a set of engine or ingestor Nodes that many gateways can share. Instead of every gateway inspecting on its own Node, a gateway sends the work to a healthy member of the pool. Use a pool to move heavy inspection to larger Nodes, or to keep inspecting when one engine fails.

| You want to | Read |
| --- | --- |
| See the pools and their health | [See the runtime pools](#see-the-runtime-pools) |
| Create a pool | [Create the pool](#create-the-pool) |
| Add Nodes to a pool and change it | [Manage the pool](#manage-the-pool) |
| Make gateways use the pool | [Point a Node Policy at the pool](#point-a-node-policy-at-the-pool) |

Open **Infrastructure**, then **Runtime Configuration**, then **Runtime Pools**.

## See the runtime pools

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-pools-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-pools.webp" alt="The Runtime Pools tab with the Create pool button and two pools with their type, selection, preference, healthy members and fail-closed setting"></picture><figcaption><p>Runtime Configuration, Runtime Pools</p></figcaption></figure>

1. **Create pool** opens the sheet to create a pool.
2. **Type** is **Engine**, **Ingestor** or **RAG / Ingestor**. It decides which Nodes may join.
3. **Selection** is how a member is picked for each request.
4. **Healthy** counts the healthy members out of all members. A pool with no healthy member cannot serve.
5. **Fail closed** says whether a gateway refuses traffic when no member is healthy.
6. Select a row to manage the pool.

## Create the pool

<figure><picture><source srcset="../.gitbook/assets/frontier-runtime-pool-create-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-runtime-pool-create.webp" alt="The Create runtime pool sheet with the name, description, pool type, selection, health threshold, local preference, fail closed and worker request limit fields"></picture><figcaption><p>Create runtime pool</p></figcaption></figure>

1. **Name** must be unique in the realm. **Description** is optional.
2. **Pool type** is **Engine** for inspection, or **Ingestor** or **RAG / Ingestor** for retrieved content. It cannot change later. Beside it, **Selection** picks a member by **Priority**, **Least loaded**, **Round robin** or **Latency weighted**.
3. **Health threshold** hands out only **Healthy only** members, or every member that is **Not degraded**. Beside it, **Local preference** decides whether a gateway tries the engine on its own Node first: **Local first**, **Pool first**, **Local only** or **Pool only**.
4. **Fail closed** set to **Yes** refuses traffic when no member can serve, rather than letting it through uninspected. Beside it, **Worker request limit** caps how many requests one member handles at a time. 0 adds no limit.
5. **Create pool** creates the empty pool.

## Manage the pool

Select the pool's row. The sheet **Manage runtime pool | name** has two parts:

- **Members**: choose a Node under **Choose an eligible node**, set its **Priority** and add it. Only Nodes that run the pool's role can join. You can turn a member off without removing it, or remove it.
- **Details**: the same settings as when you created the pool, except the type.

To delete a pool, first remove its members and stop every Node Policy from using it.

## Point a Node Policy at the pool

A pool does nothing until a Node Policy uses it.

1. Open the Node Policy of your gateways. See [Configure the gateway and engine roles](configure-gateway-and-engine.md).
2. Under **Engine & Models**, set **Engine pool** to the pool and choose a **Routing mode**. For an ingestor pool, set **RAG / ingestor pool** under **Ingestor**.
3. Select **Save draft**, then **Publish to nodes**.

## Who can do what

| Action | Permission |
| --- | --- |
| See runtime pools | `nodes:read` |
| Create, change or delete a pool, add or remove members | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No runtime pools** | No pool exists yet. | Select **Create pool**. |
| **No members yet** | The pool has no Nodes. | Add a Node under **Members**. |
| A Node is missing from **Choose an eligible node** | It does not run the pool's role, or it is offline. | Give the Node the engine or ingestor role in its Node Policy. |
| **Deleting a runtime pool requires the nodes:manage permission.** | You lack `nodes:manage`. | Ask an administrator for the permission. |

## Next steps

- [Configure the gateway and engine roles](configure-gateway-and-engine.md)
- [Runtime Configuration](README.md)
- [Node roles](/docs/platform/reference/node-roles.md)
