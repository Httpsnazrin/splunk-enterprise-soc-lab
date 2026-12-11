# Phase E — Step 8: Filtering with nullQueue

**Status:** ✅ Completed (2026-12-11)

## Goal

Drop low-value `DEBUG heartbeat` events from `lab:auth` before they are indexed (saves license and storage).

## How it works

Index-time transform in the **typingqueue**:

```ini
# props.conf  [lab:auth]
TRANSFORMS-drop_debug = lab_drop_debug

# transforms.conf
[lab_drop_debug]
REGEX = \sLABAUTH\s+DEBUG\s
DEST_KEY = queue
FORMAT = nullQueue
```

Events routed to `nullQueue` are discarded: not written to disk, not counted against the license, **not recoverable**.

## Risk control — test the regex before applying it

A too-broad regex could drop `WARN` (failed logins) and hide a brute-force attack. The exact regex was tested on already-indexed data first:

```spl
index=custom_lab source=*v2* earliest=0
| regex _raw="\sLABAUTH\s+DEBUG\s"
| stats count by log_level
```

| log_level | count |
|---|---|
| DEBUG | 3 |

Only DEBUG matched → approved for use. The regex anchors on the log-level position, not just the word `DEBUG` anywhere in the event.

Validation before restart: `btool props list lab:auth --debug`, `btool transforms list lab_drop_debug --debug`, `btool check`.

## Result

Same content ingested as `lab_auth_v3.log` (with `crcSalt = <SOURCE>`):

```spl
index=custom_lab sourcetype=lab:auth earliest=0
| eval file=case(like(source,"%v3%"),"v3 (filter)", like(source,"%v2%"),"v2 (props)", true(),"v1 (default)")
| stats count AS total, count(eval(log_level="DEBUG")) AS debug_events by file
```

| file | total | debug_events |
|---|---|---|
| v1 (default) | 73 | 3 |
| v2 (props) | 73 | 3 |
| v3 (filter) | 70 | 0 |

(v3 values as read from the results page.) Already-indexed v1/v2 DEBUG events remain — filters, like all index-time rules, affect only new data.

## Lessons

- Always validate a drop regex with `| regex` on real data before deploying.
- Make drop regexes narrow and positional.
- `count(eval(condition))` = conditional counting in `stats`.

---

# Phase E — Step 9: Routing failed logins to a separate index

**Status:** ✅ Completed (2026-12-11)

## Goal

Send `status=failure` events of `lab:auth` to a dedicated `security_lab` index (90-day retention, separately permissionable); everything else stays in `custom_lab`.

## Configuration

```ini
# indexes.conf (TA_lab_indexes) — create the target index FIRST
[security_lab]
homePath   = $SPLUNK_DB\security_lab\db
coldPath   = $SPLUNK_DB\security_lab\colddb
thawedPath = $SPLUNK_DB\security_lab\thaweddb
maxTotalDataSizeMB = 2048
frozenTimePeriodInSecs = 7776000

# transforms.conf (TA_lab_parsing)
[lab_route_failures]
REGEX = \sstatus=failure\s
DEST_KEY = _MetaData:Index
FORMAT = security_lab

# props.conf [lab:auth]
TRANSFORMS-route_failures = lab_route_failures
```

Regex validated first on indexed data (`| regex _raw="\sstatus=failure\s" | stats count by log_level, status` → only `WARN / failure = 24`).

## Troubleshooting log

1. **First attempt used `DEST_KEY = _MTA:index` — wrong key.** Splunk accepted it silently: `btool check` and `| rest /services/configs/conf-transforms` showed the stanza loaded, the regex matched, the index existed — but events stayed in `custom_lab`. Correct key: **`_MetaData:Index`**. Lesson: valid syntax ≠ valid semantics; an unknown `DEST_KEY` is not an error.
2. Diagnosis path: compare live config (`| rest /services/configs/conf-props/lab:auth`, `conf-transforms`, `data/indexes`) with `btool --debug`; then re-test with fresh data under the current config.
3. Re-testing used `splunk add oneshot <file> -index ... -sourcetype ...` (one-time ingest, no inputs.conf / restart). Each test file had a changed first line so its CRC differed from earlier files.
4. `oneshot` does not consult the fishbucket for duplicates — running it twice indexed every event twice (140 instead of 70). Real-world duplicate-event cause.

## Result

```spl
(index=custom_lab OR index=security_lab) source=*v6* earliest=0
| stats count by index, status
```

| index | status | count |
|---|---|---|
| custom_lab | error | 8 |
| custom_lab | success | 84 |
| security_lab | failure | 48 |

(Counts doubled because the file was oneshot-ingested twice; ratio 4 / 42 / 24 per copy. No DEBUG events — Step 8 filter still active.)

## Other metadata keys

| DEST_KEY | Rewrites |
|---|---|
| `queue` | Processing queue (`nullQueue` = drop) |
| `_MetaData:Index` | Destination index |
| `MetaData:Sourcetype` | Sourcetype (FORMAT = `sourcetype::<name>`) |
| `MetaData:Host` | Host (FORMAT = `host::<name>`) |
| `_raw` | Event text (masking) |
