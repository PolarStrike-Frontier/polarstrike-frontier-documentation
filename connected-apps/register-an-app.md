---
description: "Register a protected AI application, send its identity through the gateway, and target an app-scoped Security Policy at it."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Register a connected app

Register each application that sends traffic through a gateway Node, so its decisions are attributed to it and you can apply policies to it alone.

## Before you begin

- `apps:create` and `apps:read`: [Permissions](../reference/permissions.md).
- To target a policy, at least one Security Policy: [Author a Security Policy](../security-policies/author-a-policy.md).
- A gateway Node the application can reach on port `11435`: [Runtime Configuration](../runtime-configuration/README.md).

## Register the app

1. In the Frontier navigation, select **AI Firewall** > **Connected Apps**, then **Register app**.
2. Enter a **Name**, for example `Payments API`.
3. Enter a **Slug**, for example `payments-api`. Use lowercase letters, numbers and dashes; the slug is unique within the realm.
4. Choose a **Status**: **Active** or **Inactive**.
5. Select **Register app**.
6. Open the app and copy its **App ID**.

## Send the app identity

Configure the application to send the **App ID** in the `x-polarstrike-app` header on every request to the gateway. The gateway stamps it as `app_id` on each decision.

{% code title="Header the application sends" %}
```http
POST /api/chat HTTP/1.1
Host: 127.0.0.1:11435
Content-Type: application/json
x-polarstrike-app: <App ID>
```
{% endcode %}

## Target a policy at the app

1. In the app detail, under **Targeting policies**, select **Target a policy**.
2. Choose the Security Policy. The Console shows **Policy now targets this app**.
3. To undo, select **Remove targeting** and confirm.

Global policies still apply to the app's traffic; targeting adds an app-scoped assignment.

{% hint style="success" %}
**Recent enforcement decisions** lists decisions for the app. **Open decisions in Discover** opens Atlas Discover with this StrikeQL query:
{% endhint %}

{% code title="Decisions for one app" %}
```strikeql
(data_stream:"polarstrike.gateway.decisions" OR data_stream:"polarstrike.gateway.output" OR data_stream:"polarstrike.engine.decisions" OR data_stream:"polarstrike.policy.decisions") AND app_id:"<App ID>"
```
{% endcode %}

## Troubleshooting

| Code or message | HTTP | Meaning | What to do |
| --- | --- | --- | --- |
| `APP_SLUG_TAKEN` | 409 | The slug is already used in this realm. | Choose another slug. |
| **Name is required.** | n/a | **Name** is empty. | Enter a name. |
| `POLICY_NOT_FOUND` | 409 | The selected policy could not be targeted. | Refresh and choose an existing policy. |
| **No Security Policy exists yet: create one in Security Policies** | n/a | There is no policy to target. | Select **Open Security Policies**. |

## Next steps

- [Author a Security Policy](../security-policies/author-a-policy.md)
- [Inspect a live conversation](../inspection/inspect-a-conversation.md)
- [Working with other products](../working-with-other-products.md)
