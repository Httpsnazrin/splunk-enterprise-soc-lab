# Phase D — Step 7: Field Extraction (search-time vs index-time)

**Status:** ✅ Completed (2026-12-11)

## When are fields created?

| Type | When | Stored | Examples |
|---|---|---|---|
| Index-time | When data is written | On disk | `_time`, `host`, `source`, `sourcetype` |
| Search-time | On every search, in memory | Not stored | `user`, `src_ip`, `status` — most fields |

Search-time order in `props.conf`: `EXTRACT` → `REPORT` → `KV_MODE` → `FIELDALIAS` → `EVAL` → `LOOKUP`.

## 7.1 Automatic extraction (`KV_MODE = auto`)

```spl
index=custom_lab source=*v2* earliest=0 | stats count by status, action
```

| status | action | count |
|---|---|---|
| error | login | 4 |
| failure | login | 24 |
| success | login | 42 |

4 + 24 + 42 = 70 of 73 events: the 3 `DEBUG heartbeat` events have no `status`/`action`, and **`stats ... by` silently drops events where a by-field is null**. Use `fillnull` when every event must be counted.

The log level (`INFO`, `WARN`, …) is not `key=value`, so it is not auto-extracted.

## 7.2 Custom search-time rules

Appended to `TA_lab_parsing\local\props.conf` (full file: [configuration/TA_lab_parsing](../configuration/TA_lab_parsing)):

```ini
EXTRACT-log_level = ^\S+\s+\S+\s+LABAUTH\s+(?<log_level>[A-Z]+)\s
FIELDALIAS-src = src_ip AS src
EVAL-vendor_action = action
EVAL-auth_result = case(status=="success","success", status=="failure","failure", status=="error","error", true(),"unknown")
```

| Rule | Purpose |
|---|---|
| `EXTRACT` | Named capture group `(?<log_level>...)` extracts a non key=value token |
| `FIELDALIAS` | `src` = CIM-standard name for source address |
| `EVAL` | Normalised result; `true()` acts as the `else` branch |

## 7.3 Troubleshooting: fields not appearing

After adding the rules, `log_level`, `auth_result` and `src` were **all empty** while `status` and `src_ip` worked.

Three different rule types failing together pointed to a common cause, not a regex bug: **app scope**. Search-time knowledge objects in an app are visible only inside that app by default; searches ran in the Search app. (Index-time settings such as `TIME_FORMAT` are global, which is why Step 6 worked.)

Fix — `TA_lab_parsing\metadata\local.meta`:

```ini
[]
export = system
```

Reload without restart: `http://<host>:8000/en-US/debug/refresh` (or `| extract reload=true`).

Diagnostic search used:

```spl
index=custom_lab source=*v2* earliest=0 | head 5
| table _raw, log_level, auth_result, src, src_ip, status
```

## 7.4 Search-time rules apply to old data too

```spl
index=custom_lab sourcetype=lab:auth earliest=0
| eval file=if(like(source,"%v2%"), "v2", "v1")
| stats count by file, log_level
```

| file | DEBUG | ERROR | INFO | WARN |
|---|---|---|---|---|
| v1 (indexed before the rules existed) | 3 | 4 | 42 | 24 |
| v2 | 3 | 4 | 42 | 24 |

`log_level` appears on **v1** as well, while v1's wrong timestamps (index-time) stayed wrong.

> Index-time rules apply only to newly indexed data. Search-time rules run on every search, so they affect existing data immediately and need no restart.
