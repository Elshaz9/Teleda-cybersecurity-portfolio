# SOC-001 – Investigation Evidence and GLPI Follow-up

## 1. Purpose

This document records the additional evidence collected during the SOC-001 investigation and the related GLPI ticketing work. It supplements the original report, [SOC-001: Suricata TCP SYN Port Scan Investigation](SOC-001-Suricata-Port-Scan.md).

The original SOC-001 report is kept separate and unchanged. This document provides an organised reference for the additional screenshots.

## 2. Investigation Summary

Suricata detected TCP SYN scanning activity from the Kali Linux lab machine (192.168.10.40) toward Server1 (192.168.10.10).

- Detection tool: Suricata 8.0.8
- Custom rule SID: 1000001
- Rule name: LOCAL Possible TCP SYN Port Scan from Kali to Server1
- MITRE ATT&CK mapping: T1046 – Network Service Discovery
- Related GLPI ticket: Ticket #3, TELEDA SOC - Possible TCP SYN Port Scan
- GLPI ticket status: Processing

The matching Suricata alert records were also reviewed in Splunk. The recorded count of 3,944 refers to matching alert records in the selected dataset, not 3,944 separate incidents.

## 3. Additional Screenshot Evidence

The following five screenshots are stored in the repository's `06-Evidence` folder. Select a filename to open its image.

| No. | Screenshot | Evidence purpose |
|---|---|---|
| 1 | [01-SOC-Alert-GLPI-Ticket-Details.png](../06-Evidence/01-SOC-Alert-GLPI-Ticket-Details.png) | Shows the GLPI SOC alert ticket details. |
| 2 | [02-SOC-Alert-Initial-Investigation-Followup.png](../06-Evidence/02-SOC-Alert-Initial-Investigation-Followup.png) | Shows the initial investigation follow-up recorded on the ticket. |
| 3 | [03-Suricata-SYN-Scan-Alert.png](../06-Evidence/03-Suricata-SYN-Scan-Alert.png) | Shows the Suricata SYN scan alert. |
| 4 | [04-Splunk-SOC-Alert-Search.png](../06-Evidence/04-Splunk-SOC-Alert-Search.png) | Shows the Splunk search used to review the SOC alert records. |
| 5 | [05-GLPI-SOC-Ticket-Assignment.png](../06-Evidence/05-GLPI-SOC-Ticket-Assignment.png) | Shows the GLPI ticket assignment information. |

## 4. GLPI Ticket Follow-up

The related GLPI ticket was used to record the initial triage activity. The follow-up noted that the Suricata alert reported possible TCP SYN scanning from Kali (192.168.10.40) toward Server1 (192.168.10.10), and that further review of event details and destination-host telemetry was required.

The ticket remained in Processing. This document does not claim that the investigation confirmed a compromise or that the ticket was resolved.

## 5. Evidence Notes

- The screenshots support the detection review and the ticket-management steps documented above.
- The alert count represents matching log records, not a count of distinct incidents.
- No conclusion about successful exploitation or host compromise is made here.
- Keep these additional screenshots separate from the original evidence image referenced in the original SOC-001 report.

## 6. Related Project

- Original investigation: [SOC-001 – Suricata TCP SYN Port Scan Investigation](SOC-001-Suricata-Port-Scan.md)
- Related IT support documentation: [IT-001 – GLPI Incident Ticket Management and Assignment](../04-IT-Support/IT-001-GLPI-Incident-Ticket-Management.md)
