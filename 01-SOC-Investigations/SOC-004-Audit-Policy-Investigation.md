## 1. Project Overview

| Item | Details |
|---|---|
| Project ID | SOC-004 |
| Project Type | Security Operations Centre Investigation |
| Platform | Splunk Enterprise |
| Endpoint | TELEDA (Windows 11) |
| Domain | ad.teleda.online |
| Windows Event ID | 4719 |
| Investigation Status | Completed |
| Final Verdict | Benign — Authorised Lab Simulation |

### Objective

The objective of this investigation was to simulate a Windows audit policy change, identify the resulting security event, and investigate the activity using Splunk.

The exercise focused on detecting changes to Process Creation auditing, understanding the security implications of reduced audit visibility, and confirming that the original audit configuration was restored.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Endpoint | TELEDA |
| Operating System | Windows 11 |
| Domain | `ad.teleda.online` |
| Endpoint IP | `192.168.10.20` |
| SIEM | Splunk Enterprise 10.6.2.5 |
| Splunk Server | UbuntuSplunk |
| Splunk Server IP | `192.168.10.60` |
| Windows Forwarder | Splunk Universal Forwarder |
| Log Source | Windows Security |
| Sourcetype | `WinEventLog:Security` |

Windows Security events were forwarded from TELEDA to Splunk through the Splunk Universal Forwarder.

## 3. Scenario

A change was made to the Windows audit policy for Process Creation.

Process Creation auditing was initially configured to record both successful and failed events. During the controlled exercise, both auditing options were disabled.

The objective was to determine whether Windows generated an event for the change and whether Splunk received sufficient information to identify what was modified and which account was associated with the activity.


## 4. Investigation Procedure


The initial audit policy was checked using an elevated PowerShell session.

**Command:**

```powershell
auditpol /get /category:*
```

The output confirmed that Process Creation auditing was configured for:

- Success
- Failure

This established the baseline configuration before the test.


**Command:**

```powershell
Get-Date -Format "yyyy-MM-dd HH:mm:ss"
```
**Recorded time:** `2026-12-02 06:17:27`

This provided a reference point for distinguishing the new test activity from older historical events in Splunk.

### I Simulated an audit policy change

The following command was executed in elevated PowerShell:

```powershell
auditpol /set /subcategory:"Process Creation" /success:disable /failure:disable
```

The command completed successfully.

This disabled both Success and Failure auditing for Process Creation.

### I Verified the policy change

**Command:**

```powershell
auditpol /get /subcategory:"Process Creation"
```

The output showed:

```text
Process Creation — No Auditing
```
This confirmed that the policy had been weakened as intended.

### I investigate the Windows Security event in Splunk

The investigation focused on Windows Security Event ID 4719.

Event ID 4719 records changes to the system audit policy.

The following SPL search was used:

```spl
index=main host="Teleda" sourcetype="WinEventLog:Security" EventCode=4719
| table _time EventCode _raw
| sort -_time
```

The search identified the audit policy change event generated on TELEDA.

### I examine the event details

The detected event contained the following information:

| Field | Observed Value |
|---|---|
| Event ID | 4719 |
| Account Name | Soc.Admin |
| Account Domain | AD |
| Category | Detailed Tracking |
| Subcategory | Process Creation |
| Changes | Success removed, Failure removed |
| Record Number | 87577 |

The event confirmed that the Process Creation audit policy had been changed and identified Soc.Admin as the account associated with the change.

### I restore the original audit configuration

After the investigation, the original audit settings were restored.

**Command:**

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
```

The command completed successfully.

The policy was then verified:

```powershell
auditpol /get /subcategory:"Process Creation"
```

The final output confirmed:

```text
Process Creation — Success and Failure
```

### I confirm restoration in Splunk

A second Event ID 4719 was identified in Splunk.

The event contained:

| Field | Observed Value |
|---|---|
| Event ID | 4719 |
| Account Name | Soc.Admin |
| Category | Detailed Tracking |
| Subcategory | Process Creation |
| Changes | Success Added, Failure added |
| Record Number | 87679 |

This provided evidence that the audit policy restoration was also recorded and forwarded to Splunk.

## I consolidated Splunk Investigation Query

The following search was used to display both the policy reduction and restoration events in chronological order.

```spl
index=main host="Teleda" sourcetype="WinEventLog:Security" EventCode=4719
| search Subcategory="Process Creation"
| table _time Account_Name Category Subcategory Changes RecordNumber
| sort _time
```

### Investigation Results

| Splunk Time (UTC) | Account | Policy Change | Record |
|---|---|---|---|
| 2026-12-02 14:22:14.719 | Soc.Admin | Success removed, Failure removed | 87577 |
| 2026-12-02 14:33:09.041 | Soc.Admin | Success Added, Failure added | 87679 |

The Windows local event times were 06:22:14 AM and 06:33:09 AM respectively.

The Splunk timestamps are displayed in UTC, while the Windows event message displays the endpoint's local time.

## 6. Timeline of Events

| Time (TELEDA local) | Activity |
|---|---|
| 06:17:27 AM | Original audit configuration and test start time recorded |
| 06:22:14 AM | Process Creation auditing disabled |
| 06:22:14 AM | Windows generated Event ID 4719 |
| 06:22:14 AM | Splunk received the policy change event |
| 06:33:09 AM | Process Creation auditing restored |
| 06:33:09 AM | Windows generated another Event ID 4719 |
| 06:33:09 AM | Splunk received the restoration event |
| Final verification | Windows confirmed Success and Failure auditing |

## 7. Findings and Analysis

The investigation established the following:

1. Process Creation auditing was initially enabled for both successful and failed events.
2. The audit configuration was deliberately changed to No Auditing.
3. Windows generated Event ID 4719 to record the audit policy change.
4. Splunk successfully ingested the event from TELEDA.
5. The event identified Soc.Admin as the account associated with the change.
6. The affected audit category was Detailed Tracking, and the affected subcategory was Process Creation.
7. A second Event ID 4719 recorded the restoration of Success and Failure auditing.
8. The final Windows audit policy verification confirmed that the original configuration had been restored.

### Security Implications

Disabling Process Creation auditing reduces visibility into process execution activity.

In an enterprise environment, this could make it more difficult for analysts to investigate suspicious program execution, identify command-line activity when separately configured and collected, and reconstruct an endpoint's activity during an incident.

An unexpected audit policy change should therefore be investigated, even when the account involved has administrative privileges.

## 8. Recommended SOC Actions


1. Verify whether the audit policy change was authorised.
2. Identify the affected workstation and audit subcategory.
3. Review the account associated with the change.
4. Correlate the event with relevant process creation and logon events.
5. Check for other audit policy modifications or suspicious administrative activity.
6. Notify the appropriate security or system administration team.
7. Confirm that required audit settings are restored.
8. Document the investigation and preserve relevant event evidence.

A detection rule should be considered for Windows Event ID 4719, with additional investigation or escalation when important audit settings are removed unexpectedly.

## 9. Final Analyst Verdict


This activity was intentionally performed as part of a controlled security monitoring exercise.

The investigation successfully demonstrated that Windows records audit policy changes using Event ID 4719 and that Splunk can receive and display these events.

Both the policy reduction and subsequent restoration were identified in Splunk. The final Windows configuration was independently verified to show Success and Failure auditing enabled.

Although the activity was benign in this lab, an unexpected change to Process Creation auditing in a production environment should be treated as suspicious until its legitimacy is established.

## 10. Skills Demonstrated

- Windows Security auditing and audit policy management.
- PowerShell administration using `auditpol`.
- Windows Event ID 4719 investigation.
- Splunk Enterprise event searching.
- SPL filtering, field selection, and chronological sorting.
- Windows Universal Forwarder event ingestion.
- Security event interpretation.
- Incident timeline reconstruction.
- Security control verification and recovery.
- SOC investigation documentation and evidence preservation.

## 11. Evidence Files

1. [01 – Baseline Windows Audit Policy](../06-Evidence/01-Baseline-Windows-Audit-Policy.png)
2. [02 – Controlled Audit Policy Change](../06-Evidence/02-Controlled-Audit-Policy-Change.png)
3. [03 – Verified Audit Policy Disabled](../06-Evidence/03-Verified-Audit-Policy-Disabled.png)
4. [04 – Splunk Event 4719 Detection](../06-Evidence/04-Splunk-Event-4719-Detection.png)
5. [05 – Windows Event 4719 Details](../06-Evidence/05-Windows-Event-4719-Details.png)
6. [06 – Splunk Audit Policy Restoration](../06-Evidence/06-Splunk-Audit-Policy-Restoration.png)
7. [07 – Windows Audit Policy Restored](../06-Evidence/07-Windows-Audit-Policy-Restored.png)
8. [08 – Splunk Complete Audit Policy Investigation](../06-Evidence/08-Splunk-Complete-Audit-Policy-Investigation.png)


## Conclusion

This simulation demonstrate event logging and investigation. The investigation successfully demonstrated that Windows records audit policy changes using Event ID 4719 and that Splunk can receive and display these events.
