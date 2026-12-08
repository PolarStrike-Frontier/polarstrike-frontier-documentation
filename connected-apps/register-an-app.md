---
description: "Register an application Frontier protects, change its name, slug or status, and aim a Security Policy at it alone."
tags: [Frontier, Connected Apps]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Register a connected app

Register each application that sends AI traffic through Frontier. A registered app can have Security Policies of its own, and its decisions can be found in one place.

| You want to | Read |
| --- | --- |
| Add an application | [Register the app](#register-the-app) |
| Change its name, slug or status | [Edit the app](#edit-the-app) |
| Give the app a Security Policy of its own | [Aim a policy at the app](#aim-a-policy-at-the-app) |

## Register the app

Open **AI Firewall**, then **Connected Apps**, and select **Register app**.

<figure><picture><source srcset="../.gitbook/assets/frontier-app-register-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-app-register.webp" alt="The Register app sheet with the Name, Slug and Status fields and the Register app button"></picture><figcaption><p>Register app</p></figcaption></figure>

1. **Name** is how people will know the app, for example **Support Assistant**.
2. **Slug** is a short name made of lowercase letters, numbers and dashes, for example **support-assistant**. No other app in the realm may use it.
3. **Status** is **Active** for an app whose traffic Frontier should attribute now, or **Inactive** to register it ahead of time.
4. **Register app** adds the app. **Cancel** closes the sheet without saving.

The app appears in the list at once.

## Edit the app

Select the app, then **Edit**. The **Edit app** sheet has the same fields. Select **Save changes** to keep them.

Changing the slug can break Security Policy rules written against the old one. Check the policies under **Targeting policies** first.

## Aim a policy at the app

Policies for the whole realm apply to every app. To add one that applies to this app only:

<figure><picture><source srcset="../.gitbook/assets/frontier-app-target-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-app-target.webp" alt="The Target a policy menu open on a connected app, listing the Security Policies that can be aimed at it"></picture><figcaption><p>Target a policy</p></figcaption></figure>

1. Open the app and select **Target a policy**.
2. Pick the Security Policy from the list. It moves to **Targeting policies**, with its status.

The list shows only policies that do not target the app yet. When every policy already does, it says **Every policy already targets this app**.

To stop aiming a policy at the app, select the delete button on its row, then **Remove targeting**. The policy itself does not change.

## Who can do what

| Action | Permission |
| --- | --- |
| Register an app | `apps:create` |
| Edit an app, change its status | `apps:update` |
| Aim a policy at an app | `apps:create` |
| Stop aiming a policy at an app | `apps:delete` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The slug is refused as already in use | Another app in this realm has that slug. | Choose another **Slug**. |
| The slug is refused as invalid | It has capitals, spaces or other characters. | Use lowercase letters, numbers and single dashes only. |
| **No Security Policy exists yet: create one in Security Policies** | The realm has no Security Policy to aim. | Create one first. See [Author a Security Policy](../security-policies/author-a-policy.md). |

## Next steps

- [Connected Apps](README.md)
- [Author a Security Policy](../security-policies/author-a-policy.md)
- [Quickstart](../quickstart.md)
