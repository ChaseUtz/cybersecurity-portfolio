# Splunk SOC Homelab Architecture

## Overview

Built a Security Operations Center (SOC) homelab focused on centralized log collection, security monitoring, threat hunting, and incident investigation. The environment utilizes Hyper-V virtualization, Splunk Enterprise, Sysmon, pfSense, Windows, and Linux systems to simulate a real-world enterprise network.

---

## Physical Infrastructure

### Primary Hyper-V Host

- Windows 11 Pro
- Hyper-V Virtualization
- Hosts multiple SOC lab virtual machines
- Ubuntu Server running Splunk Enterprise

### Dell OptiPlex 7020+

- Windows 11 Endpoint
- Sysmon
- Splunk Universal Forwarder

### ASUS Access Point

- Wireless lab connectivity
- Network access for physical and virtual systems

---

## Virtual Infrastructure

### pfSense Firewall

- Network segmentation
- Firewall rule management
- NAT configuration
- Security monitoring
- Splunk log forwarding

### Windows 11 Endpoint

- Endpoint security testing
- Sysmon event collection
- Splunk Universal Forwarder

### Ubuntu File Server

- File sharing services
- Linux administration
- Splunk Universal Forwarder

### Kali Linux

- Vulnerability assessment
- Security testing
- Threat simulation
- Splunk Universal Forwarder

---

## Centralized Logging & Monitoring

### Splunk Enterprise Server

- Security event aggregation
- Dashboard development
- SPL query development
- Threat hunting
- Incident investigation
- Alert triage

### Current Log Sources

- pfSense Firewall
- Windows 11 Physical Endpoint
- Windows 11 Virtual Endpoint
- Ubuntu File Server
- Kali Linux

---

## Security Monitoring Objectives

- Centralized logging
- Threat hunting
- Alert triage
- Incident response
- Endpoint monitoring
- Log correlation
- Security event analysis

---

## Skills Demonstrated

- Splunk Enterprise Administration
- SIEM Operations
- SPL Query Development
- Security Monitoring
- Threat Hunting
- Log Analysis
- Sysmon Configuration
- Windows Event Analysis
- pfSense Administration
- Linux Administration
- Hyper-V Administration
- Network Segmentation
- Incident Investigation

---

## Planned Expansion

### Active Directory Environment

- Windows Server 2022 Domain Controller
- Active Directory Domain Services (AD DS)
- Group Policy Management
- Centralized Authentication
- Windows Event Forwarding (WEF)
- Advanced Security Monitoring
- Domain-Joined Windows Endpoints

---

## Lab Architecture

```text
                    Internet
                        │
                    pfSense
                        │
      ┌─────────────────┼─────────────────┐
      │                 │                 │
Windows 11 VM      Ubuntu File VM     Kali Linux VM
      │                 │                 │
      └─────────────────┼─────────────────┘
                        │
                Splunk Enterprise
                        │
              Dell OptiPlex Endpoint
```