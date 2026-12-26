---
description: "Tell a gateway which provider serves which model, share traffic between several, and let another one step in when a provider fails."
tags: [Frontier, Gateway, Routes, Models]
publishedAt: "2026-12-12"
updatedAt: "2026-12-24"
---

# Route models to their providers

A gateway passes a request on to a model provider. Its routes say which one: by the model that is asked for, by the address the app uses, or both. Routes belong to a Node Policy, so every gateway on that policy has the same ones.

| You want to | Read |
| --- | --- |
| Add a provider | [Add a route](#add-a-route) |
| Understand which route a request takes | [How a route is chosen](#how-a-route-is-chosen) |
| Share traffic, or have a spare | [Share traffic and step in](#share-traffic-and-step-in) |
| Keep some models away from some apps | [Limit models in a Security Policy](../security-policies/build-a-policy.md#limit-models-and-tools) |

Open **Infrastructure**, then **Runtime Configuration**, then **Node Policies**, and select the policy of your gateways.

## Add a route

Select **Gateway**. **Routes** is the first part. **Add route**, below the last one, adds a route. The switch on a route turns it off without losing it.

<figure><picture><source srcset="../.gitbook/assets/frontier-nodepolicy-routes-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/frontier-nodepolicy-routes.webp" alt="The Routes part of a Node Policy with a route that names the models of a provider, its priority, its share of traffic and the probe"></picture><figcaption><p>Routes of a gateway</p></figcaption></figure>

1. **Upstream URL** is the address of the provider, for example `https://api.openai.com`. The gateway adds the path of the request to it, so leave out `/v1` when the app already sends it. A provider inside your network works too. For a model on the Node itself enter `127.0.0.1`. The metadata address of a cloud, such as `169.254.169.254`, is always refused.
2. **Models** names the models this provider serves. Use `*` for any text, such as `gpt-*`. Leave it empty for every model.
3. **HTTP Host** and **Path prefix** limit the route to requests that use this name or start with this path. Leave them empty for all.
4. **Priority** decides which route is tried first. Lower numbers come first.
5. **Share of traffic** divides requests between routes of the same priority. With 3 and 1, the first gets about three of four requests.
6. **Probe path**, **Probe interval (s)** and **Probe timeout (ms)** say how, how often and how long the gateway asks whether the provider answers.

Select **Save draft**, then **Publish to nodes**. The gateways use the new routes at once.

## How a route is chosen

1. Only routes that are on and fit the host, the path and the model of the request count.
2. The lowest **Priority** goes first. Between equal ones, a route with a longer path prefix, and one that names its models, goes before a general one.
3. Routes that are equal in all of this share the traffic. A provider that is slow or has many requests open gets less of it.
4. A provider that does not answer its probe, or asks for a pause, goes last.

A rule of a Security Policy can also name a route with **Use another route**, by the host it leads to. Then only that one is used.

## Share traffic and step in

When a provider cannot be reached or says it is busy, the gateway tries the next route for the same request. It does this only while nothing was answered yet, so a model never answers one request twice. Routes step in for each other when they have the same **HTTP Host** and **Path prefix**.

| You want | Set |
| --- | --- |
| A spare provider | Two routes with the same models. Give the spare a higher **Priority** number. |
| Two providers side by side | Two routes with the same **Priority**, and a **Share of traffic** for each. |
| Each model at its own provider | One route for each provider, with its **Models**. |

How long a failing provider is left alone is set under **Resilience**. See [Set up a gateway and its engine](configure-gateway-and-engine.md#resilience).

## Who can do what

| Action | Permission |
| --- | --- |
| See the routes | `nodes:read` |
| Change and publish them | `nodes:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No routes** on a gateway | The Node Policy has none, so the gateway refuses AI traffic. | Add a route and publish. |
| The app reads **No route of this gateway matches the request.** | No route that is on names this model, host or path. | Add the model to a route, or add a route without **Models**. |
| The app reads **The model could not be reached.** | No provider that fits answers. | Open the gateway to see the last error of each route. |
| **Last checked** stays empty | The route is off, or the gateway does not reach the Control Plane. | Turn the route on, or look at the state of the Node. |
| A route is unhealthy although requests are answered | The provider asks for a key on the probe path, or has no such page. | Set a **Probe path** that the provider answers without a key. |
| A route is unhealthy on one Node only | That Node cannot reach the provider. | Check the network of the Node. Open the gateway to see the last error. |

## Next steps

- [Set up a gateway and its engine](configure-gateway-and-engine.md)
- [Send an app's traffic through a gateway](../connected-apps/send-traffic.md)
