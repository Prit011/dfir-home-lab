# Lab 02: Live Windows Host Triage - IR-2026-12-001

- **Case ID:** `IR-2026-12-001`
- **Scope:** Live Windows host triage baseline (not a full forensic disk image)
- **Raw Evidence Location:** Stored offline outside this repository; hashes and metadata tracked in [evidence-register.md](./evidence-register.md).

## 1. Objective
Collect a repeatable baseline of host state, active processes, network sockets, persistence mechanisms, and Windows Event Logs without exposing raw system exports or personal identifiers.

## 2. Collection & Methodology
All nine baseline artifacts (`E-001` through `E-009`) were collected locally using PowerShell and `wevtutil`:
- **System & Accounts:** `E-001` (`systeminfo.txt`), `E-002` (`local_users.txt`)
- **Execution & Network:** `E-003` (`processes.csv`), `E-004` (`tcp_connections.csv`)
- **Persistence:** `E-005` (`startup_entries.csv`), `E-006` (`scheduled_tasks.csv`)
- **Event Logs:** `E-007` (`System.evtx`), `E-008` (`Security.evtx`), `E-009` (`PowerShell.evtx`)

Timestamps were normalized to UTC and file integrity was tracked via SHA-256 in the Evidence Register.

## 3. Sanitized Findings Summary
| Area | Evidence Ref | Review Focus | Result |
|---|---|---|---|
| Host & Accounts | `E-001`, `E-002` | OS baseline and local user accounts | Reviewed; baseline documented locally |
| Processes & Network | `E-003`, `E-004` | Active binaries, parent-child links, and outbound TCP sockets | No unauthorized anomalies identified in baseline review |
| Persistence | `E-005`, `E-006` | Startup entries and scheduled tasks | Reviewed; benign OEM/system items separated from threats |
| Event Logs | `E-007`-`E-009` | System, Security/auth, and PowerShell execution events | Reviewed; no confirmed compromise indicators |

## 4. Limitations & Notes
- This is a **live triage collection** only; conclusions about full system compromise cannot be drawn from these baseline artifacts alone.
- All hostnames, local usernames, file paths, and IP addresses have been scrubbed prior to publication.
