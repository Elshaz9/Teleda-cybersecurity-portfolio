# IT-001 – GLPI Incident Ticket Management and Assignment

## Overview

This project documents the use of GLPI to create and manage an incident ticket in the TELEDA Enterprise lab. The exercise focused on the ticketing process: recording an alert, classifying it, setting its priority, assigning it to the support team, and adding an investigation update.

## Objective

To practise basic helpdesk ticket management using GLPI and maintain a clear record of an incident from ticket creation through initial follow-up.

## Lab Environment

- **Platform:** GLPI 12.0.3
- **Environment:** TELEDA Enterprise lab
- **Ticketing system:** GLPI
- **Assigned support team:** it.support

## Work Performed

1. **Created the ticket**  
   Created a GLPI incident ticket titled **TELEDA SOC - Possible TCP SYN Port Scan** to record a security alert received from the lab monitoring environment.

2. **Selected the ticket classification**  
   Set the ticket type to **Incident** and selected the **Network** category.

3. **Set the priority**  
   Set the ticket priority to **High** so the alert would receive attention.

4. **Assigned the ticket**  
   Assigned the ticket to the **it.support** team for handling.

5. **Updated the ticket status**  
   The ticket was placed in **Processing** while the initial review was underway.

6. **Added a follow-up note**  
   Recorded that Suricata had reported possible TCP SYN scanning from Kali (192.168.10.40) toward Server1 (192.168.10.10). The note identified the alert as requiring further review rather than treating the alert alone as proof of a compromise.

## Ticket Record

| Field | Recorded value |
|---|---|
| Ticket title | TELEDA SOC - Possible TCP SYN Port Scan |
| GLPI ticket number | 3 |
| Entity | TELEDA Enterprise |
| Type | Incident |
| Category | Network |
| Priority | High |
| Status | Processing |
| Assigned to | it.support |
| Detection source | Suricata |
| Source host | Kali – 192.168.10.40 |
| Destination host | Server1 – 192.168.10.10 |

## Follow-up Note

The initial follow-up recorded:

> Initial triage started. Reviewed the Suricata alert (SID 1000001) reporting possible TCP SYN scanning from Kali (192.168.10.40) toward Server1 (192.168.10.10).
>
> The event is mapped to MITRE ATT&CK T1046 (Network Service Discovery). Further review of the event details and destination-host telemetry is required to confirm the scope and determine whether the activity was expected or unauthorized.

## Outcome

A GLPI incident ticket was created, classified, prioritised, assigned to the support team, and updated with an initial follow-up note. The ticket remained in Processing, so this exercise demonstrates ticket intake and initial handling; it does not claim that the incident was fully resolved or closed.

## Skills Demonstrated

- Creating and documenting incident tickets
- Selecting an appropriate ticket type and category
- Setting ticket priority
- Assigning tickets to a support team
- Updating ticket status
- Adding clear follow-up notes
- Keeping an auditable record of support activity

## Evidence

The GLPI ticket details, initial investigation follow-up, and assignment screenshots were captured as part of the SOC-001 investigation. They can be referenced from the shared SOC-001 evidence folder rather than uploaded a second time.

## What I Learned

This exercise helped me practise the ticketing workflow in GLPI. I learned that a useful ticket should clearly describe the issue, be placed in the right category, have an appropriate priority, and be assigned to the team responsible for handling it. Follow-up notes also help keep the work organised and make it easier for another support person to understand what has already been checked.
