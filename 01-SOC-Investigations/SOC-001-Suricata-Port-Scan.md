# SOC-001 – Suricata TCP SYN Port Scan Investigation

## 1. Overview

This investigation documents a suspected TCP SYN port scan detected in the TELEDA lab. The traffic originated from the Kali test machine and was directed at Server1.

Suricata generated an alert using a custom local rule:

- **Alert:** LOCAL Possible TCP SYN Port Scan from Kali to Server1
- **Signature ID:** 1000001
- **Source:** Kali – 192.168.10.40
- **Destination:** Server1 – 192.168.10.10
- **Protocol:** TCP
- **Severity:** 2 (Medium)
- **Category:** Attempted Information Leak
- **Detection source:** Suricata EVE JSON log (`eve.json`)

The activity was part of a controlled lab exercise.

## 2. Objective

The objectives were to:

- Review the Suricata alert and identify the source and destination systems.
- Examine the related network alert records.
- Review the recovered alert data in Splunk.
- Record the incident in GLPI and document the initial handling.
- Assess what the available evidence supports and identify any follow-up checks.

## 3. Lab Environment

| Component | Role | Address / Details |
|---|---|---|
| Kali Linux | Test source / attacker machine | 192.168.10.40 |
| Server1 | Target Windows Server | 192.168.10.10 |
| UbuntuSuricata | Network monitoring sensor | 192.168.10.50 |
| Suricata | Network intrusion detection | Version 8.0.8 |
| Splunk Enterprise | Search and review of forwarded event data | 192.168.10.60 |
| GLPI | Incident ticket management | Ticket #3 |

## 4. Detection and Initial Triage

Suricata recorded an alert matching the custom rule SID 1000001. The alert identified TCP SYN scanning activity from Kali (192.168.10.40) toward Server1 (192.168.10.10).

The alert was recorded in the sensor's EVE JSON log. The severity was 2 (Medium), and the event category was Attempted Information Leak. The alert indicated that the traffic was allowed; it did not, by itself, establish that a service was compromised.

## 5. Splunk Review

During the investigation, I recovered and reviewed the matching Suricata alert records for the selected date, 16 November 2026.

The recovered file was:

`/tmp/soc001-2026-11-16.json`

The Splunk search returned:

| Review item | Result |
|---|---|
| Matching alert records | 3,944 |
| First recorded event | 16 Nov 2026, 23:23:02.035594 |
| Last recorded event | 16 Nov 2026, 23:23:34.122017 |
| Signature ID | 1000001 |
| Source IP | 192.168.10.40 |
| Destination IP | 192.168.10.10 |

The count represents matching alert records in the recovered data. It should not be interpreted as 3,944 separate incidents or 3,944 unique port scans.

## 6. GLPI Incident Ticket

The alert was also recorded in GLPI to practise incident ticket handling and maintain a record of the initial response.

| Field | Value |
|---|---|
| Ticket | #3 – TELEDA SOC - Possible TCP SYN Port Scan |
| Entity | TELEDA Enterprise |
| Type | Incident |
| Category | Network |
| Priority | High |
| Status | Processing |
| Assigned to | it.support |

An initial follow-up note recorded the source and destination systems, the Suricata signature ID, and the MITRE ATT&CK mapping. It also stated that further review was needed to establish whether the activity was expected or unauthorised.

The ticket remained in Processing at the time documented in this report. The ticketing workflow is documented separately in **IT-001 – GLPI Incident Ticket Management and Assignment** under the IT Support section.

## 7. Findings and Assessment

Based on the available Suricata and Splunk records:

- The custom Suricata rule detected TCP SYN scanning activity from Kali toward Server1.
- The selected 16 November dataset contained 3,944 matching alert records for SID 1000001.
- The events identify the same source and destination IP addresses throughout the reviewed result.
- The alert records show attempted network service discovery behaviour.

The evidence reviewed confirms that the detection rule generated alerts for the observed traffic. It does not, on its own, confirm that a service was successfully accessed, that exploitation occurred, or that Server1 was compromised. Further review of destination-host logs and the relevant service activity would be needed to establish those points.

## 8. MITRE ATT&CK Mapping

- **Tactic:** Discovery
- **Technique:** T1046 – Network Service Discovery

This technique is relevant because the detected behaviour involved probing a target system to identify network services.

## 9. Recommendations

- Confirm whether the scanning activity was authorised and expected within the lab.
- Review Server1's host and service logs for activity corresponding to the alert period.
- Check which services are required on Server1 and restrict unnecessary network access.
- Use host firewalls and network controls to limit access to services to authorised systems.
- Continue monitoring for repeated or unexpected scanning activity.
- Keep the ticket updated as additional evidence is reviewed.

## 10. Evidence

The investigation evidence includes the following screenshots, captured during the exercise:

1. `01-SOC-Alert-GLPI-Ticket-Details.png`
2. `02-SOC-Alert-Initial-Investigation-Followup.png`
3. `03-Suricata-SYN-Scan-Alert.png`
4. `04-Splunk-SOC-Alert-Search.png`
5. `05-GLPI-SOC-Ticket-Assignment.png`

These are intended for the repository folder `06-Evidence/SOC-001/`. The evidence folder was not present in the repository when this report was updated, so the screenshots still need to be uploaded and linked.

## 11. Conclusion

This exercise provided practical experience reviewing a Suricata network alert, recovering and searching the related records in Splunk, and recording the incident in GLPI. The available evidence supports identifying TCP SYN scanning activity from Kali to Server1. It does not establish successful exploitation or compromise, so those conclusions would require additional host-level investigation.
