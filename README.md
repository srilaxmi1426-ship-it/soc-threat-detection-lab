# SOC Threat Detection & Incident Response Lab

## Overview
This project simulates real-world SOC (Security Operations Center) scenarios including brute-force attacks, PowerShell misuse, and network scanning. The goal is to practice alert detection, investigation, and incident response workflows.

## Lab Setup
- Windows 10 (Target Machine)
- Kali Linux (Attacker Machine)
- Splunk SIEM
- Sysmon for detailed logging

## Tools Used
- Splunk (SIEM)
- Sysmon (Log collection)
- Hydra (Brute-force simulation)
- Nmap (Network scanning)
- PowerShell (Attack simulation)
- VirusTotal & AbuseIPDB (Threat intelligence)

## Scenarios Simulated

### 1. Brute Force Attack
- Generated multiple failed login attempts
- Detected using Event ID 4625 in Splunk

### 2. PowerShell Execution
- Simulated encoded PowerShell command execution
- Detected using Sysmon logs

### 3. Network Scanning
- Performed Nmap scan from attacker machine
- Observed suspicious connection patterns

## Detection & Analysis
- Created Splunk queries for identifying anomalies
- Correlated logs across systems
- Validated indicators using threat intelligence tools

## Incident Response
- Identified suspicious activity
- Analyzed logs and patterns
- Recommended containment actions (account lock, IP block, isolation)

## Outcome
This project helped build practical experience in:
- SIEM monitoring
- Alert triage
- Log analysis
- Incident investigation
- Threat intelligence usage
