---
description: "How Frontier works with Forecast, Atlas and Keystone: promoting AI IoCs to threat intel, opening decisions in Discover, and sharing the composed Node."
tags: [Frontier, Forecast, Atlas, Keystone, Integration]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Working with other products

Frontier shares the platform with the other PolarStrike products. Three features cross product boundaries: AI IoCs promoted into Forecast, enforcement decisions opened in Atlas Discover, and the composed Node that runs Frontier roles next to roles of Atlas and Keystone.

<figure><picture><source srcset=".gitbook/assets/frontier-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/frontier-cross-product.svg" alt="One Node runs the Frontier gateway, engine and ingestor roles next to the Atlas collector and the Keystone scanner; Inspection promotes AI IoCs to Forecast indicators; decision links open Atlas Discover."></picture><figcaption><p>Cross-product flows that start in Frontier.</p></figcaption></figure>

## Promote an AI IoC into Forecast

**What flows**: an AI indicator of compromise recorded by a Frontier Node becomes a Forecast threat-intel Indicator. Frontier calls the Forecast indicator API (`POST /api/v1/forecast/indicators`) with `indicator_type` `sha256` or `ai_prompt_attack`, the value, confidence, severity, summary and the tags `ai-firewall`, `ai_ioc` and the event type. In Forecast the Indicator is matchable and can be published through STIX and TAXII.

**Where it appears**: **AI Firewall** > **Inspection** > **AI IoCs**, button **Promote** on each row.

**What it needs**: Frontier and Forecast licenses, `alerts:read` and `forecast:manage`.

**Steps**: follow [Promote an AI IoC to Forecast](inspection/promote-an-ai-ioc.md).

## Open enforcement decisions in Atlas Discover

**What flows**: gateway and engine decisions are Telemetry in the `security` Index, in the datasets `polarstrike.gateway.decisions`, `polarstrike.gateway.output`, `polarstrike.engine.decisions` and `polarstrike.policy.decisions`. Frontier links open Atlas Discover (`/console/atlas/discover`) with a StrikeQL query over those datasets.

**Where it appears**:

| Link | Location | Filter |
| --- | --- | --- |
| **View decisions** | Inspection, **Conversations** row | `session:"<conversation key>"` |
| **Full decision record** | Inspection session view | `session:"<conversation key>"` |
| **View enforcement decisions for this policy** | Security Policy, **Usage** tab | `policy_ids:"<policy id>" OR policy:"<policy id>"` |
| **Open decisions in Discover** | Connected App detail | `app_id:"<App ID>"` |

**What it needs**: an Atlas license and `discover:read`. Without Atlas, Frontier's own views still work; only the links fail.

{% code title="All blocked decisions of one gateway Node" %}
```strikeql
(data_stream:"polarstrike.gateway.decisions" OR data_stream:"polarstrike.gateway.output" OR data_stream:"polarstrike.engine.decisions" OR data_stream:"polarstrike.policy.decisions") AND node_id:"<node id>" AND decision:"block"
```
{% endcode %}

For the query language, see [StrikeQL](/docs/strikeql). For Discover, see [Atlas](/docs/atlas).

## Run Frontier on the composed Node

**What flows**: the composed `polarstrike-node` binary carries the role runtimes of Atlas, Breaker, Keystone, Frontier and Polaris. A Node runs exactly the roles its Node Policy assigns, so one host can run the Frontier `gateway` and `engine` roles next to the Atlas `collector` and the Keystone `scanner`.

**Where it appears**: the Node and its roles in Infrastructure; the Frontier role settings in **Infrastructure** > **Runtime Configuration**; Frontier Node health on the [Overview](overview/README.md).

**What it needs**: a license for each product whose role the Node runs, and `nodes:manage` to edit the Node Policy.

**Steps**:

1. Enroll the Node, see [Enroll a Node](/docs/platform).
2. Give its Node Policy the roles `gateway` and `engine`, see [Configure the gateway and engine roles](runtime-configuration/configure-gateway-and-engine.md).
3. Add the roles of the other products in their own consoles: the Atlas `collector` ([Atlas](/docs/atlas)) and the Keystone `scanner` ([Keystone](/docs/keystone)).

{% hint style="info" %}
A Frontier Security Policy can scope to Node groups. If a selected Node group contains Nodes that serve roles of other products, the Control Plane refuses it with `422 POLICY_GROUP_CROSS_PRODUCT`. Scope Frontier policies to Node groups whose members run only Frontier roles, or leave **Node groups** empty to apply the policy globally.
{% endhint %}

## Related

- [Inspection](inspection/README.md)
- [Runtime Configuration](runtime-configuration/README.md)
- [Forecast documentation](/docs/forecast)
- [Atlas documentation](/docs/atlas)
