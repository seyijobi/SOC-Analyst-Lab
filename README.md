# SOC Analyst Lab

An isolated security monitoring pilot using Wazuh, Windows telemetry, OPNsense/Suricata and Zeek.

## Development record

The [SOC pilot development log](docs/soc-development-log.md) covers the architecture, approval boundaries, build sessions, test evidence, configuration fixes and remaining work through **11 December 2026**.

## Verified work

- Deployed Docker-based Wazuh manager, indexer and dashboard on Ubuntu. Verified current manager alerts in the dashboard.
- Investigated Windows Sysmon events in Event Viewer. Enrolled a pilot Wazuh agent and verified a controlled Windows Security event and a file integrity alert.
- Verified live Suricata alert delivery from the isolated test network and a synthetic ET Open event through the OPNsense relay.
- Verified delivery and indexing of an offline Zeek sample after resolving a field mapping conflict.
- Reviewed invalid-user SSH alerts and distinguished them from a confirmed administrator login.
- Verified off-server backup restores and checked the latest scheduled job exit.

## Investigation workflow

Identify the alert source, inspect the raw event and decoded fields, compare evidence across the available sources, assess impact and document the result.

## Current scope

Suricata runs in alert-only mode on an isolated test segment. Continuous Zeek forwarding, wider endpoint enrolment and operational response testing remain open. The repository contains redacted summaries of pilot evidence.
