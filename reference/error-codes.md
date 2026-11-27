---
description: "Every error code the Frontier routes return, with its HTTP status, meaning and the action that resolves it."
tags: [Frontier, Error codes, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Error codes

When the Control Plane refuses a Frontier request, the Console shows the error code and message the Control Plane returned. Use this table to find the cause.

## Platform codes

These codes can come from any Frontier route.

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `UNAUTHENTICATED` | 401 | The session expired or is missing. | Sign in again. |
| `FORBIDDEN` | 403 | Your roles lack the permission the route needs. | See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED` | 403 | No license covers Frontier, or the feature `ai-inline-detection` for Detection Models. | See [Licensing](/docs/platform). |
| `PRODUCT_HARD_LOCKED` | 423 | The Frontier license is hard-locked. | Renew or correct the license. |
| `LICENSE_READ_ONLY` | 423 | A soft lock makes Frontier read-only: reads continue, changes are refused. | Correct the license; enforcement on Nodes continues. |
| `NOT_FOUND` | 404 | The record does not exist in your realm. | Refresh the view. |
| `CONFLICT` | 409 | The record changed or is in a state that refuses the change. | Refresh and retry. |
| `VALIDATION_001` | 400 | A field is missing, too long or invalid. The message names the field. | Correct the field. |
| `RATE_LIMITED` | 429 | Too many requests. | Wait and retry. |
| `DATABASE_001`, `SERVER_001` | 500 | An internal failure. | Retry; collect the Control Plane log if it persists. |

## Security Policies and bundles

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `POLICY_READONLY` | 409 | The policy is a repo-bundled built-in; it cannot be reverted or deleted. | Clone its bundle with deep copy and edit the copy. |
| `POLICY_GROUP_CROSS_PRODUCT` | 422 | A selected Node group contains Nodes serving roles of other products. | Choose Node groups whose members run only `gateway`, `engine` or `ingestor`. |
| `BUNDLE_NOT_FOUND` | 404 | The bundle does not exist in this realm. | Refresh the list. |
| `BUNDLE_DELETE_REFUSED` | 409 | The bundle is the protected default bundle, or it no longer exists. | Delete only custom bundles. |
| `BUNDLE_MEMBER_NOT_FOUND` | 404 | The policy is not a member of the bundle. | Refresh the bundle. |
| `BUNDLE_CREATE_FAILED` | 500 | The bundle could not be created. | Retry. |
| `NODE_POLICY_OR_BUNDLE_NOT_FOUND` | 404 | The Node Policy or bundle of an assignment does not exist. | Choose an existing Node Policy. |

## Connected Apps

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `APP_SLUG_TAKEN` | 409 | Another app in this realm already uses this slug. | Choose a different slug. |
| `POLICY_NOT_FOUND` | 409 | The policy could not be targeted at the app. | Choose an existing Security Policy. |

## Inspection

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CAPABILITY_NOT_COMPILED` | 503 | This Control Plane is built without an Indexer, so AI IoC audit records cannot be read. | Run a Control Plane with an Indexer. |
| `INDEXER_QUERY_001` | 502 | The Indexer did not answer the AI IoC search, or its result could not be read. | Check Indexer health, see [Indexers](/docs/platform). |
| `VALIDATION_001` "this node does not serve the required Frontier role" | 400 | The command targets a Node without `gateway` (or `engine` for feedback). | Target a gateway Node. |
| `VALIDATION_001` "invalid inspection command payload" | 400 | The directive, release or feedback payload is malformed or too long. | Refresh and retry. |

## Approvals

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `CONFLICT` "approval is already decided or expired; read its retained result" | 409 | Another reviewer decided, or the deadline passed. | Read the recorded decision. |
| `CONFLICT` "approval has expired; no decision or delivery was committed" | 409 | The deadline passed while you decided. | No action possible. |
| `CONFLICT` "approval target is missing, disabled or revoked" | 409 | The requesting Node is no longer active. | Check the Node. |
| `VALIDATION_001` "invalid approval verdict" | 400 | The verdict is not approve or deny. | Retry from the Console. |

## Detection Models

| Code | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `VALIDATION_001` "unknown model kind" | 400 | The kind is not `semantic`, `multimodal_ocr`, `audio_asr`, `vision`, `nli`, `moderation`, `pii` or `rejection`. | Choose a supported kind. |
| `VALIDATION_001` "version is required", "file is required" | 400 | A required upload field is missing. | Fill in the field. |

## Gateway responses

The gateway itself returns these codes to the calling application:

| Code | Meaning |
| --- | --- |
| `SUBJECT_TOKEN_BUDGET_EXCEEDED` | The per-subject token budget of the Node Policy refused the request. |
| `503` from the gateway | The upstream circuit breaker is open, or the remote engine is unavailable and the gateway fails closed. |

## Related

- [Permissions](permissions.md)
- [Enforcement actions](enforcement-actions.md)
- [Before you begin](../before-you-begin.md)
