---
description: "How Frontier works with Atlas, Forecast and Keystone: decisions searched in Atlas, AI indicators promoted to Forecast, indicators enforced on the gateway, and one Node for several products."
tags: [Frontier, Atlas, Forecast, Keystone, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Working with other products

Frontier shares the Control Plane with the other PolarStrike products. Its decisions are stored and searched in Atlas, its AI indicators can become Forecast indicators, and Forecast can send indicators back to the gateways. Each feature below works only when every product it names is licensed.

| You want to | Read |
| --- | --- |
| Search Frontier's decisions in Atlas | [Search decisions in Atlas](#search-decisions-in-atlas) |
| Raise Atlas alerts on AI attacks | [Detect AI attacks in Atlas](#detect-ai-attacks-in-atlas) |
| Turn an AI indicator into threat intelligence | [Publish AI indicators to Forecast](#publish-ai-indicators-to-forecast) |
| Block known bad values at the gateway | [Enforce Forecast indicators on the gateway](#enforce-forecast-indicators-on-the-gateway) |
| Run Frontier on a Node that serves other products | [Share a Node with other products](#share-a-node-with-other-products) |

## Search decisions in Atlas

Gateway and engine decisions are written to the Atlas Index that the Node Policy names in **Default Index**; until one is named, they wait on the Node. Frontier links open Atlas **Discover** with the right search already filled in:

| Link | Where | Opens |
| --- | --- | --- |
| **See the decisions in it** | A conversation, a held request in **Approvals** | Every decision in that conversation |
| **See its decisions** | A Security Policy | Every decision that policy took part in |
| **See its decisions** | A connected app | Every decision for that app |

For example, this search in Discover lists the requests a gateway blocked:

{% code title="All data | the AI requests a gateway blocked" %}
```strikeql
data_stream:"polarstrike.gateway.decisions" AND decision:"block"
```
{% endcode %}

**Needs**: Atlas licensed and `discover:read`. Without Atlas, Frontier's own pages still work; only these links do not open. See [Discover](/docs/atlas/analytics/discover.md) and [StrikeQL](/docs/strikeql/README.md).

## Detect AI attacks in Atlas

Two Atlas packs read Frontier's Telemetry. **AI/LLM Security App** adds dashboards about AI traffic. **AI/LLM Attack Detection Pack** adds Detection Rules for prompt injection, data exfiltration and jailbreaks. Its rules arrive turned off, so you choose which ones run.

**Needs**: Atlas licensed and `packs:manage` to install a pack. See [Install a pack](/docs/atlas/data-ingest/packs.md).

## Publish AI indicators to Forecast

An attack that gateways saw on your apps can become a Forecast indicator, so that Atlas matches it in all your data and Forecast can share it. Publish it from **Inspection**, **AI indicators**.

**Needs**: Forecast licensed and `forecast:manage`. See [Publish an AI indicator](inspection/promote-an-ai-ioc.md) and [Receive indicators from Frontier and Polaris](/docs/forecast/other-products/frontier-and-polaris.md).

## Enforce Forecast indicators on the gateway

Forecast can send its published indicators to Nodes. A Node with the gateway role then checks the traffic passing through it against them. On a match it reports a threat match to Atlas, where playbooks that start **On threat match** run, and Forecast records a sighting. What happens to the request is decided by the check **Known threat** of the Security Policy. The recommended policy only records it. See [Set the checks](security-policies/build-a-policy.md#set-the-checks).

**Needs**: Forecast licensed, and indicators sent to Nodes from Forecast. See [Forecast, Frontier and Polaris](/docs/forecast/other-products/frontier-and-polaris.md).

## Share a Node with other products

One Node Policy can give a host the roles of several products, for example the Frontier gateway and engine next to the Atlas collector and the Keystone scanner. Frontier and Polaris cannot share a host. Every Node also writes its own logs and metrics to Atlas.

**Needs**: a License for each product whose role the Node runs, and `nodes:manage`. See [Node roles](/docs/platform/reference/node-roles.md) and [Cross-product features](/docs/platform/cross-product-features.md).

## Next steps

- [Inspection](inspection/README.md)
- [Runtime Configuration](runtime-configuration/README.md)
- [Cross-product features](/docs/platform/cross-product-features.md)
