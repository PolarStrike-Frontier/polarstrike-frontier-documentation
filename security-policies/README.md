---
description: "Understand Security Policies in Frontier: policy types, statuses, versions, the active bundle and how decisions combine."
tags: [Frontier, Security Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Security Policies

A Security Policy decides what a gateway Node does with a request or a model response. Frontier evaluates every active policy in the bundle a Node enforces and applies the most restrictive action that any matching rule returns. Use this view to author, test, activate and version policies, and to check which bundle revision the Nodes load.

In the Frontier navigation, select **AI Firewall** > **Security Policies** (`/console/frontier/security/policies`).

<figure><picture><source srcset="../.gitbook/assets/frontier-security-policies-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-security-policies.png" alt="Security Policies list with the built-in default policies, their category, type, version, hits in the last 24 hours and status"></picture><figcaption><p>Security Policies with the policies Frontier seeds in every realm.</p></figcaption></figure>

## Policy types

| Type | `policy_type` | Authored with |
| --- | --- | --- |
| Enforcement (Rego) | `rego` | **Guided rule builder**, **Rego editor** or **Upload .rego / .zip** |
| Parser profile | `parser` | **Parser profile** (JSON) |
| Semantic prototypes | `detection_semantic` | **Semantic prototypes** ([Semantic Detection](publish-semantic-detection.md)) |

Every realm receives the shipped default policies as active policies, grouped in the realm's **Default bundle**. Their names follow the shipped files, for example `input/prompt_injection.rego`, `input/indirect_injection.rego`, `output/data_leakage.rego`, `dlp/pii.rego`, `dlp/secrets.rego`, `rag/rag_poisoning.rego`, `tool_call/external_destination.rego`, `tool_call/high_risk_tools.rego` and `tool_result/tool_result_sanitization.rego`. They show the **Built-in** badge.

## What the view shows

| Element | Content |
| --- | --- |
| Columns | **Name**, **Category**, **Type**, **Version**, **Hits (24h)**, **Last matched**, **Status** |
| **Active policy bundle** | The bundle revision the Nodes currently load, with **Rebuild bundle** |
| Toolbar | **Policy bundles**, **New policy**, and for selected rows **Activate**, **Export .zip** and **Delete** |
| Detail tabs | **Definition**, **Versions**, **Test**, **Usage**, **History** |

**Hits (24h)** counts decisions in the last 24 hours that cited the policy. Live hit counts exist for Rego policies, matched by their declared package. The **Usage** tab links to **View enforcement decisions for this policy** in Atlas Discover and lists **Node assignments** and **Bundled policy sources**.

## How decisions combine

Each rule returns one action. When several rules match, the gateway applies the most restrictive one, ranked from `allow` (0) to `block` (10). See [Enforcement actions](../reference/enforcement-actions.md) for the ranking and the response templates.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-rollout-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-rollout.svg" alt="A Security Policy is activated, grouped in a Policy Bundle, assigned to a Node Policy on its Frontier tab, and loaded by gateway Nodes that report the applied revision"></picture><figcaption><p>From an active policy to the gateway that enforces it.</p></figcaption></figure>

## States and badges

| Status | Meaning |
| --- | --- |
| `draft` | Saved but not enforced. Saving a policy writes a new version and returns it to `draft`. |
| `active` | In the active bundle. Gateways enforce it from their next refresh (about 30 seconds). |
| `inactive` | Deactivated. Gateways stop enforcing it from their next refresh. |
| **Built-in** | A default policy shipped with Frontier. Repo-bundled built-ins are read-only. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View policies and bundles | `policies:read` (**Policies Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create a policy | `policies:create` (**Policies Create**) | `super_admin`, `realm_owner`, `security_admin` |
| Edit a policy or revert to a version | `policies:update` (**Policies Update**) | `super_admin`, `realm_owner`, `security_admin` |
| Activate or deactivate | `policies:activate` (**Policies Activate**) | `super_admin`, `realm_owner`, `security_admin` |
| Run the syntax test | `policies:test` (**Policies Test**) | `super_admin`, `realm_owner`, `security_admin` |
| Delete, rebuild the bundle, sync bundled sources | `policies:manage` (**Policies Manage**) | `super_admin`, `realm_owner`, `security_admin` |

## Tasks

- [Author a Security Policy](author-a-policy.md)
- [Publish a semantic detection policy](publish-semantic-detection.md)
- [Activate or deactivate a policy](activate-a-policy.md)

## Troubleshooting

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `POLICY_READONLY` | 409 | The policy is a repo-bundled built-in and cannot be reverted or deleted. | Clone it into a custom bundle and edit the copy. |
| `POLICY_GROUP_CROSS_PRODUCT` | 422 | A selected Node group contains Nodes that serve roles of other products. | Choose Node groups whose members run only `gateway`, `engine` or `ingestor`. |
| `VALIDATION_001` | 400 | The content does not compile, or a field is missing. | Run **Test syntax** and fix the reported line. |
| `NOT_FOUND` | 404 | The policy does not exist in this realm. | Refresh the list. |

## Related

- [Policy Bundles](../policy-bundles/README.md)
- [Enforcement actions](../reference/enforcement-actions.md)
- [Inspection](../inspection/README.md)
