---
description: "Upload a new version of a detection model, try it on a few Nodes, roll it out to all, and go back when it finds too much or too little."
tags: [Frontier, Detection Models]
publishedAt: "2026-11-20"
updatedAt: "2026-12-23"
---

# Upload and roll out a model

Uploading a version changes nothing on your Nodes. Rolling it out does. In between you can try it on a few of them.

| You want to | Read |
| --- | --- |
| Put the right files together | [Prepare the files](#prepare-the-files) |
| Upload a version | [Upload the version](#upload-the-version) |
| Try it on a few Nodes first | [Try it on a few Nodes](#try-it-on-a-few-nodes) |
| Give it to all Nodes, or go back | [Roll out or go back](#roll-out-or-go-back) |
| Remove an old version | [Remove a version](#remove-a-version) |

## Prepare the files

A version is a folder or a ZIP archive of at most 2 GB. It holds the model in the ONNX format, its tokenizer or its list of characters, and a manifest that names these files. The manifest also says what the model is for.

The models PolarStrike publishes are in PolarStrike Cloud, under **Downloads**. See [Download the software](/docs/platform/download-software.md). Unpack a tar.gz file before you upload it, and choose its folder.

| Model | Manifest |
| --- | --- |
| **Prompt injection and jailbreaks** | `model-manifest.json` |
| **Personal data** | `pii-manifest.json` |
| **Harmful content** | `moderation-manifest.json` |
| **Refused answers** | `rejection-manifest.json` |
| **Text in images** | `multimodal-manifest.json` |
| **Attacks painted into images** | `vision-manifest.json` |
| **Speech in audio** | `audio-manifest.json` |

To see how a manifest looks, download the version that is rolled out and start from it.

## Upload the version

Open **Infrastructure**, then **Detection Models**, and select **Upload a model**.

<figure><picture><source srcset="../.gitbook/assets/frontier-model-upload-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-model-upload.webp" alt="The Upload a detection model sheet with the chosen archive, the list of checks that passed, the version, the channel, the notes and the Roll it out at once switch"></picture><figcaption><p>Upload a detection model</p></figcaption></figure>

1. Drop the archive or the folder, or choose one. It is checked before anything is sent, and the sheet lists what is missing.
2. **Version** names it. The manifest's own name is filled in. A name that exists cannot be used again.
3. **Channel** is **stable** for all Nodes, or another one for a few. See [Try it on a few Nodes](#try-it-on-a-few-nodes).
4. **Notes** says what is better than before. It is shown in the list of versions.
5. **Roll it out at once** gives it to the Nodes as soon as it is uploaded. Leave it off to wait.

Keep the sheet open until the upload is done. If the connection breaks for longer than two minutes, upload the same files again: only the missing part is sent. The Control Plane compares every file with its checksum before it keeps the version.

## Try it on a few Nodes

1. Upload the version on another channel, for example **canary**, and roll it out there. A version belongs to one channel.
2. In the Node Policy of the Nodes that should try it, set the channel of the model to **canary** under **Detection models**, and publish the policy.
3. Use [Try it](../security-policies/try-a-policy.md) in a Security Policy and choose one of these Nodes. Run texts the new version should find, and texts it should leave alone.
4. When you are content, upload the same files on **stable** under another version name, and roll it out.

## Roll out or go back

Select the model. **Versions** lists everything that was uploaded for it.

<figure><picture><source srcset="../.gitbook/assets/frontier-model-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-model.webp" alt="The page of a detection model with the version that is rolled out, how many Nodes run it, the versions with their state, channel, upload time, size and notes, and Upload a version beside the search"></picture><figcaption><p>The versions of a model</p></figcaption></figure>

1. **Rolled out** and **On the Nodes** say what Nodes should run, and how many do.
2. **State** is **Rolled out**, **Not rolled out yet** or **Earlier version**.
3. Select a version for its menu: **Roll out** or **Roll back to**, **Download** and **Remove**.
4. **Upload a version**, beside the search, adds a version of this model.

Nodes take the version within two minutes and change to it while they keep working. Follow them under **Nodes**. Going back works the same way, and as fast.

## Remove a version

Open the menu of the version and select **Remove**. The version that is rolled out cannot be removed. Nodes that run a removed version keep it until another one is rolled out.

## Who can do what

| Action | Permission |
| --- | --- |
| Download a version | `nodes:read` |
| Upload, roll out or remove one | `releases:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A check says that a file is missing | The manifest names a file that is not in the archive. | Add the file, or correct its name in the manifest. |
| **This version exists already.** | Nodes that have this version would not notice the change. | Give the new one another name. |
| A Node **Could not install it** | The files do not fit the manifest, or the Node could not fetch them. It keeps its version and tries again. | Read **Why** under **Nodes**. Go back if needed. |
| It finds too much | The new version is less sure, or its threshold is too low. | Go back, or raise the value under **How sure each model must be** in the Node Policy. |

## Next steps

- [Detection Models](README.md)
- [Try a policy](../security-policies/try-a-policy.md)
- [Set up a gateway and its engine](../runtime-configuration/configure-gateway-and-engine.md)
