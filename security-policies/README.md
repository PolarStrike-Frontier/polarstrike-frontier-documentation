---
description: "See the Security Policies gateways enforce, how many decisions each made, rebuild the active policy bundle, and start a new policy."
tags: [Frontier, Security Policies]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Security Policies

A Security Policy decides what a gateway does with a request or an answer: let it through, redact it, slow it down, hold it for a person, or refuse it. Every active policy goes into the active policy bundle that gateways load. When several rules match, the gateway applies the strictest action.

| You want to | Read |
| --- | --- |
| See the policies and what they decided | [Find a policy](#find-a-policy) |
| Start a new policy | [Start a new policy](#start-a-new-policy) |
| Make gateways load the policies again | [Rebuild the bundle](#rebuild-the-bundle) |
| Act on several policies at once | [Act on several policies](#act-on-several-policies) |
| See the built-in policy sets | [Check the bundled sources](#check-the-bundled-sources) |
| Write a rule | [Author a Security Policy](author-a-policy.md) |
| Catch attack phrases in any wording | [Publish a semantic detection policy](publish-semantic-detection.md) |
| Turn a policy on or off | [Activate or deactivate a policy](activate-a-policy.md) |

Open **AI Firewall**, then **Security Policies**.

## Find a policy

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies.webp" alt="The Security Policies page with the active bundle line, the Rebuild bundle button, the filters, the New policy button and the policies with their category, type, source, version, decisions in 24 hours, last decision and status"></picture><figcaption><p>Security Policies</p></figcaption></figure>

1. **Policies** lists every policy. **Bundled sources** lists the built-in policy sets. See [Check the bundled sources](#check-the-bundled-sources).
2. The line at the top counts the active policies in the bundle gateways load.
3. **Rebuild bundle** compiles the bundle again. See [Rebuild the bundle](#rebuild-the-bundle).
4. **Category**, **Type** and **Source** narrow the list. **Search policies** finds a policy by its name.
5. **New policy** starts a policy. See [Start a new policy](#start-a-new-policy).
6. **Decisions (24h)** counts the decisions the policy made in the last 24 hours, and **Last decision** says when it last decided.
7. **Status** is **Active** for a policy gateways enforce, **Draft** for one that is saved but not enforced, and **Inactive** for one that was turned off.

Select a policy to open it.

| Column | Shows |
| --- | --- |
| **Category** | What the policy protects, for example **Content safety**, **Data protection** or **Platform**. |
| **Type** | **Enforcement** for a rule, **Semantic detection** for attack phrases, **Parser** for a parser profile. |
| **Source** | **Built-in** for a policy that comes with Frontier, **Custom** for one written in this realm. |
| **Version** | The policy's version. Every save adds one. |

**Decisions (24h)** is counted for enforcement policies only. Some built-in policies, such as **Common: helpers**, only help other policies and never decide on their own.

## Start a new policy

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-new-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies-new-menu.webp" alt="The New policy menu open with the Guided rule builder, Rego editor, Upload .rego / .zip, Parser profile and Semantic prototypes options"></picture><figcaption><p>New policy</p></figcaption></figure>

1. **Guided rule builder** builds an enforcement rule from choices, without writing code. See [Build a rule](author-a-policy.md#build-a-rule).
2. **Rego editor** writes the rule's source in the Rego policy language. See [Write the source](author-a-policy.md#write-the-source).
3. **Upload .rego / .zip** imports a policy file, or an archive of many. See [Upload policies](author-a-policy.md#upload-policies).
4. **Parser profile** tells gateways how to read the requests and answers of a model API they do not know yet. See [Write a parser profile](author-a-policy.md#write-a-parser-profile).
5. **Semantic prototypes** lists example phrases of an attack, so Nodes catch it in any wording. See [Publish a semantic detection policy](publish-semantic-detection.md).

A new policy is saved as **Draft**. Gateways enforce it only after you activate it.

## Rebuild the bundle

The bundle is rebuilt by itself when you activate or deactivate a policy in the Console. Rebuild it by hand after policies were changed some other way.

1. Select **Rebuild bundle**.
2. Select **Rebuild** in the **Rebuild the active policy bundle** confirmation.

The bundle is compiled again from every active policy. Every gateway loads it on its next refresh, in about 30 seconds.

## Act on several policies

Tick the policies, then use the buttons that appear above the list:

- **Activate** turns on the ticked policies that are not active yet, after you confirm.
- **Export .zip** downloads the ticked policies as an archive you can upload elsewhere.
- **Delete** removes the ticked custom policies and all their versions, after you confirm. Built-in policies are skipped.

## Check the bundled sources

<figure><picture><source srcset="../.gitbook/assets/frontier-policies-bundled-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policies-bundled.webp" alt="The Bundled sources tab of Security Policies with the Sync bundled button and the built-in policy set this Control Plane carries"></picture><figcaption><p>Security Policies, Bundled sources</p></figcaption></figure>

1. **Bundled sources** lists the built-in policy set this Control Plane carries.
2. **Sync bundled** imports the built-in policies again, for example after an upgrade brought new ones.
3. **Last sync** and **Status** say when the set was last imported and whether it worked.

## Who can do what

| Action | Permission |
| --- | --- |
| See policies | `policies:read` |
| Create a policy | `policies:create` |
| Activate or deactivate policies | `policies:activate` |
| Delete policies, rebuild the bundle, sync bundled sources | `policies:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The decision counts are unavailable** | The decisions could not be read, for example because no Indexer answers. The policies still show. | Select **Retry**. See [Before you begin](../before-you-begin.md#an-indexer). |
| **The active policy bundle could not be read** | The Control Plane could not read the active bundle. | Reload the page. If it stays, select **Rebuild bundle**. |
| **No security policies** | The realm has no policy yet. | Select **Sync bundled** on **Bundled sources** to import the built-in ones, or start a new policy. |

## Next steps

- [Author a Security Policy](author-a-policy.md)
- [Policy Bundles](../policy-bundles/README.md)
- [Enforcement actions](../reference/enforcement-actions.md)
