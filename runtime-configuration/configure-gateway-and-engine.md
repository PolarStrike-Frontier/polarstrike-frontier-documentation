---
description: "Create a Node Policy for Frontier and set who may call a gateway, how much it takes, which engine checks its traffic, and how the engine works."
tags: [Frontier, Node Policy, Gateway, Engine]
publishedAt: "2026-11-20"
updatedAt: "2026-12-25"
---

# Set up a gateway and its engine

The Node Policy says how a gateway and an engine run: keys, limits, and which engine checks the traffic. It also has the [Security Policies](../security-policies/README.md) that say what is stopped.

| You want to | Read |
| --- | --- |
| Start a Node Policy for Frontier | [Create the Node Policy](#create-the-node-policy) |
| Find a setting | [Open the settings](#open-the-settings) |
| Set the proxies, the limits and the address of a gateway | [Proxies and limits](#proxies-and-limits) |
| Say who may use a gateway | [Caller keys](#caller-keys) |
| Choose the engine that checks the traffic | [Inspection](#inspection) |
| Check pictures, recordings and documents | [Images, audio and documents](#images-audio-and-documents) |
| Share contained conversations between gateways | [Conversations](#conversations) |
| Choose what is stopped on these gateways | [Security Policies](#security-policies) |
| Say what happens when a model fails | [Resilience](#resilience) |
| Tune the engine | [Engine](#engine) |
| Send the changes to the Nodes | [Save and publish](#save-and-publish) |

## Create the Node Policy

1. Open **Infrastructure**, then **Runtime Configuration**, then **Node Policies**.
2. Select **Create node policy**.
3. Enter a name and a description, then select **Create policy**.

The new policy opens. It runs a gateway and an engine. To run only one of them, or to add the roles of other technologies, choose the roles under **Information** in the platform's **Infrastructure**. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).

## Open the settings

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-gateway-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-gateway.webp" alt="A Node Policy with the Publish to nodes and Save draft buttons, the list of sections on the left, and the Gateway section"></picture><figcaption><p>The Frontier settings of a Node Policy</p></figcaption></figure>

1. The list on the left holds the sections of the policy. Select one to go there.
2. **Save draft** keeps your changes without sending them to a Node.
3. **Publish to nodes** sends the saved policy to every Node that uses it.

A policy with a gateway has the sections **Gateway**, **Conversations** and **Resilience**. One with an engine has **Engine**. Both have **Detection models** and **Security Policies**.

The first part of **Gateway** is **Routes**. See [Route models to their providers](route-to-models.md).

## Index for the decisions

In **Core Runtime**, under **Telemetry**, choose in **Default Index** where the gateway writes what it decides. Create an Index for it first, see [Manage Indexes](/docs/atlas/data-management/indexes.md). Without one, the decisions wait on the Node, and the figures of the **Overview** stay as they were.

One Node can use another Index: open the Node, then **Telemetry**, then **Change settings**.

## Proxies and limits

| Setting | What it does |
| --- | --- |
| **Trusted proxies** | The addresses of your own proxies. Only these may say which client, app or person a request comes from. The address of the client is read from `X-Forwarded-For`, so the proxy has to add it there. |
| **Largest request (bytes)** | A larger one is refused. |
| **Delay of a slowed request (ms)** | How long a request waits when a Security Policy slows it down. |
| **Answer length of a limited request (tokens)** | The longest answer when a Security Policy limits a request. |

A gateway takes requests on port 11435 of every address of its Node, and an engine on port 8081. An address belongs to one Node: to change it, open the Node, go to **Network**, and select **Change addresses**.
| **Wait for a connection to the model (s)**, **Wait for an answer from the model (s)** | How long the gateway waits before it tries the next route or gives up. |
| **Requests per second from one address**, **Requests one address may send at once** | Protect the gateway itself from a flood. 0 sets no limit. Limits for an app or a person belong in a Security Policy. |

## Caller keys

Without a key, everyone who reaches the gateway may use it.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-keys-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-keys.webp" alt="The Caller keys part of a Node Policy with a key that stands for an app and the paths it reaches"></picture><figcaption><p>Caller keys</p></figcaption></figure>

1. **Keys that reach everything** stand for no app. The caller says which app it is.
2. **Add a key for an app** adds a key of its own for one app.
3. **Stands for** chooses the [connected app](../connected-apps/README.md). The caller cannot change it, so this is the safe way to tell apps apart.
4. **Paths it reaches** limits the key to some paths. Leave it empty for all. A key that stands here twice reaches the paths of both.

Use a long random value for each key, and a different one for each app. [Send the keys](../connected-apps/send-traffic.md#send-the-keys) shows how an app sends it.

{% hint style="warning" %}
Set keys, or keep the gateway on a network that only your applications reach.
{% endhint %}

## Inspection

| Setting | What it does |
| --- | --- |
| **Inspect traffic** | Off passes every request on untouched. Nothing is checked, hidden or blocked, whatever the Security Policies say. The Overview warns about it. |
| **Which engine is asked first** | **Its own host first** is the fastest. **The pool first** keeps the work on the engines of a [pool](create-a-runtime-pool.md). **Only its own host** and **Only the pool** never ask anybody else. |
| **Engines on other hosts** | Off keeps the traffic on the Node, unless the Node names one engine: open it, go to **Network**, select **Change addresses** and enter the **Engine address**. |
| **Engine pool** | The pool to ask. Without one, any connected engine can help. |
| **Which engine of the pool is chosen** | **By priority**, **The least busy**, **In turn** or **The fastest**. |
| **Which engines of the pool may answer** | **Healthy only**, or **All but degraded ones**. |
| **Stop requests when no engine answers** | On refuses a request that nobody could check. Off lets it pass with only the rules and lists of the Security Policies. |
| **Wait for an engine on another host (ms)**, **Engines asked for one request** | How long the gateway waits, and how many engines it tries for one request. |

To see what a policy would do without stopping anything, do not turn off inspection. Set the Security Policy to **Observe**. See [Choose the traffic](../security-policies/build-a-policy.md#choose-the-traffic).

## Images, audio and documents

| Setting | What it does |
| --- | --- |
| **Inspect images and audio** | Reads the text in images and documents, writes down speech, and looks for hidden programs and data in files. |
| **Find instructions painted into images** | Compares each image with known attacks, for text that a reader of characters misses. |
| **Hold back media nothing could be read from** | Treats a file in which nothing readable was found as a risk. The model may see something in it. |
| **Likeness to a known attack**, **Lead over harmless images** | How sure the comparison must be. Leave them empty to use the values of the model. |
| **Files inspected in one request**, **Largest file inspected (bytes)** | 0 uses the built-in limits. |

Text in images, speech and painted instructions each need their [detection model](../detection-models/README.md) on the Node. What happens to a file that looks unsafe is decided by **Unsafe files** in the Security Policy.

### What the gateway can read

The gateway opens each file in a process of its own that reaches neither the network nor the keys of the Node, and that ends after the request.

| File | What is read |
| --- | --- |
| PNG, JPEG, BMP and GIF pictures | Printed text in upright lines, notes in the file, and what is hidden behind the picture. Of a moving picture, the first 16 frames. |
| WAV, MP3 and FLAC recordings | Speech of up to 30 minutes, and the notes in the file. |
| PDF | The text on the pages and beside them, forms, links, scripts and the pictures in it. The pages are not drawn. |
| Word, Excel, PowerPoint and other ZIP files | All texts and pictures in it, also comments and hidden sheets. A file with a password and an archive inside an archive are not opened. |
| SVG, HTML and plain text | Everything, also what a page would not show. |

All other files are not read, for example WebP, HEIF and TIFF pictures, OGG and M4A recordings, and videos. A file of which the caller sends only the address is not read either.

### What happens to a file nobody could read

It is never treated as if it had been checked:

- [Inspection](../inspection/inspect-a-conversation.md) and the event in the Index name the file and the reason.
- A Security Policy decides about it with the condition **Attachment** and the value **Unread**. The starting point **Only files that were read** refuses such files. Without a rule of this kind, the file goes on to the model and is marked.
- **When a detection model cannot answer** in the section [Engine](#engine) set to **Refuse requests** refuses these files too.

Files in answers are read before they go on to the user. A policy can hide sensitive values in texts, but not inside a file. When it finds one there, the file goes on as it is and the record says so. To stop such files, use a rule that blocks.

## Conversations

**Conversation state** says where the gateway keeps the risk of each conversation, and whether it is contained. **In each node** is the fastest. A gateway that sees a conversation for the first time, also after a restart, asks the Control Plane whether it is contained. **In the Control Plane** shares the state between gateways, so a conversation that one contains stops on every other one within 15 seconds. Choose it when several gateways serve the same apps. This is the only setting that needs a restart of the Node.

## Security Policies

This section lists the Security Policies the gateways of the Node Policy read, in order. **Choose policies** adds and removes them, and takes effect at once. It is the one part of the page that you do not save or publish. See [Choose where a policy runs](../security-policies/choose-where-a-policy-runs.md#start-from-the-node-policy).

A Node Policy that has only engines shows the Node Policies whose gateways can ask them. The gateway that asks decides, by its own Security Policies.

## Resilience

When a provider keeps failing, the gateway stops asking it for a while and uses the other routes.

| Setting | What it does |
| --- | --- |
| **Failures before a pause** | How many requests in a row must fail. |
| **Length of the pause (s)** | How long the provider is left alone. |
| **Good answers before it is trusted again** | How many tries must work after the pause. |

## Engine

These settings belong to the engine of the Node, for its own gateway and for the others that ask it.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-engine-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-engine.webp" alt="The Engine section of a Node Policy with where the models run, what happens when a model cannot answer, and how sure each model must be"></picture><figcaption><p>Engine</p></figcaption></figure>

1. **Where detection models run** chooses the processor or a graphics card. With **GPU required**, a Node without one refuses requests instead of checking them without its models.
2. **When a detection model cannot answer** goes on without it, goes on and warns, or refuses requests. The record of the request names the model that did not read it.
3. **Attack signatures** lets a strong signature decide alone, or only support what the model found. **Support the model** makes fewer mistakes with texts that talk about attacks.
4. **Prompt injection classifier** is a second, heavier model. It is skipped for text that is closer to an everyday message than to an attack. It also reads the last two and the last three messages of a conversation together, so an attack that is sent in pieces is found when its last piece arrives.
5. **How sure each model must be** is for models that find too much or too little. Leave the fields empty to use the values of the model.

| Setting | What it does |
| --- | --- |
| **Time for the prompt model (ms)** | When the model needs longer on average, signatures check alone until it is fast again. 0 sets no limit. |
| **Report unusual behavior** | Learns what is normal for each app and reports a request far beyond it, as the check **Unusual behavior**. |
| **Learn from attacks** | Remembers an attack a signature was sure of for a while, and finds the same attack in other words. |
| **Largest request it takes (bytes)** | A larger one from a gateway on another Node is refused. |

**Detection models** chooses the version of each model. See [How a Node picks a version](../detection-models/README.md#how-a-node-picks-a-version). A gateway and an engine on different Nodes always prove who they are to each other with the certificates of the Nodes.

## Save and publish

1. Select **Save draft**. A field with a problem is marked, and the button stays greyed out until it is right.
2. Select **Publish to nodes**. The button reads **Publishing / observing…** while the Nodes take the new revision.
3. **Publication reports** shows what each Node reported. **Revision history** compares the revisions.

Nodes apply the settings while they run. No request is refused for it, also not when the keys or the engine change. Only **Conversation state** waits for a restart of the Node.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a Node Policy | `nodes:read` |
| Create, change, save or publish it | `nodes:manage` |
| Choose its Security Policies | `policies:activate` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Fix the highlighted fields before saving.** | A value is missing or out of range. | Correct the marked field. |
| **Save or discard your changes first.** | Something is not saved yet. | Select **Save draft** or **Discard changes**. |
| **A newer revision exists. Discard changes to load it first.** | Somebody saved the policy after you opened it. | Select **Discard changes**, then make your change again. |
| The **Overview** says that a Node has no Index for decisions | The policy of the Node names no **Default Index**. | Choose one under **Telemetry**, then publish. What waited is written then. |
| Apps read that a request could not be checked | No engine answers, and **Stop requests when no engine answers** is on. | Check the engines under **Fabric**, then the pool. |

## Next steps

- [Route models to their providers](route-to-models.md)
- [Share engines in a pool](create-a-runtime-pool.md)
- [Send an app's traffic through a gateway](../connected-apps/send-traffic.md)
