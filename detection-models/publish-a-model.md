---
description: "Upload a new detection model release, activate it on its channel so Nodes roll it out, and download a release."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Publish and activate a detection model

A new model release reaches Nodes in two steps. Publishing uploads it to the Control Plane, where it waits as **Inactive**. Activating makes it the release Nodes on its channel download. Test a release on **canary** or **beta** before you activate it on **stable**.

| You want to | Read |
| --- | --- |
| Upload a release | [Publish the bundle](#publish-the-bundle) |
| Roll a release out to Nodes | [Activate the release](#activate-the-release) |
| Keep a copy of a release | [Download a release](#download-a-release) |

Open **Infrastructure**, then **Detection Models**.

## Publish the bundle

Select **Publish bundle**.

<figure><picture><source srcset="../.gitbook/assets/frontier-model-publish-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-model-publish.webp" alt="The Publish a model bundle sheet with the Kind, Channel, Bundle archive, Version and Notes fields and the Publish bundle button"></picture><figcaption><p>Publish a model bundle</p></figcaption></figure>

1. **Kind** is the kind of model in the bundle, for example **Semantic (text)**.
2. **Channel** is **stable**, **beta** or **canary**.
3. **Bundle archive (.zip)** is the model bundle: a ZIP archive with the model manifest, the model files and the tokenizer or character set at its root.
4. **Version** names the release, for example **e5-small-int8-2026.06**. Choose a name you will recognize in a Node Policy.
5. **Notes (optional)** records what changed, such as evaluation results.
6. **Publish bundle** uploads the release. It stays greyed out until you choose a file and enter a version.

The release appears in the list as **Inactive**. Nodes do not download it yet.

## Activate the release

<figure><picture><source srcset="../.gitbook/assets/frontier-model-menu-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-model-menu.webp" alt="The row menu of a model release open, offering to download the bundle and to activate the release"></picture><figcaption><p>A release's row menu</p></figcaption></figure>

1. Select the release's row to open its menu.
2. Select **Activate**. It is offered only on a release that is not active.

Then select **Activate** in the **Activate model** confirmation. The release becomes **Active** on its channel, and the release that was active before becomes **Inactive**. Nodes that follow that channel, and are not pinned to another version, download it on their next check and switch over while they keep serving.

To go back, activate the earlier release again.

## Download a release

Select the release's row, then **Download bundle**. The bundle downloads as it was published.

## Who can do what

| Action | Permission |
| --- | --- |
| Download a release | `nodes:read` |
| Publish or activate a release | `nodes:manage` |

Publishing and activating also need a License that covers inline detection models.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Choose a bundle archive.** | No file is chosen. | Choose the ZIP archive. |
| **Enter a version.** | **Version** is empty. | Enter a version name. |
| The upload is refused as an unknown model kind | The bundle is for a kind Frontier does not support. | Pick the right **Kind**, or use a supported bundle. |
| Nodes keep the old release | They follow another channel, or their Node Policy pins a version. | Check **Detection models** in the Node Policy. See [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md#engine-and-models). |

## Next steps

- [Detection Models](README.md)
- [Configure the gateway and engine roles](../runtime-configuration/configure-gateway-and-engine.md)
