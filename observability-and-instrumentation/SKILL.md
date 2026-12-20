---
name: observability-and-instrumentation
description: Instrument production behavior so it is visible and diagnosable — structured logs, metrics, tracing, symptom-based alerts with runbooks, and verifying the telemetry itself. Use when adding logging/metrics/alerting, shipping background jobs or integrations, or when an incident could not be explained from available data.
---

# 可觀測性與埋點

Source: addyosmani/agent-skills observability-and-instrumentation (MIT, 125,806 stars, updated 2026-12-20; checked 2026-12-20). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Anything running in production: new endpoints, background jobs, scheduled watches, external integrations, retries/queues. Instrumentation is written alongside the feature, like tests — not after the first incident. Not a substitute for debugging a live failure or profiling measured slowness; it is what makes those fast next time.

## Process
1. **Define "working" first.** Write 2–4 questions an operator will ask (success fraction, failure reasons, dependency latency). Every signal must help answer one; no questions, no instrumentation yet.
2. **Pick the signal per question.** Metrics tell *that* something is wrong, traces tell *where* time went, logs tell *why* this case happened.
3. **Structured logging.** Log events, not prose: stable event name + machine-readable fields. Consistent levels (error = invariant broken, warn = degraded but handled, info = significant event, debug = off in production). Correlation ID generated at the boundary and attached to every log, span, and outbound call. When several entry points (scheduler, replay, manual run) write to one sink, stamp the entry point where the run starts and propagate it with the correlation ID — attribution must not depend on elimination. Never log secrets, tokens, passwords, or full personal data; allowlist fields, never dump whole request bodies.
4. **Metrics.** RED per endpoint and external dependency (rate, errors, duration histogram); USE for resources (utilization, saturation, errors). Cardinality is the failure mode: labels only from small fixed sets (route template, status class, provider) — never user IDs, raw URLs, or error text. Percentiles (p50/p95/p99), never averages alone.
5. **Tracing.** Vendor-neutral standard (OpenTelemetry), auto-instrumentation first, manual spans only around meaningful units with filterable attributes. Propagate context across every async/queue boundary or the trace dies at the gap. Sample low by default; keep errors where supported.
6. **Alerting on symptoms, not causes.** Page on what users feel (error rate, p99 latency, queue age), dashboard the causes (CPU, restarts). Every alert must be actionable, link a runbook, and have a threshold + duration justified by SLO or history. Two severities only: page now, ticket this week.
7. **Runbooks.** Minimum three lines: what it means, first check to run, escalation path. Expand only when the first check can't decide. Update the runbook as part of closing every incident that used it.
8. **Verify the telemetry itself.** Force an error and find it by correlation ID with structured fields; send test traffic and confirm series/labels; follow one request end-to-end; test-fire each alert once and confirm delivery plus runbook link. An induced failure should be locatable from telemetry alone.

## Red Flags
Retries/queues/external calls with zero new telemetry; string-interpolated log lines; orphan logs without correlation ID; one sink fed by multiple entry points with no entry-point field; high-cardinality labels; average-only latency; daily alerts acknowledged without action; cause-based paging while user-facing errors go unmonitored; secrets or full bodies in logs; "works on my machine" as health evidence.

## Verification
Operator questions written and each signal mapped to one; structured logs with stable names + correlation ID; entry-point field where sinks are shared; no secrets/personal data in sampled output; RED metrics with bounded labels; histogram percentiles queryable; end-to-end trace unbroken; alerts symptom-based with runbooks and test-fired once.
