---
description: "Look up a Frontier error code you copied with Copy error details: what it means in plain words and what to do."
tags: [Frontier, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Error codes

When Frontier refuses an action, the Console explains what failed and what to do. It never shows a code on screen. **Copy error details** puts the explanation and a short reference on your clipboard, for example `APP_SLUG_TAKEN` followed by the response status and a request id. Look the code up on this page, and quote the whole reference when you ask for help.

| You want to | Read |
| --- | --- |
| Understand a code every page can return | [Codes any page can return](#codes-any-page-can-return) |
| Look up a code from Security Policies or Policy Bundles | [Security Policies and Policy Bundles](#security-policies-and-policy-bundles) |
| Look up a code from Connected Apps | [Connected Apps](#connected-apps) |
| Look up a code from Inspection | [Inspection](#inspection) |
| Look up a code from Approvals | [Approvals](#approvals) |
| Look up a code from Detection Models | [Detection Models](#detection-models) |
| Understand what the gateway answers an application | [What the gateway answers an application](#what-the-gateway-answers-an-application) |

## Codes any page can return

Most refusals use a few shared codes. The sentence that follows the code tells you the cause, so read it in full.

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` | A value is missing or outside what Frontier accepts. The message names the value, for example **bundle name is required**. | Correct the value and try again. |
| `CONFLICT` | The record changed after you opened it, or its state does not allow the action. | Reload the page, check the record, then repeat the action. |
| `NOT_FOUND` | The record does not exist in this realm, or you may not know that it exists. | Check the realm you are working in, then reload the list. |
| `FORBIDDEN` | Your roles do not hold the permission. | Ask an administrator for the permission named on the [Permissions](permissions.md) page. |
| `FEATURE_NOT_LICENSED` | The License does not cover Frontier, or does not cover inline detection models. | See [Import a License](/docs/platform/administration/import-a-license.md). |
| `LICENSE_READ_ONLY` | The License is in a state that keeps Frontier readable but refuses changes. Nodes keep enforcing. | Correct the License. |
| `PRODUCT_HARD_LOCKED` | The License locks Frontier completely. | Renew or correct the License. |

Sign-in codes and the remaining shared codes are in [Error messages and codes](/docs/platform/reference/error-codes.md).

## Security Policies and Policy Bundles

| Code | What it means | What to do |
| --- | --- | --- |
| `POLICY_READONLY` | The policy is built in. It cannot be changed, reverted or deleted. | Clone its bundle with **Deep-copy the policies (independent editable copies)** and change the copy. See [Clone a bundle](../policy-bundles/README.md#clone-a-bundle). |
| `POLICY_GROUP_CROSS_PRODUCT` | A Node group you picked under **Node groups** holds Nodes that run roles of other products. | Pick Node groups whose Nodes run only Frontier roles, or leave **Node groups** empty. |
| `POLICY_NOT_FOUND` | The policy you tried to target at an app no longer exists. | Reload the app and pick an existing policy. |
| `BUNDLE_NOT_FOUND` | The bundle does not exist in this realm. | Reload **Policy Bundles**. |
| `BUNDLE_DELETE_REFUSED` | The bundle is the default bundle, which cannot be deleted, or it is already gone. | Delete only custom bundles. |
| `BUNDLE_MEMBER_NOT_FOUND` | The policy is no longer in the bundle. | Reload the bundle. |
| `BUNDLE_CREATE_FAILED` | The bundle could not be created. | Try again. If it keeps failing, quote the reference when you ask for help. |
| `NODE_POLICY_OR_BUNDLE_NOT_FOUND` | The Node Policy or the bundle of an assignment no longer exists. | Reload and pick an existing Node Policy. |

## Connected Apps

| Code | What it means | What to do |
| --- | --- | --- |
| `APP_SLUG_TAKEN` | Another app in this realm already uses this slug. | Choose a different **Slug**. |

## Inspection

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` with **this node does not serve the required Frontier role** | The conversation's Node does not run the gateway role, or the engine role for attack feedback. | Act on a conversation of a gateway Node. |
| `VALIDATION_001` with **invalid inspection command payload** | The command could not be read, for example a reason that is too long. | Reload the page and try again. |
| `VALIDATION_001` with **search text must be at most 256 characters** | The AI IoC search is longer than 256 characters. | Shorten the search. |
| `CAPABILITY_NOT_COMPILED` | This Control Plane runs without Indexer support, so AI IoCs cannot be searched. | Run a Control Plane with Indexer support. |
| `INDEXER_QUERY_001` | The Indexer did not answer the AI IoC search, or its answer could not be read. | Check the Indexer under **Infrastructure**, **Indexers**, then try again. |

## Approvals

| Code | What it means | What to do |
| --- | --- | --- |
| `CONFLICT` with **approval is already decided or expired** | Someone else decided first, or the time ran out. | Open the **Decided** tab to read the result. |
| `CONFLICT` with **approval has expired; no decision or delivery was committed** | The time ran out while you decided. Nothing was sent to the gateway. | Nothing to do: the gateway already refused the request. |
| `CONFLICT` with **approval target is missing, disabled or revoked** | The gateway Node that holds the request is no longer active. | Check the Node under **Infrastructure**, **Nodes**. |
| `VALIDATION_001` with **invalid approval verdict** | The decision could not be read. | Reload the page and decide again. |

## Detection Models

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` with **unknown model kind** | The **Kind** is not one Frontier supports. | Pick a **Kind** from the list. |
| `VALIDATION_001` with **version is required** or **file is required** | The **Version** or the **Bundle archive (.zip)** is missing. | Fill in the field. |

## What the gateway answers an application

These answers reach the application that sent the request, not the Console.

| Answer | What it means |
| --- | --- |
| `SUBJECT_TOKEN_BUDGET_EXCEEDED` | The caller used up the token budget its Node Policy allows. |
| The challenge reply | A Security Policy asked for a person's approval and nobody approved in time, or someone denied it. See [Approvals](../approvals/README.md). |
| The block reply | A Security Policy, or a quarantine of the conversation, refused the request. See [Enforcement actions](enforcement-actions.md). |
| Service unavailable | The upstream model keeps failing, or the gateway cannot reach its engine and refuses rather than let traffic through uninspected. |

## Next steps

- [Permissions](permissions.md)
- [Enforcement actions](enforcement-actions.md)
- [Before you begin](../before-you-begin.md)
