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

### Process Creation Search Results

![Process Creation Search](screenshots/process-creation-search.png)

### Process Details

![Process Details](screenshots/process-details.png)

---

## Skills Demonstrated

- Sysmon Configuration
- Threat Hunting
- Event Analysis
- Log Investigation
- Splunk Administration
- SPL Development
- Windows Security Monitoring