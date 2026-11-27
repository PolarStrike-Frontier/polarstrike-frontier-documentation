---
description: "Upload a detection model bundle for a kind and channel, activate it, and confirm that engine Nodes load it."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Publish and activate a detection model

Publishing stores a model bundle on the Control Plane. Activating it makes it the release that Nodes on that kind and channel download and hot-reload on their next sync.

## Before you begin

- `nodes:manage`: [Permissions](../reference/permissions.md).
- The license feature `ai-inline-detection`: [Licensing](/docs/platform).
- A model bundle `.zip` with its manifest, ONNX model and tokenizer or charset at the archive root: [Detection Models](README.md).
- Nodes running the `engine` role: [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md).

## Publish the bundle

1. In the Frontier navigation, select **Infrastructure** > **Detection Models**.
2. Under **Publish a model bundle**, choose the **Kind**, for example **Semantic (text)**, and the **Channel**: `stable`, `beta` or `canary`.
3. Select the **Bundle archive (.zip)**. The upload limit is 2 GiB.
4. Enter the **Version** and optional **Notes (optional)**, for example evaluation metrics.
5. Select **Publish bundle**. The release appears with status **Inactive**, its **Size** and **SHA-256**.

## Activate the release

1. Select **Activate** on the release.
2. Read **Activate model**: Nodes assigned to that channel, and not pinned to another version, download and hot-reload it on their next sync.
3. Confirm with **Activate**.

{% hint style="warning" %}
Activation changes detection on every Node that follows this kind and channel. Activate on `canary` or `beta` first and assign those channels to a test Node Policy.
{% endhint %}

{% hint style="success" %}
The release shows **Active**. The Node's monitoring tabs list the model version it loaded for the kind.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `VALIDATION_001` "unknown model kind" | 400 | The kind is not one of the eight supported kinds. | Choose a kind from the list. |
| `VALIDATION_001` "version is required" or "file is required" | 400 | A required field is empty. | Fill in **Version** and choose the archive. |
| `FEATURE_NOT_LICENSED` | 403 | The license lacks `ai-inline-detection`. | See [Licensing](/docs/platform). |
| **Upload failed** | n/a | The upload did not complete. | Read the code shown with the message and retry. |

## Next steps

- [Detection Models](README.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
