---
description: "Find the fingerprints of attacks your gateways saw, and publish one as a Forecast indicator that the rest of the platform and your partners can match."
tags: [Frontier, Inspection, AI indicator, Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Publish an AI indicator

When a gateway catches an attack, it records an AI indicator: what was seen, how risky it was, and the fingerprint of the text. Publish one to make it a Forecast indicator. Atlas then matches it, and you can share it with partners.

| You want to | Read |
| --- | --- |
| Find an indicator | [Find the indicator](#find-the-indicator) |
| Publish it | [Publish it](#publish-it) |
| Find the same attack in other words | [Catch it in other words](#catch-it-in-other-words) |

## Find the indicator

Open **AI Firewall**, then **Inspection**, then **AI indicators**.

<figure><picture><source srcset="../.gitbook/assets/frontier-indicators-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-indicators.webp" alt="The AI indicators view of Inspection with the search box and the indicators with their severity, what was found, the decision, the risk, the model, the gateway and the time"></picture><figcaption><p>Inspection, AI indicators</p></figcaption></figure>

1. **AI indicators** holds what your gateways recorded in the last 24 hours.
2. **Search indicators** finds one by its words.
3. **Found** names the checks that had something to say. The text itself is not stored, only its fingerprint.
4. **Decision** is what was done with the request.
5. **Risk** is the risk of the request, from 0 to 100.
6. Select a row to open its menu.

## Publish it

Select the row, then **Publish as an indicator**, and confirm. Forecast receives the fingerprint of the text, with its severity and a confidence from its risk. The text is never sent.

The indicator is tagged as one from the AI firewall, so you can find it in Forecast. See [Frontier and Polaris in Forecast](/docs/forecast/other-products/frontier-and-polaris.md).

Only an indicator with a fingerprint can be published. On the others, the command is greyed out and says why.

## Catch it in other words

A fingerprint matches the same text only. To find the same attack in other words, open the conversation and mark the question as an attack, or add an [attack pattern](../detection-library/README.md#add-an-attack-pattern) to the Detection Library.

## Who can do what

| Action | Permission |
| --- | --- |
| See AI indicators | `alerts:read` |
| Publish one | `forecast:manage` |

Publishing also needs a License that covers Forecast.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No indicators today** | No gateway recorded an indicator in the last 24 hours. | Nothing to do. Indicators appear as gateways record them. |
| **Publish as an indicator** is greyed out | The indicator has no fingerprint, or you lack the permission. The tooltip says which. | Ask an administrator for **Forecast Manage**. |
| **Frontier analytics needs an Indexer.** | No Indexer is connected to read indicators from. | See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |

## Next steps

- [Working with other products](../working-with-other-products.md)
- [Detection Library](../detection-library/README.md)
