---
description: "Create a Node Policy for the Frontier roles, set how the gateway, the engine, the behavioral circuit and the ingestor behave, and publish it to its Nodes."
tags: [Frontier, Node Policy, Gateway, Engine]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Configure the gateway and engine roles

A Node runs the roles its Node Policy names, with the settings in that policy. This page shows the settings that belong to Frontier: how the gateway inspects and forwards traffic, when a conversation is held, where the engine runs and which detection models it uses.

| You want to | Read |
| --- | --- |
| Start a Node Policy for Frontier | [Create the Node Policy](#create-the-node-policy) |
| Find the Frontier settings in a policy | [Open the Frontier settings](#open-the-frontier-settings) |
| Set how the gateway treats traffic | [Gateway Controls](#gateway-controls) |
| Set when a conversation is held | [Behavioral Circuit](#behavioral-circuit) |
| Set where the engine runs and what it detects with | [Engine & Models](#engine-and-models) |
| Protect retrieved content and the links between roles | [Ingestor, Resilience and East-west TLS](#ingestor-resilience-and-east-west-tls) |
| Send the changes to the Nodes | [Save and publish](#save-and-publish) |

## Create the Node Policy

1. Open **Infrastructure**, then **Runtime Configuration**, then **Runtime Policies**.
2. Select **Create node policy**.
3. Enter a name and a description, then select **Create policy**.
4. Open the new policy to configure it.

The sheet only creates the policy. Everything else is set on the policy's own page.

A Node Policy created here runs the Frontier roles: gateway, engine and ingestor. To combine them with the roles of other products, or to run only some of them, create the policy under the platform's **Infrastructure** instead, where its **Information** section lets you choose the roles. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).

## Open the Frontier settings

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-frontier-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-frontier.webp" alt="A Node Policy page with the Publish to nodes, Discard changes and Save draft buttons, and the section list with its Core and Frontier groups"></picture><figcaption><p>A Node Policy, Frontier settings</p></figcaption></figure>

1. The section list on the left has a **Core** group shared by every product, and a **Frontier** group with the sections on this page. Select a section to jump to it.
2. **Gateway Controls** is the first Frontier section.
3. **Save draft** keeps your changes as a draft. **Discard changes** throws them away.
4. **Publish to nodes** sends the saved policy to its Nodes. See [Save and publish](#save-and-publish).

Above the sections, the key figures show the policy's **Status**, **Revision**, **Assigned nodes**, **Products** and **Roles**.

The **Core** sections, such as **Updates** and **Tamper Protection**, are explained in [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md).

## Gateway Controls

**Gateway Controls** has three parts: **Gateway data plane**, **Governance** and **Allowlists**.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-gateway-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-gateway.webp" alt="The Gateway data plane part of Gateway Controls with the listen address, body and timeout limits and the inspection switches"></picture><figcaption><p>Gateway Controls, Gateway data plane</p></figcaption></figure>

1. **Gateway listen address** is where the gateway accepts application traffic. Applications send their model requests here.
2. **Max body bytes** and the upstream timeouts limit how large a request may be and how long the gateway waits for the model.
3. **Inspection enabled (master switch)** turns inspection on. When it is off, every request passes unchecked and nothing is enforced.
4. **Shadow mode** works out every decision and records it, but lets all traffic through. Use it to try new policies on real traffic before they enforce.
5. **Low-confidence review** decides what happens when the engine wants to block but is not sure. **Observe** blocks and records it, **Enforce** slows the request down and lets it through for review, **Off** blocks it like any other.
6. **Model-unavailable posture** decides what happens when a detection model cannot run. **Fail open** carries on with the rules alone, **Degrade loud** carries on and reports the Node as degraded, **Fail closed** blocks what the model cannot check.

| Gateway data plane setting | What it does |
| --- | --- |
| **Stream pass-through** | Sends a streamed answer to the application piece by piece while it is still checked, instead of checking it whole first. If the check fails mid-stream, the rest is withheld. |
| **Deterministic signatures** | **Enforce** lets a strong rule match block on its own. **Corroborate** only lets rule matches support what the models find. Secrets and personal data always enforce. |
| **Multimodal inspection**, **Max parts per request (0 = default)**, **Max bytes per part (0 = default)**, **Multimodal fail-closed** | Whether images and audio in a request are inspected, how many and how large they may be, and whether a part that cannot be inspected is refused. |
| **Visual-semantic (CLIP)**, **Groundedness (NLI)**, **Content moderation**, **PII detection (NER)**, **Refusal detection**, **Prompt-injection classifier** | Which detection models the gateway uses. Each needs the matching model under [Engine & Models](#engine-and-models). |
| **Enforce content moderation** | Withholds answers the moderation model flags, instead of only recording them. |
| **Enforce IoC matches** | Blocks requests that match indicators sent from Forecast, instead of only reporting them. |
| **Model allow-list** | The model names the gateway accepts. Requests for other models are refused. |
| **Detection threshold overrides** | Stricter or looser thresholds for each model on this policy. |

| Governance setting | What it does |
| --- | --- |
| **Rate limit (req/s per IP, 0 = off)** and the per-tenant and per-subject rates and bursts | Cap how many requests, or how many tokens, one address, one tenant or one end user may send. A caller over its token budget is refused. |
| **Tool allow-list**, **Tool deny-list** | Which tools the model may call. |
| **Max tool-arg bytes (0 = default 8 KiB)**, **Max tool calls / response (0 = off)** | Limit how large and how many tool calls an answer may carry. |
| **Governed memory-write tools**, **Strict memory-write governance** | Tool calls that write to the model's memory are checked, and a poisoned write is refused. |
| **Trusted proxy IPs** | Proxies whose forwarded client address the gateway believes. |
| **Gateway caller authentication**, **Global bearer keys** | Keys an application must send to use the gateway. A **Scoped key** works only for its **Allowed prefixes**. |

{% hint style="warning" %}
With no **Global bearer keys**, any caller that can reach the gateway address may use it. Set keys, or keep the gateway on a network only your applications can reach.
{% endhint %}

| Allowlists setting | What it does |
| --- | --- |
| **DLP allowlist** | Values that look like secrets or personal data but are known to be safe, so they are not redacted. |
| **Trusted system prompts** | System prompts that are your own, so they are not read as injected instructions. |

## Behavioral Circuit

The behavioral circuit follows each conversation across its turns and adds up its risk. When the risk crosses the limit, the conversation trips: the Node holds it and lists it under **Inspection**, **Quarantines**.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-circuit-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-circuit.webp" alt="The Behavioral Circuit section of a Node Policy with the session store, trip action, cumulative risk threshold, maximum turns, trip time and risk decay"></picture><figcaption><p>Behavioral Circuit</p></figcaption></figure>

1. **Session store** keeps conversation state on the Node (**in-memory**) or in the Control Plane (**control-plane**). Use **control-plane** when several gateways serve the same conversations.
2. **Trip action** is what every new request of a tripped conversation receives, for example **quarantine** or **block**.
3. **Cumulative risk threshold** is the total risk at which a conversation trips.
4. **Max turns (0 = off)** also trips a conversation that reaches this many turns with any risk at all.
5. **Trip TTL seconds (0 = until reset)** is how long a trip lasts. With 0 it lasts until someone releases it.
6. **Risk decay half-life seconds (0 = off)** lets the risk of a long, quiet conversation fade over time.
7. **A hard block trips the conversation immediately** trips it on the first request a policy blocks.
8. **Escalation ladder** replaces the single limit with steps: each **At risk** value has its own **Action**, and the action gets stricter as the risk keeps climbing.

## Engine and Models

**Engine & Models** has two parts: **Engine runtime** and **Detection models**.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-engine-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-engine.webp" alt="The Engine and Models section of a Node Policy with the engine listen address, routing mode, engine pool and failover settings"></picture><figcaption><p>Engine & Models</p></figcaption></figure>

1. **Engine listen address** is where an engine on this Node accepts inspection requests from gateways on other Nodes.
2. **Static engine endpoint** sends inspection to one fixed engine, for example on a larger Node.
3. **Routing mode** chooses between the engine on the gateway's own Node and an engine pool: **Local first**, **Pool first**, **Local only** or **Pool only**.
4. **Engine pool** picks the runtime pool to use. See [Create a runtime pool](create-a-runtime-pool.md).
5. **Pool selection**, **Health threshold**, **Pool timeout (ms)** and **Pool retries** set how an engine is picked from the pool and how long the gateway waits.
6. **Fail closed when no engine is available** refuses traffic when no engine answers, instead of letting it through uninspected.

**Inspection posture** holds the **Semantic budget (ms, 0 = off)**, the behavioral baseline that flags turns far riskier than a caller's usual traffic, adaptive learning from **Mark as attack**, and **Enforce RAG provenance attribution**.

**Detection models** lists every model kind with its own switch, a **Channel** and an optional pinned version. Leave the channel on **stable** to follow the active release, or pin a version to keep one exact release. See [Detection Models](../detection-models/README.md).

## Ingestor, Resilience and East-west TLS

| Section | What it sets |
| --- | --- |
| **Ingestor** | The **Ingestor listen address**, how retrieved content is routed to an ingestor pool, failover, **Fail closed when no ingestor is available**, and **Strip PII from retrieved content (compliance opt-in)**. |
| **Resilience** | When the gateway stops calling a failing model provider: after **Failure threshold** failures it waits **Cooldown (s)**, then needs **Success threshold** successes before it trusts the provider again. |
| **East-west TLS** | **Enable mutual TLS for engine/ingestor servers**, so gateways, engines and ingestors on different Nodes prove who they are to each other. |

The last Frontier section holds the Security Policy Bundle this Node Policy enforces. See [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md).

## Save and publish

1. Select **Save draft**. A field with a problem is highlighted, and **Save draft** stays greyed out until it is fixed.
2. Select **Publish to nodes**. The button reads **Publishing / observing…** while the Nodes take the new revision, then **Check status**.
3. Use **Publication reports** to see what each Node reported, and **Revision history** to compare revisions.

A Node applies the new revision on its next contact with the Control Plane. See [Publish a Node Policy](/docs/platform/infrastructure/publish-a-node-policy.md) for staged rollouts.

## Who can do what

| Action | Permission |
| --- | --- |
| Open a Node Policy | `nodes:read` |
| Create, change, save or publish it | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Fix the highlighted fields before saving.** | A value is missing or out of range. | Correct the highlighted field. |
| **Save or discard your changes first.** | You changed something that is not saved yet. | Select **Save draft** or **Discard changes**. |
| **A newer revision exists. Discard changes to load it first.** | Someone saved the policy after you opened it. | Select **Discard changes**, then make your change again. |
| **Node policy management permission is required.** | You lack `nodes:manage`. | Ask an administrator for the permission. |

## Next steps

- [Create a runtime pool](create-a-runtime-pool.md)
- [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md)
- [Publish and activate a detection model](../detection-models/publish-a-model.md)
