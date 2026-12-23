# Sluice

Sluice is an LLM gateway: a single layer that sits between applications and
the AI model providers they use (OpenAI, Anthropic, Google, open-source
models, and so on). Apps send their requests to Sluice, and Sluice decides
where each request goes and keeps track of what happened.

## The problem
Teams building with LLMs quickly run into the same issues:
- Provider outages and rate limits break their apps.
- Costs grow with no clear view of who or what is spending the money.
- Switching or mixing models means rewriting application code.
- Repeated or similar requests are paid for again and again.
- Nobody can easily see which requests were slow, failed, or expensive.

## The idea
Put one gateway in front of every model call so these concerns are handled in
one place instead of in every app. Applications talk to Sluice using the
familiar OpenAI-style API, and Sluice talks to the providers.

## What Sluice is meant to do over time
- Route requests across multiple providers and models.
- Fail over to another provider when one is down or too slow.
- Cache repeated requests to save cost and latency.
- Enforce budgets and rate limits per key, team, or project.
- Track tokens, latency, and cost for every request.
- Give clear visibility into usage and spend.

## Who it is for
Developers and small teams who use more than one model or want control over
cost and reliability, without being locked into a single provider.

## Why I am building it
This is a learning and portfolio project. My main goal is to master backend
engineering and SDE fundamentals: HTTP and streaming, concurrency, databases,
caching, retries, rate limiting, API design, and failure handling. The AI
gateway is the problem I use to practice them, so the backend work comes
first and the AI features are layered on later.

It is the first of three connected projects:
1. Sluice, the gateway that controls and observes model calls.
2. A cloud-native AI coding harness that runs many agents in sandboxes.
3. An agent tracing and eval platform that records and replays agent runs.

Together they form a stack: the harness runs agents, Sluice sits in front of
their model calls, and the tracing platform observes both.