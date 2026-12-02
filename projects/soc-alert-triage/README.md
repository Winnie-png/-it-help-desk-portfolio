
# SOC L1 Alert Triage and Investigation

## Project Overview

**Platform:** TryHackMe  
**Room:** SOC L1 Alert Triage  
**Room URL:** https://tryhackme.com/room/socl1alerttriage  
**Category:** Security Operations  
**Status:** Completed  
**Progress:** 100% — Tasks 1–6

## Objective

Develop a structured approach to investigating security alerts in a simulated Security Information and Event Management (SIEM) environment.

The exercise focused on reviewing alert details, assessing available evidence, understanding alert severity and determining whether detected activity was suspicious or benign.

## Investigation Methodology

For each assigned alert, I followed a basic triage process:

1. Review the alert description and detection rule.
2. Identify the affected host, user, process or network activity where available.
3. Examine the evidence provided by the SIEM.
4. Consider the surrounding context and whether there is a plausible benign explanation.
5. Determine the appropriate alert verdict based on the available evidence.
6. Document the investigation outcome.

## Investigated Alerts

### 1. Double-Extension File Creation

**Severity:** High  
**Verdict:** False Positive

**Alert description:**

The detection rule identifies files with double extensions, such as `.pdf.exe` or `.gif.lnk`, which can be used to disguise executable files.

**Evidence reviewed:**

| Field | Value |
|---|---|
| Host | LPT-HR-009 |
| Process | chrome.exe |
| Process user | S.Conway |
| Target file | cats2025.mp4.exe |
| Download source | freecatvideoshd.monster |
| MD5 | 14d8486f3f63875ef93cfd240c5dc10b |

**Analysis:**

The filename used a double extension and the download source was suspicious. These characteristics justified investigation.

The available evidence showed that Chrome downloaded the file. It did not establish that the file was executed or that the endpoint was compromised.

**Final verdict:** False Positive (as classified in the exercise).

### 2. Potential Data Exfiltration

**Severity:** Critical  
**Verdict:** False Positive

**Alert description:**

The detection rule identifies network activity involving 5 GB or more of data sent from a single device to a single destination within a day.

**Evidence reviewed:**

| Field | Value |
|---|---|
| Destination | *.zoom.us |
| Source IP | 192.168.45.66 |
| Source network | UK04/MEETINGROOM |
| Data sent | 5.8 GB |
| Data received | 5.2 GB |

**Analysis:**

The outbound data volume exceeded the detection threshold, triggering the alert.

However, the destination was associated with Zoom and the source network was identified as a meeting-room network. This context provided a plausible benign explanation for the high volume of network traffic.

**Final verdict:** False Positive (as classified in the exercise).

### 3. Download from GitHub Repository

**Severity:** Low  
**Verdict:** False Positive

**Alert description:**

The detection rule identifies downloads from GitHub because repositories can contain both legitimate development resources and potentially malicious scripts or exploits.

**Evidence reviewed:**

| Field | Value |
|---|---|
| Accessed URL | https://github.com/facebook/react |
| Source user | G.Chandler |
| Source host | LPT-IT-063 |
| Source network | VPN/DEVELOPERS |

**Analysis:**

The accessed repository was Facebook's React repository. The source network was identified as the developers' VPN.

This context was consistent with legitimate software development activity. The alert itself did not establish that malicious code was downloaded or executed.

**Final verdict:** False Positive (as classified in the exercise).

## Investigation Summary

| Alert | Severity | Final Verdict |
|---|---|---|
| Double-Extension File Creation | High | False Positive |
| Potential Data Exfiltration | Critical | False Positive |
| Download from GitHub Repository | Low | False Positive |

All three assigned alerts were investigated and classified as false positives in the exercise.

## Key Skills Demonstrated

- SIEM alert review and triage
- Alert severity assessment
- Endpoint and network activity analysis
- Reviewing file and process information
- Recognising suspicious file naming patterns
- Assessing potential data exfiltration
- Evaluating network and application context
- False-positive identification
- Investigation documentation

## Key Takeaways

- A detection rule match is not proof of malicious activity.
- High-severity alerts require appropriate investigation priority, but severity alone does not determine the final verdict.
- Network traffic volume must be assessed in context.
- A suspicious filename does not establish that a file was executed.
- Legitimate tools and repositories can trigger security detections.
- Investigation findings should distinguish confirmed evidence from assumptions.

## Scope and Limitations

This was a guided practical exercise conducted in TryHackMe's simulated SIEM environment.

The investigation was limited to the alert information and evidence provided by the exercise. No independent endpoint acquisition, malware execution analysis, packet capture or external validation was performed.

The verdicts documented above are the final classifications reached in the exercise.

## Completion

Completed TryHackMe's SOC L1 Alert Triage room at 100%, including Tasks 1–6.

**Project category:** Security Operations  
**Focus:** SOC Level 1 alert triage and investigation
