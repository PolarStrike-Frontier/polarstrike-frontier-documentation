---
description: "Describe sensitive data only you have, such as employee numbers, list values that are never hidden, and try what is found in a text."
tags: [Frontier, Data Types, Sensitive data]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Data Types

Cards, keys, names and other common data are found without any setup. **Data Types** is where you describe what only you have, such as an employee number or the name of a project. A [Security Policy](../security-policies/build-a-policy.md#handle-sensitive-data) then decides whether it is hidden, refused or only recorded.

| You want to | Read |
| --- | --- |
| Describe data of your own | [Add a data type](#add-a-data-type) |
| Keep a value from being hidden | [List values that are never hidden](#list-values-that-are-never-hidden) |
| See what is found in a text | [Try a text](#try-a-text) |
| Know what is found without setup | [Data found without setup](#data-found-without-setup) |

Open **AI Firewall**, then **Data Types**.

## Add a data type

<figure><picture><source srcset="../.gitbook/assets/frontier-data-types-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-data-types.webp" alt="Data Types on Your data types with the three views, the New data type button and the data types with how they are found and how many policies use them"></picture><figcaption><p>Data Types</p></figcaption></figure>

1. **Your data types**, **Never hidden** and **Try a text** are the three views.
2. **New data type** adds one.
3. **Found by** says what it looks for.
4. **Used by** counts the policies that handle it apart from its group.

The sheet asks for:

| Field | Holds |
| --- | --- |
| **Name** | What people call it, such as **Employee number**. |
| **Key** | Its name in policies and in the label that takes its place. With the key `employee_number`, a hidden value reads `[EMPLOYEE_NUMBER]`. |
| **Regular expressions** | What it looks like, such as `\bEMP-\d{6}\b`. |
| **Words** | Whole words, in any case, such as the name of a project. |
| **Only near one of these words** | For a pattern that also fits harmless numbers. A match counts only beside one of these words. |
| **Digits must also pass** | A checksum for card or bank account numbers. |

Write a text under **Try it** in the sheet to see what would be found, before you save. A saved data type belongs to the group **Every kind you defined**, so policies that handle that group handle it at once.

## List values that are never hidden

Some values look sensitive and are not, such as a public phone number, a test card or a support address. Open **Never hidden** and add them, one on each line. `*` stands for any text, so `*@example.com` covers every address there.

The list counts in every policy, as soon as it is saved.

## Try a text

Open **Try a text** and write or paste one. Everything that is found is marked in the text and listed with its kind. It looks for your own data types and for the ones that come with the product. Names, places and organizations are found by a [detection model](../detection-models/README.md) on the Node, so this view does not mark them. Use [Try it](../security-policies/try-a-policy.md) in a policy for those.

## Data found without setup

| Group | Kinds |
| --- | --- |
| **Every secret** | Passwords and keys in writing, AWS access keys, Google API keys and access tokens, GitHub tokens, Slack tokens, Stripe keys, keys of model providers, Azure connection strings, signed tokens (JWT), private keys. |
| **All personal data** | Email addresses, phone numbers, US Social Security numbers, UK National Insurance numbers, payment card numbers, bank account numbers (IBAN), IP addresses, names of people, places, organizations. |

## Who can do what

| Action | Permission |
| --- | --- |
| See the data types | `policies:read` |
| Add, change or delete one, change the values that are never hidden | `policies:update` |
| Try a text | `policies:test` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The gateways cannot use this** | An expression is not right, or it also fits an empty text. The message names it. | Correct the expression. |
| **Another kind of data has this key. Choose a different one.** | The key is taken, by one of yours or by a built-in one. | Choose another **Key**. |
| A value is found but not hidden | The deciding policy lets it pass, or the value is on **Never hidden**. | Check **Sensitive data** in the policy, then the list. |

## Next steps

- [Handle sensitive data](../security-policies/build-a-policy.md#handle-sensitive-data)
- [Detection Library](../detection-library/README.md)
