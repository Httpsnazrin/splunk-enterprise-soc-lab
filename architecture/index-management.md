# Phase F (early) — Step 3: Dedicated Index App and First Index

**Objective:** Create a dedicated app `TA_lab_indexes` and a lab index `custom_lab` with real size and retention limits.

**Status:** ✅ Completed (2026-12-11)

## Why a dedicated app?

Existing indexes `test` / `testnazrin` live in `etc\apps\search\local\indexes.conf` — mixed with Splunk's own Search app. A dedicated **TA (Technology Add-on)** keeps lab configuration modular and portable (in production, apps like this are distributed by a Deployment Server or Cluster Manager).

```
$SPLUNK_HOME\etc\apps\TA_lab_indexes\
├── default\app.conf      app metadata (author's defaults)
└── local\indexes.conf    our index definitions (local overrides default)
```

> Splunk Web's app management page returned 404 on this Splunk 10.6.1.1 instance, so the app was created directly on the filesystem from an **elevated** PowerShell (`C:\Program Files\Splunk` is restricted to Administrators).

## Configuration

Files: [`configuration/TA_lab_indexes/`](../configuration/TA_lab_indexes)

```ini
[custom_lab]
homePath   = $SPLUNK_DB\custom_lab\db
coldPath   = $SPLUNK_DB\custom_lab\colddb
thawedPath = $SPLUNK_DB\custom_lab\thaweddb
maxTotalDataSizeMB = 2048
frozenTimePeriodInSecs = 2592000
```

| Parameter | Meaning | Value |
|---|---|---|
| `homePath` | hot + warm buckets | `$SPLUNK_DB\custom_lab\db` |
| `coldPath` | cold buckets | `$SPLUNK_DB\custom_lab\colddb` |
| `thawedPath` | restored archive data | `$SPLUNK_DB\custom_lab\thaweddb` |
| `maxTotalDataSizeMB` | size cap; oldest buckets are frozen (deleted) when reached | 2048 (2 GB) |
| `frozenTimePeriodInSecs` | retention; older data is frozen | 2592000 (30 days) |

Whichever limit is hit first wins. No `coldToFrozenDir` is set → frozen data is deleted, not archived.

PowerShell note: in a double-quoted here-string, `$SPLUNK_DB` must be escaped as `` `$SPLUNK_DB `` or PowerShell replaces it with an empty variable.

## Validation before restart

```powershell
& "C:\Program Files\Splunk\bin\splunk.exe" btool indexes list custom_lab --debug
```

```
...\TA_lab_indexes\local\indexes.conf [custom_lab]
...\TA_lab_indexes\local\indexes.conf coldPath = $SPLUNK_DB\custom_lab\colddb
...\system\default\indexes.conf       coldPath.maxDataSizeMB = 0
...\TA_lab_indexes\local\indexes.conf frozenTimePeriodInSecs = 2592000
...\TA_lab_indexes\local\indexes.conf homePath = $SPLUNK_DB\custom_lab\db
...\system\default\indexes.conf       homePath.maxDataSizeMB = 0
...\TA_lab_indexes\local\indexes.conf maxTotalDataSizeMB = 2048
...\TA_lab_indexes\local\indexes.conf thawedPath = $SPLUNK_DB\custom_lab\thaweddb
```

**Configuration layering:** parameters we set come from `TA_lab_indexes\local`; everything else is inherited from `system\default`. `btool --debug` shows the effective value and the file it came from.

Then: `splunk btool check` (syntax) → `splunk restart` (required for `indexes.conf` changes; Splunk Web and indexing pause for ~1–2 minutes).

## Verification after restart

```spl
| rest /services/data/indexes splunk_server=local
| search title=custom_lab OR title=test*
| table title, eai:acl.app, disabled, maxTotalDataSizeMB, frozenTimePeriodInSecs, homePath_expanded
```

| title | eai:acl.app | disabled | maxTotalDataSizeMB | frozenTimePeriodInSecs |
|---|---|---|---|---|
| custom_lab | TA_lab_indexes | 0 | 2048 | 2592000 |
| test | search | 0 | 512000 | 188697600 |
| testnazrin | search | 0 | 512000 | 188697600 |

## Open items

- [ ] Apply sensible limits to `test` / `testnazrin` (or migrate them into `TA_lab_indexes`)
