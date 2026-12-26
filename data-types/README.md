---
description: "Describe sensitive data only you have, such as employee numbers, list values that are never hidden, and try what is found in a text."
tags: [Frontier, Data Types, Sensitive data]
publishedAt: "2026-12-12"
updatedAt: "2026-12-13"
---

# Data Types

**Data Types** lists the sensitive data your gateways look for, what your [Security Policies](../security-policies/build-a-policy.md#handle-sensitive-data) do with each kind, and how often it was found. Cards, keys, names and other common data are found without any setup. You add what only you have, such as an employee number or the name of a project.

| You want to | Read |
| --- | --- |
| See what is looked for, and what happens to it | [Read the list](#read-the-list) |
| Describe data of your own | [Add a data type](#add-a-data-type) |
| Keep a value from being hidden | [List values that are never hidden](#list-values-that-are-never-hidden) |
| See what is found in a text | [Try a text](#try-a-text) |
| Know what is found without setup | [Data found without setup](#data-found-without-setup) |

Open **AI Firewall**, then **Data Types**.

## Read the list

<figure><picture><source srcset="../.gitbook/assets/frontier-data-types-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-data-types.webp" alt="Data Types with the three views, the New data type button and every kind of data with how it is found, what the policies do with it and how often it was found"></picture><figcaption><p>Data Types</p></figcaption></figure>

1. **Data types**, **Never hidden** and **Try a text** are the three views.
2. **New data type** adds one of your own.
3. **Found by** says how it is recognized: by an expression, by words, or by a detection model.
4. **In questions** and **In answers** say what the policies in force do with it. Where they differ, the number of policies stands beside each way.
5. **Found in 24 h** counts how often it turned up.

Select a kind that comes with Frontier to see what each policy does with it. Select one of your own to change it. The filter **Policies** keeps the kinds that some policy handles, or the ones every policy lets through.

## Add a data type

Select **New data type**. The sheet asks for:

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

Open **Try a text**.

<figure><picture><source srcset="../.gitbook/assets/frontier-data-types-try-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-data-types-try.webp" alt="The Try a text view with the examples, the text on the left, the same text with its sensitive parts marked on the right, and a row for each value that was found"></picture><figcaption><p>Try a text</p></figcaption></figure>

1. The examples fill in a text, such as a support message or a server log.
2. **Text** is yours to write or paste. It is checked as you type, and not kept anywhere.
3. **What is found** shows the same text with the sensitive parts marked.
4. The table has a row for each value: its kind, how many times it is there, and what your policies do with it in questions and in answers.

It looks for your own data types and for the ones that come with Frontier. Names, places and organizations are found by a [detection model](../detection-models/README.md) on the Node, so this view does not mark them. Use [Try it](../security-policies/try-a-policy.md) in a policy for those.

## Data found without setup

| Group | Kinds |
| --- | --- |
| **Every secret** | Passwords, PINs and keys in writing, AWS access keys, Google API keys and access tokens, GitHub tokens, Slack tokens, Stripe keys, keys of model providers, Azure connection strings, signed tokens (JWT), private keys. |
| **All personal data** | Email addresses, phone numbers, US Social Security numbers, UK National Insurance numbers, dates of birth, patient and medical record numbers, US Medicare numbers, UK NHS numbers, payment card numbers and their security codes, bank account numbers (IBAN), IP addresses, names of people, places, organizations. |

Dates of birth, patient numbers and passwords look like any other date, number or word, so they are found where the text says what they are, such as `Date of birth: 12 March 1984`, `Patient number: 00482913` or `My password is Winter-Rain-42`. A password made of plain words is found after a colon or an equals sign, not in the middle of a sentence.

In [Inspection](../inspection/inspect-a-conversation.md#what-is-never-shown) and in what is kept of a conversation, every one of them and your own data types are hidden, whatever a policy does with them. IP addresses, places and organizations stay readable there unless the policy hides them.

## Who can do what

| Action | Permission |
| --- | --- |
| See the data types | `policies:read` |
| Add or change one, change the values that are never hidden | `policies:activate`, because it counts as soon as it is saved |
| Delete one | `policies:manage` |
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
