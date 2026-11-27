---
description: "Check the license, Node roles, Indexer and permissions Frontier needs before you protect an application."
tags: [Frontier, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Before you begin

Frontier runs on the PolarStrike platform. Confirm each item below before you follow the [Quickstart](quickstart.md) or any task page in this space.

## License

Frontier is licensed under the product key `frontier`. Every Frontier API route is gated on that entitlement: without it the Control Plane answers `403 FEATURE_NOT_LICENSED`, and a hard-locked license answers `423 PRODUCT_HARD_LOCKED`. A soft-locked license keeps reads working and refuses changes with `423 LICENSE_READ_ONLY`. See [Licensing](/docs/platform).

Publishing and activating [Detection Models](detection-models/README.md) also needs the license feature `ai-inline-detection`.

## A Node with the Frontier roles

Frontier enforces on enrolled Nodes. A Node takes its roles from the Node Policy it runs.

| Role | What it does | Default listen address |
| --- | --- | --- |
| `gateway` | Inline reverse proxy in front of the model upstream. Resolves the conversation, inspects input and output, enforces the decision. | `0.0.0.0:11435` |
| `engine` | Inspection: normalize, detect, DLP, score, decision. In process for a co-located gateway, over HTTP for a peer. | `0.0.0.0:8081` |
| `ingestor` | RAG firewall: treats retrieved content as untrusted, scans, sanitizes or quarantines it. | `0.0.0.0:8082` |

To enroll a Node, follow [Enroll a Node](/docs/platform). Nodes and enrollment are managed in Infrastructure; Frontier configures its roles in [Runtime Configuration](runtime-configuration/README.md). The same Node can also run roles of other products, for example the Atlas `collector` and the Keystone `scanner` (see [Working with other products](working-with-other-products.md)).

## An Indexer

Gateway and engine decisions are stored in the `security` Index on an Indexer. The [Overview](overview/README.md) counters and the AI IoCs tab of [Inspection](inspection/README.md) read from it. Without an Indexer the Overview shows **Frontier analytics needs an Indexer** and the IoC search answers `503 CAPABILITY_NOT_COMPILED`. See [Indexers](/docs/platform).

## Permissions

Frontier uses the following permissions. The full table, with the built-in roles that hold each one, is in [Permissions](reference/permissions.md).

| Area | Read | Change |
| --- | --- | --- |
| Overview, Inspection | `alerts:read` | `alerts:manage` |
| Security Policies, Policy Bundles | `policies:read` | `policies:create`, `policies:update`, `policies:activate`, `policies:test`, `policies:manage` |
| Approvals | `approvals:read` | `approvals:approve`, `approvals:deny` |
| Connected Apps | `apps:read` | `apps:create`, `apps:update`, `apps:delete` |
| Runtime Configuration, Detection Models | `nodes:read` | `nodes:manage` |
| Quarantines in Inspection | `quarantines:read` | `quarantines:manage` |

## Optional products

- **Atlas**: the **View decisions** and **Open decisions in Discover** links open Atlas Discover with a StrikeQL query. They need an Atlas license and `discover:read`. See [Atlas](/docs/atlas) and [StrikeQL](/docs/strikeql).
- **Forecast**: **Promote** on the AI IoCs tab creates a Forecast threat-intel Indicator. It needs a Forecast license and `forecast:manage`. See [Forecast](/docs/forecast).

## Related

- [Quickstart](quickstart.md)
- [Permissions](reference/permissions.md)
- [Runtime Configuration](runtime-configuration/README.md)
- [Enroll a Node](/docs/platform)
