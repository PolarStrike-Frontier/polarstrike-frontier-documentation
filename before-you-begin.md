---
description: "Check the License, Nodes, Indexer and permissions Frontier needs before you protect an application."
tags: [Frontier, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Before you begin

Frontier runs on the PolarStrike platform. Check each item on this page before you follow the [Quickstart](quickstart.md) or any task in this guide.

| You want to | Read |
| --- | --- |
| Check the License | [A License that covers Frontier](#a-license-that-covers-frontier) |
| Check that a Node can inspect traffic | [A Node with the Frontier roles](#a-node-with-the-frontier-roles) |
| Check where decisions are stored | [An Indexer](#an-indexer) |
| Check your access | [Permissions](#permissions) |
| Know what other products add | [Other products](#other-products) |

## A License that covers Frontier

Every Frontier page needs a License that covers Frontier. Publishing and activating [Detection Models](detection-models/README.md) also needs the License to cover inline detection models. Without it, the page explains that the feature is not licensed.

When the License expires or is locked, Frontier becomes read-only or closes, but Nodes keep enforcing the policies they already have. See [Import a License](/docs/platform/administration/import-a-license.md).

## A Node with the Frontier roles

Frontier inspects traffic on enrolled Nodes. A Node runs the roles its Node Policy gives it.

<figure><picture><source srcset=".gitbook/assets/frontier-runtime-fabric-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/frontier-runtime-fabric.webp" alt="The Fabric tab of Runtime Configuration with the Nodes healthy, Need attention and Offline counters, the topology from applications to Nodes to the Control Plane, and the Nodes table"></picture><figcaption><p>Runtime Configuration, Fabric</p></figcaption></figure>

Open **Infrastructure**, then **Runtime Configuration**. **Nodes healthy** should count at least one Node. The **Nodes** table lists every Node whose policy runs gateway, engine or ingestor.

| Role | What it does | Needed for |
| --- | --- | --- |
| gateway | Stands between the application and the model and carries out every decision. | Always |
| engine | Scores each request and answer. A gateway can use the engine on its own Node or on another Node. | Always |
| ingestor | Checks content retrieved for AI answers. | Applications that retrieve documents |

To enroll a Node, see [Enroll a Node](/docs/platform/infrastructure/enroll-a-node.md). To give it the Frontier roles, see [Configure the gateway and engine roles](runtime-configuration/configure-gateway-and-engine.md). One Node can run Frontier roles next to the roles of Atlas and Keystone, but not next to Polaris.

## An Indexer

Frontier records every decision as a Security Event in an Atlas Index. The **Overview** and the **AI IoCs** tab of **Inspection** read them from an Indexer. Without one, the **Overview** says **Frontier analytics needs an Indexer.** See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md).

## Permissions

| Area | To view | To change |
| --- | --- | --- |
| **Overview**, **Inspection** | `alerts:read` | `alerts:manage` |
| Quarantines in **Inspection** | `quarantines:read` | `quarantines:manage` |
| **Security Policies**, **Policy Bundles** | `policies:read` | `policies:create`, `policies:update`, `policies:activate`, `policies:test`, `policies:manage` |
| **Approvals** | `approvals:read` | `approvals:approve`, `approvals:deny` |
| **Connected Apps** | `apps:read` | `apps:create`, `apps:update`, `apps:delete` |
| **Runtime Configuration**, **Detection Models**, **Settings** | `nodes:read` | `nodes:manage` |

Which action needs which permission, and which built-in roles hold them, is in [Permissions](reference/permissions.md).

## Other products

Frontier works on its own. Two products add to it:

- **Atlas** stores the Security Events and opens them in Discover from links such as **View decisions**. Opening those links needs `discover:read`.
- **Forecast** turns an AI indicator of compromise into a threat intelligence indicator. Promoting one needs `forecast:manage`.

See [Working with other products](working-with-other-products.md).

## Next steps

- [Quickstart](quickstart.md)
- [Permissions](reference/permissions.md)
- [Runtime Configuration](runtime-configuration/README.md)
