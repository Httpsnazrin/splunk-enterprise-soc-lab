# Phase A — Step 2: Observing the Splunk Data Pipeline

**Objective:** See the pipeline phases and queues on the live instance using Splunk's own internal logs. Read-only step.

**Status:** ✅ Completed (2026-12-11)

## 1. Pipeline phases and queues

```
INPUT ─▶ parsingqueue ─▶ aggqueue ─▶ typingqueue ─▶ indexqueue ─▶ DISK
          │                │            │              │
       charset,          line merging,  regex         write to
       LINE_BREAKER      timestamp      TRANSFORMS    index buckets
                         extraction     (routing,
                                        filtering)
```

| Queue | Phase | What happens |
|---|---|---|
| `parsingqueue` | Parsing | Character set, splitting the stream into lines (`LINE_BREAKER`) |
| `aggqueue` | Merging / aggregation | Line merging (`SHOULD_LINEMERGE`), timestamp extraction (`TIME_PREFIX`, `TIME_FORMAT`) |
| `typingqueue` | Typing | Index-time regex transforms: filtering, routing, metadata rewrites |
| `indexqueue` | Indexing | Writing events to disk |
| `nullqueue` | — | Destination for dropped events |

Rule of thumb: when data is delayed, the **last full queue** points at the slow phase (or the one right after it).

## 2. Queue health (verified)

```spl
index=_internal source=*metrics.log group=queue
| stats latest(current_size_kb) AS current_kb, latest(max_size_kb) AS max_kb by name
```

| name | current_kb | max_kb |
|---|---|---|
| aggqueue | 0 | 1024 |
| auditqueue | 0 | 500 |
| fschangemanager_queue | 0 | 5120 |
| indexqueue | 0 | 500 |
| nullqueue | 0 | 500 |
| parsingqueue | 0 | 6144 |
| typingqueue | 0 | 500 |

All queues empty → no bottleneck.

## 3. What Splunk logs about itself

```spl
index=_internal | stats count by sourcetype | sort - count
```

Top results (last 24h, 107,578 events): `splunkd` (main daemon log), `splunkd_access` (REST API on 8089), `node:sidecar:*` / `node:supervisor` (Splunk 10 helper services), `splunk_btool` (CLI usage — including our own btool commands), `splunkd_ui_access` / `splunk_web_access` (Splunk Web on 8000).

Metadata every event carries:

| Field | Question it answers |
|---|---|
| `host` | Where did the data come from? |
| `source` | Which file / channel? |
| `sourcetype` | What format is it? — parsing rules in `props.conf` are bound to this |

## 4. Health Report finding

Health Report showed **Search Scheduler → Searches Skipped** in red.

```spl
index=_internal sourcetype=scheduler status=skipped
| stats count by app, savedsearch_name, reason
| sort - count
```

| app | savedsearch_name | reason | count |
|---|---|---|---|
| splunk_instrumentation | instrumentation.usage.versionControl.report | max concurrent running jobs for this historical scheduled search reached | 1 |

**Conclusion:** one internal telemetry report overlapped with its previous run (per-search concurrency limit, not a system-wide resource limit). No action required. Indicator returned to green after the restart in Step 3.

SOC relevance: detections are scheduled searches — a skipped detection means a missed alert. This query is the way to check it.

## 5. Indexes observed

| Index | App | Events | maxTotalDataSizeMB | frozenTimePeriodInSecs |
|---|---|---|---|---|
| test | search | 1,490 | 512000 (default) | 188697600 (default, ~6 years) |
| testnazrin | search | 4,470 | 512000 (default) | 188697600 (default, ~6 years) |

Default size limit (~500 GB) is far larger than available disk (~36 GB free) → addressed in Step 3.

## Lessons

- Splunk Web (8000) does not store data; it queries `splunkd` through the management port (8089).
- SPL errors name the command and argument that failed (e.g. `Error in 'stats' command: The argument ... is invalid`) — usually a paste/typo problem.
- `| rest /services/data/indexes` reads index configuration directly from the REST API.
