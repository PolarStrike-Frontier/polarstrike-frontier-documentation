---
description: "Point an application at a Frontier gateway, say which app and which person is calling, and keep conversations apart with the x-polarstrike-conversation-id header."
tags: [Frontier, Connected Apps, Gateway]
publishedAt: "2026-12-12"
updatedAt: "2026-12-25"
---

# Send an app's traffic through a gateway

An application uses a gateway in the place of its model provider. The gateway speaks the API of the provider, so in most apps you only change the address. A few headers then tell the gateway who is calling, and which requests belong to one conversation.

| You want to | Read |
| --- | --- |
| Point the app at the gateway | [Change the address](#change-the-address) |
| Use the gateway's key and the provider's key | [Send the keys](#send-the-keys) |
| Apply the policies of one app | [Say which app is calling](#say-which-app-is-calling) |
| Follow and contain each conversation on its own | [Keep conversations apart](#keep-conversations-apart) |
| Know what the gateway answers | [Read the answers](#read-the-answers) |

## Change the address

In the app, set the base address of the model provider to the address of your gateway, for example `http://gateway.example.com:11435`. Keep the rest of the path as it is. The port is 11435, unless the page of the Node shows another one under **Network**, **Listening addresses**. The gateway needs a [route](../runtime-configuration/route-to-models.md) to the provider.

{% code title="A request through a gateway" %}
```bash
curl http://gateway.example.com:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PROVIDER_KEY" \
  -H "x-polarstrike-key: $GATEWAY_KEY" \
  -H "x-polarstrike-conversation-id: 5b1f0c7e-order-1182" \
  -H "x-polarstrike-subject: jane@example.com" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Where is my order?"}]}'
```
{% endcode %}

Headers that start with `x-polarstrike-` are for the gateway. They are never passed on to the provider.

## Send the keys

When the Node Policy of the gateway holds [caller keys](../runtime-configuration/configure-gateway-and-engine.md#caller-keys), every request needs one. The gateway looks for it in these headers, in this order:

| Header | Use it when |
| --- | --- |
| `x-polarstrike-key` | The app also sends the key of the provider. The provider's key goes through as it is. |
| `Authorization: Bearer` | The app sends one key, and the provider needs none. |
| `x-api-key`, `api-key`, `x-goog-api-key` | The library of the app only knows one of these. |

The header that held the gateway's key is not passed on.

## Say which app is calling

| Way | How it works |
| --- | --- |
| **A key for the app** | Add a key in the Node Policy and choose the app under **Stands for**. The caller cannot change it. Use this where you can. |
| `x-polarstrike-app` | The app sends its short name. Anyone who reaches the gateway can send it too, so use it inside a network you trust. |

Two more headers say who is behind the request. Policies can use both as conditions.

| Header | Holds |
| --- | --- |
| `x-polarstrike-subject` | The person or service the app acts for. Limits on requests and tokens count for each one. Without it they count for the app, and without an app for the network address. |
| `x-polarstrike-trust` | `untrusted` for a caller that needs more care. `trusted` is only believed from a trusted proxy. |

When **Trusted proxies** are set in the Node Policy, only those may say which app, person and network address a request comes from. The gateway ignores these headers from everybody else. A key still settles the app.

## Keep conversations apart

Risk adds up over a conversation, and **Contain** stops one conversation. For both, the gateway must know which requests belong together. Send a value of your own with every request of a conversation:

```text
x-polarstrike-conversation-id: 5b1f0c7e-order-1182
```

Use a new value for each new conversation, and never the same one for two people. A random id, or the id of the chat in your database, works well. Do not put personal data in it, because it is shown under **Inspection** and stored with the decisions. A value of more than 512 bytes keeps its requests together as well, but **Inspection** then shows a short code in its place.

Without the header, the gateway looks in these places, in this order:

1. The `mcp-session-id` header, which MCP clients send by themselves.
2. The body of the request: `metadata.conversation_id`, `conversation_id`, `conversation`, `thread_id` or `session_id`.
3. Nothing is said. The gateway then takes the app, the caller and the opening message together. Two people who open with the same words through an app that names neither look like one conversation, so a contained one can stop both.

## Read the answers

An answer that passes is the answer of the provider, also when it is streamed. When a policy stops a request, the gateway answers in the format of the API, so the app can show it.

| What the policy did | What the app gets |
| --- | --- |
| **Block** | Status 403 and an error with the code `blocked_by_policy`. |
| **Quarantine**, or **Ask a person** without a yes in time | Status 451 and an error with the code `blocked_by_policy`. |
| **Send reply**, **Send decoy** | Status 200 and an answer written by the policy. |

A policy can change the text and the status, and can send a refusal as a normal answer. See [Write the replies](../security-policies/build-a-policy.md#write-the-replies).

Where a policy hides a value in an answer, the gateway empties the `logprobs` as well, because the value could be read from the single tokens.

Every answer carries two headers. `x-polarstrike-action` says what was decided, such as `allow` or `block`. `x-polarstrike-request-id` names the request, so support can find its decision in Atlas.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Status 401 from the gateway | The gateway key is missing or wrong. | Send it in `x-polarstrike-key`. |
| Status 401 from the provider | The app sent the gateway key where the provider expects its own. | Send the gateway key in `x-polarstrike-key` and the provider's key as before. |
| Status 403 with another reason than a policy | The key does not reach this path. | Check **Paths it reaches** for the key. |
| Status 400 because of the path | The path holds a part of one or two dots, or a backslash. A key and a policy could then not know which path is meant. | Send the path that is meant. |
| Many conversations where you expect one | The conversation id changes with every request. | Send the same value for the whole conversation. |
| One conversation where you expect many | No id is sent, and the app sends the same opening message for everyone. | Send `x-polarstrike-conversation-id`. |

## Next steps

- [Route models to their providers](../runtime-configuration/route-to-models.md)
- [Inspection](../inspection/README.md)
- [Security Policies](../security-policies/README.md)
