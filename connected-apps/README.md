---
description: "Give each application that uses AI a name of its own, see which Security Policies decide for it and how a gateway recognizes it."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Connected Apps

A connected app is one of your applications that talks to a model, such as a support assistant or a coding helper. A gateway protects all traffic, connected or not. Connect an app to give it Security Policies of its own and to see its conversations apart.

| You want to | Read |
| --- | --- |
| Find an app | [Find an app](#find-an-app) |
| See what decides for an app | [Open an app](#open-an-app) |
| Add an app or change it | [Connect an app](register-an-app.md) |
| Send the requests of an app through a gateway | [Send an app's traffic through a gateway](send-traffic.md) |

Open **AI Firewall**, then **Connected Apps**.

## Find an app

<figure><picture><source srcset="../.gitbook/assets/frontier-apps-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-apps-list.webp" alt="The Connected Apps page with the search box, the Connect an app button and the apps with their short name, their owner, the policies that decide for them, their decisions and how they are recognized"></picture><figcaption><p>Connected Apps</p></figcaption></figure>

1. **Connect an app** adds one. See [Connect an app](register-an-app.md).
2. **Name** also shows the short name, which is what policies, keys and the app itself use.
3. **Decided by** names the Security Policies that can decide for the app, in order.
4. **Recognized by** says how a gateway knows that a request comes from the app: by a key of its own, or by what the caller says.
5. **State** says **Connected**, or **Only seen in traffic** for a name that a caller gave and nobody connected.
6. Select an app to open it.

**Last 24 h** counts what the gateways decided for the app, and how much of it did not go through.

## Open an app

<figure><picture><source srcset="../.gitbook/assets/frontier-app-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-app-sheet.webp" alt="A connected app open in a sheet with the Security Policies that decide for it in order, how a gateway knows it, and its history"></picture><figcaption><p>A connected app</p></figcaption></figure>

1. **Security Policies** lists the policies that decide for the app, in order. The first one that fits a request decides it. Select one to open it.
2. **How a gateway knows the app** lists the Node Policies that hold a key for it. Without a key, a warning says that any caller can say it is this app.
3. **History** shows who changed the app and when. Above it, the sheet counts what was decided for the app in the last 24 hours, and lists the last decisions with their reason.
4. **Edit** changes its names, its owner and what it is for. The menu beside it opens its conversations under **Inspection** or its decisions in Atlas Discover, and deletes it.

Deleting an app does not stop its traffic. Policies that name it no longer apply to anything, and the next policy in the list decides.

## Who can do what

| Action | Permission |
| --- | --- |
| See Connected Apps | `apps:read` |
| Connect an app | `apps:create` |
| Change an app | `apps:update` |
| Delete an app | `apps:delete` |
| Open its decisions in Discover | `discover:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No connected apps** | Nothing is connected yet. The gateways protect all traffic already. | Select **Connect an app**. |
| **Any caller can say it is this app** | No gateway key stands for the app. | Give it a key. See [Say which app is calling](send-traffic.md#say-which-app-is-calling). |
| Its conversations stay under **No app** | The requests do not say which app they come from. | Send its key, or its short name in `x-polarstrike-app`. |

## Next steps

- [Connect an app](register-an-app.md)
- [Send an app's traffic through a gateway](send-traffic.md)
- [Security Policies](../security-policies/README.md)
