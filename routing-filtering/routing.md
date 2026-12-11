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
