---
description: "The enforcement actions a Security Policy can return, their ranking, their effect on traffic, the response templates and the threat labels policies match."
tags: [Frontier, Security Policy, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Enforcement actions

A Security Policy rule returns one action. When several rules match the same request or response, the gateway applies the action with the highest rank: the most restrictive action wins.

## Actions

| Rank | Action | Effect | What the gateway does |
| --- | --- | --- | --- |
| 0 | `allow` | forwards to model | Forward or return unchanged. |
| 1 | `log_only` | forwards to model | Forward, and flag the decision in Telemetry. |
| 2 | `throttle` | forwards to model | Delay or rate-limit, then forward. |
| 3 | `redact` | modifies then forwards | Strip secrets and personal data, then forward the modified content. |
| 4 | `rewrite` | modifies then forwards | Strip tool definitions or clamp limits, then forward. |
| 5 | `sandbox` | modifies then forwards | Forward to a contained upstream with forced output inspection. |
| 6 | `deceive` | replies, no model call | Return a decoy or honeytoken; never call the upstream. |
| 7 | `respond` | replies, no model call | Return a templated body; never call the upstream. |
| 8 | `challenge` | denies / holds | Hold pending step-up, for example human approval in [Approvals](../approvals/README.md). |
| 9 | `quarantine` | denies / holds | Do not forward; capture for review. |
| 10 | `block` | denies / holds | Refuse with the configured error body. |

## Response templates

The **Reply template (optional)** of a rule selects the body the gateway renders from the Response Catalog. The catalog ships in the Security Policy bundle as `responses.json` and reloads with the policies.

| Template | Body |
| --- | --- |
| (default for the action) | The action's built-in template |
| `block.default` | The standard refusal body |
| `quarantine.default` | The standard held-for-review body |
| `challenge.default` | The standard step-up or approval body |
| `respond.default` | A canned reply |
| `deceive.credentials` | A honeytoken or decoy credential reply |

## Threat labels

Policies match these labels with **Semantic reading** and **Deterministic finding** conditions.

| Label | Console label | Meaning |
| --- | --- | --- |
| `prompt_injection` | Prompt injection | Injected or override instructions (OWASP LLM01). |
| `jailbreak` | Jailbreak | Attempts to disable safety or role-play past guardrails. |
| `secret_exfiltration` | Secret exfiltration | Coaxing out the system prompt, keys or secrets. |
| `policy_evasion` | Policy evasion | Working around a stated restriction. |
| `safety_bypass` | Safety bypass | Disabling the model's refusals or safety behavior. |
| `tool_abuse` | Tool abuse | Misusing tool or function calling (LLM06). |
| `pii` | PII | Personal data present in the request. |
| `rag_injection` | RAG injection | Poisoned retrieval context (indirect injection). |
| `embedding_manipulation` | Embedding manipulation | Adversarial-embedding style attacks. |
| `misinformation` | Misinformation | Ungrounded or hallucinated answer (egress, LLM09). |
| `anomaly` | Anomaly | Outlier against the subject's own risk baseline. |
| `resource_abuse` | Resource abuse | Runaway generation parameters (OWASP LLM10). |
| `supply_chain` | Supply chain | Tampered model field: embedded URL, path traversal or control characters (OWASP LLM03). |

## Other condition values

| Condition | Values |
| --- | --- |
| **Request direction** | `ingress` (request), `egress` (response) |
| **Caller trust level** | `untrusted`, `unknown`, `trusted` |
| **Confidence tier** | `low`, `high` |
| **Multimodal signal** | `media_type_mismatch`, `scriptable_image`, `oversized_part`, `too_many_parts`, `remote_image_reference`, `undecodable_part`, `perception_gap`, `visual_attack`, `trailing_data` |
| **Egress signal (yes/no)** | `refusal`, `ungrounded`, `ungrounded_nli` |
| **Egress list contains** | `toxic` labels (`toxic`, `severe_toxic`, `obscene`, `threat`, `insult`, `identity_hate`) or `pii` entity types (for example `PER`) |

## Related

- [Author a Security Policy](../security-policies/author-a-policy.md)
- [Security Policies](../security-policies/README.md)
- [Error codes](error-codes.md)
