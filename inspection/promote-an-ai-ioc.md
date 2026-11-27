---
description: "Turn an AI indicator of compromise recorded by a Frontier Node into a Forecast threat-intel Indicator, or seed a semantic detection prototype from it."
tags: [Frontier, Inspection, Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Promote an AI IoC to Forecast

Frontier Nodes record AI indicators of compromise (AI IoCs) when they detect an AI-security threat. Promoting one creates a first-class threat-intel Indicator in Forecast, so the detection becomes matchable and publishable through STIX and TAXII.

## Before you begin

- A license that includes Forecast and the permission `forecast:manage`: [Forecast](/docs/forecast).
- `alerts:read` to search AI IoCs: [Permissions](../reference/permissions.md).
- An Indexer with Frontier decision Telemetry: [Indexers](/docs/platform).

## Find the indicator

1. In the Frontier navigation, select **AI Firewall** > **Inspection**, then the **AI IoCs** tab.
2. Type in **Indicator, model, outcome…** and select **Search**. The tab returns indicators from the last 24 hours, up to 100 per search.
3. Read **Severity**, **Event**, **Summary** and **Observed** to choose the record.

## Promote it

1. Select **Promote** on the row.
2. Read the dialog **Promote to threat-intel indicator** and select **Promote**.

Frontier creates the Indicator through the Forecast API with these values:

| Indicator field | Value |
| --- | --- |
| `indicator_type` | `sha256` when the record carries an `observable.sha256`, otherwise `ai_prompt_attack` |
| `value` | The SHA-256, or the indicator text of the record |
| `confidence` | The record's risk score |
| `severity` | The record's severity |
| `description` | The record's summary |
| `tags` | `ai-firewall`, `ai_ioc` and the event type |

{% hint style="success" %}
The Console shows **Indicator published.** when Forecast accepted it. Find it in the Forecast indicator list.
{% endhint %}

## Seed a detection prototype instead

Select **Seed detection** on the row to open [Semantic Detection](../security-policies/publish-semantic-detection.md) with the event prefilled, so the Nodes catch paraphrases of the same attack.

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| "This record does not expose an observable to promote." | n/a | The record has neither a SHA-256 nor an indicator value. | Choose another record. |
| `FEATURE_NOT_LICENSED` | 403 | The license does not include Forecast. | See [Licensing](/docs/platform). |
| `FORBIDDEN` | 403 | You lack `forecast:manage`. | Ask a Forecast administrator. |
| `CAPABILITY_NOT_COMPILED` | 503 | The Control Plane has no Indexer, so AI IoCs cannot be read. | See [Indexers](/docs/platform). |

## Next steps

- [Working with other products](../working-with-other-products.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
- [Forecast documentation](/docs/forecast)
