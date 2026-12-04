# SOC L1 Alert Reporting

## Overview

This project documents my practical learning from the TryHackMe SOC L1 Alert Reporting room. The focus was on writing clear security alert reports, documenting evidence, classifying alerts, escalating incidents, and communicating findings to the appropriate teams.

**TryHackMe room:** [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting)
**Completion date:** 4 December 2026  
**Status:** Completed (100%)

## Learning Objectives

- Understand why SOC analysts document and report security alerts.
- Learn how to structure an alert investigation report.
- Identify when an alert should be escalated to Level 2 (L2).
- Understand effective communication during security investigations.
- Apply reporting and escalation procedures in a simulated SOC environment.

## 1. Understanding the Alert Funnel

Security alerts can originate from different monitoring tools, including:

- SIEM (Security Information and Event Management) platforms.
- EDR (Endpoint Detection and Response) tools.
- Ticketing systems.

An L1 analyst initially reviews incoming alerts. Some may be false positives, while others can be investigated and handled at L1.

Alerts that require deeper investigation or remediation are escalated to L2.

I learned the distinction between:

- **Reporting:** Documenting investigation findings and evidence.
- **Escalation:** Passing an alert to someone with the appropriate expertise or authority.
- **Communication:** Sharing relevant information with the people or teams involved.

The alert funnel illustrated how a large number of alerts can be filtered down to a smaller number requiring deeper investigation. The figures used in the room were illustrative rather than fixed industry statistics.

## 2. Writing an Alert Report

A useful SOC report should be clear, factual, and easy for another analyst to understand.

I learned to use the Five Ws:

| Question | Information to include |
|---|---|
| Who | User, account, or process involved |
| What | The event or activity observed |
| When | Date, timestamp, and timezone |
| Where | Hostname, device, IP address, or resource |
| Why | Evidence-based assessment of why the activity is suspicious |

Reports should distinguish between:

1. **Evidence:** What the logs or alert actually show.
2. **Assessment:** What the evidence may indicate.
3. **Recommendation:** What should happen next.

An analyst should not present an assumption as a confirmed fact. Missing information should also be acknowledged rather than invented.

### Practical Reporting Exercise: Domain Discovery Activity

I reviewed an alert involving suspicious domain discovery commands on a Windows server.

**Observed details:**

- Host: `DMZ-MSEXCHANGE-2013`
- Operating system: Windows Server 2012 R2
- Account: `NT AUTHORITY\SYSTEM`
- Source process: `cmd.exe`
- Parent process: `revshell.exe`
- Grandparent process: `w3wp.exe`
- Activity included commands such as `whoami /priv`, `net group "Domain Admins" /domain`, and `nltest /dclist`.

**My assessment:**

The discovery commands were executed under the SYSTEM account and were launched through a suspicious process chain involving `revshell.exe` and the IIS worker process `w3wp.exe`.

This suggested possible server compromise and malicious reconnaissance, but further investigation was needed to confirm what had happened.

**Report submitted:**

> At 19:56 UTC, suspicious domain discovery commands were executed on DMZ-MSEXCHANGE-2013 under the SYSTEM account. The commands were launched through cmd.exe, with revshell.exe as the parent process and IIS w3wp.exe as the grandparent. This suggests possible server compromise and malicious reconnaissance. Immediate L2 escalation is recommended for further investigation.

## 3. Escalation Procedures

I learned that an L1 analyst should escalate an alert when:

- There are indications of a major attack requiring incident response.
- Remediation is beyond the L1 analyst's responsibilities or permissions.
- Other departments, management, customers, or external parties need to be involved.
- The analyst is unsure how to investigate or classify the activity.

The room demonstrated a typical escalation workflow:

1. Assign the alert to yourself.
2. Change its status to In Progress.
3. Investigate the available evidence.
4. Document the findings in the alert report.
5. Assign an appropriate verdict, such as True Positive or False Positive.
6. Reassign the alert to the appropriate L2 analyst when escalation is required.
7. Communicate relevant information according to SOC procedures.

The receiving L2 analyst reviews the report, validates the findings, requests additional information if needed, and coordinates further investigation or remediation.

## 4. SOC Communication

The communication exercises demonstrated that an analyst must use appropriate channels and follow the escalation hierarchy.

Examples covered:

- If L2 is unavailable for a critical alert, follow the escalation process to L3 and then management.
- If a messaging account may be compromised, use an alternative communication channel rather than trusting that account.
- If alert volume becomes overwhelming, prioritise alerts and inform L2.
- If an analyst realises an alert was misclassified, notify L2 immediately.
- If SIEM logs cannot be parsed or searched, investigate what is possible and report the limitation to L2 or the SOC engineering team.

## 5. Key Skills Practised

- Reviewing security alert information.
- Identifying suspicious process relationships.
- Interpreting Windows domain discovery activity.
- Documenting timestamps and host information.
- Separating observed evidence from assumptions.
- Writing concise alert reports.
- Classifying alerts and recommending escalation.
- Communicating investigation findings clearly.

## 6. Practical Takeaways

This room helped me understand that SOC work is not only about detecting suspicious activity. Analysts must also document what they find, explain why it matters, and communicate it clearly.

A good report helps the next analyst continue the investigation without having to start from scratch.

I also learned that escalating an alert is not a failure. Recognising when an issue requires more expertise is an important part of responsible L1 analysis.

## Completion

**TryHackMe SOC L1 Alert Reporting: 100% complete**

Completed all six tasks on 4 December 2026.
