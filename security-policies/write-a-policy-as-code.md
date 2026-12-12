---
description: "Edit a Security Policy as YAML: what the editor helps with, how the text and the builder stay the same, and every setting a policy file can hold."
tags: [Frontier, Security Policies, YAML]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Write a policy as code

Everything the builder shows can also be written as text. The **Code** view holds the same policy as YAML. Use it to change many things at once, to copy a block from one policy to another, or to keep policies beside your own code.

| You want to | Read |
| --- | --- |
| Edit a policy as text | [Use the editor](#use-the-editor) |
| See a whole policy written out | [An example](#an-example) |
| Look up a setting | [Every setting](#every-setting) |

Open a policy, then select **Code**.

## Use the editor

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-code-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-code.webp" alt="The Code view of a Security Policy with the YAML text, the save state and the list of problems below"></picture><figcaption><p>A Security Policy as code</p></figcaption></figure>

1. Press Ctrl+Space to see what fits at the cursor: settings, checks, actions, conditions, models and tools. Hold the pointer over a word to read what it does.
2. A mistake is underlined where it is, and listed under the editor with its line. Select one to go there.
3. The save state says whether the text is stored. A text with a mistake is kept on screen and is not saved until it is right.

The builder and the text are one policy. A change in the builder is written into your text as the smallest edit, so your comments, your order and your blank lines stay. While the text has a mistake, the builder shows the last version it could read.

## An example

This policy is for one app. It may only use two models, requests from outside the office are refused, and answers that name an internal project are replaced.

{% code title="A policy for one app" %}
```yaml
# Looked after by the support team.
mode: enforce
applies_to:
  apps: [support-assistant]

request:
  rules:
    - name: Only from the office
      when:
        none:
          - { fact: network, op: is, value: 10.0.0.0/8 }
      then:
        action: block
        message: Please use the assistant from the office network.
  checks:
    prompt_injection: { high: block, medium: quarantine, low: log_only }
    jailbreak: { high: block, medium: quarantine, low: log_only }
  data:
    secrets: { action: redact }
    personal: { action: redact, hide: restore }

models:
  allowed: [gpt-4o, gpt-4o-mini]
  requests_per_minute: 30

tools:
  approval: [refund_*]

response:
  rules:
    - name: Internal projects
      when:
        all:
          - { fact: text, op: contains, value: Project Bluebird }
      then:
        action: respond
        message: I cannot talk about that.
  data:
    secrets: { action: redact }

containment:
  on_block: true
  steps:
    - { risk: 100, action: throttle }
    - { risk: 200, action: quarantine }
```
{% endcode %}

## Every setting

What a policy leaves out is not used: a check that is not named is off, and data that is not named passes. Lists of names understand `*` for any text.

| Setting | What it holds |
| --- | --- |
| `mode` | `enforce` or `observe`. |
| `applies_to` | `apps`, `models`, `paths`, `callers`, `networks` and `nodes`. Each is a list. An empty one fits everything. |
| `request`, `response` | `rules`, `checks` and `data` for questions and for answers. |
| `request.rules` | Each rule has a `name`, a `when` with `all`, `any` and `none`, and a `then`. `enabled: false` keeps a rule without using it. |
| A condition | `fact`, `op` and `value`. The comparisons are `is`, `is_not`, `contains`, `matches`, `at_least` and `at_most`. |
| `then` | `action`, and if you want `message`, `model`, `route` and `continue: true` to keep checking. |
| `checks` | A check by its name, with an action for `high`, `medium` and `low`. |
| `data` | A kind of data or a group (`secrets`, `personal`, `custom`), with an `action`, `at_least` for the number of values, and `hide`: `label`, `mask` or `restore`. |
| `models` | `allowed`, `blocked`, `max_answer_tokens`, `requests_per_minute`, `tokens_per_minute`. |
| `tools` | `allowed`, `blocked`, `approval`, `memory`, `max_calls`, `max_argument_bytes`, `inspect_arguments`, `stop_risky_plans`. |
| `containment` | `steps` with a `risk` and an `action`, `on_block`, `release_after_minutes` (0 waits for a person), `risk_halves_every_minutes` (0 never forgets). |
| `trusted_text` | Texts your own app adds to every request. The checks skip them. |
| `approval_wait_seconds` | How long a request waits for a person, from 5 to 3600. |
| `replies` | What callers read, by action: `message`, and if you want `status` and `as_answer: true`. |

The names of actions, checks and conditions are in [Actions, checks and conditions](../reference/enforcement-actions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Not saved: the code has a mistake** | The text cannot be read as a policy. Nothing is lost, and gateways keep the published version. | Select the problem under the editor and correct it. |
| **Use spaces at the start of a line, not tabs.** | YAML does not allow tabs there. | Indent with two spaces. |
| A message that a word **is not a setting here** | The word is not known at this place. The message names the one it resembles. | Use the word it names. |
| **The code has a mistake** in the builder | The text was left with a mistake. | Select **Open the code**, or **Undo it**. |

## Next steps

- [Try a policy](try-a-policy.md)
- [Actions, checks and conditions](../reference/enforcement-actions.md)
- [Publish a policy](publish-a-policy.md)
