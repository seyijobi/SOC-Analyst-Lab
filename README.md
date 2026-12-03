# SOC Analyst Lab

An isolated security monitoring pilot using Wazuh, Windows telemetry and OPNsense/Suricata.

## Work recorded
- Deployed a Docker-based Wazuh single-node stack on Ubuntu.
- Investigated Windows Sysmon events using Event Viewer.
- Tested a custom Suricata decoder using a synthetic alert.
- Observed successful pre-decoding and decoding, including extraction of alert severity, signature and signature ID.

## Investigation workflow
Identify alert source, inspect raw event, check decoded fields, correlate endpoint and network evidence, assess severity and document findings.

## Scope and limitations
Synthetic decoder testing does not prove live end-to-end detection. Full alert delivery, rule coverage and operational response remain to be evidenced. No production logs or sensitive infrastructure details are published.
