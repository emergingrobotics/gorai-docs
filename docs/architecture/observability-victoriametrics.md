# Observability: VictoriaMetrics (push), not Prometheus (scrape)

Gorai services emit metrics by **pushing them to VictoriaMetrics**, rather than
exposing a `/metrics` endpoint for Prometheus to scrape. This document explains
why, how it is wired, and the one tradeoff the choice makes.

This supersedes the earlier proposals to run Prometheus locally on each robot
([`prometheus-idea.md`](prometheus-idea.md), [`../plans/prometheus.md`](../plans/prometheus.md)).

## Why VictoriaMetrics over vanilla Prometheus

Four reasons, in order of weight:

1. **Push fits the gorai model.** Gorai is a NATS-centric, edge-first system:
   gateways and components run on constrained nodes (Raspberry Pi, Orange Pi,
   BrightSign, small VMs) and already push everything else onto a bus. Making
   them *serve* a scrape endpoint inverts that — it requires Prometheus to reach
   back into each node, which is awkward across NAT, edge sites, and dynamic
   fleets. Pushing metrics outbound to a single central collector matches how
   the rest of the system already moves data.

2. **It is lightweight.** Instrumentation uses
   [`github.com/VictoriaMetrics/metrics`](https://github.com/VictoriaMetrics/metrics),
   a single small dependency with a built-in `InitPush`, in place of the
   `prometheus/client_golang` dependency tree (client_golang + client_model +
   common + procfs). Less code on the device, no HTTP scrape server to stand up,
   and VictoriaMetrics itself is a single binary that ingests and stores far more
   cheaply than a Prometheus + long-term-storage stack.

3. **It accepts late, out-of-order and historical samples.** Gorai data does not
   always arrive in time order. JetStream can replay a stream after an outage or
   to rebuild a store. Cloud-backed components catch up after their source has
   been offline: `gorai-gogrowatt` publishes the points an inverter's datalogger
   uploads late, marked `backfill`. Some sources also keep history worth importing,
   such as Aqua Temp's 5-minute series. VictoriaMetrics stores a sample at whatever
   timestamp it carries, and its import endpoints take bulk history. Prometheus's
   TSDB rejects samples older than the head block unless an out-of-order window is
   configured, and that window only reaches a bounded distance into the past.

4. **It is built to keep data.** Sensor history is the point of recording it: a
   year of pool, solar or vehicle telemetry is a normal retention target.
   VictoriaMetrics keeps data on one node for as long as `-retentionPeriod` says,
   with compression that keeps that cheap. Prometheus documents its local storage
   as not clustered, replicated or durable, and long retention usually means adding
   Thanos, Cortex or Mimir.

VictoriaMetrics speaks PromQL (MetricsQL, a superset) and `remote_write`, so
Grafana dashboards and existing queries keep working, and this is a **low-regret**
choice: if the fleet later needs HA, multi-tenancy, or the full Grafana LGTM
stack, the same pushed stream re-points at a VM cluster or Mimir without touching
the instrumented services.

## How it is wired

Each service pushes all registered metrics to VictoriaMetrics' Prometheus-text
import endpoint on an interval:

```
http://<victoriametrics-host>:8428/api/v1/import/prometheus
```

- **`gorai-nats-gw`** — has its own `main`, so it owns the push directly.
  Configure under `gateway.victoria_metrics` (`url`, `push_interval`,
  `extra_labels`); an empty `url` disables push. `GSP_VM_URL` overrides the URL.
  Metrics are defined in `internal/metrics` behind a stable helper API.
- **`gorai-gps`** — is a set of gorai framework plugins with no `main` of its
  own. Push is started from each component/service via the shared
  `pkg/metricspush` helper, which uses a `sync.Once` so only the first
  configured component starts the (process-global) pusher. Configure with the
  `victoria_metrics_url`, `victoria_metrics_push_seconds`, and
  `victoria_metrics_labels` attributes in the component/service RDL.

Metric names are unchanged from the previous Prometheus implementation
(`gorai_gateway_*`, `gorai_gps_*`), so no dashboard or query needs to change.

## The one tradeoff: liveness

Scraping gives you a free `up` signal — if a target stops responding, Prometheus
marks it down. **Push has no equivalent**: when a service dies, its samples
simply stop arriving, and nothing turns red on its own.

Detect this with a staleness/`absent()` alert in VictoriaMetrics on a metric the
service pushes continuously. Both services push a heartbeat suitable for this:
`gorai_gateway_uptime_seconds` / `gorai_gateway_build_info` (nats-gw) and
`gorai_gps_uptime_seconds` (gps). Alert when the series goes absent for longer
than a few push intervals.

## When Prometheus would be the better choice

VictoriaMetrics is the right default for gorai, but not in every case:

- **Scrape-native targets.** If the things being measured are existing exporters
  on a reachable network (node_exporter, SNMP, blackbox probes), Prometheus's
  service discovery and scrape model is its strongest ground.
- **Built-in alerting.** Prometheus evaluates alerting and recording rules
  itself. VictoriaMetrics needs `vmalert` alongside it (both use Alertmanager).
- **Ecosystem and reference behavior.** Prometheus is the reference
  implementation of PromQL and has the larger community and operator tooling.
  MetricsQL differs in a few edge cases (for example, `rate()` near series
  boundaries).
- **Downsampling.** VictoriaMetrics' downsampling is an enterprise feature. At
  gorai's per-robot data rates (single-digit MB per day) this rarely matters.

None of these outweigh push ingestion, late data and retention for gorai, and
the compatible query API keeps the choice reversible.

## Future: NATS → VictoriaMetrics bridge

Services that already publish telemetry onto NATS (for example `gorai-shelly`,
which streams power metering on `…<device>.data`, and `gorai-aquatemp` and
`gorai-gogrowatt`, which publish flat unit-suffixed JSON on `gorai.<robot>.<name>.data`)
do not need their own pusher.
The intended path is a single central bridge that subscribes to the relevant
NATS subjects and pushes the decoded values into VictoriaMetrics — one ingestion
point riding the bus that already aggregates the edge. That bridge is not built
yet; this note records the direction so per-service exporters are not added in
its place.
