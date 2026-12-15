# Incident Report: Suspicious PowerShell Execution

## Overview

This incident report documents the investigation of a PowerShell execution event identified within a Windows endpoint monitored by Splunk and Sysmon in my home SOC lab.

The objective was to practice the incident investigation process by analyzing telemetry, validating event details, and documenting findings.

## Environment

- Windows 11 Endpoint
- Sysmon
- Splunk Enterprise
- Splunk Universal Forwarder
- Hyper-V Lab Environment

## Incident Summary

A PowerShell process execution was observed within Sysmon Event ID 1 (Process Creation) logs.

The event was reviewed to determine:

- Process name
- Command-line activity
- Parent process
- User account
- Execution context

## Investigation Steps

### Step 1: Search for Process Creation Events

SPL Query:

```spl
index=main EventCode=1 Image="*powershell.exe*
```

### Step 2: Review Event Det*ils

The event details were examin*d for:

- Image
- CommandLine
- ParentImage*- ProcessId
- User

### Step 3: Va*idate Activity

The PowerShell pro*ess was determined to be a lab-generated administrative action.

No malicious behavior was identified.

*# Findings

| Field | Value |
|---*-----|---------|
| Process | powershell.exe |
| Event Type | Sysmon Event ID 1 |
| Source | Windows Endpoint |
| Result | Benign Activity |
## Conclusion

The investigation confirmed that the detected PowerShell execution was legitimate administrative activity generated within the lab environment.

This exercise demonstrates the ability to:

- Investigate security events
- Analyze Sysmon telemetry
- Use Splunk for log analysis
- Document findings in an incident report format

## Screenshots

### Search Results

![Search Results](screenshots/search-results.png)

### Event Details

![Event Details](screenshots/event-detail.png)