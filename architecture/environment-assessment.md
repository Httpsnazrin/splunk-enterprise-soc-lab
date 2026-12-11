# Phase A — Step 1: Environment Discovery

**Objective:** Inspect the existing environment with read-only commands before changing anything.

**Status:** ✅ Completed (2026-12-11)

## 1. Host

| Item | Command | Verified result |
|---|---|---|
| OS | `Get-CimInstance Win32_OperatingSystem` | Windows 11 Enterprise, build 10.0.26300, 64-bit |
| CPU | `Get-CimInstance Win32_Processor` | Intel Core i5-1135G7 — 4 cores / 8 threads |
| RAM | `Get-Counter '\Memory\Available MBytes'` | 15.7 GB total, ~3.9 GB available |
| Disk | `Get-PSDrive -PSProvider FileSystem` | C: ~36 GB free (other drives are not used for the lab) |

## 2. Splunk Enterprise

| Item | Command | Verified result |
|---|---|---|
| Service | `Get-Service *splunk*` | `Splunkd` — Running, Automatic |
| Install path (`$SPLUNK_HOME`) | `Get-CimInstance Win32_Service -Filter "Name='Splunkd'"` | `C:\Program Files\Splunk` |
| Product / version | `splunk.exe version` | **Splunk 10.6.1.1** (Enterprise) |
| Listening ports | `Get-NetTCPConnection -State Listen` | 8000 (Splunk Web), 8089 (management) on `0.0.0.0` |
| Receiving port 9997 | same | ❌ **Not listening** |

### Effective receiving configuration

```powershell
& "C:\Program Files\Splunk\bin\splunk.exe" btool inputs list splunktcp --debug
```

Only the generic `[splunktcp]` stanza from `etc\system\default\inputs.conf` exists. No `[splunktcp://9997]` stanza → receiving has never been enabled.

Note from the default stanza:

```
route = has_key:_replicationBucketUUID:replicationQueue;has_key:_dstrx:typingQueue;has_key:_linebreaker:rulesetQueue;absent_key:_linebreaker:parsingQueue
```

Data that was already parsed upstream (e.g. by a Heavy Forwarder, carries `_linebreaker`) skips the `parsingQueue`; unparsed data (e.g. from a Universal Forwarder) goes through it.

### Existing indexes

```powershell
& "C:\Program Files\Splunk\bin\splunk.exe" btool indexes list --debug | Select-String '\]\s*$'
```

| Index | Defined in |
|---|---|
| `_internal`, `_audit`, `_introspection`, `_metrics`, `main`, `summary`, … | `etc\system\default\indexes.conf` |
| `_dsappevent`, `_dsclient`, `_dsphonehome` | `etc\apps\SplunkDeploymentServerConfig\default\indexes.conf` |
| `test`, `testnazrin` | `etc\apps\search\local\indexes.conf` (created via Splunk Web) |

## 3. VirtualBox VMs

| VM | Guest OS | RAM | vCPU | State |
|---|---|---|---|---|
| Windows10 | Windows 10 x64 | 4 GB | 2 | Not booting (stuck at boot logo) |
| Splunk | Ubuntu 22.10 (EOL) | 4 GB | 1 | Powered off |
| ADDC | Windows Server 2022 | 2 GB | 1 | Powered off |
| KaliLinux | Debian 13 | 4 GB | 4 | Powered off |
| RHEL | Red Hat | 4 GB | 1 | Powered off |

Windows10 network: `nic1 = nat` only. In VirtualBox NAT the host is reachable from the guest at `10.0.2.2`.

## 4. Findings and decisions

1. **Permissions:** `C:\Program Files\Splunk` is restricted to Administrators/SYSTEM. All Splunk CLI work needs an elevated PowerShell.
2. **Receiving not configured:** port 9997 must be enabled before any forwarder can send data.
3. **Exposure:** Splunk Web and the management port listen on all interfaces (`0.0.0.0`). To be reviewed for the lab.
4. **Corporate endpoint:** an EDR agent is present on the host. No Sysmon, attack simulation or Security log collection on the host — those belong in an isolated VM.
5. **Resources:** ~3.9 GB available RAM is not enough for separate HF + indexer instances.
6. **Elevation pitfall:** starting a VM from an elevated shell runs VirtualBox (`VBoxSVC`) elevated. VMs should be started from a normal (non-admin) VirtualBox Manager.

### Architecture decision

**Consolidated single instance** on the host (Receiver + Parsing + Indexer + Search Head).
The Heavy Forwarder is taught as a *logical role*: a Heavy Forwarder is a full Splunk Enterprise instance configured to parse and forward. The same `props.conf` / `transforms.conf` work is done on this instance; the UF → HF → Indexer chain is documented.

## 5. Open items

- [ ] Troubleshoot Windows10 VM boot (check VBS/Hyper-V, RAM, restart host)
- [ ] Enable receiving on 9997 (Phase B)
- [ ] Move custom indexes to a dedicated app (Phase F)
