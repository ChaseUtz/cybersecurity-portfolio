# Process Creation Detection

## Overview

This detection demonstrates how Sysmon Event ID 1 can be used to monitor process creation activity on Windows systems. The collected telemetry is forwarded to Splunk Enterprise for analysis and investigation.

---

## Objective

Detect and investigate newly launched processes to improve endpoint visibility and support threat hunting activities.

---

## Data Sources

- Sysmon
- Windows 11
- Splunk Enterprise

---

## Event Information

### Sysmon Event ID 1

Process Creation

Captured Fields:

- Process Name
- Command Line
- Username
- Parent Process
- Process ID
- Hash Information

---

## Detection Query

source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| stats count by Image
| sort -count

---

## Investigation Process

1. Launch applications on the Windows endpoint.
2. Confirm Sysmon records the event.
3. Verify logs are forwarded to Splunk.
4. Search for Event ID 1 data.
5. Review process details and execution context.

---

## Findings

Sysmon Event ID 1 successfully captured process creation activity from the monitored Windows endpoint and forwarded the telemetry to Splunk Enterprise.

Analysis of the collected events provided visibility into:

- Executed processes
- Parent-child process relationships
- Command-line activity
- User execution context
- Process execution trends

This telemetry supports security monitoring, threat hunting, and incident investigation activities.


## MITRE ATT&CK Mapping

| Technique | Description |
|------------|-------------|
| T1059 | Command and Scripting Interpreter |
| T1059.001 | PowerShell |
| T1059.003 | Windows Command Shell |

Monitoring process creation activity provides visibility into suspicious command execution and potential post-compromise behavior.

---
## Screenshots

### Process Creation Search Results

Process creation events (Sysmon Event ID 1) were analyzed in Splunk to identify executed processes, command-line activity, parent-child process relationships, and user context.

![Process Creation Search Results](screenshots/process-creation-search-results.png)

### Process Details

Expanded Sysmon Event ID 1 record displaying process execution details, command-line activity, process identifiers, parent-child process relationships, user context, and file hashes.

![Process Details](screenshots/process-details.png)


### Event Distribution

The following search was used to validate that Sysmon events were successfully collected and ingested into Splunk Enterprise. Results show multiple Sysmon event types available for analysis, including process creation events (Event ID 1).


![Event Distribution](screenshots/event-distribution.png)
=======

---

## Conclusion

This project demonstrates how Sysmon Event ID 1 can be leveraged with Splunk Enterprise to improve endpoint visibility. By monitoring process creation activity, analysts can investigate executed applications, identify suspicious behavior, and support threat hunting efforts within a SOC environment.

## Skills Demonstrated

- Sysmon Configuration
- Threat Hunting
- Event Analysis
- Log Investigation
- Splunk Administration
- SPL Development
- Windows Security Monitoring
