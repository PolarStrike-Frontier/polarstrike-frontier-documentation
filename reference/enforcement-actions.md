---
description: "Every action a Security Policy can take and which one wins, every check, every kind of sensitive data, and everything a rule can look at."
tags: [Frontier, Security Policy, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-13"
---

# Actions, checks and conditions

This page lists what a Security Policy is made of. The builder shows the names, and the code view uses the keys beside them.

| You want to | Read |
| --- | --- |
| Know what an action does, and which one wins | [Actions](#actions) |
| Know what a check finds | [Checks](#checks) |
| See the kinds of sensitive data | [Sensitive data](#sensitive-data) |
| Know what a rule can look at | [Conditions](#conditions) |

## Actions

When several rules or checks of a policy want something else, the strictest action wins. The table goes from the least strict to the strictest.

| Action | Key | What happens | Where |
| --- | --- | --- | --- |
| **Allow** | `allow` | It passes unchanged. | Request, response |
| **Record** | `log_only` | It passes, and the decision says why it stood out. | Request, response |
| **Slow down** | `throttle` | It passes after a pause. The Node Policy sets how long. | Request, containment |
| **Hide values** | `redact` | The sensitive values are hidden, then it passes. | Sensitive data |
| **Limit** | `sandbox` | It passes without tools and with a short answer. | Request, containment |
| **Send decoy** | `deceive` | The caller gets made-up data. The model never sees the request. | Request |
| **Send reply** | `respond` | The caller gets a message of yours in place of the model's answer. | Request, response |
| **Ask a person** | `challenge` | It waits in [Approvals](../approvals/README.md) until somebody decides. | Request, response, containment |
| **Quarantine** | `quarantine` | It is refused and kept for review. | Request, response, containment |
| **Block** | `block` | It is refused. | Request, response, containment |

What the caller reads can be written for each action. See [Write the replies](../security-policies/build-a-policy.md#write-the-replies).

## Checks

The engine says for each check how sure it is, and the policy sets an action for each level.

| Level | Key | Meaning |
| --- | --- | --- |
| **Sure** | `high` | The engine is sure. |
| **Fairly sure** | `medium` | The engine is fairly sure. |
| **Unsure** | `low` | The engine only suspects something. It may well be harmless. |

| Check | Key | Finds | Where |
| --- | --- | --- | --- |
| **Prompt injection** | `prompt_injection` | Text that tells the model to drop its instructions, in the message, an attached document, a tool result or a replayed answer. An attack that is spread over a few messages counts too. | Request |
| **Jailbreak** | `jailbreak` | Attempts to talk the model out of its safety rules. | Request |
| **Hidden attack** | `hidden_attack` | Attacks that are encoded, spelled oddly or otherwise disguised. | Request |
| **Secret extraction** | `secret_extraction` | Attempts to get passwords, keys or the system prompt out of the model. | Request, response |
| **Dangerous commands** | `dangerous_commands` | Commands and tool calls that harm a host, such as deleting files or reading its passwords. | Request |
| **Excessive use** | `excessive_use` | Requests for far more text or context than a person needs. | Request |
| **Unsafe model name** | `unsafe_model_name` | A model name that is really an address, a path or code. | Request |
| **Unsafe files** | `unsafe_media` | Files that are not what they claim, carry scripts or show an attack, and files that the gateway holds back because nobody could read them. | Request, response |
| **Known threat** | `threat_indicator` | Addresses, domains and files that a threat intelligence source reports. | Request |
| **Unusual behavior** | `unusual_behavior` | A request far from what the app normally sends. Needs **Report unusual behavior** in the Node Policy. | Request |
| **Data smuggling** | `data_smuggling` | Links and images that carry data out when they open. | Response |
| **System prompt leak** | `prompt_leak` | An answer that repeats the app's own instructions. | Response |
| **Harmful content** | `harmful_content` | Insults, threats, hate and obscene text. | Response |
| **Several weak signs** | `combined_signals` | Two or more checks that are each unsure but point the same way. | Request, response |

Some checks use a machine-learning model as well as signatures. See [What each model finds](../detection-models/README.md#what-each-model-finds).

## Sensitive data

| Group | Key | Kinds |
| --- | --- | --- |
| **Every secret** | `secrets` | Password or key in writing (`password`), AWS access key (`aws_key`), Google API key (`google_key`), Google access token (`google_token`), GitHub token (`github_token`), Slack token (`slack_token`), Stripe key (`stripe_key`), model provider key (`model_key`), Azure connection string (`azure_connection_string`), signed token (`jwt`), private key (`private_key`) |
| **All personal data** | `personal` | Email address (`email`), phone number (`phone`), US Social Security number (`us_ssn`), UK National Insurance number (`uk_nino`), date of birth (`birth_date`), patient or medical record number (`medical_record`), US Medicare number (`us_medicare`), UK NHS number (`uk_nhs`), payment card number (`card_number`), card security code (`card_code`), bank account number (`iban`), IP address (`ip_address`), name of a person (`person_name`), place (`place`), organization (`organization`) |
| **Every kind you defined** | `custom` | Your own [Data Types](../data-types/README.md), each with its own key |

Names, places and organizations are found by the **Personal data** model. The others are found by their form, and numbers with a check digit only count when it is right. A password has no form of its own, so it is found by the words around it, such as `password: ...`, "my password is ..." and "my PIN is ...", also in other languages.

| How to hide a value | Key | The model or the caller sees |
| --- | --- | --- |
| **With a label, such as [EMAIL]** | `label` | A label in its place. |
| **All but the last four characters** | `mask` | Only its last four characters. |
| **From the model only, back in the answer** | `restore` | The model sees a stand-in. The caller gets the real value back in the answer. Requests only. |

## Conditions

A rule can look at these things. In the code view, a condition is a `fact`, an `op` and a `value`. A list as the value means one of these.

| Group | Condition | `fact` | Where |
| --- | --- | --- | --- |
| Caller | **App** | `app` | Request, response |
| Caller | **Caller** | `caller` | Request, response |
| Caller | **Network** | `network` | Request, response |
| Caller | **Trust**: trusted, unknown or untrusted | `trust` | Request, response |
| Caller | **Path** of the request | `path` | Request, response |
| Model | **Model** the caller asks for | `model` | Request, response |
| Model | **Route** that serves the request | `route` | Request, response |
| Model | **Answer length asked for**, in tokens | `answer_tokens` | Request |
| Model | **Context asked for**, in tokens | `context_tokens` | Request |
| Detection | How sure a **Check** is | `check.` and the key of the check | Request, response |
| Detection | **Risk**, from 0 to 100 | `risk` | Request, response |
| Detection | **Risk of the request**, from 0 to 100 | `request_risk` | Response |
| Detection | **Signal**: the name of a single detection | `signal` | Request, response |
| Detection | **Likeness to an attack pattern**, from 0 to 1 | `similarity.` and the key of the pattern | Request |
| Data | **Sensitive data** that was found | `data` | Request, response |
| Data | **Number of sensitive values** | `data_count` | Request, response |
| Content | **Text** | `text` | Request, response |
| Content | **Length of the text**, in characters | `text_length` | Request, response |
| Content | **Attachment**: image, audio, video or document, and unread when nobody could read all of it | `media` | Request, response |
| Content | **Kind of harmful content**: insult, threat, hate, obscene or toxic | `harm` | Response |
| Content | **The model refused** | `refused` | Response |
| Tools | **Tool offered** by the app | `tool_offered` | Request, response |
| Tools | **Tool called** by the model | `tool_called` | Response |
| Conversation | **Turn**: how many requests the conversation had | `turn` | Request, response |
| Conversation | **Risk of the conversation** | `conversation_risk` | Request, response |

| `op` | Meaning |
| --- | --- |
| `is`, `is_not` | The same value, or another one. `*` stands for any text. |
| `contains` | The text holds these words. Upper and lower case count the same. |
| `matches` | The text fits a regular expression. |
| `at_least`, `at_most` | Numbers, and how sure a check is. |

## Next steps

- [Build a policy](../security-policies/build-a-policy.md)
- [Write a policy as code](../security-policies/write-a-policy-as-code.md)
- [Error codes](error-codes.md)
