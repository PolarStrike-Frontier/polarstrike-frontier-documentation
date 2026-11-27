---
description: "Understand Detection Models: the model bundles the Frontier engine role runs inline, their kinds and channels, and how Nodes receive them."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Detection Models

The `engine` role runs detection models inline: semantic text similarity, OCR, speech recognition, vision, groundedness, moderation, PII recognition and refusal detection. Detection Models is where you publish model bundles and activate a release per channel. Nodes pull the version their Node Policy assigns, verify its SHA-256 and hot-reload it without a redeploy. Until a model is active for a kind, Nodes run with their bundled baseline for that kind.

In the Frontier navigation, select **Infrastructure** > **Detection Models** (`/console/frontier/infrastructure/semantic-models`).

<figure><picture><source srcset="../.gitbook/assets/frontier-detection-models-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-detection-models.png" alt="Detection Models page with the Publish a model bundle form and the list of published models"></picture><figcaption><p>Detection Models with the publish form and the published releases.</p></figcaption></figure>

## Model kinds

| Kind | Label in the Console |
| --- | --- |
| `semantic` | **Semantic (text)** |
| `multimodal_ocr` | **Multimodal OCR** |
| `audio_asr` | **Audio ASR** |
| `vision` | **Vision (CLIP)** |
| `nli` | **Groundedness (NLI)** |
| `moderation` | **Content moderation** |
| `pii` | **PII (NER)** |
| `rejection` | **Refusal detection** |

Each kind has the channels `stable`, `beta` and `canary`. One release per kind and channel is active.

## What the view shows

| Element | Content |
| --- | --- |
| **Publish a model bundle** | **Kind**, **Channel**, **Bundle archive (.zip)**, **Version**, **Notes (optional)**, **Publish bundle** |
| Columns | **Kind**, **Version**, **Channel**, **Status**, **Size**, **SHA-256**, **Notes**, **Published**, **Activate**, **Download** |

## States and badges

| Status | Meaning |
| --- | --- |
| **Active** | The release Nodes on this kind and channel download, unless their Node Policy pins another version. |
| **Inactive** | Published but not rolled out. |

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View models | `nodes:read` (**Nodes Read**) | `super_admin`, `realm_owner`, `node_operator`, `auditor` |
| Publish, activate | `nodes:manage` (**Nodes Manage**) | `super_admin`, `realm_owner`, `node_operator` |

The view also needs the license feature `ai-inline-detection` on top of the Frontier license.

## Tasks

- [Publish and activate a detection model](publish-a-model.md)

## Related

- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
- [Runtime Configuration](../runtime-configuration/README.md)
