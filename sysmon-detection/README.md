# Sysmon Detection Lab

## Overview

This project demonstrates how Sysmon and Splunk Enterprise can be used to improve endpoint visibility and detect potentially malicious activity on Windows systems.

The objective is to collect detailed endpoint telemetry, forward events to Splunk, and develop detections that support security monitoring, threat hunting, and incident investigation workflows.

---

## Technologies Used

- Sysmon
- Splunk Enterprise
- Splunk Universal Forwarder
- Windows 11
- Hyper-V
- Ubuntu Server

---

## Lab Environment

### Windows Endpoint

- Windows 11
- Sysmon Installed
- Splunk Universal Forwarder

### Splunk Server

- Ubuntu Server
- Splunk Enterprise

### Log Flow

```text
Windows Endpoint
        │
        ▼
Sysmon Event Logs
        │
        ▼
Splunk Universal Forwarder
        │
        ▼
Splunk Enterprise
```

---

## Detection Use Cases

### Process Creation Monitoring

- Sysmon Event ID 1
- Monitor newly spawned processes
- Investigate suspicious command execution

### Network Connection Monitoring

- Sysmon Event ID 3
- Monitor outbound network connections
- Identify unusual communication activity

### PowerShell Activity Monitoring

- PowerShell Logging
- Detect suspicious PowerShell execution
- Investigate potentially malicious scripts

### Process Termination Monitoring

- Sysmon Event ID 5
- Track process termination activity
- Support incident investigations

---

## Example Detection

### Detecting Process Creation Events

#### SPL Query

```spl
index=sysmon EventCode=1
| stats count by Image, User
```

#### Purpose

Identify newly executed processes and establish a baseline of expected system activity.

---

## Screenshots

Screenshots of detections and Splunk dashboards can be found in the `screenshots/` directory.

---

## Skills Demonstrated

- Sysmon Configuration
- Windows Event Logging
- Splunk Administration
- SPL Query Development
- Threat Hunting
- Event Correlation
- Endpoint Monitoring
- Log Analysis
- Security Monitoring
- Incident Investigation

---

## Future Improvements

- PowerShell Detection Rules
- Persistence Detection
- Active Directory Monitoring
- Windows Event Forwarding (WEF)
- Additional Splunk Dashboards
- Detection Engineering Use Cases