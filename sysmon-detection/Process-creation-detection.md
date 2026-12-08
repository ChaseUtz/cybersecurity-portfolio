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

```spl
index=sysmon EventCode=1
| stats count by Image
| sort -count
```

---

## Investigation Process

1. Launch applications on the Windows endpoint.
2. Confirm Sysmon records the event.
3. Verify logs are forwarded to Splunk.
4. Search for Event ID 1 data.
5. Review process details and execution context.

---

## Findings

Process creation events were successfully collected and forwarded to Splunk. Event details provided visibility into application execution, parent-child process relationships, and user activity.

---
## Screenshots

### Event Distribution

The following search was used to validate that Sysmon events were successfully being collected and ingested into Splunk Enterprise.

<<<<<<< HEAD
![Event Distribution](screenshots/event-distribution.png)
=======
![Event Distribution](Screenshots/event-distribution.png)
>>>>>>> 9c25be705836d633f892bcef452747c8f60a9b54

### Process Creation Search Results

Process creation events (Sysmon Event ID 1) were analyzed in Splunk to identify executed processes, command-line activity, parent-child process relationships, and user context.

<<<<<<< HEAD
![Process Creation Search Results](screenshots/process-creation-search-results.png)
=======
![Process Creation Search Results](Screenshots/process-creation-search-results.png)
>>>>>>> 9c25be705836d633f892bcef452747c8f60a9b54

---

## Skills Demonstrated

- Sysmon Configuration
- Threat Hunting
- Event Analysis
- Log Investigation
- Splunk Administration
- SPL Development
- Windows Security Monitoring
