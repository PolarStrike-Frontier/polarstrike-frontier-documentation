---
description: "See how often a Security Policy allowed, changed or stopped something, which rules and checks were behind it, and for which apps and models."
tags: [Frontier, Security Policies]
publishedAt: "2026-12-12"
updatedAt: "2026-12-12"
---

# Read what a policy decided

**Activity** shows what a policy did with real traffic. Read it before you make a policy stricter, after you published a change, and to decide when a policy that only observes can enforce.

| You want to | Read |
| --- | --- |
| See how often it stepped in, and why | [Read the activity](#read-the-activity) |
| See the numbers while you build | [See them in the builder](#see-them-in-the-builder) |
| Follow one decision | [Open a decision](#open-a-decision) |

## Read the activity

Open the policy, then **Activity**, and choose the last hour, 24 hours, 7 days or 30 days. The page follows the gateways by itself.

<figure><picture><source srcset="../.gitbook/assets/frontier-policy-activity-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-policy-activity.webp" alt="The Activity view of a Security Policy with its decisions over time, what was decided, why it stepped in, what was found, and the apps and models"></picture><figcaption><p>The activity of a policy</p></figcaption></figure>

1. **Decisions over time (count)** counts the decisions on questions and on answers, by what was done.
2. **What was decided** adds them up.
3. **Why it stepped in** ranks the rules, checks and kinds of data behind its decisions.
4. **What was found** also counts what the policy let through. A kind of data that is found often and never handled is worth a look.
5. **Apps** and **Models** say where the decisions come from, and how many of them did not go through.

A policy that only observes counts what it would have done. So you can compare before you switch it to **Enforce**.

## See them in the builder

The builder shows the last 24 hours beside the part they belong to. The column **24 hours** says how often each rule had a say, and how often each check and each kind of data was found. A rule that stays at 0 for weeks is either not needed or stands below one that always applies.

## Open a decision

**Last decisions** lists the latest ones that did something: when, on what, the decision, what it was because of, the app, the model and the risk. Select one to open its conversation, when the conversation is kept. **All records in Discover** opens every decision of the policy in Atlas Discover.

## Who can do what

| Action | Permission |
| --- | --- |
| Read the activity | `policies:read` |
| Open the decisions in Discover | `discover:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing decided yet** | The policy was never published, or no request fits it. | Publish it, then [see which policy decides](README.md#see-which-policy-decides). |
| **Not available** in place of a number | The Indexer does not answer. Gateways go on deciding. | Check the Indexers under the platform's **Infrastructure**. |

## Next steps

- [Build a policy](build-a-policy.md)
- [Inspection](../inspection/README.md)
- [Overview](../overview/README.md)
