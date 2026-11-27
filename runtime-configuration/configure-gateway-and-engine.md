---
description: "Create a Node Policy that runs the Frontier gateway and engine roles, tune enforcement, and publish it to its Nodes."
tags: [Frontier, Node Policy, Gateway]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure the gateway and engine roles

A Node runs the roles its Node Policy names. This task creates a Node Policy with the `gateway` and `engine` roles, sets the settings that matter most for a first deployment, and publishes it.

## Before you begin

- `nodes:manage`: [Permissions](../reference/permissions.md).
- An enrolled Node: [Enroll a Node](/docs/platform).
- A license that includes Frontier: [Licensing](/docs/platform).

## Create the Node Policy

1. In the Frontier navigation, select **Infrastructure** > **Runtime Configuration**.
2. On **Runtime Policies**, select **Create node policy**.
3. Under **Information**, enter the name and environment and select the roles `gateway` and `engine`. Add `ingestor` if the Node also screens retrieval content.
4. Select **Create policy**.

## Tune the gateway

Open the policy and edit **Gateway (inline data plane)**:

| Setting | Use |
| --- | --- |
| **Inspection enabled (master switch)** | Keep on. Off forwards traffic without inspection. |
| **Shadow mode** | Record decisions without enforcing blocks, redactions, quarantines or throttles. Use it to measure a new policy set before enforcing. |
| **Approval park window (s)** | How long a `challenge` request waits for a decision in [Approvals](../approvals/README.md). `0` refuses immediately. |
| **Model allow-list** | Models the gateway accepts, for example `llama3.1`. |
| **Gateway caller authentication** | **Global bearer keys** the gateway requires. Empty means a public gateway. |
| **Per-subject token rate (tokens/s, 0 = off)** | Token budget per end user, keyed on the `x-polarstrike-subject` header. |
| **Enforce IoC matches** | Block requests that match pushed threat indicators instead of only observing them. |

{% hint style="danger" %}
An empty **Global bearer keys** list makes the gateway accept requests from any caller that can reach port `11435`. Set keys or restrict network access to the Node.
{% endhint %}

## Tune the engine

Edit **Engine (inspection)**:

| Setting | Options |
| --- | --- |
| **Compute mode** | **Always CPU**, **GPU if available**, **GPU required** |
| **Model-unavailable posture** | **Fail open**, **Degrade loud**, **Fail closed** |
| **Detection models (distribution)** | Per kind, the **Channel** (`stable`, `beta`, `canary`) or a **Pinned version (optional)** |

Under **Behavioral circuit (session)**, set the **Cumulative risk threshold** that trips a conversation into [Quarantines](../inspection/decide-a-quarantine.md).

## Publish to Nodes

1. Select **Save draft**.
2. Select **Publish to** followed by the target, and confirm. The view shows **Publishing / observing…** while Nodes take the new revision.
3. To assign a Security Policy Bundle, use the Frontier section: [Create a bundle and assign it to a Node Policy](../policy-bundles/assign-a-bundle.md).

{% hint style="success" %}
The Node reports the new Node-Policy revision on heartbeat, and the [Overview](../overview/README.md) **Node health** section shows the `gateway` and `engine` roles as available.
{% endhint %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `FORBIDDEN` | 403 | You lack `nodes:manage`. | See [Permissions](../reference/permissions.md). |
| `CONFLICT` | 409 | The policy changed since you loaded it. | Reload the policy and apply your edits again. |
| **This role has no settings in the Node policy.** | n/a | The selected role has no editable section. | No action needed. |

## Next steps

- [Create a runtime pool](create-a-runtime-pool.md)
- [Publish and activate a detection model](../detection-models/publish-a-model.md)
- [Quickstart](../quickstart.md)
