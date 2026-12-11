# Cezart SOC pilot development log

Record through **11 December 2026**. This is a redacted engineering record of the pilot sessions, observed results, troubleshooting and remaining work.

## 1. Scope and operating decisions

- Single-site internal pilot, one operator, 10 hours per week and a 6 pm UK review time. Planning scope was 5–10 computers with possible mobile enrolment. The initial inventory recorded six assets. Mobile enrolment remains open.
- Hosting and backup budget cap increased to £80 per month. Ubuntu 24.04 LTS VPS memory increased to 12 GB. Confirm actual recurring cost, measured bandwidth and backup escalation contact.
- Approved endpoint and server event logging. Later approvals cover alert-only Suricata inspection and Zeek connection metadata on the isolated test segment. Saved packet captures, packet payload storage, staff monitoring, vulnerability scanning and automated blocking remain deferred. Management and production traffic are outside the IDS test scope.
- The project checklist records **25 of 71 complete (35.2%)**. The verified SSH journal pipeline closed **6.2**. The isolated Authentik database restore closed **9.7**, and successful collection of host metrics closed **6.1**. The successful 11 Dec sample restore added evidence to step **2.8**, which was already complete for the pilot. Live Suricata delivery and the synthetic ET Open relay test passed. Continuous Zeek forwarding and live Zeek dashboard verification remain open.
- December checkpoint work was limited to the VPS and dashboard while additional hardware was pending for the local Windows lab.

## 2. Architecture

```mermaid
flowchart LR
    K["Kali test VM"] -->|Isolated VMware test segment| O["OPNsense + Suricata IDS"]
    O -->|Firewall logs and Suricata EVE syslog| R["Windows SSH relay"]
    R --> M["Wazuh manager"]
    U["VPS SSH, Authentik and backup events"] -->|Local rsyslog| M
    W["Windows endpoint agent"] -->|Pilot SSH tunnel| M
    M -->|Filebeat| I["Wazuh indexer"]
    I --> D["Wazuh dashboard"]
```

- Separate host-only management and IDS test networks. The temporary NAT uplink was used to fetch IDS rules, then removed from the default routing path. Management access was checked afterwards.
- Wazuh single-node deployment uses Docker Compose. Manager, indexer and dashboard are separate containers. Dashboard access uses a local SSH forward. Syslog enters through a loopback-bound VPS listener. The Windows relay must be running for local firewall and Suricata forwarding.
- Authentik provides pilot identity and TOTP MFA. Caddy terminates public HTTPS for the verified Authentik readiness endpoint. SSO integration with other applications is a separate task.
- Restic writes off-server backups to Backblaze B2. A systemd timer starts the backup and a service hook reports the outcome to Wazuh through rsyslog.

## 3. Session record

| Date | Work and evidence | Open items |
| --- | --- | --- |
| 26 Nov | Confirmed pilot scope, approval boundaries, operator hours, budget and asset baseline. Patched the VPS, verified key-based admin SSH and the effective root/password login restrictions, checked DNS and clock sync, and confirmed the memory upgrade. | Confirm mobile enrolment, measured bandwidth and escalation cover. |
| 26 Nov | Ran a Docker test container and connected Portainer to its local environment. Recovered from the first-run Portainer setup timeout/403 and verified dashboard access. Verified Authentik readiness, admin access and TOTP sign-in. | Verify application-specific SSO integrations as they are deployed. |
| 26 Nov | Verified OPNsense management access and local firewall logging. Verified Restic test-file restore and Authentik PostgreSQL archive restore from B2. Confirmed a scheduled backup covering Authentik and SSH hardening configuration. | Maintain tested restore coverage as services are added. |
| 26–27 Nov | Brought up Wazuh manager, indexer and dashboard. Resolved startup failures involving permissions on mounted indexer/dashboard files and verified dashboard sign-in with the rotated admin password. | Continue periodic health and ingestion checks. |
| 27 Nov | Enrolled a pilot Windows endpoint. Resolved MSI error 1925 by running the install from elevated PowerShell. Verified the running service, active manager enrolment and one Wazuh alert for a controlled Windows Security event **4625**. Verified a normal HTTPS firewall event through the Windows relay and retired the temporary firewall test rule. | Replace the pilot tunnels with a persistent approved connection before wider enrolment. |
| 1–2 Dec | Recorded GLPI as the planned IT asset and support-ticket tool. Verified Caddy HTTP-to-HTTPS redirect and trusted HTTPS readiness response. Confirmed Wazuh received VPS SSH, Authentik sign-in and scheduled backup outcomes. The Authentik test matched rule **110552**. | Email and additional cloud audit sources deferred. The backup failure test was completed on 11 Dec. |
| 2 Dec | Configured real-time Wazuh file integrity monitoring for a dedicated Windows test folder and verified a file-creation alert. | Vulnerability detection and paid EDR deferred. |
| 2 Dec | Separated OPNsense management and test interfaces. Verified an ICMP alert in Suricata; earlier UDP/53 alerts were separate traffic. Used a temporary NAT interface to update ET Open and confirmed five enabled alert signatures, **2404300–2404304**. Verified the default IPv4 route was removed and management access still worked. | Dedicated mirror/SPAN or tap deferred. Continue alert-only tuning after live sensor coverage is established. |
| 2 Dec | Verified a Zeek offline sample through the live Wazuh receiver, fixed an index mapping conflict, and verified the corrected source field in the dashboard. Retired the temporary Zeek rule and verified manager recovery. | Continuous Zeek forwarding and live dashboard visibility pending a dedicated sensor. |
| 2 Dec | Configured Suricata EVE as a separate OPNsense remote syslog target. Verified Windows relay listener and OPNsense TCP connection. Added and tested the custom decoder and Wazuh rules **110561** and **110562**. Verified a live lab alert and a synthetic ET Open event in Wazuh. | Review sensor and relay availability during IDS tuning. |
| 11 Dec | Verified all three Wazuh containers were up. Matched two manager **5710** invalid-user records at **15:49:29 UTC** to the dashboard. Verified the operator’s **5715** public-key login and reviewed invalid-user events from two sources. Successfully queried the dashboard by rule ID, IP and date range. | No indexed SSH authentication-success matches from either failed source in the reviewed windows. The conclusion is limited to those sources, rules and windows. |
| 11 Dec | Latest scheduled backup service reported **success**, exit status **0**, and ran **03:30:00–03:30:21 GMT**. The job journal reported `snapshot de3f86a4 saved`. | Sample restore passed on 11 Dec. Restic recovered the SSH hardening configuration (102 bytes) into a private temporary directory. `cmp` confirmed a byte-for-byte match with the live file. Test scope was one configuration file. A separate metadata check confirmed `root:root` ownership, mode `0700` on the backup credential directory and mode `0600` on the Restic password file. A follow-up metadata check confirmed `root:root` ownership, mode `0600` on the B2 environment file and mode `0750` on the backup executable. |
| 11 Dec | In `wazuh-logtest`, synthetic backup results matched success rule **110554** (level 3) and failure rule **110555** (level 7). One synthetic failure message sent through local syslog was visible in Wazuh Threat Hunting at **16:42:44.619 UTC**. The expanded alert showed the backup program tag, `result=exit-code`, rule **110555** and level **7**. | This test verified the path from syslog to the dashboard. It did not exercise a real Restic failure or the service hook’s failure branch. |
| 11 Dec | A temporary systemd service using a copy of the backup service’s `ExecStopPost` hook intentionally exited with status **1**. Systemd returned **`Result=exit-code`**. The Wazuh manager alert log recorded a new **110555** event at **16:54:45.175 UTC**, with level **7** and `result=exit-code`. | Wazuh Threat Hunting showed two level-7 alerts for rule **110555**. The controlled service test appeared at **16:54:45 UTC** and the manual syslog test at **16:42:44 UTC**. |

## 4. Troubleshooting and root causes

| Symptom | Diagnosis and response | Verification |
| --- | --- | --- |
| Dashboard tunnel refused connections | The local tunnel can be unavailable independently of Wazuh. When the dashboard/indexer containers repeatedly restarted, their logs showed permission errors on mounted configuration files. Restored service access and checked the configured loopback ports. | All three containers up and dashboard search returned manager events on 11 Dec. |
| Windows Wazuh agent service was missing after installing | MSI log identified error 1925. Used an elevated PowerShell installer process and verified exit code 0. Subsequent enrolment and the Windows alert were checked in the manager. | Active agent and one deliberate Windows 4625 event matched. |
| OPNsense dashboard unreachable from Windows | Checked VMware network assignment and management addressing. Restored access via the host-only management segment. | HTTPS reachable and LAN entries visible in OPNsense Live View. |
| Duplicate secure receiver blocks or invalid Compose override | Wazuh validation rejected duplicate secure receivers. Kept one secure agent receiver and a distinct local TCP syslog receiver. Corrected the Compose YAML placement before recreating the manager. | Compose validation and loopback port check passed. |
| rsyslog rejected the backup-status filter | The end-of-line dollar sign required appropriate quoting or escaping in the rsyslog configuration. Validated the configuration before applying the fix. | Backup outcome reached Wazuh. A synthetic failure reached the dashboard on 11 Dec. |
| Zeek package would not install on Kali | APT selected an obsolete package incompatible with the host's libc version. Used the official Zeek container on Ubuntu for an offline test. Zeek reported **9.0.1** and produced two `conn.log` records from its public sample trace. | Offline JSON decoded in Wazuh. A separate live sensor is still needed. |
| Tagged Zeek events decoded as raw input but failed with a syslog header | The predecoder recognised `cezart-zeek`, but the JSON decoder did not match the tagged message. Added a tag-specific decoder and a temporary marker-gated level-3 rule **110560**. | Phases 2 and 3 passed in logtest, then a live syslog send wrote an alert to the manager. |
| Zeek alert in manager log, zero dashboard hits | Filebeat reported HTTP 400. Zeek’s dotted `id.*` keys produced an object at `data.id`, already mapped as a keyword. Renamed the four endpoint keys and put the fields under `cezart_zeek`. | The new **110560** alert was indexed. The expanded document contained `data.cezart_zeek.orig_h`. The test rule was archived and the manager returned to running. |
| Suricata alerts visible in OPNsense only | Enabled EVE output, added a Suricata-specific remote target, restored the Windows relay and confirmed source connection. Wazuh pre-decoded the `suricata` tag but needed a JSON decoder for that tag and a rule to create an alert. | Ruleset tests passed. Live isolated DNS alerts appeared under **110561** and expanded dashboard details showed source, destination and port. |
| Search for the bare Suricata signature ID returned zero results | The expanded indexed lab event stored the large SID as **4294967294.000000**. Used the Wazuh rule ID to locate records. Also cleared conflicting severity filters and corrected an accidentally zero-width time range. | Corrected searches found the historical rows. After disabling the lab signature, a five-minute window showed no new **110561** alerts. |
| ET Open relay test produced zero hits initially | The console JSON was missing quotes around the signature key and the dashboard was still searching the lab rule **110561**. Corrected the JSON and searched **110562**. | The indexed synthetic event contained signature **2404300**, the test marker and Wazuh alert level 3. |

## 5. Repeatable checks

| Check | Evidence to capture | Interpretation |
| --- | --- | --- |
| Wazuh container health | On VPS, Compose status for manager, indexer and dashboard. After a manager restart, wait for `wazuh-remoted` and `wazuh-analysisd`. | Confirms component readiness. |
| Log delivery | Match event time and rule ID from manager alert log to Threat Hunting Events. Expand one document and verify its decoded fields. | Confirms the manager, indexer and dashboard path worked for that event. |
| SSH triage | For **5710**, capture invalid user, source and time. Search **5715** with the same source and date range. Compare successful admin events with the operator’s session and public-key authentication. | Report the result for the searched window. Two log records can describe one connection. GeoIP gives an approximate IP location. |
| IDS tuning | Keep the isolated interface and IDS mode. Record enabled signatures, representative alert fields, noise and any rule adjustments. | Confirm false positives and intended allow/block behaviour before seeking approval for IPS. |
| Backup verification | Check the scheduled unit exit status, then look for a saved snapshot in the job journal. Record a separate restore check and its result. | Service exit, snapshot evidence and restore evidence each answer a different question. |

### Reconnect the Windows endpoint

1. On the Windows endpoint, check `Get-Service -Name WazuhSvc`. Look for `Running`.
2. In PowerShell, start the local port forward. Replace both placeholders with the approved SSH key path and SOC VPS hostname. Keep this window open.

   ```powershell
   ssh -N -o ExitOnForwardFailure=yes -i 'PATH_TO_SOC_SSH_KEY' -L 127.0.0.1:1514:127.0.0.1:1514 socadmin@SOC_VPS_HOST
   ```

3. In a separate session on the SOC VPS, run `/var/ossec/bin/agent_control -l` inside the manager container. Confirm agent `001` shows `Active`.
4. If SSH returns `Permission denied (publickey)`, verify the destination and the key path against the known working admin login. If the agent log shows `Connection refused` on `127.0.0.1:1514`, verify the local tunnel is running.

### Step 9.1 · Wider SOC test plan for review

| Test | Pass condition and evidence | Latest result |
| --- | --- | --- |
| Windows endpoint to Wazuh | A labelled Windows test event appears in Wazuh Discover under the expected agent. Record event ID, agent ID, timestamp and matching alert. | Passed on DIAMOND (`001`), event `901`. Further enrolment waits for lab hardware. |
| VPS SSH and Authentik sign-in | Match an approved operator sign-in to the corresponding alert for each source. Record the timestamp and rule ID. | SSH success `5715` and Authentik sign-in `110552` verified. |
| Backup failure delivery | A disposable test service exercises the backup reporting hook and the expected alert appears in Wazuh. Record the test time and rule ID. | Passed with rule `110555`. |
| Backup recovery | Restic recovers the selected files and an isolated PostgreSQL restore completes. Record snapshot ID, table count and what the timing includes. | Passed under 9.7. Recovered 230 public tables in 15 seconds of PostgreSQL restore time. |
| Suricata relay | An alert from the approved isolated segment reaches Wazuh. Match the sensor and dashboard records using their timestamp and rule ID. | Live lab delivery passed. Stable relay coverage and tuning remain open. |
| Live Zeek metadata | A live connection record from the approved isolated segment reaches Wazuh with the expected source and destination fields. | Offline sample passed. Live verification waits for lab hardware. |
| Alert to case and notification | A selected test alert reaches the dashboard, creates a case and delivers a notification to the intended recipient. Record the alert and case identifiers and the delivery time. | Pending until case management and notification integrations are ready. |

For each run, record the date and time zone, source, expected result, actual result and a redacted evidence reference. If an event is missing, check source generation, manager receipt and dashboard indexing in that order before rerunning it. Staff monitoring, saved packet capture, vulnerability scanning and automatic blocking remain outside the current approval.

### Backup recovery procedure

1. Select a Backblaze B2 snapshot that contains the Authentik database archive and SSH configuration sample. Record the snapshot ID and timestamp.
2. Restore the selected files to a restricted staging directory. Confirm that the SSH sample is readable and verify its integrity against a recorded checksum if one is available.
3. Restore the database archive to an isolated PostgreSQL test database. Verify that the restore completes and a read-only query returns expected schema or table information. Keep the production database outside the exercise.
4. Record the outcome and elapsed restore time. Save redacted verification output and capture any failure before retrying.

The SSH configuration sample was recovered and checked separately. The 11 December database exercise under **9.7** used snapshot `de3f86a4`. Restic extracted a 9,652,496-byte archive, `pg_restore --list` read the table of contents, and the operator reported a successful restore to an isolated, network-disabled PostgreSQL container. A read-only query found **230 public tables**. PostgreSQL restore time was **15 seconds**, excluding archive retrieval and container startup. Authentik sign-in and a full service restart were outside the exercise.

## 6. Backlog and evidence boundaries

- [x] **9.7 · Backup restore test passed.** Verified the SSH configuration sample and restored the Authentik database archive into isolated PostgreSQL.
- [x] Recovery test cleanup confirmed. The operator’s Docker listing showed only the healthy live PostgreSQL container for that image, and the operator confirmed removing the local staged Authentik archive and its staging directories.

- [x] Confirm the 11 Dec snapshot in the backup journal.
- [x] **2.8** SOC backups configured and test-restored. The operator signed off the verified sample restore on 11 Dec.
- [x] A transient systemd 255 service used an encrypted Restic credential to open the 11 Dec snapshot and list the test file. The service exited with status `0`. TPM support was partial, so the test used the host key. Systemd reported that the key resides on unencrypted media. Restic reported an unavailable local cache and completed the listing.
- [x] Confirmed off-VPS access to the private B2 bucket. The operator found the Restic `config` object and `snapshots/` in the Backblaze file browser.
- [x] The operator confirmed saving the Restic repository password outside the VPS for recovery.
- [ ] Deferred at the operator’s request. Keep the scheduled backup on its root-only password file. The optional encrypted credential passed a transient test. The host key resides on unencrypted media.
- [x] Verify a synthetic backup failure reaches the Wazuh dashboard.
- [x] Verify the temporary systemd service returns the expected failure status.
- [x] Verify the controlled service failure produced a Wazuh manager alert.
- [x] Verify dashboard visibility for the controlled failure event at 16:54:45.175 UTC.
- [ ] Deploy the dedicated Zeek sensor when hardware is available. Verify continuous metadata delivery and indexed dashboard visibility on the approved test segment.
- [ ] Verify stable relay coverage and complete IDS tuning observations. Inline prevention needs separate approval and a documented rollback.
- [x] Wazuh agent inventory checked on 11 Dec. The manager was `Active/Local` and the only enrolled Windows endpoint was `Disconnected`. The endpoint last checked in on 2 Dec 2026 at 15:45:40 UTC.
- [x] Restored connectivity to the enrolled Windows endpoint on 11 Dec. The service was running, the local agent log reported a refused connection to loopback TCP port 1514, and the first SSH attempt to the VPS failed public-key authentication. The tunnel authenticated with the approved SOC SSH key, and the manager then showed agent `001` as `Active`. The operator signed off the reconnect check.
- [x] Verified Windows event delivery on 11 Dec. The operator created Application event `901` with source `EventCreate` on DIAMOND and found the matching test message in Wazuh Discover for agent `001`. The first local attempt required administrator privileges.
- [x] Post-restart connection check passed on 11 Dec. The operator reported that the Wazuh dashboard showed DIAMOND (`001`) as `Active` after reopening the SSH tunnel.
- [ ] Endpoint enrolment is deferred until the computer is ready. The operator confirmed that lab VMs and Hyper-V are currently unavailable. Confirm mobile scope before enrolment.
- [x] **6.1 · Prometheus and Node Exporter reporting.** The Docker Compose deployment uses `~/soc/monitoring`, a persistent Prometheus data volume and a 30-second scrape interval. Both services were configured to use localhost. Prometheus reported `up 1` for Node Exporter and `node_memory_MemAvailable_bytes 8044339200` (7.49 GiB).
- [x] **Grafana startup and Prometheus data source verified.** Grafana 13.4.0 reported `database: ok`; the operator signed in via the SSH tunnel and Grafana Explore graphed `up{job="node_exporter"}` at `1`. Grafana is configured to listen on localhost.
- [ ] **6.3** Configure the Grafana proxy and single sign-on.
- [x] **6.5 · VPS health dashboard portion complete.** The operator confirmed the Grafana import and panel check for CPU, RAM and root filesystem usage. The importable source is at `grafana/vps-health.json`.
- [x] **6.2 · Loki and log shipping verified.** Loki 3.7.11 was configured for localhost and seven-day retention. Grafana Alloy 1.21.2 reads only `ssh.service` journal entries and forwards them to Loki. An aggregate query returned **72 SSH entries in the last hour**.
- [x] **6.4 · Loki data source verified.** Grafana Explore returned a time series for the rolling one-hour SSH journal count. This verifies the Grafana-to-Loki query for the approved source.
- [x] **6.4 · Wazuh, Prometheus and Loki verified in Grafana (11 Dec 2026).** The operator fixed a TLS CA PEM parsing error by copying the complete public Wazuh root CA into Grafana and keeping certificate verification enabled. The read-only OpenSearch source passed the test for `wazuh-alerts-*` and `timestamp`. In Explore, a Lucene `*` query over the last 24 hours returned a Count graph and one-minute buckets grouped by `timestamp`, including counts of 3 at 22:17 and 1 at 22:18 on 10 Dec as displayed. The operator supplied two screenshots and confirmed the result.
- [x] **6.5 · Wazuh alerts over time panel verified (11 Dec 2026).** The operator saved the Wazuh Count query as a time-series panel on the SOC Overview dashboard. The supplied screenshot showed a populated chart with the last 24 hours selected. The operator subsequently confirmed the requested panel rename.
- [x] **6.5 · Wazuh alerts by severity verified (11 Dec 2026).** The operator duplicated the alert volume panel and grouped counts by `rule.level` followed by a date histogram on `timestamp`. A screenshot of the dashboard copy showed levels 3, 4, 5, 7, 8, 9 and 10 over 24 hours. The operator confirmed restoring all severity series after isolating level 5.
- [x] **6.5 · Top alert source IPs verified (11 Dec 2026).** In Grafana the operator switched the duplicated panel to Table, grouped by `data.srcip` using Terms, set Top 10 by Doc Count and removed the date histogram. The first saved view still showed severity time buckets. After refreshing, the table showed one row per source IP and descending counts for the last 24 hours, beginning 110, 88, 77 and 66. The operator confirmed the result. Next: chart indexed Suricata alerts.
- [ ] Additional Grafana dashboards, Uptime Kuma, case management, response automation and additional approved sources remain open.
- [ ] Keep review hours, escalation contacts, recovery checks and the operational handover current.

Evidence for the session record includes the operator’s console output, dashboard screenshots and the pilot decision log. The repository uses redacted summaries of that evidence. Credentials, key material, public host details, source IPs, raw production logs and client information belong in approved private records.
