---
description: "Look up a Frontier error code you copied with Copy error details: what it means in plain words and what to do."
tags: [Frontier, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Error codes

When Frontier refuses an action, the Console explains what failed and what to do. It never shows a code on screen. **Copy error details** puts the explanation and a short reference on your clipboard, for example `APP_SLUG_TAKEN` followed by the response status and a request id. Look the code up on this page, and quote the whole reference when you ask for help.

| You want to | Read |
| --- | --- |
| Understand a code every page can return | [Codes any page can return](#codes-any-page-can-return) |
| Look up a code from Security Policies, the Detection Library or Data Types | [Security Policies](#security-policies) |
| Look up a code from Connected Apps | [Connected Apps](#connected-apps) |
| Look up a code from Inspection | [Inspection](#inspection) |
| Look up a code from Approvals | [Approvals](#approvals) |
| Look up a code from Detection Models | [Detection Models](#detection-models) |
| Understand what the gateway answers an application | [What the gateway answers an application](#what-the-gateway-answers-an-application) |

## Codes any page can return

Most refusals use a few shared codes. The sentence that follows the code tells you the cause, so read it in full.

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` | A value is missing or outside what Frontier accepts. The message names the value, for example the name. | Correct the value and try again. |
| `CONFLICT` | The record changed after you opened it, or its state does not allow the action. | Reload the page, check the record, then repeat the action. |
| `NOT_FOUND` | The record does not exist in this tenant, or you may not know that it exists. | Check the tenant you are working in, then reload the list. |
| `FORBIDDEN` | Your roles do not hold the permission. | Ask an administrator for the permission named on the [Permissions](permissions.md) page. |
| `FEATURE_NOT_LICENSED` | The License does not cover Frontier, or does not cover inline detection models. | See [Import a License](/docs/platform/administration/import-a-license.md). |
| `LICENSE_READ_ONLY` | The License is in a state that keeps Frontier readable but refuses changes. Nodes keep enforcing. | Correct the License. |
| `PRODUCT_HARD_LOCKED` | The License locks Frontier completely. | Renew or correct the License. |

Sign-in codes and the remaining shared codes are in [Error messages and codes](/docs/platform/reference/error-codes.md).

## Security Policies

| Code | What it means | What to do |
| --- | --- | --- |
| `SECURITY_POLICY_NAME_TAKEN` | Another policy in this tenant has this name. | Choose another name. |
| `SECURITY_POLICY_HAS_ERRORS` | The policy has a mistake, so it cannot be published. The message names the place. | Open the policy. The part with the mistake is marked. |
| `SECURITY_POLICY_UNREADABLE` | The stored policy was written by a newer version of the platform. | Update the Control Plane. |
| `DETECTION_ENTRY_HAS_ERRORS` | An attack pattern or a threat list has a mistake, for example an example that is too short. | Correct the place the message names. |
| `DATA_TYPE_KEY_TAKEN` | Another data type in this tenant uses this key. | Choose another key. |
| `DATA_TYPE_HAS_ERRORS` | The pattern of a data type is not valid, or a value in it is. | Correct the place the message names. |

## Connected Apps

| Code | What it means | What to do |
| --- | --- | --- |
| `APP_SLUG_TAKEN` | Another app in this tenant already uses this short name. | Choose a different **Short name**. |

## Inspection

| Code | What it means | What to do |
| --- | --- | --- |
| `VALIDATION_001` with **This Node no longer runs a gateway** | The Node no longer runs a gateway. | Open the conversation again. If its Node changed, the live view is gone, but its decisions stay in Discover. |
| `INDEXER_UNAVAILABLE` | No Indexer can be asked, so AI indicators cannot be searched. | Check under **Infrastructure**, **Indexers** that an Indexer of Atlas is online, then try again. |
| `INDEXER_QUERY_001` | The Indexer did not answer, or its answer could not be read. | Check the Indexer under **Infrastructure**, **Indexers**, then try again. |

## Approvals

| Code | What it means | What to do |
| --- | --- | --- |
| `CONFLICT` with **This request was decided before, or it ran out** | Someone else decided first, or the time ran out. | Open the **Decided** tab to read the result. |
| `CONFLICT` with **This request ran out before it was decided** | The time ran out while you decided. Nothing was sent to the gateway. | Nothing to do: the gateway already refused the request. |
| `CONFLICT` with **The Node that asked is gone or was disabled** | The gateway Node that holds the request is no longer active. | Check the Node under **Infrastructure**, **Nodes**. |

## Detection Models

| Code | What it means | What to do |
| --- | --- | --- |
| `MODEL_VERSION_EXISTS` | This model has a version with this name already. Nodes that run it would not notice the change. | Give the new version another name. |
| `VALIDATION_001` | The archive lacks a file, or a file does not fit its checksum. The message names it. | Build the archive again. See [Prepare the files](../detection-models/publish-a-model.md#prepare-the-files). |

## What the gateway answers an application

These answers reach the application that sent the request, not the platform. The gateway writes them in the form the app's library knows, so most libraries show them as an error of the provider. The answer holds a `code`.

| Status | `code` | What it means | What to do |
| --- | --- | --- | --- |
| 403 | `blocked_by_policy` | A Security Policy blocked the question, or held back the answer. | Open the conversation under **Inspection** to see why. |
| 451 | `blocked_by_policy` | The question or the answer is quarantined, nobody approved it, or the whole conversation is contained. | See [Contain or release a conversation](../inspection/contain-a-conversation.md) and [Approvals](../approvals/README.md). |
| 401 | `invalid_api_key` | The gateway asks for a key, and the request has none or a wrong one. | See [Send the keys](../connected-apps/send-traffic.md#send-the-keys). |
| 403 | `key_out_of_scope` | The key does not reach this path. | Change **Paths it reaches** under [Caller keys](../runtime-configuration/configure-gateway-and-engine.md#caller-keys). |
| 413 | `invalid_request` | The request is larger than the gateway accepts. | Raise **Largest request (bytes)** in the Node Policy. |
| 422 | `file_not_inspected` | Nobody could read a file in the question or the answer, and the gateway refuses what nobody checked. Sending it again does not help. | Send the content as text or in another format, or leave the file out. See [What happens to a file nobody could read](../runtime-configuration/configure-gateway-and-engine.md#what-happens-to-a-file-nobody-could-read). |
| 429 | `rate_limit_exceeded` | A limit of a Security Policy or of the gateway is reached. | Wait as long as `Retry-After` says. See [Limit models and tools](../security-policies/build-a-policy.md#limit-models-and-tools). |
| 501 | `not_supported` | The app opened a WebSocket connection. | Use the HTTP interface of the provider. |
| 502 | `upstream_error` | No route fits the request, or no provider could be reached. | See [Route models to their providers](../runtime-configuration/route-to-models.md). |
| 503 | `upstream_error` | Every provider that fits is paused after failures. | Try again shortly. |
| 503 | `inspection_unavailable` | No engine answered, and the gateway refuses what nobody checked. | Check the engines under **Runtime Configuration**, **Fabric**. |
| 503 | `conversation_unavailable` | The state of the conversation could not be read from the Control Plane. | Check that the gateway reaches the Control Plane. |
| 503 | `gateway_busy` | The gateway has more requests than it can serve. | Try again shortly, or add a gateway. |

A policy can set another message and another status for its own answers. See [Write the replies](../security-policies/build-a-policy.md#write-the-replies).

## Next steps

- [Permissions](permissions.md)
- [Actions, checks and conditions](enforcement-actions.md)
- [Before you begin](../before-you-begin.md)
