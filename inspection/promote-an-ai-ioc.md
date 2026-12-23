---
description: "Find the attacks your gateways saw, read what each one sent and what was found in it, and publish one as a Forecast indicator that the rest of the platform and your partners can match."
tags: [Frontier, Inspection, AI indicator, Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-12-14"
---

# Publish an AI indicator

When a gateway catches an attack, it records an AI indicator: what was seen, how risky it was, and the fingerprint of the text. The same text sent again is the same indicator, seen once more. Publish one to make it a Forecast indicator. Atlas then matches it, and you can share it with partners.

| You want to | Read |
| --- | --- |
| Find an indicator | [Find the indicator](#find-the-indicator) |
| See what it is and what it looks like | [Open the indicator](#open-the-indicator) |
| Publish it | [Publish it](#publish-it) |
| Find the same attack in other words | [Catch it in other words](#catch-it-in-other-words) |

## Find the indicator

Open **AI Firewall**, then **Inspection**, then **AI indicators**.

<figure><picture><source srcset="../.gitbook/assets/frontier-indicators-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-indicators.webp" alt="The AI indicators view of Inspection with the search box and the indicators with their severity, what was found, the decision, the risk, the model, the gateway, how often it was seen and when last"></picture><figcaption><p>Inspection, AI indicators</p></figcaption></figure>

1. **AI indicators** holds what your gateways recorded in the last 24 hours, each text once.
2. **Search indicators** finds one by its words.
3. **Found** names the signs of an attack the gateway found in the text.
4. **Decision** is what was done with the request.
5. **Risk** is the risk of the request, from 0 to 100.
6. **Times seen** counts how often the text was sent, on every gateway. The other columns say how it was the last time.
7. Select a row to open the indicator. Its menu offers **Open the conversation** and **Publish as an indicator**.

## Open the indicator

The indicator opens beside the list.

<figure><picture><source srcset="../.gitbook/assets/frontier-indicator-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-indicator.webp" alt="An AI indicator open in a sheet with its title, the question that was sent and the signs of an attack found in it, with examples of each"></picture><figcaption><p>An AI indicator</p></figcaption></figure>

1. The title names the main sign of the attack. Under it are the gateway, the model and the path the request was sent to. **Severity**, **Decision** and **Risk** are those of the last time, and **Times seen** counts the last 24 hours.
2. **The text** is the question as the conversation shows it, with what the gateway decided about it. Sensitive values in it show as the name of their kind. See [What is never shown](inspect-a-conversation.md#what-is-never-shown). The link beside it opens that place in the conversation. When the conversation is no longer kept, the text is read from another one it was sent in. When nobody keeps it, only the fingerprint is left.
3. **What was found** lists the signs under the check each one counts toward. Each sign says what it means, how it was found (by its wording, its meaning, what an image shows, or what this Node learned), how it was disguised when it was, for example in base64 or spread over several turns, and texts it looks like. A sign from your own Detection Library names the entry that defines it.

Further down the sheet:

<figure><picture><source srcset="../.gitbook/assets/frontier-indicator-fingerprint-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-indicator-fingerprint.webp" alt="The lower part of an AI indicator's sheet, with how often the text was sent over the last day, every time it was sent, and what a threat intelligence source receives"></picture><figcaption><p>When it was sent, and what a source receives</p></figcaption></figure>

1. **When it was sent** shows the last 24 hours by the half hour, coloured by the decision, and lists every time with the gateway, the model and the decision. The menu of a row opens the conversation it was sent in.
2. **The indicator** holds what a threat intelligence source receives: the **Fingerprint (SHA-256)** and the **STIX 2.1 pattern**. Copy either one to search for it elsewhere. Above them are the confidence, what the engine judged when a policy decided otherwise, and for an indicator that a person marked, who did and why.

## Publish it

Open the indicator, or the menu of its row, select **Publish as an indicator**, and confirm. Forecast receives the fingerprint of the text, with its severity and a confidence from its risk. The text is never sent.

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
