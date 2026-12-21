# SOC-001 – Investigation Evidence and GLPI Follow-up

## 1. Purpose

This document records the additional investigation and ticket-management evidence collected for SOC-001. It supplements the original SOC-001 report; it does not replace or rewrite that report.

The investigation concerns a Suricata alert for possible TCP SYN scanning from Kali Linux to Server1 in the TELEDA lab.

## 2. Alert Summary

| Field | Details |
|---|---|
| Detection source | Suricata 8.0.8 |
| Signature ID | 1000001 |
| Signature | LOCAL Possible TCP SYN Port Scan from Kali to Server1 |
| Source system | Kali Linux |
| Source IP | 192.168.10.40 |
| Destination system | Server1 |
| Destination IP | 192.168.10.10 |
| Protocol | TCP |
| Severity | 2 – Medium |
| MITRE ATT&CK mapping | T1046 – Network Service Discovery |

Suricata recorded matching alerts in its EVE JSON log. A filtered export for 16 November 2026 contained 3,944 matching alert records. This is a count of alert records in the filtered dataset, not a count of separate incidents or proof of 3,944 successful connections.

## 3. Splunk Review

The filtered SOC-001 dataset was reviewed in Splunk. The search returned 3,944 matching records, with the first and last event timestamps shown as:

- First observed event: 16 November 2026, 23:23:02.035594
- Last observed event: 16 November 2026, 23:23:34.122017

These timestamps describe the matching records returned by the search. They do not, by themselves, establish that a service was accessed or that the target was compromised.

## 4. GLPI Incident Ticket

The alert was documented in GLPI to demonstrate the incident-management workflow.

| Field | Details |
|---|---|
| Ticket ID | 3 |
| Ticket title | TELEDA SOC - Possible TCP SYN Port Scan |
| Entity | TELEDA Enterprise |
| Type | Incident |
| Category | Network |
| Priority | High |
| Status | Processing |
| Assigned to | it.support |
| Requester | splunk.integration |

The ticket follow-up recorded that initial triage had started and that the Suricata alert was being reviewed. Further review of event details and destination-host telemetry was identified as necessary before deciding whether the activity was expected or unauthorized.

The ticket remained in **Processing**. It was not documented as resolved or closed.

## 5. Investigation Notes

- The alert identified Kali (192.168.10.40) as the source and Server1 (192.168.10.10) as the destination.
- The observed scanning behaviour is mapped to MITRE ATT&CK T1046, Network Service Discovery.
- The Splunk result count represents matching alert records, not separate incidents.
- The available evidence documents the network alert and the associated ticket workflow.
- This evidence does not establish successful exploitation, compromise of Server1, or successful access to a discovered service.

## 6. Evidence Screenshots

The following screenshots were captured during the SOC-001 investigation and GLPI follow-up. Store the image files in the repository's `06-Evidence` folder using these filenames, then verify that each file is present before treating its link as available.

| Screenshot | Filename | What it demonstrates |
|---|---|---|
| 1 | `01-SOC-Alert-GLPI-Ticket-Details.png` | GLPI ticket details for the SOC alert |
| 2 | `02-SOC-Alert-Initial-Investigation-Followup.png` | Initial investigation follow-up recorded on the ticket |
| 3 | `03-Suricata-SYN-Scan-Alert.png` | Suricata alert details for the suspected SYN scan |
| 4 | `04-Splunk-SOC-Alert-Search.png` | Splunk search results for the filtered SOC-001 alert data |
| 5 | `05-GLPI-SOC-Ticket-Assignment.png` | GLPI ticket assignment to the support team |

## 7. Relationship to Other Portfolio Work

- **SOC-001 – Suricata TCP SYN Port Scan Investigation:** the original security investigation report.
- **IT-001 – GLPI Incident Ticket Management and Assignment:** the IT Support document describing the ticket-management workflow.

This document connects the additional investigation evidence to the original SOC-001 case without duplicating the IT-001 ticket-management write-up.
