---
description: "Search the AI indicators of compromise your Nodes recorded, publish one as a Forecast indicator, or turn it into a semantic detection policy."
tags: [Frontier, Inspection, AI IoC, Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Promote an AI IoC to Forecast

When a Node catches an AI attack, it records an AI indicator of compromise (AI IoC). Promote an indicator to make it a Forecast indicator that Atlas can match and that you can share with partners. Or seed a semantic detection policy from it, so every Node catches the same attack in other words.

| You want to | Read |
| --- | --- |
| Find an indicator | [Find the indicator](#find-the-indicator) |
| Publish it to Forecast | [Promote it](#promote-it) |
| Catch the same attack in other words | [Seed a detection](#seed-a-detection) |

## Find the indicator

Open **AI Firewall**, then **Inspection**, then **AI IoCs**.

<figure><picture><source srcset="../.gitbook/assets/frontier-iocs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-iocs.webp" alt="The AI IoCs tab of Inspection with the search box and the indicators with their severity, event, summary, risk and the time they were observed"></picture><figcaption><p>Inspection, AI IoCs</p></figcaption></figure>

1. **AI IoCs** lists the indicators your Nodes recorded in the last 24 hours.
2. **Search indicators, models and outcomes** finds indicators by their text, the model or what was done.
3. **Severity** is how serious the indicator is.
4. **Event** is the kind of record, for example an indicator the gateway observed.
5. **Summary** says what was caught. The text that was caught is never stored, only its fingerprint.
6. **Risk** is the engine's score from 0 to 100, or **Not scored** for an indicator an analyst marked.
7. Select a row to open its menu.

A search returns at most 100 indicators. When more match, a line above the table says how many are listed: narrow the search to see the rest. **Some Indexers did not answer, so matching indicators may be missing.** means the list may be incomplete.

## Promote it

<figure><picture><source srcset="../.gitbook/assets/frontier-ioc-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-ioc-menu.webp" alt="The row menu of an AI indicator, offering to promote it to a Forecast indicator or to seed a detection"></picture><figcaption><p>An indicator's row menu</p></figcaption></figure>

1. **Promote to Forecast indicator** publishes the indicator to Forecast, after you confirm.
2. **Seed detection** opens Semantic Detection. See [Seed a detection](#seed-a-detection).

<figure><picture><source srcset="../.gitbook/assets/frontier-ioc-promote-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-ioc-promote.webp" alt="The confirmation to promote an indicator to a Forecast indicator, naming what is published"></picture><figcaption><p>Promote to a Forecast indicator</p></figcaption></figure>

1. The confirmation names the indicator. Forecast receives the fingerprint of the caught text, with the indicator's risk as its confidence, its severity and its summary.
2. **Promote** publishes it. **Cancel** changes nothing.

When Forecast accepts it, the tab says **The indicator was published.** The indicator is tagged as coming from the AI firewall, so you can find it in Forecast. See [Frontier and Polaris in Forecast](/docs/forecast/other-products/frontier-and-polaris.md).

Only an indicator that carries the fingerprint of a text can be promoted. On the others, **Promote to Forecast indicator** is greyed out and says that prompt text is not an indicator type Forecast stores.

## Seed a detection

Select the row, then **Seed detection**. **Semantic Detection** opens with the indicator's category and reason code filled in, and says so in a note at the top. Add the phrases you confirmed are an attack, then publish the policy. See [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md).

## Who can do what

| Action | Permission |
| --- | --- |
| See AI IoCs | `alerts:read` |
| Promote an indicator | `alerts:manage`, and the right to add Forecast indicators |
| Seed a detection | `policies:create` to publish the policy |

Promoting also needs a License that covers Forecast.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No indicators** | No Node recorded an indicator in the last 24 hours. | Nothing to do. Indicators appear as Nodes record them. |
| **No indicator matches** | The search matches nothing. | Select **Clear search**. |
| **The indicator could not be published.** | Forecast refused the indicator, or it is not licensed. | Read the message shown, then check the Forecast License and your access in Forecast. |
| **Frontier analytics needs an Indexer.** | No Indexer is enrolled to read indicators from. | See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |

## Next steps

- [Working with other products](../working-with-other-products.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
