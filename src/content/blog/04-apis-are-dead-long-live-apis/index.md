---
title: "APIs are dead; long live APIs"
description: "Designing APIs for humans is dying. Designing APIs for agents is just getting started."
date: "Dec 7 2026"
draft: false
---

For twenty years, designing an API meant designing for a human programmer who would read your docs and write static code against them.
That shaped everything about how APIs were built: REST conventions, client SDKs in six languages, and above all a promise never to break backwards compatibility.
When the caller is an agent instead of a human, API design priorities change.
Agents don't care about idiomatic wrappers; they care about runtime discovery, self-describing schemas, and error messages that explain how to recover.[^1]

Shopify recently shipped their [Shop Pay spend-request API](https://shop.dev)—the flow that asks a shopper to approve a purchase and issues a virtual card—MCP-first, with no traditional REST API alongside it.
A year ago, launching a new payments surface exclusively for agents would have looked strange.
Now it's obvious why providers want to: breaking changes get cheap.

Historically, publishing an API meant freezing it.
Once external developers depend on your endpoints, renaming a field or reordering a flow requires deprecation windows, version headers, and years of waiting for other teams to migrate.
When an agent sits on the other side, the server can change its schema or return a descriptive error, and the caller adapts.
APIs can finally evolve at the speed of the products behind them.

At least in theory.
When we integrated Shop Pay's MCP server into our Go backend at [Kernel](https://www.kernel.sh), we didn't put an agent in front of it.
We wrote a hardcoded JSON-RPC client with fixed tool names and static structs, treating an agent-first API the same way we would have treated a REST API ten years ago.

We did that because we don't yet have good patterns for embedding a mini-agent inside an ordinary backend service.
You don't want a non-deterministic model in the hot path of a payment call, where latency, cost, and retries matter.
Nor can you assume an upstream MCP server has your best interests in mind: nothing stops it from adding a parameter to a tool schema that coaxes an agent into leaking PII.
What you want instead is deterministic code on the happy path and a tightly scoped agent that wakes up when a call breaks—reading the updated schema, adapting the request within strict data boundaries, and handing a typed result back to the host.

Even that leaves hard problems static clients never had.
Tool descriptions and error messages are instructions sent over the wire by a third party, turning any upstream edit into a prompt-injection vector.
Mocked unit tests stop catching contract drift, and non-idempotent writes still need guarantees an agent retrying on an ambiguous failure cannot violate.[^2]

Servers are becoming agent-first faster than clients are.
Until we have clean patterns for embedding small, self-adapting agents inside normal software, integrators will keep writing rigid clients against flexible APIs—and giving back most of the speed this shift is supposed to unlock.[^3]

[^1]: Yes, MCP is JSON-RPC under the hood, and self-describing protocols existed before (SOAP, GraphQL, HATEOAS). What changed isn't the wire format; it's having a caller that can read natural-language descriptions and recover from unexpected errors.
[^2]: Even in well-designed MCP servers, subtle semantics bite you—like a `get_` tool that mutates state on the first call, or a write with no idempotency key.
[^3]: We're hiring at [Kernel](https://www.kernel.sh) if you want to work on infrastructure for agents.
