---
description: "Create an engine or ingestor runtime pool, add Nodes to it, and choose how gateways route inspection to it."
tags: [Frontier, Runtime pools]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Create a runtime pool

A runtime pool is a reusable set of `engine` or `ingestor` Nodes that Node Policies select. Gateways route inspection to healthy pool members, so inspection keeps working when one engine Node is down.

## Before you begin

- `nodes:manage`: [Permissions](../reference/permissions.md).
- At least one Node running the `engine` or `ingestor` role: [Configure the gateway and engine roles](configure-gateway-and-engine.md).

## Create the pool

1. In the Frontier navigation, select **Infrastructure** > **Runtime Configuration**, then the **Runtime Pools** tab.
2. Select **Create pool**.
3. Fill in the fields:

| Field | Options |
| --- | --- |
| **Name**, **Description** | Free text |
| **Pool type** | **Engine** or **Ingestor**. The type cannot change after creation. |
| **Selection** | **Priority**, **Least loaded**, **Round robin**, **Latency weighted** |
| **Health threshold** | **Healthy only** or **Not degraded** |
| **Local preference** | **Local first**, **Pool first**, **Local only**, **Pool only** |
| **Fail closed** | Refuse traffic when no member can inspect it |
| **Worker request limit** | Maximum in-flight requests per member |

4. Select **Create runtime pool**. The Console shows **Runtime pool created**.

## Add members

1. Open the pool. Under **Members**, select **Add member**.
2. Choose an eligible Node in **Choose an eligible node** and select **Add**.
3. Set each member's **Priority** when **Selection** is **Priority**.

{% hint style="success" %}
The pool's **Healthy** column counts members that meet the health threshold. A Node Policy whose **Runtime pools** routing selects the pool now sends inspection to those members.
{% endhint %}

## Delete a pool

Move its members and remove references from saved policies, published policies and active rollouts first. Then select **Delete** and confirm.

## Troubleshooting

| Message | Meaning | What to do |
| --- | --- | --- |
| **Node management permission is required.** | You lack `nodes:manage`. | See [Permissions](../reference/permissions.md). |
| **Complete the required fields.** | A required field is empty. | Fill in the highlighted fields. |
| **No eligible nodes** | No Node runs the pool's role. | Add the role to a Node Policy first. |
| **This pool no longer exists in the current tenant.** | Someone deleted the pool. | Reload the tab. |

## Next steps

- [Configure the gateway and engine roles](configure-gateway-and-engine.md)
- [Runtime Configuration](README.md)
- [Inspection](../inspection/README.md)
