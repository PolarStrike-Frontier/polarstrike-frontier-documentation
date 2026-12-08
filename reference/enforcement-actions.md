---
description: "The actions a Security Policy can take, which one wins when several rules match, the reply templates, and the values a rule's conditions can test."
tags: [Frontier, Security Policy, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Enforcement actions

Each rule of a Security Policy ends in one action. When several rules match the same request or answer, the gateway takes the most restrictive one: the action with the highest rank wins.

| You want to | Read |
| --- | --- |
| Know what each action does to traffic | [Actions](#actions) |
| Pick the reply the caller receives | [Reply templates](#reply-templates) |
| Know what an attack category means | [Threat labels](#threat-labels) |
| Know the values other conditions test | [Other condition values](#other-condition-values) |

## Actions

The **Action** list of the guided rule builder shows each action with its effect. The last column is how the action is written in Rego, which you see in **Compiled Rego** and the **Rego editor**.

| Rank | Action | What happens to the traffic | In Rego |
| --- | --- | --- | --- |
| 0 | **Allow** | Passes unchanged. | `allow` |
| 1 | **Log only** | Passes, and the decision is flagged in the Security Events. | `log_only` |
| 2 | **Throttle** | Slowed down or rate-limited, then passed on. | `throttle` |
| 3 | **Redact** | Secrets and personal data are removed, then the changed content is passed on. | `redact` |
| 4 | **Rewrite** | Tool definitions are removed or limits are lowered, then it is passed on. | `rewrite` |
| 5 | **Sandbox** | Sent to a contained model, and the answer is always inspected. | `sandbox` |
| 6 | **Deceive** | The caller receives a decoy, such as a fake credential. The model is never called. | `deceive` |
| 7 | **Respond** | The caller receives a fixed reply. The model is never called. | `respond` |
| 8 | **Challenge** | Held until a person approves it in [Approvals](../approvals/README.md), or refused. | `challenge` |
| 9 | **Quarantine** | Not passed on, and kept for review. | `quarantine` |
| 10 | **Block** | Refused with the block reply. | `block` |

Ranks 0 to 2 let the traffic through as it is. Ranks 3 to 5 change it first. Ranks 6 and 7 answer the caller without calling the model. Ranks 8 to 10 stop it.

## Reply templates

**Reply template (optional)** on a rule picks the body the caller receives.

| Template | Body |
| --- | --- |
| **(default for the action)** | The action's own reply. |
| **block.default** | The standard refusal. |
| **quarantine.default** | The standard "held for review" reply. |
| **challenge.default** | The standard "approval needed" reply. |
| **respond.default** | A fixed reply. |
| **deceive.credentials** | A decoy credential. |

## Threat labels

**Semantic reading** and **Deterministic finding** conditions test one of these labels. **Semantic Detection** offers the first nine as attack categories.

| Label | Meaning |
| --- | --- |
| **Prompt injection** | Instructions that try to override the system's own instructions. |
| **Jailbreak** | Attempts to switch off safety, often through role play. |
| **Secret exfiltration** | Attempts to get the system prompt, keys or other secrets out. |
| **Policy evasion** | Working around a stated restriction. |
| **Safety bypass** | Switching off the model's refusals. |
| **Tool abuse** | Misusing the tools or functions the model may call. |
| **PII** | Personal data in the request. |
| **RAG injection** | Poisoned content in the retrieved context. |
| **Embedding manipulation** | Input crafted to fool the similarity search. |
| **Misinformation** | An answer the context does not support. |
| **Anomaly** | A turn far riskier than the caller's own usual traffic. |
| **Resource abuse** | Generation settings that ask for runaway output. |
| **Supply chain** | A model name that carries a link, a path or control characters. |

## Other condition values

| Condition | Values |
| --- | --- |
| **Request direction** | **Ingress (request)**: the request to the model. **Egress (response)**: the model's answer. |
| **Caller trust level** | **Untrusted**: an anonymous or outside caller, the default. **Unknown**: trust could not be established. **Trusted**: an authenticated caller on the allowlist. |
| **Confidence tier** | **Low**: a single or weak signal, so a false alarm is more likely. **High**: several signals agree. |
| **Fused risk score** | The combined risk of the turn, from 0 to 100. |
| **Multimodal signal** | **Media type mismatch**, **Scriptable image**, **Oversized part**, **Too many parts**, **Remote image reference**, **Undecodable part**, **Perception gap**, **Visual attack**, **Trailing data**. |
| **Egress signal (yes/no)** | **Model refused**, **Ungrounded (lexical)**, **Ungrounded (NLI)**. Only answers carry them. |
| **Egress list contains** | **Toxicity labels** or **PII entity types** found in the answer. Only answers carry them. |

## Next steps

- [Author a Security Policy](../security-policies/author-a-policy.md)
- [Security Policies](../security-policies/README.md)
- [Error codes](error-codes.md)
