---
title: "A job queue without Redis: pg-jobq"
description: "pg-jobq is a small background-job queue for Node that runs on the Postgres you already have: SKIP LOCKED claiming, leases with heartbeats, retries with backoff, and fenced completion."
date: 2026-12-21
tags: ["PostgreSQL", "Node.js", "TypeScript", "queues"]
---

Most apps reach for Redis the moment they need background jobs. If you already run Postgres, you can skip a whole service. `pg-jobq` is a small queue for Node built on that idea: 434 lines of TypeScript, one runtime dependency (`pg`).

## Claiming without collisions

Workers claim jobs with `FOR UPDATE SKIP LOCKED`. A worker skips rows another worker is already claiming instead of waiting on them, so many workers can pull from one queue without running the same job twice and without blocking each other.

## Crashes are expected

A claimed job has a lease, and a heartbeat extends it while the handler runs. If a worker dies, the lease expires and any other worker reclaims the job. Completion is fenced on the attempt number: a slow worker whose lease expired cannot overwrite the result of the worker that took over.

## Retries and shutdown

Failures retry with exponential backoff and jitter, then land in a `dead` state you can inspect and revive. `worker.stop()` drains in-flight jobs and aborts their `AbortSignal` after a grace period.

## What it does not promise

Delivery is at-least-once, so handlers should be idempotent. It polls instead of using `LISTEN/NOTIFY`, so idle latency is up to the poll interval (1 s by default). It suits up to a few thousand jobs per second on one Postgres; past that, use a dedicated broker. It is also the queue under [cron-hooks](/log/cron-hooks-scheduled-webhooks/).

_Code: [pg-jobq](https://github.com/YoussefAyach01/pg-jobq). Built with AI coding agents; I specified the behaviour and reviewed the code._
