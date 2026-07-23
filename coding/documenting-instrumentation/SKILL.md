---
name: documenting-instrumentation
description: Use when adding or changing observability instrumentation (metrics, structured logs, trace spans) in a codebase, or when asked to document, catalog, audit, or update documentation of the metrics/telemetry a service emits. Covers DogStatsD/StatsD, OpenTelemetry, Prometheus counters/gauges/histograms, structured log events, and traces/spans.
---

# Documenting Instrumentation

## Overview

Catalog every observability signal a codebase emits into a single markdown doc, by
**reading the source** rather than reading a metrics backend. Backends (Datadog,
Grafana, etc.) only show signals that fired recently with enough volume — low-frequency
but critical signals (`*.llm_error`, `*.no_run`) are invisible there and only findable in
code.

**Core principle: find the project's observability wrapper module first, then grep for
its emitters.** Projects almost always wrap the raw client (`statsd`, OTel meter,
Prometheus) in thin helpers. Grepping the wrappers finds real callsites; grepping raw
client names alone misses them.

## When to Use

- You just added/changed a metric, log event, or span — update the catalog in the same change.
- Asked to "document / catalog / audit the metrics" or "what telemetry does this service emit?"
- Onboarding: building a map of a service's observable behavior.

**Not for:** designing new instrumentation, building dashboards, or querying a live backend.

## Workflow

1. **Locate the output doc.** Default `docs/agents/instrumentation.md`. If `docs/agents/`
   doesn't exist, use `docs/instrumentation.md`. Read it first if present — update, don't rewrite.

2. **Find the wrapper layer.** Look for a central module (`observability`, `telemetry`,
   `metrics`, `instrumentation`) and note the helper functions it exports (e.g.
   `increment()`, `gauge()`, `histogram()`, `log_context()`). These names are your primary
   grep targets. Also note trace setup (auto-instrumentation, manual spans).

3. **Grep every emitter** — both the project wrappers from step 2 AND the raw client
   patterns below (some code bypasses the wrapper). Use `path:line` output.

4. **Extract per signal:** name, type, description, tags/fields, `path:line`. See "Filling
   each column".

5. **Write the sectioned doc** (format below). Sort metrics and spans by name. Log events
   are usually far more numerous — group them by subsystem / emitting module (subheadings
   under the Log events section are fine), then by name. A flat alphabetical list of hundreds
   of events is unnavigable.

6. **Verify.** Metrics and spans: catalog *every* callsite — the surface is bounded, so grep
   hits ≈ rows. Log events: when a service emits dozens or more, cover every subsystem and all
   error/warning/exception events, then note total counts by level (e.g. "info ×151") rather
   than forcing a row per `info`. Every row has a real `path:line`; note anything excluded.

## Emitter patterns to grep

```
Metrics
  Project wrappers (step 2): increment( gauge( histogram( <your helpers>
  DogStatsD/StatsD:  statsd\.(increment|gauge|histogram|distribution|timing|set)  .incr(  .timing(
  OpenTelemetry:     create_(counter|histogram|up_down_counter|observable_gauge)  meter\.  \.add(  \.record(
  Prometheus:        (Counter|Gauge|Histogram|Summary)\(  \.inc(  \.observe(  \.set(

Log events (structured)
  logger\.(info|warning|error|debug|critical|exception)   log\.(info|...)   log_context(
  Event name = usually the first positional string arg (e.g. logger.error("classifier_llm_error", ...)).

Traces / spans
  Auto:    ddtrace.auto   opentelemetry-instrument   patch(   *Instrumentor(
  Manual:  tracer.trace(  start_as_current_span(  start_span(  @tracer.wrap  @trace
  LLM observability:  langfuse   CallbackHandler(   create_trace_id(   @observe   get_client(
```

Some helpers **wrap the wrappers** — e.g. a `record_*` / `track_*` that emits a metric
internally. The literal client patterns above won't catch these; the exported-helper list
from step 2 will. Always grep the helpers step 2 found, not just the raw patterns.

## Filling each column

- **Name** — the metric name / log event name / span name exactly as emitted (the string literal).
- **Type** — counter · gauge · histogram · distribution (metrics — map a StatsD `increment()`→counter, `gauge()`→gauge, `histogram()`→histogram); the log level (logs); `auto` · `manual` · `llm` (spans).
- **Description** — *what it measures / when it fires.* Derive from the name, the helper's
  docstring, the surrounding code (an `except` block → an error path), and nearby comments.
- **Tags / Key fields** — the tag keys or structured-log field names, not their values
  (`status, model, error_type`, not `status:404`). These are the dashboard group-by dimensions.
- **Location** — repo-relative `path:line` of the callsite (clickable). When a helper
  *defines* the metric name but callsites vary the tags (a `record_*` / `track_*` wrapper),
  record the name-defining site and annotate `(via <helper>)`; the tag values differ per callsite.

## Output format

```markdown
# Instrumentation

_Cataloged from source. Regenerate with the `documenting-instrumentation` skill._

## Metrics
| Name | Type | Description | Tags | Location |
|---|---|---|---|---|
| classifier.llm_error | counter | LLM classify call failed (except path) | status, model, error_type | src/.../classifier.py:107 |
| pipeline_processor.step.rss_kb | gauge | Process RSS after a step completes | step | src/.../observability.py:203 |

## Log events
| Event | Level | Description | Key fields | Location |
|---|---|---|---|---|
| classifier_llm_error | error | Detail record for a classify LLM failure | error_class, http_status | src/.../classifier.py:116 |

## Traces / spans
| Span | Type | Description | Location |
|---|---|---|---|
| FastAPI routes | auto | ddtrace.auto instrumentation of the web app | src/.../main.py |
```

## Common Mistakes

- **Grepping only raw client names.** Wrapped callsites (`increment(...)`) won't match `statsd.` — grep the wrappers too.
- **Reading the backend instead of source.** Low-frequency signals never surfaced there. Source is the source of truth.
- **Recording tag *values* instead of *keys*.** `status:404` is one sample; `status` is the dimension. Flag value-bearing keys like `count:{n}` as high-cardinality.
- **Odd or templated event names.** The first positional arg is the event name even when it looks like a field (`logger.info("trace_id", ...)`); printf-style names (`"...expected=%s"`) have no clean name — flag these, don't drop them.
- **Missing paired signals.** An error often emits both a metric and a log event with related names (`classifier.llm_error` + `classifier_llm_error`) — catalog both.
- **Stale locations.** After moving code, `path:line` drifts. Re-grep rather than trusting old rows.
