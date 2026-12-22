---
title: "Scheduled webhooks across several instances: cron-hooks"
description: "cron-hooks calls a customer's URL on a cron schedule with HMAC-signed requests, retries and a delivery log, built on pg-jobq. The scheduler is safe across several instances."
date: 2026-12-21
tags: ["Node.js", "PostgreSQL", "Hono", "security"]
---

Cron on one server is easy. Run two instances and every job can fire twice, or not at all if one crashes mid-run. `cron-hooks` is scheduled webhooks as a service: register a URL and a cron expression, and it calls you on time.

## One transaction per tick

Every 5 seconds the scheduler locks the due hooks with `FOR UPDATE SKIP LOCKED`, enqueues a `deliver` job for each, and advances `next_run_at`, all in one transaction. Several instances can run side by side, and a crash cannot queue a run twice or drop it. After downtime, a missed run fires once.

## Delivery

Delivery runs on [pg-jobq](/log/pg-jobq-skip-locked-queue/): 3 attempts with backoff (30 s, then 60 s), and one `deliveries` row per attempt with status, error, duration and a response snippet. Delivery is at-least-once: if a worker dies after sending but before recording success, the request goes out again, so receivers should be idempotent. Requests carry `X-CronHooks-Signature: sha256=HMAC_SHA256(secret, "<timestamp>.<body>")`, so a receiver can verify them and reject timestamps older than 5 minutes.

## The part I cared most about: SSRF

A service that calls user-supplied URLs is an SSRF risk. Only http/https on a few ports; no private, loopback, link-local, metadata or reserved ranges (IPv4 and IPv6); hostnames are resolved by our own lookup and the socket dials the validated address, so there is no second resolution to rebind. Redirects are never followed. The URL is checked at creation and again at delivery.

## Honest limits

API only, no UI, signup or billing. No auto-pause for endpoints that fail for days. Hook secrets are stored in plaintext because they are needed to sign. The rate limiter is in-memory, per instance.

_Code: [cron-hooks](https://github.com/YoussefAyach01/cron-hooks). Built with AI coding agents; I specified the behaviour and reviewed the code._
