<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./plate-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./plate-light.svg" />
  <img src="./plate-dark.svg" width="100%" alt="soc-home-lab: a virtual SOC under a simulated attack. Suricata for intrusion detection, Wazuh for endpoint events, Splunk to search and correlate, then event analysis." />
</picture>

# soc-home-lab

SIEM log monitoring, simulated attacks, and incident response practice in a virtual lab.

I run a virtual SOC with a SIEM, Wazuh and Splunk, for log monitoring, simulate attacks against the
monitored hosts, and analyse the resulting security events as incident response practice. The lab also
covers intrusion detection (IDS) concepts with Suricata.

> [!NOTE]
> This README is reference material on the methodology: what a SOC lab builds, the generic data flow,
> techniques worth writing detections for, and the incident response phases. It is not a build
> specification, and no configuration files, detection rules, or attack scripts are published here.

> [!WARNING]
> A lab of this kind belongs on an isolated virtual network with no route to the host LAN and no
> route to the internet. Simulated brute force or credential access against a system you do not own
> and have no written authorisation to test is a criminal offence in most jurisdictions.

## What a SOC lab builds

The point of a home SOC is to practise recognising an intrusion from telemetry alone. The exercise is a
loop: run a known technique, read what the logs actually contain, then write the detection from that
observation rather than from a rule someone else published. That loop builds three things:

- Confidence that telemetry is arriving and that the fields needed for correlation survive collection.
- The habit of confirming an alert against raw events before drawing a conclusion.
- A sense of what normal looks like in the same log source, which is what makes a threshold defensible.

Using two SIEM platforms keeps the detection logic separable from the product implementing it. The
same technique described once as a Wazuh rule and once as a Splunk search shows which part of a
detection is the idea and which part is vendor syntax.

## Generic data flow

```mermaid
flowchart LR
  A["Attacker host"] -->|"simulated attack traffic"| E["Monitored endpoints and servers"]
  E -->|"agent or log forwarder"| S["SIEM: parsing, correlation, alerting"]
  S -->|"alerts and dashboards"| N["Analyst"]
  N -->|"rule and threshold tuning"| S
```

Two properties matter. First, the monitoring path should not share a segment with the attack path, so
simulated traffic cannot reach or tamper with the telemetry describing it. Second, an agent or forwarder
reporting healthy is not evidence of collection. Telemetry channels often have to be added to the
collection config explicitly, so a source is verified by the arrival of expected event IDs in the SIEM.

## Techniques worth building detections for

Reference list. Each row pairs a MITRE ATT&CK technique with the log source that evidences it and the
shape of the signal. Counts, windows, and allowlists are absent by design: they are properties of a
specific environment and have to be derived from its own baseline.

| Technique | ATT&CK ID | Log source | Signal |
|---|---|---|---|
| Brute Force: Password Guessing | T1110.001 | Linux authentication log | Repeated authentication failures against one account from one source, then a success from that source |
| Brute Force: Password Spraying | T1110.003 | Windows Security 4625 | One or few passwords tried across many distinct accounts, grouped by source rather than by account |
| Command and Scripting Interpreter: PowerShell | T1059.001 | Sysmon process creation, PowerShell script block logging | Encoded-command flags and base64 decoding in the command line, or download cradle patterns in the script block |
| Remote Services: Remote Desktop Protocol | T1021.001 | Windows Security 4624, logon type 10 | Interactive remote logon originating from a host not expected to initiate it |
| Valid Accounts: Local Accounts | T1078.003 | Windows Security 4624 and 4672 | Local account authenticating from a host it has no authentication history on, paired with special privileges assignment |
| Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder | T1547.001 | Sysmon registry value set | Write to a Run key by a process that is not a known installer |
| Scheduled Task/Job: Scheduled Task | T1053.005 | Windows Security 4698 | Task registration whose action points at a script, a signed binary used as a proxy, or a user-writable path |
| OS Credential Dumping: LSASS Memory | T1003.001 | Sysmon process access | Handle request to the LSASS process with access rights that permit reading memory |
| Network Service Discovery | T1046 | Host firewall logging forwarded to the SIEM | One source reaching many distinct destination ports over a short interval |

A detection is only meaningful once both numbers are known: whether it fires on the technique, and what
it fires on when nothing is happening. Matching on behaviour, a decode call or an access mask, survives
re-encoding of a payload; matching on a literal command-line string does not.

## Incident response phases

The four phases of NIST SP 800-61r2, and what each one consists of in a lab.

| Phase | In a lab context |
|---|---|
| Preparation | Asset inventory, a normal-hours log volume figure per source, a clean snapshot per host to reset to, agent health monitoring so a silent source is itself an alert, and written triage steps per detection |
| Detection and analysis | Confirm the alert against raw events, establish first and last observed activity, pivot on source address, account, and process ancestry to scope the affected hosts, then classify as true positive, benign, or rule defect. Each conclusion names the events it rests on |
| Containment, eradication, recovery | Isolate the affected host while leaving telemetry collection up, remove the persistence artefact identified in analysis, restore from the clean snapshot, then confirm the artefact does not return |
| Post-incident activity | Write the timeline, then answer two questions: what telemetry was missing, and which detection should have fired earlier. Rule changes go back in with the test case that motivated them |

Accurate time belongs in the preparation phase. Correlation across hosts is bounded by clock accuracy and
no rule tuning repairs a broken timeline, so pin hosts to one time source before generating events.

## Scope

Lab and reference material only. No production system, client environment, or third-party network is
involved, and nothing here is a walkthrough for attacking one.

Contact: [LinkedIn](https://www.linkedin.com/in/jihad-daab) · certifications on [Credly](https://www.credly.com/users/jihad-d)

Part of [github.com/erfzrezr](https://github.com/erfzrezr)
