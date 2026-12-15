# Stress Tool Tips

Practical lessons for writing and reading perf runs with latte and cassandra-stress. They come
from a series of disk-bound i8g performance runs (SCT-1383) and from the latte twin of the c-s
read steps job on 3x i8g.4xlarge (SCT-1800). The procedures for wiring a tool in
and deriving steps live in [runbook-new-stress-tool.md](runbook-new-stress-tool.md) and
[runbook-recalibrate-steps.md](runbook-recalibrate-steps.md); this page covers what bites once
the tool is already running.

---

## latte

### Command line

- **Quote string `-P` values.** Inside YAML folded strings, write
  `-P distribution=\"random\"`. Without the escaped quotes every command dies at startup with
  `Failed to build rune sources`. Parameters shared by every command can go in
  `latte_schema_parameters` instead: SCT quotes the string values there and adds them to each
  latte command.
- **Raise the request timeout for disk-bound steps.** latte defaults to `--request-timeout 5s`
  with 10 retries (`--retry-interval 100ms,5s`). Disk-bound steps stall past 5 s, so set
  `--request-timeout 30` (the repo uses 30 or 60) and a longer interval such as `'1s,5s'`.
- **Retries are not free.** Each retry adds load to a cluster that is already behind, so in
  perf runs they can turn one stall into a longer one. Keep the count (`--retry-number`,
  default 10) low where a failed request is acceptable.

### Concurrency

- Requests in flight per loader = **threads x concurrency**. Start with threads at roughly the
  loader's vCPU count, and treat concurrency as the knob. latte defaults to 1 thread, so set it
  explicitly for perf runs.
- More threads than vCPUs is fine. At the same in-flight count, 32x20, 64x10 and 128x5 on a
  32-vCPU loader were within 1-3% in throughput, inside run-to-run noise.
- Find the knee with a short unthrottled sweep before fixing step values: for example
  concurrency 2 / 4 / 8 / 16 / 32 / 64, 10 minutes each, using
  `SCT_PERF_GRADUAL_THROTTLE_STEPS` and `SCT_PERF_GRADUAL_STEP_DURATION` overrides.
- More is not always better. On 3x i8g.8xlarge with a disk-bound mixed workload, throughput was
  flat from concurrency 2 to 64. Concurrency 128 (32 threads x 128 = 4,096 in flight per
  loader) made reads queue
  past the 30 s timeout and exhaust their retries.
- For throttled steps, size in-flight per loader to at least
  **rate per loader x latency budget** — e.g. 40k ops/s x 50 ms = about 2,048. Otherwise the
  loader, not the cluster, becomes the limit the moment the cluster stalls.

### Replica choice and event interval

Both come with latte 0.61.0, from the latte vs cassandra-stress read comparison on
3x i8g.4xlarge (SCT-1800). The latte side is described in its
[README](https://github.com/scylladb/latte#closed-loop-runs-near-the-cluster-limit).

- **latte now picks the less loaded replica by default.** `--replica-selection least-in-flight`
  takes 2 random replicas and sends the request to the one with fewer requests in flight, as
  cassandra-stress on the Java driver 4.x does. `--replica-selection random` is the behaviour
  of latte before 0.61.0.
- **It matters only when a node starts to queue.** With `--tokio-event-interval 8` a node
  queued, and the replica choice gave 8% of throughput in one run, and in another only the
  tail: P99.9 fell from 19.6 to 8.7 ms. At the default interval no node queued, and the 2
  choices were within 1.5% in throughput and 0.1 ms in P99.9.
- **Baselines taken before 0.61.0 used `random`.** Near the cluster limit their tail latency
  is not comparable with a newer run. Add `--replica-selection random` to reproduce an old
  result.
- **A run with `--rack` keeps `random`.** With tablets, the rack holds at most 1 replica of a
  key, so there is nothing to compare. SCT adds `--rack` when `rack_aware_loader` is set and
  the cluster has more than 1 rack; with a single rack it does not, and latte uses
  `least-in-flight`. Do not add `--replica-selection least-in-flight` to a command that gets
  `--rack`: latte rejects it at startup.
- **`--tokio-event-interval 8` raises the throughput of an unthrottled step.** A busy latte
  thread checks the network once per 61 tasks by default, so it picks up responses late. With
  8, and the default replica choice, throughput grew by 6% and 12% in 2 runs, and passed
  cassandra-stress by 3% and 5%. A value of 1 was worse than 8.
- **A lower interval needs fewer requests in flight.** It moves more of the in-flight requests
  from the client into Scylla. At 2,560 in flight, interval 4 beat 8: 1.42M against
  1.37-1.40M ops/s, at 97% reactor load against 93%. At 3,072 in flight, interval 4 saturated
  a shard and lost to 8: 1.34M against 1.41M.
- **The interval is paid for in CPU on both sides.** Going from 61 to 8 took a loader from 3.4
  to 4.7 cores and the Scylla reactor load from 78% to 92%, because requests travel in smaller
  batches. The tail can grow too: P99 went from 3 to 19 ms in one run, and only P99.9 in the
  other.
- **Do not change the interval of an existing test without new baselines.** It moves both the
  throughput and the latency of every step.
- **Check what a run used.** The latte report in the loader log has the lines
  `Replica selection` and `Tokio event interval`. An empty `Tokio event interval` means the
  default of 61.

### Unthrottled steps near the cluster limit

From the SCT-1800 read runs: 3x i8g.4xlarge, 4x c7i.8xlarge loaders, latte 0.61.0.

- **Too many requests in flight lower the throughput.** 2,560 in flight in total (640 per
  loader, close to the c-s 620 threads) was the most that worked in every run: 1.35-1.42M
  ops/s. At 2,816 and 3,072 the hottest shard sat at 100% with reads queued in most runs,
  latte sent less to that node, and the other nodes idled: 1.31-1.34M.
- **Watch the hottest shard, not the average.** Before adding requests in flight, check
  `scylla_reactor_utilization` and `scylla_database_queued_reads` per shard. A shard at 100%
  with queued reads means the in-flight count is over the limit.
- **Check where the requests wait.** The number of requests inside Scylla is
  `sum(rate(scylla_transport_cql_request_latency_histogram_sum[3m])) / 1e6`. c-s kept 68% of
  its in-flight requests inside Scylla; latte at interval 8 kept 51%, and the rest waited in
  the client. A lower event interval reduces that wait; more requests in flight do not.
- **The loaders were not the limit.** They were 16-23% busy, with no single vCPU above 28%.

### Tuning experiments

- **Compare settings in one run.** Repeat a rate in `perf_gradual_throttle_steps` with
  different threads, concurrency or other keys. Any step key becomes a `$<key>` placeholder in
  the step commands, e.g. `event_interval: 4` for `--tokio-event-interval $event_interval`.
- **15-minute steps are enough to rank settings.** Their throughput was within 0.6% of the
  30-minute result. Keep the job's own step length in the final config: at a rate the cluster
  can't reach, P99 measures the backlog, which grows with the step length.
- **The cache warmup takes the largest threads and the largest concurrency of all steps,**
  each on its own. Mixing 128x5 and 32x24 runs the warmup at 128x24, at CL=ALL. Fix the
  warmup's threads and concurrency in `stress_cmd_cache_warmup` while experimenting.

### Making a workload disk-bound

- **Large cells.** 16 KB cells saturate the disks before the CPU. With 4 KB cells the CPU and
  the I/O scheduler saturated first, so the run never showed disk behaviour.
- **Uniform random keys over a dataset much larger than RAM.** `distribution=random` over
  roughly 9x RAM gave a 6-17% cache hit rate.

### Preload and command layout

- Preload in parallel cycle ranges: one command per loader, each with its own
  `--start-cycle` / `--end-cycle` slice.
- Split a mixed load into separate write and read commands when each needs its own service
  level or its own `--rate`. For per-function latency alone, one command with
  `-f write:1 -f read:1` is enough.
- Service levels belong in the rune: create the service levels and login roles in its `schema`
  function (SCT runs it with the superuser), then pick one per command with
  `--user X --password Y`. Examples: scylla-qa-internal `custom_d2/workload1` and
  `custom_s1/workload2`.

### Reading results

- HDR tags are `fn--<function>` for each `-f` function, e.g. `fn--write` and `fn--read`, so
  each function gets its own latency summary.
- Use the whole-step HDR summary, not per-interval values.
- **See how late latte sent the requests.** The latte summary in the loader log has
  `Cycle latency`, counted from the scheduled time, and `Request latency`, counted from the
  send. The difference is latte's own delay.
- **With `--rate`, latte 0.61.0 and older add their own wait to every latency.** The rate
  limiter wakes up on Tokio's 1 ms ticks, so a request can be sent up to 1 ms late. At 500k
  reads/s the wait was 0.30 ms on average, and latte reported a P90 of 1.10 ms against 0.56 ms
  for c-s. Unthrottled steps are not affected.
- **latte 0.62.0 counts the latency from the timer's wake-up** (QATOOLS-825,
  [latte PR #261](https://github.com/scylladb/latte/pull/261)). Its own wait fell to 0.015 ms
  and the P90 at 500k to 0.66 ms, with no extra loader CPU. Do not compare sub-millisecond
  throttled latencies with c-s on an older latte.
- **Even with the fix, latte stays about 0.1 ms above c-s at 500k.** Latte measured 0.48 ms
  from the send, while Scylla served a read in 0.25 ms on average. The other 0.24 ms is spent
  between latte and Scylla: the driver, the network and the event loop.

---

## cassandra-stress

### The unthrottled step is not "max"

- An unthrottled c-s step is a fixed number of requests in flight: threads per command x
  number of commands across loaders.
- Too many, and Scylla queues reads until they time out — the 8xlarge mixed step aborted at
  30,400 in flight. Too few, and the loaders cap the result.
- Size it as **in-flight ≈ expected peak ops/s x 2-3 x unloaded latency**.
- The cache warm-up runs once with the largest per-step thread count, so an oversized thread
  count hurts there too.

### Loader budget

- One c7i.8xlarge tops out around 450k mixed c-s ops/s. To leave headroom, plan for at most
  **350k mixed ops/s per c7i.8xlarge**.
- Check loader CPU per step before calling a result a Scylla ceiling, using the loader-CPU gate
  in [runbook-recalibrate-steps.md](runbook-recalibrate-steps.md).

### Noise at the tail

- SCT adds `no-warmup` to every c-s command. The first ~10 s of every step undershoot the rate and then catch
  up, which inflates P99.9 (0.3-2.6 s seen) and makes it noisy between identical runs.
  **Do not compare P99.9 across runs.**

### What c-s is good for, and what not

- Good for: the existing steps baselines and CPU-bound regressions. The default mixed steps
  use a cache-resident hot set, so they load the CPU and the cache paths.
- Not for: disk or I/O scheduler problems, which a cache-resident hot set never reaches. For
  disk-bound workloads use latte rather than building a c-s equivalent (see
  [runbook-new-stress-tool.md](runbook-new-stress-tool.md)).

---

## Any tool

### Check the achieved rate before reading P99

- latte (`--rate`) and cassandra-stress (`-rate fixed=N/s`) both measure latency from the
  **scheduled** send time (coordinated-omission corrected). When the cluster falls behind a
  fixed rate, the backlog shows up as latency.
- One latte run reported a write P99 of 43 s while achieving 69.8k of a 72.5k ops/s target.
  **Always compare the achieved rate with the target before trusting a P99.**

### Monitoring snapshot

- node_exporter is scraped every 60 s on SCT monitors. When querying the saved Prometheus data,
  use `rate(...[3m])`; a 1-minute window often has a single sample and returns nothing.
- Start-of-step effects shorter than a minute are invisible in node_exporter metrics.

### Run-to-run spread

- On a single step, expect about 10-15% spread in throughput and up to ~30 ms on read P99
  between identical runs.
- An A/B claim needs a gap clearly larger than that, or repeated runs interleaved per side.
- **One slower DB VM caps a closed-loop run.** In most SCT-1800 runs one node needed 5-7% more
  CPU cycles per read (IPC about 1.30 against 1.40), and its hottest shard set the throughput.
  The replica choice can't route around it: the node still holds a replica of every row.
- **A VM can also slow down for minutes.** In one run a node got 15-17% slower for 6 minutes,
  with nothing in any log. At a throttled step that showed up as a P99 of 49 s.
- **A throttled step close to the cluster limit has a fragile tail.** That 49 s step was
  1.2M reads/s, 93-94% of what latte reached unthrottled on the same cluster. In the next run
  the same step had a P99 of 2.48 ms, with the busiest shard at 99% and up to 712 reads queued.
- **Stalls at the same second on every loader come from the cluster,** not from the loaders.
  Compare the per-second rows of the loader logs before blaming a loader.
- **Check the nodes before reading a small gap.** With `perf_gradual_perf_stat: true`, the
  perf-stat table shows IPC and cycles per op per node. Read throughput gaps under about 5%
  only when the nodes are even.
- **Compare a new tool against several runs of the old one.** c-s read unthrottled on master
  ranged from 1.31M to 1.46M ops/s across 4 builds, with P99 of 15-21 ms in 3 of them and
  4.23 ms in one.

### The disk-bound signature

When a disk-bound workload runs with old or overstated `io_properties`:

- device queue depth 400-1,000 and device latency 12-26 ms;
- Scylla I/O queue wait near zero — the scheduler never throttles;
- blocked writes.

With correct `io_properties`:

- device queue below 40 and sub-millisecond device latency;
- the waiting moves inside Scylla's I/O queue, per scheduling class.

If you see the first pattern, the result measures the disk's queue, not Scylla's scheduler.
