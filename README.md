# Splunk Enterprise SOC Lab

Hands-on lab covering the full Splunk data pipeline — log collection, forwarding, parsing, index management, filtering/routing, SPL investigation and security detection engineering.

> All results in this repository are **actually verified** outputs from the lab environment. Sensitive values (hostnames, internal IPs, credentials) are masked.

## Architecture (current)

Single-instance (**consolidated**) Splunk Enterprise deployment. One Splunk Enterprise installation performs several logical roles:

```
┌───────────────────────────────────────────────┐
│ Host: Splunk Enterprise 10.6.1.1 (Windows 11) │
│  • Receiver        (planned: TCP 9997)        │
│  • Parsing         (props / transforms)       │
│  • Indexer         (indexes, storage)         │
│  • Search Head     (SPL, alerts, dashboards)  │
└───────────────────────────────────────────────┘
```

A Windows endpoint VM with Universal Forwarder + Sysmon is planned once the VM is operational. See [architecture/environment-assessment.md](architecture/environment-assessment.md) for the reasoning.

## Progress

### Phase A — Architecture & Data Pipeline
- [x] Step 1 — Environment discovery
- [x] Step 2 — Splunk Web & internal pipeline observation (`_internal`, `metrics.log`) — [data-pipeline.md](architecture/data-pipeline.md)

### Phase B — Universal Forwarder
- [ ] Blocked: Windows10 VM not booting (to be troubleshot)

### Phase C — Heavy Forwarder
- [ ] Documented as a logical role (separate instance not feasible on current resources)

### Phase D — Log Parsing
- [x] Steps 4–6 — Sample log, monitor input, event breaking & timestamps — [parsing/event-breaking-and-timestamps.md](parsing/event-breaking-and-timestamps.md)
- [x] Step 7 — Field extraction (search-time vs index-time, app scope) — [parsing/field-extraction.md](parsing/field-extraction.md)

### Phase E — Filtering & Routing
- [x] Step 8 — Filtering DEBUG events with nullQueue — [routing-filtering/routing.md](routing-filtering/routing.md)
- [x] Step 9 — Routing failed logins to `security_lab` (`_MetaData:Index`) — [routing-filtering/routing.md](routing-filtering/routing.md)

### Phase F — Index Management
- [x] Step 3 — Dedicated index app `TA_lab_indexes` + `custom_lab` (2 GB / 30 days) — [index-management.md](architecture/index-management.md)
- [ ] Limits for legacy indexes, more lab indexes

### Phase G — SPL & SOC Investigation
- [ ] Investigation queries

### Phase H — Security Monitoring
- [ ] Detections mapped to MITRE ATT&CK, alerts, dashboards

### Phase I — Troubleshooting
- [ ] btool, splunkd.log, metrics.log, network diagnostics

## Repository structure

```
architecture/        Environment assessment, architecture and data pipeline notes
configuration/       Sanitized .conf files used in the lab
parsing/             Event breaking, timestamp recognition, field extraction
routing-filtering/   Filtering and routing exercises
detections/          Detection logic and SPL
spl-queries/         Investigation queries
troubleshooting/     Problems met and how they were diagnosed
screenshots/         Verified evidence (sanitized)
```

## Security note

No credentials, `splunk.secret`, `passwd` files, tokens or internal network details are committed to this repository.
