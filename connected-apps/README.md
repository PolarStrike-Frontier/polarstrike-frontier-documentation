---
description: "See the applications Frontier protects, open one to read its decisions and the Security Policies aimed at it, and turn an app on or off."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Connected Apps

A connected app is an application whose AI traffic Frontier protects, such as a support assistant or a coding helper. Naming it lets you aim a Security Policy at that application alone and find its decisions later.

| You want to | Read |
| --- | --- |
| Find an app | [Find an app](#find-an-app) |
| Read an app's decisions and the policies aimed at it | [Open an app](#open-an-app) |
| Add an app, change it, or aim a policy at it | [Register a connected app](register-an-app.md) |
| Stop or remove an app | [Turn an app off or delete it](#turn-an-app-off-or-delete-it) |

Open **AI Firewall**, then **Connected Apps**.

## Find an app

<figure><picture><source srcset="../.gitbook/assets/frontier-apps-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-apps-list.webp" alt="The Connected Apps page with the search box, the Register app button and the table of apps with their name, slug and status"></picture><figcaption><p>Connected Apps</p></figcaption></figure>

1. **Search apps** finds an app by its name or slug.
2. **Register app** adds an application. See [Register a connected app](register-an-app.md).
3. **Name** is how people know the app. Select a row to open it.
4. **Slug** is the short, unique name of the app in this realm.
5. **Status** is **active** while Frontier attributes traffic to the app, **inactive** when it is turned off.

## Open an app

<figure><picture><source srcset="../.gitbook/assets/frontier-app-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-app-sheet.webp" alt="A connected app open in a sheet with its identity, the link to its enforcement decisions in Discover, the Security Policies that target it and its change history"></picture><figcaption><p>A connected app</p></figcaption></figure>

1. **Edit** changes the name, slug or status. The more actions menu next to it holds **Deactivate** or **Activate**, and **Delete**.
2. **Identity** shows the **Name**, **Slug** and **Status**.
3. **Open decisions in Discover** opens every gateway and engine decision for this app in Atlas Discover.
4. **Targeting policies** lists the Security Policies aimed at this app alone. Policies for the whole realm or for Node groups still apply to it.
5. **Target a policy** aims another Security Policy at this app. See [Aim a policy at the app](register-an-app.md#aim-a-policy-at-the-app).
6. **App change history** shows who changed the app and when.

## Turn an app off or delete it

Open the app, then its more actions menu:

- **Deactivate** sets the app to **inactive**. It stays in the list and keeps its policies, and you can **Activate** it again.
- **Delete** removes the app after you confirm. The confirmation warns that policy rules that refer to the app may stop matching. Select **Delete app** to confirm. Its past decisions stay in Atlas.

## Who can do what

| Action | Permission |
| --- | --- |
| See Connected Apps | `apps:read` |
| Register an app, aim a policy at it | `apps:create` |
| Edit, activate or deactivate an app | `apps:update` |
| Delete an app, stop aiming a policy at it | `apps:delete` |
| Open decisions in Discover | `discover:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No connected apps** | Nothing is registered yet. | Select **Register app**. |
| **Registering an app needs the Apps Create permission. Ask an administrator for it.** | You lack `apps:create`. | Ask an administrator for the permission. |
| **No Security Policy targets this app specifically** | No policy is aimed at this app alone. Realm-wide policies still apply. | Select **Target a policy** if the app needs its own. |

## Next steps

- [Register a connected app](register-an-app.md)
- [Security Policies](../security-policies/README.md)
- [Working with other products](../working-with-other-products.md)
