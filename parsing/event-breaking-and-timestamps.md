# Phase D — Steps 4–6: Custom Log, Monitor Input, Event Breaking & Timestamps

**Status:** ✅ Completed (2026-12-11)

## Step 4 — Sample log

[`sample-data/lab_auth.log`](../sample-data/lab_auth.log) — 73 synthetic, harmless auth events (fake users, private / documentation IPs `10.10.5.0/24`, `203.0.113.0/24`).

Deliberate traps:

| Trap | Why it matters |
|---|---|
| Timestamp `11/12/2026 13:01:01.074` = **DD/MM/YYYY** (11 December) | Splunk tends to assume US MM/DD |
| 4 multi-line `ERROR` events with a Traceback | Event boundaries |
| `DEBUG heartbeat` lines | Candidates for filtering (Phase E) |
| 12 failures + 1 success for `admin` from `203.0.113.45` | Brute-force detection (Phase G) |

## Step 5 — Monitor input, no props (default behaviour)

`$SPLUNK_HOME\etc\apps\TA_lab_inputs\local\inputs.conf` — see [configuration/TA_lab_inputs](../configuration/TA_lab_inputs)

```ini
[monitor://C:\Users\<user>\Documents\splunk-enterprise-soc-lab\sample-data\lab_auth.log]
index = custom_lab
sourcetype = lab:auth
disabled = false
```

Ingestion confirmed in Splunk's own log:

```spl
index=_internal sourcetype=splunkd lab_auth.log earliest=0
| table _time, log_level, component, _raw
```

| component | message |
|---|---|
| TailingProcessor | Parsing configuration stanza: monitor://...lab_auth.log |
| TailingProcessor | Adding watch on path: ...lab_auth.log |
| LicenseUsage | st="lab:auth" idx="custom_lab" b=8568 |
| Metrics | per_source_thruput ... ev=74 |

**Result with default parsing**

| Check | Result |
|---|---|
| `_time` | `2026-11-12` ❌ — date read as MM/DD (12 November instead of 11 December) |
| Event count | 73 ✅ |
| `linecount` | 69 × 1, 4 × 4 ✅ — default `SHOULD_LINEMERGE=true` merged Traceback lines (no timestamp) into the previous event |

Effect: a search over "Last 24 hours" returned **0 events** — data existed but was written a month into the past. A wrong timestamp makes a real attack invisible to time-bounded detections.

## Step 6 — props.conf

`$SPLUNK_HOME\etc\apps\TA_lab_parsing\local\props.conf` — see [configuration/TA_lab_parsing](../configuration/TA_lab_parsing)

```ini
[lab:auth]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)(?=\d{2}/\d{2}/\d{4} \d{2}:\d{2}:\d{2}\.\d{3} )
TIME_PREFIX = ^
TIME_FORMAT = %d/%m/%Y %H:%M:%S.%3N
MAX_TIMESTAMP_LOOKAHEAD = 23
TZ = Asia/Baku
TRUNCATE = 10000
CHARSET = UTF-8
```

| Setting | Queue / phase | Purpose |
|---|---|---|
| `LINE_BREAKER` | parsingqueue | Break only on newlines followed by a timestamp; capture group 1 is discarded |
| `SHOULD_LINEMERGE = false` | aggqueue | No heuristic re-merging; rely on LINE_BREAKER (faster, deterministic) |
| `TIME_PREFIX`, `TIME_FORMAT`, `MAX_TIMESTAMP_LOOKAHEAD`, `TZ` | aggqueue | Exact timestamp recognition |
| `TRUNCATE` | parsingqueue | Max event length |

**Index-time settings only affect new data.** Already-indexed events are never re-parsed.

### Re-ingestion

Same content written to `lab_auth_v2.log`. Splunk's fishbucket identifies files by a CRC of their first 256 bytes, so an identical file would be skipped. Added:

```ini
[monitor://...\sample-data\lab_auth_v2.log]
index = custom_lab
sourcetype = lab:auth
crcSalt = <SOURCE>
disabled = false
```

`crcSalt = <SOURCE>` adds the path to the CRC. Use with care: with rotated files it causes duplicates.

### Before / after

```spl
index=custom_lab sourcetype=lab:auth earliest=0
| eval file=if(like(source,"%v2%"), "v2 (props)", "v1 (default)")
| stats count min(_time) AS first max(_time) AS last values(linecount) AS linecounts by file
| convert ctime(first) ctime(last)
```

| file | count | first (MM/DD) | last | linecounts |
|---|---|---|---|---|
| v1 (default) | 73 | 11/12/2026 13:01:01.074 ❌ | 11/12/2026 13:53:44.557 | 1, 4 |
| v2 (props) | 73 | 12/11/2026 13:01:01.074 ✅ | 12/11/2026 13:53:44.557 | 1, 2, 4 |

### Unexpected `linecount=2`

```spl
index=custom_lab source=*v2* linecount>1 earliest=0 | table _time, linecount, _raw
```

The 2-line event is the **last line of the file**: its trailing newline is not followed by a timestamp, so the lookahead does not break there and the newline stays inside the event. Cosmetic; possible fix `(?=\d{2}/...|\z)` — open item for Phase I.

## Lessons

- Always set `sourcetype` explicitly in `inputs.conf`.
- Prefer `SHOULD_LINEMERGE=false` + explicit `LINE_BREAKER` + explicit `TIME_FORMAT`.
- Index-time changes require restart and apply only to new data.
- Validate with `btool --debug` before restart; verify ingestion in `index=_internal`.
- Inline time modifiers (`earliest=0`, `earliest=-24h`) override the time picker. Clicking a table cell (drilldown) can silently change the time range. `All time (real-time)` ≠ `All time`.
- Splunk Enterprise 10 runs as the low-privilege `NT SERVICE\Splunkd` account.
