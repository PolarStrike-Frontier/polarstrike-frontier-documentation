---
description: "See the detection models Frontier Nodes inspect with, which release is active on each channel, and how a Node picks its version."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Detection Models

Frontier Nodes read AI traffic with machine-learning models: one that understands what a text means, and others for images, speech, grounded answers, harmful content, personal data and refusals. **Detection Models** lists every model release the Control Plane holds and which one is active. A Node runs the release its Node Policy assigns and switches to a new one without a restart.

| You want to | Read |
| --- | --- |
| See which models Nodes use | [See the models](#see-the-models) |
| Know what each kind of model does | [Model kinds](#model-kinds) |
| Know how a Node picks its version | [How a Node picks a release](#how-a-node-picks-a-release) |
| Add a new release and roll it out | [Publish and activate a detection model](publish-a-model.md) |

Open **Infrastructure**, then **Detection Models**.

## See the models

<figure><picture><source srcset="../.gitbook/assets/frontier-models-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-models-list.webp" alt="The Detection Models page with the Kind and Status filters, the search box, the Publish bundle button and the model releases with their kind, version, channel, status, size, notes and publish time"></picture><figcaption><p>Detection Models</p></figcaption></figure>

1. **Kind** and **Status** keep the releases of one kind, or only the active or inactive ones.
2. **Search models** finds a release by its kind, version, channel or notes.
3. **Publish bundle** adds a new release. See [Publish and activate a detection model](publish-a-model.md).
4. **Version** names the release.
5. **Channel** is **stable**, **beta** or **canary**. Nodes follow one channel per kind.
6. **Status** is **Active** for the release Nodes on that channel download, **Inactive** for the others.
7. Select a row to open its menu: **Download bundle** downloads the release, and **Activate** makes an inactive release the one Nodes download.

The releases that come with the Control Plane carry the note **shipped with the control plane**.

## Model kinds

| Kind | What the model does |
| --- | --- |
| **Semantic (text)** | Recognizes what a prompt means, so an attack is caught in any wording. Semantic detection policies use it. |
| **Multimodal OCR** | Reads the text inside images. |
| **Audio ASR** | Turns speech in audio into text. |
| **Vision (CLIP)** | Recognizes attacks hidden in what an image shows. |
| **Groundedness (NLI)** | Checks whether an answer is supported by the context the model was given. |
| **Content moderation** | Labels harmful or toxic output. |
| **PII (NER)** | Finds personal data such as names in answers. |
| **Refusal detection** | Notices when the model refused, which helps spot an attack that got through. |

## How a Node picks a release

For each kind, the Node Policy names a channel and may pin an exact version. See [Engine & Models](../runtime-configuration/configure-gateway-and-engine.md#engine-and-models).

- On a channel, the Node runs the release that is **Active** on that channel.
- With a pinned version, it runs that version, whatever is active.
- When no release is active for a kind, the Node runs the model it was installed with.

A Node checks each release before it loads it and switches over while it keeps serving.

## Who can do what

| Action | Permission |
| --- | --- |
| See Detection Models, download a release | `nodes:read` |
| Publish or activate a release | `nodes:manage` |

Publishing and activating also need a License that covers inline detection models.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Inline detection models are shown as not licensed | The License does not cover them. | See [Import a License](/docs/platform/administration/import-a-license.md). |
| A Node still runs an older version | Its Node Policy pins that version, or it follows another channel. | Check **Detection models** in the Node Policy. |

## Next steps

- [Publish and activate a detection model](publish-a-model.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
- [Publish a semantic detection policy](../security-policies/publish-semantic-detection.md)
